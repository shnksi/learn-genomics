# 04 — DNA replication

> **Before this:** [Ch 01](../part-00-orientation/01-chemistry-and-cell-primer.md) · [Ch 02](02-dna-structure.md) · [Ch 03](03-genomes-chromosomes-chromatin.md) · **Time:** ~20 min

## What you'll be able to do

- Explain what **semiconservative replication** means (each daughter duplex keeps one old strand + one new strand) and why Meselson–Stahl needed two generations to prove it
- Explain why human cells fire **tens of thousands of replication origins** in parallel — and why human origins depend on chromatin context rather than a fixed DNA motif
- Explain how the **`5'→3'`-only rule** forces one strand (**leading**) to be copied smoothly and the other (**lagging**) to be stitched together backwards in short **Okazaki fragments**
- Name the key jobs at a replication fork (unzip, protect, prime, copy, clamp, stitch, untangle) without needing to memorise every subunit name
- Explain how copying reaches ~$10^{-10}$ accuracy by stacking **three imperfect error filters** — and what happens in cancer when one filter breaks
- Explain why linear chromosomes shorten at their ends (**telomeres**), what **telomerase** does, and why cancer cells almost always reactivate it
- Explain how cells guarantee every base is copied **exactly once** per cycle, and why **late-replicating chromatin accumulates far more mutations** (a crucial confound in cancer genomics and Bio-ML)

## The core idea

Copying DNA looks simple on paper: unzip the two strands and build each one's complement. Three practical constraints create almost all the complexity:

1. **Polymerases only write one way (`5'→3'`).** Because the two DNA strands run in opposite directions, one new strand can grow smoothly forward while the other must be built backwards in short pieces and stitched together.
2. **No single enzyme is accurate enough.** Reaching ~1 error per 10 billion bases takes **three mediocre filters stacked in series**.
3. **Every base must be copied exactly once per cell cycle** — while genes are actively being read, wrapped in chromatin, and twisting under unwinding stress.

---

## 1. Semiconservative replication, and how it was proved

When a cell copies DNA, each new double helix keeps **one original strand paired with one brand-new strand**. That is **semiconservative replication** (as opposed to *conservative*, where the old duplex stays intact, or *dispersive*, where old and new pieces get scrambled together).

![Meselson–Stahl ¹⁵N/¹⁴N density-gradient bands across two generations proving semiconservative replication, alongside the three multiplicative fidelity filters (base selection × 3′→5′ proofreading × MMR) achieving ~10⁻¹⁰ errors per base.](../figures/fig-04b-meselson-stahl-fidelity.svg)

Meselson and Stahl proved this in 1958 with a remarkably clean trick: grow bacteria in heavy nitrogen ($^{15}\text{N}$) so all starting DNA is heavy, switch them to normal light nitrogen ($^{14}\text{N}$), and weigh the DNA after each round of copying:

- **After 1 generation:** All DNA sat at an exact half-heavy/half-light middle weight. That ruled out *conservative* (which would still have a fully heavy band).
- **After 2 generations:** Two sharp bands appeared — half intermediate, half fully light. That ruled out *dispersive* (which could only make a single band drifting lighter and lighter).

<details class="under-the-hood"><summary>Under the hood: how CsCl density centrifugation separated the bands</summary>

Spinning a caesium chloride (CsCl) salt solution at extreme speed creates a smooth density gradient from top (light) to bottom (dense). DNA migrates until it floats at its exact **buoyant density** and stops — sharp enough to separate the <1% weight difference between $^{15}\text{N}$ and $^{14}\text{N}$ DNA. As a final check, Meselson and Stahl heated the generation-1 hybrid DNA to separate the two strands and confirmed two single-strand bands: one pure heavy, one pure light.

</details>

## 2. Origins, bubbles, and bidirectional forks

Human copying enzymes move at roughly 1,500 bases per minute. Starting from one spot on chromosome 1 (249 million bases) would take nearly **two months** — yet a human cell copies its entire genome in **~8 hours**.

The solution is **massive parallelism**: cells start copying simultaneously at **30,000–50,000 replication origins**. Each origin opens a **replication bubble** with two **forks** racing in opposite directions until neighbouring bubbles merge:

```
   origin                          origin
      │                               │
 ═════╪═══════════════════════════════╪═════   parental DNA

 ════<══>═══════════════════════<══>══════     bubbles open (two forks each)
      ←  →                       ←  →

 <══════════════><══════════════════════>      forks meet and finish
```

**Important Bio-ML takeaway:** Bacteria (*E. coli*) have a single sequence-defined origin, and yeast has short sequence motifs. **Human replication origins have no fixed DNA sequence motif.** They are chosen probabilistically based on open chromatin and local structure — so you cannot grep a human FASTA file to find where replication begins.

<details class="under-the-hood"><summary>Under the hood: origin arithmetic across species</summary>

- **Minimum human origins:** In 480 min (8 h), one bidirectional origin running nonstop covers at most $2 \times 1.5\text{ kb/min} \times 480\text{ min} \approx 1.44\text{ Mb}$, putting an absolute floor of ~4,300 origins for a 6.2 Gb diploid genome. In practice, origins fire in waves and forks stall, so 30,000–50,000 fire per cycle.
- **Species comparison:** *E. coli* has 1 origin (*oriC*, ~245 bp; 4.6 Mb copied in ~40 min, overlapping rounds let it divide every 20 min); budding yeast has a few hundred sequence-defined *ARS* origins (~11 bp consensus); humans license hundreds of thousands of sites by chromatin context and fire ~5–10% in any given cell cycle.

</details>

## 3. The constraint that shapes everything: 5′→3′ only

Two hard chemical rules govern every DNA polymerase in nature:
1. **It can only extend an existing chain — never start from zero.** Another enzyme (**primase**) must first lay down a short **RNA primer** (~10 letters) as a starting block. Using RNA deliberately marks those sloppy starter bases as "temporary" so cleanup enzymes replace them with DNA later.
2. **It can only add letters to the `3'` end (growing `5'→3'`).**

Put that rule on an antiparallel double helix at a moving fork:

```
                                             fork moves ──►
  lagging template
  5'──────────────────────────────────────────────────╮
                                                      │
     3'◄═══════5'  3'◄══════5'  3'◄═════5'            │  helicase
      fragment 1    fragment 2   fragment 3           │  unzips here
                                                      │
     5'════════════════════════════════════════►3'    │
      leading strand — built continuously             │
                                                      │
  3'──────────────────────────────────────────────────╯
  leading template
```

- The **leading strand** grows smoothly in the same direction the fork is moving.
- The **lagging strand** has to grow *away* from the fork, so the cell builds it backwards in short chunks (**Okazaki fragments**, ~100–200 bases in humans) — priming, extending, removing each RNA starter, and stitching the gaps shut tens of millions of times per cell division.

**Both strands are still built `5'→3'` — there is no `3'→5'` DNA polymerase anywhere in biology.**

<details class="under-the-hood"><summary>Under the hood: why 5′→3′ is tied to proofreading (and fragment scale)</summary>

Because the energy for adding a letter arrives on the *incoming* nucleotide's triphosphate, a polymerase can snip off a wrong base from the `3'` end (proofreading) and immediately try again. If synthesis ran `3'→5'`, proofreading would destroy the chain's own triphosphate fuel and leave a permanently dead end.

In eukaryotes, Okazaki fragment lengths (~150 bp) roughly match nucleosome spacing because each fragment tends to stop where it bumps into a newly deposited histone spool — totalling ~40 million prime–extend–clean–seal cycles per human S phase!

</details>

## 4. The machinery at the fork

You do not need to memorise bacterial vs. eukaryotic protein acronyms to understand how a replication fork works. Focus on the **seven functional jobs**:

<div class="step-walkthrough" data-walkthrough="replication-fork"></div>

![Asymmetric DNA replication fork: because all DNA polymerases extend strictly 5′→3′, the leading strand is synthesised continuously toward the advancing helicase while the lagging strand is built discontinuously as RNA-primed Okazaki fragments joined by DNA ligase.](../figures/fig-04-replication-fork.svg)

| Job | What it does | What breaks without it |
|---|---|---|
| **Helicase** | Unzips the two DNA strands ahead of the fork | Nothing opens; replication never starts |
| **Single-strand binding proteins** | Coat exposed single strands to stop tangling or breaking | Exposed DNA tangles or triggers damage alarms |
| **Primase** | Lays down short RNA starter pieces | Polymerase has nothing to extend |
| **DNA polymerase** | Reads template and builds the new DNA strand `5'→3'` | No new DNA synthesised |
| **Sliding clamp (+ loader)** | Ring encircling DNA that tethers the polymerase like a carabiner | Polymerase falls off after ~10 letters instead of copying >50,000 |
| **Primer cleanup + Ligase** | Swaps out RNA primers for DNA and seals the backbone nicks | Lagging strand stays broken into separate fragments |
| **Topoisomerase** | Cuts, untangles, and reseals twisted DNA ahead of the fork | Overwinding torque stalls the fork (and trapping it mid-cut is how drugs like ciprofloxacin and etoposide kill cells) |

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Prime
    Prime : primase lays short RNA starter
    Prime --> Clamp : ring clamp locks onto DNA
    Clamp --> Extend : polymerase copies ~150 nt (5'→3')
    Extend --> Cleanup : RNA primer removed &amp; replaced with DNA
    Cleanup --> Seal : ligase seals the final nick
    Seal --> Prime : repeat on next lagging fragment
```

<details class="under-the-hood"><summary>Under the hood: bacterial vs. eukaryotic component names and the trombone model</summary>

| Role | Bacteria (*E. coli*) | Eukaryotes |
|---|---|---|
| Helicase | DnaB | CMG complex (Cdc45–MCM2-7–GINS) |
| Single-strand binding | SSB | RPA |
| Primase | DnaG | Pol α–primase |
| Main polymerase | Pol III holoenzyme | Pol ε (leading), Pol δ (lagging) |
| Sliding clamp / loader | β clamp / γ–τ complex | PCNA / RFC |
| Primer cleanup | Pol I (5′→3′ exonuclease) | Pol δ strand displacement + FEN1 (and Dna2) |
| Ligase | LigA | Ligase 1 |
| Topoisomerase | Topo I, DNA gyrase | Topo I, Topo II |

To let both leading and lagging polymerases travel together as one physical machine, the lagging strand loops back like a trombone slide — growing as each fragment extends and resetting when finished.

</details>

## 5. Polymerases: prokaryotic and eukaryotic

Eukaryotes divide copying neatly across **three specialist polymerases**:
- **Pol α–primase** kicks off every fragment with a short RNA+DNA starter — it **cannot proofread**, which is why cleanup enzymes later replace most of its work.
- **Pol ε** copies the **leading strand** (with proofreading).
- **Pol δ** copies the **lagging strand** and fills cleanup gaps (with proofreading).

<details class="under-the-hood"><summary>Under the hood: bacterial polymerases (Pol III and Pol I)</summary>

*E. coli* has five DNA polymerases; two handle normal replication: **Pol III** is the high-speed main replicase (copying both strands with proofreading via its ε subunit), while **Pol I** removes RNA primers and fills the gaps behind them ("nick translation").

</details>

## 6. Fidelity is a product of filters, not a property of an enzyme

DNA copying achieves an astonishing error rate of roughly **1 mistake in 10 billion bases** ($10^{-10}$ per base per copy). No single biochemical step comes anywhere near that — accuracy comes from **multiplying three imperfect filters in series** ([Ch 01 §5](../part-00-orientation/01-chemistry-and-cell-primer.md#5-the-part-that-changes-how-you-think-everything-is-stochastic)):

| Filter | What it does | Error rate after |
|---|---|---|
| **1. Base selection** | Polymerase's active pocket physically rejects most wrong-shaped pairs | ~1 in $10^5$ |
| **2. Proofreading** | If a wrong base slips in, the polymerase backs up and snips it off | ~1 in $10^7$ (100× better) |
| **3. Mismatch repair (MMR)** | Post-copy patrol scans for bulges, identifies the *new* strand, and rewrites the error | ~1 in $10^{9}\text{–}10^{10}$ (100–1,000× better) |

> **Fidelity does not degrade gracefully.** Break any single filter and mutation rates jump by 100× to 1,000× overnight.

We see this directly in human cancer genomics ([Ch 56](../part-11-human-and-statistical-genomics/56-cancer-genomics.md)): inheriting a broken mismatch-repair gene causes **Lynch syndrome** (tumours riddled with mutations and unstable repeats), and mutating Pol ε's proofreading pocket (*POLE*) produces "ultramutated" tumours with over 100 mutations per megabase.

<details class="under-the-hood"><summary>Under the hood: how mismatch repair tells old strand from new</summary>

If mismatch repair guessed randomly which strand was wrong, it would cement half of all errors permanently. Bacteria tag the old strand with methyl groups at `GATC` sites (Dam methylation) — right after copying, only the parental strand is methylated. Eukaryotes use the temporary unsealed nicks in the newly made lagging strand (and clamp orientation) to identify which strand is freshly copied.

Comparing per-division error (~$10^{-10}$) to observed human germline mutations (~$1.1\text{–}1.3 \times 10^{-8}$ per bp per generation): dozens to hundreds of cell divisions in the germline plus spontaneous chemical DNA damage explain the ~100× gap ([Ch 16](../part-03-genome-instability/16-mutation.md)).

</details>

## 7. The ends of linear chromosomes

Circular bacterial DNA has no ends. Linear human chromosomes do — and they hit the **end-replication problem**.

![Three-dimensional view of the telomerase ribonucleoprotein extending a chromosome end: double-stranded telomeric DNA enters from the left, its 3′ single-stranded overhang docks inside the cutaway catalytic cleft of the TERT reverse transcriptase (slate-teal), and pairs with the internal TERC RNA template (amber) to synthesise new hexamer repeats.](../figures/art-04-telomerase.png)

![The end-replication problem and telomerase rescue: removing the terminal lagging-strand RNA primer leaves an unfillable 5′ gap that shortens linear chromosomes each division unless telomerase extends the 3′ template overhang using its internal TERC RNA.](../figures/fig-04c-telomere-end-replication.svg)

When the very last RNA primer at the tip of the lagging strand gets removed, there is no upstream `3'` end left to fill the gap (and cells also trim the leading end slightly to leave a protective overhang). As a result, **every cell division shaves ~50–200 bases off the chromosome tips.**

Cells manage this with two linked mechanisms:

- **Telomeres (disposable buffers + protective caps):** Thousands of repeating **`TTAGGG`** letters at every chromosome tip, tucked into a loop coated by **shelterin** proteins. After ~40–60 divisions, telomeres run dangerously short, sounding a damage alarm that permanently stops the cell from dividing (**senescence**). That built-in counter acts as a powerful brake against cancer.
- **Telomerase (the reset enzyme):** A specialist enzyme carrying **its own built-in RNA template** (protein **TERT** + RNA **TERC**) that adds fresh `TTAGGG` repeats back onto chromosome tips. It stays active in stem and germline cells, and is switched **off** in most adult body cells.

**The cancer twist:** To grow indefinitely, tumours must defeat the telomere counter — **85–90% of cancers reactivate telomerase** (often via famous non-coding *TERT* promoter mutations), while the remaining 10–15% use a recombination workaround (**ALT**). Worse, if a pre-cancerous cell loses its stop-alarm (like p53) *before* turning telomerase back on, exposed chromosome ends fuse together and rip apart during division, scrambling the cancer genome.

<details class="under-the-hood"><summary>Under the hood: Hayflick limit, TERT promoter mutations, and breakage–fusion–bridge</summary>

- **Hayflick limit:** ~40–60 doublings in cultured human fibroblasts (1961); telomeres start at ~10–15 kb at birth with a 50–300 nt 3′ overhang folded into a t-loop.
- **Frequent non-coding cancer drivers:** Two hotspot *TERT* promoter mutations (`GRCh38 chr5:1,295,113` and `chr5:1,295,135`, called C228T/C250T) create new ETS transcription-factor binding sites and occur in ~70–80% of glioblastomas and melanomas.
- **Breakage–fusion–bridge cycle:** Critically short uncapped telomeres look like double-strand breaks, get fused end-to-end into two-centromere (dicentric) chromosomes, tear randomly at the next mitosis, and repeat — driving chaotic tumour karyotypes ([Ch 20](../part-03-genome-instability/20-chromosome-abnormalities.md)).

</details>

## 8. Once and only once: licensing

Copying even one stretch of DNA twice in a single cell cycle causes gene amplification and broken chromosomes. How do 40,000 independent origins enforce **exactly-once** copying without a central lock?

By **separating "arming" from "firing" in time**, using one global cell-cycle signal (**CDK**):

```mermaid
graph LR
    G1["<b>G1 phase</b><br/>CDK signal LOW"] -->|"helicases load onto DNA<br/><i>origin licensed (armed)</i>"| LIC["licensed origin"]
    LIC -->|"enter S phase:<br/>CDK signal turns HIGH"| FIRE["origin <b>fires</b><br/>bidirectional forks start"]
    S["<b>S / G2 / M phases</b><br/>CDK signal HIGH"] -->|"simultaneously blocks<br/>any new loading"| NOLIC["re-licensing impossible<br/>until after cell division"]
```

- When CDK is **low** (G1), origins can be **licensed** (loaded with inactive helicases), but cannot fire.
- When CDK turns **high** (S phase), loaded origins **fire** — and that exact same high signal **blocks any new licensing** until the cell finishes dividing and CDK drops again.

Cells also license **10–20× more origins than normally fire**, keeping extra **dormant origins** parked along every chromosome as backup rescue teams whenever a nearby fork gets stuck.

<details class="under-the-hood"><summary>Under the hood: licensing proteins</summary>

In G1, **ORC, Cdc6, and Cdt1** load inactive **MCM2-7** double hexamers onto DNA. At S phase, rising **CDK and DDK** recruit **Cdc45 and GINS** to activate the CMG helicase while inhibiting ORC/Cdc6 and sequestering Cdt1 with **geminin** so no fresh MCM2-7 rings can load.

</details>

## 9. Timing, chromatin, and where mutations land

Replication doesn't happen all at once — large chromosome blocks fire in a reproducible **early-to-late schedule** that closely mirrors chromatin openness:

| Early-replicating regions | Late-replicating regions |
|---|---|
| Open, active euchromatin | Closed, silent heterochromatin |
| Gene-rich, GC-rich | Gene-poor, AT-rich |
| **Lower mutation rate** | **Much higher mutation rate** |

> **Critical Bio-ML & cancer genomics lesson:** Late-replicating, closed chromatin accumulates far more mutations (partly because DNA building blocks run low and repair is weaker late in S phase). Chromatin state and replication timing explain **most of the megabase-scale variation in cancer mutation density**! Any model searching for cancer "driver genes" against a flat genome-wide average mutation rate will falsely flag long, late-replicating, inactive genes simply because they live in high-mutation neighbourhoods ([Ch 56](../part-11-human-and-statistical-genomics/56-cancer-genomics.md)).

Copying DNA also splits existing histones between both daughter strands and deposits fresh ones — imperfectly passing chromatin packaging states from parent cell to daughter cell ([Ch 23](../part-04-gene-regulation/23-chromatin-and-epigenetics.md)).

## 10. Replication stress and fork collapse

Replication forks run into obstacles constantly: damaged bases, tight repeats/G-quadruplexes, shortages of DNA letters, or head-on collisions with transcription machinery. That slowdown is **replication stress**.

- **Stalled fork (recoverable):** The helicase gets slightly ahead of the stopped polymerase, exposing single-stranded DNA coated in binding proteins. That triggers an emergency **checkpoint** that pauses division, shields the stalled fork, and wakes up nearby dormant origins to finish copying from the other side.
- **Collapsed fork (dangerous):** If the fork falls apart completely, it leaves a **broken chromosome end**, forcing emergency recombination repair ([Ch 18](../part-03-genome-instability/18-recombination-mechanisms.md)) that often causes deletions, rearrangements, or translocations.

Some huge, late-replicating regions — **common fragile sites** — routinely fail to finish copying before cell division and break frequently in tumours. Early cancer mutations (like hyperactive *MYC* or *RAS*) push cells to divide recklessly, triggering massive replication stress — which creates a vulnerability targeted by checkpoint-blocking cancer drugs.

<details class="under-the-hood"><summary>Under the hood: ATR–CHK1 checkpoint and fork reversal</summary>

Long stretches of RPA-coated single-stranded DNA activate the **ATR–CHK1** checkpoint, which halts global origin firing, activates local dormant origins, and delays mitosis. Stalled forks can temporarily back up into a four-way "chicken foot" structure to protect exposed DNA ends. Classic fragile site example: **FRA3B** inside the giant *FHIT* gene. Drugs targeting ATR, CHK1, or WEE1 exploit cancer cells already living on the edge of replication catastrophe.

</details>

---

## Common misconceptions

| What people think | What's actually true |
|---|---|
| DNA polymerase unwinds the double helix | **Helicase** unwinds the helix; polymerase only copies already-separated single strands |
| Replication starts at one end of a chromosome and walks to the other | It fires at 30,000–50,000 internal origins in parallel; one end-to-end pass on chr1 would take ~2 months |
| The lagging strand is synthesised `3'→5'` | Every DNA strand is built `5'→3'` without exception; the lagging strand is just stitched together backwards in short `5'→3'` fragments |
| Proofreading alone makes DNA copying ultra-accurate | Accuracy is the product of **three stacked filters**: base selection (~$10^5$) × proofreading (~$10^2$) × mismatch repair (~$10^3$) |
| Meselson–Stahl proved semiconservative replication in one generation | Generation 1 only ruled out conservative copying; **Generation 2** (two separate bands instead of one drifting band) ruled out dispersive mixing |
| Longer telomeres are purely healthier | It's a trade-off: too-short telomeres cause tissue failure, while abnormally long telomeres or reactivated telomerase raise cancer risk |
| Every licensed replication origin fires every cell cycle | Only ~5–10% fire; the huge surplus of dormant origins serves as backup when forks stall |
| Replication and transcription take turns politely | They collide regularly, causing R-loops, fork stalling, and mutations |

## Worked example: reading a Meselson–Stahl experiment

Start with heavy ($^{15}\text{N}$) double-stranded DNA, switch to light ($^{14}\text{N}$) food, and track what each copying hypothesis predicts:

| Generation | Semiconservative *(observed)* | Conservative | Dispersive |
|---|---|---|---|
| **Gen 0** | 100% heavy | 100% heavy | 100% heavy |
| **Gen 1** | **1 band: 100% hybrid** | 2 bands: 50% heavy + 50% light | 1 band: 100% half-heavy |
| **Gen 2** | **2 bands: 50% hybrid + 50% light** | 2 bands: 25% heavy + 75% light | 1 band: 100% quarter-heavy |
| **Gen 3** | **2 bands: 25% hybrid + 75% light** | 2 bands: 12.5% heavy + 87.5% light | 1 band: 100% eighth-heavy |

Read off the logic cleanly:
1. **Generation 1 kills conservative:** there is no leftover fully heavy band.
2. **Generation 2 kills dispersive:** two distinct bands appear (hybrid + fully light), whereas dispersive mixing can *never* produce two bands — only one band getting gradually lighter.
3. **Only semiconservative fits both** — the two original heavy strands stay intact forever, each paired with a light partner, while all other duplexes are pure light.

<details class="under-the-hood"><summary>Under the hood: general generation formula</summary>

After $n$ generations from 1 starting heavy duplex, there are $2^n$ duplexes total, of which exactly **2** always contain an original heavy strand (semiconservative):

- Fraction hybrid = $2 / 2^n = 2^{1-n}$
- Fraction light = $1 - 2^{1-n}$

For example, seeing **12.5% hybrid** ($= 1/8 = 2^{-3}$) tells you $1 - n = -3 \implies n = 4$ generations.

</details>

## Connections

- **Back to:** [Ch 01 §5](../part-00-orientation/01-chemistry-and-cell-primer.md#5-the-part-that-changes-how-you-think-everything-is-stochastic) (stacked imperfect filters); [Ch 02](02-dna-structure.md) (antiparallel `5'→3'` strands and supercoiling); [Ch 03](03-genomes-chromosomes-chromatin.md) (chromatin packaging and telomeres).
- **Forward to:** [Ch 09](../part-02-transmission-genetics/09-mitosis-and-meiosis.md) (cell division & sister chromatids); [Ch 16](../part-03-genome-instability/16-mutation.md)–[Ch 17](../part-03-genome-instability/17-dna-repair.md) (mutation and mismatch repair); [Ch 36](../part-08-methods/36-core-molecular-methods.md) (PCR is stripped-down replication in a tube); [Ch 56](../part-11-human-and-statistical-genomics/56-cancer-genomics.md) (local mutation-rate models, *POLE*, *TERT*, and replication stress in cancer).

## Check yourself

**1. Why does DNA replication have both a smooth "leading" strand and a fragmented "lagging" strand?**

<details><summary>Answer</summary>

Because the two DNA strands run in opposite directions (antiparallel), yet every DNA polymerase can only add nucleotides in one direction (`5'→3'`). As the fork opens, one new strand can grow continuously into the fork, while the opposite strand must be built backwards in short `5'→3'` Okazaki fragments and stitched together by ligase.

</details>

**2. Why can't you scan the human reference genome with a regex or motif finder to locate replication origins (even though you can in *E. coli*)?**

<details><summary>Answer</summary>

*E. coli* uses a single sequence-defined origin, whereas human replication origins have no fixed consensus DNA sequence. Human cells choose origins probabilistically based on open chromatin context and local structure — and only fire a small fraction of licensed sites in any given cell cycle.

</details>

**3. Why was the second generation of the Meselson–Stahl experiment essential?**

<details><summary>Answer</summary>

After generation 1, a single half-heavy band ruled out conservative copying, but both semiconservative and dispersive models predicted the exact same middle band. Generation 2 split them: semiconservative produced **two discrete bands** (hybrid + light), whereas dispersive predicted a single band drifting lighter.

</details>

**4. A cancer genomics model flags a giant, lowly expressed gene as "significantly mutated" compared to the genome-wide average mutation rate. What replication confound should you check first?**

<details><summary>Answer</summary>

**Replication timing and chromatin state.** Late-replicating, compact, lowly expressed regions naturally accumulate far more mutations than early-replicating open regions. Without modelling the *local* background mutation rate (accounting for replication timing and chromatin), long late-replicating genes show up as false-positive cancer "drivers."

</details>

**5. Why do almost all cancers reactivate telomerase (or an alternative telomere-lengthening pathway)?**

<details><summary>Answer</summary>

Because normal linear chromosomes lose a bit of telomere sequence on every cell division. Without telomerase, dividing cells hit a limit (~40–60 divisions) and enter permanent growth arrest (senescence) long before they can build a large tumour. Reactivating telomerase resets the division counter and lets cancer cells divide indefinitely.

</details>
