# RAMN Page Traffic Monitor

A static GitHub Pages dashboard that counts JavaScript-enabled page loads in the current browser and keeps a rolling 30-day local history.

## Important limitations

GitHub Pages does not expose raw HTTP request logs, visitor IP addresses, or server-side user-agent data to static page JavaScript. This project therefore counts only page loads that execute JavaScript, stores the count in that browser's local storage, and cannot aggregate visitors across devices or reliably classify bots. It is not a server request counter or DDoS detector.

For global analytics or raw request/bot telemetry, connect an external analytics provider or host/proxy the site behind a service that provides request logs.
