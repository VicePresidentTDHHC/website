# Project memory

## Product intent & audience

- Website for the **East Texas Resource Center**, serving **Deaf, Hard of Hearing, and DeafBlind communities** in East Texas.
- Homepage is the main entry/resource landing area. Site includes Home, About, Board, Services, Events, Interpreters, Resources, Places of Worship, Donate, Newsletter, Volunteer, and Contact pages.

## Brand personality & voice

- Inclusive, community-focused; welcoming tone.
- Exact community terms and capitalization required: **Deaf**, **Hard of Hearing**, **DeafBlind**.

## Visual design & UX direction

- Hero area is green; homepage primary headline: **"East Texas Resource Center for Deaf, Hard of Hearing, and DeafBlind Communities!"**
- White rounded announcement box above the headline in hero: bold red "WE HAVE MOVED!" plus new Energy Center address.
- Callout styles live in base.css alongside other callout styles.
- Accessibility is high priority: semantic headings, clear labels, screen-reader-friendly markup; announcement box uses black background with yellow border for high-contrast readability.
- Homepage previously featured a "KissFist Christmas" holiday event callout; now removed (see Decisions).

## Decisions, constraints & rationale

- Trailing `!` on main headline per user request; wording/order finalized; preserve exact casing (**DeafBlind**).
- Org relocated to Energy Center address (**719 West Front St, Suite 100, Tyler TX 75702**); announcement box added per user request.
- Address update is site-wide: all 12 page footers plus the contact page office details and "Open in Google Maps" link now point to the Energy Center location.
- Historical event listings on the Events page (Sept/Nov events held at old Loop 323 location) intentionally left unchanged as historical records.
- Newsletter PDFs and calendar file still contain the old address internally; not directly editable, would need regeneration from source. Flagged to user.
- Holiday (KissFist Christmas) event callout removed from homepage after the event ended, per user request. Events page banner with Zeffy ticket link intentionally left in place; user may decide to remove it.
- No authoritative `.bolt/prompt` provided; context inferred from turns.

## Open questions & assumptions

- Assumes "main page heading" means the homepage primary headline.
- Specific accessibility standards/assistive-tech requirements not yet specified.
- Whether the moved announcement should appear on other pages is unresolved.
- Whether historical event listings should also be changed (user offered, no response yet).
- Whether the Events page holiday banner/Zeffy ticket link should be removed — awaiting user decision.
- Whether PDFs/calendar will be regenerated to reflect the new address — awaiting user decision.