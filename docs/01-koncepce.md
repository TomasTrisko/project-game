# 1. Základní koncepce – Cyber-Runner

## Úvod a pointa hry
Každé patro je těžší, ale ty jsi s každým patrem silnější. **Cyber-Runner** je 2D akční plošinovka, která otestuje reflexy i taktické myšlení. Hráč přeskakuje smrtící laserové pasti, zabíjí monstra i stráže a sbírá datové čipy ve stráženém megakomplexu. Na konci každé úrovně čeká černý trh, kde lze vyměnit nasbírané čipy za vylepšení statistik a unikátní perky.

## Core Loop a herní režimy
Hra je rozdělena na samostatné, náhodně generované úrovně (patra věže), mezi kterými se ve výtahu otevírá obchod (Zbraň, Armor, Rychlost) a následný výběr 1 ze 3 speciálních perků.
* **Příběhový režim:** Cca 10 pater věže, mini-bossové a finální boss na 10. patře. Každý boss aplikuje unikátní negativní efekt.
* **Nekonečný režim:** Nekonečný postup s ukládáním mezi patry a pravidelnými bossfighty.
* **Trénink:** Testovací aréna pro vyzkoušení pohybu, zbraní a upgradů.

## Cíl hráče
Probojovat se všemi patry komplexu, kombinovat synergické upgrady a porazit finálního bosse v co nejlepším čase.

## Technologie a architektura
* **Herní engine:** Godot 4 (2D, boční pohled)
* **Ukládání dat:** JSON (postup v nekonečném režimu, nejlepší časy)
* **Grafika a level design:** 2D Pixel Art (Aseprite / Photopea, Tiled / Godot TileMapLayer)
* **Audio:** Elektronický/rockový podkres + klidnější synth v obchodě (Suno AI), 8-bit/elektrické SFX (Audacity, vlastní zvuky)
* **Verzování:** GitHub

## Hypotézy k otestování
1. Hráči budou mít zpočátku problém s multitaskingem (pohyb, střelba a sledování pastí zároveň).
2. Hráči se pokusí hru speedrunovat, ale bez správného zvládnutí mechanik a upgradů to bude velmi obtížné.
