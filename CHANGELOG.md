# Changelog

## 1.3 (2026-12-20)

- Added canonical Page-1 author ORCID, Keywords, and Version/DOI front matter.
- Refined the abstract, added reference [30] (exact torus run length 590), tightened the Alpöge remark, and neutralized prior-art phrasing.
- Added Pandoc table caption and prose bridges around figures and lists, removed raw LaTeX ragged-right wrappers in Appendix B, standardized the Concluding remarks heading, updated author formatting in [8] and [25], and rebuilt the PDF.
- No theorem, proof, constant, or certificate value changes.

## 1.2.4 (2026-12-06)

- "What the density says" compared the density of sign changes with the first zero's angle over pi and called it "of the lowest frequency alone". The term of the first zero has the largest angle, so the highest frequency among the terms of $c_n$. The sentence now says "of the first zero's term alone"; the numbers are unchanged.
- "Prior art": the words "the lowest frequency" were carried over from the sign changes of $\psi(x)-x$ to $c_n$, where they do not hold. The rate found is now compared with that of the first zero's term, which has the highest frequency.
- The heading of the Version history entry for 1.2.3 gave 2 December 2026; that version was released on 3 December 2026. The date of version 1.2.3 is corrected in the Version history of the paper and in this file's own heading.

## 1.2.3 (2026-12-03)

- Two statements corrected after an outside reading (the Lemma 8 correction, the cross-check correction and the notation wording below come from our own review): the remark in the proof of the comb inequality (Appendix A) no longer says that $P_1$ is irrational (this is not known; the argument does not use it); "The gap" now says which ranges this paper leaves open and that [27] narrows them (592 under RH; 589 under its further hypotheses). The remark on the limits of the method (a late first trough occurs) is true and is not withdrawn; it is reworded and now gives its short proof. Updates: the Lean remark gives both bounds of [27] (runs of at most 593 and 592) and says what the Lean check of 593 in [27] assumes and trusts (592 is not checked in Lean); reference [27] names version 1.3.2 or later (592 first appears in 1.3.0, and the trusted inputs of its Lean check are listed from 1.3.2). No theorem or certificate changes.

- Corrections after a further outside reading: the count of the first 2000 zeros (the lemma on the listed zeros, part (b)) was credited to Turing's method as made explicit by Lehman, Brent and Trudgian; Arb counts in that range by Gram blocks and Rosser's rule, which Brent [11] showed to hold up to the first exception at Gram point 13999525 (with zero counts found by Turing's method), so the credit is made precise and reference [29] (FLINT source) is added; the count and the proof that uses it do not change. The claim of novelty for explicit bounds now says sign runs of the second differences c_n (the coefficients themselves are positive under RH). The description of the densities of Feuerverger and Martin is made exact. Appendix B no longer gives float values that are not archived (0.971817 and 1.01789 are now stated as certified values only; the float values 0.982890 and 0.934976 are in code/crosscheck_comb.json). The Lean remark says integer trough-index vectors. The URL of the Lean mirror (moved) and the Trudgian theorem number (2.2, also in reference [12]) are updated. The docstring of code/zeros.py now describes the count in the same way (a comment only; the code and its output do not change). No theorem, certificate or number in a theorem changes.

- Lemma 8 (lattice identity): the statement derived the closed form with the window length L where the substitution needs beta; the closed form, the identity and the certificate code already used beta.

- Appendix B (Cross-checks, item 1) said that the floating point program computes the supremum of R over u exactly. It computes it in floating point, and the rigorous bound does not come from it: the bound R <= 0.982921 comes from the certificate, which evaluates Z_1 and N in ball arithmetic on a cover of [0,1] by 1024 cells (Appendix A, proof of Theorem A). The floating point program is a check of the numbers, and no proof uses its value.

- The remark on Alpöge's proof of RH now says that, according to [23] and [26], RH is machine-checked in Lean but not yet refereed, so Theorems A and B hold without assuming RH, subject to Alpöge's proof; Theorems C, D and D' still need LI_theta.
- Convention: corrections of reference details, such as page counts, are listed here, as wording; "four statements" counts statements of the paper, not reference data.
- Reference [22] gives the note's length as 4 pages (not 5); references [22], [23] and [26] were accessed again on 1 December 2026.
- Appendix B and the README no longer state a machine, and give the archived run times (about 2 minutes for each comb run); the sentence on re-runs now says what was compared on 1 December 2026. The phrase "exact certificate" now reads "rigorous certificate in ball arithmetic" (the dropped "exactly" is listed above as a correction). No theorem, certificate or number in a theorem changes.
- The Lean build notes `lean/B2.md` and `lean/B3.md` were rewritten after the 1.2.2 release (internal build logs removed) and `lean/COMPARATOR.md` was edited; their figures and references are corrected here against the logs, and `lean/README.md`'s cost figures were corrected. No Lean source, theorem statement or certificate changes.

- The remark on Alpöge's proof now says that a written proof following Alpöge's construction and claiming to be complete, not refereed, was posted on 27 November 2026 (new reference [28], arXiv:2611.38136), which we have not checked; the as-of date is 2 December 2026.

- The abstract names the corrections; a new last section, Version history, gives them and lists the earlier versions.

- The README dates the Lean check from version 1.2.

- Wording: notation is defined where first used (F_0 and F_1 in the proof of Lemma 7, Theta in Section 6, phi_100, F_100, D_100, S(t)), and the angle vector in the proof of Lemma 6 is written vartheta as in Theorem B.

- Code fix: the density certificate script ran only with the fork start method of Python multiprocessing; it now runs under any start method, with identical results.

## 1.2.2 (2026-11-27)

- Author ORCID and affiliation in the citation metadata, and the Zenodo record type set to preprint; no change to the paper.

## 1.2.1 (2026-11-25)

- Use of AI statement updated to the standard wording; no other change.

## 1.2 (2026-11-25)

- Theorem A (windows of 622 and 711) is checked in Lean 4, given the zero intervals and Li's formula as hypotheses. The comparator passed on two kernels.

## 1.1 (2026-11-24)

- Theorem A: under the Riemann hypothesis every run of one sign of the second differences has length at most 621, down from 1572. The proof is computer-assisted and uses only RH and a certified list of zeros. The other results are unchanged.

## 1.0.1 (2026-11-24)

- DOI added. No change to the mathematics.

## 1.0 (2026-11-24)

- First release. Every result is conditional: Theorem A (no run longer than 1572 under RH), Theorem B (runs of at least 312 values of each sign under RH), Theorem C (runs of 392 and 476 under RH and an independence hypothesis), Theorem D (density of sign changes under RH and independence).
