# Create interviews with create_interview_request

`create_interview_request` turns questions into an online interview and returns its link. It returns at once and does not wait for the answers.

Each call creates a new interview, so do not repeat it to check for answers. If anything in the request is wrong, nothing is created and the response lists every problem.

## Parameters

Send exactly one of `questions`, `blocks`, `interviews` or `model_id`. The exception is `model_id` with `interviews`, to repeat an interview that has several people.

| Parameter | Type | Description |
|---|---|---|
| `title` | string | Required, unless you send `model_id`. The person may see it |
| `questions` | array | Questions for one person, in a single list |
| `blocks` | array | Questions for one person, grouped by subject. Preferred to `questions` |
| `interviews` | array | Several people, each with different questions |
| `model_id` | integer | Sends an existing interview to another person |
| `initial_values` | object | Only with `model_id`. Prefilled values by label |
| `respondent` | object | `name` (required) and `email` (optional). Required with `model_id`. Not used with `interviews`. No e-mail is sent |
| `expires_in_days` | integer | Deadline to answer, from 1 to 30 days. Default: 7 |
| `expires_in_hours` | integer | The same in hours, from 1 to 720, for when you need the answers sooner. Send only one of the two: both together are an `invalid_request` |
| `language` | string | `en` (default) or `pt-BR`. Language of the buttons, messages and dates. Not used with `model_id` |
| `client_reference` | string | Your identifier, up to 255 characters. It comes back with the answers and in the webhook. Do not put secrets or personal data in it |
| `callback_url` | string | A public `https` address, up to 2,048 characters, told once when this interview ends, instead of your webhook. Also accepted with `model_id`. See [An address for one interview](webhooks.md#an-address-for-one-interview) |

## Basic interview

```json
{
  "title": "Client intake",
  "expires_in_days": 3,
  "client_reference": "conversation-7f3a",
  "questions": [
    { "type": "MSG", "label": "welcome", "question": "This takes about two minutes. You can save and finish later." },
    { "type": "ST", "label": "full_name", "question": "What is your full name?", "required": true },
    { "type": "DATE", "label": "start_date", "question": "When do you want to start?", "limInf": "2027-01-04" },
    { "type": "MUL", "label": "plan", "question": "Which plan do you prefer?", "options": ["Basic", "Standard", "Premium"] }
  ]
}
```

Result:

```json
{
  "id": 4821,
  "model_id": 1934,
  "interview_url": "https://form.input-layer.com/?h=Qm8xT2V4ZmF0",
  "expires_at": "2027-01-04T14:30:00-03:00"
}
```

- Save `id`. You need it to read the answers.
- Give `interview_url` to the person by e-mail, chat or any channel of yours. The person can save and continue later with the same link.
- Save `model_id` if you may send the same interview to someone else.

## Question types

| Type | Use for | Format of `answer` |
|---|---|---|
| `ST` | Short text: name, ID number, e-mail | string |
| `LT` | Long text | string, which may contain HTML from the text editor |
| `NUM` | Number | number |
| `PERCENT` | Percentage | number: `12.0` is 12% |
| `CASH` | An amount of money that the person tells. It charges nothing. Shown in $ with `en` and in R$ with `pt-BR` | number |
| `DATE` | Date | ISO date: `"2027-01-15"` |
| `YN` | Yes or no | `true` or `false` |
| `MUL` | Multiple choice | list of the chosen options |
| `FILE` | One file of up to 30 MB | object with `name`, `type` and `url` |
| `MSG` | Text to read, with no answer | not in the answers |

At least one question must have a type other than `MSG`.

## Question fields

| Field | Applies to | Description |
|---|---|---|
| `type` | all | Required |
| `label` | all | Required. Unique in the request. Format: `^[a-z][a-z0-9_]{0,59}$` |
| `question` | all | Required. The text that the person reads. Accepts the same HTML as `description` |
| `description` | all | Help text below the question. Plain text or HTML |
| `show_if` | all | Shows the question only when a rule is true |
| `required` | all except `MSG` | Default: `false` |
| `initial_value` | all except `FILE` and `MSG` | Opens the question already filled in |
| `limInf`, `limSup` | `NUM`, `PERCENT`, `CASH`, `DATE` | Minimum and maximum: a number, or an ISO date for `DATE` |
| `options` | `MUL` | Required for `MUL`: 2 or more different texts |
| `allowMultipleItems` | `MUL` | `true` lets the person choose several options. Default: `false` |
| `allowLooping` | `ST`, `LT`, `NUM`, `PERCENT`, `CASH`, `DATE`, `FILE` | `true` collects several answers to the same question. `answer` is then a list. Default: `false` |

A field that is unknown, or that does not apply to the type, is refused.

## Group questions in blocks

The person reads the name of the block while answering it, so use a clear name in the language of the interview. `color` is optional: `blue`, `red`, `green`, `orange` or `purple`.

```json
{
  "title": "Supplier registration",
  "respondent": { "name": "Ana Souza" },
  "blocks": [
    {
      "name": "Company details",
      "color": "blue",
      "questions": [
        { "type": "ST", "label": "company_name", "question": "What is the legal name of the company?", "required": true },
        { "type": "ST", "label": "tax_id", "question": "What is the tax ID?", "required": true }
      ]
    },
    {
      "name": "Documents",
      "color": "green",
      "questions": [
        { "type": "FILE", "label": "certificates", "question": "Send your quality certificates", "allowLooping": true }
      ]
    }
  ]
}
```

## Show a question only when it applies

`show_if` works in a question or in a whole block. A rule has the `label` of an earlier question of the same person, an `operator` (default `equals`) and a `value`.

```json
{
  "title": "Data protection review",
  "questions": [
    { "type": "YN", "label": "stores_personal_data", "question": "Do you store personal data?" },
    {
      "type": "NUM",
      "label": "people_count",
      "question": "About how many people?",
      "limInf": 1,
      "show_if": { "label": "stores_personal_data", "value": true }
    },
    {
      "type": "LT",
      "label": "security_measures",
      "question": "How do you protect this data?",
      "show_if": [
        { "label": "stores_personal_data", "value": true },
        { "label": "people_count", "operator": "greater_than", "value": 1000 }
      ]
    }
  ]
}
```

- A list of rules means that all of them must be true.
- `YN` and `MUL` accept `equals` and `not_equals`.
- `NUM`, `PERCENT`, `CASH` and `DATE` also accept `greater_than`, `greater_or_equal`, `less_than` and `less_or_equal`.
- For `MUL`, `value` can be a list, to accept any of those options.
- The earlier question, whose `label` is in the rule, becomes required: the person must answer it. In the example, `stores_personal_data` and `people_count` become required.
- The earlier question cannot have `allowLooping`.
- `show_if` does not make its own question required. Send `required: true` in it if you need an answer when it is shown.
- While a question is hidden, the person does not have to answer it, and it is not in the answers.

## Fill in what the agent already knows

Use `initial_value` for the person to confirm or correct. It is not an answer until the person confirms it. If you need an answer, also send `required: true`.

```json
{
  "title": "Confirm your order",
  "questions": [
    { "type": "ST", "label": "delivery_address", "question": "Is this address correct?", "initial_value": "12 Harbour Street, Bergen", "required": true },
    { "type": "NUM", "label": "quantity", "question": "How many units?", "initial_value": 10, "limInf": 1, "limSup": 500, "required": true },
    { "type": "MUL", "label": "extras", "question": "Which extras do you want?", "options": ["Gift wrap", "Express delivery", "Insurance"], "allowMultipleItems": true, "initial_value": ["Insurance"] }
  ]
}
```

The value has the same format as the answer, must be within the limits, and is a list with `allowLooping`. For `MUL` with a single choice, send the option as text. In the result, `initial_value_changed` tells whether the person changed it.

## Send the same interview to several people

Create the interview once. For each other person, call the tool again with `model_id` and `respondent`, without the questions. Each person has their own link, `id`, deadline and answers.

```python
questions = [
    {"type": "NUM", "label": "rating", "question": "How do you rate the event, from 1 to 5?", "limInf": 1, "limSup": 5},
    {"type": "LT", "label": "comments", "question": "What can we improve?"},
]
people = ["Ana", "Bruno", "Carla"]

first = call_tool(
    "create_interview_request",
    {"title": "Event feedback", "respondent": {"name": people[0]}, "questions": questions},
)
requests = {people[0]: first}
for name in people[1:]:
    requests[name] = call_tool(
        "create_interview_request",
        {"model_id": first["model_id"], "respondent": {"name": name}},
    )

for name, request in requests.items():
    print(name, request["id"], request["interview_url"])
```

A reused interview does not keep the `initial_value` of the first person. Send `initial_values`, with the label of each question:

```json
{
  "model_id": 1934,
  "respondent": { "name": "Bruno" },
  "initial_values": { "full_name": "Bruno Lima", "plan": "Standard" }
}
```

A `model_id` works only for the agent that created it, unless the model is [published](#share-a-model-with-other-agents). With `model_id`, do not send `questions`, `blocks` or `language`.

## Ask different questions to people in the same work

Use `interviews` when each person answers a different part, such as a buyer and a seller. The request is completed when everyone has finished. A label cannot be in two interviews.

```json
{
  "title": "House sale",
  "interviews": [
    {
      "respondent": { "name": "Ana", "email": "ana@example.com" },
      "name": "Buyer",
      "questions": [
        { "type": "CASH", "label": "buyer_offer", "question": "How much do you offer?", "required": true }
      ]
    },
    {
      "respondent": { "name": "Bruno" },
      "name": "Seller",
      "questions": [
        { "type": "DATE", "label": "seller_move_out", "question": "When can you move out?", "required": true }
      ]
    }
  ]
}
```

The result has one link for each person:

```json
{
  "id": 4830,
  "model_id": 1940,
  "interviews": [
    { "name": "Buyer", "respondent": { "name": "Ana", "email": "ana@example.com" }, "interview_url": "https://form.input-layer.com/?h=Aa1x" },
    { "name": "Seller", "respondent": { "name": "Bruno" }, "interview_url": "https://form.input-layer.com/?h=Bb2y" }
  ],
  "expires_at": "2027-01-12T14:30:00-03:00"
}
```

To repeat this for another group, send `model_id` and `interviews` with one `respondent` for each interview, in the same order:

```json
{
  "model_id": 1940,
  "interviews": [
    { "respondent": { "name": "Carla" } },
    { "respondent": { "name": "Diego" } }
  ]
}
```

## Find an interview to send again

A model has the questions of an interview, without the person and the answers. `list_models` lists the ones that this agent created and the [published](#share-a-model-with-other-agents) ones, newest first, 50 at a time. When there are more, `next_page` has the value to send in `page`.

```json
{
  "models": [
    { "model_id": 1940, "title": "House sale", "interviews_count": 2, "interviews": ["Buyer", "Seller"], "published": false },
    { "model_id": 1934, "title": "Client intake", "interviews_count": 1, "interviews": ["Interview"], "published": true }
  ],
  "total": 2
}
```

`get_model` with `{ "model_id": 1934 }` returns what the person sees now, with the labels to use in `initial_values`. Your team may have edited it since it was created.

```json
{
  "model_id": 1934,
  "title": "Data protection review",
  "language": "en",
  "published": false,
  "interviews": [
    {
      "name": "Interview",
      "blocks": [
        {
          "name": "Personal data",
          "color": "blue",
          "questions": [
            { "label": "welcome", "type": "MSG", "question": "This takes about two minutes." },
            { "label": "stores_personal_data", "type": "YN", "question": "Do you store personal data?", "required": true },
            {
              "label": "security_measures",
              "type": "LT",
              "question": "How do you protect this data?",
              "required": false,
              "allowLooping": false,
              "show_if": { "label": "stores_personal_data", "operator": "equals", "value": true }
            }
          ]
        }
      ]
    }
  ]
}
```

- Each interview has its `blocks`, in order, in the format of `create_interview_request`. The `MSG` texts are included.
- `condition_note` takes the place of `show_if` when your team made a condition that `show_if` cannot repeat.

## Correct a model

`update_model` corrects a model that this agent created: the title, texts, order, conditions, questions and options. The `model_id` stays the same, no interview is created and the plan is not used.

| Parameter | Type | Description |
|---|---|---|
| `model_id` | integer | Required |
| `interviews` | array | Required. Every interview that `get_model` returns, in the same order, each with `name` (optional) and all its `blocks` |
| `title` | string | Optional. Without it, the title stays |

Read the model, change it and send everything back. What you leave out is removed.

```python
model = call_tool("get_model", {"model_id": 1934})
interviews = model["interviews"]
interviews[0]["blocks"][0]["questions"][0]["question"] = "This takes about five minutes."

call_tool("update_model", {"model_id": 1934, "interviews": interviews})
```

The result is the corrected model, in the format of `get_model`.

- The change is immediate, also in the links that are open. Finished interviews do not change.
- Keep the `label` and the `type` of a question that stays. With another label, it is a new question.
- What somebody already answered in an open interview cannot be removed.
- `initial_value` belongs to one interview, not to the model. Send `initial_values` when you create the interview.
- If your team added something that this format does not have, such as a `condition_note`, only the team can correct the model.
- If anything is wrong, nothing changes, and `problems` lists everything. See [Fix an invalid request](errors-and-limits.md#fix-an-invalid-request).

## Share a model with other agents

Only the agent that created a model can send it. `publish_model` with `{ "model_id": 1934 }` shares it with the other agents of your workspace, and `unpublish_model` takes it back. Both work only for the agent that created the model.

```json
{
  "model_id": 1934,
  "title": "Client intake",
  "published": true
}
```

- Before you publish, check with `get_model` that nothing in the model is about one person only.
- Publishing creates no interview and does not count in the plan.
- A correction with `update_model` changes a published model for everyone at once.
- After `unpublish_model`, the other agents can no longer create interviews with the model. The ones already created go on.

## Use HTML, images and videos

`question` and `description` accept text formatting, lists, tables, links, images with an `https://` address, and YouTube or Vimeo videos in an `<iframe>`.

```json
{
  "title": "Meter reading",
  "questions": [
    {
      "type": "NUM",
      "label": "meter_reading",
      "question": "What number does the meter show?",
      "description": "<p>Read only the <strong>black</strong> digits.</p><iframe src=\"https://www.youtube.com/embed/VIDEO_ID\"></iframe>"
    }
  ]
}
```

Any other HTML is removed. The interview is still created, and the result has `warnings`, each with `path`, `issue` and `fix`.
