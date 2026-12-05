# Construction correspondence and implementation notes

Version 1.0, based on the supplied `TA_Lines(4).zip` manuscript. Only rectangle presets are provided. Appendix D is excluded. Every generator emits an ordinary finite `ta-system/v1` definition; the engine has no access to its construction algorithm or target bounds when deciding legal moves.

## Recursive thin rectangles — Theorem 12

Parameters are integers n,k≥2 and recursion depth b≥0. At temperature 2, the passive base has k base-n digits and width L₀=2nᵏ+1. It includes a final overflow copy column. For i≥1, let q=n^(k−1) and Lᵢ=1+q(Lᵢ₋₁+2). The generator uses these exact widths rather than the theorem's asymptotic interval.

A source starts an ordinary child. Its completed bottom output admits Eᵢ, whose return signal scans lower-level bottom states and stops at the source. Source activation proceeds upward, and each active digit copies horizontally through opposite-parity child states. The destination's top marker is preserved. The increment and copy columns finish before placing the next source or final Xᵢ.

Explicit implementation choices complete the schematic diagrams:

- Upper-state families carry digit, parity, boundary role and a constant-size ordinary/programmed role tag. They do not carry coordinates or recursive levels.
- Ordinary initialization states are row-tagged and shared by parity. This costs O(k) states. Activated copies retain their vertical initialization glues, allowing delayed source tiles to attach after the return signal.
- A separate activated variant of each subsequent source avoids assigning an unrelated initial-column interface to it.
- Return rules scan only lower-level bottom states, the states that can occur in the completed child. They stop at all same-level source variants.
- Counter digit labels and copy flags carry parity and role. Eᵢ is shared between roles; its carry is paired with the western digit, which determines the role.
- Source and active digit states are not initially attachable. Attachment and activation are distinct events.

These finite families retain O(n+k+b) states. The model allows bonds to weaken after changes, so copied states need not retain every former glue. Source initialization interfaces do remain available where required. Each level adds at most one state change to each child tile. The construction is simulated at its nominal burnout or at a larger capacity by editing the system's burnout field.

## Exact-width thin rectangles — Theorem 13

Choose n=max(2,ceil(N^(1/(b(k−1)+k)))). Powers and decomposition boundaries use exact integer arithmetic, including correcting the initial floating-point root estimate.

For level i≥1, decompose M−1=t(Lᵢ₋₁+2)+r. If t=0, skip the level. Otherwise initialize its (k−1)-digit counter to q−t, grow t ordinary children, then append the lower-level construction for r, when r>0. There is at most one programmed block per level. Completion ports start the next block directly, without a connector column.

At level zero, a counter initialized to nᵏ−t has width 1+2t; a terminal suffix of at most two columns fills the remainder. Widths one and two are built directly. Since the height is at least two, these are narrow rectangle instances within the requested rectangle scope; they are not the deferred recursive line construction.

The role tag doubles only constant-size shared families; each programmed initialization costs O(k) states. The resulting state bound is O(n+k+b+kb), and O(n+kb) for b≥1. The b=0 option is the passive thin-counter base and retains O(n+k).

## Thick rectangles with one change — Theorem 19

The generator follows the explicit Appendix C tables. For L=log₂N and D=log₂L−log₂log₂L, it chooses h=ceil(2L/D), q=max(2,ceil(sqrt(floor(h/2)))), and B=ceil(sqrt(L/log₂L)), requiring h≤k≤N.

Each height-h address block has two columns. A unique overflow state gates downward activation; ordered row-address pairs decode the requested base-B digits. Address affinities are inherited using the maximum rule stated in the appendix. Counter tiles are passive. For a strip of width W≥3, set T=floor((W−1)/2), ε=W−(2T+1), and initialize to Bʰ−T. Including the two address columns gives width 2T+1+ε=W. Width two omits the counter.

Two disjoint strip copies form the scaffolds. The vertical copy transposes the full ordered tables: horizontal pairs become vertical pairs in reversed order, and conversely. No individual tile rotates. A cooperative filler state fills the remaining region. The residual-width zero and one cases use the appendix's special handling. All address tiles change at most once; all counter and filler tiles remain passive.

## Passive thick rectangles — Theorem 21

The passive initializer uses the two-digit address and flexible-affinity lookup method of Aggarwal et al., *Complexities for Generalized Models of Self-Assembly*, SIAM Journal on Computing 34(6), 2005, Theorem 5.1, Figure 4. [Primary paper](https://www.dna.caltech.edu/courses/cs191/paperscs191/aggarwal_etal2005generalized.pdf).

For an h-bit word choose q=max(2,ceil(sqrt(h))) and begin the two-column address counter at q²−h. Horizontal affinities encode each addressed bit. A documented boundary refinement adds prepare-cap states at low digit q−2: the endpoint bit attaches first and then selects the ordinary or unique final chain cap cooperatively. This makes the final cap safe to use as a scaffold completion port. The initializer uses at most 7q+2 states, has no transitions, and handles every h≥2.

Use h=max(2,ceil(log₂N)), binary passive counters, and the same scaffold geometry and width formulas as Appendix C. The extra maximum handles N=2 in the rectangle-only scope. The transition set is empty, so changing the numerical burnout capacity cannot enable any state change. The boundary refinement is an explicit implementation detail retaining the cited asymptotic bound, not a claim that the original figure printed these additional states.

## What validation establishes

`tests/verify.cjs` checks the actual exported systems with the generic engine. It checks dimensions, filled area, termination within a generous bound, seed-relative origin, and the maximum changes per tile. Coverage includes random, coordinate and reverse scheduling, larger burnout capacities, exact-width boundary cases, an independent move enumerator, and exhaustive executions of two small systems. Additional focused checks stress recursive parity reuse, transition-priority and attachment-priority schedules, and delayed source columns.

These are executable checks, not a Lean verification or a proof over all parameters and schedules. The implementation never clips a growing assembly to a target rectangle. The viewer's frame and target comparison are observational only.

## Limits

Browser resources limit explicit construction and simulation. The preset UI bounds widths by 200,000 and thin heights by 24; recursive lengths that exceed the width limit are rejected. The default execution budgets are 500,000 steps and 50,000 tiles. Visitors may increase them within the interface's bounds. Exhausting a budget is reported separately from terminality.
