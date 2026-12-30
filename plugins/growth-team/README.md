# growth-team

A marketing and sales team of AI agents for Claude Code. Give it a goal and it returns researched, reviewed material that is ready for you to publish or send.

```
/growth-team:run plan a launch for our note-taking app aimed at students
/growth-team:run find 20 companies that fit us and write the outreach
/growth-team:run write a LinkedIn post about the new export feature
```

| Agent | Job | Writes files? |
|---|---|---|
| market-strategist | Product brief, audience, positioning, plan | Yes |
| market-researcher | Customers, competitors, prices and channels, with sources | Yes |
| growth-challenger | Challenges the plan, checks the finished work | No |
| content-marketer | Articles, landing page copy, newsletters | Yes |
| social-media-manager | Platforms, posting calendar, social posts, draft replies | Yes |
| campaign-manager | Calendar, ads, budget, launch order | Yes |
| sales-strategist | Ideal customer, sales steps, objections, proposals | Yes |
| prospect-researcher | List of companies that fit, with evidence | Yes |
| outreach-writer | Sales emails, messages, call scripts, follow-ups | Yes |
| growth-analyst | Targets, tracking, experiments, reading results | Yes |
| claims-reviewer | False claims, privacy, advertising and messaging rules | No |
| brand-editor | Clarity, tone, consistency | No |

Your main Claude session is the team lead. A single post or email uses a smaller team. The three agents marked "No" have no file-editing tools, but they can still run shell commands.

## Tell it about your product

The team reads `docs/growth/product.md` in the folder where you run it. If the file is missing, the team writes it from your request, your repository and your public site, and marks what it could not find as `Unknown`. Fill those in, above all price, budget and real customer proof: the material can only be as specific as this file.

Everything else goes in `docs/growth/<name>/`, ending with `next-steps.md`, the list of what to do with it.

## Install

Run these in Claude Code:

```
/plugin marketplace add scanfSingh/eng-team
/plugin install growth-team@eng-team-marketplace
```

## Limits

- The team is told not to send, publish, contact anyone or spend money unless your request asks for it. Your Claude Code permission settings and connected accounts are the actual control.
- It cannot see your analytics, ad accounts or customer records unless you give it access or an export.
- Research needs web access. Check prices and facts before you rely on them.
- Its checks on advertising, privacy and messaging rules are not legal advice.
- Prospect lists are kept out of git commits because they can hold personal data.
- Each run starts many agents and uses far more tokens than a normal chat.

It writes website copy but does not change your site. Give that to `/eng-team:build`. For unattended runs, see the [main README](../../README.md#running-unattended).
