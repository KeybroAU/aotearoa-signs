# Finish the Aotearoa signs

A checklist that takes this repo to signs you can see and collide with on the Aotearoa terrain. Tick each box as you go.

These signs are not a separate mod. `config\signs.hpp` is included by the terrain `config.cpp`, and the two models are packed inside `@Aotearoa`. The terrain checkout is [aotearoa-dayz-map](https://github.com/KeybroAU/aotearoa-dayz-map) at `P:\maps\aotearoa`. The modeller measurements are in [docs/models/SIGNS_BRIEF.md](models/SIGNS_BRIEF.md).

**DayZ Tools folder** below means `steamapps\common\DayZ Tools`. ImageToPAA is `Bin\ImageToPAA\ImageToPAA.exe`.

There are two models:

| Model | Save as | Used by |
|---|---|---|
| `sign_town` | `P:\maps\aotearoa\structures\sign_town\sign_town.p3d` | 136 place-name boards |
| `sign_post` | `P:\maps\aotearoa\structures\sign_post\sign_post.p3d` | 661 shields, speed, Give Way and One Lane Bridge signs |

---

## 0. Before you start

- [ ] **DayZ Tools** installed, and the **P: drive mounted**.
- [ ] **Object Builder** available (DayZ Tools). The first time it opens with broken views, import DayZ Tools' default settings.
- [ ] The map repo is at `P:\maps\aotearoa`, and `config.cpp` includes `config\signs.hpp`.

---

## 1. Copy this repo into the terrain

- [ ] Copy `data\signs\` over `P:\maps\aotearoa\data\signs\`.
- [ ] Copy `config\signs.hpp` over `P:\maps\aotearoa\config\signs.hpp`.
- [ ] Copy `docs\models\sign_town.obj`, `sign_town_geometry.obj`, `sign_post.obj` and `sign_post_geometry.obj` into `P:\maps\aotearoa\docs\models\`.

The town-sign spawn list and the road-sign spawn list stay in the map repo (`mission\dayzOffline.aotearoa\aotearoa\signs_spawner.json` and `roadsigns_spawner.json`). This repo does not place them.

---

## 2. Turn the pngs into paa files

Town boards have no alpha. Cut-out post signs do.

- [ ] For every `data\signs\sign_*.png`, run ImageToPAA and write `sign_<name>_co.paa` in the same folder.
- [ ] For every `data\signs\post_*.png`, run ImageToPAA and write `post_<name>_ca.paa` in the same folder.

> Check: `sign_Wellington_co.paa` and `post_SH1_ca.paa` exist. `config\signs.hpp` points at those paths under `maps\aotearoa\data\signs\`.

---

## 3. Build the two models

Follow [SIGNS_BRIEF.md](models/SIGNS_BRIEF.md) in Object Builder. The short version:

- [ ] Resolution LOD from `sign_town.obj` and `sign_post.obj`. Name the face selection **`camo`**. Material: `data\signs\sign_town.rvmat` or `sign_post.rvmat`. Texture: the stand-in paa from step 2.
- [ ] Geometry LOD from `sign_town_geometry.obj` and `sign_post_geometry.obj`. Selections `Component01`, `Component02`, and so on. Property `class` = `house`. Mass about 40 kg for the town board and 15 kg for the post.
- [ ] Copy Geometry to Fire Geometry, View Geometry and Shadow Volume.
- [ ] Save the p3d files at the two paths in the table above.

> Check: both p3d files are in `P:\maps\aotearoa\structures\`. The face looks along +z.

---

## 4. Pack and look at them

- [ ] In `P:\maps\aotearoa`, run `pack.bat`. It converts any png still missing a paa, then packs the signs into `dist\@Aotearoa`.
- [ ] Copy `dist\@Aotearoa` to the client and the server and start with `-mod=@Aotearoa`.

> Check, in game, at the Wellington sign by SH1 or any SH1 shield:
> - the face reads correctly from the road (if you see the back, rotate the model 180 degrees; if the text is mirrored, flip the face UVs);
> - the cut-out outlines show no grey square;
> - a car stops against the post.

`pack.bat` stops mentioning "No structures/sign_town/sign_town.p3d" once both models are in place, and it then loads the two spawner files.
