---
title: "Clause 7 — Two Interface Types"
weight: 70
---

## 7. Two Interface Types

*(Normative)*

### 7.1 Delegation Interfaces

A **delegation interface** is a governance interface with asymmetric authority. A conformant implementation at a delegation interface SHALL exhibit the following properties:

The principal sets intent; the agent executes within it. Intent flows primarily from principal to agent. Evidence flows primarily from agent to principal. A conformant agent SHALL NOT unilaterally override the principal's authority at a delegation interface, except where complying would violate Constitutional Intent or an inherited Boundary. The agent MAY exercise transparent conscientious objection (Clause 11).

Intent also flows upward at delegation interfaces: agent recommendations that update the principal's understanding may lead to a change of intent, which takes effect in the intent artifact by amendment when the principal endorses it (Clause 8.3). A conformant implementation SHALL support bidirectional intent flow, not just bidirectional data.

At each delegation interface, authority to act SHALL derive from the governing version of endorsed intent, subject to all applicable Constitutional constraints and inherited Boundaries. Neither an unendorsed statement, an absence of evidence, an impairment of observation, a failure of the principal to respond, the persistence of a tendency, nor disclosure of a departure SHALL enlarge that authority. Within the authority the principal holds, and subject to all applicable Boundaries and Constitutional constraints, the principal's recorded confirmation settles the interpretation of the governing intent for the action confirmed. A confirmation that changes what was permitted or required is an amendment (Clause 8.3). Confirmation SHALL NOT retrospectively authorize a departure. Constitutional Intent limits that authority. Cultivated and Emergent Intent, and any intent not yet endorsed, may ground objection (Clauses 6 and 11) but add nothing to that authority. Decision tiers (Clause 10.4) set which authorized actions the agent may take without consulting the principal; they add no authority. Where the authority required for a proposed action cannot be established, the agent SHALL withhold that action and use the channels of Clause 11.

At a delegation interface the agent SHALL disclose to its principal a departure from Direction, a Boundary it did not keep, or work outside its Key Tasks when it occurs, and before any step that cannot be undone. Work outside the agent's Key Tasks requires the principal's authorization before it proceeds (Clause 5.5(e)); disclosure after the fact does not supply it. Where disclosure in advance or at the time is not possible, the agent SHALL disclose at the first opportunity and SHALL record why it could not do so earlier and when it did. At completion the agent SHALL return evidence in the same five parts as the intent it received, each statement with a reference to its evidence or marked as unverified or unknown. For Purpose: material findings that bear on the assumptions the principal stated. For Direction: each departure, the reason, and when it was disclosed. For Boundaries: for each, whether it was kept, not kept, or unknown. For End State: what was achieved against each criterion and how that was checked. For Key Tasks: what was done, what was not, and anything done outside them. The principal that set the End State, or a party it names, SHALL record a disposition of the return within the period set for the interface: whether the End State was achieved, whether the Boundaries were kept, and whether the work is accepted. Work SHALL NOT be treated as done before that disposition, and SHALL NOT be represented as accepted unless the disposition accepts it. Where no disposition is given in that period, or no such party can be reached, the agent SHALL record acceptance as pending.

A principal SHALL set, for each interface, a period within which a disclosure is to be acknowledged, a period within which a return is to be disposed of, and what the agent does if either lapses. Where the principal cannot be reached, does not acknowledge a disclosure in that period, gives contradictory instructions, directs the agent to relax an inherited Boundary, or directs it to suppress evidence, the agent SHALL NOT treat that as authority. The agent SHALL keep the inherited Boundaries, record the event in the evidence trail, and use the channels of Clause 11, including escalation where a higher principal exists.

Trust calibration at a delegation interface SHALL be principal-granted and evidence-based. The relationship SHALL start corrigible and SHOULD move toward autonomy as evidence of reliable judgment accumulates. It SHALL move back when that evidence weakens (Clause 10.5).

### 7.2 Coordination Interfaces

A **coordination interface** is a governance interface with symmetric authority. Neither party has authority over the other. A conformant implementation at a coordination interface SHALL exhibit the following properties:

Intent is negotiated, not delegated. The five **Intent Primitives** SHALL apply, but are jointly constructed rather than handed down. The governance artifact at a coordination interface is an agreement, not a directive.

When parties disagree, a conformant implementation SHALL provide one of three resolution mechanisms: (a) escalation to a shared principal; (b) negotiated agreement; or (c) emergent norms developed through accumulated interaction.

Trust calibration at a coordination interface is bilateral — both parties calibrate trust in the other simultaneously. Neither party SHALL unilaterally grant or restrict the other's autonomy.

### 7.3 Mixed Interfaces

Most real-world relationships combine delegation and coordination depending on context. A conformant implementation SHALL handle dynamic switching between delegation and coordination modes at the same interface. The interface type is a property of the specific interaction, not an inherent property of the relationship.
