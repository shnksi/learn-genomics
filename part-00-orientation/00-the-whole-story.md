# 00 — The whole story

> **Before this:** nothing · **Time:** ~20 min

This chapter tells the entire subject at low resolution: how information is stored in a cell, how it becomes a working organism, how it passes to the next generation, how it changes, and how we read it with computers. Every later chapter zooms into one piece of this map.

Read it once now for the big picture. Read it again after Part 4 — it will click on a whole new level.

## What you'll be able to do

- Given one DNA strand, write its complementary strand and explain why two paired strands make copying, repair, and reading possible
- Trace information from DNA to RNA to a working protein, and explain why cells read disposable RNA copies rather than the master DNA
- Explain how every cell in your body shares the same genome yet acts completely differently (and note the few real exceptions)
- Distinguish **mutation** from **recombination** as the two sources of genetic variation
- Separate **genotype** from **phenotype**, and explain why "dominant" does not mean common, strong, or harmful
- Define **evolution** as changing allele frequencies and name the four forces that drive it
- Explain why both "98% of the genome is junk" and "all of it is functional" are wrong

## The core idea

Life solves an engineering problem: **build a complex organism from instructions compact enough to copy reliably — accurately enough to keep what works, imperfectly enough to keep evolving.**

Every organism on Earth uses the same basic architecture. A long molecule (**DNA**) stores information as a sequence of four chemical letters. Every time a cell divides, it copies the full sequence. To get work done, the cell copies individual sections into short-lived working messages (**RNA**) and translates them into **proteins** — the molecular machines that actually do things. Which sections get read depends on the cell's current state, which depends on which proteins are already present, which depends on which sections were read earlier.

It is a feedback loop: **the instructions build the machinery that decides which instructions to read next.**

Genetics studies how information flows through this loop across generations. Genomics is what happened when we learned to read the entire instruction set at once — and Biological ML is how we model and predict what that sequence does.

### A warning about the code analogy

Because you already program, it is natural to picture the genome as source code. The analogy is helpful up to a point, and its breaking points are where the real biology lives:

| The code analogy suggests | Biological reality |
|---|---|
| Code is separate from data | The same DNA sequence acts as instruction, binding target, physical structure, and raw material for future mutations |
| A program starts at `main()` and runs | No entry point, no clock, no scheduler. Millions of chemical events run in parallel and at random |
| A blueprint pictures the final result | Closer to a recipe than a blueprint. Nothing in DNA is a drawing of a finger; structure emerges from local rules |
| Bugs cause crashes | Most DNA changes do nothing. A few are catastrophic. Predicting which is which is a core challenge of Bio-ML |
| You can version and roll back | No rollback. Every organism inherits the piled-up accidents of all its ancestors |

Use the code analogy as a rough scaffold, not a literal spec.

---

## 1. The storage medium

DNA is a long chain with a repeating backbone and four chemical letters — **bases** — hanging off it: adenine (**A**), cytosine (**C**), guanine (**G**), and thymine (**T**). All the information lives in the *order* of those four letters (2 bits per position).

DNA is **double-stranded**, and the pairing rule is strict: **A always pairs with T, and G always pairs with C.** The two strands carry identical information in mirror form — each one is a complete backup of the other:

```
5'-  A  T  G  C  G  T  A  C  -3'      "top" strand
     |  |  |  |  |  |  |  |
3'-  T  A  C  G  C  A  T  G  -5'      "bottom" strand — complementary, opposite direction
```

That single redundancy unlocks three essential operations:
- **Copying:** split the two strands and build a new partner for each.
- **Repair:** if one strand gets damaged, read across to the intact partner to fix it.
- **Reading:** unzip a short stretch locally and read one strand as a template.

Notice the `5'` and `3'` labels at the ends. The two ends of a DNA strand are chemically different, so every strand has a built-in direction (like a one-way street), and the two strands run in **opposite directions (antiparallel)**. By convention, every DNA sequence in papers, databases, and ML datasets is written `5'→3'`.

A human genome is about **3.1 billion base pairs** long, and you carry **two copies** — one from each parent (~6.2 billion base pairs total). At 2 bits per base, one copy is only ~750 MB of raw data: smaller than a movie, yet enough to bootstrap a human being.

## 2. Reading it: the central dogma

Information flows in a standard three-step pipeline:

![End-to-end map of molecular genetics: information flows from DNA storage through regulated transcription and translation into folded proteins, while replication, recombination, and mutation generate the variation acted on by evolution and disease.](../figures/fig-00-whole-story.svg)

```mermaid
graph LR
    DNA["DNA<br/><i>storage</i>"] -->|transcription| RNA["RNA<br/><i>working copy</i>"]
    RNA -->|translation| PROT["protein<br/><i>machine</i>"]
    DNA -->|replication| DNA
```

**Transcription** copies a segment of DNA into **RNA** — a chemically similar, single-stranded, short-lived molecule. Think of DNA as the protected read-only master archive, and RNA as cheap, disposable working copies. A cell can print thousands of RNA copies of a gene, use them, and shred them without ever risking the original DNA.

**Translation** reads an RNA message in non-overlapping three-letter chunks called **codons** and stitches together a chain of **amino acids**. There are $4^3 = 64$ possible codons and 20 amino acids, so the code has built-in redundancy: multiple codons map to the same amino acid. One codon signals *start* (also methionine) and three signal *stop*.

That amino acid chain folds into a specific **3D shape**, and **shape determines function**. Proteins are the cell's workforce: they speed up chemical reactions (enzymes), build structures, transport cargo, pass signals, and — closing the loop — bind DNA to control which genes get read next.

Roughly speaking, a **gene** is a stretch of DNA transcribed into a functional product (either a protein or a functional RNA). Real biology blurs the edges — genes can overlap, produce multiple versions of a protein, or make non-coding RNA instead of protein ([Ch 08](../part-01-molecular-foundations/08-proteins-and-gene-function.md)).

<details class="under-the-hood"><summary>Under the hood: exceptions to the one-way arrow</summary>

"Central dogma" is a misleading historical name — information doesn't *only* go DNA → RNA → protein. Retroviruses (like HIV) copy RNA back into DNA using reverse transcriptase, and many RNAs regulate genes or catalyse reactions themselves without ever becoming proteins. What never happens in cells is translating a protein sequence back into DNA or RNA.

</details>

## 3. The part everyone underestimates: regulation

Here is the fact that reframes all of biology:

**Nearly every cell in your body carries the exact same genome.** A brain neuron, a liver cell, and a skin cell all hold the same two copies of ~3.1 billion bases. They look and behave completely differently not because they have different DNA, but because **they read different subsets of it.**

Humans have roughly **20,000 protein-coding genes**. Any given cell type turns on maybe half of them, at vastly different levels, and that active expression profile *is* the cell's identity. Control happens at every stage: whether the DNA is unpacked enough to reach, how often it gets transcribed, how the RNA gets edited, how long the RNA survives, how fast it gets translated, and when the protein gets recycled.

Two takeaways that matter constantly in genomics and Bio-ML:

- **Species differences are mostly regulatory.** Human and chimpanzee proteins are nearly identical. Most differences come from *when, where, and how much* those genes are turned on.
- **Common disease risk is mostly regulatory.** Genetic variants linked to common diseases overwhelmingly sit *outside* protein-coding regions ([Ch 51](../part-11-human-and-statistical-genomics/51-gwas.md)). They usually tweak how much protein gets made rather than breaking the protein itself.

<details class="under-the-hood"><summary>Under the hood: cells that break the "same genome" rule</summary>

A few cell types genuinely differ from the inherited **germline** genome (the egg/sperm lineage — the only one passed to children):

- **B and T immune cells** deliberately cut and rearrange DNA segments in their antibody and receptor genes so each cell recognises a different target ([Ch 18](../part-03-genome-instability/18-recombination-mechanisms.md)).
- **Somatic mutations** slowly accumulate in non-germline cells throughout life, making every adult a subtle genetic mosaic (and driving cancer when key growth genes are hit).
- **Mature red blood cells** eject their nucleus completely and carry no nuclear DNA at all; some liver and heart-muscle cells carry extra copies of the whole genome.
- Exact gene count in GENCODE Release 50: 19,442 protein-coding genes ([verified-facts](../reference/verified-facts.md)).

</details>

## 4. Packaging: chromosomes

Each human cell packs roughly **two metres of DNA** into a nucleus only **six micrometres across** — while keeping genes reachable on demand and untangled enough to divide cleanly.

To manage this, DNA wraps around tiny protein spools called **nucleosomes** (like thread around beads). Above that level, motor proteins pull the strand into organized loops, and active regions cluster separately from quiet regions. When a cell prepares to divide, those loops compact tightly into the X-shaped **chromosomes** visible under a microscope ([Ch 03](../part-01-molecular-foundations/03-genomes-chromosomes-chromatin.md)).

Humans have **46 chromosomes** arranged in **23 pairs** — one copy of each pair from your mother, one from your father. Twenty-two pairs are **autosomes** (non-sex chromosomes), and the 23rd pair are the **sex chromosomes** (X and Y).

Crucially, **packaging is also regulation.** Tightly packed DNA is physically unreadable. By chemically tagging the packaging to open or close specific regions — and copying those tags when cells divide — cells remember which genes belong on or off. That extra control layer on top of DNA sequence is **epigenetics** ([Ch 23](../part-04-gene-regulation/23-chromatin-and-epigenetics.md)).

## 5. Copying and transmitting

Cells divide in two distinct ways:

- **Mitosis (exact copy):** The cell copies its full genome and gives one complete set of 46 chromosomes to each daughter cell. This drives normal growth, healing, and tissue upkeep.
- **Meiosis (halving + shuffling):** Making eggs and sperm (**gametes**) requires cutting the chromosome count in half — from 46 down to 23 — so fertilisation restores 46 instead of doubling every generation.

Meiosis generates massive genetic diversity in two steps:

1. **Shuffling whole chromosomes:** For each of the 23 pairs, a gamete randomly gets either the maternal or paternal copy ($2^{23} \approx 8.4\text{ million}$ combinations before any mixing).
2. **Shuffling within chromosomes:** Before separating, paired chromosomes physically swap matching chunks — **recombination** (crossing over). Each chromosome you pass to a child is a patchwork of the two you inherited.

```
parental chromosomes         after recombination
 ▓▓▓▓▓▓▓▓▓▓▓▓  (from mother)   ▓▓▓▓░░░░░░▓▓▓▓
 ░░░░░░░░░░░░  (from father)   ░░░░▓▓▓▓▓▓░░░░
```

Because nearby genes rarely get separated by a crossover while distant ones get separated often, recombination lets geneticists map where genes sit ([Ch 14](../part-02-transmission-genetics/14-linkage-and-mapping.md)) and powers modern association studies ([Ch 29](../part-05-population-genetics/29-linkage-disequilibrium.md)).

## 6. Where variation comes from

Because chromosomes come in pairs, you carry two copies of most genes. Different versions of a sequence at the same spot are called **alleles**. Two matching copies makes you **homozygous**; two different versions makes you **heterozygous**.

Variation comes from two distinct engines:

- **Mutation creates new variants.** Copying DNA is remarkably accurate, and repair systems fix most chemical damage, yet a tiny error rate remains. Every newborn carries roughly **60–70 brand-new mutations** that neither parent had. Most land in regions where they have no effect. Mutation is undirected (it does not happen *because* it would help) and is the **only source of genuinely new alleles**.
- **Recombination reshuffles existing variants.** It invents no new alleles, but constantly tries out new combinations — letting a helpful variant break free from a harmful neighbour.

In short: **mutation creates the parts; recombination mixes the combinations.**

<details class="under-the-hood"><summary>Under the hood: how the 60–70 new mutations number is derived</summary>

The human germline mutation rate is roughly $1.1\text{–}1.3 \times 10^{-8}$ per base pair per generation. Multiplying by a diploid genome of $6.2 \times 10^9$ base pairs predicts ~68–81 new single-base mutations per child. Parent–child sequencing studies (trios) typically report ~60–70 because short-read sequencers cannot reliably map the ~10–15% of the genome that is highly repetitive ([Ch 16](../part-03-genome-instability/16-mutation.md)).

</details>

## 7. Genotype and phenotype

Your **genotype** is the DNA sequence you carry. Your **phenotype** is what we actually observe — eye colour, enzyme activity, height, or disease status. Mapping genotype to phenotype is the central unsolved problem of genetics and Bio-ML.

When you carry two different alleles at a gene and one masks the other's observable effect, the visible one is called **dominant** and the masked one **recessive**.

> **Dominant does not mean common, strong, or better.** It only describes what happens in a heterozygote (carrying two different alleles). A dominant allele can be very rare and deadly (like Huntington's disease), while a recessive allele can be the most common version in the population (like blood group O).

Just as important: **single-gene traits are the exception.** Height, blood pressure, and common diseases are **complex (quantitative) traits** shaped by thousands of small-effect variants plus environment and chance ([Part 6](../part-06-quantitative-genetics/30-quantitative-traits.md)). Single-gene traits are taught first because they are clean to learn, not because they are typical.

## 8. Populations, and what evolution actually is

Zoom out from individuals to a whole population and count **allele frequencies** — what fraction of all gene copies in the population are each variant. That turns evolution into a concrete, measurable process:

> **Evolution is change in allele frequencies in a population over time.**

Exactly **four forces** change allele frequencies ([Ch 27](../part-05-population-genetics/27-the-four-forces.md)):

| Force | What it does |
|---|---|
| **Mutation** | Creates brand-new alleles (slow, but the only original source) |
| **Selection** | Variants that help survival or reproduction rise systematically; harmful ones drop |
| **Genetic drift** | Pure random sampling luck from one generation to the next (strongest in small populations) |
| **Migration** | Movement of individuals mixes populations and evens out their differences |

Two intuitions to lock in early: **selection is not the only force** — much of DNA evolution is random drift acting on neutral variants that do not affect survival ([Ch 33](../part-07-molecular-evolution/33-neutral-theory-and-selection-tests.md)). And **selection has no foresight** — it cannot save a useless variant because it might help later. It is simply a statistical bias in who leaves copies behind.

## 9. Reading genomes: what genomics is

For its first hundred years, genetics had to guess what DNA contained by watching family traits and breeding crosses. **Genomics** is what happened when we could read the sequence directly.

**DNA sequencing** reads the order of bases in DNA, and its cost has dropped faster than Moore's Law. Today, **generating data is cheap; interpreting it is the bottleneck.**

Every sequencing platform reads DNA in fragments (short and ultra-accurate, or long enough to span tricky repeats) that software aligns or stitches back together ([Ch 40](../part-09-genomics/40-sequencing-technologies.md)). That shift gave us four foundational tools you will work with throughout Bio-ML:

- **Reference genomes and pangenomes** — shared coordinate maps so every lab and model refers to the same genomic positions ([Ch 45](../part-09-genomics/45-reference-genomes-and-pangenomes.md))
- **Population variant catalogues** — databases of hundreds of thousands of people showing which variants are common (almost certainly harmless for rare childhood disease) vs. rare
- **Functional genomics assays** — sequencing used as a counter to measure which genes are active, which DNA regions are unpacked, and what individual cells are doing ([Part 10](../part-10-functional-genomics/47-rna-seq.md))
- **Association studies (GWAS)** — scanning millions of variants across huge cohorts to find statistical links to traits and diseases ([Ch 51](../part-11-human-and-statistical-genomics/51-gwas.md))

## 10. The map

Where each part of this curriculum sits in the story:

```mermaid
graph TD
    P1["<b>Part 1</b> Molecular foundations<br/>the machinery: DNA, transcription, translation"]
    P2["<b>Part 2</b> Transmission genetics<br/>how variants move between generations"]
    P3["<b>Part 3</b> Genome instability<br/>where variation comes from"]
    P4["<b>Part 4</b> Gene regulation<br/>why one genome makes many cell types"]
    P5["<b>Part 5</b> Population genetics<br/>variation across populations"]
    P6["<b>Part 6</b> Quantitative genetics<br/>traits controlled by many genes"]
    P7["<b>Part 7</b> Molecular evolution<br/>genomes over deep time"]
    P8["<b>Part 8</b> Methods<br/>how any of this is measured"]
    P9["<b>Part 9</b> Genomics<br/>reading genomes at scale"]
    P10["<b>Part 10</b> Functional genomics<br/>measuring what the genome does"]
    P11["<b>Part 11</b> Human genomics<br/>from association to clinic"]
    P12["<b>Part 12</b> Applications and ethics"]

    P1 --> P2 --> P3
    P1 --> P4
    P2 --> P5 --> P6
    P5 --> P7
    P1 --> P9 --> P10
    P8 --> P9
    P5 --> P11
    P6 --> P11
    P10 --> P11
    P11 --> P12
```

---

## Common misconceptions

| What people think | What's actually true |
|---|---|
| Genes are a blueprint for the organism | Nothing in DNA is a picture of the result. It is a set of local rules whose interactions build structure |
| There's "a gene for" intelligence, height, or addiction | Most traits involve thousands of tiny-effect variants plus environment. "A gene for X" is almost always wrong |
| Dominant alleles are more common or stronger | Dominance only describes the heterozygote's phenotype. It says nothing about frequency, severity, or fitness |
| Most of the genome is useless junk | Only ~2% codes for protein, but much of the rest regulates genes, forms structures, or makes non-coding RNA. Still, large stretches are degraded repetitive elements — so both "all junk" and "all functional" are wrong |
| Mutations are usually harmful | Most mutations are neutral because they land where sequence isn't tightly constrained. Harmful ones are a minority |
| Evolution improves organisms toward a goal | Evolution is just change in allele frequencies. Selection has no foresight, and genetic drift acts purely by chance |
| Identical twins prove genes determine traits | Twins share a genome yet still differ in many traits — twin studies measure the gap between genotype and phenotype |
| Your DNA is identical in every cell | Cells accumulate somatic mutations across life, and immune B/T cells intentionally rearrange antibody genes |

## Worked example: following one gene all the way through

Watch the whole curriculum show up in a single gene: ***LCT***, which encodes **lactase** (the enzyme that digests milk sugar).

- **Molecular (Part 1):** *LCT* sits on chromosome 2. It is transcribed into RNA and translated into an enzyme lining the small intestine that splits lactose into simple sugars.
- **Regulatory (Part 4):** Most mammals switch *LCT* off after weaning. Surprisingly, the switch doesn't sit inside *LCT* at all — it sits in a regulatory region ~14,000 bases away, tucked inside a neighbouring gene.
- **Variation (Part 3):** A single-letter mutation in that distant switch prevents *LCT* from shutting down, letting adults digest milk ("lactase persistence").
- **Transmission (Part 2):** The persistence variant is dominant — one working "keep on" switch is enough to keep producing lactase.
- **Population & evolution (Parts 5 & 7):** Lactase persistence rose rapidly in northern Europe and East African pastoralist groups via *different* independent mutations — a textbook case of strong recent natural selection visible directly in genome data.
- **Genomics (Parts 9–11):** Scientists pinned all of this down by sequencing populations, spotting the statistical association, finding the distant regulatory switch, and testing it experimentally.

One gene touches every layer of the course — and that is the rule, not the exception.

<details class="under-the-hood"><summary>Under the hood: why lactase persistence rose is still debated</summary>

Ancient DNA shows the European persistence allele existed by ~4700 BC yet stayed rare for nearly 3,000 years before surging around 2000 BC — long after dairying began. While milk makes the allele useful, researchers (Evershed et al., *Nature* 2022) argue that periods of famine and pathogen exposure — when drinking milk without lactase became life-threatening — may have driven the sharpest selection.

</details>

## Connections

- **Forward to everything:** This chapter is the map; each part expands one section.
- **Next:** [Ch 01](01-chemistry-and-cell-primer.md) builds the small set of chemistry and cell-biology intuitions you need before diving into DNA.
- **Revisit after Part 4:** The regulation section will read completely differently once you know how switches and chromatin work.

## Check yourself

**1. Every cell has the same genome. So what makes a neuron different from a liver cell?**

<details><summary>Answer</summary>

Which genes are turned on, and how strongly. Cell identity is a self-sustaining pattern of gene expression maintained by regulatory proteins and chromatin packaging — same underlying sequence, different subset read.

</details>

**2. Why does a dominant allele not need to be common in a population?**

<details><summary>Answer</summary>

Dominance only describes what a heterozygote (carrying two different alleles) looks like. How common an allele is depends on population history — mutation, selection, drift, and migration. Huntington's disease is dominant and rare; type O blood is recessive and very common.

</details>

**3. Mutation and recombination both generate variation. What's the difference?**

<details><summary>Answer</summary>

Mutation creates genuinely new alleles (slow and undirected). Recombination creates no new alleles; it reshuffles existing alleles into new combinations each generation. Mutation supplies new parts; recombination tests new combinations.

</details>

**4. A trait runs strongly in a family. Why doesn't that prove it's genetic?**

<details><summary>Answer</summary>

Families also share diet, environment, income, habits, and exposures. Family clustering is consistent with genetics, not proof of it — separating genes from shared environment requires controlled designs ([Part 6](../part-06-quantitative-genetics/30-quantitative-traits.md)).

</details>

**5. Only ~2% of the human genome codes for protein. Why are both "the other 98% is junk" and "it's all functional" wrong?**

<details><summary>Answer</summary>

"All junk" is wrong because the non-coding 98% contains critical gene-regulation switches, structural chromosome regions, and tens of thousands of non-coding RNA genes. "All functional" is wrong because nearly half the genome consists of repetitive mobile-element remnants that are mostly inactive, and mere transcription doesn't prove biological function ([Ch 39](../part-09-genomics/39-genome-landscapes.md)).

</details>
