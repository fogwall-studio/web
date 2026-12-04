# fogwall.studio

The Fogwall Studio website. For now a single landing page.

Plain static HTML and CSS in `public/`, no build step. The Press Start 2P font (SIL Open Font
License) is self-hosted in `public/assets/`. Deployed as a Cloudflare Worker with static assets
(see `wrangler.jsonc`) via Workers Builds on every push to `main`.

To preview locally: `python3 -m http.server 8000 --directory public` and open http://localhost:8000
