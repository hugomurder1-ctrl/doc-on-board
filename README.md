# Doc on Board Case Runner

Block C case app for the workshop "Is there a doctor on board?" (Al Salama Hospital Academy). One offline page: `index.html`.

Built from sources kept outside this repository; do not edit `index.html` by hand.

## Entrance screen

`entrance/index.html`: the animated entrance projection (live SVG animation, loops forever, offline). Open it in Chrome and click once for full screen.

## Workshop timers (Block B, 20 minutes)

- `timer/terminal-1/`: Terminal 1 (upper floor, big room), Workshop 1 CPR & AED in the aisle + Workshop 2 The emergency medical kit.
- `timer/terminal-2/`: Terminal 2 (upper floor, small room), Workshop 3 Vital signs and oxygen.
- Keys: Space start/pause · N cabin sound on/off · R reset · ↑/↓ ±1 min · F full screen. `?min=25` changes the length. Chime at 2 minutes left and at the end.
- Cabin sound: a synthesized engine and airflow bed (no audio file), fades in when the timer starts, out on pause and at zero. On by default; the choice is remembered per computer.
- `timer/` (no subfolder) is the older version with a room picker.
