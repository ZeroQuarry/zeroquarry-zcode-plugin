# zeroquarry-zcode-plugin

ZCode plugin and local marketplace repository for [ZeroQuarry](https://zeroquarry.com), built around ZeroQuarry's [**skills-over-MCP** architecture]().

## Layout

```text
zeroquarry-zcode-plugin/
├── marketplace.json                        # ZCode marketplace catalog
└── plugins/
    └── zeroquarry/
        ├── .zcode-plugin/plugin.json       # ZCode plugin manifest
        ├── .mcp.json                       # Streamable HTTP MCP connection to mcp.zeroquarry.com (OAuth)
        ├── skills/zeroquarry/SKILL.md      # Thin entrypoint routing to live MCP-served skills & org policy
        ├── commands/zeroquarry/            # namespaced slash commands — see plugins/zeroquarry/README.md
        └── README.md
```

## How skills over MCP work here

Rather than duplicating ZeroQuarry's skill documents statically (which would drift on every release and omit account-specific org policy skills), the plugin ships a single thin `zeroquarry` entrypoint skill and three slash commands that query the live ZeroQuarry MCP server:

- **Progressive discovery:** `list_skills` (metadata only: name, description, `skill://` URI, advertised supporting files) → `load_skill` (full `SKILL.md` or supporting reference file via `file`), and automatically compatible with native MCP Skills (SEP-2640 `skills/list` / `skills/get`) when clients adopt it.
- **Org security policy:** Per-account rendered `sdlc-*` / `compliance-*` policy skills served by ZeroQuarry are discovered and loaded dynamically from the same MCP connection.
- **Zero-secret config:** `.mcp.json` points at `https://mcp.zeroquarry.com` and authenticates via ZeroQuarry's RFC 9728 OAuth browser sign-in flow.

## Local installation in ZCode

1. Open **Plugin Marketplace → Add → Add Plugin Marketplace**.
2. Paste `https://github.com/ZeroQuarry/zeroquarry-zcode-plugin` and click **Add**.
3. Open **Personal**, select this marketplace, open **ZeroQuarry**, and click **Install**.
4. Start a new task; the plugin's MCP server signs in to ZeroQuarry through the browser on first use.

## License

MIT — see [LICENSE](LICENSE). The same notice ships inside the plugin package at [`plugins/zeroquarry/LICENSE`](plugins/zeroquarry/LICENSE) so the installed plugin carries it.
