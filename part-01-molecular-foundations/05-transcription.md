# 05 — Transcription

> **Before this:** [Ch 02](02-dna-structure.md) · [Ch 03](03-genomes-chromosomes-chromatin.md) · [Ch 04](04-dna-replication.md) · **Time:** ~20 min

## What you'll be able to do

- Given a DNA duplex and gene strand, distinguish the **template** from the **coding** strand and write the resulting RNA sequence
- Explain why transcription can afford to be ~10,000× sloppier than DNA replication
- Contrast how **bacteria** (simple promoters + swappable σ factors) and **eukaryotes** (general transcription factors, Mediator, and distant **enhancers**) start transcription
- Explain why eukaryotic RNA polymerase's flexible tail (**CTD**) makes RNA processing happen *during* transcription rather than afterward
- Explain **promoter-proximal pausing** — and why seeing Pol II sitting on a promoter in ChIP-seq does *not* prove the gene is actively making RNA
- Explain why non-coding variants often regulate genes far away rather than the **nearest gene**
- Explain why ~75% of the human genome showing up in sensitive RNA assays does not automatically mean 75% is functional

## The core idea

Replication copies the whole permanent archive. Transcription makes a **local, temporary, non-destructive working copy of one strand**, and everything else follows:

- **Local:** The cell needs DNA landmarks (**promoters** and **terminators**) telling the polymerase where each gene starts and stops.
- **Temporary:** Because transcripts are disposable copies, RNA polymerase can afford to make far more typos than DNA polymerase.
- **Non-destructive:** Because copying leaves DNA untouched, the cell can dial gene output up or down by orders of magnitude just by controlling how often transcription starts.

> **Gene expression is a rate, not a boolean switch.** A gene isn't simply "on" or "off." Abundance equals **how fast RNA is made ÷ how fast it decays**. Almost every regulatory mechanism in biology tweaks one of those two rates.

---

## 1. The chemistry, and what it inherits from replication

RNA polymerase copies DNA into RNA using the same `5'→3'` growth rule as DNA polymerase ([Ch 04](04-dna-replication.md)): it unzips a small ~12–14 bp **transcription bubble**, reads one DNA strand `3'→5'`, threads out a single-stranded RNA `5'→3'`, and zips the DNA back behind it (generating supercoiling that topoisomerases must relieve).

Two big differences from DNA replication:

1. **No primer needed:** RNA polymerase can start from scratch without a starter piece.
2. **Much lower accuracy:** Roughly 1 error per $10^4\text{–}10^6$ bases (versus ~$10^{-10}$ per base per copy in DNA replication). That's totally fine — a typo in one disposable RNA copy out of thousands vanishes in hours and is never inherited.

## 2. Template, coding, and the naming disaster

RNA polymerase physically reads one DNA strand — the **template strand**. Because base pairing is complementary, the new RNA matches the *other* untouched DNA strand (with **U** instead of **T**). Confusingly, biology calls that untouched strand the **coding strand** — and that is the strand printed in FASTA files, GenBank, and papers because it reads just like the RNA!

![RNA polymerase transcription bubble showing the relationship between the 5′→3′ coding (non-template) strand, the 3′→5′ template strand, and the nascent 5′→3′ RNA transcript, plus bacterial σ-factor promoters versus eukaryotic Pol II pre-initiation complexes.](../figures/fig-05-transcription-bubble.svg)

| Strand actually read by polymerase | Strand that matches the RNA (with T for U) |
|---|---|
| **template** | **coding** |
| antisense / non-coding | sense / non-template |

```
                     transcription direction ───────────▶
5'- G C T A T G G A A T C C G T A -3'    coding strand (matches RNA)
    | | | | | | | | | | | | | | |
3'- C G A T A C C T T A G G C A T -5'    template strand (read by polymerase)

RNA 5'- G C U A U G G A A U C C G U A -3'
```

Two rules that prevent constant bioinformatics bugs:

- **Genes point in both directions.** One gene's template strand is often its neighbour's coding strand. Which strand is "template" belongs to each *gene*, never the whole chromosome.
- **The reference `+` strand is an arbitrary convention.** For any gene annotated on the `-` strand, you must **reverse-complement** the reference sequence (and watch coordinates running right-to-left) before predicting RNA or protein effects ([Ch 41](../part-09-genomics/41-data-formats.md)).

Positions around a gene start are numbered relative to the **transcription start site (`+1`)**: upstream bases are `-1, -2, ...` and **there is no position `0`**.

## 3. Bacteria: one engine, swappable address decoders

Bacteria use **one** RNA polymerase for all genes. The core enzyme can copy DNA, but cannot find promoters on its own — it plugs in a helper called a **σ (sigma) factor** that recognises where to start.

A standard bacterial promoter has two short landmarks upstream of `+1`:
- A **`-35`** sequence (`TTGACA`) that the σ factor grips on intact DNA.
- A **`-10`** AT-rich sequence (`TATAAT`) that melts easily so transcription can begin.
- A **~17 bp spacer** between them — its exact letters don't matter much, but its *length* must align both landmarks on the same face of the DNA helix.

```
    −35                 17 bp spacer               −10        6 bp    +1
    TTGACA ─────────────────────────────────────  TATAAT ───────────── A
```

**Why this design is clever:** By swapping out the σ factor, a bacterium redirects its entire polymerase pool to a new set of genes in one step (for example, switching from normal growth to heat-shock survival). Also note: real promoters match the consensus loosely — bioinformatics tools score them with position weight matrices (PWMs), and a *perfect* match can actually be *too* sticky, trapping the polymerase so it struggles to escape and start moving.

<details class="under-the-hood"><summary>Under the hood: bacterial σ-factor regulons and abortive initiation</summary>

- **Core enzyme:** $\alpha_2\beta\beta'\omega$; core + $\sigma$ = holoenzyme.
- **Major *E. coli* σ factors:** $\sigma^{70}$ (*rpoD*, housekeeping), $\sigma^{32}$ (*rpoH*, heat shock), $\sigma^{38}$ (*rpoS*, stress/stationary phase), $\sigma^{28}$ (*fliA*, flagella), $\sigma^{24}$ (*rpoE*, envelope stress), and outlier $\sigma^{54}$ (*rpoN*, nitrogen — requires an upstream activator and ATP to open DNA).
- **Abortive initiation:** Before escaping a promoter, RNA polymerase pulls DNA inward ("scrunching"), spitting out several short 2–15 nt failed transcripts until stored mechanical strain snaps its grip on σ and launches elongation.

</details>

## 4. Bacterial termination: two mechanisms, both derivable

Bacteria stop transcription in two clean ways:

![Bacterial Rho-independent termination (a nascent GC-rich RNA hairpin stalling RNA polymerase over a weak rU:dA hybrid) contrasted with eukaryotic Pol II pre-initiation complex assembly (TFIID/TBP, TFIIB, TFIIH helicase, and CTD phosphorylation).](../figures/fig-05b-termination-and-pic.svg)

1. **Intrinsic (self-stopping):** The freshly made RNA folds into a tight **GC-rich hairpin** right next to a stretch of **7–9 U's** (which pair very weakly with A's on the DNA template). The hairpin tugs while the enzyme's grip is at its weakest, popping the RNA right off. Both parts are required — hairpin without U's just pauses; U's without hairpin just slow down.
2. **Rho-dependent (motor-driven):** A ring-shaped protein (**Rho**) grabs bare, ribosome-free RNA, chases down a paused polymerase, and pulls the RNA loose. Because translating ribosomes physically cover healthy bacterial mRNAs, Rho mostly catches untranslated RNAs — which explains why an early stop mutation in a bacterial operon can shut down downstream genes too ([Ch 21](../part-04-gene-regulation/21-bacterial-regulation.md)).

## 5. Eukaryotes: three polymerases

Eukaryotes split transcription across three specialist RNA polymerases (all sharing an ancient catalytic core with the bacterial enzyme):

![Division of labour across the three eukaryotic RNA polymerases: Pol I (nucleolar 45S pre-rRNA), Pol II (protein-coding mRNAs and non-coding RNAs with CTD-coupled processing), and Pol III (tRNAs, 5S rRNA, and internal promoters).](../figures/fig-05c-three-polymerases.svg)

| Polymerase | What it makes | Why you'll see it |
|---|---|---|
| **Pol I** | Ribosomal RNA (rRNA) | ~80% of cellular RNA by mass (the bulk RNA you usually filter *out* in RNA-seq!) |
| **Pol II** | **All protein-coding mRNAs** + most regulatory non-coding RNAs | The star of genomics, gene regulation, and Bio-ML |
| **Pol III** | tRNAs, 5S rRNA, small structural RNAs | Uses **internal promoters** tucked *inside* the gene itself (which is how *Alu* repeats copy their own promoter wherever they jump!) |

<details class="under-the-hood"><summary>Under the hood: subunit counts and α-amanitin</summary>

Pol I (14 subunits, nucleolus) makes 47S pre-rRNA → 28S, 18S, 5.8S; Pol II (12 subunits) is exquisitely sensitive to the death-cap mushroom toxin **α-amanitin** (historically used to identify Pol II transcripts); Pol III (17 subunits) makes tRNA, 5S rRNA, U6 snRNA, and 7SL.

</details>

## 6. Pol II initiation: the pre-initiation complex

Human Pol II cannot find promoters on its own — a team of helper proteins (**general transcription factors**) has to land first, bend the DNA, position Pol II at `+1`, and spend **ATP** to pry the DNA open. A giant bridge complex called **Mediator** connects Pol II to regulatory proteins bound nearby or on distant enhancers ([Ch 22](../part-04-gene-regulation/22-eukaryotic-transcriptional-regulation.md)).

**Important reality check:** Textbooks love the **TATA box** (`TATAWAWR`, ~25–30 bp upstream of `+1`), yet **only ~10–25% of human promoters actually have one!** Most human promoters are TATA-less, sit inside GC-rich **CpG islands**, and start transcription across a fuzzy cloud of nearby positions rather than one sharp base. (Even at TATA-less promoters, the core factor **TBP** still gets recruited by partner subunits.)

<details class="under-the-hood"><summary>Under the hood: general transcription factor dependency order</summary>

```mermaid
graph LR
    D["TFIID<br/>TBP + TAFs"] --> A["TFIIA"]
    A --> B["TFIIB<br/>sets start site"]
    B --> P["Pol II + TFIIF"]
    P --> E["TFIIE"]
    E --> H["TFIIH<br/>XPB opens DNA (ATP),<br/>CDK7 tags CTD"]
```

TBP bends TATA DNA ~90° via minor-groove phenylalanine insertion; TFIIH's XPB translocase burns ATP to melt the bubble; Mediator (26 core subunits + 4-subunit kinase module) relays activator signals to Pol II. Inside living cells, much of this arrives partly pre-assembled rather than strictly one-by-one.

</details>

## 7. The CTD: a state machine bolted to the polymerase

Pol II carries a long, flexible protein tail called the **C-terminal domain (CTD)**. As Pol II travels down a gene, enzymes write and erase phosphate tags on this tail — turning it into a **moving status flag** that tells RNA-processing machines where Pol II is along the gene:

```mermaid
stateDiagram-v2
    [*] --> Untag: assemble at promoter
    Untag --> StartTag: initiate &amp; escape → recruits 5' capping
    StartTag --> Paused: pause ~30 nt downstream
    Paused --> ElongTag: release signal → recruits splicing &amp; 3'-end cutting
    ElongTag --> Untag: terminate &amp; reset for next round
```

**Why this design matters:** Because capping, splicing, and tail-cutting enzymes subscribe to tags on Pol II's tail, **RNA processing happens *co-transcriptionally* (while the RNA is still being written)** rather than waiting until the end ([Ch 06](06-rna-processing.md)).

<details class="under-the-hood"><summary>Under the hood: exact CTD heptad repeats and phosphorylation marks</summary>

Mammalian CTD has 52 repeats of `Y-S-P-T-S-P-S` (26 in yeast):
- **Unphosphorylated** (reset by Fcp1): enters the pre-initiation complex and binds Mediator.
- **Ser5-P** (written by TFIIH's CDK7): peaks near the promoter; recruits **5′ capping enzymes** once RNA reaches ~20–25 nt.
- **Ser2-P** (written by P-TEFb / CDK9 and CDK12/13): rises across the gene body; recruits **splicing** and **cleavage/polyadenylation** machinery.

</details>

## 8. Promoter-proximal pausing

At most human genes, recruiting Pol II to a promoter is **not** the final "go" decision.

Pol II starts transcribing, moves **~20–60 bases**, caps the RNA, and **parks** — held in pause mode until a separate release signal (**P-TEFb**) frees it to sprint down the rest of the gene. Pausing keeps promoters open (blocking nucleosomes), enables lightning-fast responses to signals (like heat shock or growth cues), and creates a two-step **AND gate** (separate signals for "load Pol II" vs. "release Pol II").

> **Crucial genomics trap:** **A strong Pol II peak sitting at a promoter in ChIP-seq does *not* prove the gene is expressed!** It often just shows paused polymerase parked at the start line. Distinguishing parked vs. actively transcribing polymerases requires nascent-RNA assays like **PRO-seq** or **NET-seq** ([Ch 49](../part-10-functional-genomics/49-epigenome-profiling.md)).

<details class="under-the-hood"><summary>Under the hood: pausing factors (DSIF, NELF, P-TEFb)</summary>

Paused Pol II is clamped by **DSIF** (SPT4/SPT5) and **NELF**. **P-TEFb** (CDK9 + cyclin T1, released from inhibitory **7SK snRNP** by activators and BRD4) phosphorylates CTD Ser2, SPT5, and NELF — kicking off NELF and flipping DSIF into a pro-elongation factor alongside PAF1C and SPT6. Cancer drugs like CDK9 and BET inhibitors (e.g., JQ1) target this release step, especially in *MYC*-driven tumours.

</details>

## 9. Enhancers, distance, and the nearest-gene fallacy

In bacteria, regulatory switches sit right next to promoters. In humans, **enhancers** — clusters of transcription-factor binding sites — can sit **tens of kilobases to ~1 megabase away** (upstream, downstream, or tucked inside a completely different gene's intron!) and boost transcription by **looping through 3D space** to touch the target promoter.

A classic example: the limb enhancer that controls the developmental gene *SHH* sits almost **1 million bases away** inside an intron of an unrelated gene (*LMBR1*) — and single-letter mutations in that distant enhancer cause extra fingers!

> **Critical Bio-ML & GWAS warning:** Because enhancers routinely skip over closer genes, **assigning a non-coding variant to its nearest gene is often wrong** ([Ch 52](../part-11-human-and-statistical-genomics/52-association-to-mechanism.md)). Linking enhancers to their real target genes requires 3D chromatin-loop maps ([Ch 50](../part-10-functional-genomics/50-3d-genome.md)), correlated activity, or perturbation assays.

## 10. Rates, coupling, and the nuclear envelope

Human Pol II moves at roughly **1–2 kb per minute**. That sounds fast until you meet a giant human gene: *DMD* (dystrophin) is ~2.2 Mb long, so transcribing a single copy end-to-end takes **~18 hours**!

Putting everything side by side, the biggest divide between bacteria and eukaryotes isn't just "more parts" — it is **compartmentalisation**:

| Feature | Bacteria | Eukaryotes |
|---|---|---|
| **Polymerases** | 1 core + swappable σ | 3 (Pol I, II, III) |
| **Promoter opening** | Spontaneous at AT-rich `-10` | ATP-powered helper complex |
| **Main control points** | Initiation | Initiation, **pause release**, processing, export |
| **Regulator distance** | Right next to promoter | Enhancers up to ~1 Mb away |
| **Transcripts** | Often multi-gene (operons) | Almost always single-gene |
| **Cell layout** | **Coupled** — ribosomes translate RNA while it's still being written | **Separated by nuclear membrane** — creates a dedicated stage for RNA capping, splicing, and QC |

## 11. Pervasive transcription

Sensitive sequencing shows that **~75% of the human genome** gets transcribed at least slightly in some cell type — including tens of thousands of long non-coding RNAs (lncRNAs), short unstable enhancer RNAs (**eRNAs**), and backwards transcripts from bidirectional promoters.

Don't assume every transcript you detect is doing an essential job: open DNA naturally leaks low-level background transcription (often <1 copy per cell) that gets shredded quickly. In RNA-seq analysis, setting the cutoff between biological signal and transcriptional noise is always an explicit modelling decision ([Ch 47](../part-10-functional-genomics/47-rna-seq.md)).

---

## Common misconceptions

| What people think | What's actually true |
|---|---|
| RNA polymerase reads the "coding strand" | It reads the **template strand**; the RNA matches the coding strand (with U for T), which is why databases print the coding strand |
| One strand of a chromosome is always the template | Genes point both ways; strand role belongs to each gene, not the whole chromosome |
| Every human gene starts with a TATA box | Only ~10–25% of human promoters have a TATA box; most sit in TATA-less CpG islands |
| Once Pol II initiates, the gene is transcribed | Most human genes pause ~30 nt after starting; releasing paused Pol II is a separate regulated step |
| Pol II ChIP-seq signal at a promoter means the gene is on | It often shows a **paused** polymerase; measuring active output needs nascent-RNA assays (PRO-seq/NET-seq) |
| Transcription is nearly as accurate as DNA replication | It is $10^4\text{–}10^6\times$ sloppier — and fine, because RNAs are short-lived disposable copies |
| Enhancers control whichever gene is closest | Enhancers loop up to ~1 Mb and regularly skip intervening genes |
| If 75% of the genome is transcribed, 75% is functional | Sensitive assays detect lots of low-level, poorly conserved background transcription; transcription alone isn't proof of function |

## Worked example: from duplex to transcript

Trace a short stretch of *E. coli* coding-strand DNA (`5'→3'`):

```
AAAAAATT TTGACT GCTAACGTTCGATCAGT TATAAT GCTAGC ATGGCAGAATTCGTTAAACAG GCCCGCC TTCAAG GGCGGGC TTTTTTT
         └─-35─┘└──── 17 bp ─────┘└─-10─┘       ▲                     └─hairpin stem─┘└─stem─┘└U-tract┘
                                                +1 (start)
```

1. **Spot the promoter:** `-35` (`TTGACT`, 5/6 match to `TTGACA`), an optimal **17 bp spacer**, and a perfect `-10` (`TATAAT`), putting `+1` at the `A` right after `GCTAGC`.
2. **Write the RNA (`5'→3'`):** Copy the coding strand from `+1` onward, swapping `T` → `U`:
   `5'- AUGGCAGAAUUCGUUAAACAG GCCCGCC UUCAAG GGCGGGC UUUUUUU -3'`
3. **Spot termination:** `GCCCGCC` and `GGCGGGC` are reverse complements, snapping into a tight 7-bp GC hairpin right before seven `U`s — maximum pull at minimum grip, releasing the RNA.
4. **Drop this exact DNA into a human cell:** Almost none of it works! Human Pol II ignores `-35`/`-10` bacterial landmarks, requires a multi-protein initiation complex + ATP, pauses near `+30` awaiting release, adds a 5′ cap and splices introns on the fly, and terminates via a cleavage/poly(A) signal rather than a bacterial hairpin.

## Connections

- **Back to:** [Ch 02](02-dna-structure.md) (strand polarity and AT vs. GC stability); [Ch 04](04-dna-replication.md) (`5'→3'` synthesis and why RNA polymerase needs no primer).
- **Forward to:** [Ch 06](06-rna-processing.md) (capping, splicing, and polyadenylation recruited by Pol II's tail); [Ch 07](07-genetic-code-and-translation.md) (translating mRNA); [Ch 21](../part-04-gene-regulation/21-bacterial-regulation.md)–[Ch 22](../part-04-gene-regulation/22-eukaryotic-transcriptional-regulation.md) (gene regulation); [Ch 47](../part-10-functional-genomics/47-rna-seq.md) & [Ch 49](../part-10-functional-genomics/49-epigenome-profiling.md) (RNA-seq, ChIP-seq, PRO-seq).

## Check yourself

**1. A gene sits on the `−` strand. Across its start, the reference (`+`) strand reads `5'-GGCATGCTAAGC-3'`. What is the `5'→3'` RNA sequence?**

<details><summary>Answer</summary>

For a `−`-strand gene, the `+` strand is the template, so the RNA is the **reverse complement** of the reference `+` strand with `U` for `T`: `5'-GCUUAGCAUGCC-3'`. Transcription runs right-to-left in reference coordinates — a classic source of bugs if you forget the strand column!

</details>

**2. Why can cells tolerate transcription being ~10,000–1,000,000× less accurate than DNA replication?**

<details><summary>Answer</summary>

Because transcripts are disposable working copies made in huge numbers and degraded within hours, so one typo barely affects the cell and is never inherited. DNA is the permanent archive inherited by every daughter cell (and offspring), so errors there compound permanently.

</details>

**3. ChIP-seq shows a strong Pol II peak at a gene's promoter, yet RNA-seq shows almost no mRNA. Give two different biological explanations.**

<details><summary>Answer</summary>

(1) **Promoter-proximal pausing:** Pol II initiated and parked ~30 bases downstream without getting the release signal to transcribe the gene. (2) **Rapid RNA decay:** the gene *is* being transcribed, but the RNA is destroyed almost immediately, keeping steady-state RNA-seq counts near zero. A nascent-RNA assay (PRO-seq) separates the two cleanly.

</details>

**4. Why do bacterial intrinsic terminators need *both* a GC-rich hairpin and a stretch of U's?**

<details><summary>Answer</summary>

The GC-rich hairpin folds quickly and tugs on the RNA, while the U-tract pairs with DNA A's via the weakest possible RNA:DNA grip. Without the U-tract, the polymerase only pauses; without the hairpin, nothing pulls the RNA loose.

</details>

**5. Roughly 75% of the human genome is transcribed in sensitive assays. Why is that weak evidence that 75% of the genome is functional?**

<details><summary>Answer</summary>

Open DNA naturally produces low-level background transcription (often <1 copy per cell) that is poorly conserved across evolution and quickly degraded. While some non-coding RNAs and transcriptional acts are genuinely functional, merely detecting rare RNA reads doesn't prove biological function.

</details>
