# Claw PC Preservation (1997)

Working preservation and playability restoration for **Claw** (1997, Windows, Monolith Productions), tested on the ROG Ally X.

- Portfolio guide: https://anthonylzq.dev/preservation/claw
- Archive.org item: https://archive.org/details/claw-pc-preservation-pack

## Contents

- `preservation-guides/claw.md` - the working configuration: verified source with SHA-256, the Nero mdf/mds to ISO conversion, install without the 16-bit installer, Patch 1.3 + No-CD notes, dgVoodoo 2, Steam art and the recommended Steam Input layout.
- `preservation-guides/steam-layouts/` - the Steam Input layout (.vdf) for the ROG Ally X.
- `configs/claw/` - dgVoodoo config, registry template, clipboard helper; per-file destinations in its own README.
- `CHECKSUMS.txt` - SHA-256 of the Archive.org item files; verify with `shasum -a 256 -c CHECKSUMS.txt`.

## Verified primary source

`Claw_Win_EN_ISO-Version.zip` (MyAbandonware), SHA-256 `adeacf7744be8f8cf87b07e506cdcc83d5d2857bbd1aa82b5b8f52276dd57be7`. Keep the extracted `CLAW.mdf` + `CLAW.mds` pair as the master.

## No-CD note

The No-CD file is crack material and is NOT distributed here or in the Archive.org item; get it upstream.
