# Troubleshooting

??? question "A Dwarf shows *Disconnected* but its light is solid"
    Give it a few seconds: Lite validates the connection with a real round-trip, since a socket can look open while the Dwarf stopped answering. Still nothing → [wake it up](../how-to/connect.md#wake-up) or [check its IP](../how-to/connect.md#ip-changed).

??? question "The Dwarf no longer answers on the home Wi-Fi, even to the official app"
    Switch it to its hotspot over Bluetooth: **Force Bluetooth reconnect** from the PC, or `/wake-dwarf` from a phone next to it. → [Wake up](../how-to/connect.md#wake-up)

??? question "Bluetooth pairing finds no adapter"
    A common issue on some PCs. Use the [manual configuration](../start/first-dwarf.md#2-add-the-dwarf-dwarfium-lite): the IP is enough.

??? question "No live view"
    The live view needs **FFmpeg** (said on the Dwarf's page and in the log when missing), and the Dwarf's port 8092 reachable: `http://<dwarf-ip>:8092/mainstream`.

??? question "*Archive in Dwarfium Scope Archive* is greyed"
    Scope Archive isn't running, or Lite doesn't know its URL: set *Dwarfium Scope Archive URL* and *Dwarf Id* in the Dwarf's Settings (or link it in the [Hub](../how-to/connect.md#link)). Scope Archive must be V3.4.0+.

??? question "Installed on the phone, but it opens with the address bar"
    It was installed from the `http://` address, or the phone doesn't trust the certificate (no padlock in Chrome). Install the certificate authority, remove the icon and install again from `https://<PC IP>:8443/`. → [HTTPS for phones](../how-to/remote.md#https)

??? question "*Available on Desktop only* on the phone"
    That button needs the PC: a Windows folder or file dialog, or a folder or file opened in Windows Explorer. Do it in the app's window on the PC. → [Phone](../how-to/remote.md#phone)

??? question "*Cannot compute a horizon: install…*"
    Lite run from its source code lacks a package: `pip install -r requirements.txt` (for `dwarf_python_api`: `requirements-local.txt`), then restart it.

??? question "No *Spot* choice in the altitude chart or the catalog"
    The Dwarf has no spot within 2 km: check the location in its **Settings** (**Apply from site**) and the Site's. → [Spots](../how-to/horizon.md#best-spot)

??? question "Siril closed the connection during Build Sessions"
    Siril was closed or crashed, but the files made so far are kept. Start Siril again, then **Load Dwarfium JSON** → **Resume (keep the files)** → **Build Sessions**. → [Variable stars](../how-to/photometry.md#measure)

??? question "The card says *no new image for N min*"
    The capture's counts haven't moved for 10 min (or 4 × the exposure): the Dwarf may be stuck. Check it in the official app; if it no longer answers, restart it and [repair the capture](../how-to/capture.md#repair).

??? question "A program says *stopped by the Dwarf at 139/400: battery empty*"
    The Dwarf ended the capture itself, its battery at 10 % or less (it stops around 5–6 %), or it sent POWER OFF. The images taken are kept.

??? question "The PC went off at night, the Dwarf no longer reached from another PC"
    That PC may route your home network for Tailscale (a subnet router), and the other PC uses that route even at home. On the other PC, untick **Use Tailscale subnets** (`tailscale set --accept-routes=false`), or advertise only the remote sites' subnets. The capture itself goes on: Lite reconnects every 5 min while a program is in progress.

??? question "A capture isn't in the Dwarf's Album after a crash or a reboot"
    Its images are on the Dwarf but not its stacked FITS: [repair it](../how-to/capture.md#repair).

??? question "A program is in Error but the Dwarf kept capturing"
    Programs → Results → **Force resume**. → [Force resume](../how-to/capture.md#force-resume)

??? question "The Dwarf didn't power off at the end of the night"
    Something was still planned (a program in ToDo, a native schedule task, a schedule waiting to be sent), *Bulky accessory mounted* is ticked, or Lite was restarted during the delay. → [Unattended](../how-to/night.md)

??? question "The Dwarf is shown in red in the Hub's Installations tab"
    It is connected to two Dwarfium Lite installations: disconnect it from one.

??? question "Network path not found with a computer's name, while its IP works (Windows)"
    Windows resolved the name to another address (often a local IPv6 one). Use the full Tailscale name (`\\pc-name.tailXXXX.ts.net\share`) or the IP (`\\100.x.y.z\share`). `Test-NetConnection <ip> -Port 445` (sharing) and `-Port 8090` (Lite) tell what is reachable.

??? question "Windows messages *ConnectionResetError [WinError 10054]*"
    Harmless Windows / asyncio noise.

??? question "Scope Archive warns the Dwarf type doesn't match"
    It checks the stacked JPEG sizes before scanning. Fix the model in **Dwarf Configuration**. (DWARF 3 and mini can't be told apart over FTP: the configured model is trusted.)

Still stuck? Open an issue with a log excerpt (Lite: `/logs`):
[Dwarfium Lite](https://github.com/stevejcl/astro_dwarf_session/issues) ·
[Scope Archive](https://github.com/stevejcl/dwarfium-scope-archive/issues) ·
[Hub](https://github.com/stevejcl/dwarfium-hub/issues)
