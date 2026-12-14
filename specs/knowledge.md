# Knowledge: a theory of managing a model's knowledge by units and domains (DRAFT, 2026-12-11)

Status: a first draft written to be argued with. Nothing here is proved; every claim is marked with how it would be
checked, and the one experiment so far (§8) is a shallow probe, not a test. The deep checks come after this theory is
agreed (the operator's order, 2026-12-11).

Starting point: Goodfire, "Neurons as an interpretable basis" (2026-11-10): the neurons of a language model (Qwen3.6-35B-A3B)
are sparse, have few modes, and can be grouped by what drives them and what reads them. Our additional question: can
that structure be used to MANAGE knowledge — to say where a domain lives, cut a model down to it, keep the hot part
in memory, arrange domains in a hierarchy — and what laws must hold for that to be trusted?

## 1. Objects

- A **model** M has **units** U: the smallest parts we can switch on or off independently. Levels, coarse to fine:
  layer, expert (a routed MLP: 256 per layer in Qwen4), neuron (a hidden unit of an expert: 512 per expert), head.
  A unit set S ⊆ U is a **cut**: M|S is the model with every unit outside S never used.
- A **domain** D is a distribution over inputs, given by a corpus sample (code; Polish statutes; a project's
  documents). A domain is data, not a name.
- The **profile** of a domain: π_D(u) = the share of D's routed activation mass that falls on unit u (sums to 1 per
  layer). Knowledge is represented by USE: a unit belongs to a domain to the degree the domain uses it. What a unit
  "means" (Goodfire's modes, subcircuits) is a refinement of the profile, not a prerequisite.

## 2. Measures (all computable from a forward pass, no training)

- **Divergence** d(D, D'): Jensen–Shannon divergence between the profiles, per layer, averaged (0 identical, 1
  disjoint, in bits).
- **Noise floor** ν(D): d between two disjoint samples of the SAME domain. A domain structure is real only where
  d(D, D') ≫ max(ν(D), ν(D')).
- **Coverage** cov(S, D) = Σ_{u∈S} π_D(u): the share of D's work that stays inside the cut S.
- **Core** K_D(α): the smallest set (per layer) with coverage α of D; its size |K_D(α)| / |U| is D's **footprint**.
  A narrow domain has a small footprint; a general one is wide.
- **Specificity** of S for D against D': cov(S, D) − cov(S, D'). A core is useful as a cut only where this is large.

## 3. Hierarchy

Domains refine each other by narrowing the corpus: language ⊃ field ⊃ topic ⊃ project. The hypothesis (H3): their
cores nest approximately, K_D'(α) ≈ K_D(α) on the shared part, so the cores form a tree:

- the **trunk** G = the units every domain of the family uses (intersection of cores at a high α): syntax,
  formatting, general reasoning;
- a **branch** for each domain = K_D \ G;
- the tree is obtained from the profiles themselves: agglomerative clustering with d as the distance. The tree's
  shape is a measurement of the model, not a design.

Laws to check (each an experiment, §9): (L1) cores of two samples of one domain nearly coincide (stability);
(L2) a narrower domain's core is mostly inside its parent's (containment); (L3) the trunk is small and shared (a cut
to the trunk alone loses everything domain-specific and little else).

## 4. Operations — an algebra over cuts

| operation | meaning | notes |
|---|---|---|
| `profile(M, corpus)` | π_D | one prefill pass over the sample |
| `core(π, α)` | K_D(α) | per layer, by mass |
| `S ∪ S'`, `S ∩ S'`, `S \ S'` | combine / share / what is unique | sets of units |
| `distance(π, π')` | d | JS; also on cores: 1 − Jaccard |
| `cut(M, S)` | M|S | a mask first (a measurement), a physical subset later |
| `diff(M, M')` | what training moved | profile before/after a fine-tune on D: which units a lesson touched |
| `fit(S, B)` | the cut within a budget | §5 |

Everything is a pure function of the weights and a corpus sample, so each operation is an effect with a handler
(a measurement, a mask, a file), as the rest of okay is.

## 5. Control: memory is the resource

A cut matters in practice because memory is finite (36 GB beside a 22 GB model). The gateway already manages ONE
profile: the ladder of hot experts (64/32/16 a layer) keeps the experts most picked over everything seen; the rest
are read from the mapped pages at a miss. The theory generalises it:

- Cost of a request in domain D under a resident set R: misses(R, D) = 1 − cov(R, D), each miss a page-in.
  Decode speed falls with the miss rate (measured: 5–6 tok/s thrashing, 12–20 with the working set resident).
- **Resident-set choice**: maximise expected coverage Σ_D p(D)·cov(R, D) under |R| ≤ B. Coverage is monotone
  submodular, so the greedy choice is within (1 − 1/e) of the best, and cheap.
- **Domain-aware residency**: when the request's domain is known (read from the first tokens or the client — a cheap
  classifier, the okay-frames reader), swap the resident branch, keep the trunk. Without a classifier the best R is the
  global profile (today's ladder).
- **Sharing**: two gateways on one model share weights as mapped pages; their resident sets and budgets should be
  planned jointly (the cooperative memory share, a separate task).
- **Fallback**: a request outside every known domain (all coverages low) is detected by its own profile (too much mass
  on units outside R) and served by the whole model; the cut never answers what it cannot cover. This is the
  abstention rule of okay-frames applied to units.

## 6. What a cut costs: guarantees we want

A cut is trusted only with a number attached, from held-out text:

- (G1) loss on D rises by at most ε (nats a token) — and on tasks of D, accuracy by at most ε';
- (G2) outside D the loss may rise a lot — that is the point — and is MEASURED, not assumed;
- (G3) after a short fine-tune of the cut on D the loss returns near the whole model's (Goodfire: sparsified models
  need a light SFT/RL pass to keep reasoning; without it they loop and over-check);
- (G4) the cut's behaviour on a probe set of D is identical in kind, not only in score (agreement of answers, not just
  loss): loss can hide changed behaviour.

## 7. Confounds and honesty

- **Language vs knowledge**: domains that differ in language and format will differ in experts for that reason alone.
  Separate by controls: same language, different field (code / prose / career text in English), same field, different
  language (a statute in Polish vs English). Only the residual is "knowledge".
- **Experts vs neurons**: experts are the containers; Goodfire's results are about neurons inside them. An expert may
  mix modes; a cut by neurons is finer and may be much more specific. Start with experts (cheap), refine to neurons.
- **Use is not knowledge**: a unit used on D may be needed for form, not facts. G1–G4 are what distinguishes them.
- **Prefill vs generation**: profiles measured on prefill (reading) may differ from those on generation (producing).
- **Sample size**: one 3000-token sample per domain is a probe. The deep check needs many samples per domain.

## 8. Evidence so far (shallow, 2026-12-11)

`qwen4Domains` (mlx-scala `llm/src/test/scala/mlx/llm/Qwen4Domains.scala`), Qwen4-35B-A3B, 3000 tokens a sample, prefill
only, routed experts per layer, 40 layers:

- Noise floor ν: 0.04–0.07 bits. Between domains d: code–en 0.40, code–ru 0.49, code–pl 0.69, en–ru 0.36, en–pl 0.68,
  pl–ru 0.46. Divergence is 5–10× the floor.
- Coverage by the top quarter (64 of 256) of experts of a domain's sample A, on sample B of each domain: on its own
  domain 0.76–0.85 (uniform would be 0.25); on others 0.16–0.53 (en/ru closest, code/pl farthest).
- Layers where domains differ most: 19, 20, 24, 32, 34, 36, 37, 38 (deep, not the first layers).
- English-only control (`DOMAINS=code,en,jobs,ru`; `jobs` = career texts, the same language as `en` = CS prose):
  en–jobs d = 0.51, larger than en–ru 0.36 (a different language): the divergence is not mainly language. Coverage of
  a domain by its own top quarter 0.76–0.83, on the others 0.19–0.53.
- Shallow cut probe (loss in nats a token on 1200 held-out tokens, no fine-tuning; only a domain's top quarter of
  experts per layer may be picked; whole model: code 1.52, en 2.10, jobs 1.89, ru 2.14):
  cut to code: code 1.66 (+0.14), en 2.74, jobs 3.02, ru 6.40; cut to en: en 2.46 (+0.36), code 3.14, jobs 2.98, ru 6.39.
  A quarter of the experts keeps code almost intact (+9%) and costs the others far more, as G2 expects.

What this supports: H1 (profiles differ far above noise), a weak form of H2 (a quarter of the experts covers most of a
domain's picks, and for code a cut to them costs +0.14 nats), and a first sign for H4 (same-language fields differ as
much as languages). It does NOT yet test H3 (nesting), G3/G4 (fine-tune, behaviour) nor task accuracy; one sample per
domain.

### 8.1 Stage 1 at scale (2026-12-14)

`qwen4Profiles` (mlx-scala branch feature/qwen4, c45be30): 18 domains (scala, java, rust, swift, zig, lean, go, ts,
python, shell, yaml, css, en-cs, en-specs, en-jobs, en-docs, ru, pl-law), 6 samples of 2000 tokens each, prefill only,
Qwen4-35B-A3B, 40 layers x 256 experts. Run 55 minutes. Matrix: `specs/data/knowledge-stage1-matrix.csv`.

- **H1 holds at scale.** Split-half noise 0.02–0.24 (css 0.24, en-docs 0.14, scala 0.12 are the noisy ones: mixed
  content); most domains 0.02–0.07. Between-domain distances 0.05–0.69 (diagonal of the matrix is the noise).
  Closest pairs: go–python 0.05, ts–go 0.06, lean–scala 0.07, ts–python 0.07, zig–scala 0.09, en-specs–en-cs 0.10.
  Farthest: pl-law from everything (0.42 to ru, 0.46+ to the rest), css from English prose (0.46–0.54).
- **H2: footprints are large when one asks for 80–90% of picks**: 80% of picks need 16–36% of the experts (pl-law
  0.16, lean 0.22, zig 0.23 smallest; yaml 0.36, java 0.33 largest); 90% need 27–52%. So "a quarter covers most" of
  §8 is the right order for 70–80% coverage, not for 95%. Cores are smaller for narrow, formal domains.
- **H3: cores nest into a tree, with a shared trunk.** Average-linkage tree: {lean, scala, zig} -> {+java, rust}
  (JVM/systems languages, heights 0.11–0.17) -> {yaml, shell, swift, ts, go, python} (scripting, heights 0.06–0.21)
  -> css -> {ru, en-jobs, en-docs, en-cs, en-specs} (natural language, 0.11–0.33) -> pl-law outermost (0.59).
  Structure follows the kind of text (typed languages / scripting / prose), then language. Trunk per layer (cores at
  80%): in every domain's core 0.5 experts, in at least half of the domains 61, in any 212 of 256. So there is
  NO real shared trunk by this measure: almost every expert is core somewhere; what is shared is a soft overlap.
- **H4 again**: en-jobs is 0.21–0.27 from en-docs/en-specs, closer than to code but farther than en-cs–en-specs
  0.10: field matters inside one language; ru sits nearest to English specs (0.25), not to pl-law (0.42).

Consequences for the plan: a *hard* trunk-plus-branches cut is not supported (trunk is ~0 experts); a *soft* one is:
residency by domain (H6) and per-domain hot sets (a third of the experts covers 80% of picks) have support; an
extraction by "core at 80%" keeps a third of the experts per domain and the overlaps between related domains are
large (typed-language cluster shares most). Untested: H5 (fine-tune), H7, generation vs prefill, neurons.

## 9. Hypotheses and the deep checks (after the theory is agreed)

| | claim | check |
|---|---|---|
| H1 | profiles of domains differ far above the split-half floor | done (§8.1: 18 domains x 6 samples) |
| H2 | a small core covers most of a domain (footprint ≪ 1) | core size vs α for each domain; neurons as well as experts |
| H3 | cores nest into a tree; a small shared trunk exists | clustering of profiles; containment and trunk measures |
| H4 | the difference is knowledge, not language | same-language / same-field controls (§7) |
| H5 | a cut keeps D's quality (G1) with a light fine-tune (G3) | loss and task accuracy of M\|K_D before / after SFT |
| H6 | residency by domain beats the global ladder | decode speed and misses on mixed traffic, domain-aware vs global hot set |
| H7 | the fallback rule detects out-of-domain requests | held-out other-domain text through a cut: coverage-based detector's accuracy |

## 10. Relation to the rest

- `specs/domains.md`: a domain there is a SPACE of meanings with an exact engine; here a domain is a corpus profile in a
  model. They meet at the router: the classifier that reads the request into a domain (okay-frames) selects the
  resident branch; the exact engine answers what the space covers, the model what it does not.
- `okay-teach`: a lesson = a diff (§4): which units a lesson changed shows whether it landed in the right branch.
- okay-mlx gateway: the hot-expert ladder is the global-profile special case of §5; `routingCounts` in mlx-scala is the
  profile measurement.

## 11. Open questions

1. Is the unit of knowledge the expert, the neuron, or a subcircuit (Goodfire)? Likely the answer differs by layer.
2. Is the profile stable under quantization and under fine-tuning (does `diff` stay small and local)?
3. How should the trunk be defined when no domain is "everything" — by a weighted mix, or by a held-out general corpus?
4. Is the tree an artefact of corpus choice? (Repeat with different corpora for the same domain name.)
5. What is the right control signal for residency under two competing clients (the cooperative budget)?

## 12. Construction: building models from the structure (a direction, 2026-12-11)

If a model's knowledge is a hierarchy of unit sets with measured profiles (§3), the profiles are not only a description
but a BILL OF MATERIALS: a model can be assembled, grown and edited by operating on its parts. The operations of §4 get
constructive counterparts. Each is a hypothesis with the check that would make it a result.

1. **Extract** — `extract(M, K)`: a new, physically smaller model holding trunk ∪ branch(es) for the chosen domains
   (the cut of §4 with the other experts' weights removed, not masked). A phone-sized model for one field out of a
   35B one. Check: G1 and G3 of §6 at the physical size; speed and memory measured.
2. **Compose** — `compose(M₁|S₁, M₂|S₂, …)`: take a trunk from one model and branches from several that share an
   architecture and a vocabulary (same family: Qwen3.6 / Qwen4 variants, a model and its fine-tunes). Experts of a
   fine-tune of the same base are close to the base's, so a branch transplanted from a fine-tune is plausible; across
   unrelated models it is not (the units are not aligned). Check: transplant a code branch from a code fine-tune into
   the base; loss and behaviour on code vs the donor, no loss elsewhere.
3. **Extend (grow a branch)** — `extend(M, D)`: add new experts for a new domain, widen the router to send D to them,
   freeze the trunk and the old branches, train only the new branch on D. Old domains cannot be forgotten, because
   their units are not touched (a structural guarantee, checkable by `diff(M, M')` showing no change outside the new
   branch). This is the controlled form of continual learning and of the lessons of okay-teach: a lesson has a place.
4. **Edit / remove** — `remove(M, branch)`: knowledge that must go (private data, a licence, a wrong domain) is a
   branch to delete, verified by profile (the units are gone) and by probes (the model fails on D, G2), instead of
   hoping a fine-tune unlearned it. Check: delete a branch, measure the loss on D rises, elsewhere does not.
5. **Shape a new model by measurement** — a student MoE's design taken from a teacher's footprints: how many experts
   a domain needs (|K_D(α)|), how wide the trunk is, which layers carry domain differences (19–20 and 32–38 in Qwen4,
   §8: the deep layers), so the student is narrow where the teacher's domains do not diverge and wide where they do.
   Initialise from the teacher's cores (pruned experts, not random), then distil per branch on its domain.
   Known relatives: sparse upcycling, branch-train-mix, MoE pruning; what is new is that the plan comes from the
   measured hierarchy and the guarantees of §6, not from a recipe.
6. **Compile exact branches** — okay-inlay compiles programs into weights (specs/dsl.md): units whose meaning is not
   learned but EXACT (a lookup, a quote copier, a calendar). In a model with a hierarchy they are one more kind of
   branch with a known profile and a known law, placed where the router already sends their domain. A model becomes
   learned branches plus compiled ones, each with a declared guarantee. The reader of `specs/domains.md` is the router
   from a request to such a branch.
7. **Generate for a project** — from a project's own corpus (its code, documents, tickets): profile it, find its core,
   extract (1) and fine-tune (G3) a small model that is mostly that project. The loop okay-teach and okay-forge
   already run (models teaching models) gets a target shape instead of "a LoRA".

What it takes before any of this is a result: the deep checks of §9 (H2–H5 first, because every construction
rests on a core being small and a cut being recoverable), then one construction at a time, smallest first:
`extract` for a single domain (1), then `extend` (3), whose guarantee is the cleanest.

What it is not: generating a model from nothing. Everything above rearranges knowledge a trained model already
holds; the training signal still comes from a teacher and a corpus. The theory says where knowledge lives and
which parts can be moved, grown or removed, and with what proof.
