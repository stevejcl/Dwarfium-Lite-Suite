# Ports, pages and files

## Ports

| App | Default port | Notes |
|---|---|---|
| Dwarfium Scope Archive | **8080** | Local only, unless started with `--lan` / Hub *LAN access* |
| Dwarfium Lite | **8090** with the Hub | Started by hand: chosen automatically and printed at startup; `--port` fixes it. Always reachable on the network |
| Dwarfium Lite, HTTPS | **8443** | Only when [HTTPS for phones](../how-to/remote.md#https) is on: relays to the port above |
| Dwarf live view | 8092 | `http://<dwarf-ip>:8092/mainstream` (Tele), `/secondstream` (Wide) |

## Dwarfium Lite pages

| Address | Page |
|---|---|
| `/` | Dashboard |
| `/session/<dwarf>` | A Dwarf's page (`/programs`, `/explorer`, `/settings` below it) |
| `/sites`, `/pairing`, `/manual-config` | Sites, Bluetooth pairing, manual configuration |
| `/plan-target` | Plan a target (opened by Scope Archive) |
| `/catalog` | DSO catalog, sky map, mosaic planner |
| `/mosaic-planner` | Milky Way mosaic planner |
| `/program-schedule` | Programs and native schedules of every Dwarf |
| `/watch`, `/watch/<dwarf>` | Watch mode (read-only) |
| `/wake-dwarf` | Wake up a Dwarf from the phone |
| `/logs` | Live log |

## Where the data lives

=== "Dwarfium Lite"

    | File / folder | Holds |
    |---|---|
    | `devices.json`, `config_*.py` / `config_*.ini` | Your Dwarfs |
    | `Devices_Sessions/<dwarf>/Astro_Sessions/{ToDo,Current,Done,Error}/` | Programs |
    | `sites.json`, `spots.json` | Your Sites; their spots and horizons |
    | `horizon_captures/` | The photos of your horizon captures (zip) |
    | `end_of_night.json` | After the session / end of the night settings |
    | `task_check_cache.json` | View / Check results |
    | `~/.astro_dwarf_session/catalog_add_on.json` | Your own objects (*My objects*, the catalog page's) — next to Scope Archive's catalog instead when it is installed side by side |
    | `~/.astro_dwarf_session/favorites.json` | Your favourite objects |
    | `components/locales/` | Languages |
    | `~/.astro_dwarf_session/https/` | HTTPS for phones: its settings, certificate authority and server certificate |

=== "Scope Archive"

    | File / folder | Holds |
    |---|---|
    | `dwarf_backup.db` (+ `.bak`, `.last`) | The archive database and its automatic copies, in the `db` folder → [Restore](../how-to/archive.md#db-restore) |
    | `db/dso_catalog.json` | DSO catalog (also used by Lite when installed side by side) |
    | `transfer_journal.json` | Transfer history |
    | `logs/` | Analyze-everything logs |
    | At the archive's root: `_WCS_MOSAIC`, `_FIXED_FOREGROUND`, `_PHOTOMETRY/<star>/<session>/` | Milky Way mosaics, fixed foregrounds, light curves (moved there by Analyze everything) |

=== "Hub"

    | File / folder | Holds |
    |---|---|
    | `hub_config.json` | Hub settings, instances |
    | `<app>/.hub_version.json`, `<app>/.hub_backup/` | Installed version, previous version's files |
    | `sync_backups/` | Zips made before a synchronization |
