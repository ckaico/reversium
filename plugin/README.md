# Reversium

Turns anything you lawfully have into a saved, versioned blueprint, and compares your own build against it one change at a time. Start with `/reversium:reverse <file, link or description>`. For a scored, sourced verdict on a public tool or repo, use `/reversium:bullshit <link>`.

Install: `/plugin install reversium --marketplace ckaico/reversium`

One local MCP server on Node 20 or later. It keeps blueprints in `.reversium/` in your project, and has no accounts and no telemetry. Its only network requests are the ones `own_site_verify` and `own_site_headers` make to a site you prove you own. What it refuses is in [AUP.md](AUP.md). `dist/index.js` is built from `src/` in the main repository with `bun run build`.
