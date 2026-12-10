---
id: mouse-only
name: Mouse only
summary: A desktop with a mouse and no keyboard or controller.
browser: --viewport 1920x1080
inputs: mouse
optional: false
---

## How to play
`click`, `mouse` (move, click, right, down, up) and `scroll` only. On canvas
screens, work out positions from the screenshot (CSS pixels). On each screen,
press at least one button slowly: `mouse <x> <y> down`, `wait 500`, a
screenshot, then `mouse <x> <y> up`.

## What must be true
- Every menu and screen works by clicking, including going back and changing settings values.
- Gameplay works with the mouse, unless the project says that mouse play isn't supported. In that case the game says so on its title screen.
- There's a visible way to pause with the mouse, such as an on-screen pause button.
- The cursor is visible in every menu. If it's hidden during play, it comes back on pause.
- Hover states never hold information you can't get by clicking.
- A button acts when the click is let go, not on the press. On a slow click nothing changes until the release, and the release never also presses whatever the next screen has under the cursor (a Back button that acts on the press does exactly that).
