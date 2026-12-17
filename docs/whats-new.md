# What's new

The highlights of the latest versions, with the page that explains them. Every detail is in each app's changelog:
[Dwarfium Lite](https://github.com/stevejcl/astro_dwarf_session/blob/NiceGui_V3_multi/CHANGELOG.md) ·
[Scope Archive](https://github.com/stevejcl/dwarfium-scope-archive/blob/evolution-main/CHANGELOG.md) ·
[Hub](https://github.com/stevejcl/dwarfium-hub/blob/main/CHANGELOG.md)

## Dwarfium Lite

### 3.2.11 — December 2026

- **Spots and horizons**: give each Site the places where you set the Dwarf down, with the height of the trees and roofs around. The altitude chart tells from which one a target is visible the longest. → [Spots and horizons](how-to/horizon.md)
- **Capture the horizon with a DWARF 3 or a DWARF mini**: photos all round, the horizon found in them, checked and corrected by you. Or import a `.hrz` file. → [Capture the horizon](how-to/horizon.md#capture)
- **Export to Stellarium**: a spot as a landscape. → [Stellarium](how-to/horizon.md#stellarium)
- **Catalog page**: the targets shared between several Dwarfs, by hand or automatically, each from its spot and without overlap. *My Dwarf list* holds 10 objects, and the page has its button in the app. → [Several Dwarfs](how-to/plan.md#share)
- **Pick from catalog**: the time each target stays visible tonight, per spot. → [Catalog](how-to/plan.md#catalog)
- **Milky Way planner**: the spot's horizon as the sky limit. → [Milky Way](how-to/mosaic.md#milky-way-planner)

### 3.2.7 – 3.2.10 — November and December 2026

- **Raw images of the running capture**, shot by shot, to spot trails or clouds while it runs. → [Raw images](how-to/capture.md#raw-images)
- **Native schedule**: the variable star button and **Keep in my objects**, as in the program editor. → [Native schedule](how-to/capture.md#native)
- **Watch page**: the live view when no capture is running, the stacked image during one. → [Watch](how-to/remote.md#watch)
- **Milky Way planner** and **Programs overview** are now pages of the app, in your language, and a link can carry `?lang=`. → [Milky Way](how-to/mosaic.md#milky-way-planner)
- **Remove this Dwarf**, at the end of its Settings. → [Remove a Dwarf](how-to/connect.md#remove)
- A session that ended while Lite was stopped is **checked against the Dwarf's final file**: complete, it is filed as done. → [Capture](how-to/capture.md#force-resume)
- Mosaics: an image in the **full-screen view**, and a finished mosaic no longer filed as failed after a restart. → [Full screen](how-to/capture.md#full-screen)
- The integration time shown counts **stacked frames only**. → [View / Check](how-to/explore.md#view-check)

### 3.2.6 — October 2026

- **Full-screen stacking view**: the stacked image, the session's progress and settings over it, display adjustments shared with the watch views, zoom. → [Full screen](how-to/capture.md#full-screen)
- **Pick from catalog**: a search that finds `m42` as `Messier 42`, **favourites**, **recent targets**, **my objects** (kept from the program editor), a phone layout. → [My objects](how-to/plan.md#my-objects)
- A **Dwarf's name** shown everywhere and renamed in its Settings.
- **Variable stars**: eclipsing binary minima and pulsating star maxima from tonight, one click to fill the program. → [Minima](how-to/photometry.md#minima)
- **HTTPS for phones**: Dwarfium Lite installed full screen on Android, with Dwarfium's certificate reused. → [HTTPS](how-to/remote.md#https)
- **Archive from the phone** opens Scope Archive on the phone (LAN, Tailscale). → [Phone](how-to/remote.md#phone)
- Manual positioning pad on a phone: no more runaway mount, Stop always sent.
- **After the session and end of the night** — leave the end-of-session screen, close the lenses or power off, initial position, bulky accessory. → [Unattended](how-to/night.md)
- **Megastack on the Dwarf** from the explorer (or asked by Scope Archive); missing darks no longer stop it. → [Megastack](how-to/capture.md#megastack)
- **Wake up a Dwarf from the phone** (`/wake-dwarf`). → [Wake up](how-to/connect.md#wake-up)
- Milky Way planner: **foreground pass**. → [Foreground](how-to/mosaic.md#foreground)
- Catalog's Mosaic Inspector reads each frame's `.wcs` file. → [Mosaic](how-to/mosaic.md#dwarf-mosaic)
- Camera settings: **Frames** on the Dwarf's page.
- **Repair a failed capture**: a 2-image repair session, then Scope Archive's Repair opened with both sessions. → [Repair](how-to/capture.md#repair)
- **Connect during a capture** no longer switches the Dwarf's mode (it could hang it); a capture whose counts no longer move is said on the card; a capture ended short says *battery empty* when it was; **Connect all** connects every Dwarf again. → [Troubleshooting](reference/troubleshooting.md)
- The five previous logs kept. → [Logs](how-to/maintain.md#logs)
- **A started capture is never stopped by Lite** for a network or answer problem; reconnection every 5 min while a program is in progress. → [Capture](how-to/capture.md#force-resume)
- **Your own elements** for a variable star (e.g. Krakow's), over VSX's. → [Minima](how-to/photometry.md#minima)

### 3.2.3 – 3.2.5

- **Plan a target** page and **tonight's plan**, opened from Scope Archive. → [Plan](how-to/plan.md#plan-a-target)
- Manual configuration from the **IP alone**; **identify** a Dwarf by its light (Hub). → [Add a Dwarf](start/first-dwarf.md)

### 3.2.0 – 3.2.2

- **Archive in Dwarfium Scope Archive** in one click. → [Archive](how-to/archive.md#one-session)
- **View / Check** what the Dwarf saved. → [View / Check](how-to/explore.md#view-check)
- Catalog: **Dwarf mosaic planner** and **my Dwarf list**. → [Catalog page](how-to/plan.md#catalog-page)
- Add a **language** without changing the code. → [Translate](how-to/maintain.md#language)

## Dwarfium Scope Archive

### V3.4.9 — December 2026

- **MTP Device** (DWARF II): the files are now really copied and checked, straight to one of the Dwarf's backup drives, and the session is registered there. The **RESTACKED** and **STARTRAILS** sessions are listed too. → [MTP](how-to/archive.md#mtp)
- **Quality score**: the sharpness of the stars counts, with the star size (FWHM) and roundness shown; a more gradual exposure scale. A score already given only changes when the session is scored again. → [Quality](how-to/explore.md#quality)
- **Disconnected network drives** no longer freeze the pages: a message says the drive can't be reached.
- **Transfer**: the free space is checked before each session, and a failed transfer says why, its message staying until closed. → [Back up](how-to/archive.md#transfer)
- **Repair and merge**: the free space is checked before anything is removed or copied, and a session is marked repaired only once its files are back on the Dwarf. → [Repair](how-to/capture.md#repair), [Merge](how-to/mosaic.md#stitch)
- **Prepare for Siril** with many sessions (900+): shown page by page, the file generated in the background. → [Siril](how-to/process.md#siril)
- Siril script: the **Build failed** message shows the command that failed, its error and where the log is.

### V3.4.7 – V3.4.8 — November and December 2026

- **Timezone per observation location**, and an **altitude chart** for each target of *What to shoot tonight*. → [Tonight](how-to/plan.md#tonight)
- **Missing darks**: the darks still to take for your sessions. → [Darks](how-to/process.md#darks)
- **Aladin is built in**, with other servers tried when the main ones don't answer. → [Sky map](how-to/explore.md#sky-map)
- Siril script: **photometry from a session folder**, the **rejected frames** on request, improved **HaRGB** combination, one stack per instrument. → [Measure](how-to/photometry.md#measure), [Siril](how-to/process.md#siril)

### V3.4.6 — October 2026

- **Photometry (auto)**: a session measured from Explore, without opening Siril. → [Photometry (auto)](how-to/photometry.md#auto)
- **O–C diagram** of a star across its nights, and **export for the AAVSO**. → [O–C](how-to/photometry.md#oc), [AAVSO](how-to/photometry.md#aavso)
- Frames you trashed can be **deleted from the Dwarf** too; the session shows the exposure really on the disk. → [Quality](how-to/explore.md#quality)
- **Variable star photometry** in the Siril script: Check exposure, light curve, plate solve by `seqplatesolve`, resume after a stop, the flat used, cloudy images left out. → [Measure](how-to/photometry.md#measure)
- **Time of maximum / minimum** with its error and the **O–C**. → [Extrema](how-to/photometry.md#extrema)
- Explore: **Photometry** tab, a star's sessions put together across the drives. → [Light curves](how-to/photometry.md#results)
- Result folders at the archive's root (`_PHOTOMETRY`, `_FIXED_FOREGROUND`, `_WCS_MOSAIC`). → [Files](reference/ports-files.md#where-the-data-lives)
- Analyze everything: **Stop**, and shown again when you come back to it. → [Re-sync](how-to/archive.md#analyze-all)
- Darks of one dark session at two temperatures used together. → [Darks](how-to/process.md#darks)
- On a phone: readable folder picker, *Available on Desktop only* for what needs the PC. → [Phone](how-to/remote.md#phone)
- Mosaic page, **Milky Way** tab: assembly by astrometry. → [Milky Way](how-to/mosaic.md#milky-way-assembly)
- Explore: **Fix the foreground** of a wide session. → [Fix foreground](how-to/process.md#fix-foreground)
- Explore: a session's **frames**, reject the bad ones. → [Quality](how-to/explore.md#quality)
- Sky Map: **best session per object**, hide a session. → [Sky map](how-to/explore.md#sky-map)
- Mosaic page, **Repair** of a failed capture (not only a mosaic), with a backup in the work directory. → [Repair](how-to/capture.md#repair)
- Photometry: comparison stars without Siril's server (local Gaia, VizieR mirrors, AAVSO), the **measuring circle chosen** on the check star, **variable comparison stars** left out. → [Measure](how-to/photometry.md#measure)
- Photometry: **the star's last session's comparison stars** reused, **your own elements** for the O–C. → [Measure](how-to/photometry.md#measure)
- Explore: a **failed capture** marked, repaired from there. → [Repair](how-to/capture.md#repair)

### V3.4.2 – V3.4.5

- **Analyze everything**. → [Re-sync](how-to/archive.md#analyze-all)
- **What to shoot tonight**: plan a target or tonight's plan in Dwarfium Lite. → [Plan](how-to/plan.md#plan-a-target)

## Dwarfium Hub

- **0.1.6**: **Synchronize** also copies the **spots** of your sites, with their horizon. → [Laptop](how-to/remote.md#laptop)
- **0.1.5**: the Hub **updates itself**, and can go back; the apps it started keep running. → [Update the Hub](how-to/maintain.md#update-hub)
- **Installations** tab: home and Tailscale instances, FTP reachability. → [Remote site](how-to/remote.md#remote-site)
- **Dwarfs** tab: link, create, identify. → [Link](how-to/connect.md#link)
- **Synchronize** two Lite installations. → [Laptop](how-to/remote.md#laptop)
