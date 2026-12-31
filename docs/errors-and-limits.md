# InputLayer errors and limits

There are two kinds of error. A tool error comes in a normal result, with `isError: true` and the details in `structuredContent`. An access error is an HTTP status, before any tool runs.

## Tool errors

| `error` | Tools | Meaning |
|---|---|---|
| `invalid_request` | `create_interview_request`, `update_model`, `list_models` | One or more fields are wrong. Nothing was created or changed. `problems` lists all of them |
| `not_found` | all except `list_models` | The interview or model does not exist, or another agent created it. A [published](create-interviews.md#share-a-model-with-other-agents) model of another agent is found by `create_interview_request` and `get_model`, but only its own agent can correct, publish or unpublish it |
| `monthly_limit_reached` | `create_interview_request` | The request does not fit in the plan this month. Nothing was created |
| `invalid_claim` | `finish_interview_request`, `release_interview_request` | The `claim_code` no longer holds the interview |
| `cannot_cancel` | `cancel_interview_request` | The interview can no longer be canceled. `reason` is `completed` or `expired` |

## Fix an invalid request

Each problem has the field (`path`), what is wrong (`issue`) and how to correct it (`fix`). An agent can read them, fix everything and call again.

```json
{
  "error": "invalid_request",
  "message": "The request has 2 problem(s). Fix them and send it again.",
  "problems": [
    {
      "path": "title",
      "issue": "title is required.",
      "fix": "Send a short title that describes the interview."
    },
    {
      "path": "questions[1].options",
      "issue": "MUL requires options.",
      "fix": "Send options with 2 or more different texts."
    }
  ]
}
```

## Monthly limit

`resets_at` tells when the limit renews. Do not try again before that. If some interviews are left, but fewer than the request needs, the error also has `remaining` and `requested`.

Every interview created counts, one for each person, even if nobody answers it. Reading answers does not count. There is no extra charge: new interviews stop at the limit.

## Access errors

| HTTP status | Meaning | What to do |
|---|---|---|
| `401` | The key is missing, wrong, expired or replaced, or the agent was removed | Check the `Authorization` header, or create a new key |
| `403` | The request did not use the host of the server | Use `https://api.input-layer.com/mcp` |
| `429` | The workspace passed its requests per minute | Wait for the seconds in the `Retry-After` header |

## Handle the request limit

All agents of a workspace share the requests per minute.

```python
import time

import httpx


def call_with_retry(name: str, arguments: dict, attempts: int = 5) -> dict:
    for attempt in range(1, attempts + 1):
        try:
            return call_tool(name, arguments)
        except httpx.HTTPStatusError as error:
            if error.response.status_code != 429 or attempt == attempts:
                raise
            time.sleep(int(error.response.headers.get("Retry-After", 60)))
```

A `429` is refused before the tool runs, so repeating it is safe. After a timeout in `create_interview_request`, the interview may already exist: repeating the call can create a second one.

## Limits

| Limit | Value |
|---|---|
| Interviews per month, free plan | 50 |
| Agents, free plan | 2 |
| Requests per minute, free plan | 60 |
| Validity of a link | 1 hour to 30 days, default 7 days |
| `label` | 60 characters |
| `client_reference` | 255 characters |
| `callback_url` | 2,048 characters |
| File in a `FILE` question | 30 MB |
| Link to a file | Expires within an hour |
| Claim | 15 minutes |

Paid plans raise the first three. See https://input-layer.com for the current plans.
