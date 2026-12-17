# Clanker: Gadget Panic! - 16-bit asset set

All PNGs have transparent backgrounds. The art is drawn at 1x and the game draws it at 2x (one art pixel = 2x2 screen pixels).
Every sheet has a matching .json file giving the frame positions and anchors.

| File | Cell / size (art px) | Contents |
|---|---|---|
| clanker.png | 56x52, feet anchor (26,51) | idle 4, run 6, jump 2, fall 2, land 1, shoot 2, shoot_run 6, shoot_air 2, charge 2, release 2, hurt 2, defeat 4, victory 2 |
| yokai.png | 40x40, feet anchor (20,39) | tanuki walk 4/throw 2/hurt 1; kappa idle 2/hop 2/throw 2/hurt 1; red and blue oni walk 4/attack 3/hurt 1; karakasa float 4/attack 2/hurt 1 |
| vendotron.png | 80x88, feet anchor (40,87), faces left | idle 2, walk 4, shoot 2, dispense 2, telegraph 2, charge 2, dizzy 2, crouch 1, leap 1, hurt 1, defeat 2 |
| tiles.png | 24x24 tiles (48 px on screen, same as the current grid) | 36 tiles: ground set, street, lane, grass, stone, brick, crate, item box (福), steel, planks, roofs, awnings, girder, hover platform, spikes, plaster wall, 3-frame water |
| objects.png | packed, see objects.json | 26 props: 4 shops, 2 houses, kura, shrine, torii, 3 vending machines, pole, lanterns, nobori, karaoke sign, sakura, trees, bamboo, paddy, fence, haystack, scarecrow, bench |
| bg_*.png | separate layers | sky 480x270, Fuji, Tokyo Tower, tileable city and hills, pagoda, 4 clouds (parallax speeds in backgrounds.json) |
| items_fx.png | 24x24 | 5 yen and 50 yen coins (6-frame spin, see-through hole), omamori, tsuru, ramune, shots (blaster, charge 1 and 2, ice, fire, thunder), muzzle flash, charge sparks, hits, dust, explosion |
| checkpoint.png | 24x48 x2 | checkpoint off and on |
| palette.png/.json | | 18 colour ramps of 6 shades each |
