# Supported classes

All types below live in `io.github.realscripter.serverlayer.api`. Add the Developer API as a compile-time dependency and use the runtime provided by ServerLayer. For the setup steps, use [Fabric extensions](Fabric-extensions) or [Paper API and setup](Paper-API).

| Area | Public types | What you use them for |
| --- | --- | --- |
| Fabric lifecycle | `ClientExtension`, `ClientSession`, `ClientSession.Capability` | Activate and clean up features in an installed client mod |
| Paper services | `ServerLayerUi`, `ServerLayerHud`, `ServerLayerMedia`, `ServerLayerFeedback` | Open menus, update overlays, play audio, and send effects and notices |
| Paper events | `ServerLayerReadyEvent`, `ServerLayerMenuOpenedEvent`, `ServerLayerMenuDismissedEvent` | React when a player is ready or when their menu opens or closes |
| Menu construction | `Ui`, `UiBuilder`, `UiScreen`, `UiLayouts`, `UiLayouts.Choice` | Build and arrange screens |
| Menu styling | `UiTheme`, `UiRect`, `UiColor`, `UiTexture` | Define colors, dimensions, layout and images |
| Menu interactions | `UiAction`, `UiClick` | Handle clicks in the Paper plugin |
| Menu layer types | `Ui.Layer`, `Ui.Control`, `Ui.Box`, `Ui.Label`, `Ui.Button`, `Ui.Checkbox`, `Ui.Image`, `Ui.Sprite`, `Ui.Progress`, `Ui.Countdown`, `Ui.ItemPreview`, `Ui.TextBlock`, `Ui.Tooltip`, `Ui.Panel`, `Ui.Choice`, `Ui.Option`, `Ui.Align` | Describe the contents, layout, controls and animation of a menu |
| Items and models | `PackItem`, `PackModel` | Create and identify items with custom visuals or show a block model |

The Fabric lifecycle types work without Paper or Bukkit classes. The Paper services and events belong in server plugins. For the complete list of data entries the server can ship to clients, see [Content JARs](Content-JARs).
