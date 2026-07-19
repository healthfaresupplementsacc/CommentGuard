# CommentGuard — HealthFare

Configuration and specs for HealthFare's CommentGuard (commentguard.io) comment automation on Facebook and Instagram. The system auto-replies to comments on the clinic's ads with a public reply plus a private message (DM).

## Repo layout
- [CLAUDE.md](CLAUDE.md) — project overview, business rules, and session protocol.
- [docs/](docs/)
  - [healthfare_extension_context_brief.md](docs/healthfare_extension_context_brief.md) — read first, before the setup file.
  - [healthfare_commentguard_browser_setup.md](docs/healthfare_commentguard_browser_setup.md) — the v3 build spec: 23 automations (1 archive + 11 comment/DM pairs), keywords, reply texts, toggles, delays.
  - [healthfare_commentguard_prompt.md](docs/healthfare_commentguard_prompt.md) — AI persona/rules for CommentGuard's per-comment AI draft feature.
  - [healthfare_commentguard_automations.md](docs/healthfare_commentguard_automations.md) — background reference: data analysis and rationale.
- [reports/](reports/) — one dated report per work session (`YYYY-MM-DD-description.md`). Read the most recent one at the start of any session.

## Hard rules (apply to every reply text)
No prices or numbers in public comments. No prescription medication names. No results claims, timelines, or medical advice. No commenting on anyone's body in a public comment. Spanish default, warm, under 40 words for comments. Every DM is a single message that ends with a question inviting the person to talk to us. See [CLAUDE.md](CLAUDE.md) for the full list.
