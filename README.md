# Wavie

[![View Wavie on OSHWLab](https://img.shields.io/badge/OSHWLab-View%20Wavie%20on%20EasyEDA-1677FF?style=for-the-badge&logo=easyeda&logoColor=white)](https://oshwlab.com/fatguy1216/wavie-v0-2)
[![EasyEDA Spark 2026](https://img.shields.io/badge/EasyEDA%20Spark-2026%20Entry-FF6A00?style=for-the-badge)](https://oshwlab.com/fatguy1216/wavie-v0-2)
[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey?style=for-the-badge)](LICENSE)
[![Discord](https://img.shields.io/badge/Discord-Join-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/4rHbTdAK5G)
[![YouTube: Introducing Wavie](https://img.shields.io/badge/YouTube-Introducing%20Wavie-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://youtu.be/ifv6hqerLiE)

Wavie is an automated water tester for reef aquariums, made by [ReefMetrics](https://www.reef-metrics.com). It is designed to measure ten parameters on a schedule and report them to a phone app.

[![Watch: Introducing Wavie](https://img.youtube.com/vi/ifv6hqerLiE/maxresdefault.jpg)](https://youtu.be/ifv6hqerLiE)

*Watch [Introducing Wavie](https://youtu.be/ifv6hqerLiE) on YouTube.*

| By reagent | By probe |
|---|---|
| Alkalinity | pH |
| Calcium | ORP |
| Magnesium | Salinity |
| Nitrate | Temperature |
| Phosphate | Dissolved oxygen (probe sold separately) |

The whole instrument is a tower 184 mm tall and 88 mm square.

## Status

Wavie is in development. The **Wavie Beta Kit** is open for pre-order at [reef-metrics.com](https://www.reef-metrics.com/#beta-kit) and is coming soon. There is no set ship date: Wavie needs funding to finish development, and Beta Kits ship once the project is fully funded.

- The first main board (V0.1) was built and brought up on the bench. Testing showed what needed to change, and the revised V0.2 boards are designed and published here. Bare V0.2 boards have been made; they are not yet assembled.
- The reagent chemistry is designed on paper and not yet bench-tested. The methods, volumes, wavelengths and expected accuracy are published in [`chemistry/`](chemistry), with a [design review](chemistry/REVIEW.md) of what must be resolved before the first batch.
- Firmware and the app are still being built.
- We plan to publish the source of as much of the firmware as possible (under PolyForm Noncommercial 1.0.0), and the exact reagent formulations will be published. Both are still in development; the chemistry methods are published now.
- See the [roadmap](ROADMAP.md) for what is planned.

## Open hardware

Wavie is built to be opened, understood and repaired by the person who owns it.

**Independent by design.** Wavie is structured to operate independently and to be run and maintained by its owner. ReefMetrics will offer server support, reagents, maintenance and replacement parts, but the device is not meant to depend on any of them.

- **This repository** holds the hardware design files: the mechanical CAD and the circuit boards. They are pre-release designs and will change before Beta Kits ship.
- **[The wiki](../../wiki)** explains how each part of Wavie works, with the [design calculations](../../wiki/Design-calculations), a [safety analysis](../../wiki/Safety-analysis) and the [test plan](../../wiki/Test-plan).
- **[Uses beyond the home tank](../../wiki/Uses-beyond-the-home-tank)** sets out how Wavie could help coral nurseries, coral farms, research and teaching, and what must happen first.
- **Replacement parts** will be sold at cost.

### What's in this repository

| Folder | Contents | Open with |
|---|---|---|
| [`cad/`](cad) | The mechanical design: the frame assembly and every part placed in it | [FreeCAD](https://www.freecad.org) 1.1 or newer (free) |
| [`pcb/`](pcb) | The three circuit boards: main board, LED array and RGB board | [EasyEDA Pro](https://pro.easyeda.com) (free, in the browser) |

Each folder has its own README listing what every file is.

**Downloads:** the [V0.2 design release](https://github.com/reefmetrics/wavie-hardware/releases/tag/v0.2-design) has the printable parts as STL files, a BOM for each board with LCSC part numbers, Gerber files and PDF schematics for each board, and the EasyEDA Pro project.

### What you may do

The contents of this repository are licensed under [CC BY-NC-SA 4.0](LICENSE). In short:

- You may build, repair and modify a Wavie for your own use.
- You may share your changes, under the same licence, with credit to ReefMetrics.
- You may not make or sell units, kits or parts commercially.

This is a non-commercial licence, so Wavie is open hardware in the sense that the designs are published and free to use for yourself. It does not meet the Open Source Hardware Association's definition, which requires that commercial use be allowed.

### What is not open yet

- **Firmware.** It is still in development and not public yet. We plan to publish the source of as much of it as possible, under PolyForm Noncommercial 1.0.0.
- **Reagent formulations.** The methods are published in [`chemistry/`](chemistry); the exact formulations will be published once the chemistry has been tested. No make-your-own guide is planned, since several of the chemicals are hard to source: ReefMetrics will sell ready-made reagents as a subscription, which is what funds the project, but Wavie is not meant to be locked to it.
- **The names and logo.** "Wavie", "ReefMetrics" and the crescent logo are not covered by the licence. Please do not use them for your own products.

## Community

- Progress updates and questions: [Discord](https://discord.gg/4rHbTdAK5G)
- Email: support@reef-metrics.com
