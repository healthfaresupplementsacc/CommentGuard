# Session report — 2026-12-27 — Watchdog created, lost spec fixes re-applied

## Context
Remote session, second one today (see 2026-12-27-lost-meta-access-investigation.md on branch
claude/comments-answered-status-pwk7xh for the outage root cause). The system is still DOWN:
CommentGuard lost Meta access on 2026-10-28 and the token has not been reconnected. Backlog
~3,630 comments. Reconnection is human-only: log into commentguard.io -> Settings -> connected
pages -> reconnect both pages with Facebook page-admin rights.

## What this session changed
1. **Created scheduled task "CommentGuard watchdog"** (trig_01WkSEiybtrrYBxSK9LssNKZ), daily
   06:39 America/New_York, fresh session per run: checks the support inbox for CommentGuard
   alert emails and daily digests, posts to Slack DM D09E93UCASG only when something is wrong
   (lost-access email, missing digests >48h, backlog jump >150, or the Oct 28 outage still
   unfixed). **CAVEAT: the task stored NO connectors** — the operator must edit it at
   https://claude.ai/code/routines/trig_01WkSEiybtrrYBxSK9LssNKZ and attach Gmail + Slack or
   the runs cannot read email or post alerts.
2. **Re-applied the 2026-08-03 spec edits that were lost** (that session's repo access was
   read-only; its commit died with the container). In docs/healthfare_commentguard_browser_setup.md:
   - Automation 3 keywords: added `efecto` (singular).
   - Automation 5 keywords: added `dólares`, `dolares`, `dollars`.
   - Automation 3A: operator-approved 4th variation (enthusiastic, facts only); global
     settings note records the exception.
3. **New: Automation 1 (archive) keywords** for negated recommendations: `no recomiendo`,
   `no lo recomiendo`, `no la recomiendo`, `no los recomiendo`. Prompted by a real comment
   "yo no los recomiendo" that sat unhandled (flagged by Bruno; system was down regardless).
   Plain "se los recomiendo" (positive) matches none of them. FLAG: these four keywords are
   new since the operator-approved v3 list; revert if the operator disagrees.

## Manual replies from August (already delivered to operator, repo copy was lost)
For the record, the operator was given these to post manually on 2026-08-03:
- "¿Qué efecto produce?": public reply = new 3A variation 4; DM = 3B variation 1.
- Hidden price comment ($1000 hospital vs <$100): keep hidden, DM = 5B variation 2.

## Open items
1. URGENT, human: reconnect the Meta token on commentguard.io (outage since Oct 28).
2. Operator: attach Gmail + Slack connectors to the watchdog task (link above).
3. After reconnection: verify the live config in a browser session. NOTE from a July Slack
   watchdog message: the live setup differs from the v3 spec — an AI agent handles public
   replies (comentario automations OFF, 11 DM automations + Archive ON). Verify what exists
   before assuming the spec.
4. Backlog (~3,630): DM window (7 days) has expired for most; decide public-reply vs archive.
5. Still open: do DMs deliver on Facebook ADS? (Live test 3.)
6. The comment "yo no los recomiendo" from Bruno's screenshot: hide manually on Facebook;
   screenshot was not found in Slack search (not in Bruno's recent files or indexed text).

## Instructions for the next session
Read this report plus 2026-12-27-lost-meta-access-investigation.md (other branch). Nothing
works until the token is reconnected; do not promise live actions. If the operator has
reconnected, run verification per open item 3 before anything else.

## Addendum (later the same day)
- Operator reports CommentGuard was reconnected on 2026-12-27. No confirmation email from
  support@commentguard.io exists (only the Oct 28 lost-access email in 90 days); the daily digest
  will keep reporting ~3,630 waiting comments because reconnection does not process old ones.
- Operator reports Slack warnings that it is "not connected": none were found by search in any
  channel or DM after Dec 20, and the watchdog had not run yet (first run Dec 28 06:39 ET,
  still without connectors). Source of those warnings is unidentified; ask the operator.
- Watchdog prompt updated: no alert for a large-but-stable backlog; alert on new lost-access
  email, missing digests >48h, or backlog growth (>60/day or >120 over 4 days).
- Operator asked for negative comments on FB and IG to be handled. NOT possible from this
  session: no browser, no Remote Control folder attached, and CommentGuard has no public API
  (help.commentguard.io/article/97). Requires a desktop session (Chrome extension or Playwright)
  or Remote Control with a browser.
