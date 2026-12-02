# 08 — Proteins, and what genes actually do

> **Before this:** [Ch 01](../part-00-orientation/01-chemistry-and-cell-primer.md) · [Ch 06](06-rna-processing.md) · [Ch 07](07-genetic-code-and-translation.md) · **Time:** ~25 min

Chapter 07 finished with a string of amino acids leaving a ribosome. That string isn't a working machine yet — it has to fold into a 3D surface, get chemically switched on or off, and eventually be recycled. By the end of this chapter, you'll also see why the everyday word **"gene"** breaks down under real biology, how mutations cause disease through **loss, gain, or poisoning**, and what modern AI tools like **AlphaFold** can (and cannot!) tell you.

## What you'll be able to do

- Group the **20 amino acids** by simple chemical behaviour and predict why mutations inside a protein's **buried core** usually hurt far more than mutations on its surface
- Distinguish the **four levels of protein structure** and explain why sequence specifies 3D shape (with chaperones preventing clumping, not supplying a blueprint)
- Map **domains, families, and motifs** onto clean programming concepts
- Explain how **post-translational modifications** (like phosphorylation) and **regulated degradation** control protein activity and response speed
- Explain why **"gene"** is an annotation label rather than a neat physical object
- Distinguish **loss-of-function**, **gain-of-function**, and **dominant-negative** mutations — and spot when a single missense change is worse than deleting the whole gene
- State clearly what **AI structure predictors (AlphaFold2/3)** *do* give you and what they *don't* (especially for missense variant effects!)

## The core idea

A protein is a **1D string that folds into a 3D working surface**. Everything a protein does — catalysing reactions, binding partners, opening channels, regulating DNA — happens through the shape and chemistry of its surface.

That means **DNA encodes 3D machines indirectly, by encoding 1D strings.** Even better (and trickier for Bio-ML): the string isn't the end of the story. After synthesis, cells attach reversible chemical switches, assemble chains into multi-part complexes, leave ~1/3 of human proteins partially floppy (**disordered**) on purpose, and continuously destroy and rebuild proteins on tight schedules.

---

## 1. Twenty side chains

All 20 amino acids share the same backbone; they differ only in their **side chain**, which falls into six intuitive buckets:

![The 20 genetically encoded amino acids organised by side-chain chemistry (nonpolar aliphatic, aromatic, polar uncharged, positively charged basic, negatively charged acidic, and structural specialists Gly, Pro, and Cys).](../figures/fig-08b-amino-acid-classes.svg)

| Group | Members | What it does |
|---|---|---|
| **Hydrophobic (greasy)** | Ala, Val, Leu, Ile, Met | Hides inside the folded core away from water |
| **Aromatic (bulky rings)** | Phe, Trp, Tyr | Packs tightly in the core; Tyr is also a key phosphorylation switch |
| **Polar (water-friendly)** | Ser, Thr, Asn, Gln | Sits on surfaces; Ser and Thr are the main phosphorylation switches |
| **Acidic (negative charge)** | Asp (D), Glu (E) | Negative at cell pH; catalysis, metal binding, salt bridges |
| **Basic (positive charge)** | Lys (K), Arg (R), His (H) | Positive at cell pH; binds negatively charged DNA; Lys carries many regulatory tags |
| **Structural specialists** | **Gly, Pro, Cys** | **Gly** = tiny, fits tight turns; **Pro** = rigid kink that breaks helices; **Cys** = forms strong covalent **disulfide** cross-links (mostly in secreted/outer proteins) |

<details class="under-the-hood"><summary>Under the hood: histidine's catalytic pKa and selenocysteine</summary>

**Histidine** has a side-chain $\text{p}K_a \approx 6.0$ (right near cell pH 7.4), letting it effortlessly donate or grab protons during catalysis — which is why mutating an active-site histidine (like in the Ser–His–Asp catalytic triad) almost always kills enzyme activity. (Asp/Glu $\text{p}K_a \approx 3.9/4.3$; Lys/Arg $\approx 10.5/12.5$.) The 21st amino acid, **selenocysteine**, is inserted at special recoded `UGA` stops ([Ch 07](07-genetic-code-and-translation.md)).

</details>

## 2. Four levels

![Tertiary fold of a globular protein in ribbon representation: α-helices (teal), β-strands assembled into a central sheet (amber), connecting loops (slate), and a bound small-molecule ligand (coral) nestled inside the active-site pocket.](../figures/art-08-protein-folding.png)

| Level | Plain-English meaning |
|---|---|
| **Primary** | The 1D amino-acid sequence |
| **Secondary** | Local repeating shapes: spiral **α-helices**, flat **β-sheets**, and turns |
| **Tertiary** | The full 3D fold of one chain (greasy core inside, polar shell outside) |
| **Quaternary** | Multiple folded chains assembled into one working complex |

Two practical Bio-ML rules fall right out of this:
- **Core vs. surface:** Putting a charged or oversized amino acid into a protein's tightly packed greasy **core** usually collapses the fold; changing an exposed **surface** residue often does nothing.
- **Complexes can be poisoned:** If a protein works in a multi-subunit (**quaternary**) complex, one defective copy can wreck the healthy copies bound to it (§10).

<details class="under-the-hood"><summary>Under the hood: secondary-structure geometry and amphipathic periodicity</summary>

- **α-helix:** Right-handed coil, 3.6 residues/turn, 1.5 Å rise/residue, stabilised by internal `i → i+4` backbone H-bonds. Because 3.6 isn't an integer, putting greasy residues every 3–4 positions creates an **amphipathic helix** (one greasy face, one water-loving face — period ~3.6, or 3.5 in coiled coils).
- **β-sheet:** Extended strands (~3.4 Å/residue) H-bonded sideways, with side chains alternating up and down (amphipathic period = 2). Early bioinformatics detected helices and strands straight from Fourier periodicity of hydrophobicity vectors!

</details>

## 3. Anfinsen, Levinthal, chaperones

How does a floppy string find one exact 3D shape in milliseconds instead of wandering forever through astronomical possibilities?

![Three-dimensional protein-folding energy funnel: diverse unfolded polypeptide chains at the wide high-entropy rim descend a rugged free-energy landscape — occasionally pausing in local kinetic traps rescued by chaperones — to settle into the single compact native fold at the deep narrow minimum.](../figures/art-08-folding-funnel.png)

1. **Sequence encodes the shape (Anfinsen's principle):** Unfold a simple protein in a test tube and it snaps right back to its working shape on its own — all folding instructions live in the sequence.
2. **A folding funnel guides it downhill (Levinthal's paradox):** A protein doesn't test every possible 3D shape randomly (which would take far longer than the age of the universe). Instead, local helices and native contacts lock in quickly and bias the chain smoothly downhill toward its native fold.
3. **Chaperones prevent clumping, not folding:** Inside a crowded cell, half-folded proteins with exposed greasy patches easily stick to neighbours and clump. **Chaperones** (like Hsp70 or barrel-shaped cages like GroEL) shield exposed patches so the chain gets safe chances to fold itself — they add **zero structural instructions**.

<details class="under-the-hood"><summary>Under the hood: Levinthal's calculation</summary>

With just 3 shapes per residue for a tiny 100-residue protein, there are $3^{100} \approx 5 \times 10^{47}$ conformations. Even sampling at $10^{-13}\text{ s}$ per state would take $\sim 1.6 \times 10^{27}$ years — against a universe $1.4 \times 10^{10}$ years old! Real proteins fold in microseconds to seconds because the energy landscape is funnelled.

</details>

## 4. Domains, families, motifs

Large proteins are modular — built by snapping reusable pieces together over evolution:

| Biological term | Programming analogy | How bioinformatics detects it |
|---|---|---|
| **Domain** | A reusable **library module** (~100–250 residues that folds and works independently) | Profile HMMs (**Pfam**), 3D structural search |
| **Family** | All **descendants** of one ancestral module across species or genes | Sequence/HMM search, phylogenetics ([Ch 34](../part-07-molecular-evolution/34-phylogenetics.md)) |
| **Motif** | A tiny **3–10 residue address tag** (nuclear-import label, destruction tag) | Short pattern / regex (e.g., PROSITE) |

Evolution rarely invents brand-new domains from scratch; it **shuffles existing domains** into new combinations (mixing and matching binding modules with catalytic modules), while fast-evolving short **motifs** rewire where proteins go and what they talk to.

<details class="under-the-hood"><summary>Under the hood: exon-phase symmetry in domain shuffling</summary>

Introns sit either between codons (phase 0) or inside them (phases 1 and 2). A domain encoded by exons flanked by matching intron phases (`0–0`, `1–1`, `2–2`) can be copied or dropped into another gene's intron without causing a frameshift — leaving an evolutionary signature of phase-symmetric shuffled domains (such as the mosaic of fibronectin, EGF, kringle, and protease domains in tissue plasminogen activator).

</details>

## 5. What the surface does

![The four hierarchical levels of protein structure and how mutations map to distinct functional mechanisms: loss of function (haploinsufficiency), dominant negative poisoning of multimers, and gain of function.](../figures/fig-08-protein-levels-and-effects.svg)

Three surface concepts explain most protein biology:
- **Active sites:** Small, tightly conserved pockets where amino acids distant in the 1D string come together in 3D to speed up reactions (by stabilising the strained high-energy transition state). Mapping evolutionary conservation onto a 3D structure lights up the active site immediately!
- **Binding hotspots:** Even across a huge protein–protein contact surface, just a handful of **hotspot** residues supply most of the binding glue — explaining why most interface mutations do little while a few abolish binding completely.
- **Allostery (remote control):** A molecule binds at *one* spot on a protein and shifts the protein's shape to dial activity up or down at a *different* spot (like haemoglobin picking up oxygen smoothly in lungs and dropping it in tissues). **Allostery is the "second input port"** that makes cellular signalling and feedback circuits possible.

## 6. Post-translational modification: the mutable layer

A protein's amino-acid string is fixed when it leaves the ribosome, **but its chemistry keeps changing in real time.** Enzymes reversibly attach and strip small tags — **post-translational modifications (PTMs)** — that act like fast biological switches:

| Modification | Where it attaches | What it does |
|---|---|---|
| **Phosphorylation** | Ser, Thr, Tyr | Adds a strong **−2 negative charge**; the cell's #1 on/off switch (written by **kinases**, erased by **phosphatases**) |
| **Acetylation** | Lys | Neutralises a positive charge — loosens histone grip on DNA ([Ch 23](../part-04-gene-regulation/23-chromatin-and-epigenetics.md)) |
| **Methylation** | Lys, Arg | Changes shape/binding without changing charge (0–3 methyls on Lys = a multi-state tag) |
| **Ubiquitination** | Lys | Attaches a small protein tag that routes targets for **shredding** or **signalling** (§7) |
| **Glycosylation** | Asn, Ser, Thr | Adds sugar chains onto secreted/surface proteins for stability and cell-identity tags (like ABO blood groups — built by enzymes, not directly DNA-encoded!) |

<details class="under-the-hood"><summary>Under the hood: phosphorylation scale and structural modifications</summary>

Humans encode **~518 protein kinases** and ~200 phosphatases; roughly **86% of phosphorylation is on Ser, 12% on Thr, and 2% on Tyr**. Some PTMs are permanent structural fixes rather than switches: collagen requires vitamin-C-dependent hydroxylation of its prolines to stay stable at body temperature (vitamin C deficiency → scurvy).

</details>

## 7. Degradation, and the two-sided ledger

Cells don't just build proteins — they actively shred old or damaged ones using the **ubiquitin–proteasome system**:

![Cutaway structural illustration of the 26S proteasome: a misfolded protein tagged with a chain of gold ubiquitin spheres enters the upper 19S regulatory cap (amber), is unfolded and threaded through the four-ring 20S catalytic barrel (teal/slate), and emerges below as short cleaved peptides.](../figures/art-08-proteasome-autophagy.png)

```mermaid
graph LR
    P["target protein"] -->|"E3 ligase recognises target"| UB["ubiquitin chain attached"]
    UB -->|"K48 chain"| PR["26S proteasome<br/>unfold &amp; shred"]
    UB -->|"K63 chain"| SIG["signalling / DNA repair<br/><i>not</i> destroyed"]
    PR --> AA["amino acids recycled"]
```

Hundreds of specialist **E3 ligases** choose *which* protein gets tagged, and the chain's linkage type chooses its fate (**K48** → shred inside the barrel-shaped **proteasome**; **K63** → signalling/repair).

Two simple, rock-solid rules govern protein levels:
1. **Abundance = production ÷ breakdown.** Cutting a protein's stability in half cuts its level in half even if transcription never changes!
2. **Breakdown speed sets response time.** A protein with a 20-hour half-life *cannot* drop fast even if you shut transcription off instantly — you still have to wait for existing copies to clear. That is why fast-acting switches (cell-cycle regulators, transcription factors) have half-lives of just minutes and pay for speed with constant turnover.

<details class="under-the-hood"><summary>Under the hood: protein turnover differential equation</summary>

If protein $P$ is synthesised at rate $s$ and degraded at rate $k$:

$$\frac{dP}{dt} = s - kP$$

- **Steady state ($dP/dt = 0$):** $P^* = s / k$.
- **Response half-time:** $t_{1/2} = \ln(2) / k$ — depends *only* on degradation rate $k$, never on synthesis rate $s$! Measured mammalian protein half-lives range from minutes (cyclins) to years (eye-lens crystallins), with a typical median of ~10–20 hours. Short destruction tags (**degrons**) set each protein's $k$.

</details>

## 8. When folding fails

Misfolding causes disease in three distinct patterns:
- **Loss by premature disposal:** In cystic fibrosis (*CFTR* ΔF508), the mutant channel folds slightly too slowly, so cellular quality control shreds it before it reaches the membrane. Modern drugs stabilise its fold so it survives the trip and prop the channel open.
- **Toxic clumping (both loss + toxic gain):** In α1-antitrypsin deficiency (*SERPINA1* Z allele), misfolded protein clumps inside liver cells (causing liver cirrhosis — toxic gain) *and* fails to reach the lungs (causing emphysema — loss of function).
- **Self-propagating aggregates (amyloids & prions):** Misfolded fibril clumps drive Alzheimer's, Parkinson's, and Huntington's; in **prion** diseases, the misfolded 3D shape directly converts healthy copies into misfolded copies — transmitting pathology purely by shape, not DNA sequence.

## 9. So what, exactly, is a gene?

Early genetics taught a tidy slogan: **"one gene → one protein."** Real genomics broke every piece of it:
- **Alternative splicing** turns ~20,000 protein-coding loci into hundreds of thousands of transcripts.
- **Non-coding RNA genes** (lncRNAs, tRNAs, miRNAs, etc.) outnumber protein-coding genes **~3 to 1** and never make protein.
- **Nested & overlapping genes** live inside other genes' introns or on opposite strands.
- **Distant enhancers** controlling a gene can sit inside a completely different gene tens of kilobases away.
- **RNA editing** changes the mature message so it doesn't even match the genomic DNA.

> **Practical definition for Bio-ML:** **A gene is a database annotation, not a neat physical object.** It is a curated index grouping related transcripts under one ID — which is why coordinates and gene boundaries shift slightly between database releases ([Ch 44](../part-09-genomics/44-annotation.md)). Always track *which genome build and annotation version* your dataset uses!

## 10. Loss, gain, and poison

Nearly every coding genetic disease works through one of **three functional mechanisms** ([Ch 10](../part-02-transmission-genetics/10-mendelian-inheritance.md), [Ch 55](../part-11-human-and-statistical-genomics/55-clinical-variant-interpretation.md)):

1. **Loss of function (LoF):** Less or no working protein (deletions, frameshifts, early NMD stops, fold-destroying missense).
   - Usually **recessive** — not because the good copy works twice as hard, but because **50% of normal enzyme is usually enough** to keep a pathway running.
   - When 50% is *not* enough (dosage-sensitive transcription factors or structural complexes — roughly ~3,000 human genes), LoF becomes dominant: **haploinsufficiency**.
2. **Gain of function (GoF):** The mutant protein gets stuck permanently ON, does something brand new, or turns toxic (usually **dominant**).
3. **Dominant negative ("poison"):** In a multi-subunit complex, the defective protein still joins the assembly and **ruins the healthy subunits** made by the normal copy!

```mermaid
graph TD
    Q0["Missense variant is <b>more severe</b><br/>than deleting the whole gene"]
    Q0 --> A["Mechanism is <b>not</b> simple loss of function"]
    A --> B{"Does the protein work<br/>in a multi-subunit complex?"}
    B -->|yes| DN["<b>Dominant negative</b><br/>mutant subunit poisons<br/>healthy subunits"]
    B -->|no| GOF["<b>Gain of function</b><br/>stuck ON, new activity,<br/>or toxic clump"]
    Q0 --> C["Warning: a truncating variant<br/>may actually be <b>benign</b> here!"]
```

**Huge Bio-ML & clinical payoff:** A truncating/frameshift variant is only strong evidence of disease **if loss of function causes disease in that gene.** In gain-of-function or dominant-negative genes, losing the whole allele can be harmless!

<details class="under-the-hood"><summary>Under the hood: classical Muller names and pathway buffering</summary>

H. J. Muller (1932) named complete LoF **amorph**, partial LoF **hypomorph**, novel GoF **neomorph**, and dominant-negative **antimorph**. Kacser & Burns showed mathematically that metabolic flux saturates across multi-enzyme pathways (small flux-control coefficients per enzyme), making recessivity an automatic by-product of pathway kinetics. Population databases like **gnomAD** spot haploinsufficient genes directly by counting how strongly missing LoF variants are depleted in healthy humans.

</details>

## 11. Structure prediction, and what changed

For decades, solving one protein's 3D structure took months or years of lab work. **AlphaFold2** (2020) — followed by **AlphaFold 3**, ESMFold, Boltz, and Chai — turned structure prediction into a fast computed annotation covering >200 million proteins (and now complexes with DNA, RNA, and small molecules).

For Bio-ML functional competency, know **exactly what predicted structures are great for and where people misuse them**:

| What AlphaFold gives you | What it does NOT give you |
|---|---|
| Accurate 3D model of the dominant folded state | All **conformational states** (moving switches/allostery) |
| Clean domain boundaries & fold family | **Biological function** (shape narrows possibilities; it doesn't prove what a protein does) |
| Per-residue confidence (**pLDDT**) & domain-packing confidence (**PAE**) — **low pLDDT often flags real intrinsic disorder**, not model failure! | Reliable **point-mutation / missense impact**! |
| Great context: buried core vs. surface vs. active pocket | Folding dynamics or stability change ($\Delta\Delta G$) |

> **Do not misuse AlphaFold as a missense variant predictor!** Because it predicts the native fold of a sequence family, feeding in a disease-causing point mutation almost always returns the exact same wild-type fold with high confidence. Use predicted structures for **3D context** (core vs. surface, active site, interface), and use dedicated variant-effect models or lab assays to score mutation impact!

Note two more practical limits: predictions weaken when a protein has few evolutionary cousins (shallow multiple sequence alignments), and **~1/3 of human proteins contain long intrinsically disordered regions** whose functional state *is* being flexible and unfolded.

---

## Common misconceptions

| What people think | What's actually true |
|---|---|
| One gene makes one protein | Splicing + PTMs turn ~20,000 coding genes into hundreds of thousands of transcripts and even more functional protein forms |
| Chaperones tell a protein how to fold | Chaperones carry no blueprint — they prevent clumping so the sequence can fold itself |
| Every protein has a rigid 3D shape | Roughly 1/3 of human proteins have long disordered regions where flexibility *is* the function |
| Protein abundance is controlled mainly by transcription | Level = production ÷ degradation; stability alone sets how fast levels can respond |
| A truncating mutation is always worse than a missense mutation | Only for loss-of-function genes! In dominant-negative or gain-of-function genes, a missense can be lethal while a deletion is mild or benign |
| Loss of function is recessive because the good copy doubles its output | The intact allele usually keeps running at 50% — and 50% is normally enough |
| AlphaFold predicts whether a point mutation breaks a protein | It predicts dominant native folds, not mutation stability changes — it routinely folds harmful missense variants right back into the wild-type shape |

## Worked example: why a missense can be worse than a deletion

Type I collagen — the structural rope holding bones together — is a tight triple helix containing **two α1 chains** (from *COL1A1*) and one α2 chain. Every 3rd amino acid must be tiny **glycine** (`Gly-X-Y`) because nothing larger fits inside the cramped centre of the rope.

Compare two heterozygous mutations in *COL1A1* (one healthy allele, one mutant allele):

- **Mutation A — early frameshift (destroyed by NMD):** Zero mutant chains are made. The cell makes **50% as many collagen ropes**, and **every single rope is structurally perfect**. Result: **mild** brittle-bone disease (OI type I).
- **Mutation B — single missense replacing one Gly with Ser:** The mutant allele makes full-length defective chains (50% of the α1 pool). Because every collagen rope grabs **two** α1 chains at random:
  - Chance both chains are healthy = $\frac{1}{2} \times \frac{1}{2} = \mathbf{25\%}$
  - Chance the rope has **at least one defective chain** = $\mathbf{75\%}$ poisoned!

Worse still, defective ropes jam fibril assembly — driving usable collagen far below 25% and causing **severe or lethal** bone disease!

**General intuition for any complex with $n$ copies of a subunit:** a heterozygote poisons $1 - (1/2)^n$ of all complexes — **75%** for a dimer ($n=2$), **87.5%** for a trimer ($n=3$), **93.75%** for a tetramer ($n=4$). Whenever a missense variant is far worse than deleting the entire gene, suspect **dominant-negative poisoning** (if it works in a complex) or **gain of function**.

## Connections

- **Back to:** [Ch 01](../part-00-orientation/01-chemistry-and-cell-primer.md) (hydrophobic folding); [Ch 06](06-rna-processing.md) (alternative splicing & NMD); [Ch 07](07-genetic-code-and-translation.md) (translation & codon mutations).
- **Forward to:** [Ch 10](../part-02-transmission-genetics/10-mendelian-inheritance.md)–[Ch 11](../part-02-transmission-genetics/11-beyond-mendel.md) (dominance explained mechanistically); [Ch 23](../part-04-gene-regulation/23-chromatin-and-epigenetics.md) (histone PTMs); [Ch 44](../part-09-genomics/44-annotation.md) (gene annotation); [Ch 55](../part-11-human-and-statistical-genomics/55-clinical-variant-interpretation.md) (clinical variant interpretation); **ML Unit 13** (3D protein geometry & EGNNs).

## Check yourself

**1. Why is a loss-of-function mutation usually recessive — and what makes certain genes exceptions (haploinsufficient)?**

<details><summary>Answer</summary>

Not because the healthy allele doubles its output — usually it stays at 50%, and 50% of normal enzyme activity is enough to keep cellular pathways running smoothly. **Haploinsufficient** exceptions (~3,000 human genes) are dosage-sensitive genes (like key transcription factors or stoichiometric structural subunits) where 50% isn't enough, making loss of one copy dominant.

</details>

**2. In a disease gene, missense mutations cause severe illness while deleting the entire gene causes almost no symptoms. What mechanism is at work, and what does that mean for a frameshift found in a patient?**

<details><summary>Answer</summary>

The mechanism is **not** loss of function (since having zero protein from that allele is harmless). The missense mutations must act by **gain of function** or **dominant-negative poisoning**. Therefore, a frameshift (which mimics a deletion via NMD) is likely **benign** — showing why blindly treating every frameshift as pathogenic is a major clinical mistake.

</details>

**3. A protein has a 20-hour half-life. Can a cell cut its level in half within 30 minutes just by shutting off transcription?**

<details><summary>Answer</summary>

**No.** Even with zero new synthesis, existing molecules take 20 hours to drop by half. Dropping levels within 30 minutes requires **active degradation** (tagging the protein with K48-ubiquitin for the proteasome) — which is why fast-responding signalling proteins have short half-lives.

</details>

**4. You run AlphaFold on a patient's missense mutation and get back a high-confidence (high pLDDT) structure looking identical to wild type. Does that prove the variant is benign?**

<details><summary>Answer</summary>

**No!** AlphaFold predicts the dominant native fold of a protein family and is not trained to measure mutation stability changes — it routinely snaps disease-causing missense mutations straight back onto the wild-type fold. Use the structure to check **where** the residue sits (buried core, active pocket, binding interface), not as a direct benign/pathogenic verdict.

</details>

**5. Why is a "gene" better thought of as a database annotation than a neat physical stretch of DNA?**

<details><summary>Answer</summary>

Because real loci overlap, nest inside other genes' introns, produce many alternatively spliced isoforms, use distant enhancers inside neighbouring genes, and include ~3× more non-coding RNA genes than protein-coding ones. No single physical start/stop rule covers all of those cleanly — so a "gene" is a curated index grouping transcripts under one name, tied to a specific build and annotation release.

</details>
