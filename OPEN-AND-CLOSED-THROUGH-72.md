# Counting open and closed meanders through seventy-two crossings

**Iaroslav Argunov · Version 1.1.0 · 1 December 2026**

[Archived preprint](https://doi.org/10.5281/zenodo.24728263) · [Article](https://github.com/Kimargin8/meander-counting-tables/releases/download/ordinary-72-v1.1.0/open-and-closed-through-72.pdf) · [Full table](https://github.com/Kimargin8/meander-counting-tables/releases/download/ordinary-72-v1.1.0/open-and-closed-through-72.tsv) · [Code and numerical evidence](https://github.com/Kimargin8/meander-counting-tables/releases/download/ordinary-72-v1.1.0/open-and-closed-through-72.zip)

There are **6,295,638,821,453,061,860,297,698,392,482,626** ordinary connected open meanders with 72 crossings. Identifying a road with its reflection gives **3,147,819,410,726,530,930,922,531,735,508,602** classes. The table extends the previous release by two rows. The odd row at 71 follows from the known closed number of order 36. The even row at 72 comes from a new exact calculation.

The crossing sites are labelled in order and the banks are distinguished. Closed order \(n\) has \(2n\) crossings. The closed column at 72 crossings therefore gives \(M_{36}\). The auxiliary closed index for computing \(O_{72}\) is 37, because closing an open road adds two sites. Counts in the TSV are written as exact decimal integers. When importing into a spreadsheet, set the count columns to text to preserve every digit.

The new note describes the sector partition, the residue registered before the full sum, and the observed resources. The archived version through 70 contains the original full comparison, attribution, programs and previously verified data. [Previous version at Zenodo](https://doi.org/10.5281/zenodo.24706133) · [Version history](https://doi.org/10.5281/zenodo.24706132) · [GitHub repository](https://github.com/Kimargin8/meander-counting-tables)

## Contents of the cumulative archive

| File | Contents |
| --- | --- |
| `paper/open-and-closed-through-72.pdf` | Two-page note on the extension, with all sector totals. |
| `paper/article.tex` and `paper/values.tex` | Typesetting source and exact numbers appearing in the note. |
| `data/open-and-closed-through-72.tsv` | Complete table of ordinary open counts from 0 to 72 and closed orders 1 to 36. |
| `data/results-72.json` | Machine-readable totals, sector sums, reflection count and measured resource use. |
| `data/oeis/` | Two-column tables keyed to the indices of A005316, A077054 and A078592. |
| `evidence/O72-assembly.zip` | Numerical receipts, cuts and an exact integer assembler. |
| `evidence/O72-independent-arithmetic.zip` | A second assembler using box volumes and modular reconstruction, with a known-order replay and small physical checks. |
| `evidence/O72-positional-verification.zip` | Separate first-bridge computation of \(O_{72}\bmod8\), with receipts for 1,111 blocks and tools for rerunning the positional calculation. |
| `previous/open-and-closed-through-70.zip` | Original archived release with its original SHA-256 checksum. |

Extract the outer ZIP and run the following command in its `meanders` directory with Python 3.11 or later. The verification uses the Python standard library.

```text
python -B verify.py
```

The command compares the first 71 rows with the archived table, verifies file checksums, reconstructs the two large totals, checks their reflection arithmetic and replays the independent positional certificates. The two assemblers use the same numerical transition receipts. Repeating the positional transfer from its geometry, including rebuilding its compiled numerical kernel, is documented in the positional archive. The previous release documents the original tree/bitmap method and complete numerical runs through 70.

The transfer builds on [Efthimios Alepis's tree/bitmap enumeration](https://github.com/talepis/meander-tree-bitmap). The previous release also includes small-order controls using [Vladimir Osipov's first-crossing algorithm](https://github.com/zouxuoz/first-crossing-meanders). Reference tables come from [OEIS A005315](https://oeis.org/A005315), [A005316](https://oeis.org/A005316), [A077054](https://oeis.org/A077054) and [A078592](https://oeis.org/A078592).

Original writing and research data by Iaroslav Argunov are licensed under CC BY 4.0, and his verification code is licensed under MIT. The reference b-files and the cumulative tables incorporating OEIS data retain CC BY-SA 4.0 with attribution to OEIS and its contributors. See `NOTICE.md` and the third-party notices in the archived packages.
