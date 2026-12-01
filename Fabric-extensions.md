# Fabric extensions

A Fabric mod you install in your Minecraft profile can add ServerLayer features for the duration of a server session. Fabric loads the mod at startup. ServerLayer calls its extension when you play on a compatible server with accepted content.

## Set up an extension

1. Add the ServerLayer Developer API as a compile-only dependency. Install ServerLayer alongside your mod for development and gameplay.
2. Declare a dependency on the `serverlayer` mod in `fabric.mod.json`, along with the Minecraft and Fabric versions your mod supports.
3. Add your implementation class to the `serverlayer:client` entrypoint in `fabric.mod.json`. Implement `io.github.realscripter.serverlayer.api.ClientExtension`.
4. In `activate(ClientSession)`, enable your features and return a cleanup callback. Check `session.capabilities()` to decide what to enable.

Activation and cleanup run on the Minecraft client thread. Keep both short. Use cleanup to stop timers and audio and clear your own overlays, menus and session state. For callbacks that Fabric registers globally, register them once and check your own session flag before acting. ServerLayer runs cleanup when content is replaced, permission is withdrawn, a proxy changes backend, or the player disconnects.

## Supported client classes

| Public API type | What it does |
| --- | --- |
| `ClientExtension` | Adds a lifecycle hook to an installed Fabric mod |
| `ClientSession` | Read-only package name, description, size in bytes and advertised capabilities |
| `ClientSession.Capability` | Enumerates the supported content features |

The capability set describes the accepted package. Player preferences can still block individual effects.

| Capability | Content it describes |
| --- | --- |
| `MENUS` | Custom menus with text, images, controls, item previews and animations |
| `AUTO_OPEN_MENU` | A menu can open automatically |
| `HUD` | Text and progress indicators on screen |
| `CAMERA_EFFECTS` | Camera effects such as motion blur |
| `MUSIC` | Music and playlists |
| `FEEDBACK` | Notices and notification sounds |
| `PARTICLES` | Particles around the player |
| `POSITIONAL_SOUND` | Short sounds at positions in the world |
| `RESOURCE_PACK` | The package included a resource pack that Minecraft applied |

The lifecycle hook uses only installed Fabric entrypoints. A server content archive cannot choose a class to load or send executable code. Installed Fabric mods are trusted software with normal process access. Existing mods need an adapter or an entrypoint to respond to ServerLayer sessions. Mixins, registry changes and other startup changes follow the normal Fabric lifecycle, so changing those requires a client restart.

See [Supported classes](Supported-classes) for the full public API and [Content JARs](Content-JARs) for the downloadable package format.
