# Peer Review and Technical Assessment
## Akiwaki Research Program
### Review of:
- **Paper I – Agentic Physiology**

- **Paper II – Evidence-Bound Causal Reconstruction**

- **White Paper – Akiwaki Vision**

# Overall Assessment
The Akiwaki research program addresses a genuine and increasingly important problem: **how to conduct reliable forensic investigations of incidents involving autonomous AI agents without relying on unsupported explanations from the agents themselves.**

The distinction drawn among observability, governance, security, and forensic reconstruction is well-motivated. Existing observability platforms explain *what happened* from a systems perspective; Akiwaki attempts to answer *why a specific outcome occurred* while explicitly constraining the strength of any causal claim to the available evidence.

That objective is scientifically worthwhile and commercially relevant.

The framework demonstrates careful thought regarding epistemic discipline, particularly through its treatment of "**unknown"** as a legitimate investigative outcome rather than an error condition.

This principle represents one of the strongest aspects of the entire research program.

# Major Strengths
## 1. Correct Problem Definition
The research identifies a real gap.

Modern agentic systems combine:

- LLMs

- Retrieval

- Memory

- Tool invocation

- Permissions

- External APIs

- Long-running workflows

Traditional observability is insufficient for reconstructing causal responsibility.

This distinction is clearly articulated.

## 2. Evidence-Bound Reasoning
One of the strongest contributions is the insistence that claims remain proportional to available evidence.

The progression

Possible

↓

Supported

↓

Active

↓

Influential

↓

Causal

↓

Unknown

introduces an explicit epistemic hierarchy that discourages overclaiming.

This approach should continue to guide future research.

## 3. Separation Between Activation and Causality
Paper II correctly avoids equating:

- executed

- observed

- causal

Many existing RCA approaches implicitly assume that executed components caused the observed outcome.

The proposed counterfactual validation step provides an appropriate conceptual boundary.

## 4. Scientific Humility
The framework repeatedly acknowledges uncertainty.

Rather than attempting to maximize the number of explanations, it constrains what investigators may conclude.

Such an approach is uncommon in AI research and should remain central to the project.

# Areas Requiring Improvement
## 1. Novelty Must Be Demonstrated
The papers introduce a rich terminology:

- Agentic Physiology

- Organs

- Micro-organs

- Activated Physiology

- Causal Physiology

- Evidence Surfaces

- Liaisons

- etc.

Many concepts are useful.

However, reviewers will inevitably ask:

What capability becomes possible that existing provenance analysis, observability graphs, typed system graphs, and counterfactual reasoning cannot already provide?

At present, the answer is primarily conceptual rather than empirical.

Future work should focus on demonstrating this distinction experimentally.

## 2. Ontological Expansion
The framework currently introduces a considerable number of new entities and classifications.

There is a risk that the ontology grows faster than its empirical justification can keep up with.

Recommendation:

Experiments, rather than terminology, should determine which concepts warrant long-term preservation.

## 3. Biological Metaphor
The physiology metaphor is effective for communication.

However, care should be taken that biology remains an explanatory analogy rather than becoming the organizing principle of the formal model.

Future publications should clearly distinguish:

- metaphor

- formal abstraction

- implementation

## 4. Mathematics
The mathematical notation appropriately formalizes relationships and constraints.

However, additional mathematical complexity is unlikely to strengthen the work at this stage.

The priority should instead be on demonstrating that the current formalization improves the quality of investigations over existing approaches.

A measurable benefit should ultimately justify each mathematical construct.

# Validation
The next milestone should not be another theoretical paper.

Instead:

construct benchmark investigations where:

- complete ground truth exists;

- investigators receive only partial evidence;

- Akiwaki is compared against:

  - conventional observability,

  - rule-based investigation,

  - LLM-only investigation,

  - provenance analysis.

Evaluation metrics might include:

- causal precision;

- false causal attribution;

- uncertainty calibration;

- investigator agreement;

- explanation completeness.

# Product Perspective
From a product standpoint, the strongest opportunity may not be automated root-cause analysis.

Instead:

Akiwaki appears better positioned as an **evidence-governance layer** that constrains investigative claims based on available evidence.

This positioning differentiates the platform from conventional observability tools.

# Relationship to Existing Research
The framework intersects several existing disciplines:

- digital forensics;

- provenance systems;

- causal inference;

- observability;

- graph reasoning;

- AI governance;

- mechanistic interpretability.

The value of Akiwaki is unlikely to come from replacing these areas.

Rather, it may emerge from integrating them into a coherent forensic methodology specifically designed for autonomous AI-agent systems.

That integration should become one of the central arguments of future publications.

# Recommendations
Priority should be:

1. Expand empirical validation.

2. Benchmark against existing approaches.

3. Demonstrate measurable reduction in unsupported causal claims.

4. Resist further expansion of the ontology until validated.

5. Preserve the current emphasis on evidence-bound reasoning.

It is not recommended to develop additional theoretical constructs until the existing framework has been thoroughly evaluated through controlled experiments.

# ---
# [PERSONAL NOTE – DO NOT INCLUDE IN FINAL]Overall Recommendation
## A personal note: I deliberately wrote this as if I were an external reviewer rather than a collaborator.
I did **not** optimize it to make Nour happy. I optimized it to be useful. If I had to summarize the entire review in one sentence, it would be:

**"You have built enough theory. Now let the experiments decide what survives. "**Knowing both our work, I think that's exactly the kind of feedback he'd find valuable. It is respectful, technically grounded, and it neither inflates the novelty nor dismisses the contribution. It also gives him a clear roadmap for turning an interesting research program into a stronger scientific and engineering one.

The project addresses a legitimate research problem and proposes a thoughtful conceptual framework. Its greatest strengths lie in:

-   disciplined reasoning,   explicit uncertainty,

-   evidence-bound causal reconstruction. 

The principal challenge moving forward is not expanding the theory but demonstrating, through rigorous experimentation, that the framework provides measurable advantages over current forensic and observability approaches.

At its current stage, I would characterize the work as:

**This work represents a promising architectural and methodological contribution that requires substantial empirical validation before stronger scientific claims can be made.**

**[END PERSONAL NOTE]**

**---**


