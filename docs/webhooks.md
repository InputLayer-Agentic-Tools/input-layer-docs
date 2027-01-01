# InputLayer webhooks

A webhook tells your server that an interview has ended. It is optional: without it, call `get_interview_request` from time to time.

## Set up the webhook

Open the agent at https://input-layer.com/app/agents, choose **Webhook** and save a public `https` address, without a user name or password in it. You get a signing secret, shown only once. Changing the address creates a new secret.

```bash
export INPUTLAYER_WEBHOOK_SECRET="..."
```

## Events

| Event | When |
|---|---|
| `interview_request.completed` | Everyone finished |
| `interview_request.expired` | The deadline passed before everyone finished. It arrives up to a few minutes after the deadline. It also arrives, before the deadline, when the model of the interview is deleted after somebody finished |
| `interview_request.canceled` | You or your team canceled the interview |

The notification has no answers. Read them with `get_interview_request` or `claim_interview_request`.

```json
{
  "event": "interview_request.completed",
  "data": {
    "interview_request_id": 4821,
    "status": "completed",
    "completed_at": "2027-01-02T09:12:44-03:00",
    "client_reference": "conversation-7f3a"
  }
}
```

`client_reference` is present only if you sent one. In the other two events, `completed_at` is `null`. `data` also has `expires_at` in `interview_request.expired`, and `canceled_at` in `interview_request.canceled`.

## An address for one interview

When a workflow waits for a single interview, send the address that resumes it as `callback_url` in `create_interview_request`.

```json
{
  "title": "Approve the budget",
  "callback_url": "https://workflows.example.com/resume/7f3a9c",
  "questions": [
    { "type": "YN", "label": "approved", "question": "Do you approve the budget?", "required": true }
  ]
}
```

| | Webhook of the agent | `callback_url` |
|---|---|---|
| **Use it for** | A server that handles every interview | A workflow that waits for one interview |
| **Where you set it** | In the client area, once | In each `create_interview_request` |
| **Signature** | `X-InputLayer-Signature` | None |

- It gets one notification, when the interview is completed, expired or canceled. The webhook of the agent does not get that one.
- It works without a webhook in the client area.
- The notification has the same body, without the answers. Read them with `get_interview_request`.
- It has no signature, so keep the address secret, and trust only what `get_interview_request` returns.
- It must be a public `https` address, without a user name or password. Otherwise, the interview is not created.

## Headers

| Header | Content |
|---|---|
| `X-InputLayer-Event` | Name of the event |
| `X-InputLayer-Delivery` | Id of the delivery. It is the same in every retry, so use it to discard duplicates |
| `X-InputLayer-Timestamp` | Time of sending, in Unix seconds |
| `X-InputLayer-Signature` | `sha256=` and the hexadecimal HMAC-SHA256 of `<timestamp>.<raw body>`, with your secret. Not sent to a `callback_url` |

## Receive and verify a webhook in Python

Verify the raw body, before you parse the JSON. Refuse old timestamps, so that nobody can send an old notification again.

```python
import hashlib
import hmac
import json
import os
import time

from fastapi import BackgroundTasks, FastAPI, HTTPException, Request

app = FastAPI()


def is_valid(body: bytes, timestamp: str, signature: str) -> bool:
    if not timestamp.isascii() or not timestamp.isdigit():
        return False
    if abs(time.time() - int(timestamp)) > 300:
        return False
    secret = os.environ["INPUTLAYER_WEBHOOK_SECRET"].encode()
    digest = hmac.new(secret, timestamp.encode() + b"." + body, hashlib.sha256).hexdigest()
    return hmac.compare_digest(f"sha256={digest}".encode(), signature.encode())


def handle_interview(interview_id: int) -> None:
    """Read the answers and continue your work here."""


@app.post("/inputlayer-webhook")
async def receive(request: Request, background: BackgroundTasks) -> dict:
    body = await request.body()
    timestamp = request.headers.get("X-InputLayer-Timestamp", "")
    signature = request.headers.get("X-InputLayer-Signature", "")
    if not is_valid(body, timestamp, signature):
        raise HTTPException(status_code=401, detail="Invalid signature")
    background.add_task(handle_interview, json.loads(body)["data"]["interview_request_id"])
    return {}
```

## Receive and verify a webhook in Node.js

```javascript
import crypto from "node:crypto";
import express from "express";

const app = express();

function isValid(body, timestamp, signature) {
  if (!/^\d+$/.test(timestamp) || Math.abs(Date.now() / 1000 - Number(timestamp)) > 300) return false;
  const digest = crypto
    .createHmac("sha256", process.env.INPUTLAYER_WEBHOOK_SECRET)
    .update(`${timestamp}.`)
    .update(body)
    .digest("hex");
  const expected = Buffer.from(`sha256=${digest}`);
  const received = Buffer.from(signature);
  return expected.length === received.length && crypto.timingSafeEqual(expected, received);
}

async function handleInterview(interviewId) {
  // Read the answers and continue your work here.
}

app.post("/inputlayer-webhook", express.raw({ type: "application/json" }), (req, res) => {
  const timestamp = req.get("X-InputLayer-Timestamp") ?? "";
  const signature = req.get("X-InputLayer-Signature") ?? "";
  if (!isValid(req.body, timestamp, signature)) return res.sendStatus(401);

  const { data } = JSON.parse(req.body.toString("utf8"));
  res.sendStatus(204);
  handleInterview(data.interview_request_id).catch(console.error);
});

app.listen(3000);
```

## Delivery and retries

- Answer with a 2xx status within 10 seconds, and do the work afterwards.
- A redirect counts as a failure.
- After a failure, InputLayer tries again, up to 8 attempts in a little more than an hour.
- After the last attempt, the notification is not sent again. Keep a scheduled check with `get_interview_request` for the interviews that are still open.
- The same notification can arrive more than once. See [Resume an agent safely](resume-agents.md).
