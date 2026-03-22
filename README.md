# AI DevOps Team — 4 Claude Code Skills That Deploy to Azure

Created by [@TALKITDOIT](https://youtube.com/@talkitdoit) — March 2026

Four AI agents that review, secure, and deploy your code to Azure — with zero pipelines. Each agent is a Claude Code skill you can drop into any project.

Video: **"I Turned 4 AI Agents Into a Real DevOps Team — Here's the Skill"**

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

## The Team

| Agent | Role | What they do |
|-------|------|-------------|
| **Sarah** | Orchestrator | Receives all requests, decomposes tasks, delegates to specialists, reports via Telegram |
| **Sameera** | Code Reviewer | Reviews code quality, performance, accessibility. Consults Maya on security findings |
| **Alex** | Azure Provisioner | Generates and auto-executes az CLI commands. Deploys to Azure Static Web Apps |
| **Maya** | Security Specialist | Scans code and infrastructure for vulnerabilities. Collaborates with Sameera on reviews |

## What Makes This Different

These aren't chatbots generating configs. They execute real commands, deploy real infrastructure, and talk to each other before coming back to you.

- **Sameera consults Maya** during code reviews — they co-author findings before asking for your approval
- **Alex auto-executes** az CLI commands against your real Azure subscription
- **Sarah recovers from failures** — if an agent stalls, she takes over and keeps the pipeline moving
- **Telegram integration** lets you send tasks from your phone and watch agents respond in real-time

## Prerequisites

- **Claude subscription** (Pro, Team, or Max) with [Claude Code](https://docs.anthropic.com/en/docs/claude-code) installed and authenticated
- **Azure account** with an active subscription — [create one free](https://azure.microsoft.com/en-us/free/)
- **Azure CLI** installed and logged in — [install guide](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli), then run `az login`
- **Node.js 18+** (for building your app)
- **Telegram account** (optional, for bidirectional phone control) — [download Telegram](https://telegram.org/)

## Setup

### 1. Copy the skills into your project

Clone this repo and copy the `skills/` directory and `CLAUDE.md` into your existing project:

```bash
git clone https://github.com/talkitdoit/i-deployed-to-azure-using-only-my-phone.git

# Copy into your project
cp -r i-deployed-to-azure-using-only-my-phone/skills/ your-project/skills/
cp i-deployed-to-azure-using-only-my-phone/CLAUDE.md your-project/CLAUDE.md
```

Or clone it as your starting point and add your own code:

```bash
git clone https://github.com/talkitdoit/i-deployed-to-azure-using-only-my-phone.git my-project
cd my-project
# Add your app code here
```

### 2. Update CLAUDE.md

Open `CLAUDE.md` and update these sections for your project:

- **Azure Configuration** — change the resource group name, app name, and location to match your setup
- **Demo App** — change the path to point at your app directory (e.g., `src/` instead of `demo-app/`)
- **Artifact Naming** — adjust if you want different output prefixes

### 3. Verify Azure CLI

```bash
az login
az account show
```

### 4. Run with Claude Code

```bash
claude
```

The `CLAUDE.md` file tells Claude about the team, the conventions, and the Telegram integration. It's picked up automatically.

### 5. Talk to Sarah

Sarah is the entry point for everything. Ask her in natural language:

```
Sarah, review my app code
```

```
Sarah, deploy the reviewed code to Azure
```

```
Sarah, review the code, fix any issues, deploy it, and run a security scan
```

She'll decompose the task, delegate to the right agents, and report back.

### 6. (Optional) Set up Telegram

Telegram lets you send tasks from your phone and watch agents collaborate in real-time. It's optional — everything works from the terminal without it.

Follow the official Telegram plugin setup guide:
**[Claude Code Telegram Plugin — Official Guide](https://github.com/anthropics/claude-plugins-official/blob/main/external_plugins/telegram/README.md)**

The short version: create a bot via @BotFather, install the plugin, configure it with your bot token, pair your account, and launch Claude Code with the Telegram channel. The guide walks through each step.

Once paired, send messages like `review my app code` from Telegram and watch the agents respond.

## What's in the Repo

```
├── CLAUDE.md                           # Project instructions (read by all agents)
├── skills/
│   ├── sarah-orchestrator/SKILL.md     # Orchestrator — delegates and coordinates
│   ├── sameera-code-reviewer/SKILL.md  # Code quality reviewer
│   ├── alex-azure-provisioner/SKILL.md # Azure infrastructure provisioner
│   └── maya-security/SKILL.md          # Security and compliance scanner
└── README.md
```

That's it. The skills are the product. Point them at your own codebase and infrastructure.

## How the Agents Collaborate

When you ask for a code review, this is what happens:

1. **Sarah** receives the request and hands off to Sameera
2. **Sameera** reviews the code for quality, performance, and accessibility
3. Sameera spots security-related issues and **consults Maya** before presenting findings
4. **Maya** reviews the same files independently, confirms/expands Sameera's security findings
5. Sameera presents **joint findings** on Telegram — attributed to each agent
6. **You approve** by replying "fix"
7. Both agents' fixes get applied together

Two agents discussing the same code from different angles, then asking for your sign-off.

## Example Telegram Flow

```
▸ Sarah — new task received.
Code review requested. Delegating to Sameera.

▸ Handing off to Sameera.
Reviewing code for quality and security.

✓ Sameera — code review complete.
Found 3 code quality issues + 2 potential security concerns.
▸ Consulting Maya on security findings.

✓ Sameera + Maya — joint review ready.
Code quality: 6/10 — 3 issues (Sameera)
Security: 4/10 — 3 issues (Maya)
Hardcoded API key exposed in source — Maya
No keyboard accessibility on interactive cards — Sameera
Reply "fix" to apply all changes, or "skip" to continue as-is.
```

You reply **fix**:

```
▸ Sameera + Maya — applying fixes now.

✓ Sameera + Maya — fixes applied.
Code fixes saved to outputs/
```

## Customizing

**Different cloud provider?** Replace Alex's skill with your own provisioner (AWS, GCP, etc.). Sarah's orchestration pattern stays the same — just update the delegation triggers.

**Different stack?** Sameera and Maya work on any codebase — React, Python, Go, whatever. Update the file paths in CLAUDE.md.

**Don't need Telegram?** Skip step 6. Everything works from the terminal.

**Want to add agents?** Create a new `skills/your-agent/SKILL.md`, define the role and protocol, and add the agent to Sarah's sub-agent roster in her SKILL.md.

## Community Edition

These skills are the **community edition** — free for educational and non-commercial use. Each skill includes a "Limitations of Community Edition" section listing what the production version adds (real-time CVE scanning, auto-retry, credential injection, multi-environment support).

Production extensions: [talkitdoit.com/product](https://talkitdoit.com/product)

## Environment Note

Shell state doesn't persist between Claude Code bash calls. If agents can't find `az` or `npm`, the `CLAUDE.md` includes a PATH export pattern that fixes this. All skills are already configured to use it.

---

Built by [@TALKITDOIT](https://youtube.com/@talkitdoit). Drop a comment on the video with what you deploy.
