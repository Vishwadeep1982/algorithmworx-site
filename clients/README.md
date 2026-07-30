# Client Engagement Pages

This is the "Option C" private portal pattern: no login system, no database — just unlisted, unindexed pages, one per active client, that feel like a real client dashboard.

## Security model — read this before using it for anything sensitive

**Anyone with the URL can view the page. There is no password.** This is fine for status updates, deliverable summaries, and non-sensitive progress info — the same category of thing you might otherwise send in a status email. It is **not** appropriate for anything genuinely confidential (specific security vulnerabilities, sensitive financial data, personally identifiable information). If a client's content needs real access control, that's the signal to move to the Option B upgrade (Netlify Identity login) mentioned in the site strategy notes, not to put it on one of these pages.

Two things keep these pages "private enough" for their intended purpose:
1. `robots.txt` excludes `/clients/` from search engine indexing
2. They're never linked from anywhere on the public site — only shared directly with the client

Use a long, non-guessable slug in the filename/URL (not just the company name) if the content is more sensitive than the sample — e.g. `northbridge-health-8f3k2p.html` rather than `northbridge-health.html`.

## How to create a new client page

1. Copy `northbridge-health-sample.html` to a new file, e.g. `clients/[client-name].html`
2. Remove the `<div class="sample-banner">...</div>` line near the top — that's only for the demo page
3. Update:
   - Page `<title>`
   - Engagement head (client name, start date, current stage, last updated)
   - Stage tracker (`done` / `current` classes — move these as the engagement progresses)
   - Agent inventory table rows
   - Deliverables list
   - Next steps list (add/remove `done` class as items complete)
4. Send the client the direct link — don't add it to any nav menu or sitemap

## Updating an existing client's page

Just edit the file directly and push — same as any other page. There's no backend, so "updating the portal" is literally editing HTML and deploying, same workflow as the rest of the site.
