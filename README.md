# 🌟 ZDeathMessages
*Developed by Zenologia*

[Buy the plugin](https://builtbybit.com/resources/zdeathmessages-custom-death-messages.116030/)

A hierarchical, template-driven death message system built for Paper servers — supporting PvP mechanism and weapon-group routing, per-mob PvE templates, world-specific overrides, staff views, vanish integration, per-player toggles, and three storage backends.  
Use `/zdm test` to preview a template and `/zdm debug` to check which message was sent during a real death.

## What it does (and doesn't) do

- ✅ Replaces vanilla death messages with fully configurable, randomisable template messages.
- ✅ Classifies deaths as PvP or PvE and routes to the correct template hierarchy (mechanism → weapon group → specific material → fallback; entity mechanism/type → entity fallback → environment mechanism/cause → fallback).
- ✅ Resolves indirect kills back to their source: projectile → shooter, TNT → placer, Evoker Fangs → Evoker, Dragon breath cloud → EnderDragon, firework rockets and wind charges → source when available, and block-caused deaths → specific block/damage mechanism.
- ✅ Handles specific vanilla mechanisms including cactus, sweet berry bush, pointed dripstone/stalagmites/falling stalactites, sulfur spikes, anvil, generic falling block, campfire, soul campfire, magma blocks/old hot-floor events, hot sulfur cube contact, bed explosions, respawn anchor explosions, climbable fall variants, and assisted/finished fall deaths.
- ✅ Supports per-world template overrides; unlisted worlds inherit from `worlds.default`.
- ✅ Staff view — when enabled, players with `zdeathmessages.staffview` see additional `staff-messages` lines alongside (or instead of) the public message.
- ✅ Vanish integration (EssentialsX, SuperVanish, PremiumVanish) — suppresses public messages for vanished victims; redacts vanished killers in public-facing messages.
- ✅ Per-player toggle — players can opt out of custom messages; preference is persisted across relogs.
- ✅ Three storage backends for toggle persistence: YAML (default), SQLite, MySQL (HikariCP).
- ✅ PlaceholderAPI support in message templates — victim context by default, optional killer context.
- ✅ LEGACY (`&c` color codes) and MINIMESSAGE formatting, configurable globally or per template.
- ✅ `/zdm test` — preview a PvP or PvE message for an online player.
- ✅ `/zdm debug` — per-player debug toggle that prints resolved messages to console.
- ✅ Safe reload — validates `config.yml` YAML syntax before applying; keeps current config live on parse errors.
- ❌ Only handles vanilla damage causes/sources — deaths caused by non-vanilla custom plugin damage are skipped and left untouched.
- ⚙️ Configurable coexistence with other death-message plugins via `general.plugin-coexistence`: step aside (default), take over, or send both messages simultaneously.

---

## ⚙️ FEATURES
- 💀 Hierarchical template resolution (PvP: mechanism → weapon group → material → fallback; PvE: entity mechanism/type → entity fallback → environment mechanism/cause → fallback)
- 🎲 Multiple messages per template — one is chosen at random on each death
- 👁️ Staff view toggle with configurable public/staff labels and separator
- 🫥 Vanish integration — victim suppression and killer name redaction
- 🌍 Per-world template overrides with `enabled: false` support
- 🛡️ WorldGuard region support — disable ZDeathMessages in specific regions
- 🔄 Per-player toggle (persisted to storage), with admin override
- 🗄️ YAML, SQLite, and MySQL storage backends (HikariCP); auto-fallback to YAML on failure
- 💬 PlaceholderAPI expansion in templates (victim and optional killer context)
- 🔤 LEGACY and MINIMESSAGE format support, globally and per template
- 🧪 Preview individual templates with `/zdm test`
- 🐛 `/zdm debug` per-admin debug mode with console output
- 🔒 YAML syntax validation on reload — plugin stays live on config errors
- 💡 Tab completion for all command arguments

---

## Requirements
- Paper 26.1.2+
- Java 25 or newer
- PlaceholderAPI (required; the plugin will not load without it)
- SQLite (included) or MySQL (optional; configure in `config.yml`)

---

## Optional dependencies
- WorldGuard (for disabled-region support)
- EssentialsX, SuperVanish, or PremiumVanish (for vanish integration)
- Any permissions plugin (for fine-grained command access)

---

## Installation

1. Drop `ZDeathMessages.jar` into your server's `plugins/` folder.
2. Start the server once to generate `config.yml`. With the default YAML backend, `playerdata.yml` appears when ZDM first saves a changed preference.
3. Edit `config.yml` to define:
   - Message templates (under `worlds.default` or per-world sections)
   - Storage backend (YAML / SQLite / MySQL)
   - Vanish, staff-view, and PlaceholderAPI settings
   - `general.enabled`, `general.default-format`, and other globals
4. Reload or restart:
```
/zdm reload
```
Note: If `config.yml` contains a YAML syntax error, `/zdm reload` will report the error and keep the current config active. Fix the error and reload again.

---

## Configuration (`config.yml`)

Example (representative excerpt):
```yaml
general:
  enabled: true
  default-format: "LEGACY"        # LEGACY | MINIMESSAGE
  respect-worldguard: true
  per-player-toggle-default: true

  void-unknown-killer-message: "&c${victim} fell into the void."
  generic-fallback-message: "&7${victim} died."
  vanished-killer-public-name: "Someone"

  staff-view:
    enabled: true
    show-public-copy-when-staff-messages-exist: true
    public-label: "&8[&7PUBLIC&8] &7"
    separator: ""
    staff-label: "&8[&cSTAFF&8] &c"

  vanish:
    victim-suppress-public: true
    victim-staff-message:
      messages:
        - "&8[Vanished] &7${victim_display} died."
      staff-messages:
        - "&8[Vanished] &7${victim_display} died at &f${world} &7(${x},${y},${z}) cause=&f${cause}"

  placeholderapi:
    enabled: true
    apply-killer-context: false

  command-messages:
    no-permission: "&cYou do not have permission."
    toggle:
      self:
        enabled: "&aZDeathMessages: custom messages enabled."
        disabled: "&cZDeathMessages: custom messages disabled."
      other:
        enabled: "&aZDeathMessages: {player} custom messages enabled."
        disabled: "&cZDeathMessages: {player} custom messages disabled."
    reload:
      success: "&aZDeathMessages reloaded."
      failure: "&cReload failed: {error}"
    debug:
      enabled: "&aZDeathMessages debug enabled."
      disabled: "&cZDeathMessages debug disabled."

storage:
  backend: "YAML"   # YAML | SQLITE | MYSQL
  yaml:
    file: "playerdata.yml"
  sqlite:
    file: "zdeathmessages.db"
  mysql:
    host: "127.0.0.1"
    port: 3306
    database: "zdeathmessages"
    username: "user"
    password: "pass"
    use-ssl: false
    connection-pool-size: 5

worlds:
  default:
    enabled: true
    regions:
      disabled: []
    pvp:
      MECHANISM:
        FIREWORK_ROCKET:
          messages:
            - "&c${killer} &7launched &c${victim} &7with a firework rocket."
        FALL_ASSIST:
          messages:
            - "&c${victim} &7was doomed to fall by &c${killer}&7."
      WEAPON_GROUP:
        SWORD:
          messages:
            - "&c${victim} &7was cut down by &c${killer}&7's blade."
            - "&c${killer} &7ran &c${victim} &7through with a &c${weapon_name}&7."
          staff-messages:
            - "&c${victim} &7killed by sword | killer=&f${killer} &7weapon=&f${weapon_name} &7dist=&f${distance}m &7@ &f${world} &7(${x},${y},${z})"
        BOW:
          messages:
            - "&c${killer} &7shot &c${victim} &7from &c${distance}m&7 away."
        # ... AXE, BOW, CROSSBOW, TRIDENT, SPEAR, MACE, OTHER ...
      # Remove WEAPON_GROUP.SWORD above to use this example.
      # MATERIAL:
      #   DIAMOND_SWORD:
      #     messages:
      #       - "&b${killer} &7cut &b${victim} &7down with a legendary diamond sword."
      FALLBACK:
        messages:
          - "&c${killer} &7killed &c${victim}&7."
    pve:
      ENTITY:
        ZOMBIE:
          messages:
            - "&c${victim} &7was torn apart by a zombie."
        SKELETON:
          messages:
            - "&c${victim} &7was shot by a skeleton."
        ZOMBIFIED_PIGLIN:
          messages:
            - "&c${victim} &7angered a zombified piglin."
        PARCHED:
          messages:
            - "&c${victim} &7was weakened and shot by a parched."
        SULFUR_CUBE:
          messages:
            - "&c${victim} &7was bounced apart by a sulfur cube."
        # ENTITY.FALLBACK catches any mob with no specific entry:
        FALLBACK:
          messages:
            - "&c${victim} &7was killed by a ${killer}&7."
      ENVIRONMENT:
        FALL:
          messages:
            - "&c${victim} &7fell to their death."
        FALL_SCAFFOLDING:
          messages:
            - "&c${victim} &7fell off scaffolding."
        LAVA:
          messages:
            - "&c${victim} &7took a lava bath."
        MAGMA_BLOCK:
          messages:
            - "&c${victim} &7discovered the floor was made of magma."
        SULFUR_CUBE_HOT:
          messages:
            - "&c${victim} &7learned that sulfur cubes can burn."
        # ... FIRE, DROWNING, SUFFOCATION, STARVATION, POISON, WITHER, WIND_CHARGE, FIREWORK_ROCKET, etc. ...
      FALLBACK:
        messages:
          - "&c${victim} &7died."

  # World-specific override example — only define what differs:
  # the_nether:
  #   enabled: true
  #   pvp:
  #     FALLBACK:
  #       messages:
  #         - "&c${killer} &7ended &c${victim}&7 in the Nether."
```

### Template resolution order
**PvP:** `pvp.MECHANISM.<MECHANISM>` → `pvp.WEAPON_GROUP.<group>` → `pvp.MATERIAL.<MATERIAL_NAME>` → `pvp.FALLBACK`  
**PvE** checks `pve.ENTITY.<MECHANISM>` first. For a mob such as a zombie, it then checks `ZOMBIE.WEAPON_GROUP.<group>`, `ZOMBIE.MATERIAL.<material>` and the zombie’s own messages, in that order. If none match, it tries `pve.ENTITY.FALLBACK`.

Environmental deaths skip the entity entries. ZDM checks `pve.ENVIRONMENT.<MECHANISM>`, then `pve.ENVIRONMENT.<DAMAGE_CAUSE>`, then `pve.FALLBACK`. A mob death can reach these entries too if there’s no matching entity template or fallback.

Mechanism keys cover delivery details that Bukkit's broad damage cause does not always expose cleanly, such as `FIREWORK_ROCKET`, `WIND_CHARGE`, `MAGMA_BLOCK`, `SULFUR_CUBE_HOT`, `FALLING_STALACTITE`, `FALLING_SULFUR_SPIKE`, `STALAGMITE`, `FALL_SCAFFOLDING`, `FALL_ASSIST`, and `FALL_FINISH`. `MAGMA_BLOCK` and the older `HOT_FLOOR` key alias each other so configs continue to work on both Paper 26.1.2 and 26.2.

ZDM checks the whole world section before trying `worlds.default`. In the example above, `the_nether.pvp.FALLBACK` covers every PvP death in the Nether, including sword kills. Remove that fallback if you want to keep the default sword messages.

A world inherits `enabled` and `regions.disabled` separately. Set `regions.disabled: []` to clear the default exclusions for one world.

### Tips
- Each template block accepts `messages` (public) and optionally `staff-messages` (staff-only). If `staff-messages` is empty or staff view is disabled, staff see the same `messages` as everyone else.
- Multiple lines under `messages` or `staff-messages` result in one being picked at random per death.
- Add `format: MINIMESSAGE` inside any template block to override the global `default-format` for that template only.
- The `void-unknown-killer-message` fires for void deaths with no entity killer (player or mob).
- Set `worlds.<worldName>.enabled: false` to completely disable ZDeathMessages in that world.
- Set `regions.disabled` to a list of WorldGuard region IDs to skip deaths in those regions (requires `respect-worldguard: true`).
- Use `general.plugin-coexistence` to control how ZDM interacts with other death-message plugins: `step-aside-when-message-changed: true` (default — ZDM defers when another plugin modifies the message), `false` (ZDM always fires). When not stepping aside, `suppress-other-plugin-message: true` (default — ZDM nulls the other message) or `false` (both messages appear).

---

## Commands

| Command | Description | Permission |
|---|---|---|
| `/zdm` | Toggle your own custom death messages on/off | `zdeathmessages.toggle` |
| `/zdm toggle` | Toggle your own custom death messages on/off | `zdeathmessages.toggle` |
| `/zdm toggle <player>` | Toggle another online player’s custom death messages | `zdeathmessages.admin` |
| `/zdm reload` | Reload the plugin configuration | `zdeathmessages.admin` |
| `/zdm test <victim> PVE <entity\|cause\|mechanism> [weaponMaterial\|mechanism] [mechanism]` | Preview a PvE message | `zdeathmessages.admin` |
| `/zdm test <victim> PVP <killerName\|NONE> [cause\|mechanism] [weaponMaterial\|mechanism] [mechanism]` | Preview a PvP message | `zdeathmessages.admin` |
| `/zdm debug` | Toggle console debug output for your player session | `zdeathmessages.debug` |

`/zdm` is an alias for `/zdeathmessages`.

### Testing a message

The victim must be online. A PvP killer can be offline, but the distance will be blank. Use `NONE` for an unknown killer.

- `/zdm test Alex PVE CACTUS` previews cactus damage.
- `/zdm test Alex PVE CONTACT MAGMA_BLOCK` uses the magma block mechanism.
- `/zdm test Alex PVE WIND_CHARGE` picks the mechanism. Use `ENTITY:WIND_CHARGE` to pick the entity instead. In the weapon slot, `MATERIAL:MAGMA_BLOCK` forces an item match.

Only the sender sees the preview. It picks one message, using the staff version when available and enabled for that sender. It leaves out the extra public copy, labels and separator. WorldGuard regions, player toggles, other death-message plugins and vanished-victim rules only apply to live deaths.

---

## Permissions

| Node | Default | Effect |
|---|---|---|
| `zdeathmessages.admin` | OP | Full admin access: `/zdm reload`, `/zdm test`, `/zdm toggle <other>` |
| `zdeathmessages.toggle` | All players | Allows a player to toggle death messages for themselves |
| `zdeathmessages.staffview` | OP | Receives staff-only message lines on deaths |
| `zdeathmessages.debug` | OP | Allows enabling debug view via `/zdm debug` |

---

## Message variables (in templates)
Templates in `config.yml` use `${variable}` tokens that the plugin replaces at render time:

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
| `${distance}` | Distance in blocks between killer and victim at time of death (PvP, or PvE when the killing entity is resolved; formatted to 1 decimal place; empty string when no killer could be located) |

After internal variable substitution, strings are optionally processed through PlaceholderAPI using the victim's context (and, if `apply-killer-context: true`, a second pass using the killer's context).

---

## Vanish integration
Requires EssentialsX, SuperVanish, or PremiumVanish. All hooks use reflection and are silently inactive if no supported vanish plugin is present.

**Vanished victim:**
- With `victim-suppress-public: true` (default), no message is sent to non-staff viewers.
- Staff who have custom messages enabled receive the `victim-staff-message` template if configured.

**Vanished killer:**
- Public-facing messages use `vanished-killer-public-name` (default: `Someone`) in place of the killer's real name.
- Staff-only messages show the killer’s real name.
- The victim’s death screen and players who opted out of custom messages get a generic death message with no killer name.

In worlds and regions where ZDM handles the death, these settings take priority over an event message changed by another plugin. ZDM still honours a cleared message in step-aside mode. It can’t change chat sent directly by another plugin.

---

## Staff view
When `general.staff-view.enabled` is true and a template block has non-empty `staff-messages`, players with `zdeathmessages.staffview` receive additional output:

1. If `show-public-copy-when-staff-messages-exist: true`, staff first see the `public-label` line followed by the public message.
2. An optional `separator` line is shown between the public and staff blocks.
3. The `staff-label` line is shown, followed by the `staff-messages` lines.

Players without the permission, or staff viewers while staff view is disabled, see only the public message.

---

## Storage backends

| Backend | Config value | File created |
|---|---|---|
| YAML (default) | `YAML` | `plugins/ZDeathMessages/playerdata.yml` |
| SQLite | `SQLITE` | `plugins/ZDeathMessages/zdeathmessages.db` |
| MySQL | `MYSQL` | (external database) |

If SQLite or MySQL fails to start, ZDM logs a warning and tries YAML. If no backend is usable at startup, ZDM disables itself. A failed reload keeps the previous backend active.

---

## Troubleshooting

- If the plugin disables itself on startup, check your Java version (25 or newer), then look for a YAML or storage error in the console.
- **PlaceholderAPI error on startup:** PlaceholderAPI is a required dependency; the plugin cannot load without it.
- **Custom messages not appearing:** Ensure `general.enabled: true` and `worlds.default.enabled: true`. Non-vanilla custom plugin damage is intentionally skipped, even though vanilla damage-source keys such as hot sulfur cube contact are handled.
- **Death skipped with no message:** Another plugin may have modified the death message between event priorities. By default ZDM steps aside in this case. Set `general.plugin-coexistence.step-aside-when-message-changed: false` to have ZDM always fire, or check for conflicting death-message plugins.
- **WorldGuard region not being respected:** Confirm `respect-worldguard: true` in `general` and that the region ID is listed under `regions.disabled` in the correct world section.
- **Vanish hook not working:** Check the startup console for a `Hooked vanish via ...` line. If absent, no supported vanish plugin was detected.
- **YAML syntax error on reload:** The plugin will report the error to console and leave the current config active. Fix the syntax and run `/zdm reload` again.
- **MySQL fallback to YAML:** The plugin logs `Storage backend MYSQL failed; falling back to YAML.` — check your MySQL credentials and connectivity.

---

## Uninstall

1. Remove the JAR from `plugins/`.
2. (Optional) Delete `plugins/ZDeathMessages/` if you don't need the data/config anymore.
3. Restart the server.

---

## 🧑‍💻 Author

- **Zenologia**
