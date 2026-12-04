# Circuit boards

[![Open in EasyEDA on OSHWLab](https://img.shields.io/badge/OSHWLab-Open%20the%20boards%20in%20EasyEDA-1677FF?style=for-the-badge&logo=easyeda&logoColor=white)](https://oshwlab.com/fatguy1216/wavie-v0-2)

All three boards can also be viewed online, with no install, on the project's [OSHWLab page](https://oshwlab.com/fatguy1216/wavie-v0-2).

Wavie's three circuit boards, in one [EasyEDA Pro](https://pro.easyeda.com) project: `wavie-v0.2.epro` holds the schematic, board layout and parts of all three. Import it into EasyEDA Pro (free, in the browser at [pro.easyeda.com](https://pro.easyeda.com) or as a desktop app) with **File → Import → EasyEDA Pro**; KiCad can also import `.epro` files.

From the project you can export whatever you need: Gerbers to have a board made, a BOM, pick-and-place files, schematic PDFs or a 3D model.

| Board in the project | What it does |
|---|---|
| Main board (V0.2) | Runs the instrument: ESP32-S3, the two stepper drivers, the isolated probe inputs, CAN bus, USB-C and power |
| LED array | The photometer's light source: the LEDs and their constant-current driver, facing the light sensor across the cell |
| RGB board | The addressable RGB LEDs of the lighting at the base |

The light sensor is a ready-made TSL2591 module, so it has no board file here.

These are the V0.2 boards. The first main board, V0.1, was built and bench-tested in 2026; testing it showed what V0.2 changes. Bare V0.2 boards have been made but are not yet assembled, so V0.2 has not been tested.

EasyEDA reports three unrouted connections on the CAN connector, U15. They are its second set of pads, left unjoined on purpose for expansion; the connector itself is fully wired.

The [wiki](https://github.com/reefmetrics/wavie-hardware/wiki) explains what is on each board: [Electronics](https://github.com/reefmetrics/wavie-hardware/wiki/Electronics), [Optics](https://github.com/reefmetrics/wavie-hardware/wiki/Optics), [Lighting](https://github.com/reefmetrics/wavie-hardware/wiki/Lighting).

These are pre-release designs and will change before Beta Kits ship. Licensed under [CC BY-NC-SA 4.0](../LICENSE).
