# Question bank — Part 0: Orientation

Covers [Ch 00](../part-00-orientation/00-the-whole-story.md) and
[Ch 01](../part-00-orientation/01-chemistry-and-cell-primer.md).

Convert to Anki: `python reference/to_anki.py question-banks/ --out anki-import.tsv`

## The central architecture

Q: What are the four bases of DNA?
A: Adenine (A), cytosine (C), guanine (G), and thymine (T).

Q: Which bases pair with which, and what makes that pairing so useful?
A: A pairs with T, and G pairs with C. Because each strand is a complete mirror backup of the other, pairing makes copying (each strand templates a new partner), repair (fixing damage by reading across), and reading (opening locally to transcribe one strand) all possible.

Q: What is the central dogma?
A: Information flows from DNA (storage) via transcription to RNA (disposable working copy) and via translation to protein (folded 3D machine), while DNA replicates into DNA.

Q: Why does a cell make disposable RNA copies instead of reading DNA directly into proteins?
A: RNA is cheap and short-lived. Cells can print thousands of RNA copies, use them, and destroy them to adjust expression quickly without touching or risking the master DNA archive.

Q: What is a codon?
A: A group of three consecutive bases in RNA that specifies one amino acid (or a stop signal). With 64 codons for 20 amino acids plus stop, the code is redundant (several codons often map to the same amino acid) but never ambiguous.

Q: Why is "shape is function" the core rule for proteins?
A: A protein works by presenting a 3D surface that fits its binding partner or chemical target. That is why changing a single amino acid can destroy a protein (if it collapses the fold or hits the active pocket) or do nothing (if it sits harmlessly on the outside).

## Regulation and cell identity

Q: Almost every cell in your body has the same genome. What makes a neuron different from a liver cell?
A: Which genes are turned on and how strongly. Cell identity is a self-sustaining pattern of gene expression maintained by regulatory proteins and chromatin packaging — same sequence, different subset read.

Q: Which cells genuinely break the "every cell has the same genome" rule?
A: Immune B and T cells intentionally rearrange their antibody/receptor DNA, all body cells slowly accumulate somatic mutations (driving mosaicism and cancer), mature red blood cells eject their nucleus completely, and some liver/heart cells carry extra whole genome copies.

Q: Where do most differences between closely related species (and most common disease risk variants) sit?
A: Outside protein-coding regions, in regulatory DNA. Human and chimp proteins are nearly identical, and most GWAS hits tweak *when, where, and how much* protein is made rather than changing the protein itself.

## Packaging and chromosomes

Q: How many chromosomes do humans have, and how are they organised?
A: 46 chromosomes in 23 pairs (one set from each parent): 22 pairs of autosomes plus 1 pair of sex chromosomes (XX or XY).

Q: Why is DNA packaging also a layer of gene regulation?
A: Tightly compacted DNA is physically unreadable. Chemically tagging the packaging to open or close regions — and passing those tags to daughter cells — is the core of epigenetics.

Q: Why are the histone proteins that package DNA strongly positively charged?
A: DNA's backbone carries one negative charge per nucleotide, so long strands repel themselves and resist packing. Positively charged histones neutralise that repulsion; chemically neutralising those positive charges loosens the grip to open genes.

## Inheritance, variation, and evolution

Q: What is the difference between mitosis and meiosis?
A: Mitosis makes two genetically identical daughter cells (exact copy for growth and repair). Meiosis cuts the chromosome count in half (46 to 23) to make eggs and sperm while shuffling chromosomes and swapping segments by recombination.

Q: Mutation and recombination both create genetic variation. What is the difference?
A: Mutation creates brand-new alleles (slow and undirected — roughly 60–70 new mutations per newborn). Recombination creates no new alleles; it reshuffles existing alleles into new combinations each generation.

Q: Define genotype vs. phenotype, and explain what "dominant" actually means.
A: Genotype is the DNA sequence you carry; phenotype is what is observable. "Dominant" means only that a heterozygote (carrying two different alleles) shows one allele's phenotype — it says nothing about whether the allele is common, strong, or beneficial (Huntington's is dominant and rare; type O blood is recessive and common).

Q: Why are single-gene traits the exception rather than the rule?
A: Most real traits (height, blood pressure, common disease risk) are complex quantitative traits influenced by thousands of tiny-effect variants plus environment and chance.

Q: A trait runs strongly in a family. Why doesn't that prove it's genetic?
A: Families share environment, diet, habits, and exposures alongside alleles. Separating genetics from shared environment requires controlled designs (twin, adoption, or within-family studies).

Q: Define evolution cleanly and name the four forces that drive it.
A: Evolution is change in allele frequencies in a population over time. The four forces are mutation (creates new alleles), selection (systematic survival/reproduction bias — with no foresight), genetic drift (random generational sampling luck, strongest in small populations), and migration (mixing between populations).

## Chemistry and cells you actually need

Q: What is the core difference between covalent bonds and non-covalent interactions in biology?
A: Covalent bonds are strong and long-lived — they build permanent backbones (DNA, RNA, protein chains). Non-covalent interactions (H-bonds, charge, van der Waals, hydrophobic effect) are weak and reversible — they drive molecular recognition, folding, and unzipping. Covalent stores; non-covalent decides.

Q: What is the hydrophobic effect, and name three big structures it drives.
A: Water prefers hydrogen-bonding with itself and pushes greasy (non-polar) surfaces together out of the way. That single effect drives (1) protein folding (greasy core inside), (2) cell membrane bilayers, and (3) burying DNA's flat bases inside the double helix.

Q: Why is RNA much less stable than DNA, and why is that a feature?
A: RNA's sugar carries one extra reactive `-OH` group that can cut its own backbone, whereas DNA lacks it. That instability is useful because RNA is a disposable working message that must fade away so cells can change gene expression, while DNA is the permanent archive.

Q: How do prokaryotic and eukaryotic cells differ, and why does that matter for gene expression?
A: Prokaryotes (bacteria) have no nucleus, so transcription and translation happen together in one room. Eukaryotes keep DNA inside a nucleus, separating transcription from translation and creating space for RNA capping, splicing, and quality control in between.

Q: Why do human cells carry a second tiny genome, and how is it inherited?
A: Mitochondria descend from ancient engulfed bacteria and retain a tiny circular genome (~16.6 kb), inherited strictly from your mother.

## Stochastic biology and enzymes

Q: How does a protein find its specific DNA target among 3 billion bases?
A: Pure random diffusion and billions of collisions per second. There is no addressing or lookup — it simply sticks slightly longer to the right target than to wrong DNA.

Q: Why isn't a 1,000x binding preference enough for one transcription factor to find its target in the human genome?
A: Because 3 billion wrong sites dwarf a 1,000x preference, so one protein alone still spends most of its time on off-target DNA. Real specificity comes from combinatorial control (clusters of multiple proteins required together) plus chromatin hiding most of the genome.

Q: Why do two genetically identical cells in the same dish express different amounts of the same gene?
A: Because binding is probabilistic and gene expression is a noisy time average over small numbers of random molecular hits — which is why single-cell data shows a distribution where bulk averages show one number.

Q: What does an enzyme change about a chemical reaction, and what can it never change?
A: An enzyme lowers the activation barrier to dramatically speed up a reaction, without ever changing the final equilibrium (where the reaction ends up). Directional uphill work requires coupling to cellular energy like ATP.

Q: Only ~2% of the human genome codes for protein. Why are both "98% is junk" and "100% is functional" wrong?
A: "All junk" ignores vital regulatory switches, structural elements (centromeres/telomeres), and ~3x more non-coding RNA genes than coding genes. "All functional" ignores that ~46% is mostly inert transposon remnants and mere transcription isn't proof of function.
