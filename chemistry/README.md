# Reagent chemistry

How Wavie's five reagent tests are designed to work. This page publishes the **methods**: the reactions, the reagent lines, the volumes, the wavelengths and the expected accuracy. The exact formulations (concentrations and recipes) and the manufacturing procedure are kept private while the chemistry is in development; see [Reagents](https://github.com/reefmetrics/wavie-hardware/wiki/Reagents) for the publication policy.

> **Status: design only.** Every figure on this page comes from calculation, not from measurement. None of the reagents has yet been made and run on Wavie. The figures will be replaced with measured results as the [test plan](https://github.com/reefmetrics/wavie-hardware/wiki/Test-plan) is carried out. The open questions are listed in the [design review](REVIEW.md).

## Overview

| Test | Method | Reagent line | Read at | Design range |
|---|---|---|---|---|
| Alkalinity | Acid titration to a pH 4.5 mixed-indicator endpoint | L3 | 615 nm, with 880 nm turbidity correction | 6 to 12 dKH |
| Calcium | EDTA titration at high pH (magnesium precipitated and masked) | L1 | 615 nm, with 880 nm turbidity correction | 350 to 500 ppm |
| Magnesium | EDTA titration of total hardness at pH 9.8, minus calcium | L2 | 615 nm, with 880 nm turbidity correction | 1,150 to 1,500 ppm |
| Nitrate | Reduction of nitrate to nitrite, then Griess colour | L4, then L5 | Green LED (low range), 615 nm (high range) | 0 to 30 ppm |
| Phosphate | Molybdenum blue | L6 (two-part bottle) | 880 nm | 0 to 0.5 ppm |

Six reagent lines serve five tests: magnesium shares the calcium result instead of using its own reagent, and nitrate uses two lines. Each line has its own bottle and valve port. Five bottles ship ready to use; the phosphate bottle is mixed once, by pouring its small activator bottle into the base when it is installed, because its two parts are not stable stored together.

## How each test runs

Every test follows the same pattern on the shared fluid path (see [Fluid path](https://github.com/reefmetrics/wavie-hardware/wiki/Fluid-path)):

1. Flush 0.5 mL of tank sample to waste, to prime the common line.
2. Meter the sample into the cell.
3. Flush 0.5 mL of the reagent to waste, to prime the common line with reagent.
4. Add the reagent: in small steps for a titration, or in one dose for a colour test. The stirrer mixes after each addition.
5. Read the result with the photometer.
6. Empty the cell to waste and rinse it twice with 1.0 mL of tank sample.

The tests run in a fixed order, **alkalinity, calcium, magnesium, nitrate, phosphate**. Alkalinity runs first because its titrant is the weakest and the most sensitive to carry-over from the stronger reagents.

### Volumes

| Test | Sample in cell | Reagent in cell | Most in cell | Cell limit |
|---|---|---|---|---|
| Alkalinity | 2.10 mL | up to 1.20 mL | 3.30 mL | 3.5 mL |
| Calcium | 1.85 mL | up to 1.21 mL | 3.06 mL | 3.5 mL |
| Magnesium (total hardness) | 1.50 mL | up to 1.21 mL | 2.71 mL | 3.5 mL |
| Nitrate | 1.40 mL | 0.98 mL + 0.98 mL | 3.36 mL | 3.5 mL |
| Phosphate | 2.40 mL | 1.00 mL | 3.40 mL | 3.5 mL |

Each line uses 1.71 mL per full set of tests, including its priming flush. Because every line uses the same amount, all six bottles run out together and are replaced together. With the Beta Kit's 150 mL bottles, a refill is rated for 82 full sets of tests, after the calibration runs and a small reserve; the bottles are replaced after 82 sets or 28 days, whichever comes first. So that each refill is used up within its 28-day in-use life, Wavie runs **at least three full sets of tests a day** (one every 8 hours) while reagents are installed; 82 sets then take about 27 days. Owners can test more often, which shortens the time between refills.

### Titrations: alkalinity, calcium, magnesium

The pump adds titrant in steps, coarse at first and fine near the endpoint, and the photometer reads the indicator's colour after each step. The endpoint is the **steepest point of the colour change** (the inflection), interpolated between steps. The result is calculated from the volume of titrant at the endpoint, the sample volume and the titrant strength.

- **Alkalinity:** dilute sulfuric acid with a bromocresol green and methyl red indicator, blue to yellow at about pH 4.5. Sulfuric acid is used instead of hydrochloric acid because it does not evaporate from a vented bottle. The result includes borate, as reef test kits do.
- **Calcium:** EDTA with hydroxynaphthol blue. The titrant carries enough alkali to raise the cell to about pH 12.9, which precipitates magnesium so that only calcium is titrated. The precipitate clouds the cell, so each 615 nm reading is corrected with an 880 nm reading, where the indicator does not absorb but the cloudiness scatters.
- **Magnesium:** EDTA with Calmagite at pH 9.8 measures calcium plus magnesium (total hardness). Magnesium is total hardness minus the calcium result from the same set of tests.

### Nitrate

Nitrate is reduced to nitrite with **hydrazine**, catalysed by copper, at about pH 10 (line L4). The reduction is run **to completion** over a 20-minute hold, so that the result does not depend on room temperature. Line L5 then adds the Griess reagents (sulfanilamide and NED in dilute phosphoric acid), which turn nitrite into a magenta dye. Low nitrate is read at the green LED, close to the dye's peak near 540 nm; high nitrate is read on the dye's weaker shoulder at 615 nm so the reading stays in range.

### Phosphate

Phosphate is measured by the molybdenum blue method: acidic molybdate with ascorbic acid forms a blue complex that absorbs most strongly near 880 nm. The 880 nm reading is taken through the sample **before** the reagent is added and again after 15 minutes of colour development, with the detector settings fixed. The difference is the signal, so the sample's own cloudiness cancels.

## Expected accuracy

These are calculated single-run uncertainties (one standard deviation), assuming a pump dispensing uncertainty of ±0.05 mL and an endpoint uncertainty of ±0.02 mL. The pump has been calibrated on a prototype at about 0.43 µL per step, so the measured figures may be better; they will be confirmed by the test plan.

| Test | At the design centre | At the edge of the range |
|---|---|---|
| Alkalinity | ±3.8 % at 8 dKH | ±4.7 % at 6 dKH |
| Calcium | ±3.6 % at 420 ppm | ±3.9 % at 350 ppm |
| Magnesium | ±4.7 % | |
| Nitrate | ±3.0 % | ±3.7 % at the high end |
| Phosphate | ±1.7 % at 0.5 ppm | ±3.5 % at 0.1 ppm |

The figures above leave out the calibration's own uncertainty, which stays in every result until the next refill. Counted in, the calculated combined figures are about ±4.7 % for alkalinity, ±4.4 % for calcium, ±5.8 % for magnesium, ±4.3 % for nitrate and ±2.6 % for phosphate at 0.5 ppm. Phosphate is then above its ±2 % target; how to close that gap is an open decision in the [design review](REVIEW.md).

**Phosphate at low levels.** Near 0.1 ppm the resolution is about 0.02 ppm, not 0.01 ppm. The phosphate signal there is small enough that drift in the 880 nm LED over the 15-minute development time becomes the largest error. Reaching 0.01 ppm would need a reference channel in the photometer, which Wavie does not have. Above about 0.26 ppm the uncertainty is within ±2 %.

Calibration runs at every refill: two supplied seawater standards are drawn through the sample line, using a tap fitted to the sample tube near the tower. Each line runs two calibration tests, so a constant offset in a reagent is removed by calibration. Effects that vary from tank to tank cannot be calibrated out and are included above: strontium in the calcium result, carbonate in the calcium precipitate (corrected using the same set's alkalinity result), and silicate in the phosphate result.

## Possible future tests

More tests may be added later, for example for strontium, potassium, silicate and other major and trace elements. None of them is planned or funded yet. This section records which ones Wavie's hardware could support, so that the hardware does not rule them out by accident.

### How tests would be added

A Wavie has six reagent lines, all used by the current five tests. Other tests would be added in one of two ways:

- **A second Wavie on the CAN bus**, running a different reagent set. It draws its own sample and has its own waste bottle, so the first unit keeps its current tests.
- **Swapping a unit's reagent set** for another one, in place of the current macro-element tests.

Tests come in **fixed reagent sets** defined by ReefMetrics, never assigned line by line. Each set has its own test routines, calibration and quality checks, so its accuracy can be stated and tested as a whole. The current five tests are the core set. Within any set:

- the six lines are shared out between the set's tests (some tests need two lines);
- magnesium depends on calcium from the same set, so the two stay together;
- every test follows the same flush, carry-over and cell-volume rules as the core set.

### What limits the choice of tests

- **Wavelengths.** The standard LED array has green, 615 nm and 880 nm LEDs. The LED driver has 16 outputs and uses 3, so a **variant of the LED array** with extra LEDs could be fitted for a set that needs other wavelengths, with no change to the main board. The light sensor's sensitivity at any new wavelength must be checked.
- **Concentration.** A 10.5 mm photometer reads parts per million. It cannot read the microgram-per-litre levels of most trace elements.
- **Temperature.** The cell has no temperature control, so methods whose rate changes strongly with temperature are not suitable.

### Scope

| Test | Typical method | Wavelength and reagents | Scope |
|---|---|---|---|
| **Nitrite** | Griess colour: the nitrate test without the reduction step | Green; uses the core set's nitrate colour reagent | **In scope now.** Firmware only, on the core set. It would also let nitrate be reported without the small bias that native nitrite adds |
| **Silicate** | Molybdenum blue, with oxalic acid to suppress phosphate | 880 nm; about two lines | **In scope** as part of another reagent set |
| **Potassium** | Turbidity with tetraphenylborate | 880 nm; about one line | **In scope** as part of another reagent set. Turbidity methods are less precise than the colour and titration methods |
| **Ammonia** | Indophenol blue (salicylate method) | Best near 650–700 nm; 615 nm reads it on its shoulder; about two lines, which are hard to keep stable | **Possible.** Better with an LED variant near 660 nm. Reagent stability needs bench work |
| **Boron** | Azomethine-H colour | About 415 nm; about two lines | **Possible with an LED variant** |
| **Iodine** | Catalytic colour methods | About 590 nm or 420 nm, depending on the method | **Not in scope.** These methods can reach reef levels (about 0.06 ppm), but their rate changes strongly with temperature |
| **Strontium** | No selective colour test at reef precision. Strontium is titrated together with calcium, but at about 8 ppm against about 420 ppm calcium it is under 1 % of the titrated amount, smaller than the calcium uncertainty | Laboratory methods (ICP-OES) | **Not in scope** for Wavie's measuring principle |
| **Trace metals** (iron, manganese, zinc, molybdenum, barium, lithium and others) | ICP-OES or ICP-MS in a laboratory | Microgram-per-litre detection | **Not in scope.** Far below what the photometer can detect |

As an illustration only, an extended set could cover silicate, potassium and nitrite on the standard LED array, with boron or ammonia added on an LED variant. No set has been designed.

Elements that Wavie cannot measure, such as strontium and the trace metals, could still be supported in software: for example, by importing results from a laboratory ICP test into the app alongside Wavie's own readings. That is also undecided.

## Waste

All used liquid goes to the waste bottle, never back to the tank. Because the nitrate test uses hydrazine, the waste must be treated before it is poured away. A refill cycle produces just under 3 L of waste, including the cell rinses, so a 5 L waste bottle is recommended, and the firmware treats the bottle as full at 3 L. The design provides a dry treatment sachet (sodium percarbonate, sodium carbonate and a sodium molybdate catalyst), with a half-size sachet for disposing of a part-full bottle. It is added in portions and left overnight with the cap resting loosely, since the treatment releases carbon dioxide. A hydrazine test strip and a pH strip confirm the treatment before disposal: the hydrazine strip must read negative and the pH must be 8.5 to 9.5.

## Safety

- **Hydrazine** (nitrate line L4) is toxic and a suspected carcinogen. It is present only in dilute solution, but the L4 bottle and untreated waste must be handled as hazardous: wear gloves and eye protection, and keep them away from children and pets.
- The calcium titrant is strongly alkaline and corrosive to skin and eyes. The alkalinity and phosphate reagents are dilute acids.
- Safety data sheets will be supplied with the reagents.

## Hardware this depends on

| Requirement | Wavie hardware |
|---|---|
| Three LEDs: green, 615 nm, 880 nm | LED array: green, 615 and 880 nm. From the next LED array the green LED is the OSRAM LT Q99G.01 in wavelength group 5 (535–540 nm dominant, peak about 525–530 nm); V0.2 carries the LT Q39G (see the [design review](REVIEW.md)) |
| A detector with a visible and an infrared channel | TSL2591 (broadband channel for green and 615 nm, infrared channel for 880 nm) |
| Cell of about 10.5 mm path, at most 3.5 mL | Printed cuvette, 10.5 mm square inside |
| Bidirectional, metered pump | NEMA 11 peristaltic pump |
| Eight ports: six reagents, sample, waste | Rotary pinch valve |
| A stirrer | Magnetic stirrer under the cell |
| Common line of at most 0.10 mL, so that a 0.5 mL flush clears it | To be measured on the V0.2 build |
