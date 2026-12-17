# The Merge

A 3D dogfighting game in one HTML file. Fly five WW2 fighters or four modern jets over a low-poly ocean, against AI pilots who use the same flight physics as you.

## Play

Open `index.html` in a desktop browser. There is no build step. Three.js r128 loads from cdnjs, so you need a connection.

## Modes

- **Free dogfight:** endless waves. Every third wave mixes props and jets.
- **Arena duel:** one against one, against an aircraft you choose.
- **Team battle:** 3 against 3 or 5 against 5, with AI wingmen and respawns.
- **Online 1v1:** one player creates a match and sends the code; the other types it in. Each picks their own aircraft. The browsers connect directly over WebRTC, introduced by PeerJS's free public server, so each player's IP address is visible to the other.

## Damage

There is no health bar. Each plane has a fuselage, two wings and a cockpit, shown on a diagram at the bottom left: grey (undamaged), yellow, orange, red, then black (destroyed). Losing any part brings the plane down, and a shot-off wing breaks away. A cockpit hit or a missile hit kills at once.

## Controls

| Key | Action | Key | Action |
|---|---|---|---|
| Mouse | Steer: the plane flies to the white ring | Hold C | Free look with the mouse |
| W / S | Pitch down / up | Space | Missile or rocket |
| A / D | Roll | Left click | Guns |
| Q / E | Rudder | X | Flares |
| Shift / Ctrl | Throttle up / down | R | Next target |
| Wheel, Z | Throttle without Ctrl | F / G / T | Flaps / gear / airbrake |
| V | Chase / cockpit view | P / M / H | Pause / mute / help |
| Hold U | Watch your missile fly | | |

Keys override the mouse while you hold them. The game captures the pointer in flight; Esc releases it and pauses.

Ctrl+W closes a browser tab and a page can't block that in a normal window. Use the wheel or Z to throttle down, or play in full screen in Chrome or Edge.
