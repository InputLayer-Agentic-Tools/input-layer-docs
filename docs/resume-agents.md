# Resume an agent safely after an interview

A person can take days to answer. Do not keep the agent running: save its state, let the process end, and resume it when the interview ends.

1. Create the interview with `client_reference`, the id of the paused conversation or run.
2. Give the link to the person, save the state and stop.
3. When the webhook arrives, or a scheduled check finds the end, call `claim_interview_request`.
4. Resume the run that `client_reference` identifies, with the answers.
5. Call `finish_interview_request`. If the work failed, call `release_interview_request`.

The claim is needed when two processes may act on the same answers, for example because a webhook arrived twice. Only one of them gets it. If a single process reads the answers, `get_interview_request` is enough.

## Claim, work and finish

```python
def handle_interview(interview_id: int) -> None:
    claim = call_tool("claim_interview_request", {"id": interview_id})
    if not claim["claimed"]:
        return  # claim["reason"] says why

    code = {"id": interview_id, "claim_code": claim["claim_code"]}
    try:
        answers = {item["label"]: item["answer"] for item in claim["answers"]}
        resume_agent(claim["client_reference"], claim["status"], answers)  # your code
    except Exception:
        call_tool("release_interview_request", code)
        raise
    call_tool("finish_interview_request", code)
```

`claim["status"]` can be `expired`. Then some answers may be missing, and the agent has to know it.

## Result of claim_interview_request

When you get the claim, the result has everything that `get_interview_request` returns, and also:

```json
{
  "claimed": true,
  "claim_code": "9f2c4e6a8b0d1f3a5c7e9b1d3f5a7c9e",
  "claim_expires_at": "2027-01-02T09:27:44-03:00",
  "attempt": 1,
  "id": 4821,
  "status": "completed",
  "client_reference": "conversation-7f3a",
  "answers": []
}
```

`answers` is empty here only to keep the example short.

When you do not get it, `claimed` is `false`:

| `reason` | Meaning | What to do |
|---|---|---|
| `not_ready` | The interview is not completed or expired yet | Wait |
| `already_claimed` | Another process is working on it, until `claim_expires_at` | Nothing. Check again after that time |
| `finished` | The work is done | Nothing |

## Rules of a claim

- A claim lasts 15 minutes. After that, another process can take it.
- `attempt` greater than 1 means that somebody claimed it before and did not finish. Check what was already done.
- A process can stop after it acts and before it calls `finish_interview_request`. Use the interview `id` as the idempotency key of your action.
- `finish_interview_request` still works after the 15 minutes, unless another process has taken the claim. You can repeat it with the same `claim_code`.
- `release_interview_request` lets another process claim the interview at once. It does not send the webhook again.
- The error `invalid_claim` means that this `claim_code` no longer holds the interview.

## LangGraph and Google ADK

These repositories have complete agents that pause, survive a restart and resume with the answers:

- [LangGraph](https://github.com/InputLayer-Agentic-Tools/input-layer-langgraph-demo), with `interrupt()`, a checkpointer and `Command(resume=...)`
- [Google ADK](https://github.com/InputLayer-Agentic-Tools/input-layer-adk-demo), with `LongRunningFunctionTool` or `RequestInput`

In LangGraph, a node runs again from its first line when it resumes. Create the interview in one node and call `interrupt()` in the next one, or the interview is created twice.

```python
from langgraph.types import interrupt


def create_interview(state: dict, config: dict) -> dict:
    created = call_tool(
        "create_interview_request",
        {
            "title": "Supplier registration",
            "questions": state["questions"],
            "client_reference": config["configurable"]["thread_id"],
        },
    )
    return {"interview_id": created["id"], "interview_url": created["interview_url"]}


def wait_for_person(state: dict) -> dict:
    answers = interrupt({"interview_id": state["interview_id"], "url": state["interview_url"]})
    return {"answers": answers}
```
