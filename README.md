# Zyx Tools Marketplace

Plugin catalog for Zyx tooling across Claude Code and Codex-compatible hosts.

This repository publishes marketplace metadata for Zyx authoring plugins. It does not run an MCP server.

## Catalogs

- `.claude-plugin/marketplace.json`: Claude Code catalog
- `.agents/plugins/marketplace.json`: Codex-compatible catalog

Production and staging variants are available so plugin changes can be tested before promotion.

## Plugins

| Plugin | Environment | Source branch |
|---|---|---|
| `zyx-prd` | Production | `main` |
| `zyx-stg` | Staging | `staging` |

Both provide these skills. Staging skill names end in `-stg`.

- `zyx-authoring-pipeline`
- `zyx-source-pack-mcp`
- `zyx-idea-bundle-mcp`
- `zyx-product-bundle-mcp`
- `zyx-question-authoring-mcp`
- `reference-question-ingest`
- `zyx-admin-operations`
- `zyx-blog-mcp`
- `zyx-content-revisions`
- `zyx-forms-mcp`
- `zyx-media-mcp`
- `zyx-operation-recovery`
- `zyx-modular-assessment-mcp`
- `bahasa-ajar`
- `instructional-language`
- `visual-teknik`

## Architecture

```text
Claude / Codex host
       │
       ▼
Zyx Tools Marketplace
       │
       ▼
zyx-authoring-mcp
       │
       ▼
Remote Zyx Authoring MCP
```

Related repository: [`Zyx-Academy/zyx-authoring-mcp`](https://github.com/Zyx-Academy/zyx-authoring-mcp)

## Installation

Claude Code:

```text
/plugin marketplace add Zyx-Academy/zyx-marketplace
/plugin install zyx-prd@zyx-tools
```

Use `zyx-stg@zyx-tools` for staging. In a Codex-compatible host, add this marketplace and select the plugin for the intended environment.

If you installed `zyx-authoring-mcp` or `zyx-authoring-mcp-staging`, uninstall it first, then install `zyx-prd` or `zyx-stg`. Complete the sign-in flow again if the host asks.
