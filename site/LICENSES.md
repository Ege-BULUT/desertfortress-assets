# Site pictures: mode card, update covers, cover pool

In-game screenshots taken in Unreal Engine 5.8 (Ultra preset) on the Desert Fortress maps Ashgate v2, Zafran, Sahrat,
Novoledsk and Brennick with bots fighting. Files marked `polished` in `manifest.json` went through one ComfyUI img2img pass
(Z-Image Turbo, denoise 0.30) on top of the screenshot; `raw` files are the screenshot as taken. This folder holds rendered
images only: no mesh, texture, material or other source file of any asset is included or redistributed here.

## Files
- `cards/escort.webp` (1520x855): the Warhead Escort mode card on the site (`desertfortress/assets/img/halv.webp`).
  Ashgate v2, a three-man squad firing through smoke. A stand-in until the game has a proper escort vehicle asset.
  Graded 2026-12-08 with the game's own Footage picture look (LUT, barrel lens, vignette, grain) to sit with the Conquest and
  Demolition cards.
- `updates/2026-12-01a.jpg` (1600x900): cover of the "Hit markers, a death recap and door sounds" update. Zafran, a rifleman and a tracer.
- `updates/2026-12-01b.jpg` (1600x900): cover of the "Every level now pays out" update. Ashgate v2, a pair over a concrete barrier.
- `updates/pool/` (1920x1080): candidates Ege did not use yet, kept for later update covers (crop to 1600x900):
  - `tile05_fight_sahrat_12.jpg`: Sahrat day, a pair advancing and firing (raw)
  - `tile06_snow_novo_02.jpg`: Novoledsk snow, rifleman with a laser, mountains (raw)
  - `tile07_night_novo_09.jpg`: Novoledsk night, muzzle flash and a green laser (polished)
  - `tile09_fight_zafran_17.jpg`: Zafran day, two soldiers behind stone walls (polished; a wooden crate mid-street)
- `manifest.json`: source shot, candidate tile number (sheet of 2026-12-07) and raw/polished for every file, the 20 game
  loading pictures included.

## Content visible in the pictures
- Soldiers, outfits and weapons: the same models as the class sheets; credits and licences in `../classes/LICENSES.md`.
- Map buildings, props, ground and vegetation: Fab listings (Quixel Megascans and other sellers) under the Fab Standard
  License, which allows publishing renders; plus our own modelling and Unreal Engine content (Unreal Engine EULA).
