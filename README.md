# Aotearoa signs

Town name boards and road signs for the Aotearoa DayZ terrain. Designed by Keybro, [Keybrogaming.com](https://keybrogaming.com). Ideas and brainstorming by sirvival.

`config/signs.hpp` is included from the terrain `config.cpp`. Textures are in `data/signs/`. The two model sources are in `docs/models/` (`sign_town` and `sign_post`).

The step-by-step to models you can see in game is [docs/GUIDE.md](docs/GUIDE.md). The measurements are in [docs/models/SIGNS_BRIEF.md](docs/models/SIGNS_BRIEF.md).

`python tools/signs.py` redraws the textures and the classes. It reads towns, roads and the heightmap from `source/`, which lives in [aotearoa-terrain](https://github.com/KeybroAU/aotearoa-terrain) and in [aotearoa-dayz-map](https://github.com/KeybroAU/aotearoa-dayz-map).

Split out of [aotearoa-dayz-map](https://github.com/KeybroAU/aotearoa-dayz-map).
