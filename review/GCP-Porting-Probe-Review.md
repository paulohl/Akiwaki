# GCP Porting Probe — Appendix A Review and Expansion
## Verdict: feasible, but not as sketched

The direction is sound: a containerised PyTorch control plane can be ported to Vertex AI / GKE, and Gemma is the natural GCP-native replacement for a SageMaker/PyTorch LLM layer. But the attached draft overstates context, understates the CUDA→TPU/XLA port, and its two code listings are not yet a control plane. Listing 1 is a substring filter, not a policy gate. Listing 2 deploys to an NVIDIA T4 GPU, not a TPU — so the draft simultaneously claims “TPU v5p hardware compilation” and provisions CUDA hardware. Fix that contradiction first; readers will catch it immediately.

## 1. Corrections to the draft (do not publish as-is)

### 1.1 “Gemini’s 2-million+ token context window”
Attribute the long context to the right model. Gemma 3 supports 128K tokens (32K for 1B), not 2M+ [Gemma 3 Technical Report, arXiv:2503.19786]. Gemini 2.5 Pro is the 1M-token model (2M in preview in some listings) [Google Cloud Blog, Gemini 2.5 on Vertex AI; Requesty/ComputeComparison summaries]. So the correct probe framing is:
- **Open-weight / self-hosted path:** Gemma 3, 128K context, 5:1 local/global attention, 1024-token local sliding window [Gemma 3 Technical Report].
- **Managed frontier path:** Gemini 2.5 Pro via Vertex AI, 1M-token context [Google Cloud Blog].
Do not conflate them. The 128K limit changes the “massive multimodal context ingestion” claim: it is large, but it is not a whole-corpus context. For >128K, the probe needs chunking, retrieval, or Gemini — and that choice is itself a control-plane decision.

### 1.2 TPU vs GPU in Listing 2
Listing 2 uses `accelerator_type="NVIDIA_TESLA_T4"`. That is a GPU deployment. A TPU deployment must use a TPU VM / TPU machine type, and Vertex AI TPU training supports TPU v2/v3/v5e/v6e with framework constraints (e.g. TPU v5e: JAX 0.4.6+, TensorFlow 2.15+, PyTorch 2.1+; v6e: PyTorch 2.1+ via PJRT) [Google Cloud, Training with TPU accelerators]. For custom training on a TPU VM, Vertex requires a single worker pool with one replica in the documented configuration [Google Cloud, Configure compute resources for custom training]. Either (a) rewrite Listing 2 as a true TPU CustomJob, or (b) be explicit: “Phase 1 validates the gate on GPU; Phase 2 ports to TPU.” Do not claim both at once.

### 1.3 `app.py` is not a policy gate
The draft’s `SecurityPolicyGate.validate()` does `inference_result.lower()` substring matching and requires the word “action”. That fails the book’s own invariants:
- No typed schema: it assumes a string, not a structured action object.
- No policy language: allow/deny rules, roles, tool scopes, rate limits, or state-transition table.
- No determinism guarantee: substring matching is bypassable by paraphrase, encoding, or case tricks (the `.lower()` helps only the trivial case).
- No audit hook: a rejected action is not logged with principal, policy version, input hash, or reason code.
A publishable gate needs: (1) Pydantic/JSON-Schema validation, (2) a declarative policy table, (3) a deterministic decision + reason, (4) an append-only audit event. See §5 for a corrected skeleton.

### 1.4 “BigQuery Omni” as the audit layer
BigQuery Omni is for querying data across clouds (AWS S3 / Azure Blob) without moving it [Google Cloud / BigQuery Omni summaries]. That is a real capability, but it is not the audit mechanism. The audit mechanism is: Cloud Audit Logs (Admin Activity always on; Data Access must be explicitly enabled) + Vertex AI request-response logging to BigQuery (sampling rate, BigQuery destination, OTel) [Google Cloud, Vertex AI audit logging; Google Cloud, Log requests and responses]. In the book, say: “Audit = Cloud Audit Logs + request-response logs exported to BigQuery; Omni is the optional cross-cloud query path for those logs.”

### 1.5 “Apigee API Proxy” as the policy layer
Apigee can sit in front of Vertex AI / Gemini / self-hosted endpoints and apply identity, token quotas, safety checks, caching, and cost controls [Google Cloud, Apigee; Apigee semantic-caching policies]. That is a defensible Layer-3 choice — but Apigee does not understand the *semantic* policy (which tool, which state transition, which principal may do what). Apigee enforces transport/API policy; the in-container gate enforces cognitive/control policy. Keep both, and say which one owns what, or the architecture collapses into “the proxy does everything.”

## 2. Theoretical foundations the probe must add

### 2.1 Transformer: the invariant that ports unchanged
Scaled dot-product attention is substrate-independent:
Attention(Q,K,V) = softmax(Q K^T / sqrt(d_k)) V
where Q,K,V are learned projections and d_k is key width [Vaswani et al., 2017, “Attention Is All You Need,” arXiv:1706.03762; Hugging Face / standard derivations]. The scaling by sqrt(d_k) keeps dot-product variance near 1 so softmax does not saturate. This is the first invariant to state explicitly: the *math* ports; the *kernel, sharding, and numerics* do not. That is the whole point of a substrate-divergence appendix.

Gemma 3’s concrete instantiation: decoder-only Transformer, Grouped-Query Attention (GQA), pre-norm + post-norm with RMSNorm, QK-norm replacing Gemma 2 soft-capping, 5 local sliding-window layers (1024-token span) per 1 global layer, RoPE base frequency raised from 10k to 1M on global layers [Gemma 3 Technical Report]. Consequence for the control plane: KV-cache growth is the binding constraint on long-context inference, and the 5:1 design is what makes 128K feasible. A probe must therefore measure KV-cache bytes vs context length, not just tokens/sec.

### 2.2 Diffusion: forward / reverse, and what “quantized diffusion” means
DDPM forward (noising) process, Markov chain of Gaussian transitions:
q(x_t | x_{t-1}) = N(x_t; sqrt(1-beta_t) x_{t-1}, beta_t I)
Closed form: x_t = sqrt(alpha_bar_t) x_0 + sqrt(1-alpha_bar_t) epsilon, epsilon ~ N(0,I)
Reverse (generative) process, learned:
p_theta(x_{t-1} | x_t) = N(x_{t-1}; mu_theta(x_t,t), Sigma_theta(x_t,t))
Sampler step: x_{t-1} = (1/sqrt(alpha_t)) (x_t - (beta_t / sqrt(1-alpha_bar_t)) epsilon_pred) + sqrt(beta_t) z
[Ho et al., 2020, DDPM, arXiv:2006.11239; standard DDPM derivations.]
For the probe, the control-plane question is not “can diffusion run on GCP” (it can) but: (a) where does the scheduler live (Diffusers on TPU/GPU), (b) how is the epsilon-prediction error bounded after quantization, and (c) how many reverse steps can the latency budget afford? The draft’s equation (4) — || f(x;W) - f(x;W_q) || <= epsilon — is a *requirement*, not a result. The probe must define how epsilon is measured (per-layer, per-step, end-to-end), on what calibration set, and with what acceptance threshold.

### 2.3 Preference alignment: RLHF → DPO
DPO loss (Rafailov et al., 2023, arXiv:2305.18290):
L_DPO = -E_{(x,y_w,y_l)} [ log sigma( beta * log(pi_theta(y_w|x)/pi_ref(y_w|x)) - beta * log(pi_theta(y_l|x)/pi_ref(y_l|x)) ) ]
where y_w = chosen, y_l = rejected, pi_ref = SFT reference, beta = temperature [Hugging Face, DPO; Rafailov et al.].
Why this matters for GCP: DPO removes the separate reward model + PPO loop, so the GCP training pipeline is *simpler* than classic RLHF — one trainer (TRL DPOTrainer), one preference dataset (prompt/chosen/rejected), beta in [0.1, 0.5], LR ~5e-7 to 5e-6 [Hugging Face, DPO]. But DPO still needs a held-out preference evaluation and a KL-to-reference check; otherwise the policy drifts. The probe should name the evaluation: win-rate vs reference on held-out pairs + a safety/capability regression suite. Gemma 3’s own post-training used distillation + RL finetuning (BOND/WARM/WARP variants) [Gemma 3 Technical Report, §3] — cite that as evidence that GCP-native alignment is not just DPO-or-nothing, but that DPO is the practical reader path.

### 2.4 Quantization: the error bound the draft asserts but never proves
Uniform quantization: w_q = round(w / s) * s, per-value rounding error <= s/2; clipping error = |x| - clip for |x| > clip. Calibration = choosing clip/scale to trade rounding vs clipping error. The failure mode that matters for LLMs: a small set of outlier activation channels (20–100x median) can dominate per-tensor INT8 error and collapse effective bits for everything else [LLM.int8(), Dettmers et al., 2022; INT8 calibration literature]. Gemma 3’s own answer: Quantization-Aware Training (QAT) for ~5,000 steps, with per-channel int4, per-block int4, and switched FP8 variants; 27B goes from 54.0 GB (bf16) to 14.1 GB (int4) weights, 72.7 GB → 32.8 GB with 32K KV cache [Gemma 3 Technical Report, §2.3, Table 3].
Probe rule: never publish “INT8 is fine” without (a) calibration set description, (b) per-layer error table, (c) end-to-end task delta vs bf16, (d) latency/throughput gain. The draft’s epsilon must be instantiated as e.g. “max per-layer output drift <= X on calibration set Y, end-to-end accuracy delta <= Z.”

## 3. Architecture deep dive: AWS → GCP translation (corrected Table 1)

| Agentic Layer | AWS Baseline (Ch. 10/11) | GCP Target — corrected | What actually changes |
|---|---|---|---|
| 1. Inference | SageMaker Endpoint / PyTorch INT8 | Vertex AI Endpoint (custom container) on GPU *or* GKE + Gemma (open-weight) | Container contract changes: Vertex requires HTTP server on 0.0.0.0, AIP_HTTP_PORT (default 8080), health/predict routes [Google Cloud, Custom container requirements; Use a custom container for inference]. SageMaker’s inference toolkit conventions do not transfer verbatim. |
| 2. Reasoning | SageMaker Endpoint + distilled LLM | Gemma 3 (4B/12B/27B) via Vertex custom container, or Gemini 2.5 Pro via Vertex API | Model choice is a governance choice: self-hosted Gemma = you own weights, quantization, and gate; Gemini API = you own prompt/policy, Google owns weights. Do not mix them in one row. |
| 3. Policy (pi) | EventBridge + Lambda Policy Gate | Apigee API Proxy (transport/API policy) + in-container deterministic gate (cognitive policy) | Split ownership explicitly. Apigee: identity, quotas, caching, cost [Google Cloud, Apigee]. In-container gate: schema, state transitions, tool allow-list. |
| 4. Execution (u) | Step Functions + Lambda | Vertex AI Pipelines (KFP/TFX) + GKE Jobs / Cloud Run Jobs | Vertex Pipelines is Kubeflow-based, with ML Metadata lineage (inputs/outputs/params captured) [Google Cloud, AI/ML reliability; Vertex Pipelines overviews]. Step Functions state machines must be re-expressed as KFP DAGs — not a rename. |
| 5. Audit | CloudTrail / CloudWatch | Cloud Audit Logs + Vertex request-response logs → BigQuery | Data Access audit logs are disabled by default and must be explicitly enabled; Admin Activity always on [Google Cloud, Vertex AI audit logging]. Request-response logging is sampled (sampling_rate 0–1) and written to BigQuery, with 10 MB row limit noted in docs [Google Cloud, Request-response logging]. BigQuery Omni is the cross-cloud query option, not the log store. |

Additional GCP-native pieces the draft omits:
- **Model Registry + traffic split:** Vertex Model Registry tracks versions; Endpoints support traffic splitting for canary/A-B and rollback by shifting traffic weights [Vertex Model Registry / Endpoint traffic-split docs; Hugging Face Vertex deployment guide]. This is the GCP equivalent of the book’s “registry/rollback semantics” invariant — name it.
- **IAM / Workload Identity:** GCP IAM + service accounts + GKE Workload Identity replace AWS IAM roles. Least-privilege boundaries must be re-drawn per service account (training SA ≠ serving SA ≠ pipeline SA). Vertex TPU training supports a custom service account [Google Cloud, Training with TPU accelerators].
- **Vertex AI Pipelines + Metadata:** lineage is automatic if you use Pipelines + Metadata Store; it is *not* automatic if you run ad-hoc GKE Jobs. The probe must choose one and say why.

## 4. The CUDA → TPU port: the hardest part, and the draft’s biggest gap

PyTorch on TPU historically meant PyTorch/XLA (torch_xla): `xla_spawn.py --num_cores 8`, XLA graph compilation, PJRT runtime [Hugging Face, Train with a script; Google Cloud, TPU training]. As of Oct 2026, **TorchTPU** is the newer native PyTorch backend: porting is framed as changing `.to("cuda")` to `.to("tpu")`, with Hugging Face Transformers/Diffusers/Kernels support [Hugging Face / TorchTPU announcements, Oct 2026; PyTorch Conference 2026]. Treat TorchTPU as *promising but new* — the probe must pin a version and test it, not assume it.
What still does NOT port by changing one line:
- Dynamic shapes / data-dependent control flow break XLA compilation; TPU prefers static shapes, padding, and bucketing.
- Custom CUDA kernels / `torch.cuda.*` calls / CUDA graphs have no TPU equivalent and must be replaced.
- Distributed strategy changes: FSDP / DDP on GPU → XLA SPMD / GSPMD-style sharding on TPU; Gemma 3 training used ZeRO-3 optimizer sharding + Pathways + GSPMD + MegaScale XLA [Gemma 3 Technical Report, §2.4].
- Numerical behaviour: bf16 on TPU vs fp16/int8 on GPU will differ; the probe must report max drift, not assume bit-identical outputs.
Probe recommendation: Phase 1 = GPU parity (Vertex custom container, same PyTorch code, same weights, same gate). Phase 2 = TPU port (TorchTPU or torch_xla, static shapes, sharding, re-measured latency/accuracy). Publish both tables; do not claim TPU results from GPU runs.

## 5. Corrected policy-gate skeleton (replaces Listing 1)

Design, not just code:
- **Input:** typed `ActionRequest { principal, tool, args (JSON Schema), state_before, policy_version, request_id }`.
- **Policy:** declarative table, e.g. `ALLOW: {principal_role: analyst, tool: read_only_search, state: any}`; `DENY: {tool: execute, state: untrusted_input}`; `REQUIRE_APPROVAL: {tool: write, state: production}`.
- **Decision:** deterministic function `decide(request, policy, state) -> {allow|deny|require_approval, reason_code, policy_version}`. No substring matching, no LLM in the decision path.
- **Audit:** on every decision, emit `{request_id, principal, tool, decision, reason_code, policy_version, input_hash, timestamp}` to Cloud Logging / BigQuery.
- **Health:** Vertex requires a health route; the draft’s `/healthz` is fine, but it must be a *liveness* check (process up, model loaded flag), not a policy check. Keep `/predict` as the only policy-enforced route.

Minimal FastAPI shape (for the book, not a production system):
```python
from fastapi import FastAPI, Request
from pydantic import BaseModel, Field
import hashlib, json, os

app = FastAPI()
POLICY_VERSION = os.getenv("POLICY_VERSION", "v1")
# Declarative policy: (role, tool) -> decision. Extend with state conditions.
POLICY = {("analyst", "search"): "allow", ("analyst", "execute"): "deny"}

class ActionRequest(BaseModel):
    principal_role: str
    tool: str
    args: dict = Field(default_factory=dict)
    state: str = "unknown"

def decide(req: ActionRequest):
    decision = POLICY.get((req.principal_role, req.tool), "deny")
    reason = "policy_table_match" if (req.principal_role, req.tool) in POLICY else "default_deny"
    return {"decision": decision, "reason_code": reason, "policy_version": POLICY_VERSION}

@app.get("/healthz")
async def healthz():
    return {"status": "healthy", "policy_version": POLICY_VERSION}

@app.post("/predict")
async def predict(req: ActionRequest):
    d = decide(req)
    audit = {**d, "principal_role": req.principal_role, "tool": req.tool,
             "input_hash": hashlib.sha256(json.dumps(req.args, sort_keys=True).encode()).hexdigest()}
    # TODO: emit `audit` to Cloud Logging / BigQuery (do not just print in prod)
    print(audit)
    if d["decision"] != "allow":
        return {"predictions": [{"error": "Policy_violation_detected", "status": d["decision"], "reason": d["reason_code"]}]}
    return {"predictions": [{"status": "allowed", "tool": req.tool}]}
```
This is still a *skeleton* — the book must add JSON-Schema validation per tool, state-transition checks, and a real audit sink — but it is already strictly stronger than substring matching: typed input, default-deny, reason codes, policy versioning, input hashing.

## 6. Practical go-dos for the reader (the “actual go dos” the draft lacks)

### Go-do 0 — Pin versions before any claim
Pin: Python, PyTorch, Transformers/Diffusers/TRL, TorchTPU or torch_xla, CUDA (Phase 1) / TPU type (Phase 2), Gemma checkpoint + revision, policy version. Record them in the Model Registry / Metadata Store. Without this, no result is reproducible.

### Go-do 1 — Build the GPU parity container
1. Dockerfile: `FROM python:3.10`, install pinned PyTorch + FastAPI + Pydantic, copy corrected gate + model loader.
2. Serve on `0.0.0.0:$AIP_HTTP_PORT` (default 8080), `GET /healthz`, `POST /predict` [Google Cloud, Custom container requirements].
3. Push to Artifact Registry (digest-pinned, not `:latest`).
4. `gcloud ai models upload --container-image-uri=... --container-health-route=/healthz --container-predict-route=/predict` [Google Cloud, Use a custom container for inference].
5. Deploy to Vertex Endpoint with a traffic split (e.g. 100% to v1, keep v0 for rollback).

### Go-do 2 — Wire audit before first real inference
1. Enable Data Access audit logs for Vertex AI (explicitly; they are off by default) [Google Cloud, Vertex AI audit logging].
2. Enable request-response logging to BigQuery with `sampling_rate=1.0` for the probe, then lower it for cost [Google Cloud, Request-response logging].
3. Verify: one `/predict` call → one Cloud Audit Logs entry + one BigQuery row + one gate audit event with matching `request_id`. If any of the three is missing, the control plane is not yet proven.

### Go-do 3 — Run the quantization experiment
1. Baseline: Gemma 3 (choose 4B for the probe) in bf16, on GPU, on a fixed calibration + evaluation set.
2. Quantized: same checkpoint via QAT / int4 / FP8 path (or post-training int8 with per-channel scales), same sets.
3. Report: weights GB, KV-cache GB at 32K, latency (p50/p95), throughput, per-layer drift, end-to-end task delta. Compare to Gemma 3 Table 3 as a sanity check [Gemma 3 Technical Report, Table 3].
4. Acceptance: pre-declared epsilon (e.g. “task delta <= 2 pts, p95 latency <= X ms”). No post-hoc “looks fine.”

### Go-do 4 — Run the DPO alignment experiment
1. Build a small preference set (prompt/chosen/rejected), ≥1,000 pairs, with annotation guidelines [Hugging Face, DPO].
2. Train with TRL DPOTrainer, beta=0.1, LR ~5e-7, 1 epoch, held-out split.
3. Evaluate: win-rate vs SFT reference on held-out pairs + safety/capability regression suite. Report beta, LR, dataset size, and drift from reference.

### Go-do 5 — Port to TPU (Phase 2, separate chapter/section)
1. Provision TPU VM (v5e/v6e) in a supported region; set `PJRT_DEVICE=TPU` / PJRT runtime as documented [Google Cloud, Training with TPU accelerators].
2. Replace CUDA-specific code; fix static shapes; test TorchTPU (pinned version) vs torch_xla on a tiny model first.
3. Re-run Go-dos 2–4 on TPU. Publish a *separate* TPU table. Do not merge GPU and TPU numbers.

### Go-do 6 — Test rollback, not just deploy
1. Deploy v2 to Endpoint with 90/10 traffic split (v1/v2).
2. Inject a failing policy test (deny case) → verify v2 is blocked and audit shows it.
3. Shift traffic back to 100% v1. Measure time-to-rollback. If rollback is not rehearsed, it is not a control-plane invariant.

### Go-do 7 — Failure-mode checklist (publish this)
- Gate bypass via paraphrase/encoding → mitigated by typed schema + default-deny, not substring matching.
- Quantization drift on outlier channels → mitigated by per-channel/block scales + calibration + QAT.
- XLA recompilation on dynamic shapes → mitigated by static shapes / bucketing.
- Audit gaps (Data Access logs off, sampling <1.0) → mitigated by Go-do 2 verification.
- Context overflow (>128K on Gemma) → mitigated by chunking/retrieval or Gemini path; never by silently truncating.
- Cost surprise (always-on Endpoint) → mitigated by scaling to zero / scheduled endpoints for the probe, and by Apigee quotas.

## 7. What to keep, cut, and add before publication

**Keep:** the five invariants (container discipline, substrate stability, registry/rollback, governance/identity, agentic orchestration); the 5-layer table structure; the “model is not the destination, control plane is” thesis.
**Cut / fix:** the 2M+ Gemma context claim; the T4-as-TPU listing; the substring gate; “BigQuery Omni = audit” phrasing; any sentence that claims TPU results without a TPU run.
**Add:** §2 math (attention, DDPM, DPO, quantization bound); §3 corrected table; §5 corrected gate; §6 go-dos with acceptance thresholds; a reproducibility appendix (pinned versions, calibration/eval sets, traffic-split/rollback log).

## References (for citation in the book)

[1] P. H. Leocadio, *Thinking Cybersecurity: Cognitive Control Planes and Autonomous Defense Systems*, Academic Press / Industrial AI Series, Ch. 10 & 11, 2026. — Canonical control plane (Ch. 10/11) being ported. (User-provided; Amazon listing: https://www.amazon.com/dp/1036483274)
[2] P. H. Leocadio, *Mastering NLP with Hugging Face* [applied methods layer], Amazon: https://www.amazon.com/dp/9365893186 — Diffusion / transformers / RL methods layer. (User-provided)
[3] P. H. Leocadio, *The Latent Cognition Trilogy*, Amazon: https://www.amazon.com/dp/B0HR1BSR5Y — Theoretical framework underneath. (User-provided)
[4] Gemma Team, Google DeepMind, “Gemma 3 Technical Report,” arXiv:2503.19786, 2025. https://arxiv.org/html/2503.19786v1 — Gemma 3 architecture (GQA, RMSNorm, QK-norm, 5:1 local/global, 1024 sliding window, RoPE 10k→1M), 128K context (32K for 1B), distillation, QAT (per-channel int4 / per-block int4 / switched FP8), Table 3 memory, TPUv4/v5e/v5p training, ZeRO-3 + Pathways + GSPMD + MegaScale XLA, post-training BOND/WARM/WARP.
[5] Vaswani et al., “Attention Is All You Need,” NeurIPS 2017, arXiv:1706.03762 — Scaled dot-product attention: softmax(QK^T/sqrt(d_k))V.
[6] Ho et al., “Denoising Diffusion Probabilistic Models,” NeurIPS 2020, arXiv:2006.11239 — DDPM forward/reverse, sampler step.
[7] Rafailov et al., “Direct Preference Optimization,” NeurIPS 2023, arXiv:2305.18290 — DPO loss, Bradley-Terry reparameterization.
[8] Hugging Face, “Direct Preference Optimization (DPO),” Smol Course Unit 2. https://huggingface.co/learn/smol-course/en/unit2/2 — DPO loss, TRL DPOTrainer, beta 0.1–0.5, LR 5e-7–5e-6, ≥1,000 preference pairs, dataset format.
[9] Dettmers et al., “LLM.int8(): 8-bit Matrix Multiplication for Transformers at Scale,” NeurIPS 2022, arXiv:2208.07339 — Outlier features, mixed-precision INT8, threshold 6.0.
[10] Google Cloud, “Training with TPU accelerators,” Vertex AI / Gemini Enterprise Agent Platform docs. https://docs.cloud.google.com/vertex-ai/docs/training/training-with-tpu-vm — TPU v2/v3/v5e/v6e, framework versions, PJRT, custom containers, custom service account.
[11] Google Cloud, “Configure compute resources for custom training,” Vertex AI docs. — Single worker pool / one replica for TPU VM custom training; TPU v5e regions.
[12] Google Cloud, “Use a custom container for inference,” Vertex AI docs. https://docs.cloud.google.com/vertex-ai/docs/predictions/use-custom-container — Model containerSpec, imageUri, healthRoute/predictRoute, gcloud upload flags.
[13] Google Cloud, “Custom container requirements for inference,” Vertex AI docs. https://docs.cloud.google.com/vertex-ai/docs/predictions/custom-container-requirements — Listen on 0.0.0.0, AIP_HTTP_PORT default 8080, health/predict.
[14] Google Cloud, “Vertex AI audit logging,” / “Agent Platform audit logging.” https://cloud.google.com/vertex-ai/docs/general/audit-logging — Admin Activity always on; Data Access disabled by default, must be explicitly enabled; audited operations table.
[15] Google Cloud, “Log and share requests and responses,” Vertex AI docs. https://docs.cloud.google.com/vertex-ai/generative-ai/docs/multimodal/request-response-logging — Request-response logging to BigQuery, sampling_rate, OTel, 10 MB row limit, enabled via PublisherModelConfig / endpoint.
[16] Google Cloud, “AI and ML perspective: Reliability,” Cloud Architecture Center. — Vertex AI Pipelines as central orchestrator (KFP/TFX), IAM + service accounts via IaC, Cloud Audit Logs for all services.
[17] Google Cloud Blog, “Gemini 2.5 on Vertex AI: Pro, Flash & Model Optimizer.” https://cloud.google.com/blog/products/ai-machine-learning/gemini-2-5-pro-flash-on-vertex-ai — Gemini 2.5 Pro, 1M-token context on Vertex AI.
[18] Hugging Face, “Train with a script / Training scripts.” https://huggingface.co/docs/transformers/en/run_scripts — PyTorch/XLA, xla_spawn.py --num_cores 8, TPU via PyTorch/XLA.
[19] Hugging Face / Google / Meta, TorchTPU announcements, Oct 2026 (PyTorch Conference 2026) — Native PyTorch backend for TPUs, `.to("cuda")` → `.to("tpu")`, Transformers/Diffusers/Kernels support. Treat as new; pin version and test.
[20] Google Cloud, Apigee docs (API proxies, semantic caching policies). https://cloud.google.com/apigee/docs/api-platform/reference/policies/semantic-cache-lookup-policy — Apigee in front of Vertex AI, identity/quotas/caching/cost; semantic cache via Vertex embeddings + Vector Search.
[21] Google Cloud, BigQuery Omni overviews — Query AWS S3 / Azure Blob without moving data; cross-cloud query path, not the audit log store itself.
[22] Jacob et al., “Quantization and Training of Neural Networks for Efficient Integer-Arithmetic-Only Inference,” CVPR 2018, arXiv:1712.05877 — QAT (cited via Gemma 3 §2.3).
