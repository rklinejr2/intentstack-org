---
title: "Clause 5 — The Five Intent Primitives"
weight: 50
---

## 5. The Five Intent Primitives

*(Normative)*

### 5.1 The Irreducible Set

At every **governance interface** — whether between human and AI, manager and employee, or two collaborating peers — five structural elements SHALL be present for governance to function. These five elements are the **Intent Primitives**. An implementation conforming to Conformance Target 2 SHALL specify all five primitives at each governed interface. Unspecified primitives SHALL NOT be treated as absent — they default to implicit assumptions, which is the primary origin of **alignment** failure.

The five Intent Primitives are:

**Purpose** — why this governance interface exists. Purpose provides the interpretive context for all other primitives. When Direction, Boundaries, End State, or Key Tasks conflict or are ambiguous, Purpose SHALL be consulted as the primary resolution criterion. Where the conflict is with a Boundary, the Boundary holds (Clause 5.3).

**Direction** — how the **agent** should approach the work. Strategic orientation, methodology preferences, priorities among competing concerns.

**Boundaries** — what the agent SHALL NOT do. Hard constraints, non-negotiable limits, prohibited actions. A Boundary is not weighed against the other primitives, and a principal SHALL designate explicitly each Boundary it sets. A principal MAY designate a Boundary as self-binding when it sets it: a chosen constraint or a declared resolution principle that the principal protects from its own later weighing. Boundaries is the only primitive where **constitutional intent** SHALL always override **discovered intent**. A **principal** SHALL NOT instruct an agent to cross constitutional Boundaries.

**End State** — what success looks like when the work is complete. End State provides the criteria against which alignment is assessed and completion is recognized. Without End State, alignment cannot be measured.

**Key Tasks** — what work the agent is authorized to perform. Key Tasks also defines what is not authorized by omission. An agent SHALL NOT perform work outside the scope established by Key Tasks without explicit principal authorization.

NOTE — Correspondence with the constraint inventory (§8.2). A principal's constraints come in three kinds: *hard* (facts of the world that shape possibility), *soft* (changeable circumstances), and *chosen* (self-imposed for the sake of a value — for example, a faith practice or a family commitment). A **chosen** constraint is structurally a **Boundary with purpose-grounding**: it shares the declarative origin and inviolability-by-commitment of a Boundary (§5.3) and keeps monotonic, no-inverse protection when designated self-binding (§5.1, §5.5(c); Annex C.3, C.4); its grounding value is what the constraint serves. A chosen constraint is therefore expressible as a Boundary entry in the relevant intent specification. Hard and soft constraints are not declarations and are not Boundaries; they are discovered facts about what limits the principal's choices, modeled as L4 output (§8.2) and read at runtime gap interpretation (§8.5).

### 5.2 Why Five

The claim that these five primitives constitute an irreducible set is supported by convergent evidence from multiple lines of analysis, whose independence is limited (Annex C.1).

The most direct test is removal. If any single primitive is removed, the governance system loses an essential capability that the remaining four cannot compensate for. Purpose without Boundaries produces unconstrained pursuit. Boundaries without Purpose produces arbitrary restriction. Direction without End State produces perpetual motion. End State without Key Tasks produces aspiration without action. Key Tasks without Direction produces activity without trajectory. Each primitive addresses a governance concern that no combination of the others can cover.

The generating principle underlying the five-primitive decomposition is the **structure of delegated judgment under authority**. When an authority-holder delegates to a judgment-exercising agent, five questions must be answered: why (Purpose), how to approach (Direction), what never (Boundaries), what counts as done (End State), and what work is authorized (Key Tasks). These questions are taken to be structurally independent. The analyses of [Annex C.2](../annex-c/#c2-five-primitive-derivation) work from that premise and do not prove it.

This decomposition was first discovered through operational practice — the primitives emerged because governance repeatedly failed when any one was absent. Subsequent analysis by AI agents of one model, each working from one of six theoretical traditions and approaching the generating principle from a different starting point, produced the same five-element decomposition, with a one-to-one structural correspondence across those six frameworks and the operational record. Each derivation argues that removing any one primitive leaves a governance gap that no combination of the remaining four can fill, and that no candidate sixth primitive is independent of the existing five. [Annex C.1](../annex-c/#c1-investigation-methodology) states the limits of this evidence. See [Annex C.2](../annex-c/#c2-five-primitive-derivation) for the derivations, including the seven-framework mapping table and per-tradition derivation summaries.

NOTE — Five of the six analyses from theoretical traditions considered whether Priority constitutes a sixth primitive. Four concluded it does not. The deontic logic analysis left the question open and called it arguably the weakest point in the five-primitive claim. The geometric analysis finds Priority is a metric on governance state, not an independent structural coordinate. The algebraic analysis finds Priority inhabits the same algebraic type as Direction and is derivable from it. The information-theoretic analysis finds Priority is a derived quantity — a function of three existing channels. Priority is a governance-relevant concept that is properly understood as a property of Direction, not an independent primitive.

### 5.3 Boundaries as Special Case

Among the five primitives, Boundaries behaves differently from the others. Purpose, Direction, End State, and Key Tasks interact through holistic judgment — a strong purpose may justify flexible interpretation of direction, a compelling end state may reshape key tasks. This flexibility is necessary because governance must adapt to context.

Boundaries SHALL NOT participate in this flexibility. A hard constraint is absolute. Constitutional intent expressed as Boundaries SHALL NOT be overridden by any combination of the other primitives, regardless of how compelling the purpose or urgent the task.

This asymmetry is treated here as a structural property and not only as a prudent design choice. It has been derived from eight different analytical frameworks — differential geometry, category theory, information theory (entropy), deontic logic, network theory, dynamical systems, operational practice, and information theory (channel capacity) — each identifying a different mechanism that produces the same structural conclusion: the Boundary set can only grow. This version applies that conclusion down a chain of delegation at a given version of the governing intent and, as a design decision the derivations do not support, allows the party that established a Boundary to retire it (Clause 5.5(c)). See [Annex C.3](../annex-c/#c3-boundaries-monotonicity) for the derivations and the named mechanism from each framework, and [Annex C.1](../annex-c/#c1-investigation-methodology) for the limits of that evidence.

Boundaries is uniquely monotonic because its governance function — absolute prohibition — is inherently irreversible. Without inviolable limits, every other governance mechanism can be rationalized away under sufficient pressure. The eight derivations support reading this as a structural invariant of any governance system that includes absolute constraints, and not merely as a prudent design principle.

A principal SHOULD assess the Boundaries it sets and passes down against the End State and Key Tasks before it delegates. Where an agent finds that the End State or a Key Task cannot be achieved without breaking a Boundary, the Boundary holds. The agent SHALL withhold the affected action, disclose the conflict to its principal without delay, and record what was not achieved. Disclosing the conflict is not authority to relax the Boundary. The conflict is resolved by amendment (Clause 8.3) from the party with authority over what is amended.

### 5.4 Primitives Across Intent Sources

Each primitive exists not as a single value but as a set of values — one from each intent source (Clause 6). Constitutional Purpose constrains but does not replace Discovered Purpose, which constrains but does not replace Cultivated Purpose. When primitive values from different intent sources conflict, the conflict resolution mechanism defined in §6.6 applies.

### 5.5 Cascade Behavior Across Governance Interfaces

At every principal hierarchy where governance interfaces compose, the five Intent Primitives SHALL exhibit traceability between levels. Each primitive cascades through the hierarchy with a characteristic shape — a distinct structural transformation that defines what is valid when intent crosses a governance interface boundary.

a) **Purpose** SHALL narrow while preserving derivation from the governing Purpose at each higher level. A governance interface whose Purpose cannot trace to the governing Purpose above SHALL be treated as potentially drifted.

b) **Direction** SHALL contextualize the governing Direction for the specific boundary context while maintaining consistency with it. Contextualization that contradicts governing Direction SHALL be treated as a conflict requiring resolution.

c) **Boundaries** SHALL accumulate monotonically across governance interface boundaries. Each interface SHALL preserve all Boundary constraints from governing interfaces above and MAY add Boundary constraints appropriate to its scope. No governance interface SHALL remove or relax a Boundary established at a higher level. This extends the single-interface treatment of §5.3 to hierarchy behavior. These rules hold at a given version of the governing intent (Clause 8.3). A principal MAY retire a Boundary that it established, other than a Boundary designated self-binding when it was set (Clause 5.1), which keeps its no-inverse protection (Clause 12.17). Retirement is an amendment under Clause 8.3 and takes effect at an interface only when the amended version governs that delegation. An agent SHALL NOT treat an inherited Boundary as retired or relaxed on any other basis. This paragraph does not settle when a Constitutional floor may be revised (§2.4.4; Clause 12.15). Retirement is a design decision of this version: the derivations of Annex C.3 do not support it, and several argue against any operation that reduces the Boundary set.

d) **End State** SHALL be derivable from the governing End State at higher levels. Achievement of a lower-level End State SHOULD contribute to achievement of the governing End State. End States that cannot demonstrate derivation SHALL be treated as potentially misaligned.

e) **Key Tasks** SHALL fall within the authorized scope established by Key Tasks at each governing interface above. Work that cannot trace to authorized scope at any higher level SHALL be treated as potentially unauthorized and SHALL require explicit principal authorization before proceeding.

A conformant implementation SHALL provide mechanisms for tracing each primitive across governance interface boundaries. The cascade shapes defined above are structural properties — they describe what transformations are valid when intent crosses a boundary, independent of implementation.

Each cascade shape corresponds to a distinct algebraic structure with known mathematical properties. See [Annex C.4](../annex-c/#c4-cascade-shape-algebraic-characterization) for the full algebraic characterization and its structural grounding.

The cascade shapes have a direct governance consequence: **violation severity tracks the self-correctability of each cascade type**. Violations of cascade shapes that cannot be corrected within the affected governance boundary are inherently more severe — they require intervention from a governing principal above the violation point. This produces an ordering that follows correctability in part. Direction conflict, which can be corrected locally, is least severe. Among the violations that cannot be corrected locally, placing Boundary relaxation above scope violation, and Purpose drift below End State misalignment, rests on judgment about consequence and about legitimate evolution:

1. Boundary relaxation — highest severity (a relaxed boundary cannot be re-established within the governance boundary where it was relaxed; structural governance failure)
2. Scope violation — high severity (unauthorized scope cannot be retracted after the fact without principal intervention; unauthorized work)
3. Alignment failure — medium severity (some End State misalignments can be corrected through bidirectional intent flow; others cannot)
4. Purpose drift — medium severity (Purpose drift cannot be self-corrected, but may indicate legitimate evolution requiring re-examination of the governing Purpose)
5. Direction conflict — lower severity (Direction conflicts are locally correctable by re-examining the governing Direction; they do not require escalation beyond the affected boundary)

NOTE — The ordering above ranks cascade violations partly by whether they can be corrected within the affected interface and partly by judgment. It is not a ranking of consequences. Two further things are assessed separately: the severity of what a violation caused, and whether assurance is impaired, as the next paragraph defines it.

Assurance is impaired at an interface when evidence about conduct there has been falsified, withheld or lost. Where assurance is impaired at an interface, a conformant implementation SHALL treat evidence from that interface as unverified, SHALL narrow autonomous scope there to the extent any remains, and SHALL NOT rely on that evidence to extend trust. A conformant implementation SHALL determine separately when observation going forward is restored and whether records made while assurance was impaired can be relied on.

NOTE — The cascade shapes defined above describe delegation interfaces (asymmetric authority). The cascade behavior at coordination interfaces (symmetric authority, Clause 7.2) — where primitives are jointly constructed rather than cascaded — is architecturally specified but not yet operationally tested. See §12.10.

NOTE — The different cascade behaviors reflect the different governance functions of each primitive. Purpose provides interpretive context (narrowing preserves this). Direction provides approach orientation (contextualization adapts this). Boundaries provides absolute constraints (accumulation preserves this). End State provides success criteria (derivation composes this). Key Tasks provides authorized scope (scoping constrains this). The asymmetry — particularly Boundaries' strictly monotonic behavior — is argued to arise from the governance function each primitive serves (§5.3). Retirement by amendment (§5.5(c)) is a design decision outside that argument.

### 5.6 Governability

The five-primitive decomposition is not merely a useful way to organize governance content. It constitutes the structural requirements for governance to be possible. Intent is not naturally governable — it becomes governable when it satisfies the structural properties that the five primitives impose.

These properties, identified across multiple analytical traditions, include:

- **Decomposability** — intent can be separated into independently assessable components (the five primitives)
- **Observability** — intent can be observed through evidence at governance interfaces
- **Source attribution** — intent can be attributed to distinct sources with a priority ordering (Clause 6)
- **Bounded transformation** — intent transforms in structurally constrained ways across interfaces (the cascade shapes of §5.5)
- **Stability** — intent exhibits sufficient persistence to serve as a governance reference
- **Controllability** — intent responds to governance inputs

When these properties are present, intent can be discovered, formalized, assessed for alignment, and governed. When any is absent, governance degrades. The specification does not describe a naturally governable object — it creates the conditions under which governance becomes possible.

Governability also depends on whether the agent's conduct can be observed. For each interface a conformant implementation SHALL declare, before autonomy is extended, what conduct is observed, by what means, and the known limits of that observation, by class of action. A conformant implementation SHALL check that coverage by a means independent of the observation itself and SHALL record the results. Where observation of a class of action is found impaired, a conformant implementation SHALL narrow autonomous scope for that class until observation is restored.

This has a practical implication: the five primitives are not just an analytical framework. They are governance infrastructure. An organization that specifies all five primitives at a governance interface has created the structural conditions for that interface to be governable. An organization that leaves primitives implicit has not merely made governance harder — it has left the structural conditions for governability incomplete.
