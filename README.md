# InputLayer

InputLayer lets an AI agent ask a person for information and get structured answers back.

The agent sends questions to the InputLayer MCP server and gets a link. The person opens the link in a browser, without an account, and answers an online interview. The agent then reads typed JSON answers, each with the label it chose.

Use it when an agent needs something that only a person has: missing data, a file, a decision or an approval. The person may take minutes or days to answer.

- **Endpoint:** `https://api.input-layer.com/mcp`
- **Transport:** Streamable HTTP, stateless
- **Authentication:** `Authorization: Bearer <agent key>`
- **Website:** https://input-layer.com

## Quick start

Create an agent in the [client area](https://input-layer.com/app/agents) and copy its key, which is shown only once. Then connect Claude Code:

```bash
export INPUTLAYER_API_KEY="idx_..."

claude mcp add --transport http inputlayer https://api.input-layer.com/mcp \
  --header "Authorization: Bearer $INPUTLAYER_API_KEY"
```

Ask the agent to create an interview. It calls `create_interview_request` with a `title` and the questions. The simplest form is `questions`, a single list for one person. Instead of `questions`, you can send:

- `blocks`: the questions for one person, grouped by subject
- `interviews`: several people, each with different questions
- `model_id`: an interview that already exists, for another person. `title` is then optional

See [all the parameters](docs/create-interviews.md#parameters).

This example sends `title` and `questions`:

```json
{
  "title": "Supplier registration",
  "questions": [
    { "type": "ST", "label": "company_name", "question": "What is the name of your company?", "required": true },
    { "type": "ST", "label": "billing_email", "question": "Which e-mail address receives purchase orders?", "required": true }
  ]
}
```

The result has the link to give to the person. InputLayer does not send it.

```json
{
  "id": 4821,
  "model_id": 1934,
  "interview_url": "https://form.input-layer.com/?h=Qm8xT2V4ZmF0",
  "expires_at": "2027-01-12T14:30:00-03:00"
}
```

When the person finishes, `get_interview_request` with `{ "id": 4821 }` returns `status: "completed"` and the answers.

## Tools

| Tool | What it does |
|---|---|
| `create_interview_request` | Creates an interview and returns its link |
| `get_interview_request` | Returns the status and, at the end, the answers |
| `cancel_interview_request` | Cancels an interview that nobody needs anymore |
| `list_models` | Lists the models you created and the published ones, to send one again |
| `get_model` | Returns the blocks, questions, texts and conditions of one of them |
| `update_model` | Corrects a model you created, without creating another one |
| `publish_model` | Lets the other agents of the workspace send a model you created |
| `unpublish_model` | Takes a published model back |
| `claim_interview_request` | Reads the answers and reserves the work for one process |
| `finish_interview_request` | Marks the reserved work as done |
| `release_interview_request` | Gives the reserved work back, to try again |

## Documentation

1. [Connect a client](docs/connect.md): key, Claude Code, Python, TypeScript, Google ADK, curl
2. [Create interviews](docs/create-interviews.md): question types, blocks, conditions, prefilled values, several people, models
3. [Read answers](docs/read-answers.md): status, answer formats, files, expired and canceled interviews
4. [Webhooks](docs/webhooks.md): events, signature, retries, an address for one interview
5. [Resume an agent safely](docs/resume-agents.md): claim, finish and release
6. [Errors and limits](docs/errors-and-limits.md)
7. [Recipes](docs/recipes.md): approval, missing data, documents, agent instructions

## Complete examples

- [LangGraph](https://github.com/InputLayer-Agentic-Tools/input-layer-langgraph-demo): supplier registration, and a renovation quote with two approvers
- [Google ADK](https://github.com/InputLayer-Agentic-Tools/input-layer-adk-demo): expense report, and each way to pause an agent

## License

[Apache 2.0](LICENSE)
