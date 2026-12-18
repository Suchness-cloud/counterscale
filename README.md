# 7Brain Site Worker (Counterscale fork)

A 24/7 autonomous AI worker that watches every site on [sites.7brain.si](https://sites.7brain.si), turns real visitor data into tasks, and helps develop each project. Built on Cloudflare Workers. Analytics come from a self-hosted fork of [Counterscale](https://github.com/benvinegar/counterscale) (MIT, credit to Ben Vinegar).

Part of the **0brain** idea: zero hard thinking for the human, heavy brainwork for a super AI.

## Sites covered

| Site | What it is |
|---|---|
| [0brain.si](https://0brain.si) | Autonomous AI agent service (Obrain Agent) |
| suchness.cloud | Online temple site and 3D engine |
| suchness.si | Forecasting site |
| play.7brain.si | Six City Trade, browser strategy game |
| devour.7brain.si | Game: 万兽吞天 |
| montsea.7brain.si | Game: 山海经演义 (Romance of Mountains & Seas) |
| sites.7brain.si | Hub: product pages for SEO and AI citation |

Each site reports under its own `data-site-id`, so one dashboard and one worker see everything.

## How it works

```
 visitors ──> tracker.js ──> Counterscale Worker ──> Analytics Engine (90 days) + R2 (history)
                                      │
                                      ▼
                         Site Worker (scheduled, 24/7)
                    reads stats, checks site health, plans work
                                      │
              ┌───────────────┬───────┴────────┬─────────────────┐
              ▼               ▼                ▼                 ▼
       task list in     draft content /    uptime and error   daily digest
       7brain-ops       SEO fixes (PRs)    alerts             to owner
```

1. **Sense:** Counterscale records page views, referrers and countries per site, with no cookies.
2. **Think:** A Cloudflare Cron Trigger wakes the worker on a schedule (hourly checks, daily review, weekly plan). It pulls stats, probes each site, and asks the AI model what matters most.
3. **Act:** The worker opens tasks and pull requests, drafts pages and fixes, and sends alerts. Anything that publishes publicly or sends messages follows the approval rules below.
4. **Report:** Every run writes a short status to the shared ops repo and sends the owner a daily digest.

## What the worker does for each project

- **Traffic and SEO:** finds pages with traffic but weak conversion, thin pages, missing titles and descriptions, and pages AI search tools do not cite yet; proposes fixes.
- **Site health:** checks each domain for downtime, slow responses, broken links and expired certificates; alerts at once.
- **Content:** drafts hub posts and product pages for sites.7brain.si and checks every fact before it goes live.
- **Games:** tracks which game pages and builds get visits and drop-offs; files improvement tasks.
- **Suchness sites:** tracks traffic growth and which forecast and temple pages bring visitors.
- **Leads:** feeds the chat and email workers with the pages and sources that bring enquiries.

## Autonomy rules

| Action | Rule |
|---|---|
| Read stats, probe sites, write reports | Automatic |
| Open issues and draft pull requests | Automatic |
| Merge code or publish pages | Approval at first; automatic once trusted per site |
| Send email or messages to people | Drafts only until the owner turns sending on |
| Spend money (ads, paid tools) | Never |
| Delete data or change DNS | Never without approval |

Approvals go through a chat channel, with a full log of every action. A kill switch (one Cloudflare variable) pauses the worker.

## Stack

- Cloudflare Workers, Cron Triggers, Workers Analytics Engine, R2, Cloudflare Access
- Counterscale (Remix, React, TypeScript) for analytics and dashboard
- An AI model API for planning and drafting
- GitHub for tasks, pull requests and status reports

## Deploy

Requirements: Node 20+, a Cloudflare account.

```bash
npx @counterscale/cli@latest install
```

Add the tracker to each site:

```html
<script
  id="counterscale-script"
  data-site-id="SITE_ID"
  src="https://<your-worker>.workers.dev/tracker.js"
  defer
></script>
```

Suggested IDs: `0brain-si`, `suchness-cloud`, `suchness-si`, `play-7brain`, `devour-7brain`, `montsea-7brain`, `sites-7brain`.

Secrets such as API keys live in Cloudflare secrets, never in this repo.

## Status

- [ ] Counterscale deployed, dashboard behind Cloudflare Access
- [ ] Tracker added to all seven sites
- [ ] Scheduled worker: hourly health check
- [ ] Daily digest to owner
- [ ] Weekly SEO and conversion plan, opened as GitHub issues
- [ ] Draft pull requests for site fixes
- [ ] Per-site autonomy levels and kill switch
- [ ] Live dashboard link and screenshot (`docs/dashboard.png`)

Tick each item when it ships and link the commit.

## Credits and license

Counterscale by [Ben Vinegar](https://github.com/benvinegar) and contributors, MIT licensed. See [LICENSE](./LICENSE). Maintained by [Suchness-cloud](https://github.com/Suchness-cloud).
