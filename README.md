# whatthefuckshouldlukashaveforlunch

[![GitHub License](https://img.shields.io/github/license/dotWee/whatthefuckshouldlukashaveforlunch.com)](./LICENSE)

_what the fuck should lukas have for lunch?_

This is a Cloudflare Worker that picks a random dish from the [OTH Regensburg](https://www.oth-regensburg.de) canteen menu for today.

## Tech Stack

- Cloudflare Workers with [Wrangler](https://developers.cloudflare.com/workers/wrangler/)
- [Hono](https://hono.dev/) for routing and HTML responses
- STWNO weekly CSV feed fetched at the edge
- Vitest for menu parsing and suggestion behavior
- GitHub Actions CI

## How It Works

1. The worker resolves today's date in `Europe/Berlin`.
2. It computes the STWNO week number (Monday-based, week 1 starts on the first Monday of the year) and downloads the weekly CSV:
   `http://www.stwno.de/infomax/daten-extern/csv/UNI-R/{weekNumber}.csv`
3. The parser decodes the Latin-1 feed, reads semicolon-separated rows, filters the `datum` column to today, and cleans bracketed allergen annotations from dish names.
4. A uniformly random dish is selected and displayed.
5. If the feed cannot be loaded or no meal exists for today, the user is redirected to `/closed`.

## Configuration

Canteen settings live in `wrangler.jsonc` as Worker vars:

```jsonc
{
  "vars": {
    "CANTEEN_NAME": "OTH Regensburg canteen",
    "WEEKLY_MENU_URL_TEMPLATE": "http://www.stwno.de/infomax/daten-extern/csv/UNI-R/{weekNumber}.csv",
    "TIMEZONE": "Europe/Berlin",
    "HTTP_TIMEOUT_SECONDS": "10"
  }
}
```

Override them per environment with `wrangler.jsonc` env blocks or `wrangler secret` / dashboard variables.

Workers Previews do not inherit production vars. Branch Previews use the same public canteen settings from the `previews.vars` block in `wrangler.jsonc`.

Preview URLs are served from `workers.dev` as `<preview-name>-whatthefuckshouldlukashaveforlunch-com.lukas-3fd.workers.dev`. Production stays on the custom domain, with the production `workers.dev` hostname disabled.

## Development

Requires Node.js 24 or newer.

```bash
npm install
npm run dev
```

Then open [localhost:8787](http://localhost:8787).

Run the quality gate (typecheck, ESLint, tests):

```bash
npm run check
```

The worker exposes a health endpoint at `/healthz`.

## Deploy

A successful **ci** run on the default branch deploys the Worker with GitHub Actions. You can also run the **deploy** workflow manually from the Actions tab; that path skips CI and deploys the selected ref.

Pull requests from this repository also get a Worker Preview after **ci** passes. The preview job records the Preview URL as a GitHub Deployment, so the pull request can show **View deployment**. Preview URLs are public on `workers.dev`.

The workflow uses these repository secrets:

- `CLOUDFLARE_API_TOKEN`
- `CLOUDFLARE_ACCOUNT_ID`

Local deploys still work:

```bash
npm run deploy
```

## Project Structure

- `src/` contains the Worker, CSV parser, date helpers, and HTML templates.
- `public/` contains static assets served by Workers Assets.
- `test/` contains Vitest coverage for parsing, dates, selection, and suggestion flow.

## License

Copyright (c) 2016 Lukas 'dotwee' Wolfsteiner <lukas@wolfsteiner.media>

Licensed under the [_Do What The Fuck You Want To_](/LICENSE) public license.
