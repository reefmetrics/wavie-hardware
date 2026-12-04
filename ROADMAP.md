# Roadmap

This is what we are building toward. It is a plan, not a promise: items can change, slip or be dropped. Progress is posted on [Discord](https://discord.gg/4rHbTdAK5G).

## Next steps

In order, each depending on funding:

1. Assemble and bring up the V0.2 boards: power rails, I²C scan, valve and pump motion, photometer (see the [test plan](https://github.com/reefmetrics/wavie-hardware/wiki/Test-plan)).
2. Measure pump repeatability, the common-line volume and photometer noise and drift on the V0.2 build.
3. Resolve the chemistry design review's open findings (green LED wavelength, bottle size, waste volume), then make and test one reagent line at a time against reference standards, starting with alkalinity.
4. Firmware: the safety layer and test runner first, then scheduling, calibration and over-the-air updates.
5. Next board revision: the fixes listed in the [V0.2 release notes](https://github.com/reefmetrics/wavie-hardware/releases/tag/v0.2-design) and anything found in bring-up.

## Beta Kit

Coming soon. There is no set ship date: Wavie needs funding to finish development, and Beta Kits ship once the project is fully funded.

| Area | Planned | State |
|---|---|---|
| Enclosure and mechanics | Splash-resistant tower, removable sleeve, modular pump, optics and valve | Designed and published as pre-release CAD; may still change |
| Electronics | Main board, LED array, RGB board | First main board (V0.1) built and bench-tested; the V0.2 boards are designed and published in [`pcb/`](pcb), and bare boards have been made but not yet assembled |
| Probes | Continuous pH, ORP, salinity and temperature | In development |
| Dissolved oxygen | Input built in; probe sold separately at launch | In development |
| Reagent chemistry | Alkalinity, calcium, magnesium, nitrate, phosphate | Designed on paper; [methods](chemistry) and [design review](chemistry/REVIEW.md) published; not yet bench-tested |
| Firmware | Scheduled tests, calibration, self-test, over-the-air updates | In development |
| ReefMetrics app | Readings, trends and alerts on iOS, Android and web | In development |
| Lighting | Custom ring and logo colours, status at a glance | In development |
| Recovery | Re-flash firmware over USB-C | Planned |

## After the Beta Kit

| Item | State |
|---|---|
| Hardware design files published in this repository | Published October 2026 as pre-release designs; updated as the hardware changes |
| Replacement parts sold at cost | Planned |
| Firmware source published | Planned: as much of it as possible, under PolyForm Noncommercial 1.0.0, once it is out of development |
| Reagent formulations published | Methods published; exact formulations planned once the chemistry has been tested |
| Reagent subscription and the dissolved oxygen probe in the store | Planned for launch |
| Wavie Dose, a dosing unit driven by Wavie's results | Planned, no release date |
| Wavie Power, switched power and control for tank equipment | Planned, no release date |
