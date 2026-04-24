# TREVEX API Documentation (Fern)

This folder is a self-contained Fern project. Fern reads `fern/` at the root of
a repo, so drop this folder into a docs repo (or into the main repo) as-is.

## Folder layout

```
fern/
|-- fern.config.json       # organization + Fern CLI version
|-- docs.yml               # site config: nav, colors, logo, domain
|-- openapi/
|   `-- openapi.yml        # the API spec Fern auto-detects
|-- pages/                 # MDX narrative pages referenced from docs.yml
|   |-- overview.mdx
|   |-- authentication.mdx
|   |-- quickstart.mdx
|   |-- kyb-lifecycle.mdx
|   |-- user-verification.mdx
|   |-- webhooks.mdx
|   `-- errors.mdx
`-- assets/                # you need to drop these in
    |-- logo-light.svg
    |-- logo-dark.svg
    |-- favicon.ico
    |-- dm-sans-regular.woff2
    |-- dm-sans-medium.woff2
    `-- dm-sans-bold.woff2
```

The `assets/` folder isn't in this bundle - drop in the TREVEX logo files and
DM Sans font files before publishing. Until then, Fern falls back to its
default logo and a system sans-serif.

## One-time setup

1. Install the Fern CLI globally:
   ```bash
   npm install -g fern-api
   ```
2. From the repo root (the folder *containing* `fern/`), log in:
   ```bash
   fern login
   ```

## Preview locally

```bash
fern docs dev
```

Opens `http://localhost:3000` with hot reload. Edit any `.mdx` or the OpenAPI
spec and the browser updates.

## Validate before publishing

```bash
fern check
```

Flags broken links, invalid OpenAPI, unreferenced pages, and nav inconsistencies.

## Publish

```bash
fern generate --docs
```

First publish puts the site at `trevex.docs.buildwithfern.com`. Once DNS is
ready, uncomment the `custom-domain: docs.trevex.io` line in `docs.yml` and
add the CNAME Fern prints in its docs dashboard.

## Where to edit things

| I want to...                         | Edit                                                  |
| ------------------------------------ | ----------------------------------------------------- |
| Add or change an endpoint            | `openapi/openapi.yml`                                 |
| Reorder the sidebar                  | `docs.yml` (the `navigation` block)                   |
| Change colors, logo, or font         | `docs.yml` (`colors`, `typography`, `logo`)           |
| Add a new narrative page             | New `.mdx` in `pages/` + list it in `docs.yml`        |
| Change API error descriptions        | `pages/errors.mdx`                                    |
| Add code samples to an endpoint      | Use `x-fern-examples` in the OpenAPI path             |
| Connect a custom domain              | Uncomment `custom-domain` in `docs.yml`               |

## Notes for the TREVEX team

- The OpenAPI spec is the source of truth for the API reference. If Neosoft
  changes an endpoint, update `openapi/openapi.yml` and Fern regenerates the
  reference on next publish.
- Narrative content (overview, webhook explanation, flow diagrams, etc.) lives
  in `pages/*.mdx`, not in the OpenAPI spec. Write docs the same way you write
  a product page - paragraphs, examples, callouts. Fern's MDX components live
  in the Fern docs: https://docs.buildwithfern.com/

- Webhook documentation is under `pages/webhooks.mdx`. OpenAPI 3.0 doesn't
  model webhooks well, so the MDX page is where partners will actually read
  about them.
