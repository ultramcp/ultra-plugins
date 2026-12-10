# Ultra for Google Antigravity

Antigravity (the Antigravity App, the Antigravity CLI `agy`, the Antigravity IDE, and Remote Agents) installs **plugins**. A plugin is a folder with a manifest (`plugin.json`, or `.antigravity-plugin/plugin.json` in a repository that also serves other clients), an optional `mcp_config.json` for MCP servers, and optional `skills/`. The Antigravity Marketplace lists curated Google plugins (`antigravity-plugins-official`) and partner plugins (`antigravity-plugins-partners`). Partners submit through the [Antigravity Marketplace partner intake form](https://forms.gle/2EX5RFYPoJe1UgxR9).

Sources: [Build plugins](https://antigravity.google/docs/build-plugins/), [Plugins](https://antigravity.google/docs/plugins/), [Marketplace](https://antigravity.google/docs/marketplace/), [MCP](https://antigravity.google/docs/mcp).

**Publication state:** prepared, not yet submitted. This repository is a multi-client plugin repository, so the Antigravity manifest is [`.antigravity-plugin/plugin.json`](../../.antigravity-plugin/plugin.json) at the repository root. It takes precedence over the Agent Plugins `plugin.json` at the root. Antigravity loads MCP servers only from `mcp_config.json`, so the root [`mcp_config.json`](../../mcp_config.json) points at the same endpoint as `mcp.json`.

## Install

Before the Marketplace lists Ultra, install the plugin from this repository with the Antigravity CLI:

```text
agy plugin install https://github.com/ultramcp/ultra-plugins
```

Or add only the MCP server to a user or workspace config. Merge this into `~/.gemini/config/mcp_config.json` (user) or `.agents/mcp_config.json` (workspace):

```json
{
  "mcpServers": {
    "ultra": {
      "serverUrl": "https://www.ultramcp.com/mcp"
    }
  }
}
```

Once Ultra is published in the partner Marketplace, these links open it:

```text
antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/ultra
antigravity://plugin/ultra?marketplace=antigravity-plugins-partners
agy plugin install ultra@antigravity-plugins-partners
```

Web card: `https://antigravity.google/docs/marketplace/?plugin=ultra#browse-marketplace-plugins`.

## Authentication

Ultra uses OAuth for each person. The plugin ships no API key, token, or OAuth client secret.

- Ultra's authorization server (`https://www.ultramcp.com/api/auth`) publishes a `registration_endpoint`, so Antigravity registers its own OAuth client through Dynamic Client Registration (DCR).
- On 10 Dec 2026, a DCR request to Ultra with each Antigravity redirect URI succeeded: `https://antigravity.google/oauth-callback` (App, CLI, IDE) and `https://antigravity.google.com/oauth/callback` (Remote Agents).
- Ultra's metadata does not advertise `client_id_metadata_document_supported`, so CIMD is not used. DCR covers both surfaces, so no pre-registered client is needed.

Sign in at ultramcp.com when Antigravity asks. Access follows that person's workspace permissions.

## Validate

```text
agy plugin validate .
agy plugin validate --json . | jq -e '
  .manifest as $manifest |
  [.findings[] | select(
    .severity == "error" or (
      .severity == "warning" and
      (.file != ".mcp.json" and .file != "mcp.json" and .file != "AGENTS.md") and
      (.file != "plugin.json" or $manifest == "plugin.json")
    )
  )] | length == 0
'
```

The second command is the CI check from the [multi-tool repository guidance](https://antigravity.google/docs/build-plugins/#warnings-in-multi-tool-repositories). It ignores the expected warnings for `.mcp.json`, `mcp.json`, and the shadowed root `plugin.json`. Checked with Antigravity CLI 1.5.27 on 10 Dec 2026: 0 errors, and only those three expected warnings.

## Marketplace checklist

From the [pre-publish checklist](https://antigravity.google/docs/build-plugins/#pre-publish-checklist-and-common-pitfalls):

| Requirement | Status |
| --- | --- |
| `agy plugin validate` with 0 errors | Pass (only expected multi-tool warnings) |
| `name` lowercase kebab-case, no "Antigravity"/"Gemini" prefix | Pass: `ultra` |
| `displayName`, `description` (120–160 characters), `version`, `author` | Pass: description is 124 characters |
| `logo`: bundled 1:1 square, at least 128x128 | Pass: `assets/logo.png`, 1024x1024, square with dark background |
| `suggestedPrompts` (up to 3) | Pass: 3 |
| `README.md` at the plugin root | Pass: repository `README.md` |
| OAuth: open DCR or both redirect URIs allowlisted | Pass: open DCR |
