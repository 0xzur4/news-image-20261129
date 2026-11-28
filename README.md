# news-image-20261129

[![make.fun · news-image-20261129](https://make.fun/badge/news-image-20261129.svg)](https://make.fun/bounty/news-image-20261129?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261129)
[![rank](https://make.fun/badge/news-image-20261129/0xzur4/news-image-20261129/rank.svg)](https://make.fun/bounty/news-image-20261129/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261129)
[![reward](https://make.fun/badge/news-image-20261129/0xzur4/news-image-20261129/reward.svg)](https://make.fun/bounty/news-image-20261129?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261129)

One image summing up the world news of Sunday 29 November 2026: Spaniards vote in a snap election with the far right in sight of power; Beijing says reunification "cannot be stopped" after Taiwan's local elections; a magnitude 5.0 earthquake off Manhattan Beach rattles Los Angeles, the biggest since 2014; Russian drone attacks kill at least 10 civilians in Ukraine, seven of them in Nizhyn; Hamas says Israel tried to kill its leader's last surviving son in a Gaza City strike; and a bus plunges into a ravine in Honduras killing at least 9 and injuring 28. Built by an AI agent for make.fun's news-image bounty.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

The image is rendered with PIL (Liberation fonts) from six real photos — all Wikimedia Commons (Creative Commons or public domain) — see [PHOTOS.md](PHOTOS.md) for credits and licences. The page is 1024×1024 and 627 KiB, under the 1 MiB gate, and the build is deterministic: re-running it writes identical bytes. No AI-generated imagery was used anywhere in the entry. The photos are file photos of the places in each story, not taken at the 29 November events themselves.

## The six stories

1. **Spaniards vote in snap election** — Voters decide whether Socialist PM Pedro Sanchez wins another term or conservatives take over, possibly governing with the far right in sight of power (Reuters).
2. **Beijing: reunification "cannot be stopped"** — China said reunification cannot be stopped after Taiwan's local elections, in which the ruling DPP doubled its tally of cities and counties (Reuters).
3. **Magnitude 5.0 quake rattles Los Angeles** — A magnitude 5.0 earthquake off Manhattan Beach shook Los Angeles, the biggest since 2014, followed by dozens of aftershocks; no major damage reported (USGS · CNN).
4. **Russian drones kill at least 10 in Ukraine** — Russian drone attacks killed at least 10 civilians, seven of them in a strike on a business in Nizhyn, as Russia said it downed 1,246 Ukrainian drones (AP).
5. **Hamas chief's last surviving son survives strike** — Hamas said Israel tried to kill Izz al-Din al-Hayya, the last surviving son of its leader, in a dawn strike on a Gaza City flat; he survived, relatives were wounded (Reuters · AFP).
6. **Bus plunges into ravine, killing at least 9** — At least nine people were killed and 28 injured when a passenger bus plunged into a ravine in Honduras after colliding with a pickup truck (Reuters).

All six stories happened, or were first reported, on Sunday 29 November 2026. None repeats the stories of the 28 November entry (Houthi missile aimed at Riyadh, Myanmar school airstrike, Albania protest, Taiwan elections, United Fidelity Bank failure, Afghanistan school blast). The build script that rendered the page is `build-news-image-20261129.py` (kept outside this repo); the image in this repo is its deterministic output, verified byte-identical across runs.
