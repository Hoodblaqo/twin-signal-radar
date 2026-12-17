# RAMN Traffic Observatory

A static GitHub Pages dashboard for inspecting a 30-day request-log export.

## Use
Open the published page and choose **Import request CSV**. Export request logs from your CDN or origin server and include a timestamp/date column. Optional columns: client IP and user-agent. A count/requests column can represent aggregated request totals; without it, each CSV row counts as one request.

The dashboard keeps imported data in browser memory only. It does not upload the CSV. Bot detection is a user-agent heuristic, and the suspicious-source indicator is a coarse volume threshold—not proof of a DDoS attack.

## Important limitation
GitHub Pages is static hosting. It cannot observe requests sent to another website or securely hold a Cloudflare/API secret. Automatic live analytics require a server-side collector or provider analytics API; never put an API token in public JavaScript.
