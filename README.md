# ISR Trainer

A browser-based drone **Intelligence, Surveillance & Reconnaissance** training sim, built around realistic sensor-operator interfaces. Mobile-first, with full keyboard & mouse support on desktop. One self-contained HTML file — just open `index.html`.

## Modes

### Search & Rescue
Plan search patterns on a radar-style tactical display, fly the aircraft, scan the EO (daylight) / IR (thermal) camera feed, and locate a missing person. Models ground sample distance, probability-of-detection coverage, battery/link/wind, and FAA Part 107 altitude limits. Ends with a scored debrief and training notes.

### Hide & Seek
- **Seek vs AI** — you fly the drone against an AI hider that uses cover, freezes when you're near, and relocates.
- **Hide vs AI** — you're on foot in a ground view, evading an AI search drone. Use canopy, stance, movement discipline and an emergency blanket.
- **Online, 2 players** — real-time peer-to-peer match (PeerJS room codes) over shared seeded terrain; rematch swaps roles.

## Controls
- **Desktop:** WASD fly · Q/E yaw · R/F climb/descend · wheel zoom · T thermal · click/Space mark · 1–4 patterns · G autopilot · H return home · V swap tactical/camera view. On foot: WASD move · Shift run · C prone · B blanket.
- **Mobile:** twin sticks + on-screen buttons; tap the camera window to mark.

## Play
Open `index.html` in any modern browser, or host it (e.g. GitHub Pages) and open the link on your phone. Online play needs internet access.
