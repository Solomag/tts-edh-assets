# tts-edh-assets

Static files for a private Tabletop Simulator Commander table, served from here so
every player can load them:

- `files/` — images and models the table uses. Each one was originally linked from
  another host (imgur, imgbox, pastebin, Google Drive, img.klrmngr.com, …);
  `manifest.json` maps each original URL to its file here.
- `steam.json` — the same files uploaded to the host's Steam Cloud, as a fallback
  the host can switch the table to.
- `version.json` — the table's current version, read by the table to tell the host
  about updates.

The files belong to their original authors: the MTG EDH 4-player tables (π, χ) on
the Steam Workshop and the creators they credit. Card images are © Wizards of the
Coast. This repository only mirrors them for loading in Tabletop Simulator.
