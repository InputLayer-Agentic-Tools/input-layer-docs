# Connect a client to the InputLayer MCP server

Any MCP client works if it supports Streamable HTTP and can send an `Authorization` header.

| Setting | Value |
|---|---|
| URL | `https://api.input-layer.com/mcp` |
| Transport | Streamable HTTP. Clients that support only SSE do not connect |
| Header | `Authorization: Bearer <agent key>` |
| Session | None. The server is stateless |

## Get an agent key

1. Sign in at https://input-layer.com and open **Agents**.
2. Add an agent and copy its key. The key looks like `idx_<id>_<secret>` and is shown only once.
3. Save it in an environment variable or a secrets manager.

```bash
export INPUTLAYER_API_KEY="idx_..."
```

Each agent has one active key. When you replace it, the old one stops working at once. An agent sees only the interviews that it created, not those of other agents in the same workspace.

## Claude Code

```bash
claude mcp add --transport http inputlayer https://api.input-layer.com/mcp \
  --header "Authorization: Bearer $INPUTLAYER_API_KEY"
```

To share the connection with a project without sharing the key, use `.mcp.json`:

```json
{
  "mcpServers": {
    "inputlayer": {
      "type": "http",
      "url": "https://api.input-layer.com/mcp",
      "headers": { "Authorization": "Bearer ${INPUTLAYER_API_KEY}" }
    }
  }
}
```

## Test the connection with curl

This lists the tools and creates nothing. A `401` means that the key is missing, wrong, expired or replaced.

```bash
curl -s https://api.input-layer.com/mcp \
  -H "Authorization: Bearer $INPUTLAYER_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

## Python without an MCP library

The server is stateless, so a tool call is a single HTTP request. The other pages use this `call_tool` function.

```python
import os

import httpx

INPUTLAYER_URL = "https://api.input-layer.com/mcp"


class InputLayerError(Exception):
    """The tool refused the call. `payload` has `error` and `message`."""

    def __init__(self, payload: dict):
        self.payload = payload
        super().__init__(payload.get("message"))


def call_tool(name: str, arguments: dict) -> dict:
    response = httpx.post(
        INPUTLAYER_URL,
        headers={
            "Authorization": f"Bearer {os.environ['INPUTLAYER_API_KEY']}",
            "Accept": "application/json, text/event-stream",
        },
        json={
            "jsonrpc": "2.0",
            "id": 1,
            "method": "tools/call",
            "params": {"name": name, "arguments": arguments},
        },
        timeout=30,
    )
    response.raise_for_status()
    body = response.json()
    if "error" in body:
        raise RuntimeError(body["error"]["message"])
    result = body["result"]
    if result.get("isError"):
        raise InputLayerError(result["structuredContent"])
    return result["structuredContent"]


created = call_tool(
    "create_interview_request",
    {
        "title": "Contact details",
        "questions": [
            {"type": "ST", "label": "email", "question": "What is your e-mail address?", "required": True}
        ],
    },
)
print(created["id"], created["interview_url"])
```

## Python with the MCP SDK

For version 2 of the `mcp` package.

```python
import asyncio
import os

import httpx2
from mcp import Client
from mcp.client.streamable_http import streamable_http_client


async def main() -> None:
    headers = {"Authorization": f"Bearer {os.environ['INPUTLAYER_API_KEY']}"}
    async with httpx2.AsyncClient(headers=headers, timeout=30) as http_client:
        transport = streamable_http_client("https://api.input-layer.com/mcp", http_client=http_client)
        async with Client(transport) as client:
            result = await client.call_tool("get_interview_request", {"id": 4821})
            print(result.is_error, result.structured_content)


asyncio.run(main())
```

## TypeScript with the MCP SDK

For version 2 of the SDK, in the `@modelcontextprotocol/client` package.

```typescript
import { Client, StreamableHTTPClientTransport } from "@modelcontextprotocol/client";

const transport = new StreamableHTTPClientTransport(new URL("https://api.input-layer.com/mcp"), {
  requestInit: { headers: { Authorization: `Bearer ${process.env.INPUTLAYER_API_KEY}` } },
});
const client = new Client({ name: "my-agent", version: "1.0.0" });
await client.connect(transport);

const result = await client.callTool({
  name: "create_interview_request",
  arguments: {
    title: "Contact details",
    questions: [{ type: "ST", label: "email", question: "What is your e-mail address?", required: true }],
  },
});
// A refused request comes in the result. It is not thrown.
if (result.isError) console.error(result.structuredContent);
else console.log(result.structuredContent);

await client.close();
```

## Google ADK

```python
import os

from google.adk.agents import Agent
from google.adk.tools.mcp_tool import McpToolset
from google.adk.tools.mcp_tool.mcp_session_manager import StreamableHTTPConnectionParams

inputlayer = McpToolset(
    connection_params=StreamableHTTPConnectionParams(
        url="https://api.input-layer.com/mcp",
        headers={"Authorization": f"Bearer {os.environ['INPUTLAYER_API_KEY']}"},
        timeout=15,
        terminate_on_close=False,  # the server keeps no session
    )
)

agent = Agent(
    name="intake_agent",
    model="gemini-flash-latest",
    instruction="Collect client information with InputLayer.",
    tools=[inputlayer],
)
```

With this connection the agent can create and read interviews, but nothing wakes it up when the person answers. See [Resume an agent safely](resume-agents.md).
