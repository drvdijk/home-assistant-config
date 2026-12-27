# Home Assistant config

Configuration for a personal Home Assistant instance on a Raspberry Pi 5. On the Pi, `/config` itself is the git working tree of this repo (branch `main`). Agents work in a separate clone. Changes take effect only after the user pulls them on the Pi and reloads or restarts Home Assistant.

## Boundaries

- Leave changes in the working tree. Do not commit or push; the user does that after reviewing the diff.
- Do not connect to the Pi or to Home Assistant unless the user asks for it in the session.
- Never put secrets in files. Use `!secret name` and tell the user which name to add to `secrets.yaml`. Do not show the contents of `secrets.yaml`.
- Change only what the task requires, no unrelated cleanup.
- Follow the user or environment instructions for the reply language. The language of this file does not decide that.

## Before you start

- Run `git status` and `git log -1`. If the working tree is not clean, report that first.
- Ask the user whether the Pi has uncommitted changes. Home Assistant modifies files there itself, for example `automations.yaml`, `scripts.yaml` and `scenes.yaml` through the UI, and `.HA_VERSION` on updates.

## Structure

One file per purpose:

- `configuration.yaml` only bootstraps; everything else is loaded through `packages: !include_dir_named integrations`.
- `integrations/<name>.yaml`: one file per integration.
- `integrations/automation.yaml` loads `automations.yaml` (UI) and `automations/` (manual).
- `integrations/script.yaml` loads `scripts.yaml`, `integrations/scenes.yaml` loads `scenes.yaml`.
- `integrations/homekit.yaml` is the HomeKit Bridge "Spiegell":
  - which entities: `assistants/siri/include_entities.yaml`
  - settings per entity: `assistants/siri/entity_configs/`

## Pitfalls

- A file loaded through `!include` must exist, even if it is empty. Otherwise HA cannot load the config. Keep the empty file, or remove the reference as well.
- The HomeKit Bridge starts by itself once HA has finished starting, even if Z-Wave is down. Changes to the bridge require an HA restart.
- Before renaming an entity ID, search the whole repo for the old name. References are not updated automatically.
- HomeKit remembers the name an accessory had when it was paired. Report it if a change affects a name or entity in the bridge.

## Wrapping up

End with:

1. Which files changed and why.
2. A suggested commit message.
3. What the user needs to do on the Pi: `git pull`, `ha core check`, and whether a reload is enough or a restart is needed.
4. What the user should test afterwards, and what could not be verified.
