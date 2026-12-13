# Technical Report: Refutation of Theorem 1.24 and Corollary 1.25 (ii) (Problem 1) in Lezama (2021)

## 1. Target Source Paper and Scope

- **Target Paper:** Oswaldo Lezama, *"Some Open Problems in the Context of Skew PBW Extensions and Semi-graded Rings"*, Communications in Mathematics and Statistics **9**(3): 347–378 (2021), DOI: `10.1007/s40304-021-00238-7` (arXiv preprint: `arXiv:1908.04880`).
- **Paper Structure and Status Audit (through December 2026):**
  The paper is organized into five sections with five numbered problems:
  1. **Section 1.4 — Problem 1:** *"Investigate the Serre-Artin-Zhang-Verevkin theorem for semi-graded rings."* Lezama claims to resolve Problem 1 via **Theorem 1.24** (`theorem16.7.13`, *"The solution of Problem 1 is as follows"*) and **Corollary 1.25** (`corollary17.5.14`), highlighting both in the Introduction as two of the paper's three new results.
  2. **Section 2.1 — Problem 2:** "Study the Gelfand-Kirillov conjecture for bijective skew PBW extensions over Ore domains. Moreover, investigate for them the isomorphism $Q(Z(A)) \cong Z(Q(A))$." (Subsequent work by Lezama & Venegas, *Serdica Math. J.* 46(2), 2020, `arXiv:1911.10626`, gave a sufficient GK-dimension criterion and noted that $`Z(Q_r(A)) \cong Q(Z(A))`$ can fail in general.)
  3. **Section 3.1 — Problem 3:** Serre's problem for skew polynomial rings (excluded from scope).
  4. **Section 4.3 — Problem 4:** Noetherian domain conjecture for semi-graded AS-regular algebras (excluded from scope).
  5. **Section 5.1 — Problem 5:** Zariski cancellation problem for semi-graded AS-regular algebras of global dimension 3 (excluded from scope).
- **Literature Audit through December 2026:**
  A literature search across arXiv, SpringerLink, and follow-up works on semi-graded rings and noncommutative projective schemes (including Chacón & Reyes 2023, Reyes 2021–2026, and Rubiano & Reyes 2026) found no published erratum or counterexample refuting Theorem 1.24 or Corollary 1.25 (ii) of Lezama (2021).

---

## 2. Verbatim Target Statements

From Section 1.4 of Lezama (2021) (`arXiv:1908.04880`, Section 1.4, Theorem 1.24 / `theorem16.7.13` and Corollary 1.25 / `corollary17.5.14`):

> **Theorem 1.24 (`theorem16.7.13`).** Let $B$ be a $SG$ ring that satisfies (C1)–(C4) and assume that $\underline{B}$ satisfies the condition $`\chi_1`$, then there exists an equivalence of categories
> $$\operatorname{qgr}\text{-}\underline{B} \simeq \operatorname{qgr}\text{-}\Gamma(\pi(B))_{\ge 0}.$$

> **Corollary 1.25 (ii) (`corollary17.5.14`).** Let $B$ be a $SG$ ring that satisfies (C1)–(C4). If $`B_0 = K`$ is a field and $Gr(B)$ is left noetherian and satisfies $`\chi_1`$, then $\underline{B}$ satisfies $`\chi_1`$ and the following equivalences of categories hold:
> $$\operatorname{qgr}\text{-}Gr(B) \simeq \operatorname{qgr}\text{-}\underline{B} \simeq \operatorname{qgr}\text{-}\Gamma(\pi(B))_{\ge 0}.$$

Here:
- (C1) $B$ is left noetherian;
- (C2) $`B_0`$ is left noetherian;
- (C3) For every $n \ge 0$, $`B_n`$ is a finitely generated left $`B_0`$-module;
- (C4) $`B_0 \subset Z(B)`$;
- $`\underline{B} := \bigoplus_{d=0}^\infty \operatorname{Hom}_{\mathrm{sgr}\text{-}B}(B, B(d))`$;
- $`\Gamma(\pi(B))_{\ge 0} := \bigoplus_{d=0}^\infty \operatorname{Hom}_{\mathrm{qsgr}\text{-}B}(\pi(B), \pi(B(d)))`$;
- $`Gr(B) := \bigoplus_{d=0}^\infty F_d(B)/F_{d-1}(B)`$ with $`F_d(B) = B_0 \oplus \cdots \oplus B_d`$.

---

## 3. Root Cause of the Proof Gaps

1. **Gap in the proof of Theorem 1.24:** The paper invokes Artin–Zhang (1994, Theorem 4.5, S10) to claim that $`\rho: \underline{B} \to \Gamma(\pi(B))_{\ge 0}`$ has right-bounded kernel and cokernel because $\underline{B}$ satisfies $`\chi_1`$. However, Artin–Zhang's theorem applies to the map $`A \to \Gamma(\pi(A))_{\ge 0}`$ where $\Gamma$ is taken in $\operatorname{qgr}\text{-}A$ over the *same* ring $A$. Here $`\Gamma(\pi(B))_{\ge 0}`$ is computed in $\operatorname{qsgr}\text{-}B$, whereas the domain of $\rho$ is the strictly smaller ring $\underline{B}$ of global homogeneous endomorphisms of $B$. A finite-degree non-graded defect in $B$ can force $\underline{B}$ to collapse to $K$ while disappearing in the quotient category $\operatorname{qsgr}\text{-}B$, leaving $`\Gamma(\pi(B))_{\ge 0} \cong K[t]`$ and making $\operatorname{coker}(\rho)$ unbounded.
2. **Gap in the proof of Corollary 1.25 (ii):** The paper asserts without proof that $\operatorname{coker}(\eta: \underline{B} \to Gr(B))$ is right bounded. Because homogeneity in $\mathrm{sgr}\text{-}B$ requires $`B_n \cdot a \subseteq B_{n+d}`$ with *zero* lower-degree spill for every $n \ge 0$, non-graded lower-degree terms in $B$ eliminate almost all elements from $`\underline{B}_d`$ in *every* degree $d \ge 1$, so $\operatorname{coker}(\eta)$ is unbounded even for canonical skew PBW extensions like the first Weyl algebra $`A_1(\mathbb{Q})`$.

---

## 4. Counterexamples

### 4.1 Counterexample 1 (Refutes BOTH Theorem 1.24 and Corollary 1.25 (ii))

Let $K$ be **any field** (in particular $K = \mathbb{Q}$, characteristic $0$), and let $B = K[t]$ with additive subgroups
$$B_0 = K, \qquad B_1 = K(t+1), \qquad B_n = K t^n \quad (n \ge 2).$$

1. **Semi-graded ring ($SG$, and in fact $FSG$) satisfying (C1)–(C4):**
   - Every $`p(t) = \sum_{k=0}^N a_k t^k \in K[t]`$ has the unique decomposition
     $$p(t) = (a_0 - a_1)\cdot 1 + a_1 \cdot (t+1) + \sum_{k=2}^N a_k t^k \in \bigoplus_{n \ge 0} B_n.$$
   - For all $n \ge 0$, $`F_n(B) = B_0 \oplus \cdots \oplus B_n = \{p \in K[t] : \deg p \le n\}`$, so $`B_m B_n \subseteq F_{m+n}(B) = B_0 \oplus \cdots \oplus B_{m+n}`$ and $`1 \in B_0`$.
   - (C1) $B = K[t]$ is a PID (proved via Euclidean division), hence left noetherian.
   - (C2) $`B_0 = K`$ is a field, hence left noetherian.
   - (C3) Each $`B_n`$ is a 1-dimensional $K$-vector space, hence finitely generated over $`B_0`$.
   - (C4) $`B_0 = K \subseteq Z(B) = B`$.
2. **Exact computation of $\underline{B}$:**
   Let $`f \in \operatorname{Hom}_{\mathrm{sgr}\text{-}B}(B, B(d))`$ with $d \ge 1$, and set $`a = f(1) \in B_d`$. Since $`t+1 \in B_1`$, homogeneity requires $`(t+1)a = f(t+1) \in B_{d+1}`$:
   - If $d = 1$: $a = c(t+1)$ gives $`(t+1)a = c t^2 + 2c t + c \in B_2 = K t^2 \implies c = 0`$ (comparing constant terms; works in all characteristics).
   - If $d \ge 2$: $a = c t^d$ gives $`(t+1)a = c t^{d+1} + c t^d \in B_{d+1} = K t^{d+1} \implies c = 0`$ (comparing the $t^d$ coefficient; works in all characteristics).
   Thus $`\underline{B}_d = \{0\}`$ for all $d \ge 1$ and $\underline{B} \cong K$ (concentrated in degree $0$), which is left noetherian and satisfies $`\chi_1`$.
3. **Exact computation of $Gr(B)$ and $`\Gamma(\pi(B))_{\ge 0}`$:**
   - $Gr(B) \cong K[t]$ (standard $\mathbb{N}$-grading), which is left noetherian and satisfies $`\chi_1`$.
   - For $s \ge 2$, $`B_{\ge s} = t^s K[t] = \bigoplus_{p \ge s} B_p`$; for $s \in \{0, 1\}$, $`B_{\ge s} = B`$ because $t^2 - (t-1)(t+1) = 1$.
   - Since $B = K[t]$ is a domain, $B$ is torsion-free ($T(B) = 0$). Every cofinal semi-graded ideal $I \subseteq B$ with $B/I \in \mathrm{stor}\text{-}B$ contains $`B_{\ge m} = t^m K[t]`$ for some $m \ge 2$.
   - For every $d \ge 0$, every element of $`\Gamma(\pi(B))_d = \varinjlim \operatorname{Hom}_{\mathrm{sgr}\text{-}B}(I, B(d))`$ is uniquely represented by multiplication $`\mu_{c t^d} : B_{\ge 2} \to B(d)`$ ($c \in K$). Hence $`\Gamma(\pi(B))_{\ge 0} \cong K[t]`$ as an $\mathbb{N}$-graded $K$-algebra.
4. **Categorical Obstruction:**
   - For $C = \underline{B} \cong K$, $`C_{\ge 1} = \{0\}`$, so every element of every graded $C$-module is torsion ($T(M) = M$). Hence every endomorphism set in $\operatorname{qgr}\text{-}\underline{B}$ is a singleton (zero category).
   - For $`D = K[t] \cong Gr(B) \cong \Gamma(\pi(B))_{\ge 0}`$, the regular module $\pi(D) \in \operatorname{qgr}\text{-}D$ is torsion-free and satisfies $0 \neq \mathrm{id}$ in $`\operatorname{End}_{\operatorname{qgr}\text{-}D}(\pi(D))`$.
   - Because an equivalence of categories preserves subsingleton endomorphism sets (via fullness, faithfulness, and essential surjectivity), neither $`\operatorname{qgr}\text{-}\underline{B} \simeq \operatorname{qgr}\text{-}\Gamma(\pi(B))_{\ge 0}`$ nor $\operatorname{qgr}\text{-}Gr(B) \simeq \operatorname{qgr}\text{-}\underline{B}$ can hold.

### 4.2 Counterexample 2 (Canonical Noncommutative Skew PBW Extension Refuting Corollary 1.25 (ii))

Let $`B = A_1(\mathbb{Q}) = \mathbb{Q}\langle x, y \rangle / (yx - xy - 1)`$ with its canonical skew PBW semi-graduation $`B_d = \bigoplus_{i+j=d} \mathbb{Q} x^i y^j`$.
- $B$ is a bijective skew PBW extension, $FSG$, left noetherian domain satisfying (C1)–(C4), with $Gr(B) \cong \mathbb{Q}[x, y]$ (left noetherian, satisfies $`\chi_1`$).
- For $`a = \sum_{i+j=d} c_{ij} x^i y^j \in B_d`$, the Weyl relation $y x^i y^j = x^i y^{j+1} + i x^{i-1} y^j$ implies that $`y \cdot a \in B_{d+1}`$ if and only if $`i c_{ij} = 0`$ for all $i \ge 1$.
- Since $\operatorname{char}(\mathbb{Q}) = 0$, $a \in \mathbb{Q} y^d$, so $`\dim_{\mathbb{Q}} \underline{B}_d = 1`$ while $`\dim_{\mathbb{Q}} Gr(B)_d = d + 1`$.
- Hence $`x^d \in Gr(B)_d \setminus \operatorname{im}(\eta_d)`$ for every $d \ge 1$, so $\operatorname{coker}(\eta)$ is not right bounded, and $`\operatorname{qgr}\text{-}Gr(B) \simeq \operatorname{Coh}(\mathbb{P}^1_{\mathbb{Q}}) \not\simeq \operatorname{fdVect}_{\mathbb{Q}} \simeq \operatorname{qgr}\text{-}\underline{B}`$.

---

## 5. Lean 4 Formalization Summary

- **File:** `SemiGradedCounterexample.lean` (2,469 lines, pure Lean 4 `v4.36.0`, `Init`-only, zero external imports).
- **Verified Theorems:**
  - `SemiGradedRefutation.poly_is_pid`: every ideal of $K[t]$ is principal (C1).
  - `SemiGradedRefutation.sg_direct_sum_exists`, `sg_direct_sum_unique`, `sg_mul_mem`, `sg_one_mem`: full verification of Definition 1.6 ($SG$ ring).
  - `SemiGradedRefutation.cond_C2_field_noetherian`, `cond_C3_fg`, `cond_C4_central`: verification of (C2)–(C4).
  - `SemiGradedRefutation.homSgrB_eq_zero_of_pos`, `homSgrB_zero_eq_scalar`: exact computation $\underline{B} \cong K$.
  - `SemiGradedRefutation.coker_eta_not_right_bounded`: $\operatorname{coker}(\eta: \underline{B} \to Gr(B))$ is nonzero in every degree $d \ge 1$.
  - `SemiGradedRefutation.idealGe_is_B_ge`, `B_ge_one_eq_top`, `B_torsion_free`, `gammaPiB_eq_muMono`, `muMono_injective`, `coker_rho_not_right_bounded`: exact computation of $`B_{\ge s}`$, torsion-freeness, $`\Gamma(\pi(B))_{\ge 0} \cong K[t]`$, and non-right-boundedness of $\operatorname{coker}(\rho)$.
  - `SemiGradedRefutation.refute_Theorem_1_24`, `refute_Theorem_1_24_Q`: disproof of Theorem 1.24 for any field $K$ and concretely for $\mathbb{Q}$.
  - `SemiGradedRefutation.refute_Corollary_1_25_ii`, `refute_Corollary_1_25_ii_Q`: disproof of Corollary 1.25 (ii) for any field $K$ and concretely for $\mathbb{Q}$.
  - `SemiGradedRefutation.weyl_Q_coker_eta_not_right_bounded`: canonical skew PBW counterexample $`A_1(\mathbb{Q})`$ showing $\operatorname{coker}(\eta)$ is nonzero in every degree $d \ge 1$.
- **Axiom Audit (`#print axioms`):** Every main theorem depends strictly on the three standard Lean axioms `[propext, Classical.choice, Quot.sound]`.
