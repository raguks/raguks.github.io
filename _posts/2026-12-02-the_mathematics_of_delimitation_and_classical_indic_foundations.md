---
title: "The Mathematics of Delimitation: Game Theory, Spatial Geometry, Ensemble Simulations, and Classical Indic Foundations"
categories: [Jñāna, Tantra]
tags: [Math, Science, Niti, Delimitation, India, Politics, Women]
math: true
chart: true
ai-generated: true
---
# The Mathematics of Delimitation

### *Game Theory, Spatial Geometry, Ensemble Simulations, and Classical Indic Foundations*

> **Editorial Note**
>
> Electoral delimitation is often debated purely in the language of politics, identity, and constitutional law. Beneath those debates, however, lies a precise mathematical architecture. When a legislature expands by $50\%$—moving from $543$ to roughly $816\text{–}824$ seats—and redraws constituency boundaries across more than a billion citizens, it alters individual voter decisiveness, coalition bargaining leverage, spatial clustering, and vote-to-seat proportionality.
>
> This companion guide unpacks the modern mathematical machinery used by political scientists, economists, and computational geometers to audit electoral maps, provides full academic citations and open-access links, and traces how core computational habits in this field resonate with classical Indian mathematical traditions.

---

## I. The Six Mathematical Pillars of Electoral Delimitation

### 1. Individual Voting Power & Penrose’s Square Root Law

In mathematical political science, a single voter’s institutional "power" is measured by **pivotality**—the probability that one individual ballot breaks an exact tie and flips a constituency’s outcome from losing to winning.

In his seminal 1946 paper, British mathematician and geneticist Lionel S. Penrose demonstrated that in a constituency of $N$ voters making independent, equally likely binary choices ($p = 0.5$), the probability $P_{\text{pivotal}}(N)$ of casting the decisive vote scales asymptotically with the central peak of a binomial distribution:

$$P_{\text{pivotal}}(N) = \binom{N-1}{\lfloor (N-1)/2 \rfloor}\left(\frac{1}{2}\right)^{N-1} \approx \sqrt{\frac{2}{\pi N}} \propto \frac{1}{\sqrt{N}}$$

Rather than falling proportionally with electorate size as $\frac{1}{N}$, the decisive-vote probability declines much more slowly as $\frac{1}{\sqrt{N}}$ because random vote tallies cluster within roughly $\pm\sqrt{N}$ around a close split.

### The Two-Tier Trade-Off of a Parliament Expansion

Expanding a legislature—such as a 50% increase in seats—creates a structural tension across two tiers of representation:

* **Tier 1 (Voter to Constituency Representative):** Smaller constituencies ($N$ decreases) increase each voter's pivotal voting weight ($1/\sqrt{N}$ increases) and shorten the geographic and social distance between voters and their representative. However, if seat growth is frozen or uneven across states with different population growth rates, voters in larger-electorate seats experience lower pivotal weight than voters in smaller-electorate seats.
* **Tier 2 (Representative to Legislative Floor):** When total seats $S$ expand by a factor $k$ (for instance, a $1.5\times$ expansion), each individual legislator's raw seat share falls to $\frac{1}{kS}$—a $\left(1 - \frac{1}{k}\right)$ reduction in floor share (a $33.3\%$ drop for a $1.5\times$ expansion)—while an individual legislator's pivotal voting power on close floor votes scales as $\frac{1}{\sqrt{S}}$.

### Interactive Explorer: Penrose Scaling vs. Linear Scaling

<div style="margin: 1.5rem 0;">
  <label for="expansionSelect"><strong>Parliament Expansion Factor:</strong></label>
  <select id="expansionSelect" style="margin-left: 0.5rem; padding: 0.25rem 0.5rem;">
    <option value="1.0">1.0x (Baseline)</option>
    <option value="1.25">1.25x (+25% Seats)</option>
    <option value="1.5" selected>1.5x (+50% Seats)</option>
    <option value="2.0">2.0x (+100% Seats)</option>
  </select>
  <canvas id="penroseChart" height="140" style="margin-top: 1rem;"></canvas>
</div>

<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
<script>
(function () {
  const ctx = document.getElementById('penroseChart');
  const select = document.getElementById('expansionSelect');
  if (!ctx || !select) return;

  const baseN = 1800000;
  const sizes = [600000, 900000, 1200000, 1500000, 1800000, 2400000, 3000000];

  function buildSeries(factor) {
    const refN = baseN / factor;
    const penroseIdx = sizes.map((n) => Number((100 * Math.sqrt(refN / n)).toFixed(1)));
    const linearIdx = sizes.map((n) => Number((100 * (refN / n)).toFixed(1)));
    return { penroseIdx, linearIdx };
  }

  const initial = buildSeries(parseFloat(select.value));
  const chart = new Chart(ctx, {
    type: 'line',
    data: {
      labels: sizes.map((n) => (n / 1000000).toFixed(1) + 'M'),
      datasets: [
        {
          label: 'Penrose Law (1 / sqrt(N), Index)',
          data: initial.penroseIdx,
          borderWidth: 2,
          tension: 0.25
        },
        {
          label: 'Linear Scaling (1 / N, Index)',
          data: initial.linearIdx,
          borderWidth: 2,
          borderDash: [6, 4],
          tension: 0.25
        }
      ]
    },
    options: {
      responsive: true,
      plugins: {
        tooltip: { enabled: true }
      },
      scales: {
        x: { title: { display: true, text: 'Constituency Electorate Size' } },
        y: { title: { display: true, text: 'Relative Pivotal Weight Index' } }
      }
    }
  });

  select.addEventListener('change', function () {
    const next = buildSeries(parseFloat(this.value));
    chart.data.datasets[0].data = next.penroseIdx;
    chart.data.datasets[1].data = next.linearIdx;
    chart.update();
  });
})();
</script>

This yields **Penrose’s Square Root Law**, which exposes a fundamental two-tier trade-off when a parliament expands:

* **Local Constituency Efficacy ($P \propto 1/\sqrt{N}$):** Before delimitation ($543$ seats), an average Indian parliamentary constituency encompasses roughly $N \approx 2.5\text{ million}$ residents. Expanding the Lok Sabha by $50\%$ to $\approx 816$ seats reduces the average constituency size to $N' \approx 1.7\text{ million}$. Because pivotal probability scales with $1/\sqrt{N}$ rather than linearly with $1/N$, an individual citizen’s probability of casting a locally decisive vote increases by:

$$
\frac{P_{\text{after}}}{P_{\text{before}}} = \sqrt{\frac{N}{N'}} = \sqrt{\frac{2.5}{1.7}} \approx 1.213 \quad (+21.3\%)
$$

* **Parliamentary Floor Dilution ($w = 1/S$):** Simultaneously, each Member of Parliament’s direct voting weight inside the Lok Sabha drops from $\frac{1}{543}$ ($0.184\%$) to $\frac{1}{816}$ ($0.123\%$)—a $33.5\%$ reduction in per-seat floor leverage.

* **The Two-Tier Asymmetry:** Under Penrose’s two-tier model, if indirect citizen influence is the product of local pivotality and representative weight ($P_{\text{local}} \times w_{\text{MP}}$), expanding seats uniformly while holding state shares fixed boosts local responsiveness without automatically equalizing inter-state disparities where population per MP varies across states.

---

### 2. Apportionment Theory & Rounding Paradoxes

Before a single boundary is drawn on a map, whole integer seats ($s_i$) must be allocated to states or regions with fractional entitlements ($q_i = S \cdot \frac{P_i}{\sum P_j}$). Because seats cannot be fractioned, every apportionment formula resolves remainders differently:

* **Hamilton’s Largest Remainder Method:** Assigns each state its integer floor $\lfloor q_i \rfloor$ and distributes remaining seats to the states with the largest fractional parts ($q_i - \lfloor q_i \rfloor$). While intuitive, it is vulnerable to the **Alabama Paradox** (increasing total House size $S$ can cause a state to *lose* a seat) and the **Population Paradox**.
* **Divisor Methods (Webster / Sainte-Laguë and Huntington–Hill):** Divides each state’s population $P_i$ by a common divisor $d$ and rounds using arithmetic means (Webster: $n + 0.5$) or geometric means (Huntington–Hill: $\sqrt{n(n+1)}$). Divisor methods avoid house-size paradoxes and are monotonic with respect to population.
* **The 2026 Indian Formula:** Rather than reapportioning seats from scratch using current population—which would trigger severe inter-state transfers—the 2026 framework applies a uniform $50\%$ multiplier ($s'_i \approx 1.5 \, s_i$) anchored to the 2011 Census and frozen until 2051. Where current seat counts $s_i$ are odd integers (such as $39$, $25$, or $17$), multiplying by $1.5$ produces half-integers ($58.5$, $37.5$, $25.5$), making rounding rules consequential for both Lok Sabha totals and State Legislative Assembly integral-multiple rules.

---

### 3. Cooperative Game Theory: Banzhaf, Shapley–Shubik, and the Cube Law

Winning seats only translates into governing leverage through legislative coalition arithmetic. Cooperative game theory models Parliament as a **weighted voting game** $[q; w_1, w_2, \dots, w_n]$, where $q = \lfloor S/2 \rfloor + 1$ is the majority quota ($272$ before; $409$ at $816$ seats) and $w_i$ is the seat count of party or regional bloc $i$.

* **The Banzhaf Power Index ($\beta_i$):** Counts the number of coalitions $\mathcal{C} \subseteq N \setminus \{i\}$ that are losing without bloc $i$ ($w(\mathcal{C}) < q$) but winning with bloc $i$ ($w(\mathcal{C} \cup \{i\}) \ge q$). Normalized across all players:

$$
\beta_i = \frac{\eta_i}{\sum_{j=1}^{n} \eta_j}
$$

  where $\eta_i$ is the number of *swing* coalitions for bloc $i$.

* **The Shapley–Shubik Power Index ($\phi_i$):** Evaluates all $n!$ possible orderings in which blocs could join a coalition, measuring the fraction of permutations in which bloc $i$ casts the pivotal vote that pushes the cumulative seat tally across $q$:

$$
\phi_i = \sum_{\mathcal{C} \subseteq N \setminus \{i\}} \frac{|\mathcal{C}|! \, (n - |\mathcal{C}| - 1)!}{n!} \, \Big[ v(\mathcal{C} \cup \{i\}) - v(\mathcal{C}) \Big]
$$

  where $v(\mathcal{C}) \in \{0, 1\}$ indicates whether coalition $\mathcal{C}$ reaches the majority quota $q$.

* **The Cube Law & The Dictator Threshold:** In First-Past-the-Post (FPTP) systems, Kendall and Stuart’s empirical **Cube Law** observes that small vote-share leads often amplify into steep seat-share majorities:

$$
\frac{\text{Seats}_A}{\text{Seats}_B} \approx \left(\frac{\text{Votes}_A}{\text{Votes}_B}\right)^3
$$

  In a two-bloc or fragmented opposition setting, a smaller regional or minority bloc holds positive kingmaker power ($\beta_m > 0$) only when larger blocs sit within $|M_1 - M_2| < m$ seats of each other. Once a single party or pre-poll alliance clears the $409$-seat threshold independently ($M_1 \ge q$), it becomes a mathematical **dictator** ($\beta_{M_1} = 1$), collapsing the Banzhaf and Shapley–Shubik power indices of all outside blocs to strictly zero ($\beta_m = \phi_m = 0$)—regardless of whether those blocs gained seats in absolute terms.

---

### 4. Spatial Geometry, Percolation, and "Packing vs. Cracking"

Because voters live in geographically clustered towns, wards, and rural belts rather than uniform distributions, how a map partitions two-dimensional space directly controls seat outcomes under FPTP.

* **Spatial Autocorrelation (Moran’s $I$):** Measures whether demographic concentration in unit $i$ correlates with neighboring units $j$ under spatial weight matrix $W = [w_{ij}]$:

$$
I = \frac{N}{\sum_{i}\sum_{j} w_{ij}} \frac{\sum_{i}\sum_{j} w_{ij}(x_i - \bar{x})(x_j - \bar{x})}{\sum_{i}(x_i - \bar{x})^2}
$$

  Values near $+1$ indicate strong spatial clustering (enclaves or regional belts); values near $0$ indicate spatial randomness.

* **Index of Dissimilarity ($D$):** Measures residential segregation between group $A$ and group $B$ across $K$ census units:

$$
D = \frac{1}{2} \sum_{k=1}^{K} \left| \frac{a_k}{A_{\text{total}}} - \frac{b_k}{B_{\text{total}}} \right|
$$

* **Grid Resolution & Percolation Trade-offs:** Subdividing a state into $50\%$ more constituencies increases spatial grid resolution. Dense local clusters ($45\%\text{–}55\%$ at the sub-district scale) that were previously diluted inside sprawling $2.5\text{-million}$-person seats emerge as standalone plurality districts (**natural packing**), while surrounding seats experience a corresponding drop in that group’s vote share (**cracking**). Mathematically, finer polygons shift minority and sub-regional groups from *broad swing leverage* across many constituencies to *concentrated descriptive representation* in fewer seats.

* **Population Deviation & Geometric Compactness:** To audit whether boundary lines respect equal-population and shape norms, analysts compute:
  1. **Relative Population Deviation:** $\delta_i = \frac{P_i - \bar{P}}{\bar{P}}$
  2. **Polsby–Popper Compactness:** $\text{PP}(D) = \frac{4\pi \cdot \text{Area}(D)}{\text{Perimeter}(D)^2} \in (0, 1]$ (where $1$ is a perfect circle and values approaching $0$ indicate highly contorted shapes)
  3. **Reock Compactness:** $R(D) = \frac{\text{Area}(D)}{\text{Area}(\text{Minimum Bounding Circle of } D)} \in (0, 1]$

---

### 5. Discrete Markov Chain Monte Carlo (MCMC) Ensemble Analysis

Even when a map satisfies equal population, contiguity, and SC/ST reservation rules, there are astronomically many ways to partition a state’s census blocks or wards into $k$ districts. A single map cannot be judged in isolation without knowing what a *typical* neutral map looks like under the state’s actual political geography.

Modern computational redistricting models a state as a **dual graph** $G = (V, E)$, where vertices $V$ represent census units (blocks, villages, or municipal wards) weighted by population, and edges $E$ connect geographically adjacent units. A districting plan is a partition of $V$ into $k$ connected subgraphs $\{V_1, \dots, V_k\}$.

* **Recombination (ReCom) Random Walks:** Algorithms such as **ReCom** merge two adjacent districts $(V_a, V_b)$, draw a random spanning tree across $V_a \cup V_b$, and cut an edge that splits the merged region into two new connected districts within allowed population tolerances.
* **Outlier Detection:** Running millions of MCMC steps produces a reference ensemble of legally valid maps. By plotting the enacted map against the ensemble distribution (such as ranked seat-share boxplots or group-representation histograms), researchers can distinguish between *natural geographic clustering* and *intentional gerrymandering* with rigorous statistical confidence.

---

### 6. Electoral Proportionality & Multi-Party Fragmentation

Finally, macro-level metrics evaluate how faithfully the aggregate seat map translates total votes into parliamentary representation:

* **The Gallagher Least Squares Index ($G$):** Measures overall vote-to-seat disproportionality across $m$ competing parties, where $v_k$ is party $k$’s percentage of the national/state vote and $s_k$ is its percentage of seats won:

$$
G = \sqrt{\frac{1}{2} \sum_{k=1}^{m} (v_k - s_k)^2}
$$

  Lower values ($G < 5$) indicate highly proportional outcomes; higher values ($G > 15$) indicate majoritarian distortion typical of FPTP sweeps.

* **Shannon Entropy ($H$) & Effective Number of Parties ($N_{\text{eff}}$):** Measures multi-party fragmentation within individual constituencies or legislatures:

$$
H = -\sum_{k=1}^{m} p_k \ln(p_k), \qquad N_{\text{eff}} = \frac{1}{\sum_{k=1}^{m} p_k^2}
$$

  where $p_k$ is party $k$’s vote share. As constituencies shrink by a third, localized caste and municipal rivalries often alter $H$ and $N_{\text{eff}}$—either consolidating two-way contests or splintering multi-cornered races.

---

### Summary Matrix: Structural Shifts at a Glance

| Mathematical Dimension | Core Formula / Metric | Before ($543$ Seats) | After ($\approx 816$ Seats) | Structural & Political Impact |
| :--- | :--- | :--- | :--- | :--- |
| **Individual Pivotality** | $P \propto 1/\sqrt{N}$ | $N \approx 2.5\text{M}$ | $N' \approx 1.7\text{M}$ | $+21.3\%$ higher probability of casting a locally decisive vote. |
| **MP Floor Weight** | $w = 1/S$ | $0.184\%$ per MP | $0.123\%$ per MP | $-33.5\%$ dilution in each individual MP’s parliamentary vote share. |
| **Coalition Power** | $\beta_i, \, \phi_i$ | Quota $q = 272$ | Quota $q = 409$ | $\beta_m \to 0$ immediately if a single alliance clears $409$ seats. |
| **Spatial Resolution** | Moran’s $I$, $D$, $\text{PP}(D)$ | Coarse grid | $50\%$ finer grid | Shifts groups from broad swing blocs to localized plurality seats. |
| **Ensemble Baseline** | Graph MCMC (ReCom) | $543$-node partition | $816$-node partition | Tests whether SC/ST/minority splits deviate from neutral geography. |
| **Proportionality** | $G = \sqrt{\frac{1}{2}\sum(v_k - s_k)^2}$ | FPTP amplification | FPTP amplification | High sensitivity to multi-party vote splitting ($H$) in smaller seats. |

---

## II. Full Academic References & Open-Access Resources

### Apportionment & Fair Representation
1. **Balinski, Michel L., and H. Peyton Young.** *Fair Representation: Meeting the Ideal of One Man, One Vote.* 2nd ed., Brookings Institution Press, 2001. *(Comprehensive mathematical treatise on divisor methods, Hamilton’s method, and apportionment paradoxes.)*
2. **Huntington, Edward V.** "The Apportionment of Representatives in Congress." *Transactions of the American Mathematical Society*, vol. 30, no. 1, 1928, pp. 85–110.

### Cooperative Game Theory & Voting Power
3. **Penrose, Lionel S.** "The Elementary Statistics of Majority Voting." *Journal of the Royal Statistical Society*, vol. 109, no. 1, 1946, pp. 53–57.
4. **Banzhaf, John F., III.** "Weighted Voting Doesn’t Work: A Mathematical Analysis." *Rutgers Law Review*, vol. 19, no. 2, 1965, pp. 317–343.
5. **Shapley, Lloyd S., and Martin Shubik.** "A Method for Evaluating the Distribution of Power in a Committee System." *American Political Science Review*, vol. 48, no. 3, 1954, pp. 787–792.
6. **Straffin, Philip D., Jr.** "The Shapley–Shubik and Banzhaf Power Indices as Probabilities." *The Shapley Value: Essays in Honor of Lloyd S. Shapley*, edited by Alvin E. Roth, Cambridge University Press, 1988, pp. 71–81.
7. **Kirsch, Werner.** "On Penrose’s Square-Root Law and Beyond." *University of Texas at Austin Mathematical Physics Archive (`mp_arc`)*, Preprint 07-231, 2007. [Open-Access PDF](https://web.ma.utexas.edu/mp_arc-bin/mpa?yn=07-231)
8. **Felsenthal, Dan S., and Moshé Machover.** *The Measurement of Voting Power: Theory and Practice, Problems and Paradoxes.* Edward Elgar Publishing, 1998.

### Spatial Statistics, Compactness & Computational Redistricting (MCMC)
9. **DeFord, Daryl, and Moon Duchin.** *Introduction to Discrete MCMC for Redistricting.* Metric Geometry and Gerrymandering Group (MGGG) Redistricting Lab, MIT / Tufts University, 2019. [Open-Access PDF & Resources](https://mggg.org/)
10. **DeFord, Daryl, Moon Duchin, and Justin Solomon.** "Recombination: A Family of Markov Chains for Redistricting." *Harvard Data Science Review*, vol. 3, no. 1, 2021. [Open-Access Article](https://hdsr.mitpress.mit.edu/pub/1ds8ptxu)
11. **Levin, David A., Yuval Peres, and Elizabeth L. Wilmer.** *Markov Chains and Mixing Times.* 2nd ed., American Mathematical Society, 2017. [Free Author PDF](https://pages.uoregon.edu/dlevin/MARKOV/markovwriting.html)
12. **Moran, Patrick A. P.** "Notes on Continuous Stochastic Phenomena." *Biometrika*, vol. 37, no. 1–2, 1950, pp. 17–23.
13. **Polsby, Daniel D., and Robert D. Popper.** "The Third Criterion: Compactness as a Procedural Safeguard Against Partisan Gerrymandering." *Yale Law & Policy Review*, vol. 9, no. 2, 1991, pp. 301–353.

### Electoral Proportionality, Fragmentation & The Cube Law
14. **Gallagher, Michael.** "Proportionality, Disproportionality and Electoral Systems." *Electoral Studies*, vol. 10, no. 1, 1991, pp. 33–51.
15. **Kendall, Maurice G., and Alan Stuart.** "The Law of the Cubic Proportion in Election Results." *British Journal of Sociology*, vol. 1, no. 3, 1950, pp. 183–196.
16. **Laakso, Markku, and Rein Taagepera.** "'Effective' Number of Parties: A Measure with Application to West Europe." *Comparative Political Studies*, vol. 12, no. 1, 1979, pp. 3–27.
17. **Shannon, Claude E.** "A Mathematical Theory of Communication." *Bell System Technical Journal*, vol. 27, no. 3, 1948, pp. 379–423.

---

## III. Echoes in Classical Indian Mathematics

While modern electoral redistricting models—graph Markov chains, spatial autocorrelation, and cooperative game indices—were formulated in the twentieth and twenty-first centuries for mass democracies and geographic information systems, the underlying mathematical habits they rely on have deep roots in classical Indian mathematics. Readers looking to explore these foundational concepts in their historical Indic context can turn to four classic traditions:

### 1. Combinatorics and Exhaustive Enumeration (*Prastāra* and *Khaṇḍameru*)
Modern MCMC redistricting algorithms explore vast spaces of discrete partitions to determine what a "typical" configuration looks like. Long before modern computing, Indian prosodists and mathematicians pioneered systematic combinatorics to enumerate discrete arrangements without missing a single case:
* **Piṅgala’s *Chandaḥśāstra* (c. 3rd–2nd century BCE):** In analyzing Sanskrit poetic meters built from sequences of light (*laghu*, $1$ beat) and heavy (*guru*, $2$ beats) syllables, Piṅgala formulated algorithms for *prastāra* (generating all $2^n$ binary combinations in systematic order), *naṣṭa* (recovering the exact arrangement from its index number), and *uddiṣṭa* (finding the index of a given arrangement)—anticipating binary positional representation and combinatorial indexing.
* **Halāyudha (*Mṛtasañjīvanī*, 10th century CE) and Hemacandra (*Chando’nuśāsana*, c. 1150 CE):** Halāyudha expanded Piṅgala’s *Meru Prastāra*—a pyramidal table of binomial coefficients $\binom{n}{r}$ known centuries later in Europe as Pascal’s triangle—while Hemacandra articulated the additive recurrence sequence ($1, 1, 2, 3, 5, 8, \dots$) for counting meters of total duration $n$, predating Fibonacci’s *Liber Abaci* (1202 CE) by half a century.
* **Bhāskara II’s *Līlāvatī* (1150 CE):** Dedicated an entire chapter (*Aṅkapāśa*, "the net of digits") to permutations, combinations, and partitions of numbers under constraints.

### 2. Algorithmic Iteration and Modular Arithmetic (*Kuṭṭaka* and *Cakravāla*)
Modern apportionment and seat-rounding methods rely on integer remainders, ratios, and discrete optimization. Classical Indian mathematics elevated step-by-step algorithmic procedures (*karaṇa*) to a central art form:
* **Āryabhaṭa’s *Āryabhaṭīya* (499 CE, *Gaṇitapāda*):** Formalized the *kuṭṭaka* ("pulverizer") algorithm—an iterative Euclidean-style procedure for solving linear Diophantine equations $ax + c = by$ and systems of simultaneous congruences (originally developed to compute planetary conjunction cycles from orbital remainders).
* **Brahmagupta’s *Brāhmasphuṭasiddhānta* (628 CE) and Bhāskara II’s *Bījagaṇita* (1150 CE):** Extended *kuṭṭaka* and developed *vargaprakṛti* ("the nature of squares"), culminating in the **Cakravāla (cyclic) method**—an optimal iterative algorithm for finding integer solutions to quadratic indeterminate equations ($Nx^2 + 1 = y^2$) centuries before Lagrange’s continued-fraction proof.

### 3. Geometric Mensuration and Polygon Subdivision (*Kṣetravyavahāra*)
Modern GIS compactness metrics (Polsby–Popper and Reock) compare the area of an irregular polygon against its perimeter or bounding circle. Classical Indian geometry examined area-perimeter invariants, polygon decomposition, and circle-square transformations:
* **The *Śulbasūtras* (Baudhāyana, Āpastamba, Kātyāyana, c. 800–500 BCE):** Developed constructive geometry for transforming sacrificial altars (*vedi*) from squares to circles, rectangles, and isosceles trapezoids while strictly preserving total area—requiring precise rational approximations for $\sqrt{2}$ and area-conserving polygon subdivisions.
* **Brahmagupta and Bhāskara II (*Kṣetravyavahāra*):** Derived exact area formulas for cyclic quadrilaterals ($A = \sqrt{(s-a)(s-b)(s-c)(s-d)}$), diagonals, and circumradii, establishing classical tools for bounding polygons inside circles—the exact geometric intuition behind modern Reock compactness scores.

### 4. Discrete Approximation and Infinite Series (The Kerala School)
Probability approximations such as Penrose’s $\sqrt{2/(\pi N)}$ asymptotic formula depend on $\pi$ and continuous limits of discrete sums. Between the 14th and 16th centuries, **Mādhava of Saṅgamagrāma**, **Nīlakaṇṭha Somayājī** (*Tantrasaṅgraha*, 1501 CE), and **Jyeṣṭhadeva** (*Yuktibhāṣā*, c. 1530 CE) pioneered power-series expansions for $\pi$, sine, and cosine alongside remainder-correction terms (*saṃskāra*) to accelerate convergence when approximating continuous curves from discrete terms.

### Primary & Secondary Sources on Classical Indian Mathematics
1. **Datta, Bibhutibhushan, and Avadhesh Narayan Singh.** *History of Hindu Mathematics: A Source Book* (Parts I & II). Motilal Banarsidass, 1935/1962.
2. **Plofker, Kim.** *Mathematics in India.* Princeton University Press, 2009. *(Authoritative scholarly history covering the Śulbasūtras, Piṅgala, Āryabhaṭa, Brahmagupta, Bhāskara II, and the Kerala school.)*
3. **Sarasvati Amma, T. A.** *Geometry in Ancient and Medieval India.* Motilal Banarsidass, 1979.
4. **Colebrooke, Henry Thomas (trans.).** *Algebra, with Arithmetic and Mensuration, from the Sanscrit of Brahmegupta and Bháscara.* John Murray, 1817. [Public-Domain Digital Edition via Internet Archive](https://archive.org/details/algebrawitharith00brahuoft)
5. **Sarma, K. V., K. Ramasubramanian, M. D. Srinivas, and M. S. Sriram (trans. & eds.).** *Gaṇita-Yukti-Bhāṣā (Rationales in Mathematical Astronomy) of Jyeṣṭhadeva.* Hindustan Book Agency / Springer, 2008.


This article is largely AI generated based on specific questions. Verify before use.