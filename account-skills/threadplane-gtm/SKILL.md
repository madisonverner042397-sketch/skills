---
name: "threadplane-gtm"
description: "Go-to-market rules for Threadplane (open-source Angular agent UI): positioning and naming, two-track ICP and CTAs, honest measurement, phase gates, non-goals, and the weekly /gtm snapshot. Use for Threadplane marketing work."
---

# Threadplane GTM

Use for any go-to-market work on Threadplane: website copy, positioning, comparison or pillar pages, launch content, enterprise outreach, analytics reports, and the weekly snapshot.

The source of truth is the repo's strategy document; operational detail lives in `docs/gtm/`, workstream plans in `docs/superpowers/specs/gtm/`, and current system ownership and commands in `docs/growth/README.md`. Read those from the repo when the task depends on them. This skill holds no phase status on purpose: check live state (specs' `status:` frontmatter, PostHog, agent runs) instead.

## What Threadplane is
The open-source thread-plane for agents, built for Angular teams. It turns LangGraph, AG-UI, A2UI and custom agent streams into real Angular experiences (chat, threads, tool progress, human approvals, generative UI, fallbacks, observability, tests) without rewriting in React or adopting a proprietary cloud.

## Positioning and naming
- **Tagline:** "The open-source thread-plane for Angular agents."
- **Standard description (use everywhere after the tagline):** "The open-source thread-plane for agents: chat, durable threads, persistence, human approvals, and generative UI for Angular, on LangGraph and AG-UI."
- **Secondary category term:** "Angular Agent UI Framework", only after the primary term has been established on the page.
- **Never use:** "Enterprise Angular agent framework" (reads sales-first). The strategy also lists a second banned term; check `docs/gtm/messaging.md` for it (see Open questions).
- **Category claim: the Angular final mile.** Official streaming SDKs (LangChain, AG-UI, A2UI) get events into Angular; Threadplane turns those events into production Angular experiences.
- Don't position against general agent UI frameworks or backend runtimes. Threadplane complements them.

## ICP: two tracks

| Track | Buyer | Channels | Primary CTA | Secondary |
|---|---|---|---|---|
| Developer | Angular engineer on an agent project | docs, GitHub, npm, search | `Install @threadplane/chat` | cockpit recipes |
| Enterprise | Architect / eng lead at an Angular shop | direct, partner, content | `Talk to our engineers` | `/contact` → LeadForm |

Both tracks are served from the homepage via the CTA fork. Personas, buying signals and disqualifiers: `docs/gtm/icp.md`.

## Measurement honesty (apply to every report)
- Developer acquisition evidence: website engagement, npm installs, development runtime announcements. Growth records evidence and evaluates linked install/runtime activation.
- Enterprise form submissions are requests with context. A work email or company name is a signal, not verified qualification or employment.
- The old server-side `marketing:lead_qualified` helper is removed; its absence is not a delivery alarm.
- Company intelligence comes from enrichment and signals, not explicit associations.
- Cockpit funnel completion is product analytics, not eligibility for founder outreach.
- PostHog's committed dashboards cover developer engagement and runtime telemetry. Dashboards named in the historical roadmap are not evidence they exist.
- Social metrics don't feed a central pipeline yet.
- Never infer a complete anonymous conversion funnel from independent observation counts.
- Founder outreach respects the durable authorization and stop controls.

## Phases and exit gates (historical plan; gates are blocking)

| Phase | Goal | Exit gate |
|---:|---|---|
| 0 | Measurement foundation | 5 dashboards live, 3 event namespaces emitting, `@threadplane/telemetry@0.0.1` published, weekly report runnable |
| 1 | Developer clarity in 30 seconds | New hero with CTA fork shipped, 4 comparison pages live, six-signal activation funnel non-zero, ≥1 qualified lead recorded |
| 2 | Ecosystem path (SEO + recipes) | 6 pillar pages indexed, organic traffic baseline captured |
| 3 | Community launch | Launch executed, week-1 snapshot committed, post-mortem committed |
| 4 | Enterprise design partners | 3 pilots tracked end to end in `enterprise-funnel`, ≥1 sanitized public artifact |

Deferred until after Phase 4: PostHog feature flags as code, experiments as code, session replay, group analytics, Cowork plugin packaging.

## Non-goals
- No general agent UI framework positioning; claim the Angular final mile.
- No paid acquisition until Phase 2 organic baselines exist.
- No chasing GitHub stars as a vanity metric.
- No A/B positioning experiments in Phase 1: ship one hero, measure, iterate.
- Don't instrument the smoke/demo app; it's a reference, not a funnel surface.
- Don't auto-commit weekly snapshots; a human reviews the Notes before merge.
- Don't publish the Cowork GTM skill as a marketplace plugin during Phases 0-4.
- Public analytics helpers stay explicit; dev-only install/runtime collection follows `libs/telemetry/README.md`.

## Cadence
- **Weekly snapshot:** run `npm run posthog:report`, draft a 3-bullet Notes section, and open a PR adding `docs/gtm/reports/<date>-weekly.md`. Stop there: a human reviews the Notes before merge. Opening the PR is an external action, so confirm with the user first if they haven't asked for it.
- **Monthly:** re-read the strategy and propose edits to positioning, ICP, non-goals or exit gates where reality has moved.
- **Per workstream:** brainstorm → spec → plan → execute → dashboard signals verified → spec frontmatter `status: done` → workstream inventory updated.

## Writing copy
- Lead with the Angular final mile, not with features in the abstract.
- Use the standard description verbatim when a one-line description is needed.
- Match the CTA to the track: install for developers, talk to engineers for enterprise.
- Don't claim metrics, customers or integrations the repo doesn't evidence.

## Open questions in the strategy document
These look like leftovers from an edit; flag them rather than resolving them silently:
1. The "Do not use" list bans "Threadplane" itself, which is also the product and primary category name. The intended banned term was probably something else (e.g. a generic runtime term).
2. The secondary term is allowed "only after 'Agent UI'", but the primary term is now "Threadplane".
3. Section 6 says "Four phases" but lists five (0-4).
4. Phase 1's gate needs "≥1 qualified lead recorded", while the measurement section says form data isn't verified qualification and the qualification helper was removed. The gate needs a new definition of "qualified".