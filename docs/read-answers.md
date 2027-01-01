# Read answers with get_interview_request

`get_interview_request` returns the status of an interview and, at the end, the answers. It changes nothing, so you can call it as often as your request limit allows.

Its only parameter is `id`, which `create_interview_request` returned.

## Status

| `status` | Meaning | What to do |
|---|---|---|
| `pending` | No answers yet | Wait, or remind the person through your channel |
| `in_progress` | The person saved to finish later, or not everyone has finished | Wait |
| `completed` | Everyone finished | Read `answers` |
| `expired` | The deadline passed before everyone finished, or the model of the interview was deleted | Read the `answers` of who finished. Create another request if you still need the rest |
| `canceled` | You or your team canceled the interview | Stop waiting. `answers` has the ones of who finished |

## Completed interview

```json
{
  "id": 4821,
  "title": "Client intake",
  "status": "completed",
  "expires_at": "2027-01-04T14:30:00-03:00",
  "client_reference": "conversation-7f3a",
  "completed_at": "2027-01-02T09:12:44-03:00",
  "answers": [
    { "label": "full_name", "question": "What is your full name?", "type": "ST", "answer": "Alex Sample", "text": "Alex Sample" },
    { "label": "start_date", "question": "When do you want to start?", "type": "DATE", "answer": "2027-01-15", "text": "January 15, 2027" },
    { "label": "plan", "question": "Which plan do you prefer?", "type": "MUL", "answer": ["Standard"], "text": "Standard" }
  ]
}
```

- `answer` has the value in the format of its type. See [Question types](create-interviews.md#question-types).
- `text` has the same answer written out in the language of the interview.
- `MUL` always gives a list, also with a single choice.
- With `allowLooping`, `answer` is a list with every answer.
- `initial_value_changed` appears when the question opened with a value: `true` if the person changed it, `false` if they confirmed it.
- Optional questions left blank, hidden questions and `MSG` texts are not in `answers`.

## Read answers by label

Use the label, not the position. A missing label means that the question was not answered.

```python
interview = call_tool("get_interview_request", {"id": 4821})
if interview["status"] == "completed":
    answers = {item["label"]: item["answer"] for item in interview["answers"]}
    name = answers["full_name"]
    start = answers.get("start_date")  # optional question: may be None
```

## Wait for the answers by polling

A person can take days, so save the `id` and check from a scheduled job. Do not keep a model or a request open. For a faster reaction, use a [webhook](webhooks.md).

```python
import time


def wait_for_answers(interview_id: int, seconds: int = 60) -> dict:
    while True:
        interview = call_tool("get_interview_request", {"id": interview_id})
        if interview["status"] in ("completed", "expired", "canceled"):
            return interview
        time.sleep(seconds)
```

Check the status of the result: only `completed` means that everyone answered.

## Download files

The answer of a `FILE` question has a `url` that opens without a login and expires within an hour. Download the file soon, or call `get_interview_request` again for a new `url`.

```json
{
  "label": "certificates",
  "question": "Send your quality certificates",
  "type": "FILE",
  "answer": [
    { "name": "iso-9001.pdf", "type": "application/pdf", "url": "https://..." }
  ],
  "text": "iso-9001.pdf"
}
```

This question has `allowLooping`, so `answer` is a list. Without it, `answer` is a single object.

```python
from pathlib import Path

import httpx

interview = call_tool("get_interview_request", {"id": 4821})
for item in interview.get("answers", []):
    if item["type"] != "FILE":
        continue
    files = item["answer"] if isinstance(item["answer"], list) else [item["answer"]]
    for number, file in enumerate(files):
        content = httpx.get(file["url"], follow_redirects=True).raise_for_status().content
        # The person chose the file name: keep only its last part.
        Path(f"{item['label']}-{number}-{Path(file['name']).name}").write_bytes(content)
```

## See who finished

When you name the people, `interviews` shows who has finished. This also happens with a single `respondent`.

```json
{
  "id": 4830,
  "title": "House sale",
  "status": "in_progress",
  "expires_at": "2027-01-12T14:30:00-03:00",
  "interviews": [
    { "name": "Buyer", "respondent": { "name": "Ana", "email": "ana@example.com" }, "completed": true },
    { "name": "Seller", "respondent": { "name": "Bruno" }, "completed": false }
  ]
}
```

## Expired interview

`partial: true` means that somebody did not finish. `answers` has only the answers of the people who finished, and may be empty. What a person saved without finishing is not included.

```json
{
  "id": 4830,
  "title": "House sale",
  "status": "expired",
  "expires_at": "2027-01-12T14:30:00-03:00",
  "interviews": [
    { "name": "Buyer", "respondent": { "name": "Ana", "email": "ana@example.com" }, "completed": true },
    { "name": "Seller", "respondent": { "name": "Bruno" }, "completed": false }
  ],
  "partial": true,
  "answers": [
    { "label": "buyer_offer", "question": "How much do you offer?", "type": "CASH", "answer": 250000.0, "text": "$ 250,000.00" }
  ]
}
```

The links no longer work after the deadline. To ask again, create another request.

## Cancel an interview

`cancel_interview_request` ends an interview that is `pending` or `in_progress`, when you no longer need the answers. Its only parameter is `id`. It cannot be undone.

```json
{
  "id": 4830,
  "status": "canceled",
  "canceled_at": "2027-01-06T10:05:21-03:00"
}
```

- The links stop working at once. InputLayer does not tell the people: warn who expects the interview.
- The interviews of who did not finish go back to your plan, in the period in which they were created.
- `get_interview_request` returns the status `canceled` with `canceled_at`, `partial` and the `answers` of who finished, in the same format as an expired interview.
- You can repeat the call: an interview that is already canceled is not an error.
- An interview that is completed or expired cannot be canceled. The error is [`cannot_cancel`](errors-and-limits.md#tool-errors).
