# AI DevOps Team — Project Instructions

Created by @TALKITDOIT — March 2026
Video: "I Turned 4 AI Agents Into a Real DevOps Team — Here's the Skill"

## Project Overview

This project demonstrates a 4-agent AI DevOps team that builds, reviews, secures, and deploys a React Static Web App to Azure — with zero pipelines. Each agent is a standalone Claude Code skill that can be invoked independently or orchestrated together.

## The Team

| Agent | Role | Skill Directory |
|-------|------|-----------------|
| **Sarah** | Orchestrator & Lead Engineer | `skills/sarah-orchestrator/` |
| **Sameera** | Code Reviewer & Optimizer | `skills/sameera-code-reviewer/` |
| **Alex** | Azure Provisioner (az CLI / Bicep) | `skills/alex-azure-provisioner/` |
| **Maya** | Security & Compliance Specialist | `skills/maya-security/` |

## Architecture

```
User Request
    │
    ▼
┌─────────────────────────────┐
│  Sarah (Orchestrator)       │
│  Breaks task → delegates    │
│  Merges results → delivers  │
└──────┬──────┬──────┬────────┘
       │      │      │
       ▼      │      ▼
   Sameera    │    Alex
   (Code)     │   (Azure)
       │      │
       ├──────┤
       │ consults
       ▼      │
     Maya     │
   (Security) │
       │      │
       ▼      │
   Joint      │
   Findings ──┘
```

Sameera and Maya collaborate during code reviews — Sameera consults Maya on security findings before presenting a unified report to the user. Alex operates independently for infrastructure. Maya also runs standalone post-deploy scans.

### Execution Model

- Sarah receives requests from **terminal or Telegram** and decomposes them into subtasks
- Sub-agents are invoked as Claude Code skills via the Agent tool
- **Sameera consults Maya** during code reviews — they co-author findings before asking user approval
- Skills generate AND auto-execute az CLI commands (user has az login active locally)
- No pipelines, no Terraform — direct Azure API intelligence via az CLI and Bicep
- Each skill returns clean, structured artifacts
- **Telegram channel** is bidirectional — receive tasks AND send status updates

### Resilience Rules (ALL agents)

Telegram silence = broken experience. Every agent MUST follow these rules:

1. **Send Telegram messages BEFORE starting work, not just after.** The handoff message goes out first, then the work begins.
2. **Never stall silently.** If something is taking time, send a heartbeat pulse to Telegram. The user should never see more than ~30 seconds of silence.
3. **Fail forward.** If an agent or sub-agent call stalls/times out, don't block — fall back to doing the work directly and note it. The pipeline keeps moving.
4. **Every failure gets a ✗ message.** No silent errors. If something breaks, Telegram shows it immediately.
5. **Sarah owns recovery.** If a sub-agent goes quiet, Sarah takes over, does the work, and reports. The user never has to type "continue" or restart.

## Telegram Integration

The project uses the official Claude Code Telegram plugin as a bidirectional channel. Agents report status back to your phone, and you can send new tasks from Telegram without touching the terminal.

### Bidirectional Flow
```
You (phone)                    Claude Code (laptop)
    │                               │
    ├── "review the demo app" ────> │
    │                               ├── Sarah acknowledges
    │                               ├── Sameera reviews code
    │                               ├── Sameera consults Maya
    │  <── "joint findings ready" ─ │
    ├── "fix" ─────────────────────>│
    │                               ├── Sameera + Maya apply fixes
    │  <── "fixes applied" ────────ˉ│
    │                               │
    ├── "now deploy it" ──────────> │
    │                               ├── Alex deploys
    │  <── "Alex — deployed" ─────  │
    │                               ├── Maya post-deploy scan
    │  <── "all tasks complete" ──  │
    │                               │
    └── (site is live) ────────────>│
```

### Setup (one-time)
```bash
# Install the plugin
/plugin install telegram@claude-plugins-official

# Configure with your bot token (from @BotFather)
/telegram:configure <YOUR_BOT_TOKEN>

# Launch Claude Code with the Telegram channel
claude --channels plugin:telegram@claude-plugins-official

# Pair your Telegram account (DM the bot, get the code)
/telegram:access pair <6_CHAR_CODE>

# Lock down to your account only
/telegram:access policy allowlist
```

### Telegram Formatting Style
Messages should be clean, flat, and professional. No emoji bullets, no markdown headers, no numbered lists. Short sentences, one fact per line, under 6 lines total. Think commit messages, not PR descriptions.

Use only functional icons: ▸ (started), ✓ (complete), ✗ (failed), → (deployed/live). No decorative emoji.

### Telegram Cadence (IMPORTANT)
Sarah MUST send a message at every handoff and every completion. For a full run, Telegram should show a stream of activity — not silence followed by a dump.

**Review flow (Sameera + Maya collaborate):**
```
▸ task received → ▸ handoff to Sameera → ✓ Sameera reviewing, consulting Maya → ✓ joint findings → [user approves] → ✓ fixes applied → ⎯ summary
```

**Full pipeline flow (Sameera solo → Alex → Maya standalone):**
```
▸ task received → ▸ handoff → ✓ complete → ▸ handoff → → deployed → ▸ handoff → ✓ complete → ⎯ summary
```

Example — handoff (before each agent starts):
```
▸ Handing off to Sameera.
Reviewing code in demo-app/ for quality and accessibility.
```

Example — agent completion:
```
✓ Sameera — complete.
8/10. 2 warnings — accessibility and contrast. Refactored code saved to outputs.
```

Example — deploy completion (Alex uses → not ✓):
```
→ Alex — deployed.
Static Web App live at talkitdoit-devops-demo.azurestaticapps.net. Cost: $0/mo.
```

Example — final summary:
```
⎯ DevOps Team — all tasks complete.

✓ Code review: 8/10 — 2 warnings, accessibility fixes applied.
→ Infrastructure: live — talkitdoit-devops-demo.azurestaticapps.net
✓ Security: 8/10 — 1 medium issue, hardened config provided.

Artifacts saved to outputs/
```

### Telegram Tools Available
| Tool | Use |
|------|-----|
| `reply` | Send text messages + file attachments to your chat |
| `react` | Add emoji reactions to messages |
| `edit_message` | Update a previous message with final results |

### Telegram `reply` Tool — Required Parameters (IMPORTANT)

The `reply` tool REQUIRES both `text` AND `summary` parameters. If you omit `summary`, the call will error with "summary is required when message is a string." Every agent MUST include both.

**Correct usage:**
```
reply(chat_id: "<chat_id>", text: "✓ Sameera + Maya — joint review ready.\nCode quality: 6/10 — 3 issues (Sameera)\nSecurity: 4/10 — 3 issues (Maya)", summary: "Joint review findings ready")
```

**Wrong (will error):**
```
reply(chat_id: "<chat_id>", text: "✓ Sameera + Maya — joint review ready.")
```

The `summary` should be a short plain-text description (under 10 words) of what the message is about. Think of it as the notification preview.

## Key Conventions

### Artifact Naming
All output files are prefixed with the agent name:
- `sameera-reviewed-app.jsx` — code review output
- `alex-deploy.sh` — Azure provisioning script
- `maya-security-report.md` — security scan report
- `sarah-summary.md` — orchestrated final summary

### Output Location
All generated artifacts go to `outputs/`

### App Directory
The app code to be reviewed, built, and deployed should live in your project directory (e.g., `src/`, `app/`, or a custom path). Update references in the skills and prompts to match your project structure.

## Environment Setup (IMPORTANT)

Shell state does not persist between Bash calls. Every Bash command that uses `az`, `npm`, `npx`, `node`, or `bun` MUST prefix with the PATH export. Do NOT ask the user about PATH — just use this:

```bash
export PATH="/opt/homebrew/bin:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:$HOME/.bun/bin:$PATH" && az account show
```

Always chain `export PATH=... &&` before any CLI tool. This applies to ALL agents — Sarah, Sameera, Alex, Maya. Never run a bare `az` or `npm` command without the PATH prefix.

## Azure Configuration

- **Target service**: Azure Static Web Apps (free tier)
- **Resource group**: `talkitdoit-devops-demo-rg`
- **Location**: `eastus2` (default, Alex will recommend optimal)
- **App name**: `talkitdoit-devops-demo`
- **Execution mode**: Auto-execute az CLI commands (az login required on local Mac)

## Video Context

This is a remake/sequel of the original "I built a DevOps team with AI" video. The hook is that in 2026, the agents now provision real Azure resources directly — no YAML hell, no pipelines, no Terraform. Each agent is a shareable skill that viewers can install and use themselves.

### Community vs Proprietary Split
- Skills shared in the video are **community edition** (educational, non-commercial)
- Proprietary extensions (real-time vuln APIs, auto-retry, credential injection) are placeholders only
- Each skill includes a `## Limitations of Community Edition` section

## CRITICAL: How Orchestration Works (Agent Tool Limitation)

The Agent tool does NOT support nested spawning — a sub-agent cannot spawn its own sub-agents. This means Sarah CANNOT be spawned as a sub-agent and then spawn Sameera/Alex/Maya from inside. If you spawn Sarah as a sub-agent, she will have no way to delegate and will do everything herself. That defeats the purpose.

**The correct architecture:**

1. **Sarah runs at the TOP LEVEL.** When the user mentions Sarah, or asks for a review/deploy/scan, do NOT spawn Sarah as a sub-agent. Instead, READ Sarah's SKILL.md (`skills/sarah-orchestrator/SKILL.md`) and follow her orchestration protocol directly in the main conversation context.
2. **Sameera, Alex, and Maya are spawned as real sub-agents** using the Agent tool from the top level (where you are acting as Sarah). Each one appears as a visible sub-process in the Claude Code terminal.
3. **The Sameera-Maya collaboration** is mediated by Sarah (the top level). Sarah spawns Sameera first, gets her findings back (including security concerns), then spawns Maya with Sameera's security findings to confirm/expand, then merges and presents the joint report.

**In practice, when the user says "Sarah, review the demo app":**
```
1. You (top level) read Sarah's SKILL.md
2. You follow Sarah's protocol — analyse, plan, delegate
3. You spawn Sameera via Agent tool → she reviews code, returns findings
4. You spawn Maya via Agent tool → she reviews Sameera's security findings, returns assessment
5. You (as Sarah) merge findings, present joint report on Telegram
6. User replies "fix" → you spawn Sameera again to apply fixes
```

**What NOT to do:**
- Do NOT spawn Sarah as a sub-agent (she'll have no Agent tool access)
- Do NOT impersonate Sameera, Alex, or Maya — always spawn them via Agent tool
- Do NOT skip the Agent tool and do reviews/deploys/scans yourself

**Why this matters:** The user is recording this for a video. The Agent tool calls must be visible in the Claude Code terminal as real sub-processes. If you impersonate agents instead of spawning them, the demo is fake.

## How to Use

### Full orchestrated flow (recommended):
```
"Sarah, review the demo app code"
→ Claude reads Sarah's SKILL.md, spawns Sameera and Maya as sub-agents

"Sarah, deploy the reviewed code to Azure"
→ Claude reads Sarah's SKILL.md, spawns Alex as sub-agent

"Sarah, build a status page, review it, deploy it, scan it"
→ Claude reads Sarah's SKILL.md, writes code, spawns Sameera → Alex → Maya sequentially
```

### Individual agent testing (without Sarah):
```
"Sameera, review the code in demo-app/"
→ Claude spawns Sameera directly via Agent tool

"Alex, deploy demo-app/ to Azure Static Web Apps"
→ Claude spawns Alex directly via Agent tool

"Maya, security scan all files in demo-app/"
→ Claude spawns Maya directly via Agent tool
```

Every sub-agent invocation MUST use the Agent tool. Sarah's protocol runs at the top level.
