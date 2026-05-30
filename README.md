# tsukai-static

Publicly-hosted static artifacts for the [tsukai](https://github.com/tsukai-mcp) manifest format, served via GitHub Pages.

## JSON Schema

The tsukai manifest JSON Schema (v1) is published at:

```
https://tsukai-mcp.github.io/tsukai-static/manifest/v1.json
```

Manifest files reference it via their `$schema` field so editors and validators can resolve it.

## Source

These artifacts are synced from the source repository `tsukai-mcp/tsukai-manifest` (private), which generates the schema from the Rust type definitions. This repo holds only the published, static output — do not edit `manifest/v1.json` here by hand; regenerate it upstream.

## Canonical URL (planned)

The GitHub Pages URL above is the **interim** host. The canonical custom-domain URL `https://tsukai.yaoyorozu.industries/manifest/v1.json` is planned — see [`tsukai-mcp/tsukai-manifest#22`](https://github.com/tsukai-mcp/tsukai-manifest/issues/22) for the custom-domain and infrastructure work.
