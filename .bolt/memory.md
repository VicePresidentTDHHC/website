# Project memory

## Product intent & audience

- Website for the **Tyler Deaf and Hard of Hearing Center (TDHHC)**, serving **Deaf, Hard of Hearing, and DeafBlind communities** in East Texas.
- 12 pages: Home, About, Board, Services, Events, Interpreters, Resources, Places of Worship, Donate, Newsletter, Volunteer, Contact.

## Brand personality & voice

- Inclusive, community-focused; welcoming tone.
- Exact community terms and capitalization required: **Deaf**, **Hard of Hearing**, **DeafBlind**.

## Visual design & UX direction

- Green hero; homepage primary headline: **"East Texas Resource Center for Deaf, Hard of Hearing, and DeafBlind Communities"** (no trailing punctuation). White rounded announcement box above it (bold red "WE HAVE MOVED!" + Energy Center address); black background with yellow border for contrast. Callout styles live in base.css.
- Hero content (announcement box, headline, intro, buttons) is **center-aligned** — confirmed by user. Styles live under a clean "centered" class name in base.css.
- TDHHC logo as semi-transparent watermark (~12% opacity) spanning the full green hero, wide SVG with `object-fit: contain`; hidden in high-contrast mode.
- Header/nav: org name displayed next to the logo mark in the navigation bar, broken across **exactly three lines** as "Tyler Deaf and / Hard of Hearing / Center" — applied to all 12 pages. The name is now also visible and wrapping on small screens (previously hidden on mobile).
- Button system: green primary style (as used by "Request an Interpreter") is the guide for standalone CTAs. White/secondary buttons hero-only.
- Interpreters page: Coordinator contact card directly above embedded Cognito Forms form (form editable only in Cognito builder; site-side red warning note offered as alternative for "If less than 24..." line).
- Preferred PDF UX: links open the site's PDF viewer page, not direct downloads. Newsletter and Christmas Card buttons follow this; Christmas Card button labeled "Read / Download Card".
- Layout convention: all pages share the same main content structure; no offset standalone boxes.
- Typography/punctuation consistency matters; footer wording standardized across all pages.
- Accessibility is high priority: semantic headings, clear labels, screen-reader-friendly markup; watermark must not compromise text readability.

## Decisions, constraints & rationale

- Homepage headline's trailing `!` removed per user request — preserve exact casing, no punctuation.
- Hero center alignment explicitly confirmed by user ("Centered, it is!"); builds cleanly.
- Nav org name changed to three-line format per explicit user request; earlier single-line nav rule removed, and mobile visibility restored because the user wanted it wrapping there.
- Site-wide uniformity audit applied: homepage main-content wrapper aligned, Christmas Card section de-boxed, Interpreters punctuation cleanup, contact footer label unified.
- Org relocated to Energy Center (**719 West Front St, Suite 100, Tyler TX 75702**); address updated site-wide (all 12 footers, contact page, Maps link).
- New contact info: voice phone updated; email **info@tdhhc.org** across header contact bar, contact page, Volunteer, Events, Places of Worship. Interpreter Coordinator's (Jordyn Babyak) details intentionally unchanged per user.
- Historical event listings intentionally kept as historical records.
- Newsletter PDFs and calendar file still contain old address/email internally; would need regeneration from source — flagged to user.

## Open questions & assumptions

- Whether the moved announcement should appear on other pages — unresolved.
- Whether historical event listings should be changed — awaiting response.
- Whether PDFs/calendar will be regenerated with new address/email — awaiting decision.
- Whether the Coordinator card should also get new phone/email — unconfirmed.
- Whether "If less than 24..." red text is done in Cognito Forms or via site-side note.
- Whether Christmas Card Story section persists after the holiday season — unresolved.
- Whether watermark opacity (~12%) is accepted — only centering was confirmed.
- Whether nav org name should stay visible on small screens or be hidden again — user has not explicitly re-confirmed; check on next mention.
- Specific accessibility standards/assistive-tech requirements not yet specified.