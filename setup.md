# Home setup

Updated: 2026-12-30

Edit this file and the 3D graphic follows. Keep the ids in the first column.

- **Status:** `active`, `planned` or `hidden`
- **New device:** add a row with a new id. It appears as a simple box (up to 4).

## Devices

| Id | Name | Shelf label | Status | Description |
|---|---|---|---|---|
| main | Mac mini M4 | Mac mini M4 | active | Private machine and music production. |
| ai | Mac mini M6 | Mac mini M6 | active | Production system for my own product. |
| nas | Network storage | Storage | active | Files, photos and archive. |
| sw | Network switch | Switch | active | Everything wired meets here. |
| ap | Wi-Fi access point | Wi-Fi | active | Wireless for laptop and phone. |
| imac | iMac | iMac | active | Scanning and documents. |
| scan | Document scanner | Scanner | active | Paper in, searchable PDF out. |
| mon | 4K monitor | 4K monitor | active | Desk display for the Macs. |
| mbp | MacBook M3 | MacBook M3 | active | Vibe coding machine. |
| px | Phone | Phone | active | Takes the photos. |
| lights | Smart lights | Lights | active | Tap a lamp in the room to change its colour. |
| hub | Smart home hub | Smart home | active | Runs the living room, with its remote. |
| tv | TV box | TV box | active | Television. |
| cdj | Pioneer CDJ-3000 pair | CDJ-3000 | planned | Two players, either side of the mixer. |
| djm | Pioneer DJM-A9 | DJM-A9 | planned | Four-channel mixer. |

## Connections

- To `sw` = network cable. To `ap` = Wi-Fi. Both are always visible.
- To any other device = dependency. It appears as a dotted line when you select the device.
- Speed: `10G`, `2.5G`, `1G`, `100M`, or `-` to show no speed.

| From | To | Speed | Note |
|---|---|---|---|
| main | sw | 10G | |
| ai | sw | 10G | |
| nas | sw | 10G | |
| ap | sw | - | |
| imac | sw | - | |
| lights | sw | - | |
| hub | sw | - | |
| tv | sw | - | |
| mbp | ap | - | 10 Gb/s when connected by LAN cable |
| px | ap | - | |
| mbp | ai | - | built on the MacBook, runs on the M6 |
| px | nas | - | photo backup |
| scan | imac | - | scans go to the iMac |
| imac | main | - | the M4 will replace the iMac |
