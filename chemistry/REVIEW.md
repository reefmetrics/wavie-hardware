# Reagent chemistry: design review

**Date:** December 2026 (status updated December 2026)
**Reviewed:** the reagent chemistry design of July 2026 (methods summarised in [README.md](README.md); formulations held privately)
**Against:** the V0.2 hardware as published in this repository and the [wiki](https://github.com/reefmetrics/wavie-hardware/wiki)

This review checks the chemistry design against the hardware it has to run on, and lists what must be resolved or measured before the reagents are made. It does not repeat the design's own internal calculations, which were checked when the design was written; it looks for places where the design and the hardware disagree, and for assumptions that have not yet been measured.

## Summary

The methods are sound and well established: EDTA and acid titrations with photometric endpoints, hydrazine reduction with Griess colour for nitrate, and molybdenum blue for phosphate. The design fits Wavie's cell, valve and three-wavelength photometer, and every test stays within the 3.5 mL cell limit.

Five findings need action before the first reagent batch. Two are mismatches with the hardware as built (the green LED wavelength and the bottle size), one is an internal inconsistency (waste volume), and two are assumptions that only bench measurement can settle (common-line volume and pump precision). Separately, the use of hydrazine needs a product-safety and regulatory decision before the reagents are sold.

## Findings

| # | Finding | Severity | Action |
|---|---|---|---|
| 1 | **Green LED wavelength.** The chemistry sets the green LED at 540 nm, near the peak of the nitrate (Griess) dye, and the LED array's silkscreen and part value carry that 540 nm target. The part currently in the BOM, the OSRAM LT Q39G, is 530 nm dominant and 525 nm peak, so it would read the dye on the short side of its peak, with lower sensitivity. The OSRAM part is also marked "not for new design". | High | Select a green LED at or near 540 nm for the next LED array revision, and quantify the sensitivity cost if the 530 nm part were kept. |
| 2 | **Bottle size.** The design is sized for 125 mL bottles (70 sets of tests per refill). The Beta Kit uses 150 mL bottles (US Plastic 66370). At the same 1.71 mL per set, plus the 3.0 mL calibration draw and 2.0 mL dead volume, a 150 mL bottle gives about 84 sets. | Medium | Re-size the refill cycle, the waste bottle and the waste-treatment dose for 150 mL bottles, or fill the 150 mL bottles to 125 mL. Make the firmware's bottle estimate use the chosen figure. |
| 3 | **Waste volume.** The design gives about 1.6 L of waste per refill cycle. That figure does not include the cell rinses (2 × 1.0 mL after each test) that the design itself requires. Counting reagents, samples, priming flushes and rinses, one set of tests sends about 32 mL to waste: about 2.2 L per 70-set cycle, or about 2.7 L per 84-set cycle. | Medium | Recalculate the waste per cycle, choose the waste bottle size, and re-check the treatment sachet. The acid and hydrazine amounts are unchanged by the rinses, but the bottle must hold the full volume with room for the treatment and the gas it releases. |
| 4 | **Common-line volume.** The 0.5 mL priming flush clears carry-over only if the shared line between the valve and the cell holds at most 0.10 mL. That volume has not been measured on the manifold, valve and tubing. Carry-over matters most for alkalinity, whose titrant is the weakest. | Medium | Measure the common-line volume on the V0.2 build. Add a carry-over check to the test plan: run alkalinity directly after phosphate on a standard and compare with a clean run. |
| 5 | **Pump precision.** The accuracy figures assume ±0.05 mL per dispense. The test plan's pump targets (coefficient of variation ≤1 % at 1 mL, ≤3 % at 0.1 mL) are tighter, so the real figures may be better, but neither has been measured on the V0.2 pump. | Medium | Run the pump repeatability test first, then recalculate the expected accuracy from the measured figure. |
| 6 | **Hydrazine in a consumer product.** The nitrate reductant is hydrazine sulfate, which is acutely toxic and a suspected carcinogen. The amount per bottle is small and the design treats the waste before disposal, but the reagent will be shipped to and handled by consumers, and the waste treatment depends on the user following it correctly. | High | Before sale: complete safety data sheets and labelling, confirm shipping classification and state requirements (for example California Proposition 65), and decide whether to evaluate a non-hydrazine reduction route for nitrate. Record the decision. |
| 7 | **Calibration standards.** The design calls for calibration against seawater-matrix standards at every refill (3.0 mL per line). Wavie's eight valve ports are all assigned (six reagents, sample, waste), so standards must be presented through the sample line. | Low | Define the calibration procedure: how the standard is presented on the sample line, the volume needed, and how the firmware guides the user. |
| 8 | **Optical path.** The design uses a 10.6 mm path; the published cuvette is 10.5 mm inside. | Low | No change to the chemistry: calibration absorbs a 1 % path difference. Use 10.5 mm in documentation. |
| 9 | **Time per set of tests.** The nitrate reduction holds for 20 minutes and phosphate develops for 15 minutes, on top of three titrations and the rinses. The full set will take on the order of an hour. | Low | Measure the duration on the V0.2 build and set the default schedule from it. |

## Status of the findings

Updated December 2026. "Resolved on paper" means calculated and written into the private design documents, not measured. No reagent has been made yet.

| # | Status |
|---|---|
| 1 | **Resolved on paper.** No 0603 LED peaks at 540 nm, and the chemistry does not need one: calibration accounts for the LED's exact wavelength. The next LED array uses the OSRAM LT Q99G.01, a current-production part, ordered in wavelength group 5 (535–540 nm dominant, peak about 525–530 nm from the datasheet). That keeps about 93 % of the sensitivity of an ideal 540 nm LED; binning keeps units consistent with each other. Still to check: footprint, driver headroom, and the availability of group 5 reels. The LED is described as "green", not "540 nm" |
| 2 | **Resolved on paper.** The design is now sized for 150 mL bottles: 82 full sets of tests per refill, with the calibration runs and a reserve. Bottles are replaced after 82 sets or 28 days |
| 3 | **Resolved on paper.** Just under 3 L of waste per refill cycle. A 5 L waste bottle is recommended, and the firmware treats the bottle as full at 3 L. The treatment sachet has been re-sized, with a half-size sachet for a part-full bottle |
| 4 | **Bench protocol written; needs the bench.** Measures the common-line volume, the dead volume and the carry-over into alkalinity |
| 5 | **Bench protocol written; needs the bench.** Pump repeatability at each sample volume and at titration step size; the error budgets are then recalculated from the measured figure |
| 6 | **Options compared; the decision is the owner's.** The recommendation is to keep hydrazine for the first bench work, but not to sell it until it passes four checks: complete reduction at 18 and 30 °C, bottle stability, the waste-treatment test, and the regulatory work (a repeated safety review, safety data sheets and labels, a California Proposition 65 assessment, shipping classification). No non-hydrazine route that uses only dissolved reagents fits the hardware as it stands. The best alternative, vanadium(III), needs a heated cell or a hold of many hours |
| 7 | **Resolved on paper.** Two seawater standards are drawn through the sample line using a tap fitted near the tower. Every line runs two calibration tests at each refill, which keeps all six bottles in step |
| 8 | **Resolved.** 10.5 mm is used throughout |
| 9 | **Calculated at about 93 minutes per full set; bench protocol written** |

## Further findings (December 2026)

These were found while resolving findings 1 to 3.

| # | Finding | Severity | Status |
|---|---|---|---|
| 10 | **Nitrate reagent pH.** As first written, the acid carried by the hydrazine salt would have pulled the nitrate reduction reagent well below its working pH. | High | Corrected on paper by adding alkali to the formulation. Bottle stability must now be measured |
| 11 | **Stale phosphate base figures** in one table of the design. | Medium | Corrected |
| 12 | **The hydrazine safety review was written for an earlier formulation.** | High | Approval withdrawn in the documents; the review must be repeated before any batch is made |
| 13 | **Figure mismatches** between the design, the chemical BOM and the manufacturing guide. | Medium | Corrected; the BOM is now generated from one data set |
| 14 | **Flush order.** On the single shared path, a reagent flush made after the sample is in the cell would land in the sample. | High | Resolved on paper by reordering each test, with the same volumes |
| 15 | **Bottle size against in-use life.** 82 sets within 28 days means about three sets a day; at one a day, much of each bottle is discarded. | Low | **Resolved.** The firmware enforces a minimum of three full sets a day (one every 8 hours) while reagents are installed, so 82 sets take about 27 days, inside the 28-day in-use life. More frequent testing is allowed. The 28-day limit still applies if testing is paused. The 28-day stability of each reagent is still to be measured on the bench |
| 16 | **Calibration uncertainty** was not in the error budgets. Counted in, phosphate is about ±2.6 % at 0.5 ppm, above its ±2 % target; the other tests stay within target. | Medium | The owner decides: restate the target, add a second phosphate calibration point, or average the calibration across reagent lots |

A step-by-step first bench protocol, with equipment, pass marks and data sheets, has been written for findings 4, 5 and 9 and for the first alkalinity test.

## Fit with the V0.2 hardware (December 2026)

Each requirement of the chemistry was checked against the published V0.2 hardware: cell volume, valve ports, pump resolution and direction, the three LEDs and the detector channels, mixing, optical path, waste handling, test duration and tank water use. All are met on paper. The hardware changes needed are small: the green LED part on the next LED array (same package family), a tap on the sample line for calibration, and a 5 L waste bottle. No change to the main board, valve, pump, cell or enclosure is needed.

Three hardware properties are still unmeasured: the common-line volume (finding 4), the pump repeatability (finding 5), and how the printed manifold and cell resins hold up in the reagents over 28 days, which needs a soak test. If any of them falls short, the fix is in the chemistry, the firmware or the print material, not a redesign.

## What has not been tested

The design has been checked by calculation only. No reagent has been made, and no test has been run on Wavie hardware. The only measured figure the design uses from the hardware is the pump calibration on a prototype (about 2,325 steps per mL). The first bench work for the chemistry should be, in order:

1. Pump repeatability and common-line volume on the V0.2 build (findings 4 and 5).
2. Photometer noise and drift at each LED (test plan section 4), which sets the phosphate low-end figure.
3. One reagent line at a time against reference seawater standards at low, typical and high values (test plan section 5), starting with alkalinity.

## Conclusion

The chemistry can proceed to the bench once findings 1 to 3 are resolved on paper. Findings 4, 5 and 9 are settled by the first V0.2 bench tests. Finding 6 is a product decision that should be made before the reagents are offered for sale.
