# Aftermath 1.0

[Play Aftermath in your browser](https://rushellxyz.github.io/aftermath/)

Interactable 3D Scene of destroyed police station. F2 - take screenshot

Explore the damaged Bayline police station as Expie or Milky. Walk through eleven rooms, freeze the scene and fly the camera through the smoke to frame a shot

Aftermath is a fan project by Gunsaw and random screenshot from GTA 6 i saw online.

There is no combat, and no activities of any kind. It isn't a game in traditional sense. Its a way to capture one specific scene

Text disortion is a way to capture mercenary's hollowness, enable it in menus too for full immersion

Requires WebGL 2, hardware acceleration, a keyboard and a mouse.

## Take a photo

Press **P** to pause the scene, then **F** to move the camera independently. Use **E** and **Q** to rise and descend. Press **F2** to save a PNG without the interface. Camera movement and pause work independently.

## Controls

| Keys | Action |
| --- | --- |
| WASD, mouse | Move and look around |
| Shift, C | Run or crouch |
| 1 / 2, Tab | Choose Expie or Milky, open character selection |
| H | Equip or put away the shotgun |
| V, mouse wheel | Switch perspective, adjust third-person distance |
| F, P | Toggle free camera, toggle pause |
| J in free camera | Hide or show the character |
| Mouse wheel, Shift in free camera | Adjust flight speed, boost |
| [ and ] in free camera | Adjust field of view |
| F2, F3, F11 | Save a screenshot, show performance, toggle fullscreen |
| F4 | Open graphics settings |
| B, X | Compare A/B settings, toggle post-processing |
| 0, Esc | Restart the level, open the menu |

**Text Distortion** in the main menu affects the interface only. It starts off. Signs in the station change every five seconds of game time.

## Run locally

Serve the static site from the repository root with `python3 -m http.server 8030 --bind 127.0.0.1 --directory docs` and open [localhost](http://127.0.0.1:8030/).

Built with [Three.js](docs/Three-LICENSE.txt).
