# Open meanders through 77 crossings and the closed meandric number of order 39

Iaroslav Argunov · 4 December 2026 · Version 1.3.0

| Quantity | Exact value |
|---|---:|
| Open meanders with 75 crossings, from the published closed count of order 38 | 295598081822804246724487760690994952 |
| Open meanders with 76 crossings | **791189223237006680837273982133035696** |
| Closed meanders with 78 crossings, also open meanders with 77 crossings | **3321088044983594844981377728200226168** |

A meander is a connected road crossing a straight river. Crossing sites are ordered and the banks are distinguished. Open counts distinguish reflected drawings when they differ in that ordering. A separate table gives the even open counts up to reflection. At 76 crossings there are **395594611618503340426606977256192437** reflection classes.

The two independently determined totals extend the even open table in version 1.2.0 and the closed table published by Efthimios Alepis. The identity `O(2n−1) = M(n)` gives the adjacent odd open entries. The complete table has one row per crossing count; row 78 supplies the closed count only. Blank cells denote unavailable or inapplicable entries. When importing the TSV into a spreadsheet, select **text** for the count columns to preserve all digits. [Previous data and numerical code through 74](https://doi.org/10.5281/zenodo.24779654) · [Alepis's closed table through order 38](https://github.com/talepis/meander-tree-bitmap/blob/c6904a0e2970ce46c70fc79c1378c575d3336431/oeis/b005315.txt)

### Check the calculation

Download and unpack **open77-closed39.zip**. In its **meanders** directory run:

```text
python -I -B verify.py
```

Python 3.10 or later and its standard library suffice. The checker reconstructs the two totals from primary modular measurements and combinatorial bounds, sums the independent contributions modulo 181 for three sectors, checks the orbit counts, and generates small meanders directly. The archive supplies inputs for an arithmetic replay. A fresh order-39 enumeration of the underlying transfer states would require the full production implementation and much greater resources.

| Contents | Purpose |
|---|---|
| `paper/open77-closed39.pdf`, LaTeX sources | Definitions, normalization, recorded measurements and sector sums |
| `data/open77-closed39.tsv` | Open counts at indices 0–77, closed counts at orders 1–39 |
| `data/oeis/` | Four read-ready b-files, including the conventional closed value at index 0 |
| `evidence/primary/` | Stored residues, interval and capacity inputs, ambiguity witnesses, and integer reconstruction |
| `evidence/results.json`, `evidence/mod181-parts.json` | Exact sector totals, symmetry corrections and modular summands from the reverse traversal |
| `verify.py`, `evidence/sector_checks.py` | Arithmetic, tabular, integrity and small-enumeration checks |

Most of the order-39 run separates the lower matching by the largest branch of its dual tree. Earlier exact work gives the complement of three sectors. For those sectors, a second traversal evaluated nine weights modulo 181, held out of the integer reconstruction. The concluding stage including verification took **14 h 59 min 53 s** on a Core i9-13980HX laptop with 64 GB installed. The timing starts with the previously computed sectors available.

The numerical work builds on Efthimios Alepis's tree/bitmap algorithm. Earlier releases also document tests against Vladimir Osipov's first-crossing implementation. Earlier data and source material remain available under their original notices. See **NOTICE.md** for attribution and licences.

[Version DOI](https://doi.org/10.5281/zenodo.24846193) · [GitHub release](https://github.com/Kimargin8/meander-counting-tables/releases/tag/ordinary-77-v1.3.0) · [All versions](https://doi.org/10.5281/zenodo.24706132)
