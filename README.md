# eng-team

Two teams of AI agents for Claude Code, installed separately: **eng-team** builds software, and [**growth-team**](plugins/growth-team/README.md) does marketing and sales.

## The engineering team

A team of AI engineers for Claude Code. Give it a request and it returns a tested, reviewed local branch.

```
/eng-team:build a URL shortener with click statistics
/eng-team:build fix the login timeout on slow connections
```

| Agent | Job | Changes code? |
|---|---|---|
| customer-product-owner | User needs, requirements, tries the result as a user | No |
| delivery-product-owner | Challenges scope and risk, checks every criterion | No |
| ux-designer | Flows, screens, wording, accessibility, review of the running interface | No |
| architect | Design, contracts, task split | No |
| backend-engineer | APIs, logic, data | Yes |
| frontend-engineer | User interface | Yes |
| seo-engineer | Search visibility: metadata, sitemap, structured data, page speed | Yes |
| devops-engineer | CI, containers, infrastructure files | Yes |
| test-engineer | Tests and defect reports | Tests only |
| code-reviewer | Correctness and quality review | No |
| security-reviewer | Vulnerability review | No |
| tech-writer | README and docs | Docs only |

Your main Claude session is the team lead. Small fixes use a smaller team.

The two product owners have different jobs on purpose. One argues for users, the other for a scope that is safe to release. They get one round to settle differences, and the final report lists any disagreement.

The "Changes code?" column is mostly enforced by instructions. Only the two reviewers and the delivery product owner have no file-editing tools, and they can still run shell commands.

## Install

Run these in Claude Code:

```
/plugin marketplace add scanfSingh/eng-team
/plugin install eng-team@eng-team-marketplace
/plugin install growth-team@eng-team-marketplace
```

Install either one or both.

Or load a local copy for one session:

```bash
claude --plugin-dir /path/to/eng-team
claude --plugin-dir /path/to/eng-team/plugins/growth-team
```

## Limits

- The team is told not to push, merge or deploy unless your request asks for it. Your Claude Code permission settings are the actual control, so keep them strict on machines with production access.
- Permission prompts still appear according to your settings.
- Each run starts many agents and uses far more tokens than a normal chat. Use it for work that merits it.

## Running unattended

`claude -p` stops background agents 10 minutes after the last turn, which can cut off long jobs. Turn that limit off, and set a spending cap instead:

```bash
CLAUDE_CODE_PRINT_BG_WAIT_CEILING_MS=0 claude -p "/eng-team:build <request>" --max-budget-usd 25
```

## Customise

Edit the files in `agents/` to change a role, or `skills/build/SKILL.md` to change the process. To ask one member directly: "Use the eng-team:architect agent to ...".

## License

[MIT](LICENSE)
