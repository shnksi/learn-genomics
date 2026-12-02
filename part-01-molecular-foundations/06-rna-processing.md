# 06 — RNA processing and splicing

> **Before this:** [Ch 05 — Transcription](05-transcription.md) · [Ch 01 — Chemistry and cell primer](../part-00-orientation/01-chemistry-and-cell-primer.md) · **Time:** ~20 min

## What you'll be able to do

- Trace a raw eukaryotic transcript to finished mRNA (**5′ cap → splicing → 3′ cut & poly(A) tail**) and explain what each step does — including which RNAs poly(A)-capture RNA-seq silently misses
- Explain why splicing cannot be solved with a simple `GU…AG` regex and why ML models like SpliceAI are needed
- Explain why breaking a human splice site causes **exon skipping** (not intron retention), and how **alternative splicing** lets ~20,000 genes produce many isoforms
- Recognise why **"synonymous" and deep-intronic mutations** often cause disease by disrupting splicing — and get missed by standard coding-only filters
- Apply the **50–55 nt rule** of **nonsense-mediated decay (NMD)** to predict whether a premature stop codon yields *no protein* or a *truncated protein*
- Explain **A-to-I RNA editing** and why it creates thousands of fake `A→G` "variants" in unfiltered RNA-seq

## The core idea

In bacteria, ribosomes translate RNA while it is still being transcribed — there is no editing stage. Eukaryotes put a **nuclear membrane** between transcription and translation, creating a processing pipeline that transforms raw RNA (**pre-mRNA**) into export-ready **mature mRNA**:

1. Add a protective **5′ cap** header.
2. Cut out huge non-coding chunks (**introns**) and stitch coding islands (**exons**) together (**splicing**).
3. Cut the **3′ end** and tack on a **poly(A) tail** trailer.

Crucially, **splicing is not just mechanical cleanup — it is a runtime decision.** Because the boundary signals are deliberately fuzzy, different cell types can splice the exact same gene in different ways to build different proteins.

---

## 1. The pipeline

![Co-transcriptional eukaryotic mRNA maturation (5′ m⁷G cap, intron removal via two transesterifications and a lariat intermediate, and 3′ cleavage/polyadenylation) and how alternative splicing expands one gene into multiple protein isoforms.](../figures/fig-06-rna-processing.svg)

```mermaid
graph LR
    A["raw pre-mRNA<br/><i>emerging from Pol II</i>"] -->|capping| B["5′ cap added"]
    B -->|splicing| C["introns cut out<br/><i>during transcription</i>"]
    C -->|"cut + tail"| D["poly(A) tail added"]
    D -->|export| E["mature mRNA<br/>in cytoplasm"]
```

All three steps overlap *during* transcription — carried right along on Pol II's tail ([Ch 05](05-transcription.md)). Unprocessed or broken transcripts are shredded inside the nucleus rather than exported.

## 2. The 5′ cap

Almost as soon as a new RNA emerges from Pol II (~20 bases long), enzymes attach a modified guanine cap (**m⁷G**) **backwards** onto its front end. That unusual backwards link blocks RNA-chewing enzymes, marks the RNA as "self" (not viral — crucial in mRNA vaccines!), and acts as a boarding pass for nuclear export and ribosome loading.

<details class="under-the-hood"><summary>Under the hood: cap chemistry and cap-binding proteins</summary>

A triphosphatase, guanylyltransferase, and methyltransferase create a `5'–5'` triphosphate bridge (`m7GpppN…`). An extra 2′-O-methyl on the first base (**cap1**) avoids triggering innate interferon responses against viral cap0 RNA. Inside the nucleus, the cap-binding complex aids first-intron splicing and export; in the cytoplasm, **eIF4E** binds the cap to launch translation.

</details>

## 3. The 3′ end: cleavage and polyadenylation

Pol II has no crisp stop sign. Instead, enzymes spot a short signal near the end (**`AAUAAA`**), **cut** the RNA ~10–30 bases downstream, and tack on a tail of **~200–250 A's** (**poly(A) tail**) that is *not* encoded in the DNA.

- **Function:** Protective proteins coat the tail, loop it back to touch the 5′ cap (verifying the mRNA is intact before ribosomes translate it), and gradually shorten the tail over time — making **tail length the message's countdown clock**.
- **Alternative 3′ ends:** Most human genes have multiple usable cut sites, letting cells trim or keep regulatory stretches in the 3′ untranslated region (**3′ UTR**; [Ch 24](../part-04-gene-regulation/24-rna-based-regulation.md)).
- **Practical RNA-seq trap:** Standard RNA-seq often captures mRNAs by fishing for their poly(A) tails. **Histone mRNAs have no poly(A) tail** (they end in a stem-loop instead), so poly(A)-selected RNA-seq reports near-zero histone expression even in rapidly dividing cells ([Ch 47](../part-10-functional-genomics/47-rna-seq.md))!

<details class="under-the-hood"><summary>Under the hood: cleavage factors and clinical example</summary>

**CPSF** recognises `AAUAAA` (or `AUUAAA`), **CstF** binds a downstream G/U-rich patch, and poly(A) polymerase adds the tail. A single-base mutation (`AATAAA`→`AATAAG`) in the alpha-globin gene (*HBA2*) breaks cleavage and causes α-thalassaemia despite touching zero coding bases.

</details>

## 4. The size problem

Human pre-mRNAs are **90–95% intron**! A typical gene has ~8–9 short coding islands (**exons**, median ~120 bp) drowned inside huge **introns** (median ~1.5 kb, average ~5.4 kb — and the giant *DMD* gene spans ~2.2 Mb of DNA to make just ~14 kb of mRNA):

```
   pre-mRNA   [E1]~~~~~~~~~~~~[E2]~~~~~~~~~~~~~~~~~~~[E3]~~~~~~~~[E4]
              120bp   3 kb    130bp       7 kb       110bp  2 kb  900bp

   mRNA       [E1][E2][E3][E4]
```

## 5. The signals — and why they are not enough

Nearly all human introns (~99%) follow the **`GU–AG` rule** (`GT…AG` in DNA): they begin with **`GU`** (the **5′ splice site / donor**), end with **`AG`** (the **3′ splice site / acceptor**), and contain an internal **branch-point `A`** preceded by a C/U-rich stretch.

```
      exon                  intron                                      exon
  ... C A G │ G U R A G U .........  A  ......... Y Y Y Y Y N C A G │ G ...
            │                        ▲                        -2 -1
       5′ donor                branch point A             3′ acceptor
```

> **Huge Bio-ML insight:** You **cannot** find introns with a regex! The human genome contains roughly **100 million `GU` pairs** — leaving ~80 false consensus matches for every real splice site. Real splice sites are recognised by **broad sequence context**, nearby regulatory proteins, and exon geometry — which is why deep neural networks trained on kilobases of flanking sequence (like **SpliceAI**) transformed clinical splicing prediction.

<details class="under-the-hood"><summary>Under the hood: splice-site information content and minor introns</summary>

A 5′ donor carries ~8 bits of information across 9 degenerate bases ($\approx 1$ match per $2^8 = 256$ bases → $\sim 1.2 \times 10^7$ decoys per strand vs. $\sim 1.5 \times 10^5$ real sites). A small subset (~0.3–0.5%) of human introns are **U12-type** introns spliced slowly by a separate minor spliceosome (U11, U12, U4atac, U6atac + shared U5).

</details>

## 6. The chemistry: two transesterifications

Splicing cuts out an intron in two quick steps:

<div class="step-walkthrough" data-walkthrough="transcription-splicing"></div>

![Two-step transesterification chemistry of pre-mRNA splicing: the branch-point adenine's 2′-OH attacks the 5′ GU splice site to form a 2′–5′ lariat intermediate, freeing Exon 1's 3′-OH to attack the 3′ AG junction and ligate the exons at zero net chemical ATP cost.](../figures/fig-06b-splicing-chemistry.svg)

1. The internal branch-point `A` cuts the front of the intron and loops it onto itself into a lasso shape (**lariat**).
2. The freed end of Exon 1 joins directly onto Exon 2, popping the lariat intron out to be recycled.

**The neat engineering punchline:** Breaking two RNA bonds and making two new ones is energetically break-even — the chemical cut itself needs zero ATP. Yet the cell burns **ATP at eight separate steps** during splicing purely for **quality control and one-way proofreading** (discarding mismatched sites before cutting!).

<details class="under-the-hood"><summary>Under the hood: transesterification bond details</summary>

Step 1: the branch adenosine's `2'-OH` attacks the 5′ splice-site phosphate, forming an unusual `2'–5'` branch linkage (the lariat) and freeing Exon 1's `3'-OH`. Step 2: Exon 1's `3'-OH` attacks the 3′ splice-site phosphate, ligating Exon 1 to Exon 2. Eight DExD/H-box RNA helicases burn ATP to enforce irreversible step ordering and kinetic proofreading.

</details>

## 7. The spliceosome is a ribozyme

Splicing is executed by the **spliceosome**, a huge dynamic assembly of five RNA–protein modules (**snRNPs**: U1, U2, U4, U5, U6) plus ~150 helper proteins rebuilt fresh on every intron.

The remarkable biological fact: **RNA — not protein — actually cuts and stitches the RNA.** The catalytic centre is folded from U6 RNA (matching ancient self-splicing introns), while the ~150 proteins serve as scaffolding, motors, and proofreaders.

<details class="under-the-hood"><summary>Under the hood: the five snRNPs and assembly stages</summary>

| snRNP | Role |
|---|---|
| **U1** | Base-pairs 5′ donor site (first commitment) |
| **U2** | Base-pairs branch region, bulging out the branch A |
| **U4/U6** | U4 delivers catalytic U6 safely switched off until activated |
| **U5** | Holds both exon ends in place across both cuts |
| **U6** | Replaces U1 and forms the RNA catalytic core with two $\text{Mg}^{2+}$ ions |

Assembly proceeds `E` (U1 + U2AF) → `A` (U2 binds branch) → `B` (U4/U6·U5 joins) → `B*` (U1/U4 ejected, U6 activated) → `C` (step 1 lariat) → `P` (step 2 exon ligation) → disassembly.

</details>

## 8. Exon definition, and why donor mutations skip exons

Because human exons are tiny (~120 bp) while introns stretch for thousands of bases, the spliceosome first identifies the short **exons** by pairing across each exon (**exon definition**) rather than trying to span giant introns (**intron definition**, used by yeast where introns are tiny).

Three direct consequences show up constantly in clinical genomics:

1. **Breaking a human 5′ splice site causes *exon skipping*, not intron retention.** Destroy the donor at the right edge of Exon 4, and Exon 4 loses half its defining pair — so the spliceosome ignores Exon 4 altogether and stitches Exon 3 straight to Exon 5! (In yeast, breaking the donor leaves the intron stuck inside.)
2. **Internal exons stay short** (rarely much over ~300 bp) so recognition proteins can easily bridge across them.
3. **Exons themselves carry splicing signals** — meaning mutations *inside* coding sequence can delete whole exons even without changing an amino acid!

## 9. Alternative splicing: classes and scale

By choosing different combinations of exons, one gene can produce multiple distinct mRNAs (**isoforms**):

```
  exon skipping         [1]---[2]---[3]      most common mode in humans
  (cassette exon)       [1]---------[3]

  mutually exclusive    [1]---[2a]--[3]      pick exactly one
                        [1]---[2b]--[3]

  alternative 5′ site   [1===]------[2]      shift donor boundary
                        [1=]--------[2]

  alternative 3′ site   [1]------[===2]      shift acceptor boundary
                        [1]--------[=2]

  intron retention      [1]---[2]            leave intron inside mRNA
                        [1]~~~[2]
```

More than **95% of human multi-exon genes** undergo alternative splicing (~20,000 protein-coding genes yield hundreds of thousands of annotated transcripts, averaging ~8 per gene). **Caveat:** don't assume every transcript in a database becomes a major functional protein — many are rare, cell-type-specific, or deliberately degraded by quality control (§12).

## 10. How the choice is made

Because splice sites are weak, nearby short sequence tags tip the balance toward including or skipping an exon:
- **Enhancers** (bound mainly by **SR proteins**) recruit the spliceosome and push **inclusion up**.
- **Silencers** (bound mainly by **hnRNPs**) block it and push **inclusion down**.

Exon inclusion isn't all-or-nothing — it is a continuous score called **PSI (percent spliced in, 0 to 1)** set by the local mix of activators vs. repressors in each tissue, plus how fast Pol II is moving (slower Pol II gives weak exons extra time to be recognised).

<details class="under-the-hood"><summary>Under the hood: ESE/ESS/ISE/ISS vocabulary and splicing maps</summary>

Regulatory elements are named by location and effect: **ESE / ESS** (exonic enhancer / silencer) and **ISE / ISS** (intronic enhancer / silencer). Crucially, *position matters as much as motif*: the exact same RNA-binding protein often activates an exon when bound downstream and represses it when bound upstream — captured by positional **splicing maps**.

</details>

## 11. Splicing mutations: the under-recognised disease class

Mutations hitting the invariant `GU`/`AG` border letters are easy to flag — and make up only a fraction of real splicing diseases. The sneakier mutations fool standard coding-centric pipelines:

| Variant type | What naive pipelines label it | What can really happen |
|---|---|---|
| Silent change inside an exon | `synonymous_variant` (often filtered out!) | Breaks an enhancer → **whole exon skipped** |
| Deep inside an intron | `intron_variant` (often ignored!) | Creates a fake splice site → inserts a junk **pseudoexon** that scrambles the gene |
| Near-border (`+3` to `+6`, `−3` to `−20`) | `splice_region_variant` | Weakens splicing → partial exon skipping |

> **Core Bio-ML lesson:** A label like `synonymous_variant` only describes the *amino-acid table*, not what happens to the RNA! Roughly 15%+ of inherited disease mutations disrupt splicing — catching them requires dedicated splicing models (**SpliceAI**), patient RNA-seq, or lab assays ([Ch 55](../part-11-human-and-statistical-genomics/55-clinical-variant-interpretation.md)). Even better, splicing errors are uniquely druggable with short **antisense oligonucleotides (ASOs)** that mask a silencer and steer the spliceosome back on track!

<details class="under-the-hood"><summary>Under the hood: real clinical example (*CEP290*)</summary>

*CEP290* `c.2991+1655A>G` sits 1,655 bases deep inside an intron, creates a new donor site, inserts a 128 bp pseudoexon with a stop codon, and is the commonest cause of Leber congenital amaurosis type 10 — completely invisible to exome-only sequencing!

</details>

## 12. Nonsense-mediated decay and the 50–55 nt rule

A half-built truncated protein is often far worse than no protein at all (it can jam multi-part machines). So cells destroy mRNAs carrying a premature stop codon via **nonsense-mediated decay (NMD)**.

How does the ribosome know a stop codon is *premature*? Every time an intron is spliced out, the cell leaves a sticky bookmark — an **exon-junction complex (EJC)** — just upstream of the junction. As the first ribosome translates the mRNA, it knocks every bookmark off.
- **Normal stop (in the last exon):** All bookmarks are already gone → mRNA stays safe.
- **Premature stop (far upstream of the last junction):** At least one bookmark remains downstream → triggers NMD and destroys the mRNA!

```
   stop > ~50–55 nt BEFORE final exon junction  →  bookmark left behind  →  mRNA DESTROYED (no protein)
   stop within ~50 nt of junction, or last exon →  all bookmarks cleared →  mRNA SURVIVES (truncated protein)
```

**Why this 50–55 nt rule matters clinically:** Two stop mutations in the exact same gene can cause completely different diseases! An early stop gets erased by NMD (**loss of function**, often recessive), whereas a late stop in the final exon escapes NMD and makes a truncated protein (potentially **dominant-negative**). Also remember: NMD-targeted transcripts vanish before sequencing, so they look artificially absent in RNA-seq.

<details class="under-the-hood"><summary>Under the hood: why the threshold is specifically ~50–55 nt</summary>

Each EJC sits 20–24 nt upstream of its splice junction, and a terminating ribosome physically covers ~25–30 nt downstream of the stop codon. Add those two footprints (`20–24 + 25–30 ≈ 45–55 nt`): any stop closer than ~50–55 nt to the final junction physically pushes off the last EJC, preventing UPF1/UPF2/UPF3 from triggering decay. Cells also use NMD intentionally for regulation — splicing deliberate "poison exons" with stops to dial down protein levels!

</details>

## 13. RNA editing

Cells can also chemically rewrite individual RNA letters *after* transcription, while the DNA stays unchanged:

- **A-to-I editing (by ADAR enzymes):** Converts `A` to inosine (`I`) inside double-stranded RNA (especially millions of paired *Alu* repeats) to tag self-RNA so the immune system doesn't attack it. Because sequencers and ribosomes read `I` as **`G`**, **unfiltered RNA-seq variant callers flag tens of thousands of fake `A→G` "mutations" that don't exist in DNA!** Occasionally ADAR intentionally edits a coding base (like the brain *GRIA2* ion channel, where editing is essential for survival).
- **C-to-U editing (by APOBEC1):** Classic example — in the intestine, editing turns one codon of *APOB* mRNA into a stop codon, making a short protein (ApoB48), while the unedited liver makes full-length ApoB100 from the exact same DNA.

## 14. Other RNAs, briefly

mRNAs aren't the only RNAs that get processed:
- **Ribosomal RNAs (rRNAs)** are carved from a long precursor and chemically modified at ~200 spots guided by tiny **snoRNAs** — many of which live *inside the introns of other genes* (more proof introns aren't mere junk!).
- **Transfer RNAs (tRNAs)** get trimmed at both ends and receive a non-templated **`CCA`** tail where amino acids attach.
- Ancient **self-splicing introns** (Group I and Group II) cut themselves out with no spliceosome at all — the evolutionary ancestors of modern splicing.

---

## Common misconceptions

| What people think | What's actually true |
|---|---|
| Introns are useless junk | Introns host regulatory switches, snoRNAs/miRNAs, and leave EJC marks critical for mRNA quality control |
| A synonymous coding mutation is always harmless | It leaves the amino-acid table alone, yet can destroy a splicing enhancer and delete a whole exon (as in *SMN2* / SMA) |
| You can find splice sites reliably by searching for `GU…AG` | There are ~100 million `GU` pairs in human DNA; splicing requires context and regulatory factors (a learning problem, not a regex) |
| Breaking a splice donor causes the intron to stay in the mRNA | In humans, exon definition means the **upstream exon gets skipped**; intron retention is what happens in yeast |
| The spliceosome is a protein enzyme | Its catalytic core is **RNA** (a ribozyme); the ~150 proteins act as scaffolds, motors, and proofreaders |
| A premature stop codon always gives a truncated protein | Stops >50–55 nt before the last exon junction trigger **NMD**, destroying the mRNA so almost no protein is made |
| Every transcript in GENCODE makes a major protein | Many annotated isoforms are low-abundance, tissue-specific, or deliberate NMD targets |
| Splicing happens after transcription finishes | Most splicing happens *co-transcriptionally* while Pol II is still transcribing |

## Worked example: one synonymous base, and a disease

Spinal muscular atrophy (SMA) occurs when a person loses both copies of the gene ***SMN1***. Everyone still carries a nearly identical backup copy called ***SMN2*** that encodes the *exact same protein* — yet *SMN2* fails to rescue them. Why?

1. **One "silent" letter:** *SMN2* has a single `C→T` change inside Exon 7 (`c.840C>T`) that changes codon `TTC` to `TTT` — both mean phenylalanine. A naive protein-level filter calls it `synonymous_variant` and ignores it.
2. **Broken splicing enhancer:** That single letter sits inside an exonic enhancer needed to recognise weak, tiny Exon 7 (54 bp). Breaking the enhancer causes **80–90% of *SMN2* transcripts to skip Exon 7**.
3. **Unstable protein:** Skipping 54 bases (a multiple of 3) keeps the reading frame intact and hits a stop in the final exon — escaping NMD — yet the missing exon leaves the protein unstable and rapidly degraded. Only 10–20% of *SMN2* output is usable, which is why patients with more *SMN2* copies have milder disease.
4. **The drug fix (nusinersen):** A short antisense oligonucleotide (ASO) binds and blocks a nearby intronic silencer, forcing the spliceosome to include Exon 7 again — restoring full-length protein without editing a single base of DNA!

## Connections

- **Back to:** [Ch 05](05-transcription.md) (Pol II's CTD tail recruits processing factors on the fly); [Ch 01 §5](../part-00-orientation/01-chemistry-and-cell-primer.md) (weak signals and statistical specificity).
- **Forward to:** [Ch 07](07-genetic-code-and-translation.md) (translating mature mRNA); [Ch 24](../part-04-gene-regulation/24-rna-based-regulation.md) (RNA-based regulation); [Ch 44](../part-09-genomics/44-annotation.md) & [Ch 47](../part-10-functional-genomics/47-rna-seq.md) (quantifying isoforms and PSI in RNA-seq); [Ch 55](../part-11-human-and-statistical-genomics/55-clinical-variant-interpretation.md) (clinical splice-variant interpretation).

## Check yourself

**1. Splicing makes as many RNA bonds as it breaks, so chemically it's near break-even. Why does the spliceosome burn ATP at eight separate steps?**

<details><summary>Answer</summary>

For **fidelity and one-way ordering**, not to power the chemical cut. Each ATP-driven step acts as a proofreading checkpoint that lets properly paired splice sites move forward while discarding weak decoys.

</details>

**2. A mutation destroys the 5′ splice donor of intron 4 in a human gene. What happens to the mRNA — and how would that differ in yeast?**

<details><summary>Answer</summary>

In humans, **Exon 4 is skipped** (Exon 3 stitches directly to Exon 5) because human cells recognise short exons across exon boundaries (**exon definition**). In yeast, where introns are short, recognition spans the intron — so the usual result is **intron retention**.

</details>

**3. A 12-exon gene has a premature stop mutation in Exon 4 in one patient, and in Exon 12 (the final exon) in another. Which destroys the mRNA, and which makes a truncated protein?**

<details><summary>Answer</summary>

The Exon 4 stop sits far upstream of the final exon junction, leaving exon-junction bookmarks behind and triggering **NMD** → mRNA destroyed, clean loss of function. The Exon 12 stop sits in the last exon with no downstream junctions left, so it **escapes NMD** and produces a truncated protein (which can act dominant-negatively).

</details>

**4. Running a variant caller directly on human RNA-seq reads flags ~40,000 `A→G` variants missing from DNA, clustered inside inverted repeats in introns and 3′ UTRs. What are they?**

<details><summary>Answer</summary>

**A-to-I RNA editing by ADAR**, not DNA mutations. ADAR edits adenosines in double-stranded RNA (especially paired inverted *Alu* repeats) into inosine, which sequencing reads as `G`. Pipelines must filter known RNA-editing sites before calling DNA variants from RNA.

</details>

**5. Standard poly(A)-selected RNA-seq of rapidly dividing cells shows near-zero expression of histone genes. Why?**

<details><summary>Answer</summary>

It's a **library-prep artefact**, not biology. Replication-dependent histone mRNAs end in a stem-loop and carry **no poly(A) tail**, so poly(A)-capture kits miss them completely. Measuring them requires ribo-depletion instead of poly(A) selection.

</details>
