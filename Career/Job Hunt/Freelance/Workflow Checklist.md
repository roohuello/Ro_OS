---
tags:
  - career
  - job-hunt
  - freelance
created: Tue, 03-Nov-2026, 12:39 am
modified: Tue, 03-Nov-2026, 12:39 am
---
# Workflow Checklist

> [!note]
> Failure-first checklist for building production-ready automation workflows.

---

This is exactly the question that separates a hobbyist from someone clients trust.
Clients rarely complain because your automation "doesn't work." They complain because **it works only under ideal conditions**.
Professional automation developers think in terms of **failure scenarios**, not just happy paths.

## A Mental Model: Build Like Someone *Will* Break It

Every workflow should answer these questions:

**What if...?**
- What if this field is blank?
- What if the API is down?
- What if GPT returns garbage?
- What if the user clicks twice?
- What if the webhook gets called 100 times?
- What if Google Sheets is unavailable?
- What if the client changes the form?
- What if someone uploads the wrong file?
- What if a rate limit is hit?

If you haven't answered these, the workflow isn't finished.

## 1. Input Validation

Never trust incoming data.
Instead of assuming:
```javascript
Email exists
```
Check:
- Is it present?
- Is it actually an email?
- Is it empty?
- Is it duplicated?
Example:
Instead of
```javascript
Send Email
```
Do
```javascript
If email exists
      ↓
Validate email
      ↓
Send Email
Else
      ↓
Notify admin
```

## 2. Error Handling

Every external service fails eventually.
Examples:
- OpenAI timeout
- Gmail quota exceeded
- Google Sheets unavailable
- Airtable API error
- Slack outage
For every API call ask:

**What happens if this node fails?**
Good workflows have an alternate path.

```javascript
Try API
    ↓
Success
    ↓
Continue

Failure
    ↓
Log
Notify
Retry
```

## 3. Logging

This is the biggest beginner mistake.
If something breaks six months later...
Can you answer:
- What happened?
- When?
- Which customer?
- Which workflow?
- What input?
- What output?
If not, debugging becomes guesswork.
Log things like:
- timestamp
- workflow name
- execution ID
- user ID
- status
- error message

## 4. Retry Logic

Many failures are temporary.
Instead of
```javascript
API failed
↓

Stop
```
Do
```javascript
Retry

↓

Retry

↓

Retry

↓

Fail gracefully
```

## 5. Idempotency

**Idempotency — Prevent Duplicate Execution**
One of the hardest concepts — and one that impresses clients. If a webhook fires twice, your workflow should not create two invoices.

Imagine:
Customer presses Submit twice.
Without protection:
```javascript
Invoice created twice

Email sent twice

CRM updated twice
```
Professional workflows detect duplicates.
Example:
```javascript
Already processed?

↓

Yes

↓

Stop

↓

No

↓

Continue
```

## 6. Security

**Never Expose Secrets**
Never hardcode API keys, passwords, OAuth tokens, or webhook secrets. Use environment variables or your platform's credential manager.

Never expose:
- API keys
- passwords
- OAuth tokens
- webhook secrets
Never:
```javascript
Hardcode
OPENAI_API_KEY=...
```
Use environment variables or your automation platform's credential manager.
Also:
- use HTTPS
- verify webhook signatures when supported
- give the least privilege necessary (don't use admin accounts if read-only access is enough)

## 7. AI Validation

**Never Trust an LLM Blindly**
Always validate JSON, required fields, and confidence before acting on AI output. If validation fails, stop — don't continue.

Bad:
```javascript
GPT

↓

Send Email
```
Better:
```javascript
GPT

↓

Validate JSON

↓

Required fields exist?

↓

Confidence acceptable?

↓

Send Email
```
If GPT returns invalid JSON...
Don't continue.

## 8. Human Approval

Some automations shouldn't be fully automatic.
Examples:
- sending invoices
- sending contracts
- deleting records
- issuing refunds
- sending marketing emails
Instead:
```javascript
Generate draft

↓

Human approves

↓

Execute
```

## 9. Edge Cases

Every workflow should have a written list.
Example:
Lead form automation
Happy path:
- name
- email
- phone
Edge cases:
- no email
- fake email
- duplicate email
- phone missing
- special characters
- emoji
- 10 MB attachment
- 500 MB attachment
- OpenAI unavailable
- CRM unavailable
Think of them before your client does.

## 10. Notifications

Don't silently fail.
If something important breaks:
Send:
- Slack message
- Email
- Discord
- SMS (if critical)
Example:
```javascript
Workflow failed

↓

Slack

↓

Error details

↓

Execution link
```

## 11. Documentation

Clients love documentation.
Document:
- purpose
- trigger
- inputs
- outputs
- credentials used
- dependencies
- recovery steps
If you disappear, someone else should still understand the workflow.

## 12. Testing

Never test only once.
Test:
- valid input
- blank input
- duplicate input
- invalid input
- huge input
- missing file
- expired token
- API unavailable
If you only test the happy path, you'll miss the cases that often matter most in production.

## Pre-Delivery Checklist

**Pre-Delivery Checklist**
Before telling a client a workflow is "done," verify every item.

- [ ] Does it validate inputs?
- [ ] Does every external API call have error handling?
- [ ] Can I debug it from logs?
- [ ] Does it prevent duplicate processing?
- [ ] Are secrets stored securely?
- [ ] Does it recover from temporary failures?
- [ ] Does it handle invalid AI responses?
- [ ] Does it notify someone when it fails?
- [ ] Is it documented?
- [ ] Have I tested edge cases, not just the happy path?

## One Habit That Will Accelerate Your Growth

**Break Your Own Workflow First**
After finishing each automation, spend **15 minutes trying to break your own workflow** before handing it over.

Ask questions like:
- "What if the client enters an emoji in this field?"
- "What if the API takes 30 seconds to respond?"
- "What if this webhook is triggered twice?"
- "What if the spreadsheet column gets renamed?"
- "What if the AI returns an empty string instead of JSON?"
The more ways you can intentionally break your own automation, the fewer surprises your client will encounter. Over time, you'll start anticipating these scenarios while designing the workflow rather than discovering them after deployment. Given your background in computer engineering and your goal of specializing in AI automation, developing this "failure-first" mindset will likely become one of your strongest differentiators.
