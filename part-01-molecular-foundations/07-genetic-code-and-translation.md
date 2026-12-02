# 07 — The genetic code and translation

> **Before this:** [Ch 05](05-transcription.md) · [Ch 06](06-rna-processing.md) · [Ch 01 §5](../part-00-orientation/01-chemistry-and-cell-primer.md) · **Time:** ~20 min

## What you'll be able to do

- Explain why the genetic code uses **triplets (64 codons → 20 amino acids + stop)** with no punctuation, and why any double-stranded DNA has **six possible reading frames**
- Explain **wobble pairing** conceptually — why third-codon-position changes are usually synonymous
- Explain why the genetic code is unusually **error-tolerant** (and why 2nd-position codon changes hurt most)
- Recognise when the **standard translation table breaks** (especially mitochondrial genes) so you always configure bioinformatics tools properly
- Explain where translation accuracy actually lives (**20 aminoacyl-tRNA synthetases**, not the ribosome!)
- Contrast **bacterial** (Shine–Dalgarno, multi-gene operons) vs. **eukaryotic** (5′ cap scanning + Kozak, single-gene mRNAs) translation initiation
- Classify coding mutations (**synonymous, missense, nonsense, stop-loss, frameshift**) and explain why **synonymous does not mean silent**

## The core idea

Translation is a decoder with tough engineering constraints: **4 input letters, 20 output amino acids, no separators between words, and no way to resync if it loses its count.**

Almost everything about the genetic code falls out of that setup:
- **Triplets ($4^3 = 64$):** Two letters only give 16 combinations (too few for 20 amino acids); three give 64, making the code **redundant (degenerate)** — multiple codons map to the same amino acid, though no codon is ever ambiguous.
- **No punctuation:** Once the start position is locked in, the ribosome simply counts in threes — which is why inserting or deleting 1 base scrambles everything downstream (**frameshift**), while substituting 1 base often does little harm.
- **Error-tolerant layout:** The codon table isn't random — the most frequent typos usually yield the exact same amino acid or a chemically similar one.

---

## 1. Why triplets, and what 64 → 20 costs

Sixty-one codons specify the **20 amino acids** (ranging from 1 codon each for Met and Trp up to 6 each for Leu, Ser, and Arg), and **3 codons** (`UAA`, `UAG`, `UGA`) signal **STOP**.

```
          ┌──────────────────── second position ────────────────────┐
  first   │     U            C            A            G           │  third
 ─────────┼─────────────────────────────────────────────────────────┼────────
          │  UUU  Phe     UCU  Ser     UAU  Tyr     UGU  Cys        │   U
    U     │  UUC  Phe     UCC  Ser     UAC  Tyr     UGC  Cys        │   C
          │  UUA  Leu     UCA  Ser     UAA  STOP    UGA  STOP       │   A
          │  UUG  Leu     UCG  Ser     UAG  STOP    UGG  Trp        │   G
 ─────────┼─────────────────────────────────────────────────────────┼────────
          │  CUU  Leu     CCU  Pro     CAU  His     CGU  Arg        │   U
    C     │  CUC  Leu     CCC  Pro     CAC  His     CGC  Arg        │   C
          │  CUA  Leu     CCA  Pro     CAA  Gln     CGA  Arg        │   A
          │  CUG  Leu     CCG  Pro     CAG  Gln     CGG  Arg        │   G
 ─────────┼─────────────────────────────────────────────────────────┼────────
          │  AUU  Ile     ACU  Thr     AAU  Asn     AGU  Ser        │   U
    A     │  AUC  Ile     ACC  Thr     AAC  Asn     AGC  Ser        │   C
          │  AUA  Ile     ACA  Thr     AAA  Lys     AGA  Arg        │   A
          │  AUG  Met ◄   ACG  Thr     AAG  Lys     AGG  Arg        │   G
 ─────────┼─────────────────────────────────────────────────────────┼────────
          │  GUU  Val     GCU  Ala     GAU  Asp     GGU  Gly        │   U
    G     │  GUC  Val     GCC  Ala     GAC  Asp     GGC  Gly        │   C
          │  GUA  Val     GCA  Ala     GAA  Glu     GGA  Gly        │   A
          │  GUG  Val     GCG  Ala     GAG  Glu     GGG  Gly        │   G
 ─────────┴─────────────────────────────────────────────────────────┴────────
   ◄ AUG is both methionine and the standard start codon.
```

Three key properties: **non-overlapping** (each base belongs to only one codon), **unpunctuated** (strictly counted in threes from the start), and **near-universal** across life (so you can express a human gene inside bacteria — with minor exceptions in §5).

<details class="under-the-hood"><summary>Under the hood: degeneracy breakdown and Crick's comma-free code</summary>

- **Degeneracy counts:** 6 codons (Leu, Ser, Arg); 4 codons (Ala, Gly, Pro, Thr, Val); 3 (Ile); 2 (Phe, Tyr, Cys, His, Gln, Asn, Lys, Asp, Glu); 1 (Met, Trp) → $3(6)+5(4)+3+9(2)+2(1) = 61$ sense codons.
- **Historical cautionary tale:** In 1957 Crick and colleagues proposed a mathematically elegant "comma-free" code where out-of-frame triplets could never form valid codons — which happened to allow *exactly* 20 words. Nirenberg and Matthaei's 1961 experiment proved nature ignored it: `UUU` encodes phenylalanine, and `UUU` is forbidden in any comma-free code.

</details>

## 2. Reading frames

Any stretch of double-stranded DNA can be read in **six reading frames** — 3 starting offsets on the forward strand, and 3 offsets on the reverse complement:

<div class="step-walkthrough" data-walkthrough="translation-elongation"></div>

![Ribosomal translation elongation across the A, P, and E sites, reading-frame shifts caused by single-base insertions, and wobble base-pairing at the third codon position explaining why the 64-codon genetic code tolerates synonymous third-base changes.](../figures/fig-07-translation-ribosome.svg)

```
top  5'-GACATGGCTAGCAAGGAGTTC-3'
 +1     GAC ATG GCT AGC AAG GAG TTC      Asp Met Ala Ser Lys Glu Phe   ← open frame with ATG!
 +2     G · ACA TGG CTA GCA AGG AGT tc       Thr Trp Leu Ala Arg Ser
 +3     GA · CAT GGC TAG CAA GGA GTT c       His Gly *** Gln Gly Val   ← hits STOP immediately
(plus 3 more frames on the reverse complement: -1, -2, -3)
```

Notice how software finds genes (**open reading frames, or ORFs**): in random DNA, 3 out of 64 codons are stops — meaning random sequence hits a stop roughly **every ~21 codons** on average. A long uninterrupted stretch of 100+ codons without a stop is almost certainly a real coding gene in bacteria (though in humans, exons are chopped up by introns, so gene finders need splicing models too; [Ch 44](../part-09-genomics/44-annotation.md)).

## 3. Wobble: why the third base is cheap

Look back at the codon table: in many blocks, changing the **third letter** leaves the amino acid completely unchanged. Why specifically the third?

![Transfer RNA cloverleaf architecture (separating the 3′-CCA amino-acid acceptor stem from the anticodon loop), third-position wobble pairing rules (including three-way inosine recognition), and aminoacyl-tRNA synthetase fidelity.](../figures/fig-07b-trna-wobble.svg)

Inside the ribosome, each mRNA codon pairs with a 3-letter **anticodon** on a **transfer RNA (tRNA)** carrying an amino acid. The ribosome checks positions **1 and 2** strictly for exact Watson–Crick pairing, but leaves **position 3** slightly loose — allowing flexible **wobble pairing** where a single tRNA can recognise 2 or 3 different codons ending in different letters!

Because of wobble, cells don't need 61 different tRNAs (the theoretical minimum is ~31; human mitochondria get by with just 22). And computationally, wobble is why 3rd-codon positions evolve much faster than 1st/2nd positions — powering the **`dN/dS` evolutionary selection tests** you will use in [Ch 33](../part-07-molecular-evolution/33-neutral-theory-and-selection-tests.md) and protein language models!

<details class="under-the-hood"><summary>Under the hood: Crick's wobble pairing table</summary>

Anticodon position 34 pairs antiparallel with codon position 3:

| Anticodon base 34 | Pairs with codon base 3 |
|---|---|
| `C` | `G` |
| `A` | `U` |
| `U` | `A`, **`G`** |
| `G` | `C`, **`U`** |
| **`I`** (inosine, modified A) | `U`, `C`, **`A`** |

</details>

## 4. The code is not an accident

The genetic code's layout dramatically cushions mutational damage:
- **Position 3** is mostly silent — especially for **transitions** (`C↔T` and `A↔G`, the most frequent mutations in biology), which are synonymous in almost every codon family.
- **Position 1** mutations often swap to a chemically similar amino acid.
- **Position 2** is the most dangerous: **every `U` at position 2 is hydrophobic**, and **every `A` at position 2 is polar/charged or stop** — so a 2nd-position mutation always changes the amino acid *and* usually flips its chemistry!

<details class="under-the-hood"><summary>Under the hood: "one in a million" and why the code is structured this way</summary>

When Freeland & Hurst (1998) compared the natural code against random permutations weighted by realistic mutation biases, **fewer than 1 in a million** random codes did better at minimising chemical disruption. Three non-exclusive explanations exist: (1) **adaptive selection** for error minimisation, (2) **stereochemical affinity** between codons and amino acids, and (3) **biosynthetic coevolution** (new amino acids inherited codons from chemically related precursor amino acids).

</details>

## 5. "Near-universal" — the deviations

The standard table covers nearly all nuclear genes — **but not mitochondria!**

| Codon | Standard table | Human mitochondrial table |
|---|---|---|
| `UGA` | STOP | **Trp** |
| `AUA` | Ile | **Met** (and start) |
| `AGA`, `AGG` | Arg | **STOP** |

**Practical bioinformatics rule:** Translating a mitochondrial sequence with the standard code produces bogus premature stops everywhere. Every sequence library (like Biopython) accepts a **translation table ID** — always match it to the organism and organelle.

Biology also has two rare extra amino acids (**#21 selenocysteine** at recoded `UGA` stops in ~25 human proteins, and **#22 pyrrolysine** at `UAG` in some archaea), plus occasional **stop-codon readthrough** (which some experimental therapies try to boost for stop-codon diseases).

<details class="under-the-hood"><summary>Under the hood: selenocysteine (SECIS) and pyrrolysine</summary>

- **Selenocysteine (Sec, U):** Inserted at `UGA` only when a downstream RNA hairpin (**SECIS element**) recruits a dedicated elongation factor and tRNA.
- **Pyrrolysine (Pyl, O):** Inserted at `UAG` in methanogenic archaea via a self-contained PylRS/tRNA pair with no downstream RNA motif required — which is why bioengineers use it to add synthetic amino acids to proteins.

</details>

## 6. Where fidelity actually lives

A tRNA is an L-shaped adaptor with two completely separate ends ~75 Å apart: the **anticodon** on one tip, and the **amino acid** attached at the other.

> **Surprise:** **The ribosome does *not* know which amino acid is attached to a tRNA!** It only checks whether the codon and anticodon match. If you trick a cysteine-reading tRNA into carrying alanine (Chapeville's classic 1962 experiment), the ribosome obediently puts alanine at every cysteine position!

So where does the genetic code actually live? In **20 charging enzymes** called **aminoacyl-tRNA synthetases** — one per amino acid — that match each amino acid to its right tRNAs using a two-stage "double sieve" proofreading pocket (rejecting molecules too big, then snipping off smaller look-alikes).

<details class="under-the-hood"><summary>Under the hood: synthetase classes and tRNA identity elements</summary>

Synthetases fall into two structurally unrelated classes of ten (**Class I** approaches the acceptor stem via the minor groove and attaches to the 2′-OH; **Class II** uses the major groove and 3′-OH). Each enzyme recognises scattered **identity elements** on its target tRNAs (sometimes a single base pair like G3:U70 for alanine — the "second genetic code"), keeping charging errors around ~$10^{-4}$.

</details>

## 7. The ribosome, and the cycle

The **ribosome** is a giant two-subunit factory made mostly of **RNA** — and just like the spliceosome, **its catalytic heart is RNA (a ribozyme)**, meaning an RNA machine builds every protein in life!

Every tRNA steps through three slots: **A** (Arrive), **P** (holds growing Protein chain), and **E** (Exit):

```mermaid
graph LR
    A["<b>A site</b><br/>charged tRNA arrives"]
    D["<b>Decode</b><br/>check codon–anticodon match"]
    P["<b>Peptide bond</b><br/>RNA core links new amino acid"]
    T["<b>Shift</b><br/>ribosome ratchets forward 3 nt"]
    E["<b>E site</b><br/>empty tRNA leaves"]
    A --> D --> P --> T --> E --> A
```

When a **STOP** codon enters the A site, no tRNA binds — a **release factor** protein steps in and frees the finished amino-acid chain. Multiple ribosomes usually ride down the same mRNA simultaneously like cars on a train track (**polysomes**), amplifying protein output.

**How cells find the right `AUG` start codon** differs sharply between bacteria and humans:

| Feature | Bacteria | Eukaryotes |
|---|---|---|
| **Start finder** | Ribosome locks directly onto a **Shine–Dalgarno** motif (`AGGAGG`) ~8 nt before `AUG` | Ribosome loads onto the **5′ cap** and **scans** until it hits an `AUG` in good **Kozak** context (`gccRccAUGG`) |
| **Multi-gene mRNAs?** | **Yes** (operons — each gene has its own Shine–Dalgarno) | **No** (almost always one gene per mRNA) |
| **Extra control** | Coupled directly to transcription | Upstream mini-ORFs (`uORFs`) in the 5′ UTR can trap scanning ribosomes and throttle translation |

<details class="under-the-hood"><summary>Under the hood: ribosome subunits and kinetic proofreading</summary>

- **Subunits:** Bacterial **70S** = 30S (16S rRNA + ~21 proteins, decoding) + 50S (23S/5S rRNA + ~33 proteins, peptide-bond catalysis). Eukaryotic **80S** = 40S (18S rRNA) + 60S (28S/5.8S/5S rRNA).
- **Fidelity:** Elongation factor **EF-Tu** burns GTP to create a two-stage kinetic proofreading delay during decoding, achieving ~$10^{-3}\text{–}10^{-4}$ errors per codon (far sloppier than DNA copying, and fine because proteins are disposable). **EF-G** burns GTP to ratchet the ribosome 3 nt forward; **RF1/RF2** (bacteria) or **eRF1** (eukaryotes) trigger termination.

</details>

## 8. What mutations do at the codon level

This table is one of the most-used cheat sheets in genomics, variant calling, and Bio-ML ([Ch 16](../part-03-genome-instability/16-mutation.md), [Ch 55](../part-11-human-and-statistical-genomics/55-clinical-variant-interpretation.md)):

| Mutation class | What happens to the codon | Typical effect |
|---|---|---|
| **Synonymous** | Different codon, *same* amino acid | Usually mild — **but NOT always silent!** (see below) |
| **Missense** | Different amino acid | Ranges from completely harmless to totally broken, depending mostly on **3D location** (core/active site vs. surface) and chemical change |
| **Nonsense** | Changes amino acid codon → **STOP** | Destroyed by **NMD** (no protein) if early, or makes a **truncated protein** if near/in the last exon ([Ch 06](06-rna-processing.md)) |
| **Stop-loss** | Changes STOP → amino acid | Protein keeps growing until the next accidental stop |
| **Frameshift** | Insertion or deletion **not divisible by 3** | Scrambles every amino acid downstream and typically hits a stop within **~21 codons** (usually severe loss of function) |

Notice how **a 3-bp deletion vs. a 4-bp deletion** behave completely differently: deleting 3 bases removes 1 amino acid while leaving the rest of the protein intact (like cystic fibrosis *CFTR* ΔF508), whereas deleting 4 bases scrambles the entire downstream message!

**Why "synonymous" does NOT mean "silent"** — four real mechanisms:
1. **Disrupted splicing:** Changing a coding base near an exon edge can break a splicing enhancer and skip the whole exon (*SMN2* in [Ch 06](06-rna-processing.md)).
2. **Translation speed & folding:** Rare codons have fewer matching tRNAs and slow the ribosome down, which can alter how the protein folds as it emerges.
3. **mRNA folding & stability:** Local RNA loops near the start codon can block ribosomes or speed up mRNA decay.
4. **Overlapping regulatory signals:** Coding DNA can simultaneously host regulatory-protein or microRNA binding sites.

<details class="under-the-hood"><summary>Under the hood: Grantham distance for missense changes</summary>

**Grantham distance** scores chemical dissimilarity between two amino acids by composition, polarity, and volume (e.g., Glu→Lys = 56, conservative; Glu→Gly = 98, radical). It's a classic feature inside variant-effect predictors, though **3D structural position** (active site or buried core vs. exposed loop) matters far more than amino-acid distance alone.

</details>

---

## Common misconceptions

| What people think | What's actually true |
|---|---|
| "The genetic code" means DNA | The code is the **64-codon lookup table** (solved in 1966); DNA is the storage molecule |
| The ribosome verifies that the right amino acid is attached | It only checks codon–anticodon pairing; 20 **synthetases** enforce which amino acid goes onto each tRNA |
| Synonymous mutations are always silent | They can break splicing, change translation speed/folding, or alter mRNA stability |
| "Degenerate" means ambiguous | Never ambiguous: each codon has one exact meaning; multiple codons simply share a meaning |
| Nonsense is always worse than missense | Position and mechanism dominate: a missense in an active site can destroy a protein, while a late-exon nonsense can leave a mostly intact or toxic protein |
| The genetic code is 100% universal | Mitochondria and a few microbes reassign codons — always set the right translation table in code |
| `AUG` always means "start here" | `AUG` is ordinary methionine everywhere; local context (Shine–Dalgarno or 5′-cap Kozak scanning) picks which `AUG` starts translation |

## Worked example: four mutations in one small gene

Start with a short coding sequence (`c.1` = the `A` of the start `ATG`):

```
c.    1   4   7  10  13  16  19  22  25  28  31  34
      ATG GCT AGC AAG GAG TTC ACC GGA TAC CTG AAG TGA
p.    Met Ala Ser Lys Glu Phe Thr Gly Tyr Leu Lys ***
       1   2   3   4   5   6   7   8   9  10  11
```

- **`c.9C>T` (Synonymous):** `AGC` → `AGT` (both Ser; `p.(Ser3=)`). Still worth checking for splicing effects if near an exon edge!
- **`c.13G>A` vs. `c.14A>G` (Two missense variants in codon 5 `GAG` = Glu):**
  - Position 1 (`c.13G>A` → `AAG` = **Lys**): stays charged and bulky (milder).
  - Position 2 (`c.14A>G` → `GGG` = **Gly**): swaps a bulky charged residue for tiny flexible glycine (far more radical — matching §4's rule that position 2 hits hardest).
- **`c.10A>T` (Nonsense):** `AAG` (Lys) → `TAG` (**STOP**, `p.Lys4Ter`). In a multi-exon gene, whether this yields *no protein* or a *short protein* depends on the 50–55 nt NMD rule ([Ch 06](06-rna-processing.md)).
- **`c.10delA` (Frameshift):** Deleting one base shifts every downstream codon into garbage until an accidental `TGA` stop arrives 7 codons later (`p.Lys4ArgfsTer7`):

```
original   ATG GCT AGC AAG GAG TTC ACC GGA TAC CTG AAG TGA  → Met Ala Ser Lys Glu Phe ...
c.10delA   ATG GCT AGC AGG AGT TCA CCG GAT ACC TGA          → Met Ala Ser Arg Ser Ser Pro Asp Thr ***
```

**Watch out for a classic numbering quirk:** Sickle-cell disease is famously called "Glu6Val" (old mature-protein numbering after the starting Met is cleaved off), whereas modern clinical HGVS databases write `p.Glu7Val` (counting Met as 1). Searching a database with the wrong offset returns zero hits!

## Connections

- **Back to:** [Ch 02](02-dna-structure.md) (antiparallel pairing); [Ch 05](05-transcription.md) & [Ch 06](06-rna-processing.md) (making and splicing mRNA, plus NMD).
- **Forward to:** [Ch 08](08-proteins-and-gene-function.md) (folding and protein function); [Ch 16](../part-03-genome-instability/16-mutation.md) (mutation classes); [Ch 33](../part-07-molecular-evolution/33-neutral-theory-and-selection-tests.md) (`dN/dS` evolutionary tests); [Ch 44](../part-09-genomics/44-annotation.md) (gene finding); [Ch 55](../part-11-human-and-statistical-genomics/55-clinical-variant-interpretation.md) (clinical variant scoring).

## Check yourself

**1. Why are mutations at the 3rd codon position so often synonymous?**

<details><summary>Answer</summary>

Because of **wobble pairing**: the ribosome enforces strict base-pairing on codon positions 1 and 2, while leaving position 3 geometrically loose so one tRNA can recognise multiple codons differing at the 3rd base.

</details>

**2. You chemically swap the amino acid on a cysteine-reading tRNA so it carries alanine instead. What does the ribosome insert at cysteine codons, and what does that prove?**

<details><summary>Answer</summary>

It inserts **alanine** at every cysteine codon! The ribosome only checks codon–anticodon pairing and has no way to see which amino acid sits on the other end of the tRNA — proving that the genetic code is enforced by the 20 **aminoacyl-tRNA synthetases**, not by the ribosome.

</details>

**3. Why can bacterial mRNAs carry multiple genes back-to-back (operons), whereas eukaryotic mRNAs almost always carry just one?**

<details><summary>Answer</summary>

Bacterial ribosomes bind directly to an internal **Shine–Dalgarno** motif right before each gene's `AUG`, so they can start at several spots along one mRNA. Eukaryotic ribosomes load at the **5′ cap** and scan inward to the first good-context `AUG`, making mRNAs naturally single-gene.

</details>

**4. A patient has a synonymous mutation near the end of Exon 12 in a 20-exon gene. Why shouldn't you automatically discard it as harmless?**

<details><summary>Answer</summary>

"Synonymous" only checks the amino-acid table assuming the mRNA is spliced normally. The ends of exons are packed with **splicing enhancers** — a single silent base change there can cause whole-exon skipping (just like *SMN2* in SMA), turning a "silent" variant into a severe disease allele.

</details>

**5. Compare a 3-bp deletion vs. a 4-bp deletion at the exact same spot inside a coding exon.**

<details><summary>Answer</summary>

The **3-bp deletion** removes one amino acid while keeping the reading frame intact (everything downstream stays normal). The **4-bp deletion** causes a **frameshift**, scrambling every downstream amino acid and typically hitting an accidental stop codon within ~21 codons (usually triggering NMD and total loss of protein).

</details>
