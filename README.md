# 🌟 ZDeathMessages
*Developed by Zenologia*

[Buy the plugin](https://builtbybit.com/resources/zdeathmessages-custom-death-messages.116030/)

ZDeathMessages lets you write your own death messages for Paper. You can give a Warden's sonic boom a different line from its melee attack, show coordinates only to staff and use a separate set of messages in an arena. Players who prefer the original messages can use `/zdm toggle`.

## Requirements

You need Paper 26.1.2 or newer, Java 25 or newer and PlaceholderAPI. Install PlaceholderAPI even if you turn off placeholder expansion. WorldGuard with WorldEdit is optional for region exclusions. EssentialsX, SuperVanish and PremiumVanish provide vanish support.

## Installation

1. Stop the server and put the ZDeathMessages JAR in `plugins/`. Remove any older copy of the JAR.
2. Start the server. On a new installation the plugin creates `config.yml` in `plugins/ZDeathMessages/`.
3. Edit the messages and run `/zdm reload`. Use `/zdm test Alex PVE BED` with an online player in place of Alex to check the result.

### Upgrading from 1.1

Keep your existing `config.yml`. When 1.2 first loads your old file, it saves a backup named `config.yml.v1-<timestamp>.bak` in the same folder, then writes `config-version: 2`. The upgrade adds new settings and templates. It replaces a message list only if it still matches the original 1.1 list. Your edits and extra keys stay in place, and deleted templates stay deleted. Reloading a version 2 file leaves it unchanged.

For example, if you wrote your own `WEAPON_GROUP.BOW` messages, the upgrade disables `BOW_SHOT` and `BOW_MELEE` so your lines still appear. To use the new messages, set `enabled: true` on the entries you want. Look for the same comments on crossbow, trident, spear, mace, firework, sonic boom and hot sulfur cube entries.

A failed reload keeps the last working settings and storage. Correct the error reported in the console and run `/zdm reload` again. If there are no working settings at startup, the plugin disables itself. The backup can contain database settings, so keep it private.

## How a death is matched

The fatal damage source comes first. If Alex hits Steve and a zombie finishes the fight, Steve gets a zombie message. If Steve dies using his own ender pearl, the plugin uses `pve.ENVIRONMENT.ENDER_PEARL` and leaves him out of the PvP messages.

- A bow shot, a crossbow rocket and a melee hit with a bow have separate entries. The plugin records the launch item and hand when Paper supplies them. If Alex shoots a named bow and switches to a sword, the message still uses the bow. After a restart, the plugin can only use the details the projectile kept.
- Beds and respawn anchors use the block state captured before the explosion. TNT credit follows the available source, which can be different from whoever placed the block.
- Mob messages distinguish attacks such as Guardian spikes and beams, skeleton melee and arrows, and Warden melee and sonic booms. A pet or summoned mob stays the attacker. Its owner or summoner is available separately.
- Unknown or custom damage types keep their original handling, subject to vanish rules in enabled areas. A plugin can inflict a vanilla damage type. In that case ZDeathMessages sees the same type as it would in normal play.
- If Paper can’t identify the attack, the plugin uses a more general message. Giving a mob its own template doesn't mean the mob can normally kill a player. Some entries only apply on newer Paper versions or with modified gameplay.

### Falls and assists

A recent hit alone doesn't count as an assist. ZDeathMessages looks for a damaging hit followed by knockback and movement, or a Shulker hit followed by levitation and a rise. If the knockback sends someone off a ledge, the message can use `FALL_ASSIST`. A fall after a Shulker lifts the player can use `SHULKER_LEVITATION`. Other hazards can use `ENVIRONMENT_ASSIST`, with the final cause still available as `${cause}`. A fall after leaving a climbable can use its own template, such as `FALL_LADDER`.

`FALL_FINISH` requires a fall that cost at least two hearts. The next hit must land within three blocks of the landing spot. It only counts if the player would have survived that hit before the fall. Healing or another intervening hit breaks that connection. Tracking clears across teleports, world changes, respawns and logouts. A cancelled death is never announced.

Each window is in whole seconds. Set a window to `0` to disable that part of tracking.

```yaml
general:
  tracking:
    assist-seconds: 12
    fall-seconds: 12
    climb-seconds: 12
```

## Configuration (`config.yml`)

Merge the examples below into the matching sections of your existing file. Each example shows only the settings it changes.

### Template resolution order

ZDeathMessages checks the victim's world before `worlds.default`. A fallback in that world can therefore win over a more specific default. World names can contain periods. Worlds inherit `enabled` and `regions.disabled` separately. To clear inherited exclusions for one world, set `disabled: []` under that world’s `regions` section.

| Death | Lookup within a world |
|---|---|
| PvP | `pvp.MECHANISM`, then `WEAPON_GROUP`, `MATERIAL` and `FALLBACK` |
| Mob | `pve.ENTITY` by attack, then the mob's weapon group, material and messages, then `ENTITY.FALLBACK` |
| Environment | `pve.ENVIRONMENT` by mechanism, then cause, then `pve.FALLBACK` |

A mob death can also reach the environment entries. The older `ENVIRONMENT.SONIC_BOOM` and `ENVIRONMENT.SULFUR_CUBE_HOT` entries are checked before generic mob text. For an uncredited void death the world's own `pve.ENVIRONMENT.VOID` comes first, followed by `general.void-unknown-killer-message`. Set that option to `""` to continue through the regular fallbacks.

If you list several lines under `messages` or `staff-messages`, the plugin picks one at random from each list. Everyone in the same audience sees the same line. A staff-only override keeps its staff text and looks further for a public line. A public-only override supplies the staff copy too. Each entry accepts `format: LEGACY` or `format: MINIMESSAGE`.

### Example for a single world

This changes diamond sword deaths and bed explosions in a world named `arena.one`. Disabling the sword group lets a material match win even when the group is inherited.

```yaml
worlds:
  "arena.one":
    enabled: true
    pvp:
      WEAPON_GROUP:
        SWORD:
          enabled: false
      MATERIAL:
        DIAMOND_SWORD:
          messages:
            - "&c${victim} &7lost a duel with &c${killer}&7."
          staff-messages:
            - "&7${killer} killed ${victim} with ${weapon_name} at ${x}, ${y}, ${z}."
    pve:
      ENVIRONMENT:
        BED:
          messages:
            - "&c${victim} &7picked the wrong place to sleep."
```

### Custom weapon groups

To add a weapon group, list its materials under `general.weapon-groups` and use the same name under `WEAPON_GROUP`. Custom groups are checked before the built-in groups. A matching mechanism still takes priority.

```yaml
general:
  weapon-groups:
    TOOLS: [IRON_SHOVEL, DIAMOND_SHOVEL, NETHERITE_SHOVEL]
worlds:
  default:
    pvp:
      WEAPON_GROUP:
        TOOLS:
          messages:
            - "&c${victim} &7was taken out with ${weapon_name}."
```

## Who receives the message

Chat follows the death-message game rule, Paper's event visibility and the victim's team rules. This includes staff and players who opted out. The console can still receive staff details. Cancelled deaths produce no ZDeathMessages output. Set `worlds.<world>.enabled` to `false` to leave deaths in that world to the server and other plugins. For WorldGuard, enable `general.respect-worldguard` and list region IDs under `worlds.<world>.regions.disabled`. The victim's location decides whether the rule applies.

Use `general.plugin-coexistence` to choose what happens when another plugin changes the death message.

| Mode | Settings | Result |
|---|---|---|
| Step aside | `step-aside-when-message-changed: true` | The other message is kept. This is the default. |
| Take over | Step aside off and `suppress-other-plugin-message: true` | ZDeathMessages handles the announcement. |
| Show both | Both settings off | Players using custom messages can see both. Opted-out players receive only the retained announcement. |

An event message cleared during handling stays silent. A void death that arrives without any text uses a void fallback. ZDeathMessages preserves another plugin’s death-screen message unless it could reveal a hidden player. ZDeathMessages can't recall a message another plugin sends directly or control changes made after its listener runs.

## Commands

| Command | Description | Permission |
|---|---|---|
| `/zdm` | Toggle your own custom death messages on/off | `zdeathmessages.toggle` |
| `/zdm toggle` | Toggle your own custom death messages on/off | `zdeathmessages.toggle` |
| `/zdm toggle <player>` | Toggle another online player’s custom death messages | `zdeathmessages.admin` |
| `/zdm reload` | Reload the plugin configuration | `zdeathmessages.admin` |
| `/zdm test <victim> PVE <entity\|cause\|mechanism> [weaponMaterial\|mechanism] [mechanism]` | Preview a PvE message | `zdeathmessages.admin` |
| `/zdm test <victim> PVP <killerName\|NONE> [cause\|mechanism] [weaponMaterial\|mechanism] [mechanism]` | Preview a PvP message | `zdeathmessages.admin` |
| `/zdm debug` | Toggle message routing details for your session | `zdeathmessages.debug` |

`/zdm` is an alias for `/zdeathmessages`.

### Testing a message

The victim must be online. A PvP killer can be offline. Use `NONE` for an unknown killer. If a name has more than one meaning, specify `ENTITY:`, `CAUSE:`, `MATERIAL:` or `MECHANISM:`. The preview is sent only to the command sender and shows the public and staff template paths. Use `/zdm debug` to compare a real death with the preview. A preview doesn't recreate player movement, combat history, visibility, region membership or other plugins' actions.

| Command | What it checks |
|---|---|
| `/zdm test Alex PVE ENTITY:WITHER` | Wither boss |
| `/zdm test Alex PVE CAUSE:WITHER` | Wither damage over time |
| `/zdm test Alex PVE WARDEN SONIC_BOOM` | Warden sonic boom |
| `/zdm test Alex PVE ZOMBIE FALL_ASSIST` | Assisted fall with a zombie |
| `/zdm test Alex PVP Steve MECHANISM:BOW_SHOT` | Bow shot |
| `/zdm test Alex PVP Steve MATERIAL:DIAMOND_SWORD` | Material input, including group precedence |

## Permissions

| Node | Default | Effect |
|---|---|---|
| `zdeathmessages.admin` | OP | Allows `/zdm reload`, `/zdm test` and `/zdm toggle <other>` |
| `zdeathmessages.toggle` | All players | Allows a player to toggle death messages for themselves |
| `zdeathmessages.staffview` | OP | Receives staff-only message lines on deaths |
| `zdeathmessages.debug` | OP | Allows enabling debug view via `/zdm debug` |

## Message variables (in templates)

| Variable | Description |
|---|---|
| `${victim}` | Victim's raw username |
| `${victim_display}` | Victim's display name (nickname if set) |
| `${killer}` | Killer's raw username (PvP), entity type name (PvE), or `Unknown` |
| `${killer_display}` | Killer's display name (PvP) or entity type name (PvE) |
| `${cause}` | Damage cause label (e.g., `fall`, `lava`, `void`) |
| `${world}` | Name of the world the death occurred in |
| `${x}`, `${y}`, `${z}` | Block coordinates of the death location |
| `${weapon_name}` | Item's custom name (if set) or formatted material name |
| `${weapon_type}` | Fine-grained weapon category (e.g., `sword`, `axe`, `bow`, `pickaxe`) |
| `${weapon_group}` | Broad weapon group used for template routing (e.g., `sword`, `axe`, `bow`, `other`) |
| `${distance}` | Separation in blocks from the attacker or their recorded position during an assist. Shown to one decimal place or left blank when unavailable. |
| `${distance_with_unit}` | Distance including the trailing m, or blank when unknown |
| `${direct_killer}` | Immediate source, such as an arrow |
| `${assister}` | Attacker linked to an assisted death |
| `${owner}`, `${pet_name}` | Owner or summoner, and the pet's name when known |
| `${damage_type}` | Full game identifier, such as `minecraft:lava` |
| `${mechanism}`, `${attack_type}` | Specific template key and attack description |
| `${projectile}`, `${hand}` | Projectile and recorded hand when available |
| `${fall_distance}` | Recorded fall distance in blocks |
| `${template_path}` | Template selected for this copy of the message |

Ordinary PlaceholderAPI tokens use the victim first. Turn on `general.placeholderapi.apply-killer-context` to try unresolved tokens against the killer. For a specific player use `${victim_papi:player_name}` or `${killer_papi:player_name}` with the appropriate expansion installed. The killer option must be enabled for the latter. Disabled or unresolved expansions give an empty value.

## Vanish integration

A vanished victim is hidden from ordinary viewers when `general.vanish.victim-suppress-public` is enabled. Staff can receive `victim-staff-message`. A hidden killer or contributing player triggers redaction in public messages, including names, custom item names and PlaceholderAPI output. The default replacement name is `Someone`. Opt-outs and the victim's screen receive neutral text where needed. Only authorised staff output should contain the private details.

Vanish rules take priority over the coexistence modes inside enabled worlds and regions. The plugin also checks `vanished` metadata. If a detected provider fails, check the console and fix the integration before reloading. The plugin treats uncertain visibility conservatively.

## Staff view

When `general.staff-view.enabled` is true and a template has `staff-messages`, players with `zdeathmessages.staffview` receive the following lines.

1. If `show-public-copy-when-staff-messages-exist: true`, staff first see the `public-label` line followed by the public message.
2. An optional `separator` line is shown between the public and staff blocks.
3. The `staff-label` line is shown, followed by the `staff-messages` lines.

Players without the permission, or staff viewers while staff view is disabled, see only the public message.

## Storage backends

The default YAML file appears when a player first changes their preference. To use a database instead, set `storage.backend` and configure the matching section in `config.yml`.

| Backend | Config value | File created |
|---|---|---|
| YAML (default) | `YAML` | `plugins/ZDeathMessages/playerdata.yml` |
| SQLite | `SQLITE` | `plugins/ZDeathMessages/zdeathmessages.db` |
| MySQL | `MYSQL` | (external database) |

If SQLite or MySQL fails to start, ZDM logs a warning and tries YAML. If no backend is usable at startup, ZDM disables itself. A failed reload keeps the previous backend active.

## Troubleshooting

- If the plugin won't load, check the Java version, PlaceholderAPI and the first ZDeathMessages error in the startup log.
- If a line is missing, check the death-message game rule, team visibility, world and region settings, player toggle and other death-message plugins.
- If an unexpected template wins, use `/zdm test` to check its path. Look for a world fallback, a matching mechanism or a disabled template before changing the default messages.

## Uninstall

1. Remove the JAR from `plugins/`.
2. (Optional) Delete `plugins/ZDeathMessages/` if you don't need the data/config anymore.
3. Restart the server.

## 🧑‍💻 Author

- **Zenologia**
