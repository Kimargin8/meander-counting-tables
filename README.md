# Meander counting tables and proofs

## Open meanders through 77 crossings and the closed meandric number of order 39

There are **791189223237006680837273982133035696** connected open meanders with 76 crossings and **3321088044983594844981377728200226168** closed meanders of order 39 (78 crossings). The latter is also the open count at 77 crossings. The table identifies the earlier result of Efthimios Alepis used at 75 crossings. An independent traversal modulo 181 checked all nine integer components in the final three sectors.

[Preprint and permanent archive](https://doi.org/10.5281/zenodo.24846193) · [Table](open77-closed39.tsv) · [Verification files](https://github.com/Kimargin8/meander-counting-tables/releases/tag/ordinary-77-v1.3.0) · [File guide](OPEN77-CLOSED39.md)

## Open and closed meanders through 74 crossings

Version 1.2.0 gives **70493493972673893109757133700946888** ordinary connected open meanders on 74 crossings, or **35246746986336946557995705769739347** classes under reflection. The table includes all 75 crossing numbers from 0 through 74. The odd count at 73 follows from the closed enumeration of Efthimios Alepis. A separate first-bridge calculation predicted the new even count modulo eight.

[Article and permanent archive](https://doi.org/10.5281/zenodo.24779654) · [Complete table](open-and-closed-through-74.tsv) · [Verification files](https://github.com/Kimargin8/meander-counting-tables/releases/tag/ordinary-74-v1.2.0) · [File guide](OPEN-AND-CLOSED-THROUGH-74.md)

## Open and closed meanders through 72 crossings

Version 1.1.0 extends the ordinary open table to every crossing count from 0 through 72. There are **6295638821453061860297698392482626** open meanders with 72 crossings, or **3147819410726530930922531735508602** up to reflection. The entry for 71 crossings follows from the known closed number at order 36.

[Article and permanent archive](https://doi.org/10.5281/zenodo.24728263) · [Complete table](open-and-closed-through-72.tsv) · [Verification files](https://github.com/Kimargin8/meander-counting-tables/releases/tag/ordinary-72-v1.1.0) · [Counting conventions and file guide](OPEN-AND-CLOSED-THROUGH-72.md)

## Open and closed meanders through 70 crossings

The open table gives the number of connected roads at each crossing count from 0 to 70. The same release includes a fresh calculation of the 35 known positive closed orders through 70 crossings.

[Article and permanent archive](https://doi.org/10.5281/zenodo.24706133) · [Complete table](open-and-closed-through-70.tsv) · [Verification programs and data](https://github.com/Kimargin8/meander-counting-tables/releases/tag/ordinary-70-v1.0.0) · [Counting conventions and file guide](OPEN-AND-CLOSED-THROUGH-70.md)

## November 2026 collection

**Iaroslav Argunov · Version 1.0.0 · 23 November 2026**

[Complete source, checks and data](meander-counting-tables-v1.0.0.zip) · [File checksums](SHA256SUMS) · [Licensing and sources](NOTICE.md)

## Papers and reproduction packages

| Paper | Verification material | Result |
| --- | --- | --- |
| [An exact census of semi-meander transfer states](layer-census.pdf) · [DOI](https://doi.org/10.5281/zenodo.24457230) | [Source, programs and data](layers.zip) | Exact boundary-state counts and two complete coefficient rows at orders 41 and 42. |
| [Meandric growth from local connectivity at a cut](window-bounds.pdf) · [DOI](https://doi.org/10.5281/zenodo.24457226) | [Source, programs and data](slices.zip) | Finite-window growth certificates and exact one-sided and two-sided acyclic slice counts through 43 and 44 crossings. |
| [Short-interval tests in open meanders](open-profiles.pdf) · [DOI](https://doi.org/10.5281/zenodo.24457227) | [Source, programs and data](profiles.zip) | Extremal placements of three-site tests and the integer lattice of short-arch indicators. |
| [Meandric systems without interval components](intervals.pdf) · [DOI](https://doi.org/10.5281/zenodo.24457228) | [Source, programs and data](intervals.zip) | Enumeration of systems without cluster cycles on a line, with every term through order 38. |

[Six-digon enumeration](six-digons.zip) contains two exact constructions for closed meanders with six digons. [All ten tables and their provenance](tables.zip) gives each table’s indices, counting conventions and prior sources.

## Enumeration tables

Files use two decimal integer columns, index and value. Physical sites are labelled. Ordinary connected open paths, acyclic systems allowing several paths, and semi-meanders with one bank fixed have distinct counting conventions.

| Table | Added terms or range supplied |
| --- | --- |
| [b046726.txt](b046726.txt) | Semi-meanders by component count, at indices 821–903 (orders 41 and 42). |
| [b046721.txt](b046721.txt) | Exactly 2 components, orders 41 and 42. |
| [b046722.txt](b046722.txt) | Exactly 3 components, orders 41 and 42. |
| [b046723.txt](b046723.txt) | Exactly 4 components, orders 41 and 42. |
| [b046724.txt](b046724.txt) | Exactly 5 components, orders 41 and 42. |
| [b046725.txt](b046725.txt) | Exactly 6 components, orders 41 and 42. |
| [b060089.txt](b060089.txt) | One-sided acyclic slices at 41–43 crossings. |
| [b060111.txt](b060111.txt) | Two-sided acyclic slices at 41–44 crossings. |
| [b301940.txt](b301940.txt) | Closed meanders with six digons, orders 36–60. |
| [meandric-systems-without-cluster-cycles.txt](meandric-systems-without-cluster-cycles.txt) | Systems without interval components, complete range 0–38. |

The five fixed-component columns repeat entries within the two new triangle rows. The four underlying existing tables have 115 additional positions altogether. The table headed by the object name has a provisional descriptive filename.

For a complete replay, extract the source archive, open the relevant directory and follow its README. In particular, the slices supplement distinguishes exact counts of acyclic systems from bounds for the growth rate of closed connected meanders. The profile paper states the all-order result for three windows and gives separate finite and eventual results for four windows.
