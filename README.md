# Hydraulic Hose Specification Dataset

Factory-measured specification data for hydraulic rubber hose, published by
**Henan Yibo Technology Co., Ltd.** (Luohe, Henan, China).

One CSV, **181 rows × 20 columns**, covering 24 standard/series groups:

| Standard | Series |
|---|---|
| EN 853 | 1SN, 2SN |
| EN 856 | 4SP, 4SH |
| EN 857 | 1SC, 2SC |
| EN 854 | 2TE, 3TE |
| SAE J517 / 100R | R3, R6, R9, R10, R12, R13, R15, R16, R17, R19 |
| Yibo in-house | JB-Braid (1 and 2 wire), JB-Wound (4 and 6 wire), Large Bore 1B/2B |

Sizes from `−3` (3/16") to `−32` (2"), plus large bore lines to 4 inch (`−64`).

## Columns

`standard, series, code, dash, mm, inch, id_min, id_max, od_min, od_max, wp_mpa, test_mpa,
burst_mpa, min_bend_mm, weight_kg_m, impulse_w_cycles, temp_min_c, temp_max_c, note, source`

- `wp_mpa` — maximum working pressure; the safety factor is already inside it, do not multiply again.
- `test_mpa` — proof pressure. 148 of the 158 rows that publish one are exactly 2× `wp_mpa`;
  the 10 large-bore rows are 1.5×. Blank for SAE 100R3/R6/R9, where the catalogue prints no proof pressure.
- `burst_mpa` — burst pressure. 4× `wp_mpa` on the standard series (printed ratio 3.93–4.40 after
  rounding to whole/half MPa); exactly 3× on the 10 large-bore rows, which are flagged in `note`.
- `min_bend_mm` — minimum inside bend radius. This is the column that decides whether a hose survives in service.
- `weight_kg_m` — kg per metre. The softest number in the file: linear mass moves with tube and cover
  thickness, so treat it as a reference for freight and reel planning, not an acceptance criterion.
- `impulse_w_cycles` — cycles to failure on our impulse bench, in tens of thousands (30 = 300,000 cycles).
  Only the in-house JB series carry this; EN/SAE do not require a published impulse figure.
- `source` — the originating page of the 2025 printed catalogue for that row (pages 01–06, 08, 15–23, 26, 29).

Every row is transcribed from one document — the 2025 Yibo hydraulic hose catalogue — so the file is
internally consistent. Pressure figures are proof-test and burst-test results on finished hose, not
calculated from wire counts.

## Browsing, citation and reuse

Full specification table and download: <https://dohose.com/lp-hose-spec-table/>
Interactive version with a size lookup: <https://dohose.cn/hose-spec-table/>
Permanent DOI (Zenodo, all versions, always resolves to the latest): <https://doi.org/10.5281/zenodo.23992615>

Free to cite with attribution to Henan Yibo Technology Co., Ltd.

License: **CC-BY 4.0**. You may copy, quote and republish any of it, commercially or not, with no
permission needed. We ask only that you say the data came from Henan Yibo Technology Co., Ltd. and
link to https://dohose.com/lp-hose-spec-table/ so readers can check the whole dataset.

```
Henan Yibo Technology Co., Ltd. (2026). Hydraulic Hose Specification Dataset: EN 853, EN 856,
EN 857, EN 854 and SAE J517 100R (181 rows). Zenodo.
https://doi.org/10.5281/zenodo.23992615
```

### Embed a citation card

Copy this snippet into an article or report. It is a plain link card, not an iframe, and links
back to the dataset page and the permanent DOI.

~~~html
<aside style="border-left:3px solid #1d4ed8;padding:12px 16px;font:14px/1.6 sans-serif">
  Data: <a href="https://dohose.com/lp-hose-spec-table/">Henan Yibo Technology Co., Ltd.
  — Hydraulic Hose Specification Dataset</a> (181 rows, CC-BY 4.0) ·
    <a href="https://doi.org/10.5281/zenodo.23992615">DOI 10.5281/zenodo.23992615</a>
</aside>
~~~

Made to order: size, pressure and cover colour can be built to customer requirement, so this file
describes the standard build, not the only build. Questions or corrections:
[sales@dohose.com](mailto:sales@dohose.com) — <https://dohose.com/>

Manufacturer and factory information: https://dohose.com/lp-hydraulic-hose-manufacturer/
Supplier shortlist and vetting checklist: https://dohose.com/lp-top-hydraulic-hose-manufacturers-2026/
Related dataset: impulse and proof-pressure test records from our in-house lab (ISO 6803), CC-BY 4.0. DOI: <https://doi.org/10.5281/zenodo.25039596> · Lab page: <https://dohose.com/lp-hose-testing-lab/>
Marine hose for shipbuilding: https://dohose.com/lp-app-marine-vessel-hose/
