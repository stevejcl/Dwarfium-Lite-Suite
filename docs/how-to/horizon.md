---
tags:
  - Lite
  - Planning
---

# Spots and horizons

A target 25° high is no use behind a 30° tree. A **spot** is a place of a [Site](connect.md#sites) where you set the Dwarf down (terrace, bottom of the garden…), with its **horizon**: the height of the trees and roofs all around. Dwarfium Lite then plans with what can really be seen from there.

Without spots nothing changes: only the minimum altitude counts.

<div class="video"><iframe src="https://www.youtube-nocookie.com/embed/Un48gTAv8wk" title="Spots and horizons (video, 3:05)" loading="lazy" allow="encrypted-media; picture-in-picture; fullscreen" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe></div>

## Create a spot { #create }

**App:** Dwarfium Lite → **Sites** → *Spots and horizons*, on the Site's card

The Site needs its location. Three ways to get the horizon:

| You have | Use |
|---|---|
| A DWARF 3 or a DWARF mini on the spot | [Capture the horizon with a Dwarf](#capture) |
| A `.hrz` file (N.I.N.A. and similar tools) | **Import a horizon file (.hrz)** |
| The zip of an earlier capture (photos + `capture.json`) | **Build from a capture (.zip)** |

Type the **Spot name** first; left empty, an imported spot takes the file's name. Each spot is listed with its profile, from North to North. Importing a file under an existing name replaces that spot's horizon.

![A Site with two spots, Garden and Entrance, and the profile of their horizon](../assets/images/spots-site.png){ width="414" }

??? info "The .hrz format"
    One `azimuth altitude` pair per line, in degrees (0 = North, 90 = East). The points can be sparse: the heights between them are interpolated. `#` and `;` start a comment.

## Capture the horizon with a Dwarf { #capture }

**App:** Dwarfium Lite → **Sites** → *Spots and horizons* → **Capture the horizon with a Dwarf**

The Dwarf takes wide-angle photos all round, and the app finds the top of the trees and roofs in them. For a **DWARF 3** or a **DWARF mini**, connected and idle.

!!! danger "Never let the Sun into the field"
    The Dwarf turns all round with its lenses open. Do it when the Sun can't enter the field: on an overcast day, or with the Sun behind a building. The app asks you to confirm it.

1. In **daylight**, preferably overcast, set the Dwarf level on its spot, in alt-az mode.
2. Choose the Dwarf, the spot's name and the number of **rows** of photos: 12 photos and a few minutes per row. More rows see higher obstacles; 3 is the default.
3. **Prepare the Dwarf**: it levels its camera.
4. Turn the **whole support** so that the Dwarf faces due **South** (compass), then **Start the capture**.
5. DWARF 3 only, optional: turn the support due **North** for the photos that complete the back, or **Skip**.
6. [Check the horizon](#check).

A complete capture saves its spot by itself, even if the page was closed meanwhile. If a spot already has that name, it is kept and the new one gets the date. The photos are also kept, zipped, in `horizon_captures/`.

!!! tip "South sets the direction of everything"
    The whole horizon is turned by the same error as your South. Mind the metal and the magnets near the compass.

## Check and correct the horizon { #check }

After a capture or a zip import, the panorama is shown with the horizon found, as a **blue line**: check that it follows the top of the trees and roofs.

![The panorama from North to North, with the horizon found as a blue line over the trees and the roof](../assets/images/horizon-check.jpg)

*A horizon captured with a DWARF mini: a tall tree in the South-East, a house in the West. The landscape is blurred for these docs; the app shows the photos.*

To correct it, type one line per stretch — *from azimuth*, *to azimuth*, *altitude* — then **Preview corrections** and **Save**:

```text
206 228 14
350 10 22
```

The second line goes through North. Whole degrees for the azimuths.

| The app says | Meaning |
|---|---|
| *Over N degrees the obstacles reach the top of the photos* | They may be higher: capture again with more rows |
| *N degrees had no usable photo* | Filled in from the neighbouring ones: check them |
| *Photos placed from the motor angles only* | No common points found between the photos: on a DWARF mini the directions can be far off |

## See from which spot a target is visible the longest { #best-spot }

**App:** Dwarfium Lite → program editor or native schedule editor → altitude chart

The chart uses the spots of the Sites **within 2 km** of the Dwarf's location (its Settings). A target counts as visible only above **both** the minimum altitude and the spot's horizon, drawn on the chart under the target.

- **Spot** — *Automatic (best spot)*, one spot, or *No horizon*.
- The spots are ranked by their longest continuous slot, with its times: click one to choose it.
- **Use best slot** takes the slot of the chosen spot.

![The altitude chart of the Pleiades with the horizon of the best spot, and the two spots ranked below](../assets/images/spot-altitude-chart.png){ width="482" }

*The Pleiades on 17 December: 8 h from the entrance, 6 h 40 from the garden, where the trees hide them longer in the evening.*

## Where else the horizon is used { #used-by }

| Where | What it does |
|---|---|
| [Pick from catalog](plan.md#catalog) | **Visible** column: the longest time tonight, per spot |
| [Catalog page, sending to the Dwarfs](plan.md#share) | Each target's slot stays inside its visibility from the Dwarf's spot |
| [Milky Way planner](mosaic.md#milky-way-planner) | The sky limit of the tiles |

## Copy the spots to another installation { #copy }

**App:** Dwarfium Hub → **Synchronize**

The spots missing on one of two Lite installations (home PC, laptop, mini PC) are copied with their horizon, both ways. The photos in `horizon_captures/` stay where they were taken.
→ [Take a laptop to the field](remote.md#laptop)

## Use the horizon in Stellarium { #stellarium }

**App:** Dwarfium Lite → **Sites** → *Spots and horizons* → the globe button of a spot (**Export to Stellarium**)

It makes a zip with the spot's horizon and the Site's location. In Stellarium: **Sky and viewing options → Landscape → Add/remove landscapes**, and install the zip.
