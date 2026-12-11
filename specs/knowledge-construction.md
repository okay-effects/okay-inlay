# Knowledge, part 2: a theory of construction — laws and a research program (DRAFT, for later, 2026-12-11)

Continues `specs/knowledge.md` (§1–§11: profiles, cores, hierarchy, cuts, residency; §12: the constructions in a
paragraph each). That document says WHAT can be done with the structure; this one says what must be TRUE for each
construction to be trusted, how to measure it, and in what order to learn it. Written ahead of the experiments; nothing
here has been run. Every item is a statement that can fail.

## 1. A model as an assembly

Let a model be an assembly A = (T, B₁ … B_k, R): a trunk T, branches B_i (each a set of units with weights), and a
router R that sends an input to branches. In an MoE this is literal (experts and their gate); in a dense model the
branches are neuron groups and R is the activation pattern itself (implicit). Domains D_i are the inputs for which
branch B_i is responsible: profile mass of D_i inside B_i ∪ T is at least α_i (coverage, §2 of part 1).

The point of the formalism is that the constructions of part 1 §12 become operations on assemblies with LAWS, and a law
is something a test can break.

## 2. Laws of the operations

- **Locality of extend.** `extend(A, D)` returns A' = (T, B₁ … B_k, B_new, R') with only B_new and R' changed
  (R' on inputs outside D must equal R). Law: for every input x with R(x) ∌ B_new, A'(x) = A(x) exactly (bitwise on the
  same hardware). This is the strongest guarantee in the program; it is a unit test, not a statistic. It needs R' to be a
  strict extension (a new gate row with a margin) — to be designed (§4).
- **Completeness of remove.** After `remove(A, B_i)` no input is routed to B_i's units and the weights are gone.
  Law: profile of any corpus on A' has zero mass on B_i. Behaviour law (G2 of part 1): loss on D_i rises above a
  threshold; if it does not, D_i's knowledge lived elsewhere (in the trunk or another branch) — a finding about
  the model, not a failure of the tool.
- **Monotonicity of extract.** For S ⊆ S', loss_D(M|S) ≥ loss_D(M|S') on average; the curve loss vs |S| (coverage α)
  is the **cut curve** of a domain. Law: it is convex-ish and has a knee; the knee is the domain's footprint. If it has
  no knee the domain is not separable at that unit level.
- **Compatibility of compose.** Branches may be exchanged only between models whose units are ALIGNED. Define the
  alignment of two models' experts by the similarity of their weights (cosine of the expert matrices) and of their
  profiles on a shared corpus; for a model and its fine-tune the matching should be near identity. Law: transplanting
  a branch between aligned models changes loss on D by at most the donor's gap, and on other domains by ≈ 0.
  Unaligned models fail the law; the tool must refuse, not try.
- **Idempotence and composition of cuts.** cut(cut(M, S), S') = cut(M, S ∩ S'); extract then extend commutes with
  extend then extract where the domains are disjoint. These hold by construction; a failure means a bug.
- **Conservation of exact branches.** A compiled branch (okay-inlay) is exact on its domain by its own law; an
  operation must not change it (diff = 0) unless it names it. Compose/extend/remove keep every exact branch's law.

## 3. Measuring alignment and the router

- `align(M₁, M₂)`: per layer, match experts by weight similarity (Hungarian on 1 − cosine of the flattened matrices),
  report the matching quality; also by profile on a shared corpus. High quality → compose is allowed.
- The router is the hard part. Replacing a gate is a change of function for ALL inputs, not only the new domain.
  Options to compare: (a) a new gate row added with a bias so that it wins only where a domain classifier fires (the
  classifier is outside, e.g. okay-frames' reader; the gate sees the flag); (b) a learned gate row trained with the
  rest frozen and a penalty on changing old routing; (c) hierarchical routing: a domain router above the experts'
  router (the tree of part 1 §3 made literal), the cheapest to keep exact because the old path is untouched when the
  domain is not selected.
  Law to test for each: old-domain routing unchanged on a held-out corpus (fraction of tokens whose expert set changed).

## 4. Training budgets and curricula

- A branch's training data comes from its domain only; a trunk is frozen after the first stage. Test: how much of a
  domain's loss gap is closed by training the branch alone (the cut's recoverability, G3).
- Student shaping (part 1 §12.5): a student's per-layer expert counts follow the teacher's footprint curves; the
  hypothesis is that quality at a size beats a uniform student's. Test: same parameter budget, footprint-shaped vs
  uniform, on the domains' held-out loss.
- Distillation per branch uses the teacher's outputs on the branch's corpus; the profile of the student after
  training should match the teacher's cores (a check that the student learned the structure, not just the loss).

## 5. Where the knowledge actually is: three unit levels

The hierarchy can be built on experts (coarse, cheap), on neurons (fine, Goodfire), or on subcircuits (groups of
neurons with shared drivers and readers). Each later level gives a more exact cut and a harder operation (a neuron cut
leaves holes in an expert's matrices, so it saves compute only with sparse kernels or a repack). Program: show H2 on
experts first; if the knee is shallow, go to neurons for the footprint number; subcircuits only if neuron cuts
leave a gap that behaviour probes (G4) expose.

## 6. A research program, in order

Each stage ends with a number in `specs/knowledge.md` §8 and a yes/no for the stage's hypothesis; a stage that fails
changes the theory before the next begins.

1. **Profiles at scale** (H1, H2, H4): 20+ domains, 10+ samples each, experts and neurons; the footprint table, the
   cut curves, the same-language/different-field and same-field/different-language controls. Cost: prefill passes
   only. Output: the domain map of one model.
2. **Tree** (H3): cluster the profiles, measure containment and the trunk. Output: the hierarchy of the model, and
   its stability across corpora (open question 4 of part 1).
3. **Recoverable cut** (H5, G3, G4): cut to a domain, fine-tune briefly (LoRA or branch-only), measure loss, task
   accuracy and behavioural agreement with the whole model. Output: the first extract with a guarantee.
4. **Extend** (the locality law): add a branch for a new domain with one of the router designs (§3), prove old
   behaviour bitwise unchanged outside, measure the new domain. Output: the first law-bearing operation.
5. **Residency** (H6): domain-aware hot sets in the gateway against the global ladder on mixed traffic; needs the
   cooperative memory share (separate task) to be measured under two clients.
6. **Compose** across a base and a fine-tune of it (alignment first), then remove.
7. **Shaped student** from the footprints; compare with a uniform one.
8. **Exact branches** (okay-inlay) placed in a hierarchy: a compiled branch with its law beside learned ones.

Cheapest first: 1, 2 need no training and run on the machine in hours. 3 needs a LoRA pass. 4 is a few hundred lines
of router code and the strongest result if it holds.

## 7. What would make us drop or change the theory

- The cut curves have no knee for most domains (knowledge is spread): then extract is a loose compression, not a
  separation; keep residency (§5 of part 1) only.
- Cores of narrow domains are not inside their parents' (no tree): hierarchy is a naming convenience; use flat
  clusters.
- Profiles depend mostly on surface form (tokens' shapes), not on the facts: confirm with controls where the facts
  differ and the form does not (the same prose style, different subjects; paraphrase of one subject).
- Extend cannot be made local (every router change moves old routing): use hierarchical routing (c) or give up the
  strict law and replace it by a measured bound.
- A cut that scores on loss changes behaviour (G4 fails): loss is the wrong yardstick; use task and behaviour
  suites per domain from the start.

## 8. Relation to what exists, so work can start

- `mlx-scala`: `Qwen4.routingCounts` (profiles), `Qwen4.prune` (masks), `qwen4Domains` (the first measurement). A
  physical cut needs a loader that drops experts (the weights are mapped files; a repack tool or a skip list).
- `okay-mlx`: the ladder and residency (§5 of part 1); the gateway holds a model per process, so a domain-aware
  resident set is a handler on the existing hot-expert cache, not a new engine.
- `okay-inlay`: `domains.md` for the router's classifier side; `dsl.md` for exact branches; `forge.md` for training
  small adapters; `okay-teach` for lessons as extends.
