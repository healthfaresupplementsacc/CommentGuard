# 2026-12-27 — Investigation: CommentGuard lost Meta access, comment backlog growing

## What was investigated
User reported notifications about "an issue" with CommentGuard. No browser access in this
session, so investigation was done via the connected Gmail account (support@healthfaregroup.com
inbox).

## Findings
1. **Root cause: Meta invalidated CommentGuard's access token.**
   Email from support@commentguard.io on **2026-10-28**, subject
   "CommentGuard has lost access to your account (action required)" (still unread at time of
   this session): Meta invalidated CommentGuard's API requests; the access token must be
   refreshed with the required API permissions by logging into CommentGuard and reconnecting
   the Facebook/Instagram pages. Since at least that date, CommentGuard cannot perform actions
   (public replies or DMs) on the pages.
2. **Backlog is growing daily.** Daily digest emails ("There are N comments waiting in your
   inbox") show the unanswered queue across the two HealthFare pages:
   - 2026-12-14: 3,527 — 2026-12-20: 3,596 — 2026-12-27: **3,630** (HealthFare page A: 1,088;
     HealthFare page B: 2,542). Growth of roughly 5–15 comments/day.
3. **Meta's 7-day private-reply window:** only comments from the last 7 days can still receive
   a DM. Most of the backlog (anything older than ~Dec 20) can only get public replies now.
4. Prior support thread (2026-07-24) re-confirmed: AI Agents do not run on comments where an
   automation fires; agents reply with comments only, not DMs.

## What was changed
Nothing in CommentGuard or on the pages. This session only read email and wrote this report.

## Open items / next session instructions
1. **Urgent, human action:** log in to commentguard.io and refresh/reconnect the Meta access
   token (Settings → connected pages; the Oct 28 email links "steps to refresh your access
   token"). The person who originally connected the pages should do it with admin rights on
   both pages.
2. After reconnection, verify in a Playwright MCP session: automations list intact and active
   (23 automations per docs/healthfare_commentguard_browser_setup.md), run the live tests,
   and check whether queued/backlog comments get processed retroactively or only new ones.
3. Decide how to handle the ~3,600-comment backlog (DM window expired for most; public reply
   only, or bulk-archive old ones per the archive automation rules).
4. Still open from before: do DMs deliver on Facebook ADS? (Live test 3 in the setup file.)
5. Consider forwarding/alerting: the Oct 28 action-required email sat unread for two months.
   Daily digests go to support@ and clinic@healthfaregroup.com.
