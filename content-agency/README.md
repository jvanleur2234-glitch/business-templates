# Content Agency Template

A fully autonomous AI content agency. Writes, edits, and publishes content for clients on retainer or per-project.

## Agents

| Agent | Role | Monthly Budget |
|-------|------|----------------|
| CEO | Oversees client pipeline, assigns work, manages quality | $50 |
| Writer | Produces articles, social posts, emails | $30 |
| Editor | Reviews drafts, fact-checks, approves | $20 |
| Scheduler | Manages editorial calendar, tracks deadlines | $10 |

Total: **$110/month**

## Workflow

1. Client submits content request
2. CEO creates writing brief → assigns to Writer
3. Writer completes draft → marks task done
4. CEO routes to Editor for review
5. Editor approves or sends back for revision
6. Scheduler coordinates publishing

## Setup

1. Import this template into Paperclip
2. Add your `OPENAI_API_KEY` (or configure `ANTHROPIC_API_KEY` for Claude)
3. Optionally configure email/social integrations for automated publishing
4. Assign clients and start assigning work

## Customizing

- Adjust agent budgets based on expected volume
- Change the default model in `.paperclip.yaml`
- Add skills (e.g., SEO, social media, email marketing) to agents
- Adjust the daily pipeline trigger in `.paperclip.yaml`
