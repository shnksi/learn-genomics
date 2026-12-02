# Question bank — Part 01: Molecular foundations

Covers [Ch 02-08](../part-01-molecular-foundations/02-dna-structure.md).

Convert to Anki: `python reference/to_anki.py question-banks/ --out anki-import.tsv`

## DNA structure and stability

Q: GC-rich DNA melts hotter than AT-rich DNA. Why is "because G-C has three hydrogen bonds" incomplete?
A: In water, pulling strands apart replaces base-to-base H-bonds with H-bonds to water. Most helix stability comes from face-to-face base stacking between adjacent bases — and G/C stack tighter than A/T. Pairing gives specificity; stacking gives stability.

Q: Two DNA duplexes have the exact same base counts, yet melt several degrees apart. Why?
A: Because stability depends on stacking between adjacent base pairs (dinucleotide steps), not just total GC%. Reordering the letters changes the neighbouring stacks — which is why primer tools use nearest-neighbour models.

Q: Why must every DNA base pair contain one purine (A or G) and one pyrimidine (C or T)?
A: To keep the double helix a uniform width (one big two-ring base paired with one small one-ring base), while aligning matching hydrogen-bond patterns.

Q: Why can regulatory proteins read DNA sequence without unzipping the double helix?
A: Because the wide major groove exposes a unique chemical signature for all four base-pair orientations (A-T, T-A, G-C, C-G), letting a protein α-helix read sequence straight from the outside. The narrow minor groove cannot tell A-T from T-A or G-C from C-G, so minor-groove binders sense local DNA shape instead.

Q: Why does reverse-complementing a DNA sequence matter constantly in genomics and Bio-ML?
A: Because DNA strands run antiparallel and are always written 5'→3'. A gene on the opposite strand reads backwards on the complementary letters — forgetting to reverse-complement scrambles motifs, codons, and variant predictions.

Q: Why does opening DNA for transcription or replication create twisting stress, and what fixes it?
A: Because cellular DNA is circular or anchored into closed loops, unwinding one stretch overwinds (positively supercoils) DNA ahead and underwinds (negatively supercoils) DNA behind. Topoisomerases continuously cut, untangle, and reseal strands to relieve the torque — and drugs that jam them mid-cut (like ciprofloxacin or etoposide) shatter dividing cells.

Q: Why do cells keep their DNA slightly negatively supercoiled (underwound)?
A: Gentle underwinding stores tension that makes it easier for enzymes to open the double helix at promoters and replication origins.

Q: What are B-DNA, A-form, and Z-DNA conceptually?
A: B-DNA is normal cellular double-stranded DNA. A-form is shorter and wider and is the obligatory shape of every RNA duplex and RNA:DNA hybrid. Z-DNA is a left-handed zig-zag shape that forms briefly under twisting stress behind active polymerases.

## Chromosomes, chromatin and genome content

Q: Why isn't packing ~2 metres of DNA into a 6-micrometre nucleus really a volume problem?
A: DNA fills only ~6% of nuclear volume. The real problem is polymer sprawl and tangling — keeping chromosomes organized, untangled, locally readable on demand, and compactable for cell division.

Q: What is a nucleosome, and why is it central to epigenetics and ATAC-seq?
A: Roughly 147 bp of DNA wrapped around a spool of 8 positively charged histone proteins. Wrapped DNA is physically hidden from readers — so ATAC-seq maps the tiny ~1–3% of open, nucleosome-free regulatory DNA — while flexible histone tails stick out to carry chemical epigenetic tags.

Q: How is chromatin organized above nucleosomes in a living cell (as opposed to the old "30 nm coil" textbook diagram)?
A: The neat 30 nm coil is a test-tube artefact. Live chromatin forms irregular dynamic chains organized at large scale by motor-driven loop extrusion (cohesin looping DNA until stopped by CTCF, forming TADs) and active/inactive A/B compartments.

Q: What three functional parts does every linear chromosome need — and how is a centromere specified?
A: Replication origins, a centromere (pull-handle for division), and telomeres (protective `TTAGGG` end-caps). Centromeres are marked epigenetically by special CENP-A histones, not strictly by DNA sequence.

Q: Why must you always record the reference genome build (like GRCh38 vs. GRCh37) alongside genomic coordinates?
A: Because the exact same gene shifts coordinates by megabases between assemblies (for example, BRCA1 moves by ~1.85 Mb between GRCh37 and GRCh38).

Q: What distinguishes euchromatin from constitutive and facultative heterochromatin?
A: Euchromatin is open, gene-rich, active, and early-replicating. Constitutive heterochromatin is permanently closed in all cells (centromeres, repeats). Facultative heterochromatin is silenced in specific cell types (like the inactive X chromosome) to lock in cell identity.

Q: How do interspersed repeats vs. tandem repeats each break short-read bioinformatics pipelines?
A: Interspersed repeats (like >1M Alu copies) break alignment — short reads match thousands of spots equally well and get MAPQ 0. Long tandem repeats (like centromeric satellites) break genome assembly because short reads cannot span the array to count copies.

Q: What is the C-value paradox?
A: Genome size does not correlate with organism complexity or gene count (an onion has 5x human DNA; a tiny fern has 50x). Size mostly reflects transposable-element buildup and whole-genome duplications.

Q: Why does a mitochondrial disease pedigree look nothing like Mendelian inheritance?
A: mtDNA is strictly maternally inherited (affected fathers never transmit it), and each cell holds thousands of copies that can be a mixture of mutant and normal (heteroplasmy). Disease appears only above a tissue threshold, and an egg-cell sampling bottleneck makes severity vary wildly among siblings.

Q: After DNA replication (in G2, before division), is a human somatic cell 2n or 4n, and 2C or 4C?
A: Still 2n (46 chromosomes, counting centromeres), but 4C (twice the DNA content, since each chromosome now holds two joined sister chromatids).

## DNA replication

Q: What is semiconservative replication, and why did Meselson and Stahl need two generations to prove it?
A: Each daughter DNA molecule keeps one old strand and one new strand. Generation 1 (one middle-weight band) ruled out conservative copying, but both semiconservative and dispersive predicted that band; Generation 2 (two distinct bands: hybrid + light) ruled out dispersive mixing.

Q: Why can you grep for a replication origin in E. coli, but not in the human genome?
A: E. coli uses one sequence-defined origin, whereas human cells fire 30,000–50,000 origins chosen probabilistically from open chromatin context with no fixed consensus sequence motif (plus 10–20x extra dormant backup origins).

Q: Is the lagging strand built 3'→5'?
A: No — every DNA polymerase builds strictly 5'→3'. The lagging strand grows away from the moving fork in short 5'→3' Okazaki fragments that are primed with RNA, cleaned up, and sealed by ligase.

Q: Why does DNA replication start each fragment with an RNA primer instead of DNA?
A: DNA polymerase cannot start from scratch (only extend an existing 3' end), so primase lays a short RNA starter. Using RNA deliberately marks those less-accurate starter bases as temporary so cleanup enzymes reliably replace them with proofread DNA.

Q: How does DNA copying reach ~1 error in 10^10 bases, and what happens if one filter breaks?
A: Three imperfect filters multiply in series: base selection (~10^-5) x proofreading (~10^-2) x mismatch repair (~10^-3). Break any one filter and mutation rates jump 100x–1,000x (e.g., broken MMR causes Lynch syndrome and microsatellite instability; broken Pol ε proofreading causes ultramutated tumours).

Q: How do cells guarantee 40,000 independent origins copy every base once and only once per cycle?
A: By separating licensing from firing in time via cell-cycle CDK signals: origins can only load helicases (license) when CDK is LOW (G1), and high CDK in S phase both fires loaded origins and blocks any new loading until after cell division.

Q: Why do telomeres shorten, what does telomerase do, and why do ~85–90% of cancers reactivate it?
A: Linear ends lose a bit of sequence each division (terminal primer gap plus end-trimming), giving somatic cells a ~40–60 division counter before growth arrest (senescence). Telomerase uses its own internal RNA template to rebuild telomeres — cancers reactivate it (or use ALT) to divide indefinitely.

Q: Why must cancer driver-gene models account for replication timing and chromatin state?
A: Late-replicating, closed, lowly expressed chromatin accumulates far more mutations than early-replicating open chromatin. Assuming a flat genome-wide mutation rate falsely flags giant, late-replicating genes as cancer drivers purely because of their high-mutation neighbourhood.

## Transcription

Q: Which DNA strand does RNA polymerase physically read, and which strand do sequence databases print?
A: RNA polymerase reads the template strand, producing RNA that matches the opposite coding strand (with U for T) — so databases print the coding strand. Genes point both ways, so strand role belongs to each gene, never the whole chromosome.

Q: Why can cells tolerate transcription being ~10,000–1,000,000x less accurate than DNA replication?
A: Transcripts are cheap, short-lived copies made in thousands, so a typo vanishes quickly and is never inherited. DNA is the permanent archive inherited by all descendant cells.

Q: What do the three eukaryotic RNA polymerases (Pol I, Pol II, Pol III) make?
A: Pol I makes bulk ribosomal RNA (~80% of cellular RNA by mass); Pol II makes all protein-coding mRNAs and most regulatory ncRNAs; Pol III makes tRNAs and tiny structural RNAs (using internal promoters).

Q: Do most human promoters have a TATA box?
A: No — only ~10–25% have a recognisable TATA box. Most human promoters are TATA-less, sit in GC-rich CpG islands, and initiate across a spread-out cluster of start sites.

Q: How does Pol II's tail (CTD) couple transcription to RNA processing?
A: Dynamic phosphate tags written along Pol II's tail track its position along the gene — recruiting 5' capping near the start and splicing/3'-end cutting downstream so processing happens co-transcriptionally while RNA is still being written.

Q: Why does a strong Pol II ChIP-seq peak at a human promoter NOT prove the gene is actively expressing mRNA?
A: Because at most human genes Pol II initiates and then pauses ~30 bases downstream waiting for a release signal (P-TEFb). Measuring active transcription requires nascent-RNA assays like PRO-seq, not just ChIP-seq occupancy.

Q: Why is assigning a non-coding GWAS variant to its nearest gene often wrong?
A: Eukaryotic enhancers loop through 3D space to control promoters up to ~1 Mb away, routinely skipping closer genes (like the limb enhancer for SHH sitting ~1 Mb away inside another gene).

Q: Why is ~75% of the human genome being transcribed weak evidence that 75% is functional?
A: Open DNA leaks pervasive low-level background transcription (<1 copy/cell, poorly conserved, rapidly degraded). In RNA-seq, separating real transcripts from transcriptional noise is a modelling decision.

## RNA processing and splicing

Q: What are the three edits that turn eukaryotic pre-mRNA into mature mRNA?
A: Adding a backwards 5' cap (protection, self-tag, export/translation pass), splicing out introns, and cutting the 3' end to add a non-templated poly(A) tail (stability countdown clock).

Q: Why does standard poly(A)-selected RNA-seq miss histone mRNAs?
A: Replication-dependent histone mRNAs end in a stem-loop and carry no poly(A) tail, so poly(A)-capture kits silently skip them.

Q: Why can't you find human splice sites with a simple GU...AG regex?
A: Human DNA contains ~100 million GU pairs (~80 consensus-matching decoys per real splice site). Real splice sites depend on broad sequence context and regulatory proteins — making splicing a deep-learning problem (SpliceAI), not a regex.

Q: Splicing breaks and forms the same number of RNA bonds. Why does the spliceosome burn ATP at eight steps, and what actually catalyses the cut?
A: ATP powers one-way conformational proofreading checkpoints that reject weak decoys — not the chemical cut itself. And the catalytic core is RNA (a ribozyme), not protein.

Q: Breaking a 5' splice donor causes exon skipping in humans, yet intron retention in yeast. Why?
A: Human exons are tiny (~120 bp) inside huge introns (~5 kb), so the spliceosome recognises across the exon (exon definition) — breaking a donor hides the whole upstream exon. Yeast has tiny introns and recognises across introns instead.

Q: Which disease-causing splicing mutations get thrown away by naive coding-only variant filters?
A: Synonymous coding changes that break exonic splicing enhancers (like SMN2 in spinal muscular atrophy) and deep-intronic mutations that create fake pseudoexons (like CEP290).

Q: State the 50–55 nt rule of nonsense-mediated decay (NMD) and why it matters clinically.
A: A premature stop codon >50–55 nt before the last exon junction leaves an exon-junction bookmark behind, triggering NMD to destroy the mRNA (no protein, typically recessive LoF). A stop closer to or inside the final exon escapes NMD and makes a truncated protein (potentially dominant-negative).

Q: Why can calling variants straight from RNA-seq generate tens of thousands of fake A→G mutations?
A: ADAR enzymes edit A to inosine (I) in double-stranded RNA (especially paired Alu repeats) to mark self-RNA; sequencers read inosine as G, creating A→G mismatches with zero DNA support.

## The genetic code and translation

Q: Why does any stretch of double-stranded DNA have six reading frames, and how often does random DNA hit a stop codon?
A: Three starting offsets on the forward strand plus three on the reverse complement. Because 3 of 64 codons are stops, random sequence hits a stop roughly every ~21 codons on average.

Q: Why are third-codon-position mutations usually synonymous?
A: Wobble pairing: the ribosome enforces strict base pairing at codon positions 1 and 2, while leaving position 3 flexible so one tRNA can read multiple codons ending in different bases.

Q: Why should you check the translation table before translating mitochondrial DNA?
A: Human mitochondria reassign several codons (UGA = Trp instead of STOP; AUA = Met; AGA/AGG = STOP). Using the standard nuclear table produces garbled proteins and bogus stops.

Q: Does the ribosome check that the right amino acid is attached to each tRNA?
A: No — it only checks codon-anticodon pairing. The genetic code is enforced earlier by 20 aminoacyl-tRNA synthetases that charge each tRNA with its exact amino acid using double-sieve proofreading.

Q: Why can bacterial mRNAs carry multiple genes (operons), while eukaryotic mRNAs almost always carry just one?
A: Bacterial ribosomes bind directly to an internal Shine-Dalgarno motif before each gene's AUG. Eukaryotic ribosomes load at the 5' cap and scan to the first good-context (Kozak) AUG.

Q: Why is a 4-bp coding deletion usually far more severe than a 3-bp deletion at the exact same spot?
A: A 3-bp deletion removes one amino acid and keeps the reading frame intact. A 4-bp deletion causes a frameshift, scrambling every downstream amino acid and typically hitting an accidental stop within ~21 codons (triggering NMD).

Q: Name three ways a "synonymous" coding mutation can still cause disease.
A: (1) Disrupting a splicing enhancer and causing exon skipping, (2) swapping to a rare codon that slows translation and alters co-translational folding, and (3) changing mRNA local folding or stability (or hitting an overlapping regulatory motif).

## Proteins and gene function

Q: Why is mutating a buried core amino acid usually far worse than mutating a surface amino acid?
A: Folded proteins pack greasy side chains tightly into a water-free interior core; inserting a charged or oversized residue into the core collapses the 3D fold, whereas surface residues often point harmlessly into water.

Q: Why do mutations to glycine, proline, or cysteine stand out when reading protein variants?
A: Glycine is tiny and fits tight turns (like collagen's core); proline creates a rigid kink that breaks helices; cysteine forms covalent disulfide cross-links (mostly in secreted/surface proteins).

Q: Do chaperones tell a protein how to fold?
A: No — the 1D amino-acid sequence encodes the 3D fold (folding downhill along a funnel). Chaperones carry no blueprint; they simply shield exposed greasy patches in a crowded cell so half-folded chains don't clump together.

Q: What is the difference between a protein domain and a motif?
A: A domain is a reusable, independently folding ~100–250 residue module (like a software library, found by profile HMMs/Pfam). A motif is a short ~3–10 residue sequence tag (like an address or destruction label, found by short patterns).

Q: What is allostery, and why is it essential for biology?
A: Binding a molecule at one site on a protein changes shape and activity at a distant site — acting as a "second input port" that makes cellular signalling and feedback regulation possible.

Q: Why can't shutting off transcription quickly lower the level of a protein with a 20-hour half-life?
A: Because protein level equals production divided by breakdown, and response speed is set strictly by the protein's own half-life. Dropping a stable protein fast requires active degradation (tagging it with K48-linked ubiquitin for the 26S proteasome — whereas K63-linked ubiquitin signals instead of destroying).

Q: Why is a "gene" better thought of as a database annotation than a tidy physical stretch of DNA?
A: Because alternative splicing, ~3x more non-coding RNA genes than coding genes, nested/overlapping genes, distant enhancers, and RNA editing break "one stretch = one protein." A gene is a curated index grouping transcripts under one ID, tied to a specific build and release.

Q: Contrast loss-of-function, gain-of-function, and dominant-negative mutations — and why can a missense be worse than a whole-gene deletion?
A: LoF removes protein (usually recessive because 50% is enough, except in dosage-sensitive haploinsufficient genes); GoF locks activity ON or turns toxic; dominant-negative subunits join a multi-protein complex and poison healthy subunits (e.g., 75% of collagen molecules poisoned in a heterozygote, far worse than a 50% deletion).

Q: What can AlphaFold give you — and what should you NEVER assume from a high-confidence wild-type-looking AlphaFold prediction of a missense variant?
A: AlphaFold gives accurate dominant 3D folds, domain boundaries, disorder flags (low pLDDT), and 3D context (core vs. surface vs. active site). It does NOT reliably predict missense mutation effects or stability changes — it routinely folds harmful point mutations right back onto the wild-type shape.
