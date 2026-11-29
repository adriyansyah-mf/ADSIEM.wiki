# Command center

A wall-style view of where attacks come from, what they hit, and whether the team is keeping up. Viewer and above.

## Controls

- **Window:** 24 hours, 7 days or 30 days.
- **Pause or resume** live refresh. Live refresh runs every 30 seconds.
- **Refresh now.**
- **Wall mode:** full-screen display for a SOC wall. Click "Exit wall mode" to leave.

## Panels

- **Attack origins:** a world map with severity filters. Drag to pan, double-click to zoom, Ctrl and scroll to zoom. Attack paths to your site need `SOC_HQ_LAT` and `SOC_HQ_LON` set on the server.
- **Top origin countries:** click a country to focus it.
- **Source IP detail:** click an IP on the map to see a threat-intel lookup, copy the address, or close the card.
- **Detection severity** and **Response progress.**
- **Live attack feed:** click an item to show it on the map.
- **Triage backlog and SLA:** open alerts by severity and age.
- **Most targeted hosts.**
- **Noisiest detections:** with the share of false positives.
