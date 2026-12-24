# Ares: a personal AI assistant on WhatsApp

Ares is my personal AI assistant. I message it on WhatsApp like any other contact, and it answers in about 10 to 15 seconds.

It runs on [OpenClaw](https://github.com/openclaw/openclaw), an open-source AI assistant, with Claude as the model. **I didn't write OpenClaw.** My work was choosing the model, connecting WhatsApp, deciding who can reach it, capping the cost and fixing what broke. This repo is a write-up of those decisions, so there is no code or configuration in it.

**Status (December 2026):** live for one user, me. Chat works. Web search is not working yet (see [What broke](#what-broke)).

## How it works

```mermaid
flowchart TD
    A[Message on WhatsApp] --> B{From my number?}
    B -->|No| X[Blocked]
    B -->|Yes| C[OpenClaw on my laptop]
    S[Scheduled task set in the local dashboard] --> C
    C <-->|asks the model| D[Claude API]
    C --> R[Reply on WhatsApp]
```

## The decisions

| Decision | What I chose | Why |
|---|---|---|
| **Model** | Claude Sonnet through the API, after starting on a free local model (Qwen, 9B) | With the local model running, my 16 GB laptop sat at about 93% memory and replies were too slow to be useful |
| **Channel** | WhatsApp | It's the chat app I wanted to use, so there is no new app to open |
| **Who can message it** | An allowlist with one number: mine | An agent that can act on a computer should not take messages from strangers |
| **Who can manage it** | Scheduled tasks are set up from the dashboard. The WhatsApp chat has no owner rights | Chatting with the agent and administering it are kept separate |
| **Dashboard** | Reachable only from the laptop itself | The control panel is not exposed to the internet |
| **Cost** | Small prepaid credit, automatic top-up switched off | Spending stops when the credit runs out |

## What it may and may not do

- **May:** answer my messages, and run scheduled tasks that send me the result on WhatsApp.
- **May not:** take messages from anyone else.
- **Read-only by instruction:** its first scheduled task was told to look things up and report back, and to take no action. That is an instruction, not a technical lock, so tightening its permissions is on the list below.

## What broke

| Problem | What I did | Status |
|---|---|---|
| The local model was too slow | Moved to Claude through the API | Fixed |
| OpenClaw warned that my Node.js version needed a security upgrade | Upgraded it, then ran OpenClaw's deep security audit: 0 critical findings, 3 warnings reviewed | Fixed |
| Windows blocked the OpenClaw script in PowerShell | Used the `.cmd` version of the command instead of loosening the Windows script policy | Fixed |
| The first scheduled task delivered a result, but the web search tool failed with an HTTP 402 (payment required) error | Paused the task. Next: compare search providers and their cost | Open |

## Next

1. Get web search working.
2. Add a Monday briefing on payments regulation (PSD3, the EU anti-money-laundering rules, the AI Act) and the fintech market.
3. Cut the agent's permissions down to what those tasks need.

---

Set up and documented by [Samy Bosvy](https://github.com/SamyBosvy). My support, complaints and KYC tools are on [my profile](https://github.com/SamyBosvy).
