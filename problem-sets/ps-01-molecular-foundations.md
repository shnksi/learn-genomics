# Problem set 01 — Molecular foundations

Covers [Ch 02–08](../part-01-molecular-foundations/02-dna-structure.md).

**Think through each problem conceptually before opening the solution.** You don't need to grind tedious hand-arithmetic that a script would do — focus on setting up the right biological reasoning, spotting common data traps, and building intuition.

★ marks problems worth revisiting.

---

## 1. Strands and direction

You are given the DNA sequence `5'-ATGCGTACGGATTAGCC-3'`.

**(a)** Write its complementary strand with `5′` and `3′` ends labelled.
**(b)** Write the **reverse complement** in standard `5′→3′` order.
**(c)** A colleague emails you this sequence with no strand annotation and asks which strand of the chromosome it came from. What do you tell them?

<details><summary>Solution</summary>

**(a)** Pair A↔T and C↔G in the opposite (antiparallel) direction:

```
5'- A T G C G T A C G G A T T A G C C -3'
3'- T A C G C A T G C C T A A T C G G -5'
```

**(b)** Flip it so it reads `5′→3′`: **`5'-GGCTAATCCGTACGCAT-3'`** (check: reverse-complementing twice always returns the original).

**(c)** Nobody can tell without the reference genome build, coordinate, and strand label. A double helix has two strands, and either can be printed `5′→3′` — which is why annotation files (GFF/BED) always carry an explicit strand column ([Ch 41](../part-09-genomics/41-data-formats.md)).

</details>

---

## 2. Melting, stacking, and GC bias

Two 60-bp DNA duplexes have different base compositions: Duplex **A** is 30% GC, Duplex **B** is 70% GC. Meanwhile, Duplex **C** has the exact same counts of A, C, G, and T as Duplex **B**, just scrambled in a different order.

**(a)** Between **A** and **B**, which melts at a higher temperature — and why is "G–C has three hydrogen bonds" only half the story?
**(b)** Why can **B** and **C** melt several degrees apart even though they have identical base counts?
**(c)** What practical problem do very GC-rich regions (like many human promoters) cause in PCR and short-read sequencing?

<details><summary>Solution</summary>

**(a)** **Duplex B (70% GC)** melts higher. While G–C pairs do have three hydrogen bonds vs. two for A–T, pulling strands apart in water simply replaces base-to-base H-bonds with H-bonds to water. Most duplex stability comes from **base stacking** (face-to-face packing of adjacent flat bases), and G/C stack more tightly than A/T. Pairing gives specificity; stacking gives stability ([Ch 02](../part-01-molecular-foundations/02-dna-structure.md)).

**(b)** Because stacking happens between **adjacent base pairs**, changing the letter order changes the neighbouring stacks — which is why primer-design libraries use nearest-neighbour models instead of simple GC%.

**(c)** Very GC-rich DNA resists unwinding cleanly and easily folds into local hairpins or G-quadruplexes, causing amplification bias and **coverage dropouts** right over important gene promoters ([Ch 40](../part-09-genomics/40-sequencing-technologies.md)).

</details>

---

## 3. Parallel replication origins ★

Human cells copy ~6.2 billion base pairs during an ~8-hour S phase, even though individual replication forks move only ~1.5–2 kb per minute.

**(a)** Conceptually, why is starting at one end of each chromosome impossible, and how do cells solve it?
**(b)** Human cells license 10–20× more origins than they actually fire in a normal cell cycle. Why keep all those "dormant" spare origins around?
**(c)** Why can you write a quick script to locate *E. coli*'s replication origin from sequence alone, but **not** human replication origins?

<details><summary>Solution</summary>

**(a)** Copying chromosome 1 (~249 Mb) from a single origin would take nearly **two months** instead of hours. Cells solve this with **massive parallelism**, firing **30,000–50,000 origins** simultaneously, each sending two forks outward in opposite directions.

**(b)** **Backup resilience.** Forks routinely stall at DNA damage, tight repeats, or transcription collisions. Having dormant origins parked nearby lets a neighbouring origin wake up and rescue an unreplicated gap so S phase still finishes safely.

**(c)** *E. coli* uses a single sequence-defined origin (`oriC`), whereas **human origins have no consensus DNA motif** — they are picked probabilistically by open chromatin context and local structure ([Ch 04](../part-01-molecular-foundations/04-dna-replication.md)).

</details>

---

## 4. Leading vs. lagging strands

A colleague says: *"Because the two DNA strands run in opposite directions, the leading strand is built `5′→3′` and the lagging strand is built `3′→5′`."*

**(a)** Correct that misconception clearly.
**(b)** Why must every Okazaki fragment start with a short RNA primer, and why is it helpful that the starter is RNA rather than DNA?

<details><summary>Solution</summary>

**(a)** **No DNA polymerase ever builds `3′→5′`.** Both strands are built strictly `5′→3′`. At a moving fork, the leading strand grows continuously toward the fork, while the lagging strand grows *away* from the fork in short `5′→3′` **Okazaki fragments** (~150 bp in humans) that are stitched together by ligase.

**(b)** DNA polymerases can only extend an existing `3′` end; **primase** (an RNA polymerase) starts from scratch by laying a short RNA primer. Making the sloppy first ~10 bases out of RNA marks them as "temporary foreign material" so cleanup enzymes reliably cut them out and replace them with proofread DNA.

</details>

---

## 5. Fidelity as stacked filters ★

DNA replication achieves ~1 mistake in $10^{10}$ bases per copy by running three imperfect steps in series: base selection (~1 in $10^5$), proofreading (~100× better → ~$10^{-7}$), and mismatch repair (~1,000× better → ~$10^{-10}$).

**(a)** A tumour loses mismatch repair (MMR). Roughly how much worse does its copying error rate get, and what genomic signature shows up?
**(b)** ★ The human germline mutation rate is ~$1.2 \times 10^{-8}$ per base **per generation** — about 100× higher than the ~$10^{-10}$ per-copy figure above. Why is that *not* a contradiction?

<details><summary>Solution</summary>

**(a)** Losing MMR removes an entire **~1,000× filter**, creating a **hypermutator** tumour (seen in Lynch syndrome). Its hallmark is **microsatellite instability (MSI)** — polymerase slippage errors at short tandem repeats go uncorrected, creating an important clinical biomarker predicting response to cancer immunotherapy ([Ch 56](../part-11-human-and-statistical-genomics/56-cancer-genomics.md)).

**(b)** **Different denominators!** $10^{-10}$ is per **single cell division**; $1.2 \times 10^{-8}$ is per **human generation**, which stacks dozens to hundreds of germline cell divisions on top of one another *plus* spontaneous chemical DNA damage that happens between divisions ([Ch 01 §5](../part-00-orientation/01-chemistry-and-cell-primer.md), [Ch 16](../part-03-genome-instability/16-mutation.md)).

</details>

---

## 6. Transcription and strand conventions

A human gene is annotated on the **reverse (`−`) strand**. The forward (`+`) reference sequence across the start of its coding region reads:

```
5'-GGCATCGATTACGCAT-3'   (forward reference strand, GRCh38)
```

**(a)** Which strand does RNA polymerase physically read as its template?
**(b)** Write the `5′→3′` mRNA sequence produced from this stretch.
**(c)** Why does forgetting the strand field in a GFF/VCF file break variant-effect predictions?

<details><summary>Solution</summary>

**(a)** Because the gene is on the `−` strand, the `−` strand is the **coding strand** (matching the mRNA), so the **`+` reference strand shown here is the template** read by RNA polymerase.

**(b)** Take the **reverse complement** of `5'-GGCATCGATTACGCAT-3'` → `5'-ATGCGTAATCGATGCC-3'`, and replace `T` with `U`:
**`5'-AUGCGUAAUCGAUGCC-3'`** (notice it starts cleanly with an `AUG` start codon!).

**(c)** For a `−`-strand gene, transcription runs right-to-left on the opposite bases. Ignoring the strand column feeds the wrong letters and wrong reading direction into codon translation and motif models ([Ch 05](../part-01-molecular-foundations/05-transcription.md)).

</details>

---

## 7. Reading frames

Given the short mRNA: `5'-AAAUGCCCGGGUAAUGCUAA-3'`

**(a)** Translate all three forward reading frames until a stop codon (referring to the codon table in [Ch 07](../part-01-molecular-foundations/07-genetic-code-and-translation.md)).
**(b)** Which frame contains a clean start-to-stop open reading frame, and what peptide does it produce?

<details><summary>Solution</summary>

**(a)**
```
frame 1:  AAA UGC CCG GGU AAU GCU AA  → Lys-Cys-Pro-Gly-Asn-Ala ...
frame 2:  AAU GCC CGG GUA AUG CUA A   → Asn-Ala-Arg-Val-Met-Leu ...
frame 3:  AUG CCC GGG UAA UGC UAA     → Met-Pro-Gly-STOP
```

**(b)** **Frame 3** starts at `AUG` and stops cleanly at `UAA`, producing **Met–Pro–Gly**. (Note also the second `AUG` after the stop — showing why real eukaryotic gene finding needs splice signals and sequence context, not just hunting for `AUG`s; [Ch 44](../part-09-genomics/44-annotation.md).)

</details>

---

## 8. Mutation consequences

Start with a wild-type coding sequence:

```
pos:   1 2 3   4 5 6   7 8 9   10 11 12   13 14 15   16 17 18   19 20 21
       A U G   G C A   U U U   C  G  A    G  G  U    U  C  A    U  A  A
       Met     Ala     Phe     Arg        Gly        Ser        STOP
```

Classify each mutation and give its practical caveat:
**(a)** Base 6: `A → G` (`GCA → GCG`)
**(b)** Base 7: `U → A` (`UUU → AUU`)
**(c)** Base 10: `C → U` (`CGA → UGA`)
**(d)** Delete base 8 (`U`)

<details><summary>Solution</summary>

**(a)** `GCA → GCG` (both Ala): **Synonymous.** Often harmless, *but never assume automatically silent* — near an exon boundary it can destroy a splicing enhancer and cause whole-exon skipping ([Ch 06](../part-01-molecular-foundations/06-rna-processing.md)).

**(b)** `UUU → AUU` (Phe → Ile): **Missense** (chemically conservative — both hydrophobic — though severity still depends on 3D location in the protein).

**(c)** `CGA → UGA` (Arg → STOP): **Nonsense.** In a multi-exon gene, if this stop sits >50–55 nt before the last exon junction, **NMD** destroys the mRNA (no protein); if it sits in the final exon, a truncated protein is made ([Ch 06](../part-01-molecular-foundations/06-rna-processing.md)).

**(d)** Deleting 1 base (not a multiple of 3): **Frameshift** (`AUG GCA UUC GAG GUU CAU AA…`). Every codon downstream is scrambled and typically hits an accidental stop within ~21 codons, usually causing complete loss of function.

</details>

---

## 9. Splicing and hidden disease mutations ★

In a human 3-exon gene, a mutation breaks the `GU` 5′ splice donor at the start of Intron 2 (just after Exon 2).

**(a)** What is the most likely outcome in a human cell — **intron retention** or **exon skipping** — and why?
**(b)** Why do standard coding-only variant pipelines miss a huge fraction of splicing diseases?

<details><summary>Solution</summary>

**(a)** **Exon 2 skipping** (Exon 1 joins straight to Exon 3). Because human exons are tiny (~120 bp) inside huge introns (~5 kb), the spliceosome recognises **across the exon** (**exon definition**). Breaking Exon 2's donor destroys half its recognition pair so Exon 2 gets skipped (intron retention is what happens in yeast, where introns are short).

**(b)** Coding-only pipelines only flag protein-changing exon edits and canonical `GU`/`AG` borders, throwing away **synonymous variants** that destroy exonic enhancers (like *SMN2* in SMA) and **deep-intronic variants** that activate fake pseudoexons (like *CEP290*). Catching them requires splicing ML predictors (like **SpliceAI**) or RNA-seq ([Ch 06](../part-01-molecular-foundations/06-rna-processing.md)).

</details>

---

## 10. Packaging, repeats, and protein mechanism ★

Three rapid Bio-ML diagnostic checks tying together Chapters 03 and 08:

**(a)** Why is DNA packaging NOT really a "the nucleus is too small by volume" problem — and what does ATAC-seq actually measure?
**(b)** In short-read human genome sequencing, why do *Alu* repeats create `MAPQ = 0` reads while centromeric tandem satellites broke the human reference genome until long reads arrived?
**(c)** You run AlphaFold on a patient's missense mutation in a multi-subunit protein and get back a high-confidence wild-type fold. Separately, you notice whole-gene deletions of this gene are harmless in healthy people, yet missense variants cause severe disease. What do both facts tell you?

<details><summary>Solution</summary>

**(a)** DNA takes up only ~6% of nuclear volume; packaging exists to keep 2 metres of polymer **organized, untangled, and locally accessible** via nucleosomes, loop extrusion, and compartments. **ATAC-seq** measures the tiny ~1–3% of DNA that is **nucleosome-free and physically open** (active promoters and enhancers).

**(b)** *Alu* is an **interspersed repeat** (>1 million near-identical ~300 bp copies scattered everywhere), so a 150 bp read aligns equally well to thousands of spots (`MAPQ = 0`). Centromeric satellites are megabase **tandem repeats** longer than any short read, so assembly graphs cannot tell how many copies belong there ([Ch 03](../part-01-molecular-foundations/03-genomes-chromosomes-chromatin.md)).

**(c)** First, **AlphaFold cannot rule out a harmful missense variant** — it predicts native family folds and routinely snaps broken mutants back onto wild type (use it only for 3D location context!). Second, because deleting the whole gene is harmless while missense variants cause severe disease in a multi-subunit complex, the mechanism is almost certainly **dominant-negative poisoning** (or gain of function), *not* loss of function ([Ch 08](../part-01-molecular-foundations/08-proteins-and-gene-function.md)).

</details>

---

## Where you went wrong

| Error pattern | What to re-read |
|---|---|
| Lost track of `5′→3′` or reverse complement | [Ch 02](../part-01-molecular-foundations/02-dna-structure.md), Problem 1 |
| Confused template with coding strand | [Ch 05](../part-01-molecular-foundations/05-transcription.md), Problem 6 |
| Treated synonymous as automatically harmless | [Ch 06](../part-01-molecular-foundations/06-rna-processing.md) & [Ch 07](../part-01-molecular-foundations/07-genetic-code-and-translation.md), Problems 8–9 |
| Forgot frameshift scrambles everything downstream | [Ch 07](../part-01-molecular-foundations/07-genetic-code-and-translation.md), Problem 8 |
| Assumed AlphaFold scores missense pathogenicity or LoF is always the mechanism | [Ch 08](../part-01-molecular-foundations/08-proteins-and-gene-function.md), Problem 10 |
