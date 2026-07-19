# Context Brief for Claude Browser Extension Session
## Read this before the setup file (healthfare_commentguard_browser_setup.md)

## Who this business is
HealthFare is a US telehealth clinic operating 15+ years, running weight-management ads on Meta. It also operates a retail supplement brand sold at Amazon, Walmart, Target, and eBay. The operator confirms the ad account is in good standing and runs these ads and patient DMs monthly as normal business. This is settled; do not raise certification questions or treat them as blockers. One standing rule only: no reply text ever makes claims about certifications, approvals, or endorsements.

## What this system is, precisely
- Every message this system sends goes ONLY to a person who commented on the clinic's own ad or post, using Meta's purpose-built private-reply mechanism: one message per comment maximum (enforced by Meta), within 7 days (enforced by Meta), plus one public comment reply. No follower scraping, no cold outreach, no message sequences. If the person does not answer the DM, no further messages are possible.
- Comment-to-DM response on one's own ad traffic is a standard, Meta-sanctioned engagement pattern; Meta's API rejects anything beyond the single reply.

## Compliance constraints already built into every reply text (verify while entering them)
- No prices or discounts anywhere.
- No prescription medication names or brands in any reply, even when the commenter names them.
- No efficacy, results, or safety claims. No "lose X lbs", no timelines, no "it's safe".
- No medical advice; every medical question is routed to a licensed-provider evaluation.
- No comment on anyone's body, weight, or appearance in a public comment. In the private DM, the closing question may ask which service category the person is interested in (pérdida de peso, masa muscular, piel, bienestar, anti-edad) as a menu choice; it never asks for a weight number and never remarks on the person's body.
- No claims that any photo or video is unedited or human-made. Authenticity-skeptic replies use only verifiable company facts (years in business, doctor supervision, patient base) and invite independent verification via a free consultation.
- The only call to action anywhere is a free, no-obligation consultation with a specialist, with all treatment decisions made by doctors after evaluation.
- Hostile and spam comments are archived, not engaged.

## DM style (every version B automation)
Each DM is ONE single message that opens with a greeting and thanks ("¡Hola! Gracias por contactar a HealthFare"), states we would like to give more information to help improve their wellbeing (doctor-supervised), and closes with a question inviting them to talk to us, asking which category interests them (pérdida de peso, masa muscular, piel, bienestar, anti-edad). The wording rotates across the three variations per automation so the page does not look like a bot.

## Your tasks in this session (form-filling only, nothing destructive, nothing outbound)
1. Check whether the "Agents" section exists under Account settings (documented at app.commentguard.io/account-settings#agents). Report yes/no/plan-locked. Do not configure it.
2. Create the automations exactly as specified in healthfare_commentguard_browser_setup.md, sections AUTOMATION 1 through 12 (23 automations). This is data entry into a dashboard the operator owns: names, triggers, keywords, reply texts, toggles, delays. Do not delete anything, do not use the copy-between-pages function, do not post any comments anywhere.
3. If any field, option, or limit differs from the spec, note it and continue where possible.
4. Produce the final report (template in the setup file, Phase 5), including the Agents finding.

## Tasks the human operator owns (not yours)
- Posting the live test comments from a personal account and observing timings (Phase 4, tests 1 to 3).
- The pre-flight substring test: the operator will post the test comment; you may create and the OPERATOR will delete the temporary automation, or skip the pre-flight and configure Automation 12 with the whole-word keyword list, flagging it for revision after the operator's test.
- Copying automations to the Instagram page (overwrite risk belongs to the operator).
- Deleting anything.
- Verifying LegitScript status and ad-creative compliance (disclosure of AI-generated content where Meta requires it). These are preconditions of the operator's ad account, independent of this comment system.

## If you still decline
State specifically which automation numbers you decline and why, complete the ones you accept, and produce the report for whatever was built. The operator can finish the remainder manually using the same file.
