# Y₃₂₃ Superposed Reference Sheet

Built from the "faithful simulation" conversation (steps 1–5), the Companion for the Next Version, the b1b2 notes, and Papers 14, 16–27. Written to be handed to a new conversation as one document.

---

## 0. How to read this sheet (stance)

1. **No form of Y is "the correct one".** Several variants of Y appear in your files. Where they differ, each is a perspective on one object, and each gives its own structure. When two sources disagree, record both and say which form each belongs to. Do not silently correct either.
2. **A result from one form, seed or run speaks only for that.** Section 3 lists what is shared between forms and what is not.
3. **The standard of the simulation:**
   - No fitting. A number enters only by derivation from the matrix, its cascade, or a stated axiom.
   - Measured values are never inputs, except one unit of scale (the electron mass). They are used afterwards, for comparison.
   - Every quantity gets a derivation chain and one tag.
   - An open link is work to do: name the missing step and try to derive it.
4. **Tags used here**
   - **derived**: follows exactly from the matrix or a stated axiom.
   - **measured**: computed numerically on the matrix; reproducible with Section 15.
   - **axiom**: stated, not derived here (often from the papers).
   - **choice**: a modelling decision that other readings could make differently.
   - **open link**: a missing step, with the test that would settle it.
   - **hint**: a resonance noticed, not established.
   - **paper**: taken from the old papers (pre-Lean), not re-derived.
5. The Standard Model is used as a guide only. The matrix is followed where it leads.

---

## 1. Notation and slots

State ψ ∈ ℂ⁷, slot order (index: name):

| 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|
| τ | a1 | a2 | b1 | b2 | x | η |

Legacy names (older code and papers): τ, φ₁, ξ₁, φ₂, ξ₂, c_re, c_im.

- **N** = {τ, a1, x} (slots 0, 1, 5): the nilpotent block. Transient.
- **M** = {a2, b1, b2, η} (slots 2, 3, 4, 6): the material block. Persistent.
- Y has **zero entries between N and M** (the "Theorem P" decoupling).
- Basis orders used below: N as (τ, a1, x) or the chain m→τ→p; M as (a2, b1, b2, η).

---

## 2. The matrix (Form A) and its variants

### 2.1 Form A entries (the main working form)

| entry | value |
|---|---|
| Y[τ,a1] | −i |
| Y[a1,τ] | +i |
| Y[τ,x] | (−1+i)/√2 = −e^{−iπ/4} |
| Y[x,τ] | (1+i)/√2 = e^{+iπ/4} |
| Y[a2,b1] | +1 |
| Y[b1,a2] | −1 |
| Y[b1,b2] = Y[b2,b1] | 1/√2 |
| Y[b2,η] | −i√3/2 |
| Y[η,b2] | +i√3/2 |

Every edge is purely Hermitian or purely anti-Hermitian, never mixed:
- Hermitian edges: τ–a1, b1–b2, b2–η.
- Anti-Hermitian edges: τ–x, a2–b1.
- So Y = H + A exactly (H = (Y+Y†)/2, A = (Y−Y†)/2). [measured]

### 2.2 Variants (kept as perspectives)

| Variant | What differs | Consequence |
|---|---|---|
| **Form A** | Y[τ,x] = −e^{−iπ/4} | N block nilpotent, Y_N³ = 0. N sector dies in 3 ticks. |
| **Collapsed form** | Y[τ,x] = −(1+i)/√2 = −e^{+iπ/4} (Lean §38: "collapsed −(1+i)ω"), Y[x,τ] = (1+i)/√2 kept | M block identical to Form A. N-block eigenvalues satisfy λ² = Y[τ,x]Y[x,τ] + 1 = 1 − i, so \|λ\| = 2^¼ and phase −22.5° per tick. [checked in step 5d; corrects an earlier version of this table] |
| **33-Papers summary table** | Y[τ,x] = −(1+i)/√2 = −e^{+iπ/4}: the **same entry as the collapsed form** | Not nilpotent: ‖Y²τ‖ = 1.41, Y³ ≠ 0. So the "transcription difference" in the Companion is the collapsed form seen from the summary table. |
| **Y[τ,x] = 1 variant** | Y[τ,x] = 1, Y[x,τ] = (1+i)/√2 kept | N-block \|λ\| = 1.359, ‖Y_N³‖ = 3.70. A third form; Y[x,τ] for it needs checking against your file. |
| **Lean §38** | Y_gen[x,τ] = e^{iπ/4}, Y_gen[τ,x] = −e^{−iπ/4}, against the "collapsed" (1+i)ω | Same number in one entry, conjugate in the other. |
| **Native magnitudes Y_gen** | "Ideal" operator with native magnitudes {0,1,1,√2,√2,√3,√3} | Uncollapsed reading, see Section 5. |
| **Yo-Yo (yoyo.lean)** | Extended Y†Y spectrum with **9** values: {0³, (7−√17)/8 ×2, (7+√17)/8 ×2, 3 ×2} | A different object from the 7×7 Y. Not an erratum of Y's spectrum. |

**Key fact:** Forms A, collapsed (= 33-Papers entry), and Y[τ,x] = 1 share exactly the same M block. Any result that depends only on M holds for all of them. [measured]

Other recorded differences (hold, don't fix):
- Lean §50 lists nine eigenvalues for a 7×7 Y†Y, ‖Y‖²_F = 19/2 and middle pair (7±√17)/8. For Form A: ‖Y‖²_F = 17/2 and middle pair (9±√33)/8. These differ because they are different objects or conventions.
- Lean §33 says S₃ acts transitively on M ⇒ |a₂| = ¼. Theorem V says a₂ is the unique fixed point of S₃. Both appear in the notes.
- "a₂ = ¼" appears as an amplitude (Stone eigenvector entry, weight 1/16) and as a weight (uniform over four M slots). It may be two faces of one fact or two facts.
- θ sign: the paper uses θ = α₂ − α₁ = arg(φ₂·φ̄₁); the code computes α₁ − α₂. This swaps the π/2 and 3π/2 labels.
- c_re, c_im are real in the papers, complex in the code (complex is needed for unitary dynamics).

---

## 3. What is shared and what is form-specific

| Property | Form A | Collapsed | Notes |
|---|---|---|---|
| M block Y_M | same | same | Everything in Sections 6, 7, 8–11, 13 uses only Y_M. |
| Y†Y on N | {0, 2, 2} | {0, 2, 2} | Same in all forms. |
| N dynamics under Y | nilpotent, dies in 3 ticks | grows 2^¼ per tick, −22.5° per tick | Where the forms really differ. |
| Spectrum of Y | {0³, ±1, ±i√3/2} | M part the same, N part not zero | |
| Spectrum of Y†Y | {0, 2, 2, (9±√33)/8 ×2} | N part {0,2,2} same; M part same | Seven values. |
| Free phase χ of N-clock | present | present | Section 5. |

---

## 4. Spectra and invariants (Form A, M block unless stated)

- σ(Y) = {0, 0, 0, +1, −1, +i√3/2, −i√3/2}. [measured, exact]
- Singular values of Y: √2 (×2), 1.3576 (×2), 0.6379 (×2), 0. The middle squares are (9 ± √33)/8. [measured]
- ‖Y‖_F = √(17/2) = 2.9155. Y is far from normal: ‖Y†Y − YY†‖_F = 2√3. [measured]
- **Stone / Water** (the ±1 eigenvectors): Stone weights on (a2, b1, b2, η) = (1/16, 1/16, 1/2, 3/8), i.e. amplitudes (¼, ¼, 1/√2, i√(3/8)). |⟨Stone|Water⟩| = 1/8. [measured]
- Charge on Stone: with Q = (0, ⅓, ⅓, −⅔) on (a2, b1, b2, η), ⟨Q⟩_Stone = −1/16 = −1 in units of |a₂|² = 1/16. [paper 16, checked]
- Y_N ≅ J_x + iJ_y (spin-1 raising operator), chain m → τ → p → 0, Y_N = √2(|τ⟩⟨m| + |p⟩⟨τ|). [measured]
- Collapsed form (Y[τ,x] = −e^{+iπ/4}): eigenvalues of the N block ±1.09868 ∓ 0.45509i, |λ| = 2^¼ = 1.1892 (a minor third in pitch), phase −22.5° or 157.5°; (1−i)⁸ = 16. [measured]

---

## 5. Unitary skeleton U, the free phase χ, and the clock

Polar decomposition Y = U|Y|, block by block.

- **M block** (invertible): U_M = polar factor. In Python: `u,_,v = np.linalg.svd(Y_M); U = u@v`. Or Newton: X ← (X + X^{−†})/2.
  - U_M⁴ = I; eigenvalues exactly {1, −1, i, −i}; det U_M = −1. [measured]
  - tan β = (1/√2)/(1 + √3/2); cos²β = (15 + 8√3)/33 = 0.874437; β ≈ 29.2°. [derived]
  - Y's M eigenvectors differ from U's by the same tilt of 14.63° (cos = 0.96756) for all four. [measured]
  - U's Stone/Water: (a2, b1, b2, η) = (0, 0.2506, 0.7071, 0.6612). U's ±i modes: (0.7071, 0.6612, 0, 0.2506). So a₂ moves between frames. [measured]
- **N block** (rank 2, one-dimensional kernel): polar factor has **one free phase χ**:
  U_N(χ) = |τ⟩⟨m| + |p⟩⟨τ| + e^{iχ}|m⟩⟨p|, so U_N³ = e^{iχ} I.
  - v4 fixes χ by det U_N = 1 (a collapse by convention). Then U¹² = I.
  - U_M contains no χ. N-clock modes take χ/3 of phase per tick. [measured]
  - [hint] χ may correspond to the notes' global phase θ ("the moment in the Fano cycle", CP phase δ = π/2).
- Two natural uncollapsed objects exist and are not the same:
  1. The polar skeleton U (exact cycles, period 12).
  2. The cascade of the two noncommuting flows e^{−iHt}, e^{At} inside SU(2)³ (quasi-periodic). The distance of log U_N from the generated su(2) is about 1.7; U_M does not normalise the algebra. [measured]

---

## 6. The closure SU(2)³ and the two-qubit structure of M

### 6.1 Lie closure (Companion + this session)

Real Lie algebra generated by {−iH, A}:
- **N block:** dimension 3, irreducible, su(2) as **spin-1**.
- **M block:** dimension 6, compact semisimple, irreducible on ℂ⁴: su(2) ⊕ su(2) acting as (½,½) ≅ ℂ²⊗ℂ².
- Whole 7×7: dimension 9 = 3 + 6. [measured]
- [hint] Three su(2)s against the notes' three octonion subalgebras.

### 6.2 New results for the M block (measured this session, exact to 1e-15)

I split the two commuting su(2) ideals and checked they have spin-½ normalisation ([e₁,e₂] = e₃ in each, ideals commute).

1. **Slot basis = magic basis.** Each of a2, b1, b2, η is a maximally entangled (Bell) state across the two qubits (concurrence 1, zero local Bloch vector). In a gauge with phases (1, 1, i, i) on (a2, b1, b2, η) all six generators become real, so the algebra is so(4). The concurrence of a state ψ is |Σψₖ²| in that gauge.
2. **All eight eigenvectors are product states** (concurrence 0): the four of Y_M and the four of U_M.
3. **2×2 grid.** Each qubit has two Bloch directions with cos = −3/4 between them (138.59°). Write the first qubit's two directions A, C and the second's B, D. Then:
   - Water (−1) = (A,B); Stone (+1) = (C,D); the ±i√3/2 modes = (C,B) and (A,D).
   - Per-qubit overlap² = (1 + cos)/2 = 1/8. Both qubits give |⟨Stone|Water⟩| = 1/8, matching Section 4.
4. **Eigenvalues are sums of local pieces.** Qubit 1 contributes ±½(1 − i√3/2), qubit 2 contributes ±½(1 + i√3/2) (complex conjugates). Adding one from each gives exactly {−1, +1, −i√3/2, +i√3/2}.
5. **Two flows, same angle per qubit.** In each qubit |−iH| = √5/2 and |A| = 1; the angle between the axes has cos² = 3/5 (39.23° in one qubit, 140.77° in the other, mirror images).
6. **Charge is purely two-body.** Q = (0, ⅓, ⅓, −⅔) has zero local content and lives entirely on σ⊗σ correlators. Its strengths along three principal axes are 1/3 : 1/6 : 1/6 (a 2 : 1 : 1 pattern). Each slot projector has strengths ¼, ¼, ¼. [measured; the 2:1:1 resemblance to hypercharge is a hint]
7. **Chain structure.** The couplings form a chain a2 –(A)– b1 –(H)– b2 –(H)– η. a2 is reached only by the skew flow; b2 and η only by the Hermitian flow; b1 is the only slot touching both flows.
8. Stone's slot weights equal (1 + t)/4 with t = (−¾, −¾, 1, ½). [measured; meaning not established]

### 6.3 Reading

Material identity (which slot) is the entangled description. Dynamical eigenmode is the unentangled one. All four slots are equally entangled; slots differ only in which flow reaches them.

---

## 7. The Fano structure and the N–M bridge

### 7.1 Lines (slot indices in brackets)

(a1, a2, b2) [1,2,4], (a2, b1, x) [2,3,5], (b1, b2, η) [3,4,6] (the pure material line), (b2, x, τ) [4,5,0], (x, η, a1) [5,6,1], (η, τ, a2) [6,0,2], (τ, a1, b1) [0,1,3] (the "Stone Law" line).

### 7.2 The only N–M coupling: the Fano field

F(ψ)[k] = Σ ε_{ijk} ψᵢ conj(ψⱼ) (sesquilinear). The literal bilinear form is identically 0. F is orthogonal to ψ (⟨ψ, F(ψ)⟩ = 0), so a rotation toward F conserves ‖ψ‖. F = 0 for real ψ. [Companion, measured]

### 7.3 The a1 cycle (measured this session, exact)

Define J = L_{a1}, the cross product with a1.

| a1 × | gives |
|---|---|
| τ | −b1 |
| a2 | +b2 |
| b1 | +τ |
| b2 | −a2 |
| x | +η |
| η | −x |
| a1 | 0 |

- The three lines through a1 pair up the other six points: **(τ,b1) and (x,η) cross from N to M; (a2,b2) stays inside M.** J² = −1 on those six (a complex structure; eigenvalues ±i ×3 and 0).
- The pairwise products of the three N points all land in M: (a1,x)→η, (x,τ)→b2, (τ,a1)→b1. (b1 and b2 and η form the pure material line.)
- **fanoStep with the real part along a1 is exactly exp(α·J)** acting on the imaginary part, with α = 2|u|ε. Starting with imaginary weight on τ or x, the weight in M goes 0 → 0.146 → 0.5 → 0.854 → 1 as α runs 0 → π/2 (a full hand-over in a quarter turn). A start on a2 stays in M (it rotates to b2).
- **Outside Y:** ‖[Y,J]‖ = 3.87 (against ‖Y‖ = 2.92); ‖[U,J]‖ = 3.46 for every χ tried. Y has no N–M entries, J cannot be built from Y. [measured]
- Overlap ⟨Stone | exp(π/2·J) | Stone⟩ ≈ 5e-17: a quarter turn sends Stone to an orthogonal state.
- **Roles:** the bridge as the weak force or "pole pull" (Law 5 of Paper 19) is an interpretation. [open link]
- **Inside M only:** J acts as a rotation in the (a2, b2) pane. b1→τ and η→x leave M, so the full J needs the N sector in the walker. [open link]

---

## 8. Step 1: the 1D walker

Walk: ψ(x, t+1) = shift · U_M ψ(x, t). Coin = polar factor U_M (a choice, Y-derived). Three Fano-line splits (movers):

| Split | Movers right | Result |
|---|---|---|
| x line {a2,b1,x} | a2, b1 | sin 2E = cos²β · sin 2k, top speed cos²β = 0.874437 |
| τ line {a2,η,τ} | a2, η | speed sin²β |
| a1 line {a2,b2,a1} | a2, b2 | frozen (this shift is Y's mirror S = diag(1,−1,1,−1), SYS = −Y, SUS = −U; cancels itself every two ticks) |

- Rest phase m = ½ arccos(cos²β) = 0.253262. Rest point of the x-line is k = π/4.
- Low-momentum speed c² = 2m/tan 2m, c = 0.955422. [derived, given the split]
- Forms A, collapsed, and Y[τ,x] = 1 give the same walker (they share Y_M).
- Other shifts tried (choices): observer split (a2 left; massless crossing), pure line (a2 still), sign of H, sign of A.
- Antimatter = relative sign between panes: particle (χ, +Vχ)/√2 with e^{−im}; antiparticle (χ, −Vχ)/√2 with e^{+im}. [choice-level reading]

## 9. Step 2: space

- Fano-line walk with the single coin is exactly 2D: sin 2E = cos²β sin 2k_x + sin²β sin 2k_τ (k_a1 drops out). The panes {a2,b2} and {b1,η} never mix in two ticks.
- **3D Dirac-type walk (assembly = choice):** directions D_x = diag(1,1,−1,−1), Γ = (cos 2β D_x − U†D_xU)/sin 2β, third = −i D_x Γ (σ_z, σ_x, σ_y on pane {a2,b2}); pane 2 = V A† V†, mass β = [[0,V†],[V,0]] with V the pane-to-pane block of U.
  - cos E = cos m (cos k_x cos k_y cos k_z − sin k_x sin k_y sin k_z).
  - **tan m = sin 15°** exactly (so m = 0.253262 again, matching Step 1).
  - c² = m/tan m, c = 0.989206. Isotropic to second order. [derived given the assembly]
- Which c is physical (0.955 or 0.989) and why this assembly: [open link].

## 10. Step 3: forces

- Link/tick phases push particle and antiparticle opposite ways: **charge**. Measured at 50 ticks: electric −5.83/+5.83, magnetic −5.97/+5.95, no-field control 0.00/+0.01.
- A change of the coin mass angle m(1+Φ) pulls both the same way: **gravity-like**. τ-slope: +3.37/+3.36 (same way). Attraction needs Φ ∝ −τ (Law 1, g = −α₀∇τ in Paper 19). Coin-only gravity leaves light unbent. Equal-fall ratio m vs 2m = 1.035 (finite packet width; fast matter falls 12–17% less).
- **Failed hypothesis (recorded):** "χ as a charge phase." U_M has no χ, N-clock modes take χ/3 per tick, a pure gauge phase from χ differences gives no field. A charge phase needs an N–M bridge (Section 7).

## 11. Step 4: the cascade

- φ = golden ratio. **N = 2π/ln φ = 13.057**, φ^N = e^{2π}, φ² + φ⁻² = 3.
- Mass of level n: mᵤ = φⁿ · (√3/2) · m_e (m_e the one unit of scale). [axiom/paper, with the √3/2 prefactor a choice]
- A winding is 2π/ln 2 = 9.0647 octaves for any φ; one step is 833.1 cents.
- **Higgs–neutrino invariant:** N·e^{−2π} = 0.024383 verified; Lean §32 makes N the cascade period, so this is structural.
- **Neutrino:** 2N·m_e/(√3 e^{6π}) = **50.17 meV** (rounded 1.91 meV base gives 49.9).
- Heavier particle = the Step-2 walker on a clock φⁿ·√3/2 faster (a choice; matches the engine's φ^g generation rate).
- **13 versus N:** Paper 21 defines the winding as ⌊2π/ln φ⌋ = 13. With 13 for μ and τ: μ +0.17%, τ −0.05%. With N = 13.057: μ +2.96%, τ +2.73%. 2N rows use N exactly.
- Other rows with N and √3/2 (against measured, compare-only): u −1.44%, d −0.02%, s −13.49%, c −10.24%, b −4.87%, W −2.43%, Z −0.98%, H +1.32%, t −1.11%. Without √3/2: s −0.11%, c +3.65%, others +10–19%.
- **Paper 22 check:** its own table lists s predicted 163 m_e vs observed 188 m_e (≈13%), c 2173 vs 2485, b 7089 vs 8180 (≈13%), yet the text quotes s 3.2%, b 0.5%. The quoted small quark errors do not reproduce from its own table (probably pre-Lean arithmetic slips). Paper 24 notes top at 2N+1/φ does not match 173 GeV by its own arithmetic. The Lean-certified items (W/Z ratio, Higgs base, neutrino) are the firm ones. The quark prefactor is an **open link** (test: a Lean file or paper that fixes it, then compute each row from scratch).

## 12. Step 5: two walkers (this session)

- Two distinguishable step-1 walkers on a 64-site ring, product start. Gates (choices) applied each tick when |d| is small, with kernel w(r) (contact, exponential, Gaussian) and coupling g:
  - **Charge:** phase e^{−iθ q_A q_B}, Q = (0, ⅓, ⅓, −⅔). Uses charges from Paper 16.
  - **Bridge:** exp(−iθ K_A K_B), K = iJ restricted to the (a2,b2) pane. (K⊗K)² is a projector, so the gate is exactly unitary: 1 − Π + cos θ Π − i sin θ K⊗K.
- Default g = α_EM = e^{−π}/6 = 0.0072 (Paper 25: (1/6)φ^{−N/2}, since φ^{N/2} = e^π). [paper axiom]
- **Checks:** norm 1 to 1e-14; g = 0 gives entanglement 2e-15; marginal matches single walker to 5e-16.
- **Time evolution (g from 0.0072 to 3, both kernels, both signs):** no binding. Entanglement grows (bridge 0.05 at g = 0.3, 0.5–0.8 at g = 1–3; charge 0.05 at g = 1, 0.37 at g = 3). Collisions scatter: weight with x_A > x_B falls from 96% to 65–74% (bridge, g = 1–3). At rest the weight near the diagonal rises only from 16% to at most 26%. At the paper α nothing visible happens.
- **Spectral check at fixed total momentum P (offline, L = 16, 32, 64; translation symmetry reduces the step to 16L dimensions):**
  - **P = 0 is a flat-band artefact.** The free pair has E(k)+E(−k) constant, so 256 states sit at phase 0 and about 256 at π. Any gate turns these into localised states, even at g = 0.0072. Not binding. [measured]
  - **P = π/4 (generic):** free pair has 0 states with >70% at |d| ≤ 2. Charge gate: none (count falls to 0 as L grows). **Bridge gate: L-independent bound states** (2 at g = 1 exponential, 4 at g = 3, and 4 with 99.8% at |d| ≤ 2 for contact g = 3). Sign of g does not matter. [measured, three sizes]
  - The bridge bound states live on d = 0 and d = 2 only (odd d empty), with exactly half their spin weight in the (a2,b2)⊗(a2,b2) pane. Phases are near ±π/4 and ±3π/4. [measured; the π/4 pattern is a hint]
  - At P = π/2 (where my head-on collision sits, since k_A + k_B = π/2) the counts are 16 (charge g = 3) and 12–22 (bridge g = 3), slowly falling for the bridge. I have not separated flat-band effects from real binding there. [open link]
- **Qubit content of the gates (measured):** K = iJ has weight 2.0 on σ⊗σ terms and 0 on local terms; K² (the pane projector) is half identity, half σ⊗σ; Q is purely σ⊗σ.

### 12b. Follow-up tests (later in the session; they correct parts of the text above)

1. **Sweep of total momentum P (L = 32, 64).** The free pair has flat relative bands at **P = 0, π/2, π** (maximum eigenphase degeneracy 128 at L = 32, against 16 elsewhere). Counts there are unreliable, including the head-on collision sector P = π/2. [measured]
2. **Bridge, exponential kernel g = 1:** L-independent near-diagonal states at every P, count 2 to 14 (smallest at P = 0.19π–0.25π and 0.75π–0.81π; largest near the flat momenta). So it is **not** tied to P = π/4. [measured]
3. **Bridge, contact kernel g = 3:** 4 states with 99.8% at |d| ≤ 2 only at P = π/4 and 3π/4; none at other generic P. [measured]
4. **Gate-type test: the "only projective gates bind" idea is not supported.** At the same P, diagonal-phase gates also give L-independent near-diagonal states: Π_AΠ_B phase (idempotent generator, diagonal) 4/4 at P = π/4 (contact) and 2/2 at P = π/8 (exp); Z_AZ_B phase 4/4 (contact, π/4); the bridge on the (b1,η) pane 4/4 (contact, π/4). **Charge also binds at P = π/8**: contact 4/4, exponential 8 → 6 (L = 32 → 64); it just doesn't at P = π/4. So my earlier statement "charge gate: none" held only at P = π/4 with the exponential kernel. [measured, correction]
5. **Reading:** binding depends strongly on P (the band structure of the free pair), and much less on the gate type. In 1D a local perturbation binds at relative-band edges, which this looks like. Whether the bridge is special beyond this is **open**.
6. **Parity of d:** each tick both walkers shift by one site, so d changes by 0 or ±2 and the parity of d is conserved by construction (two decoupled sublattices). The "d = 0, 2 only" shape is that lattice fact. Bound states exist on both sublattices (at R = 3: 12 odd-d and 4 even-d states, K g = 3 exp, P = π/4, L = 64). It is not a signature of projector closure. [measured]
7. **Spin entanglement between A and B (conditional on d), bound versus scattering-type states, L = 64:** contact g = 3: 0.504 vs 0.542 (free pair 0.472); exp g = 3: 0.593 vs 0.599; exp g = 1: 0.598 vs 0.579. No consistent difference. It is not an order parameter for binding in this form. This measure covers spin only; position-spin cross-entanglement is untested. [measured, null]
8. **g as a threshold:** not tested. In 1D weak coupling gives wide bound states, so the ">70% within |d| ≤ 2" criterion would show a fake threshold. Test: track the distance of the bound-state phase from the continuum edge as g → 0.

### 12c. Mechanism tests (exponent and internal structure)

Method: true gaps, measured as the distance of a bound-state phase from the free pair's continuum (continuum computed from the single-walker bands: phases θ_b(q)+θ_b'(P−q), 6000-point grid; free eigenphases lie within 9e-4 of it). L = 96, P = π/4 (π/8 for charge).

1. **Exponent test.** Gap outside the continuum against g (contact kernel):
   - Bridge K: 0.0047 (g = 0.3), 0.041 (g = 1), 0.115 (g = 3). From 0.3 to 1 the exponent is about 1.8, so gap ∝ g² (the textbook 1D contact result); it saturates towards g¹ at larger g.
   - Π_AΠ_B: 0.0075, 0.036, 0.111 at g = 0.1, 0.3, 1 (local exponents about 1.4 and 0.9). Charge (P = π/8): 0.0042, 0.021, 0.084 (about 1.5 and 1.2).
   - State size ⟨|d|⟩ for the bridge contact: 1.0 (g = 3), 2.0 (g = 1), 5.8 (g = 0.3), i.e. ∝ 1/g, consistent with size ∝ 1/√gap. The state delocalises as g → 0.
   - Exponential-kernel bridge: nothing outside the continuum at g ≤ 0.3, gap 0.034 at g = 1.
   - **Verdict (this form, L = 96, gap resolution about 0.004):** gap and size follow standard band-edge scattering. No persistent gap or compact state at small g. "Closure" as a different mechanism is not supported. [measured]
2. **Internal structure.** Pane weights W (rows/columns = {a2,b2} and {b1,η} for walkers A and B) for every bound state outside the continuum, L = 64, g = 3, five gates (K, K on the (b1,η) pane, Π_AΠ_B, Z_AZ_B, Q) × two kernels × P = π/8, π/4, 3π/8:
   - Always one of two patterns: **same pane** W = [0.5 0 | 0 0.5] or **different panes** W = [0 0.5 | 0.5 0]. Never a cross mixture.
   - Same-pane states occur for every gate. Different-pane states appeared only for charge (P = π/8, π/4, 3π/8). The bridge, Π_AΠ_B and Z_AZ_B showed same-pane states only in this run.
   - Free single-walker eigenvectors have weight exactly 0.5 in each pane at every k.
3. **Why: a symmetry.** The pane parity S = diag(1,−1,1,−1) is Y's own mirror (SYS = −Y, SUS = −U). S_A alone flips the sign of one walker's step, but **S_A S_B commutes exactly with the free two-walker step and with every gate tested** (K, K(b1,η), Π_AΠ_B, Z_AZ_B, Q; error 0.0). So "same pane" (S_AS_B = +1) and "different pane" (S_AS_B = −1) are conserved sectors, which sets the pane pattern for all gates and edges. [measured, exact]
   - The pane pattern is universal because it is a symmetry sector label, not because the gate selects it. The gate decides only which sector the bound states live in: the bridge acts on the (a2,b2) pane, which sector −1 never reaches with both walkers in it, so it cannot bind there; charge, being diagonal on all slots, can.
   - Reading: Y's mirror organises pair states into two sectors. That is structure from Y, not from the gate. Whether a deeper closure picture predicts which sector binds is **open**.
4. **Open from this round:** exponent at a regular quadratic band edge versus a non-quadratic one (the 1.4 and 1.2 exponents for Π and Q); a larger-L check of the g → 0 behaviour; why bridge-type gates showed no different-pane bound state.

### 12d. Step 5c: which sector binds (L = 64, gap > 0.01 outside the continuum)

Counts are distinct bound-state phases per sector, written same-pane / different-pane / mixed.

1. **Prediction confirmed: gates that act only within a pane bind only in the same-pane sector.** The bridge K (on (a2,b2)), the same bridge on (b1,η), Π_AΠ_B and Z_AZ_B give **0 different-pane bound states** at every P, g and kernel tried (g = 1, 3; contact and exponential; P = π/8, π/4, 3π/8, 5π/8). Example, g = 3 exponential, P = π/8: K 24/0, Π 22/0, Z_AZ_B 24/0, K(b1,η) 24/0. They cannot act when the walkers are in different panes, so nothing binds there. [measured]
2. **Charge Q (diagonal on all slots) binds in both sectors, with an unequal and P-dependent split.** Contact, g = 3: 6/2 (π/8), 6/2 (π/4), 4/2 (3π/8), 8/2 (5π/8). Exponential, g = 3: 16/20, 12/12, 16/8, 18/14. At P = π/4 the split is equal (12/12 at g = 3, 8/8 at g = 1). Away from π/4 the sector with the larger gap swaps with P (for example contact g = 1: best gap same 0.02, different 0.08 at π/8; same 0.10, different 0.00 at 3π/8). [measured]
3. **Sector-breaking toy (NOT the real J).** Gate: rotation a2↔b1 on walker A, controlled on walker B being in the pane {a2,b2}. It is odd on A and even on B, so S_AS_B no longer commutes. Bound states still exist (12 to 24 per case) but **every one is mixed**: ⟨S_AS_B⟩ = 0.00 for contact, and between −0.35 and +0.35 for exponential. Without the symmetry the sector label is lost and bound states become superpositions of same-pane and different-pane. [measured, toy]
4. **The full J in seven slots (measured).** The mirror S extends to all seven slots with SYS = −Y in four ways (an overall sign, and a relative sign between N and M). In every choice J splits into an even and an odd part:
   - Choice S(τ) = +, S(a1) = −, S(x) = −: J even on (a2,b2) and (x,η); **odd on (τ,b1)**.
   - The relative N-versus-M sign reversed: J even on (a2,b2) and (τ,b1); **odd on (x,η)**.
   So the full J always carries an odd leg: exactly one of the two N–M legs breaks pane parity, and which one depends on a sign choice on N. The M-only step-5 walker sees only the even (a2,b2) part, which is why it conserves the parity. [measured]
5. **Reading and open:** pane parity is a symmetry of M-only physics. The N-included bridge breaks it through one leg. Whether the mixing it produces is the physical mechanism (a full theory should mix panes somewhere) is open. The sign choice of S on N is a **choice** and may itself carry meaning.

---

### 12e. Step 5d: N included (offline, L = 16 to 48)

Set-up: 7-slot coin U = U_N ⊕ U_M (polar factors; U_N with det = 1 unless stated), shift by the x-line rule extended to seven slots (on the line {a2,b1,x} moves right; off the line moves left: τ, a1, b2, η left), two-walker gate exp(−iθ K_A K_B) with K = iJ (full seven-slot J) or one leg at a time. Contact kernel, g = 3, P = π/4. These runs are offline Python (scripts in the zip).

1. **Form dependence of the walker without gates: none for M.** The coin is block diagonal, so M propagation is identical in every form. The N sector differs only in its own fate: Form A raw N block |λ| = 0 (dies in 3 ticks), polar U_N unit modulus; collapsed |λ| = 2^¼ (grows); Y[τ,x] = 1 variant |λ| = 1.359. So the form of Y matters physically only through a gate that couples N to M (here J). [measured]
2. **"Which leg breaks the symmetry" is a labelling.** The dynamics contains no S, so the spectra cannot depend on the sign choice of S; the two S-conventions differ only in which N–M leg they call odd. Symmetry count (diagonal sign pairs D_AD_B commuting with the free step and the gate): (a2,b2) only: 16 of 16; (τ,b1) only: 8 of 16; (x,η) only: 8 of 16; **full J: only the trivial overall signs (4 of 16)**. So the full J leaves no pane-like parity at all, in either convention. [measured]
3. **Gap method fails with N.** The 7-band pair continuum covers 100% of the circle at P = π/4 (all three forms), so bound states are embedded in the continuum and the gap criterion cannot see them. I used the near-diagonal criterion (>70% weight at |d| ≤ 2) at three sizes instead. [measured]
4. **Counts (L = 16 / 32 / 48):**
   - Full J: 13 / 4 / 4, mean weight with a walker in N about 0.15. Stable for L ≥ 32.
   - (a2,b2) leg only: 5 / 5 / 5, N-weight 0.20 (consistent with the 4 M-only states plus one N-only localised state).
   - (τ,b1) leg only: 4 / 2 / 2, N-weight about 0.06 to 0.11.
   - (x,η) leg only: 9 / 9 / 8, N-weight about 0.76 (mostly N-dominated).
   So the two N legs are **not equivalent as gates**, while the labelling of which is odd is a convention. The full J result (4 states, about 15% in N) is not the sum of its legs. [measured]
5. **The N shift rule decides a lot.** With N slots chosen to be still (τ, a1) and x moving, or τ moving and x still, the same legs give 3/5 or 12/16 states with N-weight up to 0.87 (mostly trivial N localisation). Only the extended x-line rule (a derived extension of step 1) gives stable, M-dominated results. The leg asymmetry could swap under a different Fano line (τ-line or a1-line split), which was not run. [open link]
6. **First place the form of Y matters:** through the N sector entering via J. The runs above use Form A's polar U_N; the three forms' polar U_N give different U_N eigenphases (Form A: 0, ±2π/3; collapsed and Y[τ,x]=1: not cube roots). A form-by-form comparison with the corrected shift rule was not completed (the earlier comparison used a rule I replaced). [open link]

### 12f. Step 5e: forms, splits, exchange (offline; scripts in the zip)

1. **Form comparison, full J, contact g = 3, P = π/4, x-line rule, polar U_N of each form.** Near-diagonal states (>70% at |d| ≤ 2), counts at L = 32 / 48 and mean weight with a walker in N: Form A 4 / 4 (N 0.14 / 0.15); Y[τ,x] = 1 variant 9 / 7 (0.48 / 0.43); collapsed (Y[τ,x] = −e^{+iπ/4}) 11 / 10 (0.68 / 0.65). Splitting the L = 32 states by N-weight (M-like <0.3, mixed 0.3 to 0.7, N-like >0.7): Form A (4, 0, 0); Y[τ,x] = 1 (4, 2, 3); collapsed (3, 1, 7). **The M-like bound states are essentially the same in every form (4, 4, 3); the extra states in the collapsed forms are N-dominated or mixed.** So the form question localises to the N sector entering through J, as the no-gate result predicted. Caveat: these use the polar (unit-modulus) U_N, not the raw growing N block. [measured]
2. **Other Fano-line splits with N included (contact g = 3, L = 32 / 48):**
   - τ-line {a2,η,τ} right: full J 38 / 38, (τ,b1) leg 13 / 13, (x,η) leg 15 / 15, (a2,b2) leg 24 / 23 (N-weights 0.44 to 0.73).
   - a1-line {a1,a2,b2} right: L = 32: full J 11, (τ,b1) 12, (x,η) 10, (a2,b2) 12; L = 48 full J 19 (run not finished).
   - x-line (reference): full J 4, (τ,b1) 2, (x,η) 8, (a2,b2) 5.
   - **M-only baselines (K bridge, L = 32, P = π/4):** x-line 4 (contact), τ-line 12 (contact) and 32 (exponential), a1-line 65 (frozen walker: degeneracy 126 of the free pair, so trivially flat).
   - **Reading:** the strong leg asymmetry ((x,η) 8 against (τ,b1) 2) appears only in the x-line split. Under the τ-line the legs are near equal (13 against 15), but that split already binds heavily without N (baseline 12 to 32), and the a1-line walker is frozen, so those counts are not clean tests. The asymmetry is therefore **split-dependent, not shown to be intrinsic**. [measured; open link: a cleaner baseline-subtracted comparison]
3. **Exchange symmetry.** Swap (x_A,s_A) ↔ (x_B,s_B) commutes with the free step and every gate tried (error 3e-15; swap² = 1 to 3e-15), because the kernel and the gates are symmetric. In the symmetric / antisymmetric sectors (L = 32): P = π/4, contact g = 3: K 4/0, Π_AΠ_B 4/0, K(b1,η) 4/0, Q 0/0; K exponential g = 3 4/0. P = π/8: Q contact 4/0, Q exponential 6/2, K exponential g = 3 6/4, g = 1 10/2, Π exponential 2/0. Q exponential at π/4: 3/1. So bound states are mostly symmetric; antisymmetric ones appear only with the exponential kernel at P = π/8 in this run (size dependence not checked). **Exchange is an exact symmetry, so identical walkers can be symmetrised or antisymmetrised at no cost; the dynamics does not decide the statistics.** [measured; statistics a choice]
4. **Not done (3D with N now done at L=4, see 12j; larger L and other P not done):** baseline-subtracted split comparison; form comparison with the raw growing N block; larger L for the exponential-kernel exchange counts.

## 13. Facts from the papers (paper, not re-derived)

- Fano arrangement: N is a 3-arc, M a near-pencil, pure material line (b1, b2, η), S₃ fixes a2, |a2| = 1/4 (Paper 17 era).
- Paper 16: charge Q|b1⟩ = Q|b2⟩ = +⅓, Q|η⟩ = −⅔, ⟨Q⟩_stone = −1/16.
- Paper 18: Hopf projection angles π/4 (ω) and π/6 (s).
- Paper 19: field equation (□ − Y)Ψ = V_recursive Ψ; Law 1: g = −α₀∇τ; Law 5: pole pull.
- Paper 17: derived spatial parameters θ = 1/16, σ = 1.6, t = α² = 1/6 (conjectured), β₀ = 0.134, emergence N/8.
- Papers 20–27: α_EM = (1/6)φ^{−N/2}; sin²θ_W = 3/N; α_s = 3/(2N); θ₂₃ = π/4; lepton cascade levels; mixing.
- b1b2 notes: eternal-mode amplitudes c3, c4 (clock phases 0, π). The half turn per beat comes from the clock. b1 is slow. b2 carries a 3-beat rhythm, dominant at χ = 4 and 5 (hint: leak from the N clock U_N³ = e^{iχ}; test by removing the N part of the field). Free beat runs backwards exactly (error 4e-12 over 5000 beats). Spiral modes stay empty from an a1 start but fill to 0.74–0.88 from the engine's usual state.

---

## 14. Master ledger

| Quantity | Chain | Tag |
|---|---|---|
| Y entries (Form A) | Companion table | axiom |
| Spectrum of Y | char. polynomial | derived |
| U_M, U_M⁴ = I | polar factor of Y_M | derived |
| χ free phase of U_N | kernel of Y_N | derived (value = choice) |
| cos²β = (15+8√3)/33, m = 0.253262 | from U_M | derived |
| tan m = sin 15° (3D walk) | exact from assembly | derived given choice |
| Walk assembly (x/y/z, pane 2) | one of several | choice |
| c = 0.955 (1D) or 0.989 (3D) | two assemblies | open link |
| Closure su(2) ⊕ su(2) on M, spin-1 on N | Lie closure | measured |
| Slot basis = Bell basis; eigenvectors = product states | two-qubit split | measured |
| cos = −3/4, overlap 1/8 | Bloch angles | measured |
| J = L_{a1} pairing, fanoStep = exp(αJ) | Fano cross product | derived |
| α = 2|u|ε | the guide's coupling | axiom |
| Weak force = J | interpretation | open link |
| Charge Q on b1, b2, η | Paper 16 | paper axiom |
| Q purely two-body | σ⊗σ decomposition | measured |
| φ, N = 13.057, φ^N = e^{2π} | cascade | derived / axiom (paper) |
| 13 versus N | Paper 21 | choice, now explicit |
| √3/2 prefactor | paper | axiom |
| Quark rows | Paper 22 table inconsistent | open link |
| Neutrino 50.17 meV | 2N m_e/(√3 e^{6π}) | derived given base |
| g = e^{−π}/6 | Paper 25 | paper axiom |
| Step-5 gate forms and kernel | two options | choice |
| Binding | none in packet evolution; L-independent near-diagonal states at many P for bridge, diagonal-phase and charge gates; P-dependent, not gate-specific | measured / open link |

## 15. Reproduce it (Python)

```python
import numpy as np
w, s = 2**-.5, 3**.5/2
TAU,A1,A2,B1,B2,X,ETA = range(7)
Y = np.zeros((7,7), complex)
for r,c,z in [(0,1,-1j),(1,0,1j),(0,5,(-1+1j)*w),(5,0,(1+1j)*w),
              (2,3,1),(3,2,-1),(3,4,w),(4,3,w),(4,6,-1j*s),(6,4,1j*s)]:
    Y[r,c] = z                       # Form A; set Y[0,5]=1 for "collapsed"
M = [2,3,4,6]; Ym = Y[np.ix_(M,M)]
u,_,vh = np.linalg.svd(Ym); U = u@vh              # U_M, U^4 = I
H = (Ym+Ym.conj().T)/2; A = (Ym-Ym.conj().T)/2    # two flows
# Fano cross product and the a1 bridge J
LINES = [(1,2,4),(2,3,5),(3,4,6),(4,5,0),(5,6,1),(6,0,2),(0,1,3)]
PHI = np.zeros((7,7,7))
for a,b,c in LINES:
    for i,j,k in ((a,b,c),(b,c,a),(c,a,b)):
        PHI[i,j,k], PHI[j,i,k] = 1, -1
J = PHI[A1].T                                      # a1 x e_j
# closure of {-iH, A} on M: iterate commutators, expect dimension 6
# magic gauge: D = diag(1,1,1j,1j); D^dagger g D is real for all generators
```

Closure recipe: take the real span of {−iH, A}, add commutators until nothing new appears; split ideals by the eigenplanes of ad_X for a random element X (two distinct imaginary eigenvalue pairs give the two su(2)s); normalise to HS norm 1 so [e₁,e₂] = e₃ (spin-½); then σᵢ = 2i·eᵢ. Concurrence in the real gauge = |Σψₖ²|.

---

## 16. Open links and the tests that settle them

1. Binding versus P and gate type (Section 12b): which free-pair band edges bind, and whether the bridge is special beyond that. P = π/2 (collision sector) is a flat-band momentum and needs separate handling.
2. Derive g and the range kernel (step 3 had no inverse-square law).
3. Exchange symmetry for two identical walkers.
4. Full J needs N in the walker (b1→τ, η→x). In step 5d the full J gate has 4 stable near-diagonal states at P = π/4 (Section 12e). Open: form-by-form comparison with the corrected shift rule; the same under the τ-line and a1-line splits; exchange symmetry; 3D.
5. Which c is physical (0.955 or 0.989) and what forces the 3D assembly.
6. Winding selection: why levels take their values.
7. Quark prefactor: needs the Lean file or full Paper 22.
8. 3-beat in b2: rerun with the N part of the field off.
9. Does χ equal the notes' global phase θ?
10. Can the a1-line rotation or J supply a phase that separates particle from antiparticle in the Step-2 walker?
11. Is the 2:1:1 pattern of Q a hypercharge-type structure?
12. θ sign convention (α₂ − α₁ or α₁ − α₂).

## 17. Pitfalls for the next reader

- Do not call a result wrong because it disagrees with a note. Find which form each belongs to.
- Do not treat the Standard Model as a verdict.
- Do not take a 7-eigenvalue Y spectrum and a 9-value Yo-Yo Y†Y spectrum as contradictions: they belong to different objects.
- Read each paper table against its own text; the old quark errors do not match their tables.
- Keep the Recognition Engine update for a separate conversation; the level table (Section 11) is ready for it.

*Companion files from this session: Y323_world_step1_walker.html, step2_space, step3_forces, step4_cascade, step5_binding.*

## 12g. Baseline-subtracted split comparison and chi-dependence (h1, h2, h3)

Setup: full-J or leg gates, contact g=3, P=pi/4, L=32; bound-like = >70% weight at |d|<=2; classed by N-weight (M-like <0.3, mixed, N-like >0.7), h3 by walkers-in-N (MM/NM/NN).

**h1 (split comparison, counts M-like/mixed/N-like).** x-line: M-only baseline 4 | leg(a2,b2) 4/0/1 | leg(tau,b1) 2/0/0 | leg(x,eta) 2/1/6 | full J 4/0/0. tau-line: baseline 12 | (a2,b2) 12/0/12 | (tau,b1) 4/0/9 | (x,eta) 4/0/11 | full J 21/3/14. a1-line: baseline 65 (frozen walker, trivial) -> contaminated.
Reading (perspective, one split/L/P): under x-line the raw leg asymmetry comes mostly from N-like states; M-like counts are 4/2/2/4. Under tau-line the two N legs are nearly identical (4/0/9 vs 4/0/11). So the asymmetry is split-dependent and mostly N-localisation, not shown intrinsic. tau-line and a1-line baselines are not clean.

**h2/h3 (chi, Form A, full J, polar U_N with det=e^{i chi}).** Prediction from U_N^3=e^{i chi}I: bound-state phase slope in chi is 0 (MM), 1/3 (NM), 2/3 (NN).
h3 (chi=1.0..1.4 step 0.1, classes MM/NM/NN): 6/1/2, 5/4/4, 7/1/3, 4/1/5, 6/0/5.
Slopes per step: MM +0.01, +0.01, +0.01, +0.02 (clean zero). NN +0.48, +0.41, (fit failed at range edge), +0.71. NM: too few states (0-4) to fit.
Reading: M-only states are chi-independent (confirmed, residual ~0.002). NN states shift with chi at slope ~0.4-0.7, i.e. chi enters the N-dominated spectrum, but 2/3 is not cleanly confirmed (state sets change with chi; fit gains modest). No N=2pi/ln(phi) periodicity or phi-ladder test run yet. Tag: superseded by 12h.
Next (done in 12h): track states by continuity (small chi steps, eigenvector overlap) or restrict to the NN subspace; then scan chi over 0..2pi*k.

**Data-format note (Cycle Instrument).** snap() stores chiU (current), psi (current), beatN, rec, turns[w,a,a1,p]. The winding is a state, not a path; a winding history needs chiU per beat, full psi per beat, or per-beat N-mode phases. Data-format limitation, not a bug. The winding has so far entered two-walker physics only through the form comparison (U_N^3=e^{i chi}I) and the chi scan above.


## 12h. chi scan without eigenvector tracking (spec.py, an2.py; sA/sC pickles)

Setup: full J, contact g=3, x-line rule, L=32, P=pi/4, polar U_N with det=e^{i chi}; 79 points, chi=0..2pi (grid = k*(2pi/N)/24, every 4th point; 2pi/N = ln(phi)=0.4812). Observable: Gaussian-smoothed (width 0.03) spectral density of the d=0 contact probe, split by walker class (MM / NM / NN), as a function of phase on the circle; shift between neighbouring chi found by circular cross-correlation.

**Tracking by eigenvector overlap failed** (trk_failed_tracking.py): bound-like states hybridise with the dense continuum (7-band continuum covers the circle); matched overlap fell to ~0.5 and N-weight jumped 0.03 -> 1.96 between steps. Not a usable method with N included.

**Slopes (phase shift per unit chi), Form A / collapsed form:**
- MM: 0.000 / 0.000 (exact zero, match 1.00). Predicted 0.
- NM: +0.37 (std 0.06) / +0.32 (std 0.02). Predicted 1/3.
- NN: +0.69 (std 0.08) / +0.69 (std 0.08). Predicted 2/3.
Match quality: MM 1.00, NM 0.98-0.99, NN 0.91+. Both forms agree. Tag: derived (prediction from U_N^3=e^{i chi}I, confirmed numerically for this seed, L, P, g).

**Periodicity test at k*ln(phi):** NN shift vs chi=0 at k=1,2,3,4: +0.46,+0.83,+1.23,+1.56 (match corr 0.72,0.64,0.62,0.61): no return at 2pi/N. Near chi~pi (k=6,7) the shift crosses zero with corr 0.82-0.87 (a partial mirror chi -> 2pi - chi, not a return). k=13 (chi=6.256, 0.027 short of 2pi) matches at shift ~0, corr 0.99 / 1.00, which is just chi~2pi, where U_N is identical. Collapsed form same pattern.
Reading: in two-walker physics chi enters as a clean charge-weighted phase (0, 1/3, 2/3 per walker in N) with the period of U_N itself (2pi). The N = 2pi/ln(phi) periodicity is, for this observable, just 2pi written in units of ln(phi); N non-integer means 13 steps do not close. No independent phi-ladder content found. Tag (re-tagged per user's harmonic-stack reading): confirmed, same-level walkers close at 2pi; cross-level untested at that point (see 12i). Earlier wording: does anything in the spectrum depend on chi *through ln(phi)* rather than through 2pi, e.g. if chi is driven by the cascade/record rather than set by hand? Single seed/L/P/g; collapsed-form U_N uses polar factor with free det.


## 12i. Cross-level two-walker spectrum and record-driven chi (cross.py, an3.py, drive.py)

**Cross-level construction (choice):** walker A has winding chi, walker B at the next level winds r times faster: U_N(A)=polarU(alpha=chi), U_N(B)=polarU(alpha=r*chi), r=phi (adjacent cascade level), controls r=2 and r=3/2. B's shift rule, gate, g=3 unchanged. Only the N-winding rate is level-dependent; the full one-body step power U^r (all eigenphases scaled, branch choice) was not tried. Same sector (L=32, P=pi/4, x-line, full J, Form A), contact-probe spectral density, classes by which walker is in N (AN-BN, AN-BM, AM-BN, AM-BM). Grid: 17 points on [0,2pi] plus chi=2pi*n, n=0..13. Both coins depend only on (chi_A, chi_B) mod 2pi, so the line chi_B=r*chi_A winds on a torus: closed for rational r, dense for r=phi.

**Results.**
- AM-BM: exactly chi-independent (slope 0, match 1.00) for all r.
- r=2: all four classes return exactly to chi=0 at every chi=2pi*n (corr 1.00, shift 0).
- r=3/2: return exactly at even n; odd n return at shift pi (AN-BN corr 1.00; the others at shift 0). Rational controls close, as they must.
- r=phi: AN-BN and AM-BN (B in N) never return exactly. Best-shift correlation with (0,0) at Fibonacci n=1,2,3,5,8,13: AN-BN 0.79,0.80,0.79,0.83,0.89,0.93; AM-BN 0.92,0.88,0.90,0.93,0.95,0.95. A weak rise toward near-closure at Fibonacci n (offsets of r*2pi*n from 2pi: 3.88, 1.48, -0.92, 0.57, -0.35, 0.21 rad), as expected for an irrational winding line on the torus. Non-Fibonacci n sit at 0.80-0.96 with no clean pattern (n=4 gives 0.96 at shift ~pi), so this tracks the B-winding offset more than n. AN-BM and AM-BM return exactly (B in M sees no winding; A returns at 2pi).
- Local slopes in chi_A (coarse, step 0.39): AN-BN median +0.84 (phi), prediction (1+r)/3=0.87 OK; r=2 +1.14 vs 1.00; r=1.5 +0.81 vs 0.83. AM-BN phi +0.46 vs r/3=0.54 OK; r=2 +0.27 vs 0.67 and r=1.5 +0.38 vs 0.50 (std 0.68) NOT matching. Slope estimates for AM-BN and AN-BM are not reliable at this step (aliasing between 2pi/3-related structure); treat the 1/3-per-walker law as confirmed only by 12h.

**Reading.** In this implementation, the cross-level spectrum is a function on a torus (chi_A, chi_B). With r=phi the path is quasi-periodic (never closes, near-closes at Fibonacci multiples), with r rational it closes. That is the harmonic-stack picture realised kinematically: it holds *by construction* of chi_B=r*chi_A, not as an emergent property of the spectrum. No extra phi-beating beyond torus quasi-periodicity was seen. Classes with no walker in N carry no cascade rate (AM-BM flat). Tag: choice (rate assignment) + derived consequence. Open link (live): whether a derived level coupling (not set by hand) gives the B-walker its r, and whether the full one-body step power changes anything.

**Record-driven chi (drive.py, tag: choice of rate).** chi_t = rho*t, one polarU(alpha=chi_t) per tick, probe |d=0, (tau,tau)> (NN) and (a2,a2) (MM), T=4096. Spectrum of the return amplitude C(t): static chi=0 NN peak/mean 308; rho=2pi/13 (exact Floquet, period 13) peak/mean 146 with spectral autocorrelation at lag rho = +0.37 (sharp comb); rho=ln(phi) peak/mean 21, ac +0.05; generic irrational rho=0.3 peak/mean 21, ac +0.10. MM unaffected by the drive. So driving the winding at ln(phi)/tick produces a quasi-periodic, non-Floquet response indistinguishable in character from any irrational rate; N=13.057 not an integer means no exact closure, the integer-period drive is the special one. phi enters only through the rate that is put in. Open link: derive the chi rate from the record/touch geometry (Cycle Instrument CHI_RATE=0.5 is a UI parameter, not derived).


## 12j. Step 6 test: 3D walker with N, two-walker sector (d3.py, d3two.py, d3scan.py)

**Construction.** One-walker step = step-2 walk A on the four M slots (local Mc, pane-0 shifts z,y,x with sigma_z,sigma_x,sigma_y, local V-dagger, pane-1 shifts x,y,z with sign -1, local V), ported to numpy and checked: M-block quasi-energies equal cos E = cos m (cos cos cos - sin sin sin) at four k to 1e-5, tan m - sin15deg = -9e-16, single-walker step unitary to 1e-15, no M-N leakage. N slots: coin = polar U_N (det e^{i chi}), shifts along x only by the 1D x-line rule (tau,a1 left, x right). **N-shift rule is a CHOICE** (N has no derived 3D motion). Two walkers: free step W_A x W_B, contact gate = full J bridge exp(-i g K_A K_B) at the same site (g=3, K=iJ 7x7). Fixed total-momentum sector, relative coordinate on L^3 ring, dimension 49 L^3. Built at L=4 (3136), P=(pi/2,pi/2,0). Two-walker sector step unitary to 1e-14.

**Test (i) winding slope law in 3D: holds.** chi_A=chi_B=chi from 0 to 1.2, step 0.1 (13 points), contact-probe spectral density, shifts by cross-correlation: MM slope +0.004 (std 0.005), NM +0.329 (std 0.021), NN +0.646 (std 0.018); predicted 0, 1/3, 2/3. Match quality 0.997 / 0.97 / 0.89. Cleaner than 1D (smaller step, smaller std). Bound-like states (>50% weight at d=0): 13-18 per chi, of which 3-11 M-like and 5-8 N-like, slowly varying. Tag: derived law, confirmed in 3D at L=4, one P, one form.

**Test (ii) pane parity in 3D: broken.** S=diag(1,-1,1,-1) on (a2,b1,b2,eta) satisfies SWS=+-W in 1D (where mass does not mix panes in the line-shift structure) but not for the 3D walker: ||SWS+W||=1.67, ||SWS-W||=0.35 at k=(1,1,0)2pi/8. A search over all 2^7 sign matrices at three k finds only trivial ones (overall sign, relative N/M sign). The 3D mass beta=[[0,V^dag],[V,0]] swaps panes by construction, so the conserved S_A S_B of step 5c/5d is a 1D result; in 3D same-pane/different-pane labels are not conserved. Tag: derived (exact search); consequence: the "which leg is odd" gauge reading of 5d does not carry over to the 3D walker.

**Test (iii) phi-ladder as walker quantisation: nothing found, as expected.** Single walker at k=0: M quasi-energy m=0.2533 per tick, N phases 0,+-2pi/3, ratio 2pi/3 / m = 8.27 (not phi, 8phi=12.94, nor a power). The walker has no phi; the cascade mass ladder (step 4) sits outside the walker's dynamics, consistent with 12h/12i. Open link 6 (restated by user): derive or refute the phi-ladder as an axiom of the level-rate assignment; currently no walker-model feature is known to force it. The sqrt(3)/2 prefactor is in the matrix; whether it forces a phi-ratio between levels is untested and probably needs a different construction than r-assignment.

**Test (iv) mesons: not run.** A spiral-mode mass (~237 MeV) needs a map from cascade level to mass inside the walker; no such map exists in the engine. Open.

**Limits.** L=4 is very coarse (relative momenta multiples of pi/2); P fixed; Form A only; N motion is the 1D rule; only the contact full-J gate. Exchange symmetry and form comparison in 3D not done.


## 12k. Hopf-angle expressions of the 3D walker; N and 3D directions (hopf.py)

**Re-tags (user's reading, kept as perspective):** (a) pane parity S_A S_B: "3D walker mixes panes per the step-2 assembly (mass beta=[[0,V^dag],[V,0]]); 1D pane parity is a 1D feature, not a 3D symmetry" (the 12j measurement stands: only trivial sign matrices satisfy SWS=+-W). (b) The walker is the shadow (truncated Y); 12j's null on a phi-ladder in the walker is expected, since the phi-ladder (N~8 phi, Paper 24) is a property of the ideal. (c) The 3D-with-N build of 12j is a **hybrid** (3D M-walker + 1D x-line N motion), not the 3D object; N's derived 3D motion is open.

**Cheap test: are the walker's constants Hopf-angle quantities (omega=cos(pi/4)=1/sqrt2, s=cos(pi/6)=sqrt3/2)?** Yes, exactly (checked to 1e-15):
- cos^2 beta = (1+s)/(3-s) = (15+8 sqrt3)/33 = cos 2m. (So the step-1/2 speed factor is a rational function of s alone.)
- tan m = sin(pi/4 - pi/6) = sin 15 deg: the 3D mass is the arctangent of the *difference* of the two Hopf angles. (m = arctan sin(pi/12) is transcendental; c_3D^2 = m/tan m = 0.97853.)
- tan beta = tan(pi/12)/omega = sqrt2 tan 15 deg = 0.37894.
- Pane-to-pane block of U_M has |entries| cos beta = 0.93511 and sin beta = 0.35435.
Caveat: any quantity derived from Y is algebraic in the entries 1, omega, s, so "expressible in omega, s" is automatic; what is non-trivial is the compact closed forms, and that the combination that appears is the difference pi/4 - pi/6 (tan m, tan beta) and s alone (cos^2 beta). Tag: derived (identity). Whether the 1D speed 0.955422 has a closed form is open (not matched to cos beta, cos^2 beta, m/tan m, or their simple functions).

**Why N alone cannot carry a 3D walk (exact):** two anticommuting hermitian involutions force trace 0, so need even dimension. N={tau,a1,x} has dimension 3, and the 1D x-line direction D_N=diag(-1,-1,1) has trace -1. So N supports at most the single direction of the 1D rule; extra directions must come from pairing N with M. The only pairing in Y's structure is the Fano bridge J=L_{a1} (tau-b1, x-eta, a2-b2; a1 fixed).

**Bridge supplies the Pauli triple (exact, new):** on the six paired slots (tau,b1,x,eta,a2,b2), with D6 = restriction of the 1D shift rule (trace 0) and K=iJ: K^2=1, K hermitian, and {D6,K}=0 (J D6 J^-1 = -D6 slot-by-slot). So (D6, K, i D6 K) is a Pauli triple on each of the three bridge pairs. On pane 0 (a2,b2) this is **exactly step 2's triple**: K|(a2,b2) = sigma_y (error 0), sigma_x = i sigma_z sigma_y (error 0), sigma_z = D. I.e. step 2's third direction -i D_x Gamma is the Fano bridge K on pane 0. Pane 1 (b1,eta) in the M walk uses -V sigma V^dag (via the coin), while the bridge pairs b1 with tau and eta with x; the two pairings of pane 1 are not yet reconciled. a1 is unpaired (J a1 = 0): the pole. Tag: derived identity; N-3D rule: open link (candidate: pair tau with b1 and x with eta through K, with a1 as pole; needs reconciling pane 1's two pairings, e.g. coin = U_N + U_M plus exp(alpha J) at the Fano rotation angle).


## 12l. 3D walker with N moved through the Fano bridge (d3b.py, d3scanb.py, d3ver.py)

**User's reconciliation (kept as perspective):** b1 is a junction, not a pairing: Fano lines (tau,a1,b1) and (b1,b2,eta) pass through it and it is one end of the bridge leg (tau,b1). The M walk's (b1,eta) pairing is mediated by b2 (pure material line); the bridge pairs are direct via K: tau-b1, x-eta; a1 is J's pole (impetus/gate: the operator is defined from it, so it does not move under it); a2 is the reference (void axis). Both structures coexist.

**Construction tested.** One-walker step = step-2 M walk, then coin U_N on N, then bridge shifts along z,y,x with the Pauli triple (sigma_z=D, sigma_x=iDK, sigma_y=K) on pairs (tau,b1) and (x,eta) (D = 1D x-line rule on the N slot, opposite on the M partner; sgn +1); a1 no motion; (a2,b2) no extra shift (K=sigma_y already in the M walk). Choice: **sequential composition** of the mediated M walk and the direct bridge shifts, bridge shifts at full strength, order z,y,x. Unitary to 1e-15.

**Results (L=4, P=(pi/2,pi/2,0), contact full-J gate g=3, Form A, chi_A=chi_B=chi in 0..0.5 step 0.1):**
1. M is no longer invariant: M-N leakage 0.58-0.59 in one tick at generic k; the step-2 dispersion (cos E = cos m (...)) is not reproduced by any band (e.g. k=(1,0,0)2pi/8: M formula 0.817, bridge-walker phases 0.25, 0.47, 0.88, 1.87, ...). Small-k band shifts are not isotropic.
2. **Winding slope law not preserved:** slopes MM +0.13, NM +0.29, NN +0.41 (predicted 0, 1/3, 2/3; match quality 0.99). Mean N-count of probe-weighted eigenstates is 0.80-0.93 for all three classes (96% of eigenstates are N-M mixed), so slope is not simply N-count/3 either; the interpretation is untested.
3. **Pane parity:** only the trivial overall sign satisfies SWS=+-W (the N/M relative sign of 12j is now broken as well). Consistent with the user's reading that 3D mixing is by design.
4. **No contact-bound states:** 0 of 3136 eigenstates with >50% weight at d=0, at all six chi (hybrid 12j walker: 13-18). Threshold-dependent, L=4 only.

**Reading.** With full-strength sequential bridge shifts the walker is a different object from both the M walk (no step-2/Hopf dispersion) and the 1D-N hybrid (no clean slope law, no contact bound states). So the bridge direction pairing cannot simply be stacked on the M walk. Structural reason (exact): a 3D walk with a mass term needs four mutually anticommuting hermitian generators, whose irreducible complex representation has dimension 4, so any such representation has dimension divisible by 4. M (dim 4) qualifies; six slots (dim 6) or N plus M (dim 7) do not. Six slots carry three massless Weyl-type doublets (D,iDK,K) on the bridge pairs but no mass term; b1 and eta belong simultaneously to the massive M Dirac block and to bridge doublets, so the two structures overlap on the same slots and do not commute. Tag: derived (representation-theory counting); the construction here is a **choice** and is falsified as a faithful N motion (not as the idea).
**Open link (live):** a construction where the bridge motion acts as a perturbation of the M walk (strength set by a derived quantity, e.g. the Fano rotation angle alpha in exp(alpha J), or a Hopf angle such as sin(pi/12)), so that the M-invariant limit and the step-2 dispersion are recovered at small strength; then scan strength for the first value where the slope law and the contact states change.


## 12m. The 8-dim carrier C(x)O: Cl(6)/Cl(7) check of the user's algebraic notes (cl6.py)

**Setup.** Octonion left multiplication on C^8 = C(+)Im O with basis (1, tau, a1, a2, b1, b2, x, eta); Fano lines from the engine (LINES, PHI). Checked: L_x^2 = -<x,x>, {L_x,L_y} = -2<x,y> (bilinear form) for random complex x,y to 3e-15; L_{a1} restricted to Im equals J (error 0). The user's matrix equals the engine's collapsed/33-Papers form (Y[tau,x]=-(1+i)omega).

**Verified (user's notes).**
- Kernel: Y v0 = 0 with v0 = ((-1+i)/sqrt2) a1 + x. Wording point: bilinear <v0,v0> = 1-i, so v0 is not null; u0 = v0/sqrt(1-i) has <u0,u0> = 1 and L_{u0}^2 = -1 exactly (eigenvalues +i x4, -i x4 on C^8). This is what is needed (complex structure), not nullness.
- u0*b for b in {b1,b2,eta} has no scalar part; vector parts land on {tau,a2} (for b1,b2) and {a1,x} (for eta), as stated.
- z_j = b_j - i u0 b_j: <z_j,z_k> = 0 exactly (bilinear, all j,k): they span a maximal isotropic 3-space, orthogonal to u0. alpha_j = L_{z_j}/2, alpha_j^dag := -L_{zbar_j}/2 equals the matrix Hermitian adjoint (error 0); {alpha_j,alpha_k} = 0, {alpha^dag,alpha^dag} = 0.
- The six operators generate M_8(C): span of ordered products has dimension 64.
- Cl(3): (L_{v+}/2r)^2 = 0, (L_{v-}/2r)^2 = 0, (iL_{u0})^2 = I, iL_{u0} anticommutes with both; Y_N eigenvalues are 0, +-r with r = sqrt(1-i).
**Two normalisations (not contradictions):** (1) Gram matrix <z_j,zbar_k> = [[1+sqrt2, -i, 0], [i, 1+sqrt2, 0], [0, 0, 1+sqrt2]], not 2*I (because u0 is complex, |u0|^2 = sqrt2), so {alpha_j,alpha_k^dag} = delta_jk I holds after the linear (Gram) rescaling of the modes, which does not change the isotropic span. (2) {L_{v+}/2r, L_{v-}/2r} = c I with c = -0.2071(1+i), not 1: rescale v-. Also (u0, v+, v-) is a complex-orthogonal frame (bilinear), not unitary: iL_{u0} is not Hermitian (error 0.64) and L_{v-}/2r != (L_{v+}/2r)^dag (error 0.5). The Clifford algebra is the same; the *-structure differs. This is the non-normality of Y_N (the transient/non-unitary side); a unitary walk needs the Hermitian generators.

**New structural facts (exact).**
- gamma_i = i L_{e_i} (i over the 7 slots) are Hermitian involutions that mutually anticommute: a Cl(7) representation on C^8 (the real-frame, unitary version). The N-block Cl(3) generated by (tau,a1,x) and the M-block four generators (a2,b1,b2,eta) are 3+4 mutually anticommuting Hermitian involutions: all of N's directions anticommute with all four possible mass directions from M. The dimension obstruction of 12l (7 not divisible by 4) is lifted on the 8-dim carrier.
- K8 = i L_{a1} on C^8 pairs ALL eight basis states: (1,a1), (tau,b1), (a2,b2), (x,eta). On the 7 slots a1 was J's pole; on the 8-dim carrier a1's partner is the scalar unit 1. The 1D rule extended by +1 on the scalar slot, D8, has trace 0 and satisfies {D8,K8}=0, so (D8, iD8K8, K8) is a Hermitian anticommuting Pauli triple on C^8 (four doublets). Perspective: a1's "pole" status is a 7-dim shadow effect.
- Y on C^8 (zero on the scalar) lies in grades 1-3 of Cl(7) with 16 nonzero components (grade weights 1: 0.343, 2: 0.595, 3: 0.125, grade 0: 0). Y is a Clifford element with no scalar part.

**Why this is not yet a walker (open, design decisions).** A Pauli triple has product proportional to i*I, so no fourth Hermitian generator can anticommute with all three (it would have to vanish). A massive 3D Dirac walk needs directions of alternating handedness (step 2: sigma on pane 0, -V sigma V^dag on pane 1). On the 8-dim carrier the four bridge doublets would need a handedness assignment (two and two) and the mass would couple them; in step 2 the mass couples (a2,b2) with (b1,eta), but b1 and eta now sit in the doublets (tau,b1) and (x,eta). Open link: the handedness/coupling assignment on the four bridge doublets and the coin (U8 = polar of Y8, with free phases on N and on the scalar slot), then check dispersion (Hopf constants), slope law, contact states on C^8.


## 12n. Hopf geometry of the 8-dim carrier and a Cl(7) Dirac walk (hopf8.py, carrier.py)

**User's reading (perspective, kept):** the 8-dim carrier is the total space of the octonion Hopf fibration (C(x)O ~ O^2, unit sphere S^15 -> S^8 with fibre S^7); a1<->scalar is inside the fibre; handedness should come from the fibration, not from a 2+2+2+2 assignment; the N-block, Fano plane, neutrinos are fibre structure; the observation collapse S^15 -> S^13 -> S^6 is a second fibration of the same S^15. The complex-orthogonal (bilinear) frame is the generative form; the unitary structure is the self-contained special case.
**Identification used for the numerics (a choice):** psi = a + i b in C(x)O <-> (p,q) = (a,b) in O^2 (real 16-vector); Hopf map (p,q) -> (|p|^2-|q|^2, 2 p qbar)/(|p|^2+|q|^2) in R+O = R^9, fibre over m = {(p, m p)}. Checked: |ab|=|a||b|, alternativity (1e-14); the fibre {(p,mp)} maps to one base point (spread 2e-16). C(x)O and the sedenion-type algebra O^2 agree as real vector spaces, not as algebras.

**Measured (vertical fraction of the S^15-tangent part of an operator field; 1.000 = fibre direction):**
- Multiplication by i: vertical fraction 1.000 exactly on fibres over unit imaginary base points (m^2 = -1, the S^6 inside S^8), 0.000 over real base points, 0.6 generic. (Derived: i maps the fibre over m to the fibre over -m^{-1}, equal to m iff m^2=-1.) So the complex structure of C(x)O is vertical precisely over S^6: a link to the S^6 of the S^15 -> S^13 -> S^6 chain.
- **All seven gamma_i = i L_{e_i} fields, including K8 = gamma_{a1}, are horizontal everywhere** (vertical fraction 0.000 at 300 random points, overlap with the fibre 3e-14), and they span 7 of the 8 horizontal directions (rank 7). So the Fano generators are base (S^8) tangent directions, not fibre directions. This supports "spatial directions are the base's" and **contradicts the reading that K = iL_{a1} is the fibre direction** (the (1,a1) pairing is a complex plane, but its generator is horizontal as a vector field; the vertical complex structure is i). Single identification, 300 random points plus special points.

**Dirac walk on C^8 from the Fano generators (exact result).** Directions: the three N generators gamma_tau, gamma_a1, gamma_x as axes (x,y,z) = (tau,a1,x) (any order of slots in N is allowed; orientation gives handedness). Panes: chirality eigenspaces of gamma_5 = i gamma_tau gamma_a1 gamma_x (it commutes with the three directions, anticommutes with every M generator). Mass: beta = gamma of any single M slot (a2,b1,b2,eta all give identical spectra), mass angle m = 0.253262 (input from step 2, derived there from U_M). Step: pane + gets shifts in order z,y,x, pane - gets order x,y,z (the step-2 symmetrisation), then coin cos m - i sin m beta. Result: all eight eigenphases have |phase| = arccos[cos m (cos kx cos ky cos kz - sin kx sin ky sin kz)] to 1e-5-1e-14 at four generic momenta (unitary 1e-16). With the orientation (x,y,z)=(x,a1,tau) the sign of the product-of-sines term flips: handedness = orientation of the N frame.
**Reading:** step-2's 3D walk is reproduced by 'N generates the 3D motion, M supplies the mass, panes = chirality of the N-frame', with no handedness assignment on doublets. Pane parity of 1D is then chirality, which the mass term flips in 3D. This is a free-walker result only. Not done on C^8: the winding coin (where does U_N's phase chi enter the Clifford carrier?), two-walker sector (64 x L^3 = 4096 states at L=4), slope law, contact states. Also open: which M direction the mass takes (SO(4) of M acts on it; Y/U_M may single one out), the mass angle m from the carrier itself, and whether the Hopf connection (not only the horizontal/vertical split) supplies the shift operator.
**On unitary vs complex-orthogonal (perspective, testable part):** both structures live on C(x)O (bilinear form from the octonion product, Hermitian form from the real structure). The walker needs the Hermitian one for probability conservation; the raw non-unitary N block (|lambda|=2^{1/4} per tick in the collapsed form) is the dynamical expression of the complex-orthogonal frame. The two-walker form comparison with the *raw* growing N block (listed open since 5e) is the direct test of whether the non-unitary form adds spectral content (growth rates, phases) that the polar form hides.


## 12o. Hints (user's readings, perspective) and the raw non-unitary N block (raw.py)

**Hint H1 - four vantages on {1, a1, a2, i}.** (user) One of the four is the axis, two are the pair, one residual. Vantage 3 = pole a1, pair (a2, i): a1 = impetus/gate (J a1 = 0 on the 7 slots, the operator is defined from it; derived), a2 = observer/reference (S_3-fixed point of the Fano plane; derived/paper), i = vertical over the S^6 locus (measured in 12n). Reading: "everything held at the beginning; the first moment is the first collapse through a1-as-pole; the totality is lost as actuality begins." Fourth vantage (pole = i): pure possibility, no observer. Tag: hint. Precision note from 12n: the measured fact is that i is vertical exactly over the fibres above the S^6 locus of unit imaginary base points (S^6 is a *base* locus; the fibres above it are S^7's); "all possible events" is interpretation.
**Hint H2 - N-block roles.** (user) a1 = potential, x = exchange, tau = rate/accumulation (gravity slot); tau -> a1 -> x = rate -> event -> result; lag between a1 and x = reading time; g = -alpha_0 grad tau (Paper 19) read as gradient of the event backlog. a1 is the joint between the Hopf-structural set {1,a1,a2,i} and the N-block set {tau,a1,x}; the (1,a1) pairing on the 8-dim carrier is that joint. Testable prediction stated by the user: in a 3D-with-N walker with winding coin and two-walker sector, the tau-gradient should track the a1*x event density (not just |tau|^2). Not runnable yet: needs the carrier two-walker sector plus a self-consistent tau-field (step-3 coupling); in a free packet all three N amplitudes share one envelope so the correlation is kinematic and not a discriminating test.

**What the N block alone shows (checked).** Y_N singular values (sqrt2, sqrt2, 0) in both Form A and collapsed; the top right-singular vector is pure tau (weight 1), i.e. tau is the direction with maximal one-step amplification. Chain parity: tau -> (a1,x) -> tau ..., odd ticks sit on tau, even ticks on (a1,x). Collapsed form: eigenvalues 0, +-r with |r| = 2^{1/4} = 1.1892, dominant eigenvector weights (tau,a1,x) = (sqrt2-1, 1-1/sqrt2, 1-1/sqrt2) = (0.414, 0.293, 0.293); norm doubles every 4 ticks; after an even number of ticks from a1 the weight is (0, 0.5, 0.5). Form A: nilpotent; tau dies after 2 ticks (Y^2 e_tau = 0), a1 and x after 3 (norms 1, 1, 1.414, 0). So "tau holds the amplification" is supported in both forms in the sense of the maximal singular direction; "tau holds the accumulation" in the sense of eigenvector weight only in the collapsed form (0.414 vs 0.293).

**Raw (non-unitary) N block in the two-walker sector** (1D, L=32, P=pi/4, full J contact g=3, x-line rule, N coin = raw Y_N, M coin = polar, same sector builder). Polar collapsed (control): 11 near-diagonal states (>70% weight at |d|<=2), all |lambda| = 1, N-weight 0-2. Raw collapsed: 18 near-diagonal states; Form A raw: 18. The raw spectra have eigenvalue moduli 0 to 1.848 (both raw forms) and the near-diagonal states sort by number of walkers in N: N-weight ~2 -> |lambda| 1.56 and 1.45; N-weight ~1 -> 1.10 (collapsed) or 1.16-1.19 (Form A); N-weight ~0 -> 1.00. (Single-walker collapsed growth per N walker is 1.189; the two-N-walker values 1.56/1.45 are not 1.189^2 = 1.414: no simple product law; the gate and shifts matter.) Contact probe |d=0; x,x>: norm 1 at t=0 growing to 90.5 at t=12 (collapsed raw), 90.5 (Form A raw) vs exactly 1 (polar). The M contact probe |d=0; a2,a2> also grows (13.1 at t=12 Form A raw, 12.1 collapsed raw): through the bridge gate, N's growth leaks into M. Reading: the polar form hides growth-rate classes quantised by N-content and hides the N->M leakage; the two raw forms differ in the moduli of the NM class (1.10 vs 1.18) where the polar forms (12: form comparison) differed in counts. Tag: measured, one L/P/g; not a law. Whether the leakage tracks tau-backlog is untested.


## 12p. Carrier two-walker sector (8 slots, L=4): winding coin and slope law (car2.py, car2fast.py, car2scan.py)

**Construction.** One-walker step on C^8 = (scalar, tau, a1, a2, b1, b2, x, eta): (1) N coin U8(chi) = 1 (+) U_N(chi) (+) 1_M, U_N = polar block with det e^{i chi} acting on the (tau,a1,x) components (choice: where chi enters the carrier); (2) mass coin cos m - i sin m gamma_b2 (m = 0.253262, step 2); (3) chirality-pane shifts with the N-generated directions (x,y,z) = (gamma_tau, gamma_a1, gamma_x): pane + applies x,y,z, pane - applies z,y,x; each axis shift sends the +1 eigenspace of the direction operator one way and the -1 eigenspace the other. With U8 off, the lattice step reproduces step 2's dispersion with deviation 0.0 at three momenta (unitary 1e-16); with the N coin the dispersion changes (unitary 9e-16). Two walkers: fixed total momentum P=(pi/2,pi/2,0), relative coordinate on a 4^3 ring, dimension 8*8*64 = 4096; contact gate cos g - i sin g K (x) K with K = gamma_a1 = i L_{a1} on C^8 (K^2 = 1 so the gate is exact exp(-i g K (x) K)), g = 3. Builder written from the 512x512 single-walker matrices (0.6 s per sector; first brute-force builder was ~1 h and was dropped); checked against a brute-force column to 4e-17; sector unitary 2e-15.

**Result (chi_A = chi_B = chi, 0..1.2 step 0.1, contact-probe spectral density, classes by probe slots with N = {tau,a1,x}, M = {a2,b1,b2,eta, scalar}):**
- slopes MM +0.235 (std 0.003), NM +0.252 (0.001), NN +0.267 (0.004); match quality >= 0.998. All three classes collapse to about 1/4; the 0 / 1/3 / 2/3 class structure of the 1D hybrid (12h) and 3D hybrid (12j) is gone.
- Cause: the direction operators mix all eight slots, so N-content is not a class label: eigenstate N-count (both walkers) at chi=0 is 0.05-1.5 for all 4096 states (694 / 2682 / 720 in bins 0.05-0.5 / 0.5-1 / 1-1.5), equipartition 2*3/8 = 0.75.
- Slope = (probe-weighted mean N-count)/3 holds on the carrier: MM 0.745 -> 0.248 (measured 0.235), NM 0.751 -> 0.250 (0.252), NN 0.763 -> 0.254 (0.267), at chi=0.5 (agreement 5%). So the winding law generalises to: spectral shift per unit chi = N-occupation / 3, which gives 0, 1/3, 2/3 only when N-occupation is a good quantum number. (In 12l the same relation failed, N-count 0.80-0.93 vs slopes 0.13-0.41; the carrier is cleaner.) Tag: measured; the N-occupation/3 relation follows from U_N^3 = e^{i chi} but is only checked here for one P, L=4, one g.
- Contact-bound states (>50% weight at d=0): none at any chi (threshold-dependent; L=4).

**Reading.** On the carrier N is no longer a sector but a content: chi shifts each eigenstate by (its N-weight)/3. The class structure 0/1/3/2/3 is a property of the 1D/hybrid builds where N and M do not mix. Not done: tau-gradient test (needs a tau-field coupling), form comparison on the carrier, raw non-unitary N on the carrier, other P, L=6 (dimension 13824, builder is fast; eig ~1 h), contact-bound states at weaker thresholds, derived mass direction in M.


## 12q. Is the 1/4 centre of the carrier slopes tied to m (or a2)? (mscan.py)

User's observation (perspective): carrier slopes MM 0.235 < NM 0.252 < NN 0.267, symmetric about 0.252 with spread +-0.015, close to the magnitude 0.2533 (the step-2 mass angle m); possible link to a2's role.
**Test:** repeat the carrier two-walker slope measurement (chi 0.4 -> 0.5, same sector) with the mass angle set to m = 0.1, 0.2533, 0.4, 0.7.
| m | MM | NM | NN | (N-count/3 for MM, NM, NN) |
| 0.1 | 0.242 | 0.257 | 0.280 | 0.250, 0.252, 0.256 |
| 0.2533 | 0.232 | 0.253 | 0.264 | 0.248, 0.250, 0.254 |
| 0.4 | 0.232 | 0.249 | 0.256 | 0.248, 0.250, 0.253 |
| 0.7 | 0.248 | 0.252 | 0.253 | 0.248, 0.250, 0.253 |
**Result:** the centre (NM) stays at 0.249-0.257 for every m; it does not track m. It equals the equipartition value (2*3/8)/3 = 0.25 exactly (N has 3 of 8 slots per walker, N-content ~0.75, slope = N-content/3). The closeness of 0.252 to m = 0.2533 is a coincidence at the 1% level (m differs from 0.25 by 1.3%; measurement scatter ~0.003). The class spread is not +-m: it is (MM-0.25, NN-0.25) = (-0.008,+0.030), (-0.018,+0.014), (-0.018,+0.006), (-0.002,+0.003) for the four m, i.e. it shrinks at large m and the deviation from N-count/3 is up to 0.03 (so slope = N-count/3 holds to ~5% at m = 0.25, up to ~10% at m = 0.1). Tag: measured; centre derived (equipartition).
**Structural observation on a2 (exact, mass slot b2 chosen):** each direction operator gamma_tau, gamma_a1, gamma_x pairs every slot exactly once, so "mixing all slots" touches a2 as it touches any slot (gamma_tau: a2-eta, gamma_a1: a2-b2, gamma_x: a2-b1). What is specific: under the chirality operator i gamma_tau gamma_a1 gamma_x the pairs are (1,a2), (a1,b2), (b1,x), (eta,tau), and under the mass gamma_b2 the pairs are (1,b2), (a1,a2), (b1,eta), (tau,x): a2's chirality partner is the scalar 1 and its mass partner is a1, the two members of the K = gamma_a1 doublet (1,a1). (The mass pairs follow from the Fano line (a1,a2,b2); another mass slot changes them.)


## 12r. Raw non-unitary N block on the carrier; slot populations of the growing mode (rawcar.py, pack.py)

**Setup.** Carrier walker of 12p with the N coin replaced by the raw 3x3 block Y_N (collapsed form, Form A), mass gamma_b2, M coin as before. Raw Y_N has singular values (sqrt2, sqrt2, 0): one N direction is annihilated each tick.
**Single walker (plane waves, L=8 cell).** Collapsed raw: moduli at k=0: 0, 0.996, 1,1,1,1, 1.084, 1.267; generic k: 1.08-1.10 (x4), 1, 1, 0 or 0.49. Form A raw: no growth (moduli <= 1; at k=(1,1,1) six moduli ~0.003).
**Dominant growing mode (collapsed, k=0, |lambda|=1.2675):** populations tau 0.422, a1 0.204, x 0.219, a2 0.154, all other slots 0: tau:a1:x = 2.06 : 1 : 1.07 (isolated N chain: 1.41 : 1 : 1). For the four possible mass slots the k=0 dominant mode has tau share 0.447 (b1), 0.422 (b2), 0.406 (a2), 0.403 (eta) and |lambda| 1.245, 1.268, 1.186, 1.169: tau is the largest population in every case; the M slots that join depend on the mass slot (a2 joins with 0.056 for b1, 0.154 for b2, 0.008 for eta; for a2-mass only b1,b2,eta at <=0.008). So "tau holds the most weight of the growing mode" is robust; "a2 is the only M slot in it" holds for b2 only.
**Real-space packet (L=16, sigma=2, k=0, 24 ticks), collapsed raw:** norm grows to 84 (x1.26 per tick late); populations settle to tau 0.42-0.43, a1 0.21, x 0.21, M 0.15, scalar ~0.001, from either an a1 or an a2 start. Early times show the chain alternation (start a1: tau 0.78 at t=1, a1+x 0.66 at t=2, tau 0.38 at t=3). Form A raw from a1: norm 1.34 at t=2 then decays to ~0.4, surviving population M 0.60, scalar 0.29, tau/a1/x ~0.01-0.1.
**Spatial test of 'tau tracks a1*x'.** corr(rho_tau, rho_a1*rho_x) 0.75-0.97 at t<=16 (a2 start 0.87-0.98), lower than corr(rho_tau, rho_a1+rho_x) (0.94-1.00); from an a1 start the correlation with the product collapses and turns negative after t~18 (-0.82 at t=24). In a free packet all slots share one envelope, so this cannot separate 'tracks a1*x' from 'tracks the total density'; not a discriminating test.
**Two-walker sector, raw N both walkers, contact gate g=3, L=4, P=(pi/2,pi/2,0):** collapsed raw: moduli 0 to 1.382; 1976 states >1.01, 427 near 1, 1693 <0.99 of which 1587 are exactly zero (dead); log|lambda| uncorrelated with eigenstate N-count (corr 0.03). Form A raw: moduli 0 to 1.139; 12 states >1.01, 3717 <0.99, 743 dead; log|lambda| anticorrelated with N-count (corr -0.74; states with N-count >= 1 decay by e^-6 per tick). Contact probe norms at t=12: collapsed raw (tau,tau) 5.1, (a1,x) 3.1, (a2,a2) 2.0, (1,1) 2.7, (a2,b2) 2.7; Form A raw (tau,tau) 1.7, (a1,x) 2.0, (a2,a2) 1.4. So N's growth leaks into M and the scalar on the carrier, and the two forms separate cleanly (growth vs decay), unlike the polar forms.
**Reading.** On the carrier the growth classes by N-content of the 1D hybrid (12o) are gone (N-content is not a label), but the form difference is stronger. tau is the dominant slot of the growing mode. Not run: tau-field coupling (a controlled-mass gate or self-consistent field). Free-packet correlations are non-discriminating; a discriminating version needs two interacting packets with a source defined as tau-density, a1*x-type (non-linear) or total density, compared for the induced acceleration, with the sign convention (attraction = mass decreasing toward the source) a choice. Not built.


## 12s. Two-packet mean-field probe of the tau-coupling (twopack.py)

**User's framing (kept):** this is a measurement of this implementation (mass slot b2, collapsed raw source packet, mean-field source, one definition at a time), not a confirmation or refutation of "the compounding of tau (rate), a1 (potential), x (exchange) is gravity"; the full statement needs the whole operation (raw collapsed carrier + self-consistent tau field + interacting packets + the source defined as an operation), which is not built.
**Setup.** Carrier lattice 16^3, 8 slots, 10 ticks, packets sigma=1.5, k=0. Packet A (source): raw collapsed N coin (growing, backlog), starts in a1; no back-reaction, evolves freely. Packet B (test): unitary polar N coin (chi=0), starts in a2 (tau content minimal at start), moves in a position-dependent mass angle m(x) = m0 - lambda S(x,t), S = A's density of the chosen kind at the current tick. Sign convention (choice): mass lowered near the source, so any positive source attracts. Strength: sum(S) = 1 each tick (normalised), lambda = 10 (peak dm ~ 0.19); an un-normalised variant (S as is, lambda = 2.5) was also run. Acceleration = quadratic fit of B's centroid shift (field minus free-drift control, t >= 2); B placed to the right and to the left of A (separation 3 or 4), odd part reported (attraction positive). B's free drift is large (-2.1 to -2.6 over 10 ticks), so only the difference to the control is used.
**Results (normalised sources, attraction acceleration x 1e-3; sep 3 / sep 4):** tau 0.86 / 0.94; a1*x 1.09 / 1.00; total 1.27 / 1.22; a1+x 1.52 / 1.40; controls: M density 0.56 / 0.68, scalar 0.33 / 0.62, a fixed Gaussian (not a walker density) 1.71 / 1.56. Un-normalised: tau 0.12 / 0.11 (x 1e-3 at lambda 2.5), total 0.48 / 0.49, a1+x 0.28 / 0.25, a1*x ~0 (the product of two small densities is far below the others).
**Reading.** Every source attracts at the same order of magnitude, including sources that are not N slots and a static Gaussian. tau and a1*x differ by 27% at separation 3 and 7% at separation 4, smaller than the spread between the controls; the ordering follows the profile and overlap of the source (the fixed Gaussian is strongest), not the slot identity. **Not discriminated at this level.** In the un-normalised variant a1*x is vanishingly weak simply because it is a product of two small numbers. Tag: measured; one geometry, one mass slot, mean-field, no back-reaction, no self-consistent tau field. Open link: the full operation (source as part of the dynamics, two raw packets interacting).


### 12t. Two-way profile-matched tau coupling (small upgrade of 12s)

Setup (twoway.py, twoway2.py): both packets raw collapsed N coin, start equal in tau/a1/x, L=16, T=10, sigma=1.5, separations 3 and 4 (both orientations averaged), lambda=10, mass angle of each packet m0 - lambda*F(other packet). Sources: tau, a1*x, total, a1+x, plus rho_sr = |psi* grad psi|^2/|psi|^2 (from the upstream sketch). Modes: native (own profile, normalised), frac (shape = source packet's total density, coefficient = channel fraction / its t=0 value; the "dynamic coefficient" version), growth (coefficient = absolute channel weight), thresh (step on channel-weight ratio).

Results (acceleration x1e-3, sep 3 / sep 4; sign = see below):
- native: tau -2.21/-1.50, a1*x -3.26/-1.95, total -2.11/-1.53, a1+x -2.40/-1.66, rho_sr -1.50/-1.33 (ordering follows profile again).
- frac (profile held fixed): tau -1.90/-1.34, a1*x -1.31/-0.94, total -2.11/-1.53, a1+x -1.47/-1.05, rho_sr -1.48/-1.05. Consistent spread, tau ~ total > a1+x ~ rho_sr ~ a1*x (tau vs a1*x ~45% at both separations).
- thresh: same as switch timing; carries no extra information.

Why frac differs, and why that is not slot identity: with the shape fixed, a slot can only enter through the scalar series c(t) (tau fraction stays ~0.5-0.9, a1*x dips to 0.26 then recovers, rho_sr falls to 0.23). Replay control: feeding the same c(t) to a slot-agnostic field (total shape x c(t)) reproduces every row exactly (e.g. tau -1.897 vs -1.897; a1*x -1.309 vs -1.309; this is by construction at this level). Slot-agnostic exponential schedules exp(-k t) bracket all slot results (k=0.05 gives -1.94, k=0.2 gives -1.57 at sep 3; tau ~ k 0.05, a1*x/rho_sr ~ k 0.15-0.2).

Sign: the one-way total-source check in this configuration gives -1.06 (sep 3), the opposite sign to the 12s attraction. 12s used a unitary test packet starting in a2; here the test packet is raw, N-rich, and has its own handed drift. So the sign of the response depends on the test packet's state and is not a clean gravity-sign marker at this level (convention: positive = approach; here all rows are negative = recession).

Ledger: two-way mean field with profile held fixed: measured; slot identity acts only through a scalar time series c(t); "not discriminated at this level" (second probe, after 12s). rho_sr as source: measured, same class. Threshold variant: measured, confounded (a step in time or profile). Full operation (source as operation, raw back-reaction): open link, heavy, parked. Upstream sketch shapes (dynamic coefficients, rho_sr, threshold) were tested as candidate considerations; none are refuted or confirmed by this.
