# **Records, Irreversibility, and the Arrow of Time: Local Commitment, Cosmic Asymmetry, and the Principle of Super-Balance in Informational Monism**

**From Thermodynamic Memory to Complexity-Resolved Temporal Structure**

**Ariel Marom** · Philosopher and Multidisciplinary Researcher
marom.ariel@gmail.com · ORCID: 0009-0003-1095-9530
Academia: https://ariel.academia.edu/ArielMarom · LinkedIn: https://www.linkedin.com/in/ariel-marom-1612a510/

## **Front Matter and Series Statement**

* **Rank:** **Blueprint of the Corpus of Informational Monism** — slot to be assigned in IM-BP-00
* **Identifier, retained:** `IM-PHILPHYS-2026-TIME01`
* **Edition / Version:** Version 1.0 (Academia.edu / Zenodo release)
* **Licensing:** Creative Commons Attribution 4.0 International (CC-BY-4.0)
* **Date of Completion:** October 2026
* **Repository Note:** Prepared as a technical extension to the master monograph *Informational Monism: The Architecture of a Living Cosmos (Opus Magnum)* and as the fourth foundational study of the series, after *Black Hole Information and the Uroboros Meta-Loop* (IM-PHILPHYS-2026-BH01), *Quantum Measurement and the Holographic Monad* (IM-PHILPHYS-2026-QM01) and *Beyond Particle Ontology* (IM-PHILPHYS-2026-BEL01). The numerical checks of Appendix C are reproducible from the script `time_check.py`. This version is a theoretical and interpretive research work and has not undergone formal peer review.


---

> ## **Notification Note**
>
> **This study was written before the Blueprints series, and its coordinates are its own.** It was completed in October 2026, in advance of the Corpus of Informational Monism — Blueprints and of the Monographs assembled from it. Its basis is the **first versions of the Informational Monism corpus** and the author's monograph on the **nature of time**, and it is the fourth of the foundational studies of the earlier `IM-PHILPHYS` series, after the studies of black-hole information, of quantum measurement and of Bell correlations. That series rests on roughly fifty primary papers which the whole Blueprints series also rests on, and its references are retained here as they were written.
>
> **Three consequences, stated once.** Its **postulate scheme is local** — `H1`, `H2`, `H5`, `H6`, `J1`–`J3`, `C1`–`C4` — and it has been left local by the author's instruction rather than re-anchored to the canonical identifiers of IM-BP-01; a reader moving between this study and the canon should read the local labels as this work's own and not as register numbers. Its **grade convention uses three of the corpus's five**, `[P]`, `[I]` and `[Ax]`, so neither `[C]` nor `[counter]` appears, and the adverse material a later Blueprint would distribute to the point where it bites is gathered instead in Section 11 — a difference of register and not of candour. And its **references to companion works use letter keys** of the earlier series rather than Blueprint numbers.
>
> **What has been added for correspondence with the Corpus** is this note, a Table of Contents, a statement of the register entries this study bears on (§11.6), and the declared joints with the Triptych (§10.6). Nothing in the argument has been altered.
>
> **One matter of priority, which the correspondence pass established.** This study is the **locus of first statement** for four of its constructions, which Volume I of the Triptych now carries in canonical form: the separation of **direction** from **status** (§4.3; Volume I, §10.2), the **partial order of records** (Definition 5.2; Volume I, §10.3), the **measure of fixity by anchoring dissipation** (Definition 6.1; Volume I, §10.4), and the **two routes by which a finite unitary architecture may avoid saturation** (§8.3; Volume I, §11.3). Where the wording of this study differs from the Triptych's, **the Triptych governs**, and the difference is this study's age and not a variant reading.

---

## **1. Summary and Epistemic Demarcation**

### **1.1 Abstract**

The microscopic laws of closed quantum evolution do not distinguish the past from the future, and the world of experience does. The standard response traces the difference to a special low-entropy condition at the beginning of the cosmos, derives from it a thermodynamic gradient, and reads the asymmetry of records, memory and agency as a consequence of that gradient. The account is powerful and it is incomplete in a specific way. It supplies a *direction*, which is the side of time toward which entropy increases, and it supplies no independent account of a *status*, which is the difference between what has been fixed and what is still open. Nor does it say how the laboratory irreversibility of a single record is related to the large-scale structure that cosmology describes.

This monograph proposes a placement of temporal asymmetry within Informational Monism. It treats the arrow of time as a structured family of related asymmetries, and it refuses to treat it as one master fact from which all others fall out. At the local level, a measurement is an irreversible commitment: a pointer alternative is anchored in a dissipative process, and undoing it carries a cost that can be stated in bits and bounded in probability. At the level of accessibility, the black hole monograph of the series separated the fine-grained information, which stays conserved, from the structure that a resource-bounded observer can read, which does not. At the cosmic level, the Principle of Super-Balance is retained as an explicit postulate that the architecture does not terminate in equilibrium or in complexity saturation. The three are shown to be different operations, and the monograph argues that none of them, taken alone, yields a cosmology.

The monograph does not derive the thermodynamic arrow, and it inherits the Past Hypothesis, or a complexity-resolved counterpart of it, as an input. It does not replace statistical mechanics, and it makes no new prediction. What it adds is a distinction between direction and status that the standard package tends to blur; a quantitative reading of the status of a record in terms of the dissipation that anchors it; a record-based partial order that does not require a global foliation; a demonstration that the complexity-resolved arrow shares the boundary-condition dependence of the entropic one; and a statement of the Principle of Super-Balance as a constraint on any completion of the architecture, together with the observation that it cannot be implemented by a non-unitary modification of the Tier-2 state. Costs, open problems and conditions for revision are stated, and five small numerical checks are reproducible from the accompanying script.

### **1.2 Highlights**

* **Direction and status are separated.** The thermodynamic arrow, which orients the time axis, is inherited from a boundary condition. The fixity of a record, which separates the committed past from the open future, is a distinct property, and it is the one to which the architecture contributes.
* **Fixity is quantified.** A record anchored with entropy production $\Sigma_{\text{diss}}\ge k_B\ln2\cdot N_{\text{rec}}$ (the stabilization condition of the measurement monograph) is spontaneously undone with probability at most $2^{-N_{\text{rec}}}$. The bound is a consequence of the integral fluctuation theorem and is verified numerically on a driven bit.
* **No arrow without a boundary condition.** A stationary reversible dynamics produces records that are symmetric about a fluctuation minimum. The result is proved for reversible chains and checked on the Ehrenfest urn.
* **The complexity arrow is not independent.** The growth of quantum complexity gives a coarse-graining-independent formulation of the direction of time, and it requires a low-complexity initial condition just as the entropic arrow requires a low-entropy one.
* **Super-Balance is stated as a constraint on completions.** The postulate is incompatible with a finite closed Tier-2 Hilbert space under unitary evolution. It can be satisfied by a growth of the Tier-2 space or by a reservoir exchange, and the monograph says that it does not choose.
* **Costs stated.** Direction is not explained, the measure of Super-Balance is unspecified, the covariant multi-record structure is incomplete, and the architecture's contact with observational cosmology is weak.

### **1.3 Keywords**

**Specific to this study:** fixity of a record; the record order; direction and status; anchoring dissipation; the undoing bound; the Principle of Super-Balance; uncomplexity; the Past Complexity Hypothesis; complexity-resolved accessibility; the two routes to non-saturation.

**General:** arrow of time; irreversible records; Past Hypothesis; Landauer principle; fluctuation theorems; quantum measurement; quantum complexity; recurrence; thermodynamics of computation; Informational Monism; foundations of physics.

### **1.4 Position in the Corpus and Relation to the Companion Monographs**

The present work is the fourth of the foundational studies that the series applies to its own architecture. The monograph on black hole information examined the cosmological limit, at which the fine-grained state is conserved and a bounded observer can read it only at exponential cost (Marom 2026d). The monograph on measurement examined the micro-foundational interface, at which a superposition meets a record (Marom 2026g). The monograph on Bell correlations examined the relational limit, at which two records are formed under one joint law with no signal between them (Marom 2026a). The present monograph examines the temporal limit: what it is for a record to be fixed, for a past to be closed and a future to be open, and how that local distinction relates to the large-scale questions of accessibility and saturation that the first study raised.

The argument depends on the three companions in specific ways. It uses the stabilization condition and the definition of a record from the measurement monograph (Marom 2026g, Sections 5.3 and 8.2), which already pointed to the local arrow of record (Section 14.3) as "a reciprocal and not a completed cosmology". It uses the hierarchy of fine-grained, $C$-accessible and semantic structure and the statement of the Principle of Super-Balance from the black hole monograph (Marom 2026d, Sections 8.3 and 10.1). It uses the order independence of joint commitment statistics from the Bell monograph (Marom 2026a, Section 6.5). It supplies in return a quantitative measure of how fixed a record is, a partial order on records, and a precise statement of what Super-Balance would have to satisfy. The work continues the sequence and closes it in one limited sense, which Section 3 states.

---

## **2. Epistemic Status and Methodological Boundaries**

> **EPISTEMIC STATUS**
>
> 1. **Nature of the inquiry.** Foundational and architectural. The monograph places temporal asymmetry within a speculative ontological architecture and examines what the placement requires and what it costs.
> 2. **Predictive invariance.** The proposal does not modify quantum mechanics, statistical mechanics or general relativity. The unitary evolution of the Tier-2 state, the Born rule, the second law in its statistical form, the Landauer bound and the fluctuation theorems are retained without alteration.
> 3. **What is not claimed.** The monograph does not derive the thermodynamic arrow from the principles of Informational Monism. It does not replace the Past Hypothesis. It does not replace statistical mechanics, and it carries out no new semiclassical or cosmological calculation.
> 4. **Inherited input.** The orientation of the time axis is taken from a boundary condition of low entropy, or of low complexity, at one end. The monograph says where this input enters each argument.
> 5. **Super-Balance.** The Principle of Super-Balance is a postulate, marked [Ax] wherever it appears. It plays no role in the analysis of the local asymmetry of records and it makes no laboratory prediction.
> 6. **Method.** Structural analysis in the manner of the preceding studies, supplemented by short proofs and by numerical checks on toy models. The toy models are illustrations of general results, and they are not simulations of the cosmos.

Three labels, defined in the companion monographs, mark the status of the key statements.

| Label | Meaning |
| :--------------- | :------------------------------------------------------------------------------------- |
| **[P]** | Established physics or mathematics in the cited literature |
| **[I]** | Interpretation or conjecture proposed here, consistent with [P] but not derived from it |
| **[Ax]** | Postulate of Informational Monism or of the present proposal, adopted without derivation |

**The corpus's convention has five grades and a dagger, and this study uses three of them.** `[P]`, `[I]` and `[Ax]` are used as defined above and agree with the canon. **`[C]`**, which marks a claim reported from another author at that author's own strength, and **`[counter]`**, which marks a standing objection, cost or adverse result recorded where it bites, are **not used in this study**, nor is the dagger that marks a claim held on secondary authority. Two things follow and both should be read as facts about the register rather than about the argument. Claims that a later Blueprint would mark `[C]` appear here as `[P]` where the result is established in the cited literature and as `[I]` where this study draws the consequence; the citations are in place in either case, and a reader can see whose result is whose. And the adverse material is **gathered rather than distributed**: Section 11 states six costs, five conditions for revision and three missing bridges, and Section 12 states the guardrails, where a Blueprint written under the full convention would have entered each at the point where it bites. The difference is one of layout, and nothing in Sections 11 and 12 is softer for standing there.

The status of each asymmetry that the monograph discusses is collected in Table 1, and the reader who wishes to know at once what is borrowed, what is inferred and what is assumed will find it here. The remainder of the text justifies the entries.

| Asymmetry | What it distinguishes | Source of the asymmetry | Status | What is not asserted |
| :------------------- | :--------------------------- | :--------------------------------- | :-------- | :--------------------------------- |
| Thermodynamic | Entropy increasing toward one side of the time axis | A boundary condition at one end (Past Hypothesis) | [P], input | That it is derived or explained |
| Record (status) | A fixed past from an open future | Anchoring dissipation, H6, Definition 6.1 and Eq. (6.2) | [I] | That it yields a cosmology |
| Complexity (access) | Readable structure from structure conserved but unreadable | Growth of complexity from a low-complexity start | [P]/[I] | That it is independent of the boundary condition |
| Cosmic (non-saturation) | A cosmos that continues to evolve from one that has saturated | The Principle of Super-Balance | [Ax] | A prediction, a cycle, or a solution to the heat death |
| Psychological | Remembered from anticipated | Follows from the record asymmetry and the cost of reading | [I] | A solution of the problem of consciousness |

*Table 1. The ledger of arrows.*

The monograph is concerned with the foundations of the asymmetry, and it is therefore careful to say what it takes from the physics. That entropy increases toward the future in the macroscopic world is an observed regularity. That Landauer's bound and the fluctuation theorems hold for the systems to which they have been applied is established, and the experimental work is cited in the text. That quantum complexity grows linearly for a time that is exponential in the number of degrees of freedom, and then saturates, is a theorem for some models and a conjecture for generic dynamics (Brown and Susskind 2018; Haferkamp et al. 2022), and the text keeps the two apart. What is open is the reading of these facts, and the question of whether the family of asymmetries that they define can be placed within a single architecture without loss of clarity. The monograph does not claim that the placement is preferable to its rivals. It claims that it is coherent, that it can be stated with enough precision to expose its weak points, and that it follows from the commitments of the companion monographs together with a single further postulate, which it does not use except in Section 8.

---

## **3. Foreword and Placement within the Corpus**

Time is the natural fourth test of an architecture that has been tried at the horizon, at the pointer and at the Bell experiment, because each of those tests already presupposes a directed distinction between what is open and what is fixed. At the black hole the distinction takes the form of an irreversible loss of access: information thrown in is scrambled, remains conserved at Tier 2, and becomes unreadable to a bounded decoder. In the measurement of a system the same distinction takes the form of an actualization anchored in a dissipative process, after which the alternative that did not occur is no longer a candidate for the record. In the Bell experiment the distinction is present in the demand that two records, committed at an interval no signal can cross, belong to a single joint selection that has no internal order. In each case an asymmetry was used, and in none of the three was it examined for its own sake. The present monograph does so.

The four studies are summarised in Table 2, which extends the table of the preceding monograph by a row. The column on the right records what bounds the agent in each case, and the entry for the present study is the one that the argument develops: a finite budget of dissipation and a finite budget of complexity.

| Study | Question | What Tier 2 holds | What Tier 3 receives | What bounds the agent |
| :------------ | :-------------- | :---------------------- | :------------------------ | :------------------------ |
| **BH01**, black hole information | What remains *available*? | The unitary fine-grained state | A scrambled projection readable only at exponential cost | Computational resources $C$ |
| **QM01**, measurement | What becomes *actual*? | The unitary universal state, untouched (H1) | One record, anchored irreversibly (H2, H6) | Causal Conductivity $\kappa_\Psi$; the No-Dependence Principle |
| **BEL01**, Bell correlations | What remains of *separability*? | A single joint state (J1) | Spatially separated records under one joint law (J2) | Locality of the questions (J3); no-signalling |
| **TIME01**, temporal asymmetry | What is *fixed*, and what remains *open*? | A unitary state with no privileged direction | A growing set of anchored records, partially ordered | A finite dissipation budget; bounded complexity |

*Table 2. The four foundational studies of the series.*

The sequence is closed here in a limited sense, and the limitation should be stated plainly. The four studies exhaust the points at which the series has tested the distinction between a complete description at Tier 2 and the local records of embodied agents at Tier 3: the cosmological limit, the micro-foundational interface, the relational limit and the temporal limit. They do not exhaust the questions that the architecture raises, and a further limit, such as the quantization of gravity or the status of the cosmological constant, may be examined in later work. The closure is one of method, and it is not a claim that the framework has been completed. Each study leaves problems that the others do not solve, and the present one states its own in Section 11.

Four commitments of the series are used throughout, and a reader who rejects one of them will see which results are affected.

1. **A tiered informational ontology** (Meta-Background, Code Circuit, rendered bulk), in which the Tier-2 description is complete and evolves unitarily (Marom 2026e). [Ax]
2. **The record and its stabilization.** A record is a pointer alternative imprinted redundantly in an environment and anchored in an irreversible process, and an actualization is complete only when the anchoring dissipation satisfies the condition of the measurement monograph (postulate H6; Marom 2026g, Sections 5.3 and 8.2). [Ax]/[I]
3. **The distinction between the conserved and the accessible**, with the hierarchy of fine-grained, $C$-accessible and semantic structure (Marom 2026d, Sections 7 and 8.3). [I]
4. **The Principle of Super-Balance**, adopted as a postulate in the black hole monograph and recalled in the measurement monograph, where it "plays no active role" (Marom 2026d, Section 10.1; 2026g, Section 3). [Ax]

The monograph also stands in a relation to the author's earlier work on time, which treats the subject at a wider scope (Marom 2026b; 2026i). Section 10.6 states the relation and the limits of the present study.

---

## **Table of Contents**

1. Summary and Epistemic Demarcation — 1.1 Abstract · 1.2 Highlights · 1.3 Keywords · 1.4 Position in the Corpus
2. Epistemic Status and Methodological Boundaries
3. Foreword and Placement within the Corpus
4. Introduction: The Arrow of Time as a Problem of Records — 4.1 The Standard Package · 4.2 The Past Hypothesis · 4.3 Direction and Status · 4.4 Why a Multi-Tier Architecture Changes the Question · 4.5 Scope and Limits
5. Architectural Preliminaries — 5.1 The Tiers · 5.2 What Counts as a Record, and the Record Order · 5.3 Bounded Observers and Thermodynamic Stabilization · 5.4 Complexity-Resolved Accessibility · 5.5 Super-Balance Stated as a Postulate
6. Local Record Asymmetry — 6.1 Measurement as Irreversible Commitment · 6.2 The Orientation of Records · 6.3 Dissipation, the Landauer Cost and the Undoing Barrier · 6.4 Joint Records and the Bell Case · 6.5 What It Does and Does Not Explain · 6.6 Two Toy Models
7. From Local Records to Global Temporal Structure — 7.1 Accumulation of Committed Structure · 7.2 Scrambling and the Black-Hole Complement · 7.3 Two Temporal Operations · 7.4 Why Neither Operation Alone Yields a Cosmology
8. The Principle of Super-Balance — 8.1 The Saturation Problem · 8.2 An Anti-Saturation Postulate · 8.3 The Compatibility Problem and the Two Routes · 8.4 What Super-Balance Is Not · 8.5 Uncomplexity, Recurrence and Bounded Decoding · 8.6 Conditions under Which the Postulate Would Lose Its Motivation
9. Comparative Placement — 9.1 Boltzmann and Past Hypothesis Accounts · 9.2 Consistent Histories · 9.3 Everettian Branching · 9.4 Thermodynamics of Memory · 9.5 Relational and Block-Universe Views · 9.6 Maccone and the Janus Point · 9.7 Comparative Matrix
10. Implications for Agency, Memory and Cosmic Closure — 10.1 Agency · 10.2 Memory · 10.3 The Psychological Arrow · 10.4 Closure without Terminal Saturation · 10.5 The Uroboros Meta-Loop · 10.6 Relation to Earlier Temporal Work, and the Declared Joints with the Triptych
11. Costs, Empirical Status, Conditions for Revision and Open Problems — 11.1 Costs · 11.2 Empirical Status · 11.3 Conditions for Revision · 11.4 Missing Technical Bridges · 11.5 Limits of Contact with Observational Cosmology · 11.6 The Corpus Register
12. Limitations and Epistemic Guardrails
13. Conclusion: Temporal Structure without a Single Master Arrow
- Notification Note, closing
- Appendix A. Glossary and Notation
- Appendix B. Proofs and Derivations
- Appendix C. Numerical Verification
- References

---

## **4. Introduction: The Arrow of Time as a Problem of Records**

### **4.1 The Standard Package**

Few problems in the foundations of physics are as familiar, or as resistant to a single clean answer, as the arrow of time. The dynamical laws that govern closed quantum systems are invariant, in the appropriate sense, under the reversal of time. The macroscopic world is not. Glasses break and do not reassemble, gases mix and do not separate, and memory records what has occurred and does not record what is to come. The phenomena are usually sorted into a small number of arrows: the thermodynamic arrow, in which the entropy of an isolated macroscopic system increases; the cosmological arrow, in which the universe expands; the radiative arrow, in which fields are retarded and not advanced; and the psychological arrow, in which the past is remembered and the future is not. The standard view, with whose details Zeh (2007), Davies (1977), Sklar (1993) and Price (1996) provide a guide, holds that the thermodynamic arrow is the fundamental one, and that the others are consequences or correlates of it.

The standard derivation is statistical. Boltzmann's account assigns to a macrostate an entropy, the logarithm of the volume of the microstates that realize it, and observes that the macrostates of high entropy are overwhelmingly more numerous than those of low entropy. A system found in a macrostate of low entropy will, on any natural measure, almost certainly evolve toward macrostates of higher entropy. The account has a well-known symmetric twin. The same measure gives that the system was almost certainly in a state of higher entropy in the past as well, since the dynamics do not distinguish the two directions, and a world that came into being by a fluctuation from equilibrium would be one in which most of our records of the past were illusory (Boltzmann 1897; Feynman 1965). The standard response is to add a postulate.

### **4.2 The Past Hypothesis and Its Residual Difficulties**

The postulate is the Past Hypothesis: the universe began in a macrostate of extraordinarily low entropy (Albert 2000; Loewer 2007, 2012; Penrose 1979; Carroll and Chen 2004). The hypothesis is not a minor technical assumption. It is one of the deepest residual posits of statistical mechanics, and it is not a consequence of the dynamics. Together with the dynamical laws and a natural probability measure over the microstates compatible with the initial macrostate, it is held to ground the thermodynamic arrow, the reliability of records of the past, the asymmetry of causal influence and the epistemic asymmetry between memory and prediction. Loewer's Mentaculus makes the programme explicit.

Three difficulties remain, and they motivate the present study without refuting the standard account. The first is the status of the hypothesis. Earman (2006) argued that it is not even false: the entropy of the early universe is not well defined for a state in which the gravitational degrees of freedom are not thermalized, and the hypothesis may not be stated in the form required. The second is the dependence of the entropy on a coarse-graining, which the dynamics do not select. The Gibbs entropy of an isolated system in a pure state is constant, and the entropy that increases is that of a description that has been chosen (Uffink 2007; Goldstein et al. 2020). The third is a concern about the explanatory work that is assigned to the cosmological gradient. The asymmetry of records is sometimes presented as a mere corollary, and it is therefore not given a standing of its own, although it is by records that the arrow is known and by records that agents act.

### **4.3 Direction and Status**

The monograph proposes that the discussion of the arrow of time contains two questions that the standard package treats as one, and that separating them clarifies what each approach can claim.

> **The question of Direction.** Why does a quantity such as entropy, or complexity, increase toward one side of the time axis rather than the other?
>
> **The question of Status.** What is it for a part of the history of the world to be *fixed* while the remainder is *open*, and what physical condition makes an event a member of the first class?

The standard package answers the first with the Past Hypothesis. The second is usually taken to follow, since a fixed past is what a low-entropy start and the resulting gradient of records provide. The identification is too quick, and the reason is that the second question is not about the orientation of the axis. It would arise on any orientation, and it concerns the difference between a record that can be undone by an accessible process and a record that cannot. A reversible measurement, in the sense of Bennett (1973, 1982), establishes a correlation between a system and an apparatus that can be removed by running the apparatus backward, and the correlation is not a record in the sense of the present series, although it satisfies every definition of a record that does not mention the environment. The distinction between that correlation and a record anchored in a thermodynamic process is not a distinction in direction. It is a distinction in status.

The thesis of this monograph is that the architecture of Informational Monism contributes primarily to the second question. It inherits an answer to the first from a boundary condition, and it has no independent mechanism for explaining the condition. It reads the second question as a question about the anchoring of records at the interface between the unitary Tier-2 description and the rendered Tier-3 history, and it supplies a quantitative answer in terms of the dissipation that the anchoring requires (Section 6). It then asks how the local status asymmetry relates to the two large-scale structures that the series has already introduced, namely the withdrawal of accessibility by scrambling and the postulate of non-saturation (Sections 7 and 8).

The separation also protects the argument against a charge to which any account of records is exposed, which is circularity. If the asymmetry of records were offered as the ground of the arrow, the reply would be that records are asymmetric because the entropy was low in the past (Reichenbach 1956; Price 1996). The monograph accepts the reply for the orientation of records and denies that it touches their status. Section 6.2 gives the result that makes the point exact: without a boundary condition the dynamics generate records that are symmetric about a fluctuation minimum, and the orientation of the arrow in our world is therefore not a product of anchoring. What anchoring determines is how well fixed a record is once it exists, and this is the quantity to which the Landauer bound and the fluctuation theorems attach.

### **4.4 Why a Multi-Tier Architecture Changes the Question**

A framework that has only one level of description faces the problem of time in its sharpest form. The fundamental dynamics are reversible, the asymmetry is therefore an additional fact, and it has to be attached either to the state (the Past Hypothesis) or to the description (the coarse-graining). A framework that distinguishes a complete description from what embodied agents can hold as fact has a further resource, because it can say that the two levels are not symmetric with respect to time in the same way. Tier 2 is unitary and carries no privileged direction (H1). Tier 3 is the rendered history, and it consists of records, each of which was anchored in an irreversible process. The set of anchored records is, by its construction, something that accumulates. The question that the monograph asks is therefore whether the distinction between the two tiers is sufficient to organize the several asymmetries into a structure, even though it cannot generate any one of them.

The black hole monograph supplied the first element of the structure by showing that the identification of "conserved" with "accessible" is not forced. Information that remains intact in the complete description may be unreadable to every bounded observer. The measurement monograph supplied the second by showing that the transition from potentiality to record requires an irreversible imprint. The Bell monograph showed that the record structure can be extended to several interfaces without a global ordering. The temporal asymmetry that each of them presupposed is now put together from these elements, and the exercise tests the architecture in a new way: it must show that the elements are consistent with one another and that they do not contradict the physics from which they are drawn.

### **4.5 Scope and Limits**

The monograph does not attempt to replace the Past Hypothesis with a deeper derivation of the low entropy of the early universe. It does not claim that laboratory irreversibility yields cosmology, and Section 7 argues that it does not. It does not claim to explain the psychological arrow, but only to locate it. Its thesis is structural and limited. Temporal asymmetry is understood as a family of related operations within a multi-tiered informational world: the local fixation of records, the complexity-resolved withdrawal of accessibility and a cosmic postulate that the architecture does not run down into terminal saturation. The first concerns what becomes actual and stays so. The second concerns what remains readable. The third concerns whether the universe, as the framework describes it, is permitted to exhaust the conditions of further becoming.

The aim is therefore not to produce one master arrow from which every other arrow is deduced. It is to show that the distinction already used for accessibility, actualization and joint commitment organizes the problem of time with greater internal clarity, and to state the costs and vulnerabilities of that organization as carefully as its advantages. Whether the organization is ultimately preferable to existing accounts remains open.

---

## **5. Architectural Preliminaries**

### **5.1 The Tiers and the Complete Boundary Description**

The architecture is stated in the companion monographs, and only what the present argument uses is recalled. The Meta-Background (Tier 1) is the unmanifest ground of invariants and potentiality. The Code Circuit (Tier 2) is the boundary layer, and its state is the complete description of the cosmos; it evolves unitarily and is never modified by any actualization (postulate H1; Marom 2026g, Section 7.2). The rendered bulk (Tier 3, $World^+$) is the emergent domain that embodied observers experience as spatiotemporal nature, and it is the locus of records and of spatial separation. The Tier-2 state carries the tensor-product structure that the Bell monograph used (J1) and it carries no Tier-3 metric (Marom 2026a, Section 11.1). A Holographic Monad, situated at the boundary, contributes the question that is asked at an interface, and its Biological Avatar is the bounded instrument through which the answer is committed (Marom 2026g, Section 7.4).

Two features of this architecture matter for time. The first is that Tier 2 is unitary, and a unitary evolution is reversible: there is a unitary that undoes it, and nothing in the evolution picks out an orientation. The second is that the architecture makes no use of a global time at Tier 2. Time as the series uses it belongs to Tier 3, as the ordering of a history of records, and the monograph takes the ordering to be partial (Section 5.2).

### **5.2 What Counts as a Record, and the Record Order**

The definition of the measurement monograph is retained without change.

> **Definition 5.1 (Record).** A *record* is a pointer-basis alternative that has been imprinted redundantly in an environment and anchored in an irreversible physical process, so that it can be read by independent observers and cannot be undone without reversing the dissipation that fixed it (Marom 2026g, Section 5.3).

The definition is not specific to the present framework. It collects what the literature on decoherence and quantum Darwinism has established (Zurek 2003, 2009), and what the series adds to it is the requirement of anchoring. Two consequences are needed. A correlation between a system and an apparatus that has not been imprinted in an uncontrolled environment is not a record in this sense, because the controlling agent can remove it by running the apparatus backward. And a record has a content, the alternative that was fixed, and a size $N_{\text{rec}}$, the number of bits that it fixes.

The relation between records is needed for a statement of what is fixed relative to what. Let $\mathcal{R}$ be the set of anchored records of a history. Say that $R_b$ is a *record of* $R_a$ when the pointer of $R_b$ carries information about the content of $R_a$ in excess of what is common to both through a third record, and when the anchoring of $R_b$ took place in a process that included the imprint of that correlation. The relation is then oriented by the cumulative entropy production $\Sigma_{\text{cum}}(R)$ of the anchoring processes that lead to $R$, counted in units of $k_B$ along the chain of records that leads to it.

> **Definition 5.2 (Record order).** For $R_a,R_b\in\mathcal{R}$ write $R_a\prec R_b$ if there is a finite chain $R_a=R^{(0)},R^{(1)},\dots,R^{(m)}=R_b$ in which each $R^{(i+1)}$ is a record of $R^{(i)}$ and $\Sigma_{\text{cum}}(R^{(i+1)})>\Sigma_{\text{cum}}(R^{(i)})$. Two records are *incomparable* if neither $R_a\prec R_b$ nor $R_b\prec R_a$. The *record-past* of $R$ is the set $\downarrow R=\{R'\in\mathcal{R}:R'\prec R\}$.

**Proposition 5.1.** [P, given the definition] The relation $\prec$ is a strict partial order: it is irreflexive, transitive and antisymmetric.

*Proof.* Transitivity holds because chains concatenate. Along any chain $\Sigma_{\text{cum}}$ is strictly increasing, so no record can precede itself, which gives irreflexivity, and $R_a\prec R_b\prec R_a$ would give $\Sigma_{\text{cum}}(R_a)<\Sigma_{\text{cum}}(R_a)$, which gives antisymmetry. $\square$

The proposition is trivial, and the content of the definition is elsewhere. It makes explicit two things that the discussion of records usually leaves tacit. The first is that the orientation of the order is supplied by the monotone quantity $\Sigma_{\text{cum}}$, and that monotonicity of that quantity along a chain is the form in which the Direction input of Section 4.3 enters. The order is therefore *not* a derivation of the arrow, and it is oriented only to the extent that the second law supplies an orientation. The second is that the order is partial. Two records formed at spacelike separation need not be related by any chain, and in the Bell case they are not (Section 6.4). The fixed past of a record is then the set $\downarrow R$ and not the part of a spacetime slice that lies to one side of a hypersurface. The definition thus provides a first step toward the covariant multi-record structure that Section 11.4 lists among the missing bridges, and it is a first step only.

### **5.3 Bounded Observers and Thermodynamic Stabilization**

The measurement monograph attached the condition of irreversibility to the formation of a record in the following way. Landauer's principle concerns the erasure of information, and the heat that it requires is not a toll collected when a record is created, since Bennett (1982) showed that a measurement can in principle be carried out reversibly. What stabilization requires is that the record be anchored by a dissipation at least as great as the cost of erasing it. Let $N_{\text{rec}}$ be the number of bits that the record fixes, and let $\Sigma_{\text{diss}}=Q_{\text{diss}}/T$ be the entropy released into the environment by the process that anchors it. The condition of postulate H6, in the form stated in the measurement monograph, is

$$\frac{Q_{\text{diss}}}{T}\;\ge\;k_B\ln 2\cdot N_{\text{rec}} \tag{5.1}$$

[I] (Marom 2026g, Eq. 8.2). The inequality is not a derivation of the necessity of dissipation. It is a quantitative reading of the requirement that a record be historically fixed to the extent that undoing it would require reversing a dissipation, and it is the starting point of Section 6.3. The observer enters in two ways. The Monad's interface has a finite bandwidth, governed by the Causal Conductivity $\kappa_\Psi$, which limits the rate and fidelity of commitment and nothing else (H5). And the observer is bounded in computation, so that what can be read of a record is limited by the resources $C$ that a decoder can bring to it, which is the subject of the next subsection.

### **5.4 Complexity-Resolved Accessibility Revisited**

The black hole monograph distinguished two notions of mutual information. For two systems $X$ and $Y$ and a resource bound $C$ it defined

$$I_C(X{:}Y)\;=\;\max_{\mathcal{M}_X,\mathcal{M}_Y\in\mathcal{C}_{\le C}}\; I\big(\mathcal{M}_X(X){:}\mathcal{M}_Y(Y)\big), \tag{5.2}$$

the largest mutual information between the outcomes of measurements that can be implemented by circuits of size at most $C$, so that $I_C\le I$ and the gap between them may be enormous (Marom 2026d, Eq. 7.1). It fixed a hierarchy of three levels. The *fine-grained state* is conserved exactly by unitary evolution [P]. The *$C$-accessible structure* is what a bounded decoder can read, and it is not conserved [I]. The *semantic structure* is the low-complexity, redundantly encoded structure within the second level that an agent has built and can read [Ax]. The hierarchy is retained here, and Section 7 gives it a dynamical reading.

The thermodynamic content of the second level is supplied by the second law of quantum complexity of Brown and Susskind (2018). For a closed system with a finite Hilbert space of dimension $D=e^{S}$, the complexity $C(t)$ of the state grows, for generic dynamics, at an approximately constant rate $r$ for a time of order $e^{S}$, until it saturates near its maximum $C_{\max}\sim e^{S}$. After saturation it fluctuates about the maximum, and on doubly exponential timescales it exhibits recurrences:

$$C(t)\simeq r\,t\quad (t\lesssim t_{\text{sat}}\sim C_{\max}/r),\qquad C(t)\approx C_{\max}\quad (t_{\text{sat}}\lesssim t\ll t_{\text{rec}}),\qquad t_{\text{rec}}\sim e^{e^{S}}. \tag{5.3}$$

The difference between the maximal complexity and the present one is the *uncomplexity*, $U(t)=C_{\max}-C(t)$, which behaves as a resource that evolving systems consume (Brown and Susskind 2018). Linear growth is a theorem for some models of random circuits (Haferkamp et al. 2022) and a conjecture for generic Hamiltonians. Saturation, in contrast, is a counting fact: a finite Hilbert space has finitely many states, and a state cannot be more complex than the largest value that the counting allows. The distinction between the theorem, the conjecture and the counting fact is respected in what follows. The critical discussion of a recent proposal concerning the second law of quantum complexity belongs to the preceding preprint of the series (Marom 2026c).

### **5.5 Super-Balance Stated as a Postulate**

The Principle of Super-Balance was stated in the black hole monograph as follows.

> **Principle of Super-Balance.** [Ax] The cosmos as a whole does not saturate. A non-vanishing gradient is perpetually maintained between the manifest ledger of $World^+$ and the latent reservoir of *Aequilibrium* ($World^-$):
>
> $$\Delta=\big|\,\mathfrak{m}(World^+)-\mathfrak{m}(\text{Aequilibrium})\,\big|\neq 0, \tag{5.4}$$
>
> where $\mathfrak{m}$ is a measure that is not specified (Marom 2026d, Eq. 10.1).

It is a postulate and not a theorem, and the present monograph keeps it as one. It is not derived from any of the preceding results, it has no role in the analysis of the local asymmetry of records, and the measurement monograph accordingly recalled it only because the local arrow of record was placed against it. Section 8 states what it requires of any completion of the architecture. The reader who rejects the postulate loses Section 8 and parts of Sections 7.4 and 10.4, and nothing else.

---

## **6. Local Record Asymmetry**

### **6.1 Measurement as Irreversible Commitment**

At an actualization event the record sector is updated by the Lüders form of the reduction postulate. With probability $p_k=\mathrm{Tr}(\hat\Pi_k\rho^{\text{diag}})$ the state of the record sector becomes $\rho_k=\hat\Pi_k\rho^{\text{diag}}\hat\Pi_k/p_k$ (Marom 2026g, Eq. 7.1), and the ensemble average of the post-update states equals the pre-update state (Eq. 7.2 of that work). Two features of this rule bear on time. The first is that the update, taken as an ensemble, leaves every expectation value unchanged and so introduces no net entropy change in the record sector. The asymmetry is in the individual run, where one alternative becomes actual and the others do not. The second is that the update does not by itself make the alternative fixed. A selection with no irreversible imprint is a fluctuation and not a measurement (H6), and the status of the record is conferred by the anchoring.

It is the anchoring that carries the asymmetry in the sense of status. Before it, the alternative is one of a menu in the decohered state; after it, the alternative is a member of the history, imprinted redundantly in an environment and bearing a cost to undo. The monograph treats the difference as a difference of kind between two classes of events at Tier 3, those that have been anchored and those that have not, and it uses the word *commitment* for the passage from the second to the first.

### **6.2 The Orientation of Records: What Points to the Past**

A record points to the past in the sense that its content is correlated with an earlier event. The question is what makes the correlation point to the past and not to the future. The question has a well-known answer in terms of the boundary condition, and the answer can be given a sharp form, which shows what the architecture does not contribute.

**Proposition 6.1.** [P] Let $(X_t)_{t\in\mathbb{Z}}$ be a stationary Markov chain that is reversible with respect to its stationary law $\pi$, that is, $\pi(x)P(x,y)=\pi(y)P(y,x)$. Let $f$ be a real function of the state, let $K$ be a positive integer, and let $\tau$ be the time within a window $[t_0-K,t_0+K]$ at which $f(X_t)$ attains its minimum, with ties broken by a rule that does not refer to the direction of time. Then for every $k\le K$ the law of $f(X_{\tau-k})$ equals the law of $f(X_{\tau+k})$ (where both are defined).

*Proof.* Reversibility and stationarity give that $(X_{-t})_t$ has the same law as $(X_t)_t$. The event that the minimum of the window is attained at $t_0+j$ is mapped by time reversal to the event that it is attained at $t_0-j$, and the tie-breaking rule is symmetric by assumption. The conditional laws of the profile on the two sides of the minimum are therefore interchanged by the reversal. $\square$

The proposition says that a dynamics without a boundary condition makes no distinction between the two sides of a fluctuation. In the language of records, an observer who finds a low-entropy configuration in such a world will find that the surrounding configurations are of higher entropy on both sides of it, and that the records in the vicinity of the minimum are as likely to be correlated with the earlier side as with the later (Boltzmann 1897). The arrow that the observer would perceive points away from the minimum on both sides.

The proposition was checked on the Ehrenfest urn (Ehrenfest and Ehrenfest 1907). In a stationary urn of $N=20$ balls, the profile of the Boltzmann entropy around the deepest point of $29{,}938$ deep fluctuations was symmetric within sampling and lattice effects: at $k=10$ the mean entropy was $11.335$ nats before the minimum and $11.321$ after, and at $k=20$ it was $11.603$ and $11.598$ (Appendix C). The same chain started in the macrostate with all balls in one urn, which plays the role of a Past Hypothesis, showed the asymmetric behaviour that the standard account describes: the mean entropy of $N=100$ balls rose to $89\%$ of its maximum in $50$ steps and to $98\%$ in $100$, and then fluctuated about the maximum with no net drift (the mean change per step was $+0.655$ nats for $t<100$ and $-0.0004$ for $t>400$). The dynamics were the same in both runs, and the difference between them is the boundary condition.

The consequence for the claim of the monograph is direct. The orientation of the arrow, and with it the orientation of the record order of Definition 5.2, is inherited from a boundary condition. A record in our world points to the past because the world's entropy was low in the past, and the architecture does not add to that explanation. This is the content of the statement, made in Section 4.3, that the monograph accepts the standard reply about orientation. It is also why the monograph does not describe the asymmetry of records as the ground of the arrow.

### **6.3 Dissipation, the Landauer Cost and the Undoing Barrier**

What the architecture does supply is a measure of the status of a record once the orientation is given. The measure rests on three results of the thermodynamics of information that are established physics.

The first is Landauer's principle: the erasure of one bit of memory in an environment at temperature $T$ requires the dissipation of at least $k_BT\ln 2$ of heat (Landauer 1961), and the principle has been tested experimentally in colloidal and feedback-trap systems (Bérut et al. 2012; Jun et al. 2014). The series' earlier treatment of Landauer's erasure bound is in Marom (2026h). The second is Bennett's observation that a measurement can in principle be carried out reversibly, so that the cost appears at the resetting of the memory and not at its creation (Bennett 1973, 1982; Sagawa and Ueda 2009). The third is the family of fluctuation theorems of stochastic thermodynamics (Jarzynski 1997; Crooks 1999; Seifert 2012). For a system that is prepared in an initial state and driven by a protocol, the total entropy production $\Sigma$ of a trajectory, in units of $k_B$, satisfies the integral fluctuation theorem

$$\big\langle e^{-\Sigma}\big\rangle=1. \tag{6.0}$$

From Eq. (6.0) a bound on the probability of spontaneous undoing follows by an elementary argument, which Appendix B gives in full.

**Proposition 6.2 (Undoing bound).** [P] If a process satisfies Eq. (6.0), then for every $\sigma\ge0$

$$P(\Sigma\le-\sigma)\le e^{-\sigma}. \tag{6.1}$$

*Proof.* The event $\{\Sigma\le-\sigma\}$ is the event $\{e^{-\Sigma}\ge e^{\sigma}\}$. Since $e^{-\Sigma}\ge0$, Markov's inequality gives $P(e^{-\Sigma}\ge e^{\sigma})\le e^{-\sigma}\langle e^{-\Sigma}\rangle=e^{-\sigma}$. $\square$

The proposition is a statement about the probability that a process produces an entropy *reduction* of a stated size. A record whose anchoring produced the entropy $\Sigma_{\text{diss}}$ is undone, in the sense of the measurement monograph, when a subsequent process of comparable scope returns that entropy to the system, that is, when it produces $\Sigma\le-\Sigma_{\text{diss}}$. Combining Eqs. (5.1) and (6.1) one obtains the quantitative form of the status of a record.

> **Definition 6.1 (Fixity).** The *fixity* of an anchored record $R$ is
>
> $$\Phi(R)\;=\;\frac{\Sigma_{\text{diss}}(R)}{\ln 2}\;=\;\frac{Q_{\text{diss}}(R)}{k_BT\ln2}\ \ge\ N_{\text{rec}}(R), \tag{6.2}$$
>
> the anchoring dissipation expressed in units of the Landauer cost of one bit. The inequality is the stabilization condition (5.1).

**Corollary 6.1.** [I] The probability that the anchoring dissipation of a record $R$ is spontaneously refunded is at most $2^{-\Phi(R)}\le 2^{-N_{\text{rec}}(R)}$.

The estimate is small for any record of practical interest. At $\Phi=100$ bits the bound is $10^{-30}$, at $\Phi=1000$ it is $10^{-301}$, and for a record of $10^6$ bits at $300\ \text{K}$, whose anchoring must dissipate at least $2.9\times10^{-15}\ \text{J}$, it is $10^{-301030}$. A union bound over attempts gives a characteristic fixity time: if refunds are attempted at a microscopic rate $\nu$, the expected number of spontaneous undoings in a time $T$ is at most $\nu T\,2^{-\Phi}$, and a record of fixity $\Phi$ is expected to survive for a time of order $2^{\Phi}/\nu$. The fixity of a record is therefore a graded property with a physical scale, and the Corollary says how the status of "fixed past" is related to the size of the record and to the dissipation that anchors it.

The proposition was checked on a driven bit. A particle in a double-well potential $V(x,t)=B(t)(x^2-1)^2+f(t)x$ at $k_BT=1$ was prepared in equilibrium with a barrier of $8\,k_BT$ and driven through the standard protocol of lowering the barrier, tilting the potential, restoring the barrier and removing the tilt, which erases a bit (Appendix C). The mean work exceeded the Landauer value in every run and approached it as the protocol was slowed: $\langle W\rangle-\ln2$ was $1.60$, $0.92$, $0.48$ and $0.24$ for protocol durations of $10$, $20$, $40$ and $80$ time units, and the Landauer-type bound $\langle W\rangle\ge H_{\text{initial}}-H_{\text{final}}$ computed from the measured final occupancy was satisfied in each case. Since the initial and final potentials coincide, $\Delta F=0$ and the work equals the heat dissipated. In $200{,}000$ trajectories at duration $20$ the fraction with $W<0$, that is, with an apparent free return of work, was $15.6\%$, which shows that individual trajectories do undo. But the deep tail was suppressed within the bound: $P(W\le-1)=1.6\times10^{-2}$ against $e^{-1}=0.37$, and $P(W\le-3)=7.9\times10^{-4}$ against $e^{-3}=0.050$. The Jarzynski average was $\langle e^{-W}\rangle=1.031\pm0.081$ (bootstrap), consistent with unity. The check illustrates the proposition for a single bit. It does not test it at macroscopic $\Phi$, where the bound is not accessible to any experiment, and the monograph claims no more than the elementary argument supports.

Two remarks qualify the result. The first concerns the energetic currency in which fixity has been measured. A record can also be protected by computational cost. The undoing of a redundantly imprinted record requires control over the degrees of freedom of the environment that carry the redundant copies, and the reversal of a scrambling evolution is, for a bounded decoder, a task whose cost grows exponentially with the entropy (Hayden and Preskill 2007; Harlow and Hayden 2013; Marom 2026d, Section 7.2). The fixity of a record has accordingly two currencies, the thermodynamic one of Eq. (6.2) and a computational one, namely the complexity of the circuit that would reverse the anchoring. The Hahn spin echo is no counterexample: it reverses a dephasing in an environment small enough and controllable enough that no redundant copy has been formed, and what it restores is not a record in the sense of Definition 5.1 [I].

The second remark concerns the orientation of the theorem. Eq. (6.0) holds for an ensemble prepared in the initial state of the forward process, and the quantity $\Sigma$ is defined relative to that preparation. The labels "forward" and "backward" are therefore supplied by the same boundary condition that fixed the orientation in Section 6.2. The proposition shows that, given the orientation, the status of a record is bounded by the dissipation that anchors it. It does not show that the orientation is a consequence of anchoring.

### **6.4 Joint Records and the Bell Case: Correlated Asymmetries without Signalling**

The Bell monograph extended the single-interface hypothesis to several interfaces by three postulates: a single joint Tier-2 state (J1), a joint commitment law $P(a\mid x)=\mathrm{Tr}[(\hat\Pi^{x_1}_{a_1}\otimes\cdots\otimes\hat\Pi^{x_n}_{a_n})\rho]$ under which the selection has no internal temporal order (J2), and local questions (J3). It proved that the joint statistics do not depend on any order of the commitments (Proposition 6.3 of that work). The result bears on the present study in three ways.

First, the anchoring is local. Each laboratory dissipates into its own environment, and the stabilization condition (5.1) applies to each record separately, so that the fixity of a joint record is the sum of the fixities of its constituents. No dissipation is shared, and nothing in the joint law controls the entropy production at one site by the choice made at another. The joint law constrains the correlation of the contents, and it leaves the thermodynamics of the anchoring where it was.

Second, the two records of a Bell pair are incomparable in the sense of Definition 5.2. Neither lies in the record-past of the other, since neither is a record of the other and any chain that connects them would pass through the source, and the two are therefore not ordered. The absence of an internal order in J2 appears in the present study as incomparability, and the statistics that are independent of the order of commitments are the statistics of a family of records on which no order is defined. The fixed past of either record is its own set $\downarrow R$, which contains the common preparation, and it does not depend on a foliation.

Third, the orientation of the two records is correlated without any signalling. Both point to the source, because both were anchored after the preparation in the sense of the cumulative entropy production, and the correlation of the orientations is the correlation of two records that have a common record-past. The correlation of their contents is the non-factorizable joint law, and it is of a different kind. The case shows that a status asymmetry defined by records does not require a preferred slicing, and it is the case in which a definition in terms of a global "now" would have failed.

### **6.5 What Local Record Asymmetry Does and Does Not Explain**

The result of the section may be put in four statements, so that its scope is not mistaken. It explains why a record, once anchored, is fixed in a sense that has a measure, that the measure is the anchoring dissipation in units of the Landauer cost, and that the probability of a spontaneous undoing is exponentially small in that measure. It explains why the structure of the record-past is a partial order, and why the Bell case does not need a foliation. It explains, given the orientation of the arrow, why records carry information about the earlier side and why there is no record of the future: a record of an event requires an anchoring that has already taken place, and the future events have not yet been anchored. It does not explain the orientation. It does not explain the low entropy of the early universe, and it does not claim to derive the thermodynamic arrow from the properties of records. It does not explain why a record is *experienced* as past, a matter that Section 10.3 addresses in a limited way. And it yields no cosmology, because the number of records that can be anchored is bounded by the dissipation that the universe can supply, as Section 7.4 shows.

### **6.6 Two Toy Models**

The two toy models used in Sections 6.2 and 6.3 are summarised here, and Appendix C gives their definitions and results. The Ehrenfest urn is a reversible Markov chain with a known stationary law, a known recurrence time and a transparent entropy. It illustrates, with exact results, that the dynamics alone yield no arrow (Proposition 6.1), that a low-entropy start yields one, and that the recurrence time of a macrostate is the inverse of its stationary weight: the mean return time to the state with all balls in one urn was computed by solving the first-passage equations and found to equal $2^{N}$ for $N=6,8,10$, as Kac's lemma requires (Kac 1947). The driven double well illustrates Landauer's bound, the integral fluctuation theorem and the undoing bound for a single bit. Both are illustrations. The urn has no gravity and no quantum mechanics, and the double well is a classical overdamped system, and neither bears on the relation of the entropic arrow to cosmology.

---

## **7. From Local Records to Global Temporal Structure**

### **7.1 Accumulation of Committed Structure**

The set $\mathcal{R}(t)$ of records anchored by a given stage of the history has a structure that follows from Definition 5.2 and that deserves to be stated. It is closed downward: if $R\in\mathcal{R}(t)$ and $R'\prec R$, then $R'\in\mathcal{R}(t)$, since $R'$ is the head of a chain that leads to $R$ and every member of such a chain has been anchored. It does not decrease, as long as the anchored records are not undone, and Corollary 6.1 says that for records of appreciable fixity they are not. The fixed past is therefore a growing, downward-closed subset of a partially ordered set, and "becoming", in the sense that the series uses the word, is the extension of that subset by new anchorings.

The growth is paid for, and the payment bounds it. Let $N_{\text{tot}}$ be the total number of bits fixed by the records of a history, and let $\Sigma_{\text{tot}}$ be the total entropy produced in the processes that anchored them. If the anchoring dissipations of distinct records are disjoint parts of the total, Eq. (5.1) summed over the records gives

$$N_{\text{tot}}\;\le\;\frac{\Sigma_{\text{tot}}}{k_B\ln2}\;\le\;\frac{S_{\max}-S_{0}}{k_B\ln 2}, \tag{7.1}$$

[I] where $S_0$ is the entropy at the beginning of the history and $S_{\max}$ is the largest entropy that the system can attain. For a cosmos whose causal patch has the entropy of the de Sitter horizon, $S_{dS}/k_B=3\pi/(\Lambda\ell_P^2)$ (Gibbons and Hawking 1977), the observed value of the cosmological constant gives $S_{dS}/k_B\approx3\times10^{122}$ and therefore $N_{\text{tot}}\lesssim5\times10^{122}$ bits (Appendix C). The figure is enormous and it is finite. The fixity of the past is a resource that the universe spends from a fixed endowment, and the bound rests on the assumptions that the cosmological patch is a finite system and that Eq. (5.1) holds for every record, both of which are premises of the argument and not results.

### **7.2 Scrambling, Unreadability and the Black-Hole Complement**

The anchoring of records is one of two processes that the series has described. The other is the withdrawal of access, which the black hole monograph analysed at the horizon. Scrambling spreads the information about an early configuration over many degrees of freedom, so that the fine-grained information remains in the unitary description and the resource-bounded mutual information $I_C$ between the early configuration and any accessible subsystem falls to a negligible value (Marom 2026d, Section 7.1, Conjecture C1). Reading it back requires a decoder whose cost grows exponentially with the entropy, under the complexity-theoretic assumption of Harlow and Hayden (2013). The black hole is conjectured to be the fastest scrambler in the universe, generating complexity at the maximal rate allowed by the Lloyd bound, $dC/dt\sim2M/\pi\hbar$ (Lloyd 2000; Brown et al. 2016), and it is for that reason the fastest consumer of uncomplexity.

The two processes act on different levels of the hierarchy of Section 5.4. Table 3 sets out how.

| Level | What is conserved or built | Operation | Direction | Status |
| :---------------- | :----------------------- | :----------------------- | :------------------------- | :------ |
| Fine-grained state | Conserved exactly | None (unitary, H1) | None | [P] |
| $C$-accessible structure | Eroded for early micro-information | Withdrawal by scrambling | From low to high complexity; needs a simple start | [P]/[I] |
| Anchored (semantic) structure | Built and kept | Fixation by anchoring | From low to high entropy; needs a free-energy gradient | [I] |

*Table 3. The three levels of structure and the two temporal operations.*

The relation between the second and third rows is the point of the table. A record is the structure that survives scrambling. It does so because it is redundantly imprinted: the pointer alternative is copied into many fragments of the environment, so that a bounded decoder can recover it from a small fraction of them, at a cost far below that of recovering the micro-history that produced it (Zurek 2009). Fixation therefore *builds* low-complexity, readable structure, and withdrawal *removes* access to the high-complexity micro-structure from which it arose. The semantic level of the black hole monograph (Marom 2026d, Section 8.3) is thereby given a dynamical reading: it is the level populated by anchored records, and what a bounded observer can know of the past is what has been anchored and redundantly imprinted.

### **7.3 Two Temporal Operations in One Architecture**

Call the first operation *fixation*, $\mathsf{F}$, the extension of the set of anchored records by an anchoring that dissipates at least the amount required by Eq. (5.1). Call the second *withdrawal*, $\mathsf{W}$, the loss of resource-bounded access to the micro-information about an earlier stage, as measured by the decline of $I_C$ with $C$ held polynomial. The two are conceptually independent. An isolated system in a pure state, evolving under a chaotic Hamiltonian, undergoes $\mathsf{W}$: its complexity grows and the early configuration becomes unreadable by any bounded decoder. It undergoes no $\mathsf{F}$, because its fine-grained entropy is constant, nothing is dissipated into an environment, and nothing is anchored. The converse is a matter of degree and not of kind, because dissipation into a many-body environment entangles the environment with the system, and the entanglement is itself a scrambling.

> **Statement 7.1.** [I] In any physical process that anchors a record, fixation entails withdrawal for the microscopic history of the anchoring: the record retains a coarse content and the access to the process that produced it is lost to every decoder of bounded complexity. The converse does not hold.

The statement is the architecture's form of an observation that is familiar in the thermodynamics of memory: a record is useful because it is robust, and it is robust because the details of its formation have been discarded. It is also the reason why the reversal of an anchored measurement is, for a bounded agent, both thermodynamically and computationally expensive (Section 6.3). The two currencies of fixity, the energetic and the computational, are two aspects of the same coupling.

The operations differ in the condition under which each has a direction. Fixation proceeds in the direction of increasing entropy and requires a source of free energy, which is to say the low-entropy boundary condition of the standard package. Withdrawal, as the theory of complexity growth describes it, proceeds in the direction of increasing complexity and requires a simple start. It is natural to ask whether these are two requirements or one. The next subsection argues that they are two, and that this has consequences for what can be claimed.

### **7.4 Why Neither Operation Alone Yields a Cosmology**

*The complexity arrow is not independent of the boundary condition.* The growth of quantum complexity offers a formulation of the direction of time that does not depend on a coarse-graining, since the complexity of a pure state is defined without a partition into macroscopic variables, and it increases even when the fine-grained entropy is constant. That is a real advantage over the entropic formulation of Section 4.2, and the monograph records it. It has to be set against a corresponding requirement. For a state drawn at random from the Hilbert space the complexity is already close to its maximum, and no growth is to be expected from it; the second law of complexity is a statement about states of low complexity, such as product states or states prepared by short circuits (Brown and Susskind 2018). The complexity arrow therefore needs a *Past Complexity Hypothesis*: the initial state of the relevant system was of low complexity.

The Past Hypothesis and the Past Complexity Hypothesis are related and they are not the same. A typical microstate within a low-entropy macrostate has high complexity: the gas confined to the left half of a box, in a state drawn at random from the microstates compatible with that description, will increase its entropy as the gas spreads, and its complexity will not grow, because it is already near the maximum. The thermodynamic arrow is generated by the condition on the macrostate, and the complexity arrow requires, in addition, that the microstate be atypical within it. Conversely, a simple initial state, such as a product state, is of low entropy under the usual coarse-grainings, so that the Past Complexity Hypothesis would, for those coarse-grainings, imply the Past Hypothesis [I]. The complexity-resolved formulation is therefore the stronger of the two initial conditions, and it does not remove the need for an initial condition. This is the form in which the monograph states that the complexity arrow shares the boundary-condition dependence of the entropic one (Table 1).

*Both budgets are finite.* Fixation is bounded by Eq. (7.1), and withdrawal is bounded by the saturation of Eq. (5.3). In a closed system with a finite Tier-2 Hilbert space both conditions are exhausted, the first when the free energy is spent and the second when the complexity saturates at a time of order $e^{S}$. After that the unitary evolution fluctuates about a stationary regime, and on the Poincaré recurrence time, of order $e^{e^{S}}$ (Poincaré 1890; Kac 1947), it returns arbitrarily close to its initial state. The exactness of this statement for a finite system was verified on the urn, where the mean return time to the low-entropy state is $2^{N}$ (Appendix C).

*Recurrence undoes records.* The comparison with Corollary 6.1 is instructive. The characteristic fixity time of a record is of order $2^{\Phi}/\nu$, and since $\Phi\le S/\ln2$ by Eq. (7.1) its largest possible value is of order $e^{S}$ in units of the microscopic time. The recurrence time is of order $e^{e^{S}}$, doubly exponential. Every record, however well anchored, is therefore undone many times over within a recurrence time. In a finite closed cosmos the status asymmetry is a feature of a transient, and the transient is long: on the numbers of Section 7.1, $e^{S}$ is $\exp(3\times10^{122})$ in microscopic units. The conclusion is not that records are unreliable. It is that their fixity is a statement about the interval before saturation, and that the claim that the past is *permanently* closed cannot be made for a finite closed system.

*The result.* Neither fixation nor withdrawal, taken alone or together, describes more than the transient between a low-entropy, low-complexity beginning and a saturated end. A cosmology of temporal structure that is not a cosmology of a transient would have to be supplied with a further element, either a physical escape from the finite closed case or a postulate. Informational Monism takes the second course in the Principle of Super-Balance, and the next section states what that postulate requires.

---

## **8. The Principle of Super-Balance**

### **8.1 The Saturation Problem in Complexity and Thermodynamics**

The problem of Section 7.4 can be stated as a proposition, the content of which is a counting fact together with the standard model of the dynamics.

**Proposition 8.1.** [P/I] Let the Tier-2 Hilbert space be finite-dimensional with $\dim\mathcal{H}=D=e^{S}$ and let the state evolve unitarily under a Hamiltonian for which the complexity grows at a rate bounded below by $r>0$ until saturation. Then the uncomplexity $U(t)=C_{\max}-C(t)$ falls to a small fraction of $C_{\max}$ at a time $t_{\text{sat}}\lesssim C_{\max}/r$, and it remains small, with fluctuations, until a recurrence time of order $e^{e^{S}}$.

*Proof sketch.* The first claim follows from the linear growth at rate $r$ and the bound $C\le C_{\max}$. The second is the statement that, on timescales short compared with the recurrence time, a unitary evolution on a finite space samples the neighbourhood of typical states, for which the complexity is close to the maximum. $\square$

The thermodynamic counterpart is the heat death of a static patch with a positive cosmological constant, in which the entropy approaches the horizon value and the system fluctuates about equilibrium, with recurrences on the corresponding timescale (Dyson et al. 2002). In both cases the architecture reaches an end at which neither fixation nor withdrawal has anything further to do. The standard physics offers no way back, other than the recurrence, which is far too slow to matter, and it offers no reason to expect one.

### **8.2 Super-Balance as an Anti-Saturation Postulate**

Informational Monism postulates that the end is not reached. The Principle of Super-Balance, in the form of Eq. (5.4), states that a non-vanishing gradient is perpetually maintained between the manifest ledger and the latent reservoir. The monograph adds a precision, without changing the status of the postulate, by distinguishing two readings. In the *weak form* the principle requires that there exist an admissible measure $\mathfrak{m}$, defined on the ledgers of $World^+$ and of Aequilibrium on a common scale and bounded above, for which $\inf_t\Delta(t)>0$ over the whole history. In the *strong form* it requires in addition that the gradient not be exhausted by the dissipation that fixation entails, so that $\Delta$ does not decrease to zero as $N_{\text{tot}}$ approaches the bound (7.1). Nothing is said about the form of $\mathfrak{m}$, which remains open as in the black hole monograph. The monograph does not claim to supply it, and it offers one candidate, as a bookkeeping device and not as a proposal of a measure.

Let the candidate be the uncomplexity of the Tier-2 state, $\Delta_C(t)=U(t)$. Write its rate of change as the difference of a consumption and a supply,

$$\frac{dU}{dt}\;=\;-\gamma(t)+\rho(t),\qquad \gamma\ge0, \tag{8.1}$$

where $\gamma$ is the rate at which the dynamics produce complexity, bounded for a black hole by the Lloyd rate, and $\rho$ is whatever supplies uncomplexity. The weak form of the principle with $\mathfrak{m}=C$ requires that $U(t)\ge U_{\min}>0$ for all $t$, that is,

$$\int_{0}^{t}\big(\rho(s)-\gamma(s)\big)\,ds\;\ge\;U_{\min}-U(0)\qquad\text{for all } t, \tag{8.2}$$

[I] and, in particular, that the long-time averages satisfy $\langle\rho\rangle\ge\langle\gamma\rangle$. This is the precise sense in which Super-Balance is a postulate with content. It does not say how $\rho$ arises. It says that $\rho$ is not zero.

### **8.3 The Compatibility Problem and the Two Routes**

Proposition 8.1 together with Eq. (8.2) gives an immediate result. If the Tier-2 Hilbert space has a fixed finite dimension and evolves unitarily (H1), then $\rho=0$ apart from recurrences, and the weak form of the principle with $\mathfrak{m}=C$ fails at $t\gtrsim t_{\text{sat}}$. The candidate measure is therefore *incompatible with a closed finite Tier 2*. This is a consequence of the series' own postulates and not an objection from outside, and it has two consequences for the form that the principle can take.

*It cannot be implemented by a modification of the Tier-2 state.* Any mechanism that resets the complexity of the state by fiat, or that evolves it non-unitarily so as to restore the uncomplexity, violates H1, which says that the Tier-2 state is never modified. The postulate that the series has used from its first monograph excludes the simplest reading of the universal return.

*It can be satisfied by an enlargement of the system.* Two routes are consistent with H1. In the first, the Tier-2 Hilbert space grows: $\mathcal{H}\to\mathcal{H}\otimes\mathcal{H}_{\text{new}}$, with the state mapped by the isometry $|\psi\rangle\mapsto|\psi\rangle\otimes|0\rangle$ into a product with a fresh factor in a simple state. The map is norm-preserving, the evolution on the enlarged space is unitary, and the complexity of $|\psi\rangle\otimes|0\rangle$ exceeds that of $|\psi\rangle$ by at most the cost of preparing $|0\rangle$. The maximal complexity is multiplied by the dimension $d_{\text{new}}$ of the new factor, so that

$$\Delta C_{\max}\;\approx\;C_{\max}\,(d_{\text{new}}-1), \tag{8.3}$$

and the uncomplexity jumps by the same amount. A very small rate of growth of the entropy, of order $dS/dt\gtrsim r\,e^{-S}$, suffices to keep $U$ positive. The route is not exotic: a universe whose causally connected region is growing contains new degrees of freedom as it grows, and the question whether the Hilbert space of a cosmological patch is finite or grows is a live one in the study of de Sitter space. For a static patch of fixed horizon entropy the route is closed, and it cannot serve as an account of the asymptotic future of a universe with a cosmological constant. In the second route the Tier-2 system is not closed with respect to the part that is rendered: $World^+$ exchanges complexity with the latent reservoir, which is itself part of a unitary whole. Formally the second route is the first with the reservoir identified as the source of the fresh factor, and it is the route that the Uroboros Meta-Loop takes when it speaks of the return of spent complexity to the latent ground state as renewed uncomplexity (Marom 2026d, Section 5.3).

The two routes give a reading of the postulate that the monograph offers as an interpretation [I]. In the standard package the Past Hypothesis supplies a low-entropy and low-complexity condition once, at the beginning. Super-Balance asks that the supply of simple degrees of freedom does not stop. It is the Past Hypothesis made perpetual. The reading gives the postulate a definite relation to the Direction question of Section 4.3, which is that the architecture distributes the boundary condition over the history and does not concentrate it at one end, and it makes the cost visible. The postulate does not say why the supplied degrees of freedom are simple, and it does not say what supplies them. The black hole monograph named the formulation of $\mathfrak{m}$ and the quantitative return mechanism as open problems, and the analysis of this section sharpens them without closing either.

### **8.4 What Super-Balance Is Not**

Three misreadings are excluded, and the exclusions are part of the statement of the principle.

*It is not a derivation of the low entropy of the early universe.* The principle concerns the absence of a terminal state. It supplies no reason why the beginning was ordered, and it leaves the Past Hypothesis exactly where it was. The reading of Section 8.3 distributes a boundary condition and does not explain it.

*It is not a hidden cyclical cosmology.* The principle does not state that the history repeats, that the cosmos bounces, or that the same state recurs. Recurrence in the strict sense returns a closed system to the neighbourhood of an earlier state on the timescale $e^{e^{S}}$ and is therefore not an alternative to the postulate; the Meta-Loop of the series is described as neither an open slide toward heat death nor a deterministic recurrence (Marom 2026d, Section 5.3). What the principle requires is a perpetual supply, not a return of the same.

*It is not a free solution to the heat death.* The principle is a statement about the cosmos as a whole, in the sense of the ledger of $World^+$ against the latent reservoir. It does not say that any patch, any epoch, or any observer retains a supply of free energy. A local patch may reach equilibrium, and agents within it may cease to exist, while the gradient between the ledgers is maintained. The postulate offers no assurance about the fortunes of any particular subsystem, and the monograph would be misread if it were taken to do so.

### **8.5 Relation to Uncomplexity, Recurrence and Bounded Decoding**

The principle is related to the three notions of the title of this subsection as follows. Uncomplexity is the candidate measure of Eq. (8.1) and a resource that dynamics consume. Recurrence is the only return that the standard physics provides, and Super-Balance asserts a return that does not wait for it. Bounded decoding is the reason why the difference between the two cannot be seen from within. A decoder of polynomial resources cannot distinguish a state of near-maximal complexity from a thermal state, and it cannot observe a recurrence, which would require resolution of an astronomically fine structure. The quantity $U$ is defined with respect to the Tier-2 state, and not with respect to what any bounded observer can read. The postulate is therefore not testable by bounded observers except indirectly, through whatever cosmological observable would differ between a saturating and a non-saturating universe, and the monograph identifies no such observable (Section 11.5).

### **8.6 Conditions under Which the Postulate Would Lose Its Motivation**

The postulate answers a problem, and it ceases to be motivated if the problem does not exist or has another answer. Five conditions are stated.

1. **An infinite-dimensional cosmological Hilbert space.** If the Hilbert space of the relevant system is infinite-dimensional, or grows without bound in a way that standard cosmology supplies, then complexity does not saturate and the first half of the problem disappears. The principle would then be redundant.
2. **Saturation avoided by decoupling.** If it is shown that, in the actual cosmology, the cosmic patch fragments into subsystems that cease to interact before saturation, so that the complexity of each is bounded well below its maximum, the absence of terminal saturation would follow from standard physics.
3. **Equivalence with the Past Hypothesis.** If the postulate is shown to be a restatement of the Past Hypothesis, in that every consequence it has is a consequence of the low-entropy condition, then it adds nothing and should be dropped on grounds of parsimony.
4. **Incompatibility with H1.** If it is shown that no admissible measure $\mathfrak{m}$ satisfies the principle in any model that also satisfies H1 and the stabilization condition (5.1), then the postulate is inconsistent with the architecture and one of them must go.
5. **A derivation of the heat death as unavoidable for the ledger.** If it is shown that, for any admissible $\mathfrak{m}$, the gradient between the ledgers must vanish asymptotically under the dynamics of the architecture, then the postulate is false within it.

The first three would remove the motivation, the fourth would remove consistency, and the fifth would refute the principle. None of them is established or excluded here.

---

## **9. Comparative Placement: Architectural Dialogue with Contemporary Accounts**

The comparison is made on the two questions of Section 4.3. For each account the text asks where the direction of time comes from, what, if anything, it says about the status of the fixed past against the open future, and what the account costs. The aim is not to adjudicate. It is to show where the proposal shares ground, where it diverges, and what it pays for the divergence.

### **9.1 Boltzmann and Past Hypothesis Accounts**

The accounts of Albert (2000) and Loewer (2007, 2012) place the whole weight of the asymmetry on three items: the dynamical laws, the Past Hypothesis, and a probability measure on the initial microstates, the combination being the Mentaculus. Records are reliable, causation is asymmetric and the second law holds because of that package and of nothing else. The proposal shares the first item and the second without reservation, and it accepts Proposition 6.1 as the formal statement of the claim that the dynamics alone yield no arrow. It diverges on the status question. For the Mentaculus the difference between the fixed and the open is a feature of the probabilities that the measure assigns, and it has no ontological counterpart. For the proposal it is a difference between two classes of events at Tier 3, those that have been anchored and those that have not.

The divergence has a cost that Price (1996) identified in a general form as the charge of *double standards*: a theory whose fundamental laws are symmetric under time reversal should not treat the past and the future differently in its ontology unless it has a reason. The proposal's reply is that the asymmetry does not enter the dynamics, since Tier 2 is unitary and carries no orientation (H1), and that it enters through two items, the boundary condition and the commitment. The reply is partly adequate. The boundary condition is shared with the Mentaculus. The commitment, however, is an extra-dynamical selector (Marom 2026g, Section 7.5), and its direction is borrowed from the boundary condition, as Section 6.3 notes. The charge is therefore answered for the dynamics and remains for the selector, and it is listed among the costs in Section 11.1. A related proposal of Carroll and Chen (2004) dispenses with a unique low-entropy beginning by placing the observed arrow within an eternal de Sitter background in which low-entropy regions arise by fluctuation and the arrow points away from them in both directions. Their picture and the Principle of Super-Balance share the refusal of a unique terminal state, and they differ in that the principle is not a statement about fluctuations, and in that it does not claim a statistical origin for the observed arrow.

### **9.2 Consistent-Histories and Decoherent-Histories Approaches**

The decoherent histories programme (Griffiths 1984; Omnès 1992; Gell-Mann and Hartle 1993) formulates quantum mechanics for a closed system through sets of histories whose interference is negligible, and it locates the arrow of time in the initial condition from which the quasiclassical domain emerges. Records occupy a central place in it: a set of histories is useful for an observer who is a system that gathers and uses information if the history is recorded. The proposal shares the apparatus of decoherence and the emphasis on records. It diverges on the question that the formalism leaves open, which is which of the consistent histories is realized. The formalism assigns probabilities to histories within a consistent set, and it does not by itself say that one of them occurs; the proposal adds, at the point at which the record is anchored, the postulate that a single record history is actual (H2). The cost is the extra-dynamical selector, and the benefit is that the notion of the fixed past has a referent. The comparison with the history formalism also marks a limitation: the formalism, with its freedom to choose among incompatible consistent sets, does not offer a unique account of the record order, and the proposal's Definition 5.2 inherits that non-uniqueness to the extent that it depends on a choice of the decohered pointer algebra.

### **9.3 Everettian Temporal Branching**

In the Everettian account developed by Wallace (2012) the branching of the universal state is thermodynamically irreversible, since the decoherence that separates branches is a dissipative process, and the arrow of the branching structure is inherited from the Past Hypothesis together with the dynamics. The proposal agrees that the stabilization of a record is an irreversible process and that Eq. (5.1) holds for it, and it agrees that no collapse modifies the universal state, for that is H1. The two diverge on whether the branches that are not recorded are worlds. In the Everettian account they are, and the status of the fixed past is relative to a branch: every outcome that has occurred in the past of a branch is fixed in that branch, and every alternative occurs in another. In the proposal they are potentiality and not worlds, because they lack a record. The cost of the proposal is the retained universal state of the measurement monograph, with the empty-branch objection of Brown and Wallace (2005), which is not repeated here. The cost of the Everettian account is the derivation of probability, to which the series' postulated Born rule is a different response.

### **9.4 Thermodynamic Accounts of Memory and Agency**

The accounts of Landauer (1961), Bennett (1973, 1982), Sagawa and Ueda (2009) and Parrondo, Horowitz and Sagawa (2015), and the formal treatment of memory systems by Wolpert (1992, 2019), are the physical ground on which the proposal stands. The result that a memory device cannot record reliably without an increase of entropy, and the account of the psychological arrow as a consequence (Hawking 1985), are the nearest antecedents of Eq. (5.1) and of Section 10.3. Page (1985) argued that the identification of the psychological and thermodynamic arrows does not by itself settle the behaviour of a contracting universe, and the monograph takes no position on that question. The shared ground here is nearly complete, and for that reason the monograph marks the relevant statements [P] and does not present them as contributions. What the proposal adds is the ontological reading of the result at the interface of Tier 2 and Tier 3, and the distinctions of Sections 4.3 and 6.3. These do not alter any quantitative statement of the thermodynamics of information. Their value, if there is any, is in the organization of the questions.

### **9.5 Relational and Block-Universe Views**

On the block-universe view the history of the world is a four-dimensional whole in which no moment is privileged, and passage is not an objective feature. The relational and thermal-time proposals of Connes and Rovelli (1994) and Rovelli (1996, 2018) go further in one respect: the flow of time is attributed to the coarse-graining that a subsystem makes of the state, and so to the information the subsystem lacks. The proposal has an element in common with each. Tier 2 is a complete description with no privileged now, and in that respect it is block-like. Tier 3, on the other hand, is a set of anchored records that grows, and passage in the series' sense is the extension of that set. The structure resembles the picture of a growing block, with a significant difference: the frontier of the growth is not a hypersurface. It is the set of maximal elements of the partial order $\prec$, and elements that are incomparable are not ordered. The picture is structurally close to the sequential-growth models of causal sets, in which a partial order grows by the addition of new elements (Rideout and Sorkin 2000), and the monograph notes the analogy without claiming more. The cost is the one familiar from the growing-block view: an objective becoming at Tier 3 has to be made consistent with relativity. The partial character of the order is the proposal's answer, and Section 11.4 lists the consistency proof among the missing bridges.

### **9.6 Quantum Correlations with Memory, and the Janus Point**

Two further proposals bear on the claim that the arrow is to be sought in records. Maccone (2009) argued that, in quantum mechanics, entropy can increase only in processes that leave a record, and that the increase of entropy is tied to correlations between the system and an observer's memory; the argument has been criticised by Jennings and Rudolph (2010). Its spirit is close to that of the present study, and it differs in that it does not assign any ontological status to the memory. The proposal of Barbour, Koslowski and Mercati (2014) identifies a gravitational arrow with the growth of a measure of shape complexity in a Newtonian system of many bodies, and it predicts a two-sided arrow around a central minimum, the Janus point (Barbour 2020). The complexity of the proposal is the complexity of quantum circuits, and the word does not denote the same quantity; the monograph does not suggest a relation between them. The Principle of Super-Balance does not predict a two-sided arrow.

### **9.7 Comparative Matrix**

| Account | Source of direction | Status of fixed past versus open future | Role of the observer | Recurrence and saturation | Principal cost |
| :-------------------- | :-------------------------- | :----------------------------- | :------------------ | :------------------------- | :------------------------------- |
| Past Hypothesis / Mentaculus | Low-entropy initial macrostate | Probabilistic, no ontological counterpart | None | Recurrence acknowledged, not addressed | Status of the hypothesis; coarse-graining |
| Decoherent histories | Initial condition | Within a consistent set; no unique realized history | IGUS as record-keeper | Not addressed | Which history is realized |
| Everett (Wallace) | Past Hypothesis | Relative to a branch | Emergent | Not addressed | Probability; ontological extravagance |
| Thermodynamics of memory | Second law of the environment | Cost of erasure of a stored record | Memory device | Not addressed | Does not address the origin of the second law |
| Relational / block | Coarse-graining; none | No objective passage, or relative to a subsystem | Central, or absent | Not addressed | Passage unexplained, or relative |
| Maccone; Barbour | Correlation with memory; shape complexity | Not at issue | Memory (Maccone) | Not addressed | Disputed derivation; different notion of complexity |
| **TIME01** | Inherited boundary condition (entropic and complexity-resolved) | Anchored versus unanchored, graded by fixity $\Phi$ | Interface at which commitment occurs | Super-Balance [Ax]; saturation acknowledged | Extra-dynamical selector; unmeasured postulate; partial order |

*Table 4. Comparative matrix: sources of direction, treatment of status, and costs.*

The matrix records that the proposal agrees with the established accounts on direction, adds a status that is graded and physically anchored, and pays for it with a selector and a postulate. Whether the payment is worth the clarity is for the reader to judge, and the monograph does not claim that it is.

---

## **10. Implications for Agency, Memory and Cosmic Closure**

### **10.1 Agency as Temporally Asymmetric Commitment**

The discipline of question and answer of the measurement monograph gives agency a temporal structure that follows from the analysis of Section 6. The Monad contributes the question, which family of projectors is being asked about, and the commitment, and it does not dictate the answer (Marom 2026g, Section 7.4). A question can be posed only about alternatives that have not been anchored. The alternatives of the record-past of the interface are closed: an agent can read them, at a cost that depends on their redundancy, and cannot ask them again. Agency is therefore the capacity to ask and to commit with respect to the unanchored, and the cost of commitment, in the sense of Definition 6.1, is what gives the commitments weight. An agent that could undo its commitments at a cost much smaller than $2^{-\Phi}$ would not be committing. The monograph draws only this much: the structure of agency in the series is temporally asymmetric because anchoring is, and no claim about freedom or responsibility is made beyond it.

### **10.2 Memory as Retained Constraint, Not Mere Storage**

Storage is the persistence of an anchored record. A device that stores a bit for a long time has a record of high fixity, and that is all that Section 6 says about it. The series treats memory as something more, namely a retained constraint that continues to bear on later commitments (Marom 2026f). The distinction can be stated in the vocabulary of the present study. A stored record becomes a memory when it enters the conditions under which subsequent questions are posed and answered, and this requires that it be coupled to the dynamics of the agent at a cost that the agent's interface can bear, which is the sense in which the Causal Conductivity $\kappa_\Psi$ governs it. The degradation of that coupling, which the clinical monographs of Informational Nosology study, leaves the fixity of the record untouched and diminishes its efficacy. The line between what the degradation affects and what it does not is the line that the Bell monograph drew for the statistics of outcomes (Marom 2026a, Section 11.2). The usage of the terms should be read as a statement of how the present study relates to the treatment of memory in the series, and the reconciliation of the terminology with that treatment is a matter for the next edition.

### **10.3 Why the Psychological Arrow Tracks Record Asymmetry**

An embodied agent can read what has been anchored and redundantly imprinted, and it reads it at a cost that is polynomial in the relevant resources, because redundancy is what makes a record legible to a bounded decoder (Section 7.2). The alternatives that have not been anchored cannot be read, for there is nothing there to be read. They can be inferred, and an inference about the future requires a model, a computation and an acceptance of the uncertainty that the Born weights and the dynamics leave. The epistemic asymmetry between memory and prediction is on this account the asymmetry between reading a record and computing an expectation, and it is as sharp as the fixity of the records is. This is the claim that the psychological arrow tracks the record asymmetry [I]. The claim is in the line of Hawking (1985) and of the thermodynamics of memory (Wolpert 1992), and the monograph adds the observation that the agent's boundedness, and not only the second law, is part of the explanation. The claim does not address why a record is *experienced* as past. That question belongs to the problem of consciousness, and the monograph does not offer an answer to it.

### **10.4 Systemic Closure without Terminal Saturation**

The Principle of Super-Balance is the architecture's account of closure. The cosmos is closed in the sense that no exterior is posited, and open in the sense that the gradient between the manifest ledger and the latent reservoir is maintained (Section 8). The monograph has shown that closure in this sense is consistent with H1 if the supply is realized by an enlargement of the system or by an exchange with a part of a larger unitary whole, and inconsistent with it if the supply is realized by a modification of the Tier-2 state. That is a restriction on how the principle can be read, and it is the extent of what the analysis adds to the postulate.

### **10.5 Link to the Uroboros Meta-Loop without Rhetorical Inflation**

The Meta-Loop of the black hole monograph has four stages: scrambling, retention, projection and return (Marom 2026d, Section 5.3). The present study identifies each of them with an element of its own analysis, and Table 5 sets out the correspondence.

| Stage of the Meta-Loop | Operation in the present study | Section | Status |
| :------------------------- | :------------------------------------------- | :------ | :------ |
| Scrambling | Withdrawal $\mathsf{W}$ of bounded access | 7.2–7.3 | [P] |
| Retention | Unitary conservation of the fine-grained state (H1) | 5.1 | [P] |
| Projection | Fixation $\mathsf{F}$ of low-complexity, anchored structure | 6.3, 7.2 | [I] |
| Return | Perpetual supply of uncomplexity | 8.2–8.3 | [Ax] |

*Table 5. The Meta-Loop and the temporal operations.*

The correspondence is an interpretation. It adds nothing to the Meta-Loop except a precise statement of what its first three stages are in the physics of records and what its fourth stage requires. The fourth remains the postulate that it was, and the correspondence is not offered as evidence for it.

### **10.6 Relation to Earlier Temporal Work, and the Declared Joints with the Triptych**

The author has treated the nature of time at a wider scope in earlier work. The preprint on the multilevel architecture of temporality addresses the structure of time within the framework of Informational Monism (Marom 2026b), and the monograph on the nature of time examines the subject in a dialogue between scientific, philosophical and religious perspectives (Marom 2026i). The present study is narrower and different in aim. It examines one question, the asymmetry between the fixed and the open, in the vocabulary of the three companion monographs, and it uses none of the terminology that is specific to those works. Where their claims bear on the argument, they are not assumed, and nothing here depends on them. A reader who wishes to see how the asymmetry analysed above is placed in the wider treatment will find that the present study supplies the physical grounding of the record asymmetry and the explicit statement of what the architecture inherits, and that the wider treatment supplies the context.

**The declared joints with the Triptych.** The correspondence pass for the Blueprints series established that Volume I of the Triptych carries this study's central constructions in canonical form, section for section, and the joints are therefore declared here rather than left for a reader to discover. The left-hand column is this study, which is the earlier text in every row.

| This study | Carried in canonical form at | Relation |
| :--- | :--- | :--- |
| §4.3, direction and status | Volume I, §10.2, *Direction and Status: Two Questions About Time* | First statement here; the volume's wording governs |
| Definition 5.2, the record order | Volume I, §10.3, *The Partial Order of Commitment* | First statement here |
| §6.3 and Definition 6.1, fixity by anchoring dissipation | Volume I, §10.4, *Dissipation, the Landauer Bound and Resource-Relative Fixity* | First statement here |
| Table 1, the ledger of arrows | Volume I, §11.2, *Three Asymmetries Across the Informational Architecture* | The volume reorganises the ledger and does not extend it |
| §8.3, the two routes | Volume I, §11.3, *Finite Unitary Dynamics and the Two Possible Routes* | First statement here |
| §10.1–10.3, agency, memory and the psychological arrow | Volume I, §11.4, *Memory, Agency and the Psychological Arrow* | Developed there at greater length |
| §5.4, complexity-resolved accessibility | Volume I, §16.3, *Complexity-Resolved Conservation and the Cost of Reading*; §16.5 | The volume supplies the correlation protocol this study presupposes |
| §6.4, the Bell case and incomparability | Volume I, Chapter 12, and §12.4 | The volume supplies the unitary boundary and the discipline of question and answer |
| §7.2, scrambling and the reservoir | Volume III, §§14.3–14.4, the purity diagnostic and encoded records under global purity | **The volume constrains this study**: the independent-sink reading of the reservoir is excluded there, and §8.3's routes are to be read under that constraint |
| §§8.1 and 8.3, saturation and the finite patch | Volume III, §7.5, *The Two de Sitter Readings, and Where They Differ* | The volume carries the question on which §8.3's conclusion is conditional |

Two features of the table matter more than its rows. **One joint runs against this study and is marked as such.** Volume III's purity diagnostic excludes an independent external reservoir holding a record of a complete pure manifest sector, so §8.3's second route — exchange with the latent reservoir — survives only on the reading under which the reservoir is not such an external party. That is a constraint this study did not state, it was obtained after it, and it is recorded here rather than in a later edition. And **the relation is reciprocal at one point**: Monograph VI of the corpus, *Quantum Geometry and Quantum Gravity: The Ground of Space*, cites this study at its §§12.7, 15.7 and 16.7 for the record order, the two routes and the recurrence limit, and takes the consequences while leaving the derivations here. A reader who wants the geometry and the complexity accounting should go there; what is here is the thermodynamics of records and the structure of the arrow.

---

## **11. Costs, Empirical Status, Conditions for Revision and Open Problems**

### **11.1 The Costs of the Proposal**

A proposal that does not state its costs has not been fully stated. There are six.

1. **The direction is not explained.** The orientation of the arrow is inherited from a boundary condition, in its entropic and in its complexity-resolved form. The proposal supplies no reason for either.
2. **An extra-dynamical selector with a borrowed direction.** The commitment is not determined by the Tier-2 dynamics, and its orientation is that of the boundary condition. The charge of double standards is answered for the dynamics and not for the selector (Section 9.1).
3. **A postulate without a measure.** Super-Balance is adopted without a specification of $\mathfrak{m}$, and the bookkeeping of Section 8.2 is a candidate and not a measure. The principle constrains the completions of the architecture and does not select among them.
4. **A partial order that inherits its orientation.** Definition 5.2 is oriented by the cumulative entropy production, and it therefore depends on the second law for its orientation. It is not a derivation of time order from record structure.
5. **A bound that is not accessible at macroscopic fixity.** Corollary 6.1 is established as a consequence of the fluctuation theorem and checked for one bit. At macroscopic $\Phi$ it is an extrapolation beyond any possible experiment.
6. **The retained universal state.** The cost of the measurement monograph, the empty-branch objection, is inherited unchanged.

### **11.2 Empirical Status**

The monograph makes no new empirical prediction, and its established ingredients are tested: Landauer's bound in colloidal and feedback-trap experiments (Bérut et al. 2012; Jun et al. 2014), the fluctuation theorems in a range of small systems (Seifert 2012), and the linear growth of complexity in models of random circuits (Haferkamp et al. 2022). The conjectures of Section 5.4 about generic Hamiltonians, the record order of Definition 5.2 and the Principle of Super-Balance are untested. The proposal is empirically equivalent to the standard package in every regime in which that package has been tested, and what distinguishes it is the organization of the questions and the costs it makes visible.

### **11.3 Conditions for Revision**

The following results would require the proposal to be substantially revised or abandoned. Each names what would be retracted.

1. **Cheap undoing of an anchored record.** A demonstration that a record satisfying Definition 5.1, redundantly imprinted in an uncontrolled environment and readable by independent observers, can be undone with a probability that is not suppressed as $2^{-\Phi}$ and without the dissipation that Eq. (5.1) requires, for example by a macroscopic Loschmidt echo that includes the environment's copies. This would retract Corollary 6.1 and the status interpretation of Section 6.3. It would, in addition, overturn the fluctuation theorem for that system.
2. **A stable record below the bound.** A demonstration that a record satisfying Definition 5.1 can be anchored with an entropy production well below the right-hand side of Eq. (5.1) and be as durable as the records of Section 6.3. This would retract the stabilization condition H6 as a necessary condition and with it the measure of Definition 6.1.
3. **A cyclic or non-monotone record order.** A consistent model, for instance in a spacetime that admits closed timelike curves, in which the chains of Definition 5.2 cannot be oriented by a monotone cumulative entropy production. This would retract the order, and with it the account of the Bell case in Section 6.4.
4. **Redundancy of Super-Balance.** Any of the conditions 1 to 5 of Section 8.6. These would, depending on the condition, remove the motivation, the consistency or the truth of the postulate, and they would leave Sections 5 to 7 untouched.
5. **Saturation not occurring.** A proof that complexity does not saturate for the relevant class of Hamiltonians in a finite Hilbert space. This would retract Proposition 8.1 and the quantitative statements of Section 7.4 about the transient character of the arrow.

### **11.4 Missing Technical Bridges**

Three bridges are missing, and the monograph states them as open problems.

*A quantitative measure for Super-Balance.* The formulation of $\mathfrak{m}$ remains open. A measure would have to be defined on both ledgers on a common scale, to be bounded, and to reduce to the uncomplexity of Eq. (8.1) in the regime in which the Tier-2 state is the relevant object. The compatibility analysis of Section 8.3 gives necessary conditions for it and does not construct it.

*A covariant multi-record structure.* Definition 5.2 is a first step. A complete account would show that, in a relativistic spacetime, records at spacelike separation are incomparable, that records in a timelike relation are ordered consistently with the order of the spacetime, and that the structure is invariant under changes of the frame in which the anchoring is described. The Bell monograph left the covariant specification of the joint commitment event open, and the problem is shared.

*The relation between local dissipation and cosmic complexity accounting.* Fixation is paid for in entropy production and withdrawal in complexity production, and the monograph has no formula that relates the two for a given physical system. A relation would convert Eq. (7.1) and the bookkeeping of Eq. (8.1) into one budget. The Landauer cost and the Lloyd rate are both bounds with a clear meaning, and the question of how the first and the second combine in a real many-body process is a question that quantum thermodynamics and the theory of complexity growth have not yet answered.

### **11.5 Limits of Contact with Observational Cosmology**

The monograph has no cosmological observable. The expansion of the universe, the low entropy of the early universe and its gravitational part in particular (Penrose 1979), the value of the cosmological constant and the statistics of the microwave background are the facts to which an account of the cosmological arrow must answer, and the proposal inherits all of them without addressing any. The figure of $3\times10^{122}$ for the de Sitter entropy is used as an order of magnitude in Section 7.1 and not as a prediction. The one place where the proposal touches the large-scale structure is the question of whether the cosmological patch is finite and closed, which the observed cosmological constant bears on, and the monograph has argued only that the answer determines whether Super-Balance has a problem to solve. It identifies no observable that would discriminate a saturating from a non-saturating universe, and it does not suggest that one is within reach.

### **11.6 The Corpus Register: Which Entries This Study Bears On**

The corpus holds its open questions in a single register at IM-BP-01, Appendix C.1, and this study was written before that register was consolidated. It names none of its entries in the text, and the correspondence pass therefore records here which entries it bears on, with each entry's own status beside what this study contributes. **No entry is opened, closed or renumbered, and the local labels of §§5 to 8 remain this study's own.**

| Entry | The register's own statement | What this study contributes |
| :--- | :--- | :--- |
| **E-03** | The relation between the global rendering of extent and the cumulative passage across horizons; answered qualitatively, with the quantitative form open | §11.4's third missing bridge **is** that quantitative form: fixation is paid in entropy production and withdrawal in complexity production, and no formula relates the two for a given system |
| **E-10** | The bridge of causal conductivity to the ontological track, open under declared scope | §5.3 and §10.2 use the conductivity to govern the rate and fidelity of commitment and the efficacy of a retained constraint, and supply no calibration |
| **E-11** | Primary statements of the mutual-information results matched to their use; narrowed | **Condition met for this study's use and no further**: Propositions 6.1 and 6.2 are proved inline from stated assumptions, and Appendix B gives the derivations |
| **E-14** | What *before* means for operations within the register layer; narrowed to a dependence order with acyclicity required | **Advanced**: Definition 5.2 supplies a record order in which acyclicity is a theorem rather than a stipulation, oriented by a monotone cumulative entropy production whose source is declared, and requiring no global foliation. The relation of that order to the dependence order internal to the register layer is not supplied |
| **E-19** | The resource class relative to which a record counts as fixed, declared and not specified | **Given a measure**: Definition 6.1 expresses fixity as anchoring dissipation in units of the Landauer cost of a bit, and §6.3 notes that fixity has a second currency, the complexity of the circuit that would reverse the anchoring. The class itself remains unspecified, and Eq. (5.2) is defined relative to one |
| **E-20** | The generalisation of holography to pre-metric relational structure, asserted and not derived, the register carrying a finite-dimensional static patch as the corpus's working assumption | **The cost of that working assumption is stated**: §8.3 shows that a closed finite Tier-2 space under unitary evolution makes the anti-saturation postulate unsatisfiable with uncomplexity as its measure, so the assumption is not free within the architecture |
| **E-23** | The law-selection functional, uncalibrated, whose closure condition includes a specification of the anti-saturation commitment | **Engaged**: §8.2 gives the weak and strong forms of the commitment, §8.3 gives two admissible routes and excludes a third, and §8.6 gives five conditions under which the commitment would lose its motivation, its consistency or its truth. No specification is offered |
| **E-25** | Two levels at the floor: the selected invariant and the fine-grained state, open and carried furthest in the Triptych | **Touched**: §5.4's hierarchy of the fine-grained, the accessible and the redundantly imprinted is the shape of the distinction, and §7.2 gives the second and third levels a dynamical reading. The selection rule is not supplied here |

One entry is **named and not engaged**, so that its absence is not read as neglect. The **calibration of the qualitative criterion** is the register's home for the question of what is preserved in a transition, and this study makes no claim about it: the quantity it measures is the fixity of a physical record, not the value of what a bearer carries, and the two are kept apart throughout.



---

## **12. Limitations and Epistemic Guardrails**

The architectural status of the proposal has been stated at each stage and is gathered here. The work is a placement of temporal asymmetry within the architecture of Informational Monism. It is not a theory that yields predictions, and it should not be cited as evidence for the architecture. Where the monograph uses a result of the physics, the result is labelled [P] and it is used as it stands. Where it draws a consequence, the consequence is labelled [I], and the reader should treat it as an interpretation whose truth depends on the premises that are named. The Principle of Super-Balance is a postulate and is labelled [Ax].

The monograph does not replace statistical mechanics, and it does not claim that its distinctions improve on the treatments of the foundations of the second law in the literature. It uses the word *explanation* in a restricted sense. To explain the status of a record is to state the physical condition on which it depends and to give a measure of it; it is not to derive the condition from a deeper principle. The explanation of the direction of time is not offered at all. The toy models of the numerical appendix illustrate general results and do not simulate the universe. The claim of Section 7.4 about the relation of the Past Complexity Hypothesis to the Past Hypothesis is a reasoned statement about typical microstates and is not a theorem, and the analysis of Section 8.3 of the two routes to Super-Balance is a statement of consistency conditions and not a proposal of a mechanism.

---

## **13. Conclusion: Temporal Structure without a Single Master Arrow**

The monograph began with the observation that the standard account of the arrow of time answers the question of direction by a boundary condition and leaves the question of status to follow. It has argued that the two are separable, that the architecture of Informational Monism contributes to the second, and that the result is a structured family of asymmetries, each with its own source, its own status and its own limit.

The local asymmetry of records is an asymmetry of status. A record, once anchored in a dissipative process, is fixed to a degree that has a measure, the fixity $\Phi$ of Definition 6.1, and the probability that its anchoring is spontaneously refunded is at most $2^{-\Phi}$. The orientation of the records is not the product of the anchoring. It comes, as it comes in the standard account, from a boundary condition, and Proposition 6.1 and the urn show what the dynamics produce without one. The complexity-resolved asymmetry is an asymmetry of access. Scrambling withdraws bounded access to the micro-history of an anchored process, and the records are the structure that survives because they are redundantly imprinted. The complexity arrow is better defined than the entropic one, since it needs no coarse-graining, and it requires a low-complexity beginning just as the entropic arrow requires a low-entropy one. The cosmic asymmetry is a postulate. Both arrows are transients in a finite closed system, since the budgets of fixation and withdrawal are finite and recurrences undo the records on a doubly exponential timescale, and the Principle of Super-Balance states that the architecture does not end there. The analysis shows that the postulate cannot be implemented by a modification of the Tier-2 state, and that it can be read as the Past Hypothesis made perpetual: a supply of simple degrees of freedom that does not stop.

What the fourth study adds to the corpus is the following. It supplies a quantitative measure of the status that the first three studies presupposed. It gives that status a structure, the partial order of records, that does not require a foliation and extends the treatment of the Bell case. It separates the claims of the architecture from those it inherits, and it states the one postulate whose consequences are not yet derived in a form in which they can be examined. The scope has been stated without inflation. The direction of time is not derived, statistical mechanics is not replaced, and no prediction is made. Whether the proposal is preferable to the accounts with which Section 9 compares it remains open, and the conditions under which it should be abandoned have been stated in Section 11.3. In that sense the series has applied to time the test it applied to the horizon, the pointer and the Bell experiment, and the test has produced a clearer statement of what the architecture claims and of what it costs.

---

---

## **Notification Note, Closing**

**On the standing of this study within the Corpus, stated at the end as it was at the beginning.**

**Its date is its first fact.** The study was completed in October 2026, before the Corpus of Informational Monism — Blueprints was opened and before the Monographs were assembled from it. It belongs to the earlier `IM-PHILPHYS` series, as the fourth of its foundational studies, and it rests on the **first versions of the Informational Monism corpus** together with the author's monograph on the **nature of time**. That earlier series rests in turn on roughly fifty primary papers, and so does the Blueprints series that followed it; the two are built on one foundation and differ in how they state it.

**Its coordinates have been left as they were.** The local postulate labels `H1`, `H2`, `H5`, `H6`, `J1`–`J3` and `C1`–`C4` are this study's own and have not been re-anchored to the canonical identifiers of IM-BP-01. Its letter-keyed references to companion studies have not been converted to Blueprint numbers. Its grade convention uses three of the corpus's five and gathers its adverse material in Sections 11 and 12 rather than distributing it. **None of this is an oversight, and none of it is concealed**: a reader who moves between this study and a later Blueprint should expect the difference and will find it declared in both notes.

**What the correspondence pass added, and nothing else.** A compliant title page; these two notes; a Table of Contents; an expanded set of keywords; a statement of the corpus's five-grade convention and of which three this study uses; the register entries this study bears on, at §11.6; and the declared joints with the Triptych, at §10.6. **No argument, result, proof, numerical check, cost, condition for revision or open problem has been altered, added or removed.** The theorems of Appendix B and the verifications of Appendix C stand exactly as they were written.

**And what the pass discovered, which is the reason the study has been brought into the registry at all.** Volume I of the Triptych carries four of this study's constructions in canonical form — the separation of direction from status, the partial order of records, the measure of fixity by anchoring dissipation, and the two routes by which a finite unitary architecture may avoid saturation. Monograph VI of the corpus depends on three of them. A study on which a Monograph rests cannot stand outside the register that the Monograph cites, and that is the whole of the case for its inclusion. **Where its wording differs from the Triptych's or from a register entry, the later statement governs**; what is older here is the text and not the authority.

**One joint runs against this study, and it is named rather than left to a critic.** Volume III of the Triptych establishes that if the complete manifest sector is pure and the reservoir is an independent external subsystem, the joint state is a product and no correlation between them is possible — for classical correlation as much as quantum. The second route of §8.3, exchange with the latent reservoir, therefore survives only on the reading under which the reservoir is not an independent external party but a structure within the complete account. That constraint was obtained after this study was written, it narrows one of its two routes, and it is recorded here in the text rather than deferred to a revision.

---

## **Appendix A. Glossary and Notation**

| Term / symbol | Meaning in this monograph |
| :------------------------- | :--------------------------------------------------------------------------- |
| Tier 1 / Meta-Background | Unmanifest ground of invariants and potentiality. [Ax] |
| Tier 2 / Code Circuit | Boundary layer, the complete and unitary description; no Tier-3 metric. [Ax] |
| Tier 3 / rendered bulk / $World^+$ | Emergent domain experienced as spatiotemporal nature; the locus of records. [Ax] |
| Aequilibrium / $World^-$ | Latent ground state of potentiality; counterpart of $World^+$ in the Super-Balance gradient. [Ax] |
| Holographic Monad / Biological Avatar | Boundary-situated agent and its bounded interface with the bulk. [Ax] |
| Record | Pointer alternative redundantly imprinted in an environment and anchored in an irreversible process (Definition 5.1). |
| Anchoring | The dissipative process that makes a pointer alternative a record; it satisfies Eq. (5.1). |
| $N_{\text{rec}}$ | Number of bits fixed by a record. |
| $\Sigma_{\text{diss}}$ | Entropy released into the environment by the anchoring, $Q_{\text{diss}}/T$ (in units of $k_B$ where stated). |
| Fixity $\Phi$ | Anchoring dissipation in units of $k_B T\ln 2$ (Definition 6.1); $\Phi\ge N_{\text{rec}}$. |
| Record order $\prec$ | Strict partial order on records (Definition 5.2). |
| Record-past $\downarrow R$ | The set of records that precede $R$ in the record order. |
| Direction | The question why a quantity increases toward one side of the time axis (Section 4.3). |
| Status | The question what it is for the past to be fixed and the future open (Section 4.3). |
| Fixation $\mathsf{F}$ | Extension of the set of anchored records (Section 7.3). |
| Withdrawal $\mathsf{W}$ | Loss of resource-bounded access to micro-information by scrambling (Section 7.3). |
| $I_C(X{:}Y)$ | Resource-bounded mutual information (Eq. 5.2). |
| $C(t)$, $C_{\max}$, $U(t)$ | Complexity of the Tier-2 state, its maximum, and the uncomplexity $C_{\max}-C$. |
| $t_{\text{sat}}$, $t_{\text{rec}}$ | Saturation time ($\sim e^{S}$) and recurrence time ($\sim e^{e^{S}}$) of complexity. |
| Past Hypothesis (PH) | The universe began in a macrostate of very low entropy. |
| Past Complexity Hypothesis | The initial state of the relevant system was of low complexity (Section 7.4). |
| Super-Balance | $\Delta=|\mathfrak{m}(World^+)-\mathfrak{m}(\text{Aequilibrium})|\ne0$, postulate [Ax]. |
| $\mathfrak{m}$ | Unspecified measure on the ledgers appearing in the Super-Balance gradient. |
| H1–H6, J1–J3 | Postulates of the measurement and Bell monographs. |
| [P], [I], [Ax] | Physics / interpretation / postulate (Section 2). |

---

## **Appendix B. Proofs and Derivations**

### **B.1 The Integral Fluctuation Theorem and the Undoing Bound**

Consider a system prepared in a given initial distribution and driven by a protocol, with a time-reversed protocol acting on the time-reversed final distribution. Let $\Sigma$ denote the total entropy production of a trajectory in units of $k_B$, defined as the logarithm of the ratio of the probability of the trajectory in the forward process to the probability of its reversal in the backward process. The detailed fluctuation theorem is then $P_F(\Sigma)/P_R(-\Sigma)=e^{\Sigma}$ (Crooks 1999; Seifert 2012). Integrating the identity,

$$\big\langle e^{-\Sigma}\big\rangle_F=\int d\Sigma\,P_F(\Sigma)e^{-\Sigma}=\int d\Sigma\,P_R(-\Sigma)=1,$$

which is Eq. (6.0). For a process that starts and ends in equilibrium at inverse temperature $\beta$ and has work $W$ and free-energy difference $\Delta F$, $k_B\Sigma=\beta(W-\Delta F)$ and the identity becomes the Jarzynski equality $\langle e^{-\beta W}\rangle=e^{-\beta\Delta F}$ (Jarzynski 1997). For the erasure protocol of Appendix C the initial and final potentials coincide, so $\Delta F=0$ and the work is the heat dissipated.

Proposition 6.2 follows from Markov's inequality applied to the non-negative random variable $e^{-\Sigma}$: for $\sigma\ge0$, $P(e^{-\Sigma}\ge e^{\sigma})\le e^{-\sigma}\langle e^{-\Sigma}\rangle=e^{-\sigma}$. The bound is not tight in general, since it uses only the first moment, and the numerical check shows it satisfied with room.

### **B.2 Fixity Time**

Suppose that a refund of the anchoring entropy $\Sigma_{\text{diss}}\ge\Phi\ln2$ is attempted at a rate $\nu$, that is, that in a time $T$ there are $\nu T$ independent opportunities for the environment to return that entropy to the record. By the union bound the probability of at least one success is at most $\nu T\,2^{-\Phi}$, so that a refund is not expected before a time of order $2^{\Phi}/\nu$. The independence of the attempts is an idealization, and the estimate is used only as an order of magnitude. For a finite system the bound must be compared with the recurrence time, and Section 7.4 does so using $\Phi\le S/\ln2$, which makes $2^{\Phi}\le e^{S}$.

### **B.3 Proof Remarks on Proposition 6.1**

Reversibility with respect to $\pi$ means that for a stationary chain the finite-dimensional distributions satisfy $P(X_{s}=x_0,\dots,X_{s+n}=x_n)=P(X_{s}=x_n,\dots,X_{s+n}=x_0)$. For the Ehrenfest chain with the binomial stationary law this is the detailed balance condition $\binom{N}{n}\frac{N-n}{N}=\binom{N}{n+1}\frac{n+1}{N}$, which is verified directly. The tie-breaking rule in the statement is needed because the entropy is a function of the occupation number and the deepest point may be attained at several times; any rule that treats the two directions alike preserves the symmetry.

### **B.4 The Budget of Eq. (7.1)**

The inequality uses the assumptions that Eq. (5.1) holds for each record, and that the entropy produced in anchoring distinct records is not shared. The second assumption is conservative: if the dissipations overlapped, the total entropy production would be smaller than the sum, and $N_{\text{tot}}$ would be correspondingly smaller. The right-hand side, $(S_{\max}-S_0)/(k_B\ln2)$, assumes that the entropy production over the history cannot exceed the difference between the maximal and the initial entropy of the system, which is the statement that the entropy of the system does not decrease and does not exceed its maximum.

---

## **Appendix C. Numerical Verification**

All results were produced by the script `time_check.py` (fixed seed $20261006$, NumPy). The script and its output are provided with the monograph. The models are illustrations of general results and are not simulations of the cosmos.

**C.1 The Ehrenfest urn.** The chain has $N+1$ states, the number of balls in the first urn, with $P(n,n-1)=n/N$ and $P(n,n+1)=(N-n)/N$. Its stationary law is binomial; the largest deviation between the computed eigenvector and the binomial was below $3\times10^{-16}$ for $N=6,8,10$. The mean first-return time to $n=0$, obtained by solving the first-passage linear system, was:

| $N$ | Mean return time to $n=0$ | $2^{N}$ |
| :-- | :------------------------ | :------ |
| 6 | 64.000 | 64 |
| 8 | 256.000 | 256 |
| 10 | 1024.000 | 1024 |

*Table C1. Kac's lemma on the urn.*

**C.2 Low-entropy start.** For $N=100$ balls started with all balls in one urn, the entropy $S=\ln\binom{N}{n}$ averaged over $400$ runs, as a fraction of $S_{\max}=\ln\binom{100}{50}$, was $0.000$ at $t=0$, $0.892$ at $t=50$, $0.981$ at $t=100$, $0.993$ at $t=200$ and $0.991$ at $t=600$. The mean change per step was $+0.655$ nats for $t<100$ and $-0.0004$ nats for $t>400$.

**C.3 Stationary fluctuations.** For $N=20$ in the stationary regime, $29{,}938$ excursions of the entropy to more than $2.5$ nats below its maximum were located, and the deepest point of each excursion was taken as the reference time. The mean entropy at the times $\tau\mp k$ was:

| $k$ | $\langle S(\tau-k)\rangle$ | $\langle S(\tau+k)\rangle$ | Difference |
| :-- | :-------------------------- | :-------------------------- | :--------- |
| 1 | 9.356 | 9.356 | $+0.000$ |
| 3 | 10.251 | 10.196 | $+0.054$ |
| 5 | 10.744 | 10.709 | $+0.035$ |
| 10 | 11.335 | 11.321 | $+0.014$ |
| 20 | 11.603 | 11.598 | $+0.005$ |

*Table C2. Entropy profile around the deepest point of a fluctuation (nats).*

The differences are small, positive and decreasing with $k$. The definition of an excursion by a threshold on the entropy and the lattice structure of the chain (the occupation number changes by one at each step) may contribute to them; the cause was not investigated further, and the profile is symmetric to within $0.06$ nats at every separation tested.

**C.4 One-bit erasure.** A particle in $V(x,t)=B(t)(x^2-1)^2+f(t)x$ at $k_BT=1$, with overdamped dynamics $dx=-\partial_xV\,dt+\sqrt{2}\,dW_t$, was prepared in equilibrium at $B=8$ and driven by a four-stage protocol (barrier lowered to $0.5$, tilt raised to $4$, barrier restored, tilt removed). The work was $W=\int\partial_tV\,dt$ along each trajectory, with $20{,}000$ trajectories per duration $\tau$ and an Euler step of $10^{-3}$ ($2\times10^{-3}$ for $\tau=80$). The mean work, the final occupation of the left well and the Landauer-type bound $\langle W\rangle\ge H_i-H_f$, where $H_i=\ln2$ is the initial entropy of the bit and $H_f$ the binary entropy of the measured final occupation, were:

| $\tau$ | $\langle W\rangle$ | $\langle W\rangle-\ln2$ | $P(\text{left})$ | Bound $H_i-H_f$ |
| :----- | :----------------- | :----------------------- | :--------------- | :-------------- |
| 10 | 2.294 | 1.601 | 0.9977 | 0.677 |
| 20 | 1.613 | 0.920 | 0.9966 | 0.670 |
| 40 | 1.171 | 0.478 | 0.9935 | 0.654 |
| 80 | 0.930 | 0.236 | 0.9881 | 0.629 |

*Table C3. Work of erasure of a bit (units of $k_BT$).*

The bound was satisfied for every $\tau$, and the excess over $\ln 2$ decreases as the protocol is slowed, as expected for a quasistatic limit.

**C.5 Tail of the work distribution.** With $200{,}000$ trajectories at $\tau=20$ the probability of a negative work was $15.6\%$, and:

| $w$ | $P(W\le-w)$ | $e^{-w}$ |
| :-- | :---------- | :------- |
| 0.0 | $1.56\times10^{-1}$ | $1.00$ |
| 0.5 | $6.24\times10^{-2}$ | $6.07\times10^{-1}$ |
| 1.0 | $1.60\times10^{-2}$ | $3.68\times10^{-1}$ |
| 1.5 | $2.98\times10^{-3}$ | $2.23\times10^{-1}$ |
| 2.0 | $1.15\times10^{-3}$ | $1.35\times10^{-1}$ |
| 3.0 | $7.90\times10^{-4}$ | $4.98\times10^{-2}$ |

*Table C4. Check of Proposition 6.2 on a driven bit.*

The Jarzynski average was $\langle e^{-W}\rangle=1.031\pm0.081$ (bootstrap, $200$ resamples), consistent with unity. The averages at the smaller sample size of $20{,}000$ were noisy because the average is dominated by rare trajectories of negative work, and they are not reported. The slow decay of the tail between $w=2$ and $w=3$ is not a violation of the bound, which is an upper bound; it may reflect the discretization of the Langevin step, which the script does not correct.

**C.6 Orders of magnitude.** With $\Lambda=1.088\times10^{-52}\ \text{m}^{-2}$ and $\ell_P^2=2.612\times10^{-70}\ \text{m}^2$, the de Sitter entropy is $S_{dS}/k_B=3\pi/(\Lambda\ell_P^2)=3.3\times10^{122}$ and the corresponding maximum number of anchored bits is $S_{dS}/(k_B\ln2)=4.8\times10^{122}$. The Landauer energy $k_BT\ln2$ is $2.871\times10^{-21}\ \text{J}$ at $300\ \text{K}$ and $2.608\times10^{-23}\ \text{J}$ at $2.725\ \text{K}$. A record of $10^6$ bits anchored at $300\ \text{K}$ must dissipate at least $2.871\times10^{-15}\ \text{J}$. The undoing bound $2^{-\Phi}$ is $10^{-3.0}$, $10^{-30.1}$, $10^{-301.0}$ and $10^{-301030}$ for $\Phi=10,100,1000,10^6$.

---

## **14. References**

Albert, D. Z. (2000). *Time and Chance*. Cambridge, MA: Harvard University Press.

Barbour, J. (2020). *The Janus Point: A New Theory of Time*. London: Bodley Head.

Barbour, J., Koslowski, T., & Mercati, F. (2014). Identification of a gravitational arrow of time. *Physical Review Letters*, 113(18), 181101.

Bennett, C. H. (1973). Logical reversibility of computation. *IBM Journal of Research and Development*, 17(6), 525–532.

Bennett, C. H. (1982). The thermodynamics of computation — a review. *International Journal of Theoretical Physics*, 21(12), 905–940.

Bérut, A., Arakelyan, A., Petrosyan, A., Ciliberto, S., Dillenschneider, R., & Lutz, E. (2012). Experimental verification of Landauer's principle linking information and thermodynamics. *Nature*, 483(7388), 187–189.

Boltzmann, L. (1897). Zu Hrn. Zermelos Abhandlung "Über die mechanische Erklärung irreversibler Vorgänge". *Annalen der Physik*, 60, 392–398.

Brown, A. R., Roberts, D. A., Susskind, L., Swingle, B., & Zhao, Y. (2016). Complexity equals action. *Physical Review Letters*, 116(19), 191301.

Brown, A. R., & Susskind, L. (2018). Second law of quantum complexity. *Physical Review D*, 97(8), 086015.

Brown, H. R., & Wallace, D. (2005). Solving the measurement problem: de Broglie–Bohm loses out to Everett. *Foundations of Physics*, 35(4), 517–540.

Carroll, S. M., & Chen, J. (2004). Spontaneous inflation and the origin of the arrow of time. arXiv:hep-th/0410270.

Connes, A., & Rovelli, C. (1994). Von Neumann algebra automorphisms and time-thermodynamics relation in generally covariant quantum theories. *Classical and Quantum Gravity*, 11(12), 2899–2917.

Crooks, G. E. (1999). Entropy production fluctuation theorem and the nonequilibrium work relation for free energy differences. *Physical Review E*, 60(3), 2721–2726.

Davies, P. C. W. (1977). *The Physics of Time Asymmetry*. London: Surrey University Press.

Dyson, L., Kleban, M., & Susskind, L. (2002). Disturbing implications of a cosmological constant. *Journal of High Energy Physics*, 2002(10), 011.

Earman, J. (2006). The "Past Hypothesis": Not even false. *Studies in History and Philosophy of Modern Physics*, 37(3), 399–430.

Ehrenfest, P., & Ehrenfest, T. (1907). Über zwei bekannte Einwände gegen das Boltzmannsche H-Theorem. *Physikalische Zeitschrift*, 8, 311–314.

Feynman, R. P. (1965). *The Character of Physical Law*. London: BBC.

Gell-Mann, M., & Hartle, J. B. (1993). Classical equations for quantum systems. *Physical Review D*, 47(8), 3345–3382.

Gibbons, G. W., & Hawking, S. W. (1977). Cosmological event horizons, thermodynamics, and particle creation. *Physical Review D*, 15(10), 2738–2751.

Goldstein, S., Lebowitz, J. L., Tumulka, R., & Zanghì, N. (2020). Gibbs and Boltzmann entropy in classical and quantum mechanics. In V. Allori (Ed.), *Statistical Mechanics and Scientific Explanation: Determinism, Indeterminism and Laws of Nature* (pp. 519–581). Singapore: World Scientific.

Griffiths, R. B. (1984). Consistent histories and the interpretation of quantum mechanics. *Journal of Statistical Physics*, 36(1–2), 219–272.

Haferkamp, J., Faist, P., Kothakonda, N. B. T., Eisert, J., & Yunger Halpern, N. (2022). Linear growth of quantum circuit complexity. *Nature Physics*, 18(5), 528–532.

Harlow, D., & Hayden, P. (2013). Quantum computation vs. firewalls. *Journal of High Energy Physics*, 2013(6), 85.

Hawking, S. W. (1985). Arrow of time in cosmology. *Physical Review D*, 32(10), 2489–2495.

Hayden, P., & Preskill, J. (2007). Black holes as mirrors: Quantum information in random subsystems. *Journal of High Energy Physics*, 2007(9), 120.

Jarzynski, C. (1997). Nonequilibrium equality for free energy differences. *Physical Review Letters*, 78(14), 2690–2693.

Jennings, D., & Rudolph, T. (2010). Entanglement and the thermodynamic arrow of time. *Physical Review E*, 81(6), 061130.

Jun, Y., Gavrilov, M., & Bechhoefer, J. (2014). High-precision test of Landauer's principle in a feedback trap. *Physical Review Letters*, 113(19), 190601.

Kac, M. (1947). On the notion of recurrence in discrete stochastic processes. *Bulletin of the American Mathematical Society*, 53(10), 1002–1010.

Landauer, R. (1961). Irreversibility and heat generation in the computing process. *IBM Journal of Research and Development*, 5(3), 183–191.

Lloyd, S. (2000). Ultimate physical limits to computation. *Nature*, 406(6799), 1047–1054.

Loewer, B. (2007). Counterfactuals and the second law. In H. Price & R. Corry (Eds.), *Causation, Physics, and the Constitution of Reality: Russell's Republic Revisited* (pp. 293–326). Oxford: Oxford University Press.

Loewer, B. (2012). Two accounts of laws and time. *Philosophical Studies*, 160(1), 115–137.

Maccone, L. (2009). Quantum solution to the arrow-of-time dilemma. *Physical Review Letters*, 103(8), 080401.

Marom, A. (2026a). *Beyond Particle Ontology: Bell Correlations, Non-Locality, and Vertical Coherence in Informational Monism* (IM-PHILPHYS-2026-BEL01). Monograph Series, Academia.edu / Zenodo.

Marom, A. (2026b). *Beyond the Frozen Universe: Quantum Time, Meta-Velocity, and the Multilevel Architecture of Temporality in Informational Monism*. Preprint Series, Academia.edu.

Marom, A. (2026c). *Beyond the Second Law of Quantum Complexity*. Preprint Series, Academia.edu.

Marom, A. (2026d). *Black Hole Information and the Uroboros Meta-Loop: Informational Conservation, Horizon Dynamics, and Systemic Closure within Informational Monism* (IM-PHILPHYS-2026-BH01). Monograph Series, Academia.edu / Zenodo.

Marom, A. (2026e). *Informational Monism: The Architecture of a Living Cosmos (Opus Magnum)*. Master Monograph, Zenodo / Academia.edu.

Marom, A. (2026f). *Memory in Informational Monism: Retained Constraint, Temporal Efficacy, and the Biophysics of Biological Retention*. Preprint Series, Academia.edu.

Marom, A. (2026g). *Quantum Measurement and the Holographic Monad: Observation, State Actualization, and Boundary Agency within Informational Monism* (IM-PHILPHYS-2026-QM01). Monograph Series, Academia.edu.

Marom, A. (2026h). *The Energetics of Meaning: Landauer's Erasure Bound and the Ges Operator*. Preprint Series, Academia.edu.

Marom, A. (2026i). *The Nature of Time: Trialogue of Science, Philosophy and Religion*. Zenodo. https://doi.org/10.5281/zenodo.22824728

Omnès, R. (1992). Consistent interpretations of quantum mechanics. *Reviews of Modern Physics*, 64(2), 339–382.

Page, D. N. (1985). Will entropy increase if the universe recollapses? *Physical Review D*, 32(10), 2496–2499.

Parrondo, J. M. R., Horowitz, J. M., & Sagawa, T. (2015). Thermodynamics of information. *Nature Physics*, 11(2), 131–139.

Penrose, R. (1979). Singularities and time-asymmetry. In S. W. Hawking & W. Israel (Eds.), *General Relativity: An Einstein Centenary Survey* (pp. 581–638). Cambridge: Cambridge University Press.

Poincaré, H. (1890). Sur le problème des trois corps et les équations de la dynamique. *Acta Mathematica*, 13, 1–270.

Price, H. (1996). *Time's Arrow and Archimedes' Point: New Directions for the Physics of Time*. New York: Oxford University Press.

Reichenbach, H. (1956). *The Direction of Time*. Berkeley: University of California Press.

Rideout, D. P., & Sorkin, R. D. (2000). Classical sequential growth dynamics for causal sets. *Physical Review D*, 61(2), 024002.

Rovelli, C. (1996). Relational quantum mechanics. *International Journal of Theoretical Physics*, 35(8), 1637–1678.

Rovelli, C. (2018). *The Order of Time*. London: Allen Lane.

Sagawa, T., & Ueda, M. (2009). Minimal energy cost for thermodynamic information processing: Measurement and information erasure. *Physical Review Letters*, 102(25), 250602.

Seifert, U. (2012). Stochastic thermodynamics, fluctuation theorems and molecular machines. *Reports on Progress in Physics*, 75(12), 126001.

Sklar, L. (1993). *Physics and Chance: Philosophical Issues in the Foundations of Statistical Mechanics*. Cambridge: Cambridge University Press.

Uffink, J. (2007). Compendium of the foundations of classical statistical physics. In J. Butterfield & J. Earman (Eds.), *Philosophy of Physics* (pp. 923–1074). Amsterdam: North-Holland.

Wallace, D. (2012). *The Emergent Multiverse: Quantum Theory according to the Everett Interpretation*. Oxford: Oxford University Press.

Wolpert, D. H. (1992). Memory systems, computation, and the second law of thermodynamics. *International Journal of Theoretical Physics*, 31(5), 743–785.

Wolpert, D. H. (2019). The stochastic thermodynamics of computation. *Journal of Physics A: Mathematical and Theoretical*, 52(19), 193001.

Zeh, H. D. (2007). *The Physical Basis of the Direction of Time* (5th ed.). Berlin: Springer.

Zurek, W. H. (2003). Decoherence, einselection, and the quantum origins of the classical. *Reviews of Modern Physics*, 75(3), 715–775.

Zurek, W. H. (2009). Quantum Darwinism. *Nature Physics*, 5(3), 181–188.
