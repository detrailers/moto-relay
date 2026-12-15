# Booking location types and Central Dispatch QA

## Source and persistence

`/book-shipment` renders `src/components/booking-form.tsx`; its JSON POST goes to
`/api/booking`. Both selections start blank and are required independently.
The API accepts only the endpoint's exact choices after trimming surrounding
whitespace. Pricing, prepared-link values, payment links, contact fields,
terms, attribution, and email delivery behavior are unchanged.

This repository has no booking database, historical booking editor, or Central
Dispatch integration/export. Its existing durable booking record is the
notification delivered through Resend to `QUOTE_RECIPIENT_EMAIL`. Both new
fields are included in that record and repeated in its dispatch checklist.
A successful response means the mail provider accepted the notification; it
is not independent confirmation of mailbox delivery or a saved Central load.
No storage migration or historical backfill is performed.

## Mapping checklist

| Booking field | Customer choice | Central field to verify | Central category |
| --- | --- | --- | --- |
| `pickupLocationType` / `deliveryLocationType` | Residential | Location type | Residence |
| `pickupLocationType` / `deliveryLocationType` | Commercial | Location type | Commercial business |
| `pickupLocationType` / `deliveryLocationType` | Auction | Location type | Auction |
| `pickupDate` | Latest customer-confirmed booking date | Ready / available date | Same calendar date |

Central's menu was checked on 2026-12-14 and offers Residence, Commercial
business and Auction (among others). The booking email's Central Dispatch
checklist prints the Central label directly. Bookings made on the older form
(Residence, Dealership, Business) are shown as "(older form choice)"; confirm
the Central category before posting. Moto Relay does not use order numbers; none is asked for or shown.

## Before posting an authorized load

1. Read the latest booking record and customer-confirmed updates; identify the
   customer and timestamp. Do not rely on an older quote, form link, or listing.
2. Verify both saved location types against that record. For old records with
   either field absent/blank, contact the customer through the authorized workflow
   and record the answer before proceeding. Never assume Residence. Unsupported
   values are flagged as unrecognized, including delivery Auction or the earlier
   proposed “Commercial Business” label.
3. Verify the latest ready date with the booking; compare the actual calendar
   date with Central's ready/available date, avoiding timezone date shifts.
4. Compare the two location types to Central's actual menu. Resolve any mismatch
   before saving/posting. Preserve all existing shipment and payment details.

## Independently verify after saving

Reopen the saved listing from Central's listing view or a fresh view; do not use
only the still-open edit form or a success toast as evidence. Read both persisted
location types and the ready date back from that saved record. Compare them to
the latest booking. Record:

- Booking customer and source timestamp/version.
- Central listing ID and URL.
- Expected and saved pickup type, delivery type, and ready date.
- Verification time and verifier; pass/fail and any mismatched labels.

Mark dispatch QA complete only after all three saved values match. If a saved
value is missing or different, stop and report it; corrections require the
normal authorization for that listing. This code change does not authorize any
live posting, modification of Bob's listing, or automation changes.

## Local checks and deployment

Run `npm run test:booking`, `npm run lint`, and `npm run build` with the locked
dependencies installed. The test harness loads the real validator, route,
notification builder and server-rendered form. Resend is replaced before loading
the route and network fetch is blocked; no forms or emails are sent externally.
Tests cover every valid pair, forbidden/missing values, old records, required
blank controls, prepared values, pricing/terms regressions, and provider failure.

After authorization, integrate this change into the release repository, run the
checks, and use its normal deployment process. Confirm the deployed form's
visible choices without submitting a real customer booking. Production mailbox
receipt and Central saved-field verification remain operational checks for the
next authorized real booking/load; local mocked tests do not claim either one.
