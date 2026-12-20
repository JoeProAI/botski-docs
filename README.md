# Botski docs (Mintlify)

Standalone Mintlify docs folder for Botski (bot.ski). It is portable: drop the whole folder into a dedicated `botski-docs` repo, or into a `/docs-site` folder of `RichSilverX/botski`, and point the Mintlify project at that location.

## Preview locally

```bash
mint dev
```

## Check

```bash
mint validate
mint broken-links
```

## Notes

- Config is `docs.json`. There is no `mint.json`.
- The logo and favicon use `logo/botski-face.svg` as a placeholder. Rich can swap the mark later.
- Learn and glossary pages link to bot.ski, so bot.ski stays the single source of truth.
- The MCP pages describe the draft Botski MCP server on branch `joe/mcp-server`, which is not deployed yet.
- Facts come from `RichSilverX/botski` main at `ddf3639` and live bot.ski pages checked on December 19, 2026.
