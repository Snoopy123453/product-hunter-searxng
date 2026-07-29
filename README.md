# Product Hunter SearXNG on Render

Deploy this repository as a Render Web Service using Docker.

Environment variables:
- `SEARXNG_BASE_URL=https://product-hunter-searxng.onrender.com/`
- `SEARXNG_SECRET=<long-random-secret>`
- `SEARXNG_LIMITER=false`

After deploy, test:

`https://product-hunter-searxng.onrender.com/search?q=JOSAM+30000-5A-Z&format=json`
