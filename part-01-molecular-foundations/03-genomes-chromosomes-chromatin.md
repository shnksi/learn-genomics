# 03 — Genomes, chromosomes and chromatin

> **Before this:** [Ch 01](../part-00-orientation/01-chemistry-and-cell-primer.md) · [Ch 02](02-dna-structure.md) · **Time:** ~20 min

## What you'll be able to do

- Explain why DNA packaging is about **staying organized, untangled, and locally readable** — not squeezing too much bulk into a small box
- Describe how **nucleosomes** wrap DNA and why their flexible tails and open gaps are central to epigenetics and assays like ATAC-seq
- Distinguish active, open **euchromatin** from compact, silent **heterochromatin** (constitutive vs. facultative)
- Name the three functional pieces every chromosome needs (**origins, centromere, telomeres**), read a basic karyotype, and explain why **genome build (`GRCh38` vs `GRCh37`)** is mandatory when sharing coordinates
- Summarise what the human genome actually consists of — and refute both "98% junk" and "100% functional"
- Distinguish **tandem** vs. **interspersed repeats**, and explain how each breaks short-read bioinformatics tools
- Explain **mitochondrial inheritance**, **heteroplasmy**, and the **C-value paradox** (why genome size doesn't track complexity)

## The core idea

A chromosome has to solve three conflicting engineering constraints at once:

1. **Stay organized:** Pack ~2 metres of DNA into a 6-micrometre nucleus without turning into an unmanageable tangle.
2. **Stay readable:** Let enzymes open and read specific genes in seconds, then pack them back up.
3. **Divide cleanly:** Compact into tidy, pullable packages so each daughter cell gets exactly one copy of every chromosome.

Because tightly packed DNA is physically unreadable, **packaging doubles as a control layer** — metadata layered on top of the raw DNA sequence that tells the cell which regions are open for business and which are locked away.

---

## 1. The packaging problem, quantified

Every human cell holds ~6.2 billion base pairs (~2.1 metres of stretched-out DNA) inside a nucleus ~6 micrometres wide. Surprisingly, **raw volume is not the bottleneck** — treated as a solid thread, all that DNA fills only ~6% of the nucleus.

![Compaction of ~2 metres of human nuclear DNA into a ~10 µm nucleus — from naked 2 nm B-DNA and 147 bp nucleosomes to irregular chromatin fibres, cohesin-extruded TAD loops, euchromatin/heterochromatin compartments, and mitotic chromosomes — alongside the compositional breakdown of the human genome.](../figures/fig-03-chromatin-hierarchy.svg)

The real problem is **polymer sprawl and tangling**: left to drift freely in water, a single chromosome would spread into a fuzzy tangle fifteen times wider than the nucleus. Packaging fights entropy and knotting, holding chromosomes in tidy, reachable layouts during normal life and compacting them ~8,500-fold into sturdy rods when it's time to divide.

<details class="under-the-hood"><summary>Under the hood: cylinder volume and polymer sprawl math</summary>

- **Volume check:** DNA as a 2 nm cylinder has volume $\pi (1\text{ nm})^2 \times 2.1\text{ m} \approx 6.6 \times 10^{-18}\text{ m}^3$, vs. a spherical nucleus of radius 3 μm at $(4/3)\pi(3\text{ }\mu\text{m})^3 \approx 1.1 \times 10^{-16}\text{ m}^3$ → only **~6%**.
- **Polymer sprawl:** With Kuhn length $b = 100\text{ nm}$ (twice DNA's 50 nm persistence length), chromosome 1 alone (249 Mb ≈ 85 mm contour, $N \approx 8.5 \times 10^5$ segments) has an ideal random-walk span of $R \approx b\sqrt{N} \approx 92\text{ }\mu\text{m}$ — ~15 nuclear diameters!

</details>

## 2. The nucleosome

The fundamental unit of DNA packaging is the **nucleosome**: about **147 base pairs** of DNA wrapped around a tiny spool made of eight **histone** proteins, separated by short stretches of unwrapped "linker" DNA (~20–80 bp). A human cell has roughly **30 million** of these spools.

![Three-dimensional structure of the eukaryotic nucleosome core particle: ~147 bp of double-stranded DNA wrapped 1.65 left-handed turns around the eight-subunit histone octamer (pairs of H2A, H2B, H3, and H4) with flexible N-terminal histone tails protruding outward carrying epigenetic modifications.](../figures/art-03-nucleosome-octamer.png)

Three conceptual takeaways drive almost everything downstream:

- **Histones grip the backbone, not the letters.** Because histones are strongly positively charged and attract DNA's negatively charged backbone, *any* sequence can be packaged uniformly.
- **Wrapped DNA is hidden from readers.** Roughly three-quarters of the genome sits wrapped on spools at any moment. Finding the tiny fraction of **nucleosome-free, open DNA** at active genes and switches is exactly what **ATAC-seq** measures ([Ch 49](../part-10-functional-genomics/49-epigenome-profiling.md)).
- **Histone tails act as writable tags.** Flexible protein tails poke out from each spool. Cells attach chemical marks (like acetyl or methyl groups) to these tails to signal "open and read this" or "lock this down" ([Ch 23](../part-04-gene-regulation/23-chromatin-and-epigenetics.md)).

<details class="under-the-hood"><summary>Under the hood: histone octamer details, H1, and sequence preferences</summary>

- **Core octamer:** Two copies each of histones **H2A, H2B, H3, and H4**, wrapping 147 bp in ~1.65 left-handed turns (~6–7× compaction). A separate linker histone **H1** clamps the entry/exit (~166 bp total).
- **Extreme conservation:** Histone H4 (102 amino acids) differs at only 2 positions between a pea and a cow — nearly every surface is functionally constrained.
- **Soft sequence bias:** Easily bendable AA/TT/TA dinucleotides repeating every ~10 bp subtly favour wrapping, though in live cells ATP-driven remodellers and competing DNA-binding proteins largely override sequence preferences.
- **Scale:** $6.2 \times 10^9\text{ bp} / 200\text{ bp repeat} \approx 3.1 \times 10^7$ nucleosomes ($\approx 2.5 \times 10^8$ core histone molecules) duplicated every S phase.

</details>

## 3. Above the nucleosome: the fibre that isn't there

Many older textbooks draw a neat staircase of coils (10 nm beads → 30 nm coil → 300 nm loops → chromosome). Modern imaging inside living nuclei showed that **the neat 30 nm coil doesn't actually exist in live cells** — it was mostly a test-tube artefact.

Instead, live chromatin looks like an irregular, flexible chain organized at large scale by two simple physical mechanisms ([Ch 50](../part-10-functional-genomics/50-3d-genome.md)):

- **Loop extrusion:** Ring-shaped motor proteins (**cohesin**) grab DNA and reel it into loops until they hit oriented stop-signs (**CTCF** proteins), creating local neighbourhoods called **TADs** (topologically associating domains). During cell division, a related motor (**condensin**) builds nested loop arrays that pack the whole chromosome into a compact rod.
- **Self-sorting compartments:** Active, open regions naturally cluster with other active regions (**A compartment**), and inactive, compact regions cluster together (**B compartment**).

```mermaid
graph TD
    A["<b>naked DNA</b> · 2 nm"]
    B["<b>nucleosomes</b> · ~10 nm<br/><i>beads on a string</i>"]
    X["<b>30 nm fibre</b><br/><i>test-tube artefact, not seen in live nuclei</i>"]
    C["<b>irregular chromatin chains</b> · 5–24 nm"]
    D["<b>loops &amp; TADs</b><br/>extruded by cohesin, stopped at CTCF"]
    E["<b>A/B compartments &amp; territories</b><br/>active clusters with active; silent with silent"]
    G["<b>mitotic chromosome</b><br/>nested condensin loops for cell division"]
    A --> B
    B -.->|"purified in vitro"| X
    B --> C --> D --> E
    C -.->|"during cell division"| G
```

<details class="under-the-hood"><summary>Under the hood: why textbooks drew the 30 nm fibre</summary>

Purified nucleosome arrays with extra $\text{Mg}^{2+}$ and H1 fold reproducibly into 30 nm coils in vitro (and appear in inert chicken red blood cell nuclei). However, cryo-EM, X-ray scattering, and ChromEMT imaging of intact human cells (Ou et al., *Science* 2017) found only disordered 5–24 nm chains with varying local density and no regular 30 nm periodicity.

</details>

## 4. Chromosome anatomy and the karyotype

A linear chromosome needs exactly **three functional parts** to survive cell division:
1. **Origins of replication** — places where copying starts.
2. **A centromere** — the structural "handle" where cell-division fibres attach to pull copies apart. Surprisingly, centromere location is marked **epigenetically** (by a special histone variant called **CENP-A**), not strictly by DNA sequence.
3. **Telomeres** — repetitive `TTAGGG` end-caps coated in protective proteins (**shelterin**) that absorb end-shortening ([Ch 04](04-dna-replication.md)) and stop DNA-repair crews from mistaking chromosome ends for broken DNA.

![Replicated metaphase chromosome anatomy (sister chromatids, p and q arms, centromere, telomeres, and G-bands), centromere classifications, and decoding cytogenetic coordinates such as 5q32 (the *PPP2R2B* locus).](../figures/fig-03b-chromosome-anatomy.svg)

Each chromosome is split by its centromere into a short arm (**p**) and a long arm (**q**). Humans carry **46 chromosomes** — 22 pairs of numbered autosomes plus two sex chromosomes (`46,XX` or `46,XY`). Note that chromosomes are numbered roughly largest to smallest (chr1 is ~249 Mb), with one historical quirk: **chr21 is actually smaller than chr22**.

**Practical genomics rule:** Older clinical notes use stained band addresses like `17q21.31` (chromosome 17, q arm, band 21.31). Modern genomics uses exact base-pair coordinates — and **you must always specify the reference genome build** (`GRCh38` vs. older `GRCh37`), because the exact same gene (*BRCA1*) shifts by nearly 2 million bases between builds!

<details class="under-the-hood"><summary>Under the hood: chromosome shapes, acrocentric short arms, and karyotype notation</summary>

- **Shapes by centromere position:** *metacentric* (arms roughly equal: chr 1, 3, 19, 20), *submetacentric* (p < q: most chromosomes), and *acrocentric* (tiny p arm: chr 13, 14, 15, 21, 22, Y).
- **Acrocentric short arms & T2T-CHM13:** The five autosomal acrocentrics (13, 14, 15, 21, 22) carry ribosomal RNA gene arrays in near-identical repeat blocks. Shared repeats let them occasionally recombine with each other (causing Robertsonian translocations, [Ch 20](../part-03-genome-instability/20-chromosome-abnormalities.md)) and kept them unsequenced until the complete **T2T-CHM13** assembly resolved the final ~8% of the human genome.
- **Clinical notation:** Trisomy 21 = `47,XY,+21`; Philadelphia translocation = `46,XX,t(9;22)(q34;q11)`. Human alpha-satellite centromere arrays use a 171 bp repeating monomer spanning 0.1–5 Mb.

</details>

## 5. Euchromatin and heterochromatin

At a coarse level, chromatin sits in two functional states (think of them as endpoints on a continuum rather than strict binary switches):

| Feature | **Euchromatin** (open) | **Heterochromatin** (closed) |
|---|---|---|
| Packing | Loose, accessible | Compact, tightly packed |
| Genes & activity | Gene-rich, active or ready to turn on | Gene-poor, mostly silenced |
| Replication timing | Early in S phase | Late in S phase |
| Repeats | Fewer | Repeat-heavy |

Heterochromatin comes in two flavours:
- **Constitutive:** Permanently closed in *every* cell type (centromeres, telomeres, repeat blocks) to keep unstable repeats from recombining.
- **Facultative:** Closed in *some* cells as a regulatory choice — such as silencing one of the two X chromosomes in female cells, or locking away embryonic genes in adult tissues ([Ch 23](../part-04-gene-regulation/23-chromatin-and-epigenetics.md)).

<details class="under-the-hood"><summary>Under the hood: classic histone marks</summary>

In epigenome profiling ([Ch 49](../part-10-functional-genomics/49-epigenome-profiling.md)), open euchromatin typically carries **H3K4me3** (active promoters) and **H3K27ac** (active enhancers). Constitutive heterochromatin carries **H3K9me3** (bound by HP1), while facultative heterochromatin typically carries **H3K27me3** (deposited by Polycomb complexes).

</details>

## 6. What the human genome is actually made of

The complete human genome is **~3.1 billion base pairs** (haploid). Here is the big-picture breakdown:

- **Only ~1–2% actually codes for proteins** (~20,000 protein-coding genes). Including their non-coding internal introns, the footprints of genes span ~40% of the genome.
- **Non-coding genes outnumber protein-coding genes ~3 to 1** (tens of thousands of long and small non-coding RNAs plus degraded gene copies called pseudogenes).
- **Nearly half (~46%) comes from transposable elements** — ancient "jumping gene" sequences, most now mutated and inactive.
- **Only ~5–10% shows clear evolutionary conservation** across mammals (purifying selection).

That settles the famous "junk DNA" debate cleanly: **calling 98% of the genome junk is wrong** (it holds vital regulatory switches, structural elements, and functional RNAs), **and calling 100% functional is also wrong** (huge stretches are degraded repeat relics, and low-level transcription happens by chance on open DNA; [Ch 39](../part-09-genomics/39-genome-landscapes.md)).

Genes also cluster unevenly: **GC-rich neighbourhoods** are packed with genes and stay open, while **GC-poor neighbourhoods** are sparse and compact. Practically, **GC-extreme regions amplify and sequence poorly**, often causing coverage dropouts right over important gene promoters ([Ch 40](../part-09-genomics/40-sequencing-technologies.md)).

<details class="under-the-hood"><summary>Under the hood: exact GENCODE counts and GC isochores</summary>

- **GENCODE Release 50 ([verified-facts](../reference/verified-facts.md)):** 19,442 protein-coding genes, 35,885 lncRNA genes, 7,608 small ncRNA genes, 14,702 pseudogenes (78,733 total annotated genes; 644,292 transcripts; complete T2T-CHM13v2.0 length = 3,117,292,070 bp).
- **Coding-fraction back-of-the-envelope:** $19{,}442 \times 1{,}200\text{ bp} \approx 23\text{ Mb} \approx 0.75\%$ (rising to ~1–2% with UTRs and alternative exons).
- **Isochores:** Large ~hundred-kb blocks ranging from GC-poor (`L1`, <37% GC: long introns, LINE-1 repeats, late-replicating) to GC-rich (`H3`, >53% GC: gene-dense, short introns, *Alu* repeats, early-replicating). Average human GC is ~41%; high-recombination zones drift GC-ward via **GC-biased gene conversion** during DNA repair.

</details>

## 7. Repetitive DNA

More than half of the human genome is repetitive — and **repeats are the #1 reason bioinformatics algorithms struggle.** They fall into two layouts:

```mermaid
graph TD
    R["<b>repetitive DNA</b><br/>~50%+ of the human genome"]
    T["<b>tandem</b><br/>copies right next to each other"]
    I["<b>interspersed</b><br/>copies scattered across the genome"]
    R --> T
    R --> I
    T --> S["<b>satellite</b><br/>centromeres · huge arrays"]
    T --> M["<b>minisatellite / VNTR</b><br/>10–100 bp units"]
    T --> U["<b>microsatellite / STR</b><br/>1–6 bp units · repeat diseases &amp; forensics"]
    I --> L["<b>LINE-1</b> (~17%)<br/>still slightly active"]
    I --> A["<b><i>Alu</i> / SINEs</b> (~11%)<br/>&gt;1 million copies"]
    I --> V["<b>LTR / DNA transposons</b> (~11%)<br/>ancient relics"]
```

- **Tandem repeats** sit head-to-tail: giant **satellite** blocks at centromeres, medium **minisatellites**, and tiny **microsatellites / STRs** (1–6 bp motifs like `CAGCAGCAG`). STRs mutate rapidly by copying slippage and cause repeat-expansion diseases like Huntington's and SCA12.
- **Interspersed repeats** are copies scattered everywhere — mostly remnants of mobile elements like **LINE-1** (~17% of human DNA) and ***Alu*** (>1 million near-identical ~300 bp copies, ~11% of human DNA; [Ch 19](../part-03-genome-instability/19-transposable-elements.md)).

> **Why programmers and Bio-ML engineers care:** Each repeat class breaks a different software step. **Interspersed repeats break short-read alignment** — a 150 bp read inside an *Alu* matches a million places equally well, gets mapping quality `0`, and gets thrown away ([Ch 42](../part-09-genomics/42-read-alignment.md)). **Tandem repeats break genome assembly** — if a repeat is longer than your sequencing read, the assembly graph cannot tell how many copies belong there ([Ch 43](../part-09-genomics/43-genome-assembly.md)). That is why ~8% of the human genome remained missing until long-read sequencing arrived.

## 8. The other genome: mitochondria

Hidden inside your cells' power plants (**mitochondria**) is a second, tiny genome left over from ancient bacteria:

- **Tiny & circular:** Only **16,569 bp**, 37 genes (13 energy-production proteins plus RNAs), no introns, no histones, slightly tweaked genetic code ([Ch 07](07-genetic-code-and-translation.md)). Most mitochondrial proteins are actually encoded in the nucleus and imported.
- **Maternally inherited:** Passed only through eggs (sperm mitochondria are destroyed after fertilisation). Affected mothers can pass mtDNA disorders to any child; affected fathers never do.
- **Thousands of copies per cell → heteroplasmy:** Instead of two alleles, a cell holds thousands of mtDNA copies that can be a **mixture** of normal and mutant (**heteroplasmy**). Disease only appears if the mutant percentage crosses a tissue-specific **threshold** (often 60–90%). Because only a random subset of mtDNA copies gets sampled into each egg (**germline bottleneck**), siblings from the same mother can range from healthy to severely affected ([Ch 15](../part-02-transmission-genetics/15-pedigrees.md)).

**Bioinformatics trap:** Over evolutionary time, chunks of mitochondrial DNA have accidentally pasted themselves into nuclear chromosomes (**NUMTs**). Short reads can misalign between nuclear NUMTs and real mtDNA, creating fake low-level mitochondrial variants unless your pipeline filters for them ([Ch 46](../part-10-functional-genomics/46-variant-calling.md)).

## 9. Genome size and ploidy

Do more complex organisms have bigger genomes? **Not at all.**

| Organism | Haploid genome | Protein-coding genes |
|---|---|---|
| *E. coli* (bacterium) | 4.6 Mb | ~4,400 |
| Yeast | 12 Mb | ~6,000 |
| Roundworm (*C. elegans*) | 100 Mb | ~20,000 |
| Pufferfish | ~400 Mb | ~19,000 |
| **Human** | **3.1 Gb** | **~19,400** |
| Onion | ~16 Gb | — |
| Fork fern (*T. oblanceolata*) | **160 Gb** | — |

A pufferfish has about the same number of genes as you in one-eighth the DNA; an onion has 5× your genome; a tiny fern has 50×! This mismatch — the **C-value paradox** — happens because genome size mostly reflects how many transposable elements and whole-genome duplications accumulated, not complexity ([Ch 39](../part-09-genomics/39-genome-landscapes.md)).

Finally, keep two counting terms straight for [Ch 09](../part-02-transmission-genetics/09-mitosis-and-meiosis.md):
- **Ploidy ($n$)** counts complete *sets of chromosomes*: human eggs/sperm are **haploid ($n = 23$)**; normal body cells are **diploid ($2n = 46$)**; many plants (like bread wheat) are **polyploid** (multiple extra sets).
- **DNA content ($C$)** counts total *copies of the DNA sequence*: right after DNA replication (before a cell splits), a human cell is still **$2n$** (46 chromosomes) yet **$4C$** (twice the DNA, because each chromosome now holds two joined copies).

---

## Common misconceptions

| What people think | What's actually true |
|---|---|
| DNA is packaged because the nucleus is too small to hold its volume | DNA occupies only ~6% of nuclear volume. Packaging prevents polymer tangling and keeps genes organized and accessible |
| Chromatin folds neatly: 10 nm → 30 nm coil → loops → chromosome | Only 10 nm nucleosomes are seen inside live cells; the 30 nm coil is a test-tube artefact. Large-scale structure comes from loop extrusion and compartments |
| Chromosomes always look like neat X shapes | Only during cell division! Most of the time, chromosomes sit loosely unpacked inside nuclear territories |
| Centromeres are defined purely by their DNA sequence | Centromeres are defined **epigenetically** by special CENP-A histones; repetitive satellite DNA is the usual host, not the strict instruction |
| Non-coding DNA is junk | Non-coding genes outnumber coding ones ~3:1 and include critical switches — though ~46% is still mostly inert repeat relics, so "all functional" is wrong too |
| More complex organisms have bigger genomes | The C-value paradox: an onion has 5× human DNA and a tiny fern has 50×; size reflects repeats and duplications, not complexity |
| You inherit mitochondria from both parents | mtDNA comes strictly from your mother; paternal mitochondria are cleared after fertilisation |
| A mitochondrial mutation is either present or absent | Cells hold thousands of mtDNA copies, so variants come as a percentage (**heteroplasmy**) with tissue-specific disease thresholds |
| Chromosome 22 is the smallest human chromosome | Chromosome 21 is actually smaller (46.7 Mb vs. 50.8 Mb); the numbering was done by eye in the 1960s |

## Worked example: a quick inventory of one human cell

Take one normal diploid human cell (~6.2 billion base pairs total):

- **Physical length:** ~2.1 metres of DNA packed into a ~6 μm nucleus.
- **Packaging:** Wrapped around **~30 million nucleosomes** (~74% of DNA sits on a spool; only ~1–3% is truly open, active promoter/enhancer DNA measured by ATAC-seq).
- **Protein-coding:** Less than **2%** actually encodes amino acids.
- **Repeats:** Roughly **~46%** is transposable-element remnants (~60× more transposon relic than protein-coding sequence!), including **>2 million *Alu* copies** per diploid cell — roughly one every 3,000 bases.
- **Mitochondria:** ~5,000 tiny copies per cell add up to ~1% of total DNA — which is why whole-genome sequencing gives you ultra-deep mitochondrial coverage for free.

<details class="under-the-hood"><summary>Under the hood: the exact accounting equations</summary>

- Length: $6.2 \times 10^9\text{ bp} \times 0.34\text{ nm/bp} = 2.1\text{ m}$.
- Nucleosomes (200 bp repeat): $6.2 \times 10^9 / 200 \approx 3.1 \times 10^7$ spools ($\times 147\text{ bp} \approx 74\%$ wrapped; the rest is mostly short constrained linker, not open regulatory chromatin).
- *Alu* copies (diploid): $0.11 \times 6.2 \times 10^9 / 300\text{ bp} \approx 2.3 \times 10^6$ copies.
- mtDNA: $16{,}569\text{ bp} \times 5{,}000 \approx 8.3 \times 10^7\text{ bp} \approx 1.3\%$ of nuclear DNA.
- Metaphase compaction of chr1: $85\text{ mm} / 10\text{ }\mu\text{m} \approx 8{,}500\times$ (~6× from nucleosomes, ~1,400× from condensin loops).

</details>

## Connections

- **Back to:** [Ch 01](../part-00-orientation/01-chemistry-and-cell-primer.md) (negatively charged DNA + positively charged histones); [Ch 02](02-dna-structure.md) (DNA stiffness over ~150 bp).
- **Forward to:** [Ch 04](04-dna-replication.md) (why telomeres shorten); [Ch 09](../part-02-transmission-genetics/09-mitosis-and-meiosis.md) (centromeres and $2n$/$4C$ counting); [Ch 23](../part-04-gene-regulation/23-chromatin-and-epigenetics.md) (histone tails and epigenetics); [Ch 42](../part-09-genomics/42-read-alignment.md)–[Ch 45](../part-09-genomics/45-reference-genomes-and-pangenomes.md) (how repeats challenge alignment and assembly); [Ch 49](../part-10-functional-genomics/49-epigenome-profiling.md)–[Ch 50](../part-10-functional-genomics/50-3d-genome.md) (ATAC-seq, loops, TADs, compartments).

## Check yourself

**1. Why isn't "2 metres of DNA won't fit inside a 6 μm nucleus" really a volume problem — and what is packaging actually solving?**

<details><summary>Answer</summary>

By raw volume, DNA fills only ~6% of the nucleus. The real problem is that an unconstrained polymer sprawls wildly and tangles into knots. Packaging organizes the strand into untangled loops and territories so genes stay locally readable while still able to divide cleanly without breaking.

</details>

**2. How does chromatin structure inside a living cell differ from the classic textbook "30 nm coil" diagram?**

<details><summary>Answer</summary>

Inside living nuclei, the 10 nm "beads on a string" nucleosome chain is real, but the regular 30 nm coil is a test-tube artefact. Live chromatin forms irregular, dynamic chains organized at large scale by motor-driven loop extrusion (cohesin/CTCF) and self-sorting active/inactive compartments.

</details>

**3. A colleague says the human genome is "98% junk." Give the two-sided correction.**

<details><summary>Answer</summary>

Only ~1–2% codes for protein, but calling the rest "junk" ignores ~3× as many non-coding RNA genes, roughly a million regulatory switches, and essential structures like centromeres and telomeres. Still, don't swing to "100% functional": nearly half the genome is degraded transposon relics, and only ~5–10% shows clear evolutionary conservation.

</details>

**4. A woman with a mitochondrial disorder has four children ranging from severely affected to completely healthy, while her affected brother has three unaffected children. Why?**

<details><summary>Answer</summary>

**Maternal inheritance** explains the brother: mtDNA comes only from eggs, so affected males never transmit it. **Heteroplasmy plus the egg-cell bottleneck** explains the woman's children: each egg receives a random sample of her mixed normal/mutant mtDNA, so each child inherits a different mutant percentage — and symptoms only appear above a threshold load.

</details>

**5. In a short-read sequencing dataset, one region near a centromere is full of reads with mapping quality 0 (`MAPQ = 0`), while a GC-rich promoter has zero reads at all. Same cause or different?**

<details><summary>Answer</summary>

Different causes. `MAPQ = 0` near centromeres comes from **repeat ambiguity**: short reads match many identical repeat copies equally well, so the aligner can't tell which copy they came from (fixed by longer reads). Zero reads over a GC-rich promoter is usually **sequencing/amplification dropout** because GC-extreme DNA amplifies poorly (or, in older builds, sequence missing from the reference genome).

</details>
