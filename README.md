# SawNest open cut-planning data

This package contains versioned, inspectable data behind free resources at [SawNest](https://sawnest.com/). It is designed for educators, woodworking writers, developers, and makers who want the numbers without copying marketing prose.

## Included files

- `data/sawnest-benchmarks-v1.json` - four boundary tests for sheet and linear-stock planning.
- `data/sawnest-project-companions-v1.json` - five reproducible project cut-list fixtures and expected solver summaries.
- `data/plywood-equal-rip-width-chart.csv` - equal widths for two through eight strips under four kerf assumptions.
- `data/4x8-plywood-sheet-yield.csv` - repeated-rectangle yield examples for common finished sizes.
- `assets/plywood-equal-rip-width-chart.svg` - a reusable CC BY 4.0 reference chart.
- `assets/sawnest-plywood-rip-width-classroom-worksheet.pdf` - a printable two-page student worksheet and answer key.
- `assets/woodworking-cut-list-template.xlsx` - a native Excel cut-list workbook with filters, validation dropdowns, 40 blank part rows, and automatic totals.

## Excel cut-list template

The versioned workbook is also available from its canonical download page: [Free cutting list template for Excel](https://sawnest.com/templates/woodworking-cut-list-template). Enter finished dimensions in the twelve-column parts table, keep kerf and edge trim separate, and move the completed material group into a sheet or board optimizer.

## Apply the data

- Plan plywood and other sheet goods with the [free cut-list optimizer](https://sawnest.com/cut-list-optimizer).
- Plan boards, trim, and molding with the [linear cut-list optimizer](https://sawnest.com/tools/board-cut-optimizer).
- Check blade-width allowances with the [saw kerf calculator](https://sawnest.com/tools/saw-kerf-calculator).
- Estimate rough-lumber volume and cost with the [board-foot calculator](https://sawnest.com/tools/board-foot-calculator).

## Equal-rip formula

```text
equal width = (measured usable width - edge trim - ((strip count - 1) * kerf)) / strip count
```

The `strip count - 1` model applies when the two outside material edges remain boundaries and the blade passes only between adjacent finished strips. Deliberate cleanup cuts belong in `edge trim`. Measure actual stock and kerf before cutting.

## Verification and interpretation

The canonical methodology is [sawnest.com/methodology](https://sawnest.com/methodology). The [cut-list optimizer comparison](https://sawnest.com/guides/cut-list-optimizer-comparison) explains how to use the same stock, parts, kerf, trim, and grain rules when checking multiple browser tools. Benchmark expectations are fixed regression targets, not proof of global mathematical optimality. `partYieldPercent` is finished part area divided by full purchased stock area; it does not claim every remaining shape is reusable.

Project fixtures intentionally state their construction exclusions. A valid rectangle layout does not certify joinery, shelf stiffness, wall mounting, anti-tip protection, machine setup, or a safe cutting sequence.

## Citation

Preferred attribution:

> SawNest. *SawNest open cut-planning data*, version 1.1.0 (2026). https://sawnest.com/benchmarks

Machine-readable citation metadata is in `CITATION.cff`.

## License

The datasets, chart, worksheet, and Excel template in this package are licensed under [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/). Credit SawNest and link to the relevant canonical resource when practical. No followed link is required as a condition of reuse.

Corrections are welcome. See `CONTRIBUTING.md` for the minimum reproducible information to include.
