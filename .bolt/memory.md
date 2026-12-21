# Project memory

## Product intent & audience

- Website for the **East Texas Resource Center**, serving **Deaf, Hard of Hearing, and DeafBlind communities** in East Texas.
- Homepage is the main entry/resource landing area.

## Brand personality & voice

- Inclusive, community-focused; welcoming tone.
- Exact community terms and capitalization required: **Deaf**, **Hard of Hearing**, **DeafBlind**.

## Visual design & UX direction

- Hero area is green; homepage has a primary headline: **"East Texas Resource Center for Deaf, Hard of Hearing, and DeafBlind Communities!"**
- White rounded announcement box sits above the headline in the hero: bold red "WE HAVE MOVED!" plus new address (**719 West Front St, Suite 100, Tyler TX 75702** — Energy Center).
- Callout styles live in base.css alongside other callout styles.
- Accessibility is high priority: semantic headings, clear labels, screen-reader-friendly markup, and a high-contrast theme where the announcement box uses black background with yellow border for readability.

## Decisions, constraints & rationale

- Added trailing `!` to main headline per user request; wording/order finalized; preserve exact casing (**DeafBlind**).
- Org has moved to the Energy Center address; announcement box added per user request.
- Footer still shows old address (1828 ESE Loop 323, Suite LL-14, Tyler TX 75701); user has been asked whether to update it — pending.
- No authoritative `.bolt/prompt` provided; context inferred from turns.

## Open questions & assumptions

- Assumes "main page heading" means the homepage primary headline.
- Specific accessibility standards/assistive-tech requirements not yet specified.
- Whether the moved announcement should appear on other pages is unresolved.
- Whether footer (and any other old-address references) should be updated is awaiting user confirmation.