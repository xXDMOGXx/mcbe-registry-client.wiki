# Dependencies


| Piece                                             | Role                                                                                                                      |
| ------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| **Bedrock Registry** host pack                    | Shared catalog in the world when a querying pack (or the player) enabled it. Not a UUID dependency unless your addon cannot function without the catalog. [CurseForge](https://www.curseforge.com/minecraft-bedrock/addons/bedrock-registry). |
| [mcbe-ipc](https://github.com/OmniacDev/MCBE-IPC) | Messaging between behavior packs. Required **in your pack**, even though the host also uses it.                           |
| `@minecraft/server` **2.8.0**                     | Bedrock Script API this client is built against.                                                                          |
| `@mcbe-registry/client`                           | This library.                                                                                                             |


Minecraft Bedrock **1.21.100+**.

## mcbe-ipc

[OmniacDev/MCBE-IPC](https://github.com/OmniacDev/MCBE-IPC) is a third-party library. Bedrock packs cannot call each other’s functions directly; `mcbe-ipc` is how this client reaches the host.

Each pack loads **its own** copy. A file bundled inside the host does not count as installing it in your pack. Do not republish that library’s sources as if they were part of this client.

## Host pack

See [Host pack](Host-Pack). If the host is missing, too old, or newer than this client, `waitReady()` returns `false`. Register-only callers treat that as a skip, not an error.
