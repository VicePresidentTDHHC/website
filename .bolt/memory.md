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
- Button system: green primary button style (as used by "Request an Interpreter") is the consistent styling guide for standalone CTA buttons. White/secondary buttons designed for dark hero backgrounds wash out on light backgrounds — avoid using them outside the hero.
- On the Interpreters page, the Interpreter Coordinator contact card sits directly above the request form so contact info is seen first.
- Interpreter request form is an **embedded external Cognito Forms** form; its internal text/styles can't be changed from site code — edits happen in the Cognito Forms builder. User wants the "If less than 24..." line shown in red (handled in Cognito Forms editor); site-side alternative (red warning note above the form) offered.
- Homepage has a **"Christmas Card Story by Feliciano Financial"** section below the Request interpreter services section.
- Preferred PDF UX pattern: links open the site's **PDF viewer page** (renders PDF in-browser with a download option) rather than direct-download links. Newsletter link already did this; the Christmas Card button was changed to match — now labeled **"Read / Download Card"** and opens the viewer page.

## Decisions, constraints & rationale

- Trailing `!` on main headline per user request; preserve exact casing (**DeafBlind**).
- Org relocated to Energy Center address (**719 West Front St, Suite 100, Tyler TX 75702**); announcement box added per user request.
- Address update is site-wide: all 12 page footers plus contact page office details and Google Maps link.
- Historical event listings on Events page (Sept/Nov at old Loop 323 location) intentionally left as historical records.
- Newsletter PDFs and calendar file still contain old address/email internally; not directly editable, would need regeneration from source. Flagged to user.
- Holiday event cleanup complete site-wide; unused banner CSS deleted when callouts are removed.
- Site-wide contact info updates (header contact bar on all 12 pages + contact page office section): new voice phone number and new email (**info@tdhhc.org**, replacing coordinator@tdhhc.org). Also applied to contact page "Email TDHHC" button and general contact mentions on Volunteer, Events, and Places of Worship pages.
- Per user instruction, Interpreter Coordinator's (Jordyn Babyak) contact details intentionally left unchanged (phone and email).
- Christmas Card section added per user request; its button switched from direct PDF download to the PDF viewer page because the user preferred the newsletter's in-browser viewing experience over forced download.

## Open questions & assumptions

- Assumes "main page heading" means the homepage primary headline.
- Specific accessibility standards/assistive-tech requirements not yet specified.
- Whether the moved announcement should appear on other pages is unresolved.
- Whether historical event listings should also be changed (user offered, no response yet).
- Whether PDFs/calendar will be regenerated to reflect new address/email — awaiting user decision.
- Whether the Coordinator card's contact details should also get the new phone/email — unconfirmed.
- Whether the "If less than 24..." red text will be done in Cognito Forms or via the site-side red warning note alternative.
- Whether the Christmas Card Story section should persist after the holiday season (seasonal content) is unresolved.