# voipappz website

Democratize VoIP communication. No vendor lock-in.

Plain HTML site: `index.html`, `style.css`, `images/`, `logos/`. No build step. Open `index.html` in a browser or serve the folder with any static web server.

Edit `index.html` directly; changes go live on GitHub Pages after a push to `main`.

The home page embeds the console chat widget from `https://console.voipappz.com:9443`.
Its CSP permits scripts and chat requests only to that console origin. The console
must have a valid TLS certificate, a home organization (`CONSOLE_ORGANIZATION`),
`WIDGET_ORIGINS=https://voipappz.com,https://www.voipappz.com`, and a server-side
`GEMINI_API_KEY`. The page contains no model key or support-agent credentials.

Before publishing, verify the widget opens and a message receives a reply from the
real site origin. The console on port 9443 must be reachable first.
