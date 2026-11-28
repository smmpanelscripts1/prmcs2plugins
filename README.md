# PRM CS2 Plugin Installer

Install / remove MetaMod, CounterStrikeSharp, and CSS plugins from the panel.

- Client: `/server/{id}/plugin-install`
- Admin: catalog and custom packages (`github:owner/repo` or zip URL)
- Release index: Discord `#plugin-releases` + GitHub CSS search → `data/discord-plugin-releases.json`

Volume writes go through `prm-plugin-helper` (default `http://prm-plugin-helper:8100`). Override with `PRM_PLUGIN_HELPER_URL` / `PRM_VOLUMES`. Identifier: `prmcsplugins`.

Restart the game server after install. Framework uninstall is disabled.

## Install

```bash
blueprint -install prmcsplugins
```
