---
tags:
  - career
  - job-hunt
  - freelance
created: Tue, 03-Nov-2026, 12:39 am
modified: Tue, 03-Nov-2026, 12:39 am
---
# Projects

> [!note]
> Tracker for AI automation portfolio and personal projects.

---

## Project #1: Transcript-to-Proposal System

Personal client-securing tool: discovery call transcript → AI → proposal. Doubles as portfolio project #1.
**Source**: YouTube tutorial by Kuys RJ (aiautomation-ph) — "Convert Call Transcripts to Proposals Automatically (n8n + AI System)" ([https://www.youtube.com/watch?v=nh4shKB_ESw](https://www.youtube.com/watch?v=nh4shKB_ESw))
**Workflow**:
```javascript
Discovery call
    ↓
Transcript
    ↓
n8n
    ↓
GPT
    ↓
Structured proposal
    ↓
Send to client
```

**Why Build It**
- Automates the proposal bottleneck (VA Prep section 8)
- Dogfoods your own deliverable — the tool runs your own proposal pipeline
- Demo video doubles as social proof for client acquisition

**Build notes**:
- Stack: n8n + OpenAI (beginner stack from VA Prep section 2)
- Maps to VA Prep section 3 patterns: Meeting Notes / AI Email Assistant

**Harden per Workflow Checklist**
Before marking done, verify:
- [ ] Input validation (empty/invalid transcript)
- [ ] Error handling (API failures)
- [ ] Retry logic
- [ ] AI JSON validation
- [ ] Logging

**Deliverables**
- [ ] Workflow diagram
- [ ] Documentation
- [ ] Demo video (1–3 min)
- [ ] Handover guide / SOP

**Status**: planned
