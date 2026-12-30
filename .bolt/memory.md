# Project memory

## Product intent & audience

- Website for the **East Texas Resource Center** (TDHHC), serving **Deaf, Hard of Hearing, and DeafBlind communities** in East Texas.
- 12 pages: Home, About, Board, Services, Events, Interpreters, Resources, Places of Worship, Donate, Newsletter, Volunteer, Contact.

## Brand personality & voice

- Inclusive, community-focused; welcoming tone.
- Exact community terms and capitalization required: **Deaf**, **Hard of Hearing**, **DeafBlind**.

## Visual design & UX direction

- Hero is green; homepage primary headline: **"East Texas Resource Center for Deaf, Hard of Hearing, and DeafBlind Communities!"** White rounded announcement box above it (bold red "WE HAVE MOVED!" + Energy Center address); black background with yellow border for contrast. Callout styles live in base.css.
- TDHHC logo now added as a semi-transparent watermark (~12% opacity) spanning the full green hero, using the wide SVG logo with `object-fit: contain` so it's never cropped at any size; hidden in high-contrast mode. Watermark opacity/position (centered vs. bottom) offered as adjustable.
- Button system: green primary style (as used by "Request an Interpreter") is the guide for standalone CTAs. White/secondary buttons wash out on light backgrounds — hero-only.
- Interpreters page: Coordinator contact card sits directly above the embedded Cognito Forms request form (form text/styles editable only in Cognito Forms builder; user wants "If less than 24..." line in red there; site-side red warning note offered as alternative).
- Preferred PDF UX: links open the site's PDF viewer page (in-browser with download option), not direct downloads. Newsletter and Christmas Card buttons follow this; Christmas Card button labeled "Read / Download Card".
- Layout convention: all pages share the same main content structure; sections flow consistently (no offset standalone boxes). Christmas Card Story section follows the standard homepage section styling.
- Typography/punctuation consistency matters; footer wording standardized across all pages.
- Accessibility is high priority: semantic headings, clear labels, screen-reader-friendly markup; hero watermark must not compromise text readability.

## Decisions, constraints & rationale

- Site-wide style/uniformity audit applied: homepage main-content wrapper aligned with other pages, Christmas Card section de-boxed, Interpreters punctuation cleanup, contact footer label unified. Site builds successfully after changes.
- Trailing `!` on main headline per user request; preserve exact casing.
- Org relocated to Energy Center (**719 West Front St, Suite 100, Tyler TX 75702**); announcement box per user request; address updated site-wide (all 12 footers, contact page, Maps link).
- New contact info: voice phone updated; email **info@tdhhc.org** (replacing coordinator@tdhhc.org) across header contact bar, contact page email button, and general mentions on Volunteer, Events, Places of Worship. Interpreter Coordinator's (Jordyn Babyak) details intentionally unchanged per user.
- Historical event listings (Sept/Nov, old Loop 323 location) intentionally kept as historical records.
- Newsletter PDFs and calendar file still contain old address/email internally; would need regeneration from source — flagged to user.
- Unused banner CSS deleted when callouts removed.

## Open questions & assumptions

- Whether the moved announcement should appear on other pages is unresolved.
- Whether historical event listings should be changed (user offered, no response).
- Whether PDFs/calendar will be regenerated with new address/email — awaiting user decision.
- Whether the Coordinator card should also get new phone/email — unconfirmed.
- Whether "If less than 24..." red text is done in Cognito Forms or via site-side note.
- Whether Christmas Card Story section persists after the holiday season — unresolved.
- Specific accessibility standards/assistive-tech requirements not yet specified.
- Whether the hero watermark's opacity/position (~12%, centered) is accepted or needs adjustment — awaiting user feedback.