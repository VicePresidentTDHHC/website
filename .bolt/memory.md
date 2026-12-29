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
- Button system: green primary button style (as used by "Request an Interpreter") is the consistent styling guide for standalone call-to-action buttons. White/secondary buttons designed for dark hero backgrounds are washed out on light backgrounds — avoid using them outside the hero.
- Homepage "View all events" and "View the PDF" buttons were corrected from washed-out white style to the green primary style.
- On the Interpreters page, the Interpreter Coordinator contact card sits directly above the request form so contact info is seen first.
- Interpreter request form is an **embedded external Cognito Forms** form; its internal text/styles can't be changed from site code — form styling edits happen in the Cognito Forms builder.
- User wants the "If less than 24..." line in the form displayed in red (handled in Cognito Forms editor); site-side alternative offered (red warning note above the form).
- Homepage has a **"Christmas Card Story by Feliciano Financial"** section below the Request interpreter services section, with a **View the PDF** button opening the attached Christmas story PDF in a new tab.

## Decisions, constraints & rationale

- Trailing `!` on main headline per user request; wording/order finalized; preserve exact casing (**DeafBlind**).
- Org relocated to Energy Center address (**719 West Front St, Suite 100, Tyler TX 75702**); announcement box added per user request.
- Address update is site-wide: all 12 page footers plus contact page office details and Google Maps link point to the Energy Center location.
- Historical event listings on Events page (Sept/Nov events at old Loop 323 location) intentionally left unchanged as historical records.
- Newsletter PDFs and calendar file still contain the old address and old email internally; not directly editable, would need regeneration from source. Flagged to user.
- Holiday event cleanup complete site-wide; unused banner CSS deleted when callouts are removed.
- Site-wide contact info updates (header contact bar on all 12 pages + contact page office section): new voice phone number and new email (**info@tdhhc.org**, replacing coordinator@tdhhc.org). Email updates also applied to the contact page "Email TDHHC" button and general contact mentions on Volunteer, Events, and Places of Worship pages.
- Per user instruction, Interpreter Coordinator's (Jordyn Babyak) contact details intentionally left unchanged for both phone and email; card contact details untouched.
- Christmas Card Story section added on homepage per user request with the provided PDF asset.
- Button consistency fix per user correction: use green primary style as the reference for CTA buttons; low-contrast white-on-white styling was rejected.

## Open questions & assumptions

- Assumes "main page heading" means the homepage primary headline.
- Specific accessibility standards/assistive-tech requirements not yet specified.
- Whether the moved announcement should appear on other pages is unresolved.
- Whether historical event listings should also be changed (user offered, no response yet).
- Whether PDFs/calendar will be regenerated to reflect new address/email — awaiting user decision.
- Whether the Coordinator card's contact details should also get the new phone/email — still unconfirmed.
- Whether the "If less than 24..." red text will be done in Cognito Forms, or if the user wants the site-side red warning note alternative instead.
- Whether the Christmas Card Story section/announcement should persist after the holiday season (seasonal content) is unresolved.