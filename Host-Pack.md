# Host pack

The **Bedrock Registry** behavior pack holds the catalog. This client only talks to that pack; it is not the catalog itself.

## Install

1. Download the `.mcaddon` from [CurseForge](https://www.curseforge.com/minecraft-bedrock/addons/bedrock-registry) or [GitHub Releases](https://github.com/xXDMOGXx/mcbe-registry/releases).
2. Import it. There is no resource pack.
3. If required for your addon to function, depend on it from your pack’s `manifest.json` ([Installation](Installation)).

**UUID:** `33303c67-a05d-4964-b2c3-ba7c42d8d3b6` (stable; this is what `dependencies` must list).

## Rules

- One host per world. Do not copy the host’s scripts into your addon.
- Players import the host themselves; Bedrock does not auto-download UUID dependencies.
- Pair this client with a current host. A client built for a different host will not get catalog replies.

The drop-in client script is on [this client’s Releases](https://github.com/xXDMOGXx/mcbe-registry-client/releases), not inside the host `.mcaddon`. See [Installation](Installation).