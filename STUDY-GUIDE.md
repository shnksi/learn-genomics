# Study guide

How to actually get through this, and what to do when it stops going in.

## The shape of the thing

62 chapters, **7 statistics chapters**, **5 optional SCA12-track chapters** (Part D), 17
problem sets, 13 labs. The goal is **functional competency on the biology side of Bio-ML**:
understanding the concepts, mechanisms, data quirks, and failure modes well enough to read
papers, work fluently with bioinformatics/ML libraries, and avoid biological mistakes in models.

The early foundational chapters (**Parts 0–1, Ch 00–08**) are deliberately streamlined into fast,
plain-English conceptual reads (~20 min each), with deeper chemistry, enzyme-subunit names, and
equations tucked into optional **Under the hood** boxes you can skip freely. Technical and
statistical depth ramps up gradually in later parts where it directly informs real genomics and
Bio-ML workflows.

At a steady, non-skimming pace the main sequence is roughly **90–135 hours of work**; the
optional D-track adds about **13–15 hours** on top (see below).

Three honest paces:

| Pace | Weekly commitment | Duration |
|---|---|---|
| Steady | ~4 h — two chapters, one problem set every other week | ~7 months |
| Committed | ~10 h — five chapters plus practice | ~3.5 months |
| Intensive | ~25 h — a part per week, labs on weekends | ~7 weeks |

The intensive pace assumes you can absorb the statistics track quickly. It will not leave much
in long-term memory without the question banks. Note that **Parts 3 and 4 carry six chapters
each**, not five — [Ch 20A](part-03-genome-instability/20A-bacterial-and-phage-genetics.md) and
[Ch 25A](part-04-gene-regulation/25A-developmental-genetics.md) sit inside them — and **Part 7
carries four**, not three, since
[Ch 35A](part-07-molecular-evolution/35A-speciation-and-ecological-genetics.md) sits at its end.
So "a part per week" is a heavier week in those three than elsewhere.

## The order that works

**Chapter 00 before anything else.** It's the whole subject at low resolution and it's what
makes the rest cohere. Skipping it is the single most common way to end up with a pile of
disconnected facts.

**Then straight through 01 → 58, pausing for the statistics track where indicated.** The
dependency structure is real, and the statistics is part of it.

**Three chapters carry a letter suffix.** [Ch 20A](part-03-genome-instability/20A-bacterial-and-phage-genetics.md)
(bacterial and phage genetics) is read between Ch 20 and Ch 21;
[Ch 25A](part-04-gene-regulation/25A-developmental-genetics.md) (developmental genetics) is read
straight after Ch 25; [Ch 35A](part-07-molecular-evolution/35A-speciation-and-ecological-genetics.md)
(speciation, hybridisation and ecological genetics) is read straight after Ch 35, closing Part 7.
They are full chapters, not appendices — Ch 21's central tool is built in 20A §4, Ch 37 and Ch 38
both assume 25A's gene-targeting grammar, and 35A is where Ch 27's *N*<sub>e</sub>, Ch 28's
inbreeding depression and Ch 34's *D*-statistic are finally spent on a decision. The suffix is a
numbering convention borrowed from the S-track, so that inserting them did not renumber Ch 21
through Ch 58 and break several thousand cross-references.

```mermaid
graph LR
    A["Part 1<br/>molecular"] --> B["Part 2<br/>transmission"]
    A --> D["Part 4<br/>regulation"]
    B --> C["Part 3<br/>instability"]
    C --> D
    B --> E["Part 5<br/>population"]
    E --> F["Part 6<br/>quantitative"]
    E --> G["Part 7<br/>evolution"]
    A --> H["Part 9<br/>genomics"]
    H --> I["Part 10<br/>functional"]
    E --> J["Part 11<br/>human/statistical"]
    F --> J
    I --> J

    S12["S1 S2<br/>probability,<br/>distributions"] --> B
    S34["S3 S4<br/>estimation,<br/>testing"] --> B
    S57["S5 S7<br/>variance, regression,<br/>high-dimensional"] --> E
    S6["S6<br/>likelihood,<br/>Bayes"] --> F

    S12 --> S34 --> S57 --> S6

    A --> D12["D1 D2<br/>neuron, cerebellum,<br/>PP2A"]
    C --> D3["D3<br/>repeat-expansion<br/>disorders"]
    J --> D3
    D12 --> D45["D4 D5<br/>SCA12"]
    D3 --> D45

    style S12 fill:#eef,stroke:#88a
    style S34 fill:#eef,stroke:#88a
    style S57 fill:#eef,stroke:#88a
    style S6 fill:#eef,stroke:#88a
    style D12 fill:#fee,stroke:#a88
    style D3 fill:#fee,stroke:#a88
    style D45 fill:#fee,stroke:#a88
```

The statistics chapters are not all read *between* parts. S1–S2 come before Part 2 begins, but
**S3–S4 land inside Part 2** (before Ch 12), **S5 and S7 inside Part 5** (before Ch 28), and
**S6 inside Part 6** (before Ch 32). The arrows above show what each one feeds; the linear order
below shows where each one goes. The S-track also has a strict internal order — S6 builds on
S3, S4 and S5, which is why it cannot come earlier however much Ch 14 would like it to.

### Where the statistics goes

Read each **before the chapter named**, not merely before the part. The genetics chapters assume
it and will not re-teach it — and three of these insertion points fall *inside* a part rather than
between two.

| Read | Before | Why it can't wait |
|---|---|---|
| [S1](part-S-statistics/S1-probability.md), [S2](part-S-statistics/S2-distributions.md) | **Ch 09** | Crosses are probability problems; S2 also pre-teaches the p²:2pq:q² arithmetic Ch 10 and Ch 13 use |
| [S3](part-S-statistics/S3-sampling-and-estimation.md), [S4](part-S-statistics/S4-hypothesis-testing.md) | **Ch 12** | Ch 12 is χ² with an estimated parameter, α, critical values and power. It does not gesture at hypothesis testing — it computes with it, and Check-yourself Q4 demands the power calculation back |
| [S5](part-S-statistics/S5-variance-and-regression.md), [S7](part-S-statistics/S7-high-dimensional-data.md) | **Ch 28** | *F*<sub>ST</sub> *is* a variance ratio and LD *is* a correlation; Ch 28's PCA/eigenvector argument is unreadable without S7 §5, and S7 §5 needs S5 |
| [S6](part-S-statistics/S6-likelihood-and-bayes.md) | **Ch 32** | Interval mapping is a finite-mixture likelihood and LOD is a likelihood ratio. S6 itself builds on S3, S4 and S5, so it cannot come earlier |

The full linear order — with the optional D-track's insertion points in the same bracket
notation:

```
00 01 · 02–08 · [D1 D2] · [S1 S2] · 09 10 11 · [S3 S4] · 12 13 14 15 · 16–20 20A · 21–25 25A ·
26 27 · [S5 S7] · 28 29 · 30 31 · [S6] · 32 · 33 34 35 35A · 36–54 · [D3] · 55–58 · [D4 D5]
```

**Part 2 carries the heaviest statistics load** — about 1 h 40 m of S3 and S4 between Ch 11 and
Ch 12, on top of seven chapters. That is not an accident of scheduling. Ch 09–11 are mechanism and
counting; Ch 12 is where the subject turns to inference and never turns back. The statistics
belongs at that seam.

**S5 is the one to not skip.** Variance appears in 36 of the 62 genetics chapters, and the whole
of quantitative genetics is written in the language of variance components. If you read only one
statistics chapter, read that one.

**Running S-track code before the late labs:** S1–S7 demonstrate statistical ideas on files that
are ordinarily generated by later labs (`lab-02` through `lab-09`). If you follow the reading
order above and reach S1 before doing those labs, run
`python part-S-statistics/setup_s_data.py` once from the repo root. It creates matching synthetic
datasets in `labs/data/` *only* for files that do not yet exist (real lab outputs are never
overwritten), so every code cell in S1–S7 runs immediately.

The tempting shortcut — jumping straight to Part 9 because sequencing and file formats look
like the "computational" bit — produces someone who can run a pipeline and cannot say what
the output means. Part 11 in particular is unreadable without Part 5.

### Where the SCA12 track goes

[Part D](part-D-sca12/D1-neurons-and-the-cerebellum.md) is optional, and its five chapters
have three insertion points rather than one:

| Read | After | Why there and not later |
|---|---|---|
| [D1](part-D-sca12/D1-neurons-and-the-cerebellum.md), [D2](part-D-sca12/D2-kinases-phosphatases-and-pp2a.md) | **Ch 08** | Neurobiology and PP2A biochemistry stand on Part 1 alone; read them any time after Ch 08, together or years apart |
| [D3](part-D-sca12/D3-repeat-expansion-disorders.md) | **Ch 54** | The repeat-disorder taxonomy assumes Ch 16's mutation mechanics, Ch 11's anticipation and Ch 54's rare-disease pipeline; [lab-11](labs/lab-11-repeat-genotyping.md) follows it |
| [D4](part-D-sca12/D4-sca12-from-repeat-to-phenotype.md), [D5](part-D-sca12/D5-sca12-population-clinic-therapy.md) | **Ch 58** | The disease itself spends nearly everything — population genetics, ACMG, ethics — so it closes the course; [lab-12](labs/lab-12-expression-and-isoforms.md) follows D4, [ps-17](problem-sets/ps-17-repeat-disorders-and-sca12.md) follows D5 |

The cost is about **13–15 hours**: roughly 8.5–9 h of reading (D1 runs ~80 min; D2–D5 run
~95–130 min each and include mid-chapter stopping points for two-session reading), ~2 h for
the two labs, and 2–3 h for the problem set. At the steady pace that is three to four extra
weeks; at the committed pace, about a week and a half; at the intensive pace, a long weekend at
the end. Nothing in the main sequence depends on any of it — the track spends the course's tools
on one disease rather than adding new prerequisites.

## Using the practice material

### Problem sets — think before revealing

Solutions are folded into `<details>` blocks. This is deliberate. **Checking your own mental
model** before revealing an answer catches subtle misunderstandings that passive reading hides.
You don't need to grind tedious hand-arithmetic that Python or a library would do for you —
focus on setting up the reasoning, spotting the biological trap, and checking order-of-magnitude
intuition.

A problem you got wrong is worth more than three you got right. Note *why* — misread the
cross, wrong null hypothesis, forgot the sex chromosomes are hemizygous — because the error
patterns repeat.

### Labs — run them, don't read them

The labs use real public data and real tools. [`lab-00`](labs/) builds the environment; do
it before you need it, because bioinformatics installation problems are their own special
misery and you don't want them between you and a concept.

Every lab has been executed on macOS (Apple Silicon) during writing. If a command fails
anyway, that is worth knowing — tool versions drift, and debugging it is genuinely part of
the skill.

### Question banks — spaced repetition

Genetics has a large irreducible vocabulary. You cannot reason about non-homologous end
joining if you have to look up what it is every time.

```bash
python reference/to_anki.py question-banks/ --out anki-import.tsv
```

Then import the TSV into Anki (by default it emits four columns — `Front`, a concise atomic
`Back`, the full explanation in `Notes`, and `Tags`; pass `--legacy` for the original 3-column
`Front / Back / Tags` layout). Twenty minutes a day of review will
do more for retention than re-reading chapters.

## When it stops going in

**If the molecular detail feels arbitrary** — you're memorising machinery without knowing
what it's for. Go back to Chapter 00 and locate the piece in the overall story.

**If the classical genetics feels tedious** — it's a probability exercise wearing a costume.
Chapter 12 reframes it in terms you already have. The reason it's taught with peas and flies
is historical, not pedagogical.

**If the maths feels hand-wavy** — it shouldn't. Every formula in
[`reference/formulas.md`](reference/formulas.md) links to the chapter that derives it. If a
step isn't shown, that's a defect worth flagging.

**If the genomics feels like a tool catalogue** — that's the failure mode of most genomics
teaching. The tools change every three years; the ideas underneath (suffix arrays, graph
traversal, hidden states, multiple testing) don't. Learn those and the tools become
implementation details.

## What functional competency actually means

By the end you should be able to:

- Read a research paper in genetics, genomics, or Bio-ML and follow both the biology and the methods
- Reason cleanly about how DNA, chromatin, transcription, splicing, translation, and proteins behave — and where common pipeline/ML assumptions break (strand orientation, repeats, GC dropout, pausing, synonymous splice variants, NMD, AlphaFold limits)
- Understand inheritance patterns, pedigrees, and what heritability does (and does not) mean
- Take raw sequencing reads to called variants and say what each step can get wrong
- Interpret and critique GWAS, polygenic scores, RNA-seq, single-cell, and epigenomics data
- Interpret a clinical variant conceptually (loss-of-function vs. gain-of-function vs. dominant-negative, splicing, population frequency) and know where evidence runs out
- Distinguish, in any claim about genes, models, and traits, what the evidence supports from what it doesn't

That last one is the point of the whole exercise.

### The caveat: this is not wet-lab bench competence

**All 13 labs are computational.** They use real public data and real tools, and the skill they
build — taking reads to variants to an interpretation, and knowing what each step can get wrong
— is directly transferable to Bio-ML engineering and research.

What this course does **not** teach is hands-on bench work: pipetting, sterile technique,
running gels, troubleshooting physical PCR reactions, or maintaining live organisms. You will
finish able to understand experimental designs, interpret their data, and communicate smoothly
with wet-lab biologists without having worked at a bench yourself.
