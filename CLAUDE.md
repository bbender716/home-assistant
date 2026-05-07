# Home Assistant Configuration

This is a Home Assistant configuration directory managed as a local repo.

## Key Files

- **configuration.yaml** — Main HA config entry point. Includes `automations.yaml`, `scripts.yaml`, and `scenes.yaml` via `!include`. Also configures MQTT, multiscrape (gas price sensor), and notify_events.
- **automations.yaml** — All automations (managed via HA UI and written back here). Edit here or via the HA Automations UI.
- **scripts.yaml** — HA scripts. Currently empty; scripts added via UI will appear here.
- **scenes.yaml** — HA scenes. Currently empty; scenes added via UI will appear here.
- **secrets.yaml** — Sensitive values (API keys, tokens, passwords). Referenced in other files via `!secret <key>`. Do not commit real values.
- **govee_learning.yaml** — Auto-generated calibration data for Govee BLE devices (brightness scaling, offline behavior). Do not edit manually.

## Directory Structure

- `custom_components/` — Third-party integrations (asusrouter, birdbuddy, solcast_solar, linktap, etc.)
- `blueprints/` — Automation and script blueprints
- `dwains-dashboard/` — Dwains Dashboard configuration
- `themes/` — Frontend theme files (loaded via `!include_dir_merge_named`)
- `www/` — Served static files (Lovelace resources, etc.)

## Docker

The Home Assistant Docker setup is configured outside this directory:

- **`/home/bbender716/dockerlaunch/docker-compose.yaml`** — Docker Compose config for running Home Assistant (and related services).

## Notes

- HA version is managed externally (not in this repo).
- `secrets.yaml` should never have real credentials committed.
- `govee_learning.yaml` is written by the Govee BLE integration automatically.
