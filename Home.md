# Bedrock Registry client

This library talks to the **Bedrock Registry** host pack from your addon’s scripts.

The host is a shared catalog in the world. It does not craft, place blocks, or open screens. Addons **register** documents (items, blocks, recipes, fluids, loot, and the rest) and **query** them (`get`, `list`, and for recipes, `match` / `result`).

Vanilla Minecraft content is already on the host. Register only what your pack adds.

**Start here**

1. [Installation](Installation)
2. [Quick start](Quick-Start)
3. [Register template](Template)
4. [Registering](Registering)
5. [Asking the catalog](Asking-the-Catalog)

**Also**

- [API reference](API-Reference)
- [Subscribing](Subscribing)
- [Tracking](Tracking)
- [Host pack](Host-Pack)
- [Dependencies](Dependencies)
- [Troubleshooting](Troubleshooting)

**Links**

- npm: [@mcbe-registry/client](https://www.npmjs.com/package/@mcbe-registry/client)
- Single-file client (no bundler): `bedrock-registry-client.js` [on GitHub Releases](https://github.com/xXDMOGXx/mcbe-registry-client/releases)
- Register template (fill-in, no query): `bedrock-registry-register.js` on the same Release
- Pack-to-pack messaging: [mcbe-ipc](https://github.com/OmniacDev/MCBE-IPC) (required in your pack; see [Dependencies](Dependencies))
- Host pack: [CurseForge — Bedrock Registry](https://www.curseforge.com/minecraft-bedrock/addons/bedrock-registry)

