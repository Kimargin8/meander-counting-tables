# Counting open and closed meanders through seventy crossings

Iaroslav Argunov

This release gives the exact number of ordinary connected open meanders at every crossing count from 0 through 70, together with a fresh calculation of all 35 positive closed orders through 70 crossings. The three even open entries beyond the reference OEIS table are O(66) = 4554354510479423811758232040354, O(68) = 50595928405261063140341525054558 and O(70) = 563648659433863655035309180981482. Odd open entries are identified with the neighbouring known closed counts. The calculation fixes an adjacent lower arc in an auxiliary closed diagram. A bounded-branch trace and a marked tree/bitmap transfer count complementary sectors. The supplement provides 53 sector checks based on reflection, exact integer evidence, source code and instructions for verification.

[Archived preprint](https://doi.org/10.5281/zenodo.24706133) · [Article](https://github.com/Kimargin8/meander-counting-tables/releases/download/ordinary-70-v1.0.0/open-and-closed-through-70.pdf) · [Full table](https://github.com/Kimargin8/meander-counting-tables/releases/download/ordinary-70-v1.0.0/open-and-closed-through-70.tsv) · [Code and numerical evidence](https://github.com/Kimargin8/meander-counting-tables/releases/download/ordinary-70-v1.0.0/open-and-closed-through-70.zip)

Extract the archive and run `python -B verify.py` inside the `meanders` directory with Python 3.11 or later. The quick verification checks the recorded evidence. The two source archives give the instructions for a numerical rerun.

The first table column counts crossings. A closed meander of order n has 2n crossings. A closed entry at 70 crossings is therefore M(35). Both the two banks and the order of the labelled sites are distinguished. The closed values reproduce previously published numbers.

The closed transfer uses [Efthimios Alepis's tree/bitmap method](https://github.com/talepis/meander-tree-bitmap). Independent small-order comparisons use [Vladimir Osipov's first-crossing program](https://github.com/zouxuoz/first-crossing-meanders). Reference counts are [OEIS A005315](https://oeis.org/A005315) and [OEIS A005316](https://oeis.org/A005316).

Iaroslav Argunov's original text and research data are licensed under CC BY 4.0. His source code is licensed under MIT. OEIS input tables and their adaptations retain CC BY-SA 4.0. Third-party programs retain their supplied licenses.
