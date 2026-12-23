# web-skills

Skills for Claude Code focused on SEO, web analytics and website content.

| Skill | What it does | Needs |
|---|---|---|
| [`auditoria-seo-gsc`](skills/auditoria-seo-gsc/) | API-first SEO audit combining Google Search Console and DataForSEO, with a prioritized action plan | GSC read access, DataForSEO credentials |
| [`analytics-monthly-report`](skills/analytics-monthly-report/) | Monthly performance and SEO report from GA4, Search Console and Tag Manager | GA4, GSC and GTM read access; DataForSEO optional |
| [`web-copy-ux-audit`](skills/web-copy-ux-audit/) | Audit of a website's copy, value proposition, information architecture, UX and brand voice | Access to the site or its code |

## Install

From the root of the project where you want the skills, choose which ones to install:

```bash
npx skills add javiSanX/web-skills --agent claude-code
```

Install a single skill:

```bash
npx skills add javiSanX/web-skills --skill web-copy-ux-audit --agent claude-code
```

Add `-g` to install for all your projects instead of only the current one.

To install manually, copy a folder from `skills/` into your project's `.claude/skills/`, or into `~/.claude/skills/` for all projects.

Then run a skill in Claude Code by name, for example `/web-copy-ux-audit`.

## Credentials

Never commit credentials. Skills that use external APIs include an `.env.example` listing the variables they expect; `.env` files are ignored by Git.
