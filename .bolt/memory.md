# Project memory

## Product intent & audience

- Website for the **East Texas Resource Center**, serving **Deaf, Hard of Hearing, and DeafBlind communities** in East Texas.
- Homepage is the main entry/resource landing area. Site includes Home, About, Board, Services, Events, Interpreters, Resources, Places of Worship, Donate, Newsletter, Volunteer, and Contact pages (12 pages total).

## Brand personality & voice

- Inclusive, community-focused; welcoming tone.
- Exact community terms and capitalization required: **Deaf**, **Hard of Hearing**, **DeafBlind**.

## Visual design & UX direction

- Hero area is green; homepage primary headline: **"East Texas Resource Center for Deaf, Hard of Hearing, and DeafBlind Communities!"**
- White rounded announcement box above the headline in hero: bold red "WE HAVE MOVED!" plus new Energy Center address; black background with yellow border for high-contrast readability.
- Callout styles live in base.css alongside other callout styles.
- Accessibility is high priority: semantic headings, clear labels, screen-reader-friendly markup.
- On the Interpreters page, the Interpreter Coordinator contact card (Jordyn Babyak, VP/Voice/email) now sits directly above the request form so contact info is seen first.
- Holiday event styling fully removed; cleanup includes deleting unused banner CSS when a callout is removed.

## Decisions, constraints & rationale

- Trailing `!` on main headline per user request; wording/order finalized; preserve exact casing (**DeafBlind**).
- Org relocated to Energy Center address (**719 West Front St, Suite 100, Tyler TX 75702**); announcement box added per user request.
- Address update is site-wide: all 12 page footers plus contact page office details and Google Maps link point to the Energy Center location.
- Historical event listings on Events page (Sept/Nov events at old Loop 323 location) intentionally left unchanged as historical records.
- Newsletter PDFs and calendar file still contain the old address and old email internally; not directly editable, would need regeneration from source. Flagged to user.
- Holiday event cleanup complete site-wide.
- Site-wide contact info updates (header contact bar on all 12 pages + contact page office section): new voice phone number and new email (**info@tdhhc.org**, replacing coordinator@tdhhc.org). Email updates also applied to the contact page "Email TDHHC" button and general contact mentions on Volunteer, Events, and Places of Worship pages.
- Per user instruction, Interpreter Coordinator's (Jordyn Babyak) contact details intentionally left unchanged for both phone and email.
- Coordinator card moved above the request form on the Interpreters page per user request; card contact details untouched.

## Open questions & assumptions

- Assumes "main page heading" means the homepage primary headline.
- Specific accessibility standards/assistive-tech requirements not yet specified.
- Whether the moved announcement should appear on other pages is unresolved.
- Whether historical event listings should also be changed (user offered, no response yet).
- Whether PDFs/calendar will be regenerated to reflect new address/email — awaiting user decision.
- Whether the Interpreter Coordinator's card contact details should also get the new phone/email — still unconfirmed.