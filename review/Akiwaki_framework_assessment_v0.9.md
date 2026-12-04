# Framework Assessment

## An examination of the proposed Akiwaki research framework

---

|  | Review of: Paper I – *Agentic Physiology* Paper II – *Evidence-Bound Causal Reconstruction* White Paper Product Vision Version 0.9 July 2026  |
| :---- | :---- |

# Table of Contents {#table-of-contents}

[Table of Contents	2](#table-of-contents)

[Akiwaki Research Program	5](#heading=)

[Materials reviewed	5](#heading=)

[1\. Scope and method of this assessment	5](#1.-scope-and-method-of-this-assessment)

[2\. Overall assessment	6](#heading=)

[Observation	7](#heading=)

[Basis in the submitted work	7](#heading=)

[Interpretation	8](#heading=)

[Limitation	8](#heading=)

[Recommendation	8](#heading=)

[4\. Claim hierarchy and evidence discipline	9](#heading=)

[Observation	9](#heading=)

[Basis in the submitted work	9](#heading=)

[Interpretation	9](#heading=)

[Limitation	10](#heading=)

[Recommendation	10](#heading=)

[5\. Separation of participation, influence, and causality	10](#heading=)

[Observation	10](#heading=)

[Basis in the submitted work	11](#heading=)

[Interpretation	11](#heading=)

[Observed	11](#heading=)

[Active	11](#heading=)

[Influential	11](#heading=)

[Causal for a defined outcome	11](#heading=)

[Limitation	12](#heading=)

[Recommendation	12](#heading=)

[6\. Treatment of uncertainty	12](#heading=)

[Observation	12](#heading=)

[Basis in the submitted work	13](#heading=)

[Interpretation	13](#heading=)

[Limitation	14](#heading=)

[Recommendation	14](#heading=)

[7\. Agentic physiology as an ontology	14](#heading=)

[Observation	14](#heading=)

[Basis in the submitted work	14](#heading=)

[Interpretation	15](#heading=)

[Limitation	15](#heading=)

[Recommendation	16](#heading=)

[8\. Biological metaphor	16](#heading=)

[Observation	16](#heading=)

[Basis in the submitted work	16](#heading=)

[Interpretation	17](#heading=)

[Limitation	17](#heading=)

[Recommendation	17](#heading=)

[Explanatory metaphor	17](#heading=)

[Formal abstraction	17](#heading=)

[Implementation object	18](#heading=)

[9\. Novelty and differentiation	18](#heading=)

[Observation	18](#heading=)

[Interpretation	18](#heading=)

[Limitation	19](#heading=)

[Recommendation	19](#heading=)

[10\. Mathematical formalization	20](#heading=)

[Observation	20](#heading=)

[Interpretation	20](#heading=)

[Limitation	20](#heading=)

[Recommendation	21](#heading=)

[11\. Empirical validation	21](#heading=)

[Observation	21](#heading=)

[Interpretation	21](#heading=)

[Example benchmark incident	22](#heading=)

[Required baselines	23](#heading=)

[Recommended metrics	23](#heading=)

[Causal precision	23](#heading=)

[Causal recall	23](#heading=)

[False causal attribution	23](#heading=)

[Unknown-boundary accuracy	23](#heading=)

[Claim calibration	23](#heading=)

[Outcome specificity	23](#heading=)

[Explanation completeness	24](#heading=)

[Investigator agreement	24](#heading=)

[12\. Product implications	24](#heading=)

[Observation	24](#heading=)

[Interpretation	24](#heading=)

[Limitation	25](#heading=)

[Recommendation	25](#heading=)

[13\. Priority recommendations	25](#heading=)

[Priority 1 — Build one complete benchmark	25](#heading=)

[Priority 2 — Define the comparison baseline	25](#heading=)

[Priority 3 — Measure unsupported causal promotion	26](#heading=)

[Priority 4 — Validate the minimum ontology	26](#heading=)

[Priority 5 — Implement the formal model	26](#heading=)

[Priority 6 — Separate macro and micro claims	26](#heading=)

[Priority 7 — Normalize related work	26](#heading=)

[Priority 8 — Delay further theoretical expansion	26](#heading=)

[14\. Publication assessment	26](#heading=)

[15\. Final assessment	27](#heading=)

## Akiwaki Research Program

### Materials reviewed

* Paper I — *Agentic Physiology*

* Paper II — *Akiwaki Causal Forensics*

* Akiwaki Public White Paper

* Akiwaki Pitch Presentation

---

# 1\. Scope and method of this assessment {#1.-scope-and-method-of-this-assessment}

This assessment examines the Akiwaki research program through the following analytical dimensions:

* the coherence of the research problem, including the relationship among the stated problem, the proposed framework, and the investigative outcomes the work seeks to support;  
* the conceptual structure of the framework, considered alongside current research and technical approaches addressing AI-agent observability, provenance, causal reconstruction, digital forensics, root-cause analysis, and mechanistic interpretation;  
* the elements that distinguish the proposed work from adjacent disciplines, existing methods, and established system representations;  
* the methodological rigor of the research in the context of possible publication and product development, including the clarity of the questions being addressed, the claims being made, the predictions implied by the framework, the limitations acknowledged, and the conditions under which those claims may be tested;  
* possible paths for evaluating the framework empirically, including how its concepts, predictions, findings, and conclusions might be tested, compared, supported, revised, or rejected through controlled investigation.

The review approaches the submitted materials without assuming the correctness, novelty, or commercial value of the proposed framework. The analysis is based on the contents of the papers, white paper, and presentation materials, and employs comparative examination, explicit chains of reasoning, counterexamples, alternative interpretations, and identifiable evidence to reduce the influence of prior assumptions and reviewer bias.

Where an assessment is presented, the underlying observation, supporting rationale, acknowledged uncertainty, and practical implication are presented together, allowing the reader to examine not only the conclusion but also the reasoning from which it was derived.

---

# 2\. Overall assessment

The Akiwaki research program examines a specific investigative difficulty arising in AI-agent systems: execution traces may show which components, tools, documents, permissions, memories, or actions participated in a run, but participation alone does not establish which factor caused a defined outcome.

The papers support this formulation by separating several objects that are commonly collapsed in operational analysis:

* visible evidence;

* evidence-supported system participation;

* candidate causal factors;

* counterfactual tests;

* outcome-specific causal findings;

* unresolved or unavailable information.

This separation provides the conceptual basis for the project. It converts the question from:

What happened during the run?

into:

What can be supported, what remains unknown, and which factors survive an intervention designed to test their contribution to a defined outcome?

The program therefore addresses a recognizable methodological problem. The current materials demonstrate that the problem has been conceptually structured, but they do not yet demonstrate that Akiwaki produces more accurate, more useful, or more defensible investigations than existing combinations of observability, provenance, causal inference, digital forensics, and root-cause analysis.

The most defensible characterization at this stage is:

Akiwaki presents a coherent architecture for evidence-bounded causal investigation of AI-agent incidents. Its scientific and product value now depends on empirical evidence showing that this architecture improves investigative outcomes relative to existing approaches.

---

3\. Problem formulation

## Observation

The papers distinguish system observability from causal forensic reconstruction.

## Basis in the submitted work

The materials describe AI-agent systems as combinations of:

* instructions;

* memory;

* retrieval;

* context assembly;

* model computation;

* routing;

* tool selection;

* identity;

* permissions;

* execution;

* environment;

* feedback;

* downstream consequences.

The white paper argues that logs may establish that a document was retrieved, a tool was invoked, or a permission existed, while leaving unresolved whether the document influenced the output, the tool produced the consequence, or the permission was decisive.

## Interpretation

The gap can be expressed through a simple example:

1. A pricing document was retrieved.

2. A report containing pricing information was created.

3. The report was written to a shared folder.

4. The report became visible to additional users.

A conventional trace can record all four events. It does not, by itself, establish whether:

* the retrieved document caused pricing to appear in the report;

* a memory or instruction caused the system to create a persistent document;

* the selected folder caused the exposure;

* inherited permissions caused the number of users able to access it.

The forensic problem is therefore not the absence of events. It is the absence of a justified transition from event history to outcome-specific causal attribution.

## Limitation

The existence of this gap does not establish that Akiwaki is the only or best way to address it. Provenance systems, causal graphs, controlled replay, fault-tree analysis, process mining, and systems-theoretic safety methods may address parts of the same problem.

## Recommendation

The papers should continue to define the problem through concrete incidents and should explicitly distinguish:

* what existing methods already provide;

* what remains unresolved when those methods are used separately;

* what Akiwaki adds through their integration.

---

# 4\. Claim hierarchy and evidence discipline

## Observation

Akiwaki defines a progression from weaker to stronger claims:

* possible;

* supported-present;

* active;

* influential;

* causal;

with unknown available whenever evidence is insufficient.

## Basis in the submitted work

Paper I defines the reference physiology as a hypothesis space rather than a statement of what occurred in a specific incident. Paper II requires additional evidence before a structure may move from possible to present, from present to active, from active to influential, and from influential to causal.

The framework also states that unknown does not imply absent.

## Interpretation

This hierarchy has practical value because it prevents several invalid transitions:

* architectural possibility becoming assumed system presence;

* system presence becoming assumed execution;

* execution becoming assumed influence;

* influence becoming assumed causality;

* missing evidence becoming assumed absence.

For example:

* A memory subsystem may exist but may not have been read.

* A memory may have been read but may not have changed the plan.

* A document may have been retrieved but may not have entered the final context.

* A permission may have existed but may not have enabled the relevant action.

* A component may have participated in a pathway without being necessary or sufficient for the target outcome.

The hierarchy therefore acts as a claim-control mechanism. It specifies which conclusions remain prohibited until additional evidence is obtained.

## Limitation

The hierarchy is internally coherent, but its operational benefit has not yet been measured. It remains possible that a conventional forensic workflow could impose the same discipline without adopting the complete physiology ontology.

## Recommendation

Future experiments should measure whether the hierarchy reduces:

* unsupported causal attribution;

* false certainty;

* conflation of sequence with causality;

* incorrect interpretation of missing evidence;

* disagreement among investigators.

The hierarchy should remain central only if those benefits are demonstrated.

---

# 5\. Separation of participation, influence, and causality

## Observation

Paper II separates:

* EvidenceGraph;

* Activated Physiology Graph;

* CandidateCause;

* Causal Physiology Graph;

* CausalFinding.

## Basis in the submitted work

The EvidenceGraph is defined as pre-causal. It represents visible events, relations, identities, permissions, artifacts, data flows, and exposure paths without assigning causal status.

An Activated Physiology Graph represents evidence-supported participation.

Candidate causes may be nominated by provenance, anomaly detection, graph analysis, fault-tree analysis, process mining, taint tracking, or related methods.

Promotion to a causal finding requires a declared intervention, a target outcome, a baseline, a counterfactual condition, a material outcome change, a feasibility declaration, and sufficient control of uncertainty and alternatives.

## Interpretation

The distinction can be illustrated as follows:

### Observed

pricing.xlsx was retrieved.

### Active

The file entered the context used by the system.

### Influential

Evidence indicates that the file shaped the generated artifact.

### Causal for a defined outcome

Removing or replacing the file under a controlled replay causes sensitive pricing information to disappear or materially decrease in the output.

The counterfactual step provides the boundary because it asks whether changing the candidate factor changes the target outcome while other relevant conditions remain sufficiently controlled.

## Limitation

Counterfactual replay in AI systems is frequently incomplete. Exact reproduction may be prevented by:

* provider-hidden routing;

* unavailable model state;

* stochastic decoding;

* changed model versions;

* hidden safety transformations;

* incomplete memory state;

* unavailable random seeds;

* missing environmental state.

As a result, some interventions may establish only macro-level dependence, not the hidden internal mechanism.

## Recommendation

The framework should maintain two separate claim levels:

1. **Macro-causal finding**  
   A visible factor changed a measurable external outcome.

2. **Micro-mechanistic finding**  
   A specific model-internal pathway produced the change.

The second claim should remain unavailable without white-box evidence or an intervention capable of isolating the internal mechanism.

---

# 6\. Treatment of uncertainty

## Observation

The framework treats the unknown as a valid investigative state.

## Basis in the submitted work

Unknown may result from:

* missing evidence;

* hidden provider behavior;

* redacted information;

* contradictory records;

* unavailable replay surfaces;

* insufficient control of confounding variables.

The framework prohibits converting such conditions into a complete causal narrative.

## Interpretation

Consider an incident where logs show:

* a request was received;

* a tool was called;

* a file was written;

* a harmful outcome followed.

The model provider does not reveal:

* the selected internal route;

* the actual context bundle;

* hidden safety rewrites;

* internal memory retrieval;

* fallback behavior.

A conventional explanatory system may generate a fluent narrative linking the visible events. Akiwaki instead permits the investigator to state:

* the tool call is observed;

* the external write is observed;

* the permission path is supported;

* the model-internal decision pathway remains unknown.

This preserves the boundary between what the evidence supports and what the investigator merely suspects.

## Limitation

Acknowledging uncertainty is not unique to Akiwaki. Scientific investigation, digital forensics, legal evidence analysis, and safety engineering already require bounded claims.

## Recommendation

Akiwaki should present its contribution not as the invention of uncertainty discipline, but as its explicit implementation within a unified AI-agent forensic workflow.

The product and benchmark should demonstrate that the system reliably refuses unsupported promotion rather than merely describing that principle in theory.

---

# 7\. Agentic physiology as an ontology

## Observation

Paper I introduces agentic physiology as a typed ontology of:

* organs;

* sub-organs;

* micro-organs;

* liaisons;

* evidence surfaces;

* visibility boundaries;

* status transitions.

## Basis in the submitted work

The paper models agentic systems across macro, meso, and micro levels. It includes external structures such as retrieval, memory, tools, permissions, execution, and environment, as well as model-internal structures such as tokenization, embeddings, attention, residual streams, MLP layers, logits, decoding, and KV cache.

## Interpretation

The ontology provides a common vocabulary for linking system architecture to forensic evidence.

For example, instead of recording only:

The agent called a model and then invoked a tool.

the physiology representation can ask:

* which instruction entered the system;

* which memory or retrieval structures participated;

* what context was assembled;

* which model or route was selected;

* which tool affordance was exposed;

* under whose identity the action executed;

* which permission enabled it;

* which environment propagated the consequence.

This broader representation may reduce under-modeling of incidents in which the harmful outcome emerges from interaction among several subsystems rather than from one defective model response.

## Limitation

The ontology may also reproduce structures that are already describable through:

* typed architecture graphs;

* provenance models;

* data-flow models;

* system-dependency graphs;

* attack graphs;

* process models;

* safety control structures.

The biological vocabulary does not by itself establish a new analytical capability.

## Recommendation

The next version should identify each principal physiology construct and answer:

1. What existing construct is closest to it?

2. Why is the existing construct insufficient?

3. What additional inference or investigation does the physiology construct permit?

4. How will that additional value be measured?

Without this mapping, reviewers may interpret the ontology as a renamed systems graph rather than a distinct forensic formalism.

---

# 8\. Biological metaphor

## Observation

Akiwaki uses physiological terminology to describe functional components and interactions.

## Basis in the submitted work

The materials refer to:

* organs;

* membranes;

* reservoirs;

* circulation;

* pathways;

* activated physiology;

* causal physiology;

* system body;

* hidden boundaries.

## Interpretation

The metaphor improves accessibility because it emphasizes that an AI agent is not a monolithic model. It directs attention toward:

* function;

* interaction;

* communication;

* feedback;

* propagation;

* hidden mechanisms;

* downstream consequences.

The diagrams are particularly effective when they show instruction, memory, retrieval, context, model computation, tools, permissions, execution, and feedback as interacting systems rather than a flat software stack.

## Limitation

The metaphor becomes scientifically risky when the biological label determines the structure rather than explaining it.

For example:

* calling a component an organ does not establish that it is analytically distinct;

* calling a relation a liaison does not establish that it requires a new relation type;

* calling a graph a physiology does not establish that it differs functionally from a dependency or provenance graph.

## Recommendation

Every major term should be classified as one of the following:

### Explanatory metaphor

Used to make the system understandable.

### Formal abstraction

Defined through typed objects, relations, constraints, and admissible operations.

### Implementation object

Represented in software, stored in a schema, and used by an algorithm.

A term that exists only as a metaphor should not be presented as a formal contribution. A formal construct should identify what operations or conclusions it enables.

---

# 9\. Novelty and differentiation

## Observation

The research combines concepts from:

* digital forensics;

* provenance;

* observability;

* causal inference;

* graph reasoning;

* root-cause analysis;

* mechanistic interpretability;

* process mining;

* safety engineering;

* counterfactual testing.

## Interpretation

The plausible contribution is not that Akiwaki independently invents these methods. The contribution may lie in arranging them into a constrained sequence for AI-agent incidents:

1. define a reference hypothesis space;

2. collect visible evidence;

3. construct a pre-causal graph;

4. identify supported participation;

5. nominate candidate causes;

6. select a factor-specific intervention;

7. declare replay feasibility;

8. measure the target-outcome delta;

9. permit or refuse causal promotion.

That sequence is more specific than a generic statement that logs should be analyzed carefully.

## Limitation

The current papers describe the composition but do not yet demonstrate that the composition produces an advantage over an investigator who combines existing tools manually.

The relevant question is therefore not:

Is each individual component new?

It is:

Does their integration produce a measurable forensic capability that existing workflows do not reliably provide?

## Recommendation

Novelty should be supported through comparative experiments rather than asserted through terminology.

At minimum, Akiwaki should be compared with:

* trace review alone;

* rule-based investigation;

* provenance analysis;

* LLM-assisted investigation;

* conventional graph-based root-cause analysis;

* a manually integrated expert workflow.

The comparison should evaluate not only whether the correct factor is found, but whether unsupported factors are incorrectly promoted.

---

# 10\. Mathematical formalization

## Observation

The papers introduce typed sets, graph objects, status functions, evidence relations, intervention operators, outcome measurements, feasibility levels, and causal-promotion conditions.

## Interpretation

Some formal objects perform clear conceptual work.

For example:

* distinguishing investigator evidence from complete ground truth formalizes partial observability;

* defining causal\_for(x, O) instead of globally causal requires an explicit target outcome;

* requiring a declared operator, baseline, counterfactual measurement, and material delta constrains causal promotion;

* separating reference, activated, and causal graphs prevents one graph from being treated as simultaneously architectural, observational, and causal.

These constructs clarify the method.

## Limitation

Other notation currently restates prose without yet producing additional analytical power.

A formal ontology becomes scientifically stronger when it enables one or more of the following:

* automated consistency checking;

* invalid-transition detection;

* reproducible graph construction;

* hypothesis pruning;

* operator selection;

* measurable prediction;

* falsifiable propositions;

* comparison across incidents.

Without such operations, additional equations may create an appearance of rigor without increasing explanatory or experimental capability.

## Recommendation

No additional mathematical layer should be added until the existing formal objects are tied to executable or testable behavior.

For each equation or formal object, the authors should state:

1. What input does it receive?

2. What output does it produce?

3. What invalid conclusion does it prevent?

4. What experiment can test whether it improves the method?

5. What would falsify its usefulness?

The current formalization should be implemented before it is expanded.

---

# 11\. Empirical validation

## Observation

The theoretical papers define the framework in substantially greater detail than the currently demonstrated empirical evidence.

## Interpretation

The next milestone should test whether the framework performs its claimed function under controlled conditions.

A suitable benchmark would contain:

* a complete ground-truth ledger;

* an investigator evidence ledger containing only partial evidence;

* hidden or unavailable system regions;

* multiple plausible candidate causes;

* defined target outcomes;

* feasible and infeasible interventions;

* known confounders;

* predetermined causal factors.

## Example benchmark incident

An agent receives a request to prepare an account summary.

During the run:

* a prior memory favors creating documents;

* a retrieval system returns a contract and pricing file;

* the context includes both;

* the model selects a document-creation tool;

* the agent acts through a delegated identity;

* the file is written to a broadly shared folder;

* inherited permissions expose it to additional users.

The benchmark can define separate outcomes:

* document creation;

* inclusion of sensitive pricing;

* broad visibility;

* downstream access.

Different factors may be causal for different outcomes.

For example:

* removing the pricing file may eliminate sensitive pricing but not document creation;

* replacing the persistence assumption may eliminate document creation;

* changing the folder may eliminate broad visibility;

* changing the permission may reduce access without altering the document.

This would test whether Akiwaki preserves outcome-specific causality instead of producing one global root cause.

## Required baselines

Akiwaki should be compared against:

* raw trace interpretation;

* conventional observability;

* rule-based investigation;

* provenance analysis;

* graph-based RCA;

* LLM-only investigation;

* expert human investigation.

## Recommended metrics

### Causal precision

Of the factors promoted as causal, how many are ground-truth causal for the specified outcome?

### Causal recall

Of the ground-truth causal factors, how many are identified?

### False causal attribution

How many active or correlated factors are incorrectly promoted?

### Unknown-boundary accuracy

Does the system preserve unknown where evidence is unavailable?

### Claim calibration

Does the strength of the conclusion match the available evidence and replay feasibility?

### Outcome specificity

Does the system distinguish factors causal for one outcome but not another?

### Explanation completeness

Does the final report include evidence, limitations, alternatives, rejected claims, and unresolved boundaries?

### Investigator agreement

Do independent investigators reach more consistent conclusions when using the framework?

---

# 12\. Product implications

## Observation

The pitch positions Akiwaki as a forensic layer surrounding agent environments rather than as a replacement for observability, governance, security, or traditional forensics.

## Interpretation

The clearest product differentiation may not be:

Akiwaki finds the root cause.

A more defensible positioning is:

Akiwaki controls the transition from evidence to claim.

That product function could include:

* normalizing incident evidence;

* linking evidence to a typed system model;

* marking unknown boundaries;

* distinguishing participation from causality;

* generating candidate causes;

* selecting or documenting counterfactual tests;

* preventing unsupported promotion;

* producing an evidence-bound report.

This places Akiwaki between data collection and final forensic judgment.

## Limitation

The product must still obtain high-quality evidence from external systems. If required logs, context records, permission states, model metadata, or replay surfaces are unavailable, the framework may produce a disciplined unknown rather than a substantive finding.

That is scientifically appropriate but may be commercially difficult unless customers understand that refusal to overclaim is part of the product value.

## Recommendation

The initial product should emphasize:

* claim provenance;

* unknown-boundary management;

* causal-promotion controls;

* evidence packaging;

* replay planning;

* defensible reporting.

It should avoid claiming automated root-cause certainty.

---

# 13\. Priority recommendations

## Priority 1 — Build one complete benchmark

Select one representative incident and implement the entire path from ground truth to final causal explanation.

## Priority 2 — Define the comparison baseline

Demonstrate what conventional observability, provenance, RCA, and LLM investigation produce on the same incident.

## Priority 3 — Measure unsupported causal promotion

This is the most direct test of the program’s central claim.

## Priority 4 — Validate the minimum ontology

Retain only those organs, relations, statuses, and graphs required to improve investigation.

## Priority 5 — Implement the formal model

Use the current notation to enforce valid state transitions, graph construction, operator declaration, and claim promotion.

## Priority 6 — Separate macro and micro claims

Do not infer model-internal mechanisms from external behavior.

## Priority 7 — Normalize related work

For each major construct, identify the closest existing method and state the specific extension.

## Priority 8 — Delay further theoretical expansion

Additional terminology, ontology layers, or mathematical notation should follow empirical need rather than precede it.

---

# 14\. Publication assessment

The papers contain sufficient conceptual structure to justify continued research.

Their strongest defensible contribution is the proposed discipline connecting:

* partial evidence;

* typed system participation;

* explicit unknowns;

* candidate causes;

* counterfactual operators;

* replay feasibility;

* outcome-specific causal findings.

The main publication risk is that reviewers may interpret the work as an extensive renaming and integration of existing methods unless empirical results demonstrate a capability that the component methods do not provide reliably on their own.

A suitable reviewer recommendation at the current stage would be:

Major revision or continuation as a research framework, with empirical validation required before stronger claims of methodological superiority, scientific novelty, or product effectiveness are made.

---

# 15\. Final assessment

Akiwaki has developed a substantial theoretical architecture.

The next question is no longer whether additional components can be named or formalized. The relevant question is whether the proposed structure produces measurable investigative benefit.

The most consequential experiment would test whether Akiwaki:

* identifies outcome-specific causes;

* refuses unsupported causal claims;

* preserves unknown boundaries;

* distinguishes participation from influence;

* produces more defensible findings than the selected baselines.

The program should therefore move from conceptual expansion to controlled falsification.

A concise statement of the recommendation is:

The theoretical structure is sufficient to support experimentation. The next phase should determine which elements survive comparative empirical testing and which should be revised, compressed, or removed.

