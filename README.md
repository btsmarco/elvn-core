# Elvn Core

A minimal AI agent framework for [Claude Code](https://claude.ai/claude-code). Drop it into any repo and get a 5-agent team that helps you think, build, organize, and improve.

## Your Team

| Agent | What They Do |
|-------|-------------|
| **✨ Galadriel** | Your default AI assistant — strategic thinking, planning, and execution |
| **🧬 Atum** | Creates new custom agents tailored to your project |
| **🔍 Maat** | Devil's advocate — stress-tests your decisions and plans |
| **📂 Sia** | Keeps your repo organized — files, git, docs |
| **🌿 Elvn** | Maintains and updates the framework itself |

## Installation

### Option 1: Claude Code Plugin

```bash
# Add the marketplace
/plugin marketplace add btsmarco/elvn-core

# Install
/plugin install elvn-core@btsmarco/elvn-core
```

### Option 2: npx degit (existing projects)

```bash
npx degit btsmarco/elvn-core my-project
# or add to an existing project:
npx degit btsmarco/elvn-core .
```

### Option 3: GitHub Template (new projects)

1. Go to [github.com/btsmarco/elvn-core](https://github.com/btsmarco/elvn-core)
2. Click **"Use this template"**
3. Clone your new repo and open Claude Code

### Option 4: Manual

Download or clone this repo and copy these into your project root:
- `CLAUDE.md`
- `agents/`
- `.claude/commands/`
- `.claude/rules/`

## Usage

Open Claude Code in your project. Galadriel is your default assistant — just start talking.

Switch agents with slash commands:

```
/galadriel  — Back to your main assistant
/atum       — Create a new custom agent
/maat       — Get critical feedback on a plan or decision
/sia        — Organize files, run git ops, clean up
/elvn       — Update or customize the framework
```

## Extending Your Team

Need a frontend specialist? A marketing agent? A data analyst? Use `/atum` to create custom agents for your specific project:

```
/atum
> I need an agent that specializes in React component design
```

Atum will design the agent, get your approval, and create all the necessary files.

## What's Included

```
CLAUDE.md                       # Main config (Galadriel as default)
agents/                         # 5 agent specifications
  galadriel-orchestrator.md
  atum-agent-creator.md
  maat-critic.md
  sia-admin.md
  elvn-evolution.md
.claude/
  commands/                     # 5 slash commands
    galadriel.md
    atum.md
    maat.md
    sia.md
    elvn.md
  rules/                        # Shared conventions
    git-conventions.md
    brand-voice.md
```

## License

MIT
