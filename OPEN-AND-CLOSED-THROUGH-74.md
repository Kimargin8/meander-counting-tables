# Counting open and closed meanders through seventy-four crossings

**Iaroslav Argunov · Version 1.2.0**

[Cite this version on Zenodo](https://doi.org/10.5281/zenodo.24779654) · [GitHub release](https://github.com/Kimargin8/meander-counting-tables/releases/tag/ordinary-74-v1.2.0)

There are **70493493972673893109757133700946888** ordinary connected open meanders on 74 ordered crossings, or **35246746986336946557995705769739347** classes under reflection. The adjacent entry at 73 crossings is **26370652969449510879209096913242792**. It follows from the identity \(O_{73}=M_{37}\) and the closed enumeration by Efthimios Alepis. The calculation at 74 uses an auxiliary pair of matchings of order 38. Its unmarked total reproduces Alepis's \(M_{38}\). The closed column of the 74-crossing table records \(M_{37}\), the count on 74 sites.

| File or directory | Contents |
| --- | --- |
| paper/ | Two-page note with the sector totals, references, and complete LaTeX source. |
| data/open-and-closed-through-74.tsv | All 75 rows. The first 73 agree with the archived version through 72. Import the count columns as text to preserve every digit. |
| data/oeis/ | Three b-files using the indices of A005316, A077054 and A078592. |
| data/results-74.json | Ordinary, closed and reflection-orbit totals, the six sector contributions, and sampled resource measurements. |
| evidence/O74-audit.zip | Exact numerical receipts and the independent integer assembly. |
| first-bridge/ | A separate positional computation of the residue modulo eight, including C++ sources and numerical inputs for all 18 positions. |
| source/ | Source-based replay of the cumulative bounded trace and the 520 numerical regions. The Linux build reuses the kernels in the archived release through 70. |
| previous/ | Byte-identical archive of version 1.1.0 through 72, which itself includes version 1.0.0 through 70. |

Extract the outer archive, enter its **meanders** directory and run **python -B verify.py** with Python 3.11 or later. The default check uses the standard library. It reconstructs the sector sums from the saved numerical inputs, checks each table and recomputes the congruence from the positional receipts. Instructions for repeating the numerical kernels are in the **source** and **first-bridge** directories. The full trace and native region runs require substantially greater resources than the arithmetic checks.

The two banks are distinguished and sites are labelled in order. The primary count distinguishes a road from its reflection when their labelled drawings differ. The A078592 column identifies these reflected drawings. The fixed count also follows from Legendre's formula for even shape counts. [Legendre, Proposition 6.1](https://ajc.maths.uq.edu.au/pdf/58/ajc_v58_p275.pdf)

The marked transfer builds on Efthimios Alepis's tree/bitmap enumeration. Previous small-order controls include Vladimir Osipov's first-crossing implementation. Licensing and source acknowledgments are in **NOTICE.md**. [Alepis's source and closed counts](https://github.com/talepis/meander-tree-bitmap) · [Osipov's first-crossing implementation](https://github.com/zouxuoz/first-crossing-meanders) · [Archived release through 72](https://doi.org/10.5281/zenodo.24728263) · [Version history](https://doi.org/10.5281/zenodo.24706132)
