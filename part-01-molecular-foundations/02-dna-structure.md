# 02 — DNA structure

> **Before this:** [Ch 00](../part-00-orientation/00-the-whole-story.md) · [Ch 01](../part-00-orientation/01-chemistry-and-cell-primer.md) · **Time:** ~20 min

## What you'll be able to do

- Explain what makes DNA a **directed (`5'→3'`), antiparallel, negatively charged** molecule — and why strand direction matters in every sequence file and ML model
- Explain why A pairs with T and G pairs with C, and distinguish **base pairing** (which gives specificity) from **base stacking** (which gives stability)
- Explain why regulatory proteins read DNA sequence from the **major groove** without having to unzip the double helix
- Describe intuitively what sets DNA melting temperature ($T_m$), and why sequence *order* (not just GC percentage) matters
- Explain why unwinding DNA creates twisting stress (**supercoiling**) and why cells depend continuously on **topoisomerases** to relieve it
- Recognise common non-standard DNA shapes (like **hairpins** and **G-quadruplexes**) that can stall cellular machinery or show up in genomic data

## The core idea

DNA is a **directed, charged, twisted, and pinned-down polymer**. Four simple physical properties drive almost everything you'll see in genomics and Bio-ML:

- **Directed (`5'→3'`):** The two ends of a strand are chemically different. Every DNA-copying enzyme only adds letters to the `3'` end — which shapes replication, transcription, and every sequence file format.
- **Negatively charged:** One negative charge per letter pushes the backbone to the outside (facing water), forces packaging proteins to be positively charged, and lets lab gels sort DNA by size.
- **Twisted with unequal grooves:** Stacking flat bases twists the ladder into a helix with one wide groove (**major**) and one narrow groove (**minor**). Proteins can read sequence directly inside the wide groove without opening the helix.
- **Pinned down (topologically constrained):** Because chromosomes are either circular or anchored in loops, unwinding one spot overwinds the DNA right next to it — creating mechanical twist that enzymes must constantly untangle.

The double helix is not a rigid staircase. It bends, twists, and flickers open locally, and those motions are essential to how cells read and copy it.

---

## 1. The monomer

Each DNA building block — a **nucleotide** — has three pieces: a **base** (A, C, G, or T), a five-carbon **sugar**, and a **phosphate**.

![Numbered deoxyribonucleotide monomer (1′–5′ ring carbons, 5′-phosphate, reactive 3′-OH nucleophile, and the 2′-H versus 2′-OH difference separating stable DNA from reactive RNA) alongside two-ring purines (A, G) and single-ring pyrimidines (C, T, U).](../figures/fig-02b-nucleotide-monomer.svg)

Two structural facts are worth keeping in mind:

- **DNA vs. RNA sugar:** RNA's sugar carries one extra reactive oxygen–hydrogen group (`2'-OH`) that lets RNA break itself down easily; DNA lacks it ("**deoxy**ribose"), making DNA a durable archive.
- **Two base sizes:** **A and G** are larger two-ring bases (**purines**); **C, T, and RNA's U** are smaller single-ring bases (**pyrimidines**).

<details class="under-the-hood"><summary>Under the hood: sugar carbon numbering (1′–5′) and why DNA uses T instead of U</summary>

The sugar's five carbons are numbered `1'` to `5'` (with primes so they don't collide with atom numbers inside the base):

| Carbon | Attached to | Why it matters |
|---|---|---|
| **1'** | The base | If this bond breaks, you get an "abasic site" — a very common type of DNA damage ([Ch 17](../part-03-genome-instability/17-dna-repair.md)) |
| **2'** | **H** in DNA, **OH** in RNA | Makes RNA disposable and DNA durable |
| **3'** | Hydroxyl (`–OH`) | The active growing end where polymerases add the next letter |
| **5'** | Phosphate | Links to the previous nucleotide's `3'` end |

Why does DNA use **T** instead of RNA's **U**? Chemically, cytosine (C) spontaneously decays into uracil (U) in warm water. Because DNA normally uses T (uracil plus a methyl tag), repair enzymes instantly recognise any U found in DNA as damaged C and fix it ([Ch 16](../part-03-genome-instability/16-mutation.md)).

</details>

## 2. The polymer: why direction is chemistry, not convention

Nucleotides chain together by linking the `3'` position of one sugar to the `5'` phosphate of the next. That makes every DNA strand asymmetric: one end is the **`5'` end** and the other is the **`3'` end**.

![Antiparallel DNA polarity (5′→3′ versus 3′→5′) and Watson–Crick base-pair geometry: every purine–pyrimidine pair (A=T with two hydrogen bonds, G≡C with three) spans an identical ~10.8 Å C1′–C1′ width to maintain a uniform helix.](../figures/fig-02-dna-polarity-pairing.svg)

Every polymerase in biology can **only extend the `3'` end**, so new DNA and RNA always grow **`5'→3'`**. Because the two strands of a double helix must run in opposite directions (**antiparallel**) to fit together:

```
5'-A  G  G  T  C  A  T  G-3'
   :  ‖  ‖  :  ‖  :  :  ‖       : = A·T (2 H-bonds)
3'-T  C  C  A  G  T  A  C-5'     ‖ = G·C (3 H-bonds)
```

**Why you care in Bio-ML:** By universal convention, sequences in FASTA files, reference genomes, and ML datasets are written **`5'→3'`**. If a gene sits on the reverse strand, reading it requires taking the **reverse complement** — flipping both the letters (A↔T, C↔G) *and* the order ([Ch 41](../part-09-genomics/41-data-formats.md)). Many DNA neural networks explicitly build reverse-complement symmetry right into the architecture!

<details class="under-the-hood"><summary>Under the hood: why evolution locked in 5′→3′ extension</summary>

Each incoming nucleotide arrives carrying its own high-energy triphosphate fuel on its `5'` end. The growing strand's `3'-OH` attacks that triphosphate, locking the new letter in place. If synthesis ran `3'→5'` instead, the energy-carrying triphosphate would have to sit on the *growing strand*. Removing a mistake during proofreading would snip off that fuel and permanently dead-end the chain. Growing `5'→3'` is the only direction that lets polymerases proofread and keep going.

</details>

## 3. Base pairing is a geometry problem

A doesn't pair with T because of magic affinity — two simple geometric constraints force it:

1. **Uniform width:** Every rung must pair one big base (purine: A or G) with one small base (pyrimidine: T or C). Two big bases bulge the helix; two small ones pinch it.
2. **Matching hydrogen-bond edges:** Only **A–T** (2 hydrogen bonds) and **G–C** (3 hydrogen bonds) line up hydrogen-bond donors opposite acceptors cleanly.

Occasionally a base momentarily shifts a hydrogen atom into a rare alternative chemical shape (**tautomer**), allowing an illegal pair like A–C or G–T to slip past during copying — one classic source of spontaneous mutations ([Ch 16](../part-03-genome-instability/16-mutation.md)).

<details class="under-the-hood"><summary>Under the hood: exact geometry and hydrogen-bond contacts</summary>

To keep the sugar–phosphate backbone smooth, the C1′–C1′ span across every base pair stays near **10.8 Å**. The specific hydrogen bonds are:
- **A·T (2 bonds):** adenine N6–H ↔ thymine O4; adenine N1 ↔ thymine N3–H.
- **G·C (3 bonds):** guanine O6 ↔ cytosine N4–H; guanine N1–H ↔ cytosine N3; guanine N2–H ↔ cytosine O2.

</details>

## 4. What actually holds the helix together

Most people learn "G–C has three hydrogen bonds, so GC-rich DNA is harder to pull apart." The conclusion is true, **but the main reason is different.**

In water, pulling two strands apart doesn't leave bases lonely — they immediately form hydrogen bonds with surrounding water instead. What *actually* costs a lot of energy to break is **base stacking**: the tight, face-to-face packing of flat, greasy bases piled like coins inside the helix away from water.

G and C stack more tightly with their neighbours than A and T do. So remember the division of labour:

> **Base pairing supplies the specificity** (telling each strand *which* partner fits). **Base stacking supplies the stability** (holding the double helix together).

<details class="under-the-hood"><summary>Under the hood: measured pairing vs. stacking energies</summary>

Yakovchuk et al. (2006) separated base pairing from base stacking experimentally using nicked duplexes (at 15 mM Na⁺):

| Contribution | A·T | G·C |
|---|---|---|
| Base **pairing** ($\Delta G$ per pair) | +0.6 kcal/mol (slightly destabilising!) | ≈ −0.1 kcal/mol (near zero) |
| Base **stacking** ($\Delta G$ per step) | ≈ −1.0 kcal/mol | ≈ −1.5 kcal/mol |

</details>

## 5. The grooves, and reading sequence without opening the helix

Because the two DNA strands attach slightly off-centre to each base pair, the twisted backbones leave two differently sized channels running along the outside: a wide **major groove** and a narrow **minor groove**.

![Three-dimensional B-form DNA double helix illustrating the antiparallel sugar-phosphate backbones (slate and amber ribbons), planar nitrogenous base pairs stacked inside the hydrophobic core, and alternating wide major and narrow minor grooves.](../figures/art-02-dna-helix.png)

Why does that matter for gene regulation? Because the chemical edges of the bases peek out into those grooves:

- **The major groove** is wide enough for a protein α-helix to slide right in, and all four base-pair orientations (**A·T, T·A, G·C, C·G**) show a **unique chemical signature**. That means transcription factors can scan and read the exact DNA sequence *from the outside*, without wasting energy unzipping the helix!
- **The minor groove** is narrower and ambiguous — it can tell A·T from G·C, but cannot tell A·T from T·A (or G·C from C·G). Proteins that bind the minor groove mostly sense local **3D DNA shape** (width and bendability) rather than reading exact letters ([Ch 22](../part-04-gene-regulation/22-eukaryotic-transcriptional-regulation.md)).

<details class="under-the-hood"><summary>Under the hood: the major vs. minor groove hydrogen-bond code</summary>

Writing `D` = hydrogen-bond donor, `A` = acceptor, `M` = thymine's methyl group, `H` = non-polar hydrogen:

```
                 MAJOR GROOVE (~22 Å wide)
   A·T      A(N7)   D(N6H)  A(O4)   M(C5-methyl)
   T·A      M       A       D       A
   G·C      A(N7)   A(O6)   D(N4H)  H
   C·G      H       D       A       A
            → 4 unique patterns: fully readable

                 MINOR GROOVE (~12 Å wide)
   A·T      A(N3)   H       A(O2)
   T·A      A       H       A          ← identical to A·T
   G·C      A(N3)   D(N2H)  A(O2)
   C·G      A       D       A          ← identical to G·C
            → only 2 patterns: AT vs GC only
```

</details>

## 6. B, A and Z

DNA's classic shape in living cells is **B-DNA** (right-handed, ~10.5 base pairs per turn). Two other shapes show up in real biology:

![Helical conformations of B-DNA, A-DNA (and dsRNA), and left-handed Z-DNA, paired with the four-character major-groove hydrogen-bond code (donor/acceptor/methyl pattern) that distinguishes every base pair without opening the duplex.](../figures/fig-02c-dna-forms-grooves.svg)

- **A-form (right-handed, shorter and wider):** RNA's extra `2'-OH` group prevents it from sitting in B-form, so **every double-stranded RNA and every RNA:DNA hybrid** (including inside active transcription) takes the A-form shape.
- **Z-form (left-handed, zig-zag):** Forms briefly in certain alternating sequences (like `CGCGCG`) under twisting stress behind active polymerases, acting as a stress relief valve and immune signal.

<details class="under-the-hood"><summary>Under the hood: B, A, and Z structural parameters</summary>

| Property | **B-DNA** | **A-DNA / dsRNA** | **Z-DNA** |
|---|---|---|---|
| Handedness | Right | Right | **Left** |
| bp per turn | ~10.5 | ~11 | 12 |
| Rise per bp | 3.4 Å | 2.3–2.6 Å | ~3.7 Å |
| Diameter | ~20 Å | ~26 Å | ~18 Å |
| Sugar pucker | C2′-endo | C3′-endo | Alternating |
| Base tilt | ~1° | ~19° | ~9° |
| Where found | Standard cellular DNA | Dehydrated DNA; all dsRNA & RNA:DNA hybrids | Alternating `(CG)ₙ` under negative supercoiling (recognised by Zα domains like ADAR1, ZBP1) |

</details>

## 7. Melting: reading stability off the sequence

Heat double-stranded DNA and the strands unzip sharply at a characteristic midpoint called the **melting temperature ($T_m$)** — the temperature where half the molecules are paired and half are single-stranded. (Labs measure melting easily with UV light, because single strands absorb noticeably more UV than stacked helices.)

Three practical rules are all you need for functional competence — bioinformatics libraries and primer-design tools compute exact $T_m$ values for you:

- **Higher GC% → higher $T_m$** (tighter stacking).
- **Longer strand & higher salt → higher $T_m$** (more contacts, and salt shields the negatively charged backbones from repelling each other).
- **Sequence *order* matters, not just composition.** Because stability comes from stacking *adjacent* pairs, two DNA strands with the exact same count of A, C, G, and T can melt several degrees apart. Modern primer tools compute $T_m$ using **nearest-neighbour models** summed over adjacent base-pair steps.

<details class="under-the-hood"><summary>Under the hood: melting equations and nearest-neighbour thermodynamics</summary>

- **Cooperative melting & UV absorbance:** Unstacking acts like a 1D Ising model (hard to start a bubble, easier to grow one), so melting is sharp. Unstacked bases absorb up to ~40% more 260 nm UV light (**hyperchromic effect**).
- **Rough rule for long DNA:**
  $$T_m \approx 81.5 + 16.6\log_{10}[\text{Na}^+] + 0.41(\%\text{GC}) - 500/L$$
- **Nearest-neighbour model (SantaLucia parameters):** Sums enthalpy ($\Delta H^\circ$) and entropy ($\Delta S^\circ$) across all $L-1$ dinucleotide stacks, then computes:
  $$T_m = \frac{\Delta H^\circ}{\Delta S^\circ + R\ln(C_T/4)}$$
- **Order-matters test:** `5'-GCGCATATGC-3'` and `5'-GACTGACTGC-3'` have identical base counts and identical hydrogen-bond counts (26 each), yet nearest-neighbour sums give $T_m \approx 50^\circ\text{C}$ vs. $47^\circ\text{C}$ at 2 μM strand in 1 M Na⁺.

</details>

## 8. Topology: DNA is a closed object

Try pulling apart two strands of a twisted rope whose ends are nailed down: pulling it open in the middle forces tighter coils to bunch up on either side. DNA in cells is either circular (bacteria, plasmids) or anchored into closed loops (eukaryotes), so its ends cannot spin freely.

![DNA supercoiling topology (*Lk* = *Tw* + *Wr*) regulated by topoisomerases I and II, plus four biologically critical non-B DNA structures formed at repeats: hairpins/cruciforms, G-quadruplexes, slipped CAG hairpins, and R-loops.](../figures/fig-02d-dna-topology-nonb.svg)

That leads to **supercoiling** — the helix twisting around itself in 3D space:

- **Cells deliberately keep DNA slightly underwound (negatively supercoiled).** Storing gentle unwinding tension makes it easier for cellular machines to open the helix at gene starts and replication origins.
- **Reading or copying DNA manufactures intense twisting stress.** As a polymerase glides along a gene, it **overwinds (positively supercoils)** the DNA ahead of it and **underwinds (negatively supercoils)** the DNA behind it. Without relief, the torque rapidly stalls the enzyme.

```mermaid
graph LR
    A["<b>behind</b><br/>(−) supercoiled<br/><i>underwound</i><br/>strands open easily"]
    P["<b>RNA polymerase</b><br/>cannot spin freely"]
    B["<b>ahead</b><br/>(+) supercoiled<br/><i>overwound</i><br/>torque resists unwinding"]
    A --- P --- B
    T["<b>Topoisomerases</b><br/>cut, untangle, and reseal DNA<br/>to relieve stress on both sides"] -.-> A
    T -.-> B
```

**Topoisomerases** are the enzymes that fix this: **Type I** cuts one strand to let the twist relax, and **Type II** cuts *both* strands, passes another duplex right through the gap, and reseals it. Because they work constantly during DNA copying and transcription, drugs that jam topoisomerases mid-cut turn normal cell activity into lethal DNA breaks — making them powerful antibiotics (ciprofloxacin) and cancer chemotherapies (etoposide, doxorubicin, irinotecan).

<details class="under-the-hood"><summary>Under the hood: linking number math (Lk = Tw + Wr) and topoisomerase classes</summary>

For a closed DNA loop, the **linking number** `Lk` (how many times one strand winds through the other) is a topological integer invariant unless a strand is cut:

```
Lk = Tw + Wr
```

- `Tw` (**twist**) = helical turns of the two strands around each other (relaxed B-DNA has $Lk_0 = N / 10.5$).
- `Wr` (**writhe**) = 3D coiling of the helix axis around itself (supercoils).
- **Superhelical density:** $\sigma = (Lk - Lk_0) / Lk_0$. Living cells maintain $\sigma \approx -0.05\text{ to }-0.07$ (underwound).
- **Topoisomerase subtypes:** **Type IA** (bacterial Topo I/III) relaxes negative supercoils in $\Delta Lk = \pm 1$ steps without ATP. **Type IB** (human Topo I) lets the strand swivel freely to relax either sign without ATP. **Type II** cuts both strands ($\Delta Lk = \pm 2$, ATP-dependent); bacterial **DNA gyrase** is a special Type II enzyme that actively pumps *in* negative supercoils.

</details>

## 9. Flexibility, and what happens when B-form fails

One human cell packs ~2 metres of DNA into a tiny nucleus. Mechanically, double-stranded DNA acts like a **stiff rod below ~150 base pairs** and like a **flexible cooked noodle over longer distances**. That ~150 bp stiffness scale explains why wrapping ~147 bp tightly around a histone spool takes energy — and why easily bendable sequences prefer certain nucleosome spots ([Ch 03](03-genomes-chromosomes-chromatin.md)). Single-stranded DNA is much floppier.

Under twisting stress or in repetitive sequences, DNA can also fold out of B-form into alternative local shapes that matter in genomics and disease:

| Structure | Sequence trigger | Why you'll meet it |
|---|---|---|
| **Hairpin / cruciform** | Inverted repeat (palindrome-like) | Causes deletions, repeat slippage, and PCR/sequencing hiccups |
| **G-quadruplex (G4)** | Four runs of 3+ G's | Stacked four-G rings stabilised by potassium ($K^+$); enriched at promoters and telomeres; can stall polymerases |
| **R-loop** | Nascent RNA stays stuck to DNA template | Leaves the other DNA strand exposed and fragile ([Ch 04](04-dna-replication.md)) |

<details class="under-the-hood"><summary>Under the hood: persistence length and rarer non-B structures</summary>

- **Persistence length:** ~50 nm (~150 bp) for dsDNA at physiological salt, versus only ~1–5 nm for ssDNA.
- **G4 abundance:** G4-seq mapped **716,310** G-quadruplex-forming regions in the human genome (Chambers et al. 2015), enriched at promoters, 5′ UTRs, and telomeric `TTAGGG` repeats; cells use dedicated helicases to unwind them.
- **Other non-B forms:** **i-motifs** (C-rich complementary strand forming $C\cdot C^+$ pairs at slightly acidic pH) and **H-DNA / triplexes** (mirror-repeat polypurine·polypyrimidine tracts where a third strand tucks into the major groove).

</details>

## 10. How this was worked out, and what it immediately implied

Until 1950, many biologists assumed DNA was too simple to carry genetic information — proteins, with 20 letters, looked much more expressive. Three clues overturned that view in 1953:

```mermaid
graph TD
    C["<b>Chargaff 1950</b><br/>A = T, G = C;<br/>ratios vary by species"]
    F["<b>Franklin & Gosling 1952</b><br/>Photo 51 X-ray pattern:<br/>helix dimensions &amp; uneven grooves"]
    D["<b>Donohue 1953</b><br/>correct chemical base forms"]
    M["<b>Watson &amp; Crick 1953</b><br/>antiparallel double helix<br/>with A·T and G·C pairing"]
    R["<b>each strand specifies the other</b><br/>→ copying mechanism falls out immediately"]
    C --> M
    F --> M
    D --> M
    M --> R
```

The punchline of Watson and Crick's famous 1953 *Nature* paper was practical: **the structure immediately explained copying.** If A always faces T and G always faces C, unzipping the two strands produces two ready-made templates. Five years later, Meselson and Stahl proved cells actually copy DNA this way ([Ch 04](04-dna-replication.md)).

<details class="under-the-hood"><summary>Under the hood: Photo 51 details and historical credit</summary>

- **Photo 51** (May 1952) was an X-ray fibre diffraction image of hydrated B-DNA by Rosalind Franklin and Raymond Gosling: the central X-cross proved a helix; layer-line spacing gave a 34 Å repeat and 3.4 Å base spacing (~10 bp/turn); and a missing 4th layer line proved the two backbones are offset rather than opposite — creating the major and minor grooves.
- **Tautomers:** Watson's first models used the wrong chemical form (*enol*) of the bases until chemist Jerry Donohue corrected them to the *keto* form, making A·T and G·C snap into place.
- **Credit:** Franklin's unpublished data reached Watson and Crick without her permission. She died in 1958 at age 37, four years before the 1962 Nobel Prize was awarded to Watson, Crick, and Maurice Wilkins.

</details>

---

## Common misconceptions

| What people think | What's actually true |
|---|---|
| G·C pairs are stronger mainly because of their third hydrogen bond | In water, separating H-bonds just replaces them with H-bonds to water. GC-rich DNA is more stable mostly because **G and C stack better** |
| DNA is a rigid ladder | It is stiff below ~150 bp and flexible above it; bending and local opening are essential for function |
| Proteins must unzip DNA to read its sequence | The wide **major groove** exposes a unique chemical pattern for all four base-pair orientations, letting proteins read intact double-stranded DNA |
| `5'→3'` is just an arbitrary labelling convention | It reflects real chemical asymmetry — polymerases can only add new nucleotides to the `3'` end |
| Unwinding DNA locally has no side effects | Because cellular DNA ends are pinned, unwinding one spot creates overwinding torque ahead that topoisomerases must continuously relieve |
| Negative supercoiling means "wound too tightly" | The opposite — it means **underwound**, storing tension that makes opening the helix easier |
| Watson and Crick discovered DNA | They solved its 3D double-helix structure in 1953; DNA itself was isolated in 1869 and shown to carry genetic information in 1944–1952 |

## Worked example: why topoisomerases are not optional

Imagine RNA polymerase reading an ordinary 10,000-base human gene at typical speed (~2,000 bases per minute):

1. **Every ~10.5 bases is one full twist of the double helix.** Reading 10,000 bases means unwinding nearly **1,000 full turns** in five minutes (~3 turns every second).
2. **The polymerase can't spin freely** around the DNA because it is bulky and dragging a growing RNA tail — so the twist gets pushed into the DNA itself: **~3 overwound turns per second piling up ahead**, and **~3 underwound turns per second piling up behind**.
3. **A typical anchored chromosome loop can only absorb a few hundred turns of twist** before mechanical resistance jams the polymerase completely.
4. **Conclusion:** Topoisomerases aren't occasional janitors — they run nonstop behind every active gene and replication fork. And that's why drugs that freeze topoisomerases mid-cut (like ciprofloxacin in bacteria or etoposide and irinotecan in human tumours) shatter dividing cells so effectively.

<details class="under-the-hood"><summary>Under the hood: the exact supercoiling arithmetic</summary>

- Speed: $2{,}000\text{ bp/min} \approx 33\text{ bp/s} \implies 33 / 10.5 \approx 3.2\text{ turns/s}$.
- Total over a 10 kb gene (300 s): $10{,}000 / 10.5 \approx 952$ positive supercoils ahead and 952 negative behind.
- Torsional budget of a 100 kb anchored chromatin loop: $Lk_0 = 100{,}000 / 10.5 \approx 9{,}524$. At resting $\sigma \approx -0.06$, $\Delta Lk \approx -571$ turns — exceeded in under three minutes by a single polymerase!

</details>

## Connections

- **Back to:** [Ch 00](../part-00-orientation/00-the-whole-story.md) introduced base pairing; [Ch 01](../part-00-orientation/01-chemistry-and-cell-primer.md) showed how water and charge drive the helix shape.
- **Forward to:** [Ch 03](03-genomes-chromosomes-chromatin.md) wraps ~150 bp segments around histones; [Ch 04](04-dna-replication.md) deals directly with `5'→3'` extension and unwinding stress; [Ch 22](../part-04-gene-regulation/22-eukaryotic-transcriptional-regulation.md) uses major-groove reading; [Ch 36](../part-08-methods/36-core-molecular-methods.md) uses melting and annealing in PCR; [Ch 41](../part-09-genomics/41-data-formats.md) and [Ch 42](../part-09-genomics/42-read-alignment.md) rely on strand direction and reverse complements.

## Check yourself

**1. A regulatory protein needs to tell `GATA` apart from `GTTA` without opening the double helix. Which groove does it read, and why won't the other groove work?**

<details><summary>Answer</summary>

It reads the **major groove**, which exposes a distinct chemical signature for all four base-pair orientations (`A·T`, `T·A`, `G·C`, `C·G`). The two sequences differ only at position 2 (`A·T` vs. `T·A`), and in the **minor groove** those two orientations look chemically identical — so minor-groove binders sense local DNA shape rather than exact base identity.

</details>

**2. Two 20-base DNA duplexes have the exact same counts of A, C, G, and T, yet one melts 3 °C hotter than the other. How is that possible?**

<details><summary>Answer</summary>

Because duplex stability is dominated by **base stacking between adjacent letters**, not just total hydrogen-bond counts. Rearranging the same bases creates different neighbouring pairs (stacks), changing how tightly the helix holds together — which is why primer-design tools use nearest-neighbour models rather than simple GC%.

</details>

**3. Why do cells maintain DNA in a slightly *negatively supercoiled* (underwound) state, and what happens if you block topoisomerases during transcription or replication?**

<details><summary>Answer</summary>

Being slightly underwound stores gentle unwinding tension that makes it easier to open the helix at promoters and replication origins. If topoisomerases are blocked, overwinding torque builds up rapidly ahead of moving polymerases and stalls them — and drugs that trap topoisomerases mid-cut turn routine untangling into lethal double-strand DNA breaks.

</details>

**4. Why does reverse-complementing a DNA sequence — reversing the order *and* flipping A↔T, C↔G — matter when working with genomic files or DNA ML models?**

<details><summary>Answer</summary>

Because DNA strands are antiparallel and always read `5'→3'`. A gene on the opposite strand reads backwards along the reference sequence using the complementary bases. Forgetting to reverse-complement scrambles motifs, codons, and variant effects — which is why Bio-ML models either standardize strand orientation or enforce reverse-complement symmetry.

</details>
