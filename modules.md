# Module catalogue

This catalogue describes what users can do with each module and the settings exposed in the current ClickGUI. It intentionally describes user-facing behavior only and omits internal implementation details.

**Category note:** the current client has nine module categories. HUD elements are registered under **Client**, not under a separate HUD category. Duplicate registrations of the same module name are counted once.

## Combat

| Module | What it does | User-visible settings |
|---|---|---|
| AimAssist | Helps align the view toward a selected nearby target. | Target and aiming preferences, where exposed. |
| Anchor | Provides controls for combat situations involving respawn anchors. | Anchor target and activation preferences, where exposed. |
| Aura | Selects nearby valid targets and assists with attacks. | Target filters, range, timing and rotation preferences, where exposed. |
| AutoArmor | Helps equip suitable armor from the inventory. | Armor selection and inventory preferences, where exposed. |
| AutoClicker | Repeats the configured attack or use input. | Click interval and input selection, where exposed. |
| AutoCrystal | Provides end-crystal combat assistance. | Crystal placement and target preferences, where exposed. |
| AutoLog | Disconnects when configured safety conditions are reached. | Health and other disconnect conditions, where exposed. |
| AutoMine | Assists with mining a selected block or target. | Mining target and timing preferences, where exposed. |
| AutoTrap | Assists with placing blocks around a target. | Target and placement preferences, where exposed. |
| Blocker | Provides defensive block-use assistance. | Defensive behavior preferences, where exposed. |
| Critical | Adjusts attack behavior to favor critical hits when possible. | Critical-hit preferences, where exposed. |
| Offhand | Helps manage the item held in the offhand. | Offhand item and switching preferences, where exposed. |
| Pusher | Assists with moving a nearby player using available blocks. | Placement and target preferences, where exposed. |
| SelfFill | Places a block in the open space at the player's feet. | Fill preferences, where exposed. |
| TriggerBot | Attacks when the crosshair is over a valid target. | Target filters and attack timing, where exposed. |
| WebAura | Assists with placing cobwebs around a target. | Target and placement preferences, where exposed. |

## Movement

| Module | What it does | User-visible settings |
|---|---|---|
| AirJump | Allows an additional jump while airborne. | Jump behavior, where exposed. |
| AntiVoid | Helps prevent falling into the void. | Recovery behavior, where exposed. |
| AutoJump | Automates jumping while moving. | Jump preferences, where exposed. |
| AutoWalk | Maintains forward movement automatically. | Movement preferences, where exposed. |
| ElytraFly | Adjusts movement while gliding with an Elytra. | Flight speed and movement preferences, where exposed. |
| EntityControl | Allows additional control while riding an entity. | Riding preferences, where exposed. |
| FastStop | Helps stop horizontal movement more quickly. | Stop behavior, where exposed. |
| Fly | Provides configurable flight movement. | Flight speed and movement preferences, where exposed. |
| HoleSnap | Helps move toward a nearby hole or safe position. | Search and movement preferences, where exposed. |
| Jesus | Assists movement across liquid surfaces. | Liquid movement preferences, where exposed. |
| LongJump | Provides a longer jump movement. | Jump strength and timing, where exposed. |
| NoSlow | Reduces movement slowdown during supported item actions. | Slowdown categories and movement preferences, where exposed. |
| ReverseStep | Helps descend from ledges more quickly. | Descent preferences, where exposed. |
| SafeWalk | Helps avoid walking off block edges. | Edge protection preferences, where exposed. |
| Speed | Adjusts ground movement speed. | Speed and movement preferences, where exposed. |
| Sprint | Maintains sprinting while the player is moving. | Sprint preferences, where exposed. |
| Step | Helps move up block-height obstacles. | Step height and movement preferences, where exposed. |
| Velocity | Adjusts which incoming movement forces affect the player. | **Horizontal**, **Vertical**, **Inverse**, **Explosions**, **Push**, **Entity**, **Block**, **Pushable**, **Liquids**. |

## Player

| Module | What it does | User-visible settings |
|---|---|---|
| AntiAFK | Performs selected small actions after a period without input. | **Interval** (1–120 seconds), **Randomize** (±30%), **Jump**, **Swing**, **Sneak**, **Strafe**, **Spin**, **Spin Speed** (1–30), **Chat**, **Message**. |
| AutoEat | Uses food when the selected hunger or health condition is reached. | **Threshold Mode** (Any), **Hunger**, **Health**, **Food Priority** (Saturation), **Search Inventory**, **Blacklist**. Hunger/health thresholds depend on the selected mode. |
| AutoFish | Helps cast and reel in a fishing rod. | **Auto Cast**, **Auto Switch**, **Anti Break**, **Catch Delay** (0–40 ticks), **Cast Delay** (0–100 ticks), **Variance** (0–20). |
| AutoNameTag | Helps use a name tag on a selected entity. | **Target**, **Range** (1–6), **Delay** (1–40), **Require Name**, **Auto Switch**. |
| AutoRespawn | Automates the respawn action after death. | **Delay** (0–60), **Death Position**. |
| AutoTool | Selects a suitable tool for the block being mined. | **Prefer**, **Silk Ender Chest**, **Anti Break**, **Anti Break %** (1–50), **Only While Mining**, **Switch Back**, **Switch Delay**. |
| AutoTotem | Helps move a totem of undying into the offhand. | **Mode** (Always/Smart), **Delay** (0–20), Smart-mode conditions **Health**, **Elytra**, **Fall**. |
| AutoDupe | Exposes a creative-mode inventory stack-copy utility. | **Include Inventory**, **Only Empty Slots**, **Max Copies** (1–36), **Delay** (0–20). Availability depends on game mode and server rules. |
| AntiInteract | Blocks selected interactions with blocks or entities. | **Block Interactions**, **Entity Interactions**. |
| ChestStealer | Moves selected items from an opened container into the player's inventory. | **Delay**, **Random Delay**, **Open Delay**, **Auto Close**, **Filter**, **Items**. |
| FastPlace | Reduces the delay between block placements. | **Delay** (0–3). |
| FastUse | Reduces the delay between supported item uses. | **Mode** (All/Selected), **Items**, **Delay** (0–3). |
| Freecam | Moves the camera independently from the player. | **Speed**, **Block Interaction**, **Toggle on Damage**, **Toggle on Death**. |
| InventoryTweaks | Sorts and manages items in the inventory. | **Sort**, **Sort Key**, **Require Ctrl**, **Order** (Name/Count), **Include Hotbar**, **Merge Stacks**, **Clicks Per Tick**, **Auto Drop**, **Drop Items**. |
| NoRotate | Prevents selected server rotation updates from changing the local view. | No additional setting exposed. |
| PacketMine | Provides an alternate mining interaction mode. | Mining preferences, where exposed. |
| Refill | Refills selected hotbar or offhand item slots from inventory. | **Threshold**, **Delay**, **Refill Empty**, **Unstackable**, **Offhand**. |
| SpeedMine | Adjusts mining behavior. | **Mode** (Haste/Damage), **Haste Level**, **Threshold**, **Remove Delay**. |

## Misc

| Module | What it does | User-visible settings |
|---|---|---|
| AutoDisconnect | Disconnects automatically when configured conditions are met. | Disconnect conditions, where exposed. |
| AutoReconnect | Attempts to reconnect after an unexpected disconnect. | Reconnect preferences, where exposed. |
| AutoSign | Helps fill sign text. | Sign text preferences, where exposed. |
| FakePlayer | Displays a local fake player for testing or visual reference. | Display preferences, where exposed. |
| KillEffect | Shows a visual effect when a target is defeated. | Effect preferences, where exposed. |
| MCC | Provides client information and related display controls. | Display preferences, where exposed. |

## Render

| Module | What it does | User-visible settings |
|---|---|---|
| Ambience | Adjusts the visual atmosphere and scene appearance. | Visual atmosphere preferences, where exposed. |
| Animation | Changes selected item and hand animations. | Animation preferences, where exposed. |
| AntiFog | Removes or reduces fog effects. | Fog preferences, where exposed. |
| AntiOverlay | Hides selected on-screen overlays. | Overlay filters, where exposed. |
| ArmorHide | Hides selected armor rendering. | Armor display preferences, where exposed. |
| Blur | Adds blur behind supported interface panels. | Blur strength and appearance preferences, where exposed. |
| BossStack | Adjusts the display of stacked boss bars. | Boss-bar display preferences, where exposed. |
| Breadcrumbs | Displays a trail along the player's recent movement path. | Trail appearance preferences, where exposed. |
| BreakHighlight | Highlights the block currently being broken. | Highlight appearance preferences, where exposed. |
| Cape | Controls client-side cape display. | Cape appearance preferences, where exposed. |
| Chams | Changes the rendering appearance of selected entities. | Entity and color preferences, where exposed. |
| ChunkBorders | Displays chunk boundaries. | Boundary display preferences, where exposed. |
| Crosshair | Customizes the crosshair. | Crosshair appearance preferences, where exposed. |
| CrystalSpawns | Highlights locations where crystals can spawn. | Marker and range preferences, where exposed. |
| ESP | Draws visual indicators around selected entities. | Entity filters, range, colors, fill, outline and opacity, where exposed. |
| ExtraTab | Displays additional player information in the tab list. | Tab display preferences, where exposed. |
| EyeFinder | Highlights selected Ender Eye-related locations. | Search and marker preferences, where exposed. |
| FriendHighlight | Highlights players marked as friends. | Friend highlight appearance, where exposed. |
| Fullbright | Brightens dark areas. | Brightness preferences, where exposed. |
| GuiAnimation | Adds animations to supported GUI transitions. | Animation preferences, where exposed. |
| Hitbox | Displays entity hitboxes. | Hitbox display preferences, where exposed. |
| HoleESP | Highlights selected holes in the terrain. | Hole filters, range, colors and outline preferences, where exposed. |
| HungerOverlay | Displays hunger-related information. | Overlay display preferences, where exposed. |
| ItemShader | Adds a visual shader effect to selected items. | Item effect preferences, where exposed. |
| LogoutSpot | Marks the last known position of disconnected players. | Marker display preferences, where exposed. |
| MapPreview | Displays map preview information. | Preview display preferences, where exposed. |
| MobOwner | Displays owner information for supported mobs. | Owner display preferences, where exposed. |
| NameTag | Changes entity name tag display. | Name tag appearance and information preferences, where exposed. |
| NoBob | Removes selected camera bobbing. | Bobbing preferences, where exposed. |
| NoHurtCam | Removes the camera shake caused by damage. | No additional setting exposed. |
| NoMineAnimation | Controls the mining animation display. | No additional setting exposed. |
| NoRender | Hides selected visual elements. | Render filters, where exposed. |
| OreESP | Highlights selected ore blocks. | Ore filters, range, colors and opacity, where exposed. |
| PhaseESP | Highlights selected phase-related positions. | Marker and range preferences, where exposed. |
| Search | Highlights blocks or entities matching selected filters. | Search filters, colors and range, where exposed. |
| SelectionHighlight | Changes the appearance of the selected block outline. | Highlight appearance preferences, where exposed. |
| Skeleton | Displays a skeleton overlay for selected entities. | Skeleton filters, colors and range, where exposed. |
| SkyColor | Adjusts the sky color. | Sky color preferences, where exposed. |
| StorageESP | Highlights storage blocks and containers. | Container filters, colors and range, where exposed. |
| TimeChanger | Changes the displayed world time. | Time selection, where exposed. |
| TNTESP | Highlights TNT entities. | Marker and color preferences, where exposed. |
| Tooltips | Changes item tooltip display. | Tooltip display preferences, where exposed. |
| Tracer | Draws lines toward selected entities. | Entity filters, range and color preferences, where exposed. |
| Trajectories | Displays projected projectile paths. | Projectile filters and line appearance, where exposed. |
| TunnelESP | Highlights tunnel-like areas. | Detection and marker preferences, where exposed. |
| ViewClip | Changes camera clipping behavior. | Clipping preferences, where exposed. |
| ViewModel | Adjusts the first-person item model position and appearance. | Position, rotation and scale preferences, where exposed. |
| VoidESP | Highlights void-related areas. | Marker and color preferences, where exposed. |
| WeatherChanger | Changes displayed weather. | Weather selection, where exposed. |
| Waypoint | Displays saved world locations. | Waypoint display preferences, where exposed. |
| Xray | Makes selected blocks easier to see through the world. | Block filters, opacity and range, where exposed. |
| Zoom | Magnifies the camera view. | Zoom level and smoothness preferences, where exposed. |

## World

| Module | What it does | User-visible settings |
|---|---|---|
| AirPlace | Places a held block at a reachable position without requiring a normal block face; availability depends on the world/server. | No additional setting exposed. |
| AutoTunnel | Assists with creating a tunnel of the selected dimensions. | **Mode** (Auto/Baritone), **Highlight Box**, **Place Blocks**, **Width**, **Height**, **Length**, **Rotate**, **Auto Restart**, **Disable On Finish**. |
| BaseFinder | Searches an area for locations matching configured base indicators. | **Range**, **Vertical Range**, **Scan Interval**. |
| Nuker | Mines eligible blocks in a configured nearby area. | **Range** (1–4). |
| Scaffold | Assists with placing blocks beneath or near the player while moving. | Placement preferences, where exposed. |

## Exploit

| Module | What it does | User-visible settings |
|---|---|---|
| AntiHunger | Adjusts selected movement behavior associated with hunger consumption. | **Sprint**, **Ground Spoof**. |
| Multitask | Allows selected actions to be used together. | No additional setting exposed. |
| NewChunks | Highlights chunks identified as newly generated. | **Old Chunks**, **Notify**, **Fill**, **Fill Alpha**, **Render Y**, **Relative**, **Range** (2–128 chunks), **Through Walls**, **New Color**, **Old Color**, **Line Width**. |
| Phase | Changes how the player interacts with block collision. | **Vertical**, **Vertical Speed**. |
| PearlPhase | Adjusts the amount and duration of the post-pearl movement effect. | **Duration** (1–4), **Max Step** (0.01–0.10). |
| Timer | Adjusts the client-side game update multiplier. | **Multiplier** (0.5–3). |
| Xcarry | Keeps items in crafting inventory slots when supported. | No additional setting exposed. |

## Chat

| Module | What it does | User-visible settings |
|---|---|---|
| AntiSpam | Reduces repeated or unwanted chat messages. | **Non-ASCII Limit** (1–100). |
| ArmorAlert | Notifies when armor durability reaches the configured threshold. | **Threshold** (1–100%) and separate **Head**, **Chest**, **Legs**, **Feet** toggles. |
| Spammer | Repeats a configured local chat message at an interval. | **Message**, **Interval** (20–1200 ticks). |
| Timestamp | Adds a timestamp to displayed chat messages. | **Format**, **Brackets**, **Color**. |
| Translation | Translates received messages and can translate text before sending. | **Language**, **Source Mode** (All/Specified), **Source Language**, **Direct Messages**, **Send Language**. |

## Client

| Module | What it does | User-visible settings |
|---|---|---|
| Armor (HUD) | Displays armor equipment and durability information. | **Durability Bar**. |
| ClickGui | Opens the module list and inline settings. | **Pause Game**, **Scale** (50–400%), **Tooltips**, **Text Color**, **Outline Color**, **Background Color**, **White Enabled Modules**, **Panel Opacity** (25–100%), **Blur Strength** (0–18), **Animations**, **Animation Speed**. |
| Client | Provides client-level display preferences. | **Main Menu Animation**, **Show Scrollbar**, **Top Highlight**, ClickGUI and HUD color palettes. |
| DiscordRPC | Shares selected client/game status with Discord Rich Presence. | **Show UID**. |
| DubCounter (HUD) | Displays the configured count display. | Display preferences, where exposed. |
| Font | Selects the client font presentation. | No additional setting exposed. |
| Fps (HUD) | Displays the current frame rate. | **Dynamic Color**, text color palette. |
| HUDeditor | Opens the editor for on-screen HUD elements. | **Keybind**. |
| Hud (HUD) | Displays the main client HUD elements. | HUD layout and appearance are adjusted in the HUD editor. |
| Inventory (HUD) | Shows inventory contents in a HUD panel. | No additional setting exposed. |
| NoNarrator | Disables narrator speech output. | No additional setting exposed. |
| Notification | Displays client module notifications. | Notification display preferences, where exposed. |
| Ping (HUD) | Displays connection latency. | **Dynamic Color**, text color palette. |
| PlayerView (HUD) | Displays a player model preview. | **Size** (20–90), **Rotation** (0–360), **Tilt** (-60 to +60). |
| Position (HUD) | Displays player coordinates. | **Decimals**. |
| PotionEffect (HUD) | Displays active potion effects. | **Effect Colors**, **Beneficial Color**, conditional **Harmful Color**. |
| Speed (HUD) | Displays player movement speed. | No additional setting exposed. |
| Watermark (HUD) | Displays the client watermark. | **Version Color**. |

## Settings glossary

- **Delay / Interval:** wait time between repeated actions. Values expressed in ticks use 20 ticks per second in normal Minecraft timing.
- **Range:** distance or area in which the module searches for eligible targets.
- **Threshold:** value at which the selected feature becomes active.
- **Dynamic Color:** automatically changes display color according to the current value or state.
- **Blacklist:** items or targets excluded from the selected behavior.
- **Auto Switch / Switch Back:** whether the module changes the selected hotbar slot and whether it restores the previous selection.

## Notes

- Module presence means it is registered in the current source; it does not guarantee that every server accepts the behavior or that every feature works in every environment.
- Conditional settings may appear only after selecting the relevant mode.
- This catalogue omits source-level architecture, packet formats, mixins, service endpoints and implementation instructions.
- The in-game UI is the final reference for exact wording and currently available options.
