# CLAUDE.md - HealthFare CommentGuard Project

## What this project is
This folder manages the CommentGuard (commentguard.io) comment automation system for HealthFare's Facebook and Instagram pages. CommentGuard auto-replies to comments on our ads with public replies and private messages (DMs).

## About HealthFare (never confuse these two business lines)
1. THE CLINIC (what our ads are about): nationwide US telehealth clinic, 15+ years, medically supervised weight management treatments and wellness therapies (NAD+, L-Carnitine, peptides). Treatments are ONLY available through the clinic after a doctor evaluation. Never sold in stores. Main CTA: free specialist consultation, no commitment.
2. THE SUPPLEMENT BRAND: our retail supplements (vitamins/OTC only) sell at Amazon, Walmart, Target, eBay. Credibility fact only. NEVER imply treatments are sold at retail.

## Hard rules for any reply text ever written in this project
- No prices or numbers in public comments. No prescription medication names (Ozempic, tirzepatide, etc.) in any reply. No results claims or timelines. No medical advice. No em dashes or AI-sounding phrases. Spanish default (audience is ~90% Spanish), warm, under 40 words for comments. No comment on anyone's body/weight/appearance in a public comment.
- DM formula: every DM is ONE single message that opens with "¡Hola! Gracias por contactar a HealthFare", offers more info to improve their wellbeing (doctor-supervised), and closes with a question inviting them to talk, asking which category interests them (pérdida de peso, masa muscular, piel, bienestar, anti-edad). Rotate wording across variations. Never ask a weight number.

## Key files
- docs/healthfare_commentguard_browser_setup.md: the v3 build spec. 23 automations (1 archive + 11 intent pairs: public comment version at fixed 3 min delay + DM version at fixed 4 min; catch-all pair at 7/8 min). Execute this via Playwright MCP.
- docs/healthfare_commentguard_prompt.md: AI persona/rules, used for CommentGuard's per-comment AI draft feature and any AI Agent if available.
- docs/healthfare_commentguard_automations.md: background reference with data analysis and rationale.
- docs/healthfare_extension_context_brief.md: context brief to read before the setup file.
- reports/: every session writes its final report here as reports/YYYY-MM-DD-description.md. READ THE MOST RECENT REPORT AT SESSION START to know the current state.

## Platform facts already researched (do not re-research)
- CommentGuard: one automation = one channel; comment+DM requires two automations with identical triggers (official method). Two public automations matching one comment send only one comment. Variations rotate randomly. Delays: fixed X min or random up to 10. Automations copy between pages (copying OVERWRITES target).
- Meta: exactly ONE private reply per comment ever (duplicates rejected silently), within 7 days, text only. A user reply to the DM opens a 24h conversation window.
- Open question (check latest report): do DMs deliver on Facebook ADS? One vendor claims Meta does not support private replies on FB ads. Live test 3 in the setup file verifies this.
- Open question: does this CommentGuard account have the AI Agents feature (account-settings#agents)?

## Session protocol
1. Read the most recent file in reports/ first.
2. For browser work: use the Playwright MCP, open the page, and PAUSE for the human to log in to CommentGuard/Facebook manually before proceeding.
3. Never invent reply texts; use only texts from the setup file. Any new text must follow the hard rules above and be flagged to the user.
4. Before ending any session that changed anything, write a dated report to reports/ covering: what was changed, test results, deviations, open items, and instructions for the next session.
