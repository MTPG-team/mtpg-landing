# Price report page (listwithandrew.ca/report)

Static page for the printed home price reports. Every report's QR code points here.

- `report/index.html`: the page (video, stats, offer, intake form).
- `report/thanks/index.html`: thank-you page with next steps.
- `report-assets/`: logos and headshot, referenced as `/report-assets/...`.

## What the host has to provide

The form posts JSON to `POST /api/report-lead` on the same site and expects a 2xx
before it sends the visitor to `/report/thanks/`. Fields:

`first_name, last_name, address, phone, email, notes, source ("Price Report"),
tag ("Price report"), page, submitted_at`

The endpoint should create or update the lead in Lofty: source "Price Report",
tag "Price report", assigned to Andrew, address and notes on the lead.
Keep any API key or webhook URL in the host's secrets, not in this repo.
