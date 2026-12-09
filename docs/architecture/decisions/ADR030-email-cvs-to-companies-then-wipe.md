# ADR030: Email CVs to companies, then wipe

Status: Accepted
Date: 2026-12-04

## Context

Nothing personal may expire while the API is stopped for about eleven months. An expiring download link needs the API to be running. Companies need their saved students' CVs after the event.

## Decision

We will run a wrap-up at the end of each edition, from the 2027 edition on. The API emails each company's employees one message with a ZIP of the CVs they saved, split across several emails if it is too large for the mail server. It deletes the check-ins after the attendance export is delivered. Then it wipes the CV files and the saved-student records. Avatars and audit entries are not wiped. The ops controller leaves the post-event phase only after the wrap-up is done. The privacy policy states that companies receive a copy and are responsible for it, and the version that adds this needs a new consent. The 2026 edition is wrapped up by hand on the monolith.

## Consequences

No personal data is left to expire during the off-season.

The failure behaviour is not defined yet: a failed email, a partial send, a retry and what the admin sees. A wipe must not run before every delivery. The mailbox and its limits are open. We rejected time-based retention with a wake-up in the off-season, and an expiring download link.
