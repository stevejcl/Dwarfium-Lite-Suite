---
tags:
  - Hub
  - Lite
  - Scope Archive
  - Maintenance
---

# Install, update, maintain

## Update an app, or go back { #update }

**App:** Dwarfium Hub → **Applications**

- **Update to x.y.z** appears when a new release exists; **What's new** shows its notes. Stop the app first.
- Only program files are replaced: **your data is never touched** (Dwarfs, configs, sessions, database, settings).
- **Back to x.y.z** restores the files the last update replaced.

## Update the Hub itself { #update-hub }

**App:** Dwarfium Hub → header

When a newer Hub exists, it offers to update: it closes and restarts by itself, keeping your data and settings. The apps it started keep running. You can also go back to the previous version. The check is made when the Hub starts.

Not available when the Hub runs from source.

## Start the apps automatically and restart them if they crash { #autostart }

**App:** Dwarfium Hub

- Per app: **Start with the hub**, **Restart automatically** (after a crash, at most 3 times in 10 min — not after you close its window).
- Windows: **Start the hub with Windows** — after a reboot, the Hub starts minimized and starts the apps ticked.

The Hub is the watchdog: if the Hub is closed, nothing is watched.

## Read the logs { #logs }

**App:** Dwarfium Lite → `/logs`

The log file, live, with a text filter. The five previous runs' logs are kept next to it (`astro_session.log.old`, `.old.2` … `.old.5`). A running program also has its step-by-step trace on the Dwarf's page. Include a log excerpt when you [report a problem](https://github.com/stevejcl/astro_dwarf_session/issues).

## Translate the apps into my language { #language }

**Dwarfium Lite:** the texts are in `components/locales/<code>.py` (`en.py` is the reference).

1. `python tools/check_i18n.py --new de "Deutsch"` creates `de.py`, every value marked `# TODO`.
2. Translate (keep `{placeholders}` as they are), set `ENABLED = True`, restart: the language button becomes a menu.
3. `python tools/check_i18n.py --lang de` lists what's missing.

With the packaged app, copy `en.py` to `components/locales/de.py` next to the executable, set `LANGUAGE_NAME` and `ENABLED = True`, translate and restart. Send the file to have it included.

**Scope Archive:** same idea in its `components/locales/` (and `components/help_locales/` for the in-app help); `tools/check_i18n.py` and `tools/check_help.py` audit them.
