# Business Templates for Paperclip

Eight fully-autonomous AI company templates, ready to import into Paperclip. Each template is a complete company with a CEO and specialist agents — all configured, instructed, and ready to run.

## The 8 Businesses

| Template | What It Does | Monthly Cost | Agents |
|----------|-------------|--------------|--------|
| **Content Agency** | Writes, edits, and publishes content for clients | $110/mo | CEO, Writer, Editor, Scheduler |
| **Lead Gen Agency** | Researches prospects, qualifies leads, runs email campaigns | $130/mo | CEO, Researcher, Emailer, Analyst |
| **Software Agency** | Builds and deploys web applications for clients | $140/mo | CEO, Architect, Developer, QA |
| **E-Commerce Agency** | Product research, listing optimization, ad campaigns | $130/mo | CEO, Merchandiser, Copywriter, Ads Manager |
| **Local Service Agency** | Lead gen, booking automation, reputation mgmt for local businesses | $120/mo | CEO, Lead Qualifier, Scheduler, Review Manager |
| **Course Business** | Creates, markets, and delivers online courses | $160/mo | CEO, Instructor, Editor, Marketing Mgr, Student Success |
| **Newsletter Business** | Creates and runs profitable niche newsletters | $150/mo | CEO, Editor, Writer, Growth Hacker, Ads Manager |
| **Admin Business** | Virtual executive assistant for CEOs and founders | $155/mo | CEO, Exec Assistant, Bookkeeper, HR Mgr, Project Mgr |

## How to Import

1. Open Paperclip
2. Go to Companies → Import
3. Paste the GitHub URL for the template you want:
   - `https://github.com/YOUR_USERNAME/solomon-business-templates`
4. Or download the ZIP and import from disk

## How It Works

Each template is a Paperclip company package (`.paperclip.yaml` + `COMPANY.md` + `agents/`):

- **COMPANY.md** — company metadata and goals
- **.paperclip.yaml** — adapter config (Hermes agent settings), budgets, routines
- **agents/<slug>/AGENTS.md** — each agent's identity, instructions, and skills

When imported into Paperclip:
1. The company is created with the configured name
2. Each agent is hired as a Hermes-powered employee
3. Agents start receiving tasks via heartbeat
4. The CEO agent coordinates the team autonomously

## Customization

After import:
1. Add your API keys in Paperclip settings (OPENAI_API_KEY or ANTHROPIC_API_KEY)
2. Adjust agent budgets based on expected usage
3. Customize agent instructions to match your specific niche
4. Add external integrations (email, calendar, CRM) per the business type

## Pricing Notes

- Budgets shown are the Paperclip agent spend caps, not Zo costs
- Actual API costs depend on model choice and usage volume
- CEO agents use Sonnet 4; specialist agents use Haiku 3.5 by default
- All use Hermes Agent's `terminal`, `file`, and `web` toolset

## Building Your Own

See the [Agent Companies Specification](https://docs.paperclip.ai/companies/companies-spec) for the package format. Any GitHub repo following the `COMPANY.md` + `agents/` convention can be imported as a Paperclip company.
