# eng-team

A team of AI engineers for Claude Code. Give it a request and it returns a tested, reviewed local branch.

```
/eng-team:build a URL shortener with click statistics
/eng-team:build fix the login timeout on slow connections
```

| Agent | Job | Changes code? |
|---|---|---|
| product-owner | Requirements, acceptance criteria, final acceptance | No |
| architect | Design, contracts, task split | No |
| backend-engineer | APIs, logic, data | Yes |
| frontend-engineer | User interface | Yes |
| devops-engineer | CI, containers, infrastructure files | Yes |
| test-engineer | Tests and defect reports | Tests only |
| code-reviewer | Correctness and quality review | No |
| security-reviewer | Vulnerability review | No |
| tech-writer | README and docs | Docs only |

Your main Claude session is the team lead. Small fixes use a smaller team.

The "Changes code?" column is mostly enforced by instructions. Only the two reviewers have no file-editing tools, and they can still run shell commands.

## Install

Run these in Claude Code:

```
/plugin marketplace add scanfSingh/eng-team
/plugin install eng-team@eng-team-marketplace
```

Or load a local copy for one session:

```bash
claude --plugin-dir /path/to/eng-team
```

## Limits

- The team is told not to push, merge or deploy unless your request asks for it. Your Claude Code permission settings are the actual control, so keep them strict on machines with production access.
- Permission prompts still appear according to your settings.
- Each run starts many agents and uses far more tokens than a normal chat. Use it for work that merits it.

## Customise

Edit the files in `agents/` to change a role, or `skills/build/SKILL.md` to change the process. To ask one member directly: "Use the eng-team:architect agent to ...".

## License

[MIT](LICENSE)
