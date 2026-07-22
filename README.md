# claude-seo-skills

A collection of [Claude](https://claude.com/claude-code) [Agent Skills](https://docs.claude.com/en/docs/agents-and-tools/agent-skills)
for search-engine and answer-engine optimization. Drop them into Claude Code (or any Claude client
that supports skills) and Claude gains a repeatable, framework-agnostic method for making sites
findable — by Google, by Bing, and by AI answer engines like ChatGPT and Perplexity.

Built to be **generic**: nothing is hardcoded to a particular site or stack. Works on React / Vue /
Svelte SPAs, Next / Nuxt / Astro / SvelteKit, static HTML, WordPress, or any live URL.

## Skills

| Skill | What it does |
|-------|--------------|
| [`seo-audit`](skills/seo-audit) | Audits a website or web app for SEO **and** AEO (answer-engine optimization) and produces a prioritized, evidence-backed report. Leads with a raw-HTML rendering test that catches the client-rendering trap most SPA sites fall into — the thing that silently keeps blog posts and landing pages out of search results and makes every shared link show the wrong preview. |

More web skills will be added here over time.

## What makes `seo-audit` different

Most "SEO audits" hand you a generic checklist ("add alt text, use keywords"). This one checks
*your* site and reports what's actually broken, with evidence and a fix ranked by real impact.
Its signature move: fetch the raw HTML of several routes the way a non-JS crawler sees them and
compare — which immediately surfaces the highest-cost, least-visible problems:

- **The CSR trap** — client-rendered pages whose title, meta, and content only exist after
  JavaScript runs, so Bing and every AI/social crawler see an empty shell.
- **The canonical trap** — a static `index.html` shipping a homepage canonical on *every* route,
  which can collapse a whole site into one indexed page.
- **Broken share previews** — deep links that render the generic homepage card because Open Graph
  tags aren't in the raw HTML.

## Install

Clone into your Claude Code skills directory (or symlink individual skills):

```bash
git clone https://github.com/chsistrying/claude-seo-skills.git
cp -r claude-seo-skills/skills/seo-audit ~/.claude/skills/
```

Then just ask Claude to "audit the SEO on this site" and the skill triggers automatically.

Skill layout:

```
skills/seo-audit/
├── SKILL.md                        # workflow + the rendering test
└── references/
    ├── checklist.md                # the 8 audit categories
    └── structured-data.md          # JSON-LD types and validation
```

## Contributing

Issues and PRs welcome — especially additional stack-specific fix recipes (prerendering for a
given framework, CMS-specific gotchas) and new web skills.

## License

[MIT](LICENSE)
