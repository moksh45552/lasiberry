# Render deployment

Create a Render Static Site from this repository. Build command: `npm run build`. Publish directory: `dist`. `render.yaml` includes the static site Blueprint. Directory routes are emitted as `index.html` inside each route directory; `404.html` is a separate not-found page. No SPA fallback is configured.

The GTM container `GTM-K8K65HTB` is loaded on all pages. Review its tags, consent behavior, and applicable privacy requirements before deployment. The site does not directly configure a GA4 measurement ID. Before launch, the publisher should provide a monitored contact address.
