# Gemini Skill for Claude Code

Give Claude Code a "second opinion" by letting it consult Google's Gemini CLI for independent verification.

## What It Does

When Claude Code creates a plan, Gemini automatically reviews it before you approve. Two AIs checking each other's work catches more edge cases.

**Automatic review on:**

- Every plan Claude creates (via hook)
- Architecture decisions
- Implementation approaches

**Manual use for:**

- Researching unfamiliar APIs or libraries
- Verifying complex code patterns
- Getting alternative perspectives
- **Large Context Delegation**: Delegate reading massive directories or logs to cheap Gemini to save your expensive Claude Pro tokens.

## Prerequisites

Install [Gemini CLI](https://github.com/google-gemini/gemini-cli):

```bash
npm install -g @google/gemini-cli
```

Configure your Gemini API key (`GEMINI_API_KEY`) or authenticate with your Google account.

## Supported Models

| Model                    | Context | Speed    | Best for                                                   |
| ------------------------ | ------- | -------- | ---------------------------------------------------------- |
| `gemini-3-pro-preview`   | 1M      | Standard | Most capable — deep analysis, architecture, novel problems |
| `gemini-3-flash-preview` | 1M      | Fast     | Quick queries, fact checks (default)                       |

## Installation

### 1. Install the skill

Clone and copy the skill to your Claude Code skills directory:

```bash
git clone https://github.com/bastienallain/gemini-skill.git
mkdir -p ~/.claude/skills/gemini
cp Gemini-skill/skills/gemini/SKILL.md ~/.claude/skills/gemini/
```

### 2. Set up automatic plan review (recommended)

Copy the hook script:

```bash
cp hooks/plan-review.sh ~/.claude/hooks/
chmod +x ~/.claude/hooks/plan-review.sh
```

Add to your `~/.claude/settings.json`:

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "ExitPlanMode",
        "hooks": [
          {
            "type": "command",
            "command": "~/.claude/hooks/plan-review.sh",
            "timeout": 120
          }
        ]
      }
    ]
  }
}
```

Now every time Claude finishes a plan, Gemini reviews it before you approve.

## How It Works

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Claude    │────▶│ ExitPlanMode│────▶│   Gemini    │
│ creates plan│     │   (hook)    │     │  reviews    │
└─────────────┘     └─────────────┘     └─────────────┘
                                               │
                                               ▼
                                        ┌─────────────┐
                                        │ You approve │
                                        │ with context│
                                        └─────────────┘
```

Gemini reviews for:

- Potential issues or risks
- Missing steps
- Better alternatives
- Edge cases not addressed

## Manual Usage

Invoke directly:

```
/gemini
```

Or ask Claude:

> "Can you verify this approach with Gemini?"
> "Get a second opinion on this architecture"

The skill uses `gemini-3-flash-preview` by default for speed. For complex questions, it switches to `gemini-3-pro-preview` automatically.

## Example Output

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
GEMINI SECOND OPINION ON PLAN
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
LGTM - Plan covers the main implementation steps.

Minor suggestions:
- Consider adding error handling for the API timeout case
- Step 3 could be split into separate DB migration and code changes
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

## License

MIT
