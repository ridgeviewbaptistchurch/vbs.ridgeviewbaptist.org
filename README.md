# vbs.ridgeviewbaptist.org

Vacation Bible School registration and check-in for Ridgeview Baptist Church. Parents register online, staff check children in each night, and admins run reports.

**A push to `main` deploys to the live site.**

## Layout

- `worker/`: the API, a Cloudflare Worker using Hono, with D1 for data, R2 for logos and Cloudflare for email.
- `worker/schema.sql`: the database schema.
- `frontend/public/`: the static site, on Cloudflare Pages.
- `vbs-specs.md`: the project spec, including user roles.

## Run it locally

```sh
cd worker && npm install && cd ..
npm run dev:worker     # the API
npm run dev:frontend   # the site, in a second terminal
```

The Worker needs a `JWT_SECRET`. Put it in `worker/.dev.vars` for local use, and set it with `npx wrangler secret put JWT_SECRET` for the live Worker.

## Deploy

`.github/workflows/deploy.yml` deploys the Worker and then the site. It uses the `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID` repository secrets.

This system holds children's information. Never commit real registrations, passwords or exports.
