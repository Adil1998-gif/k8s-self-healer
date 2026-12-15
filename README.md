# k8s-self-healer

Self-healing Kubernetes incident responder. When a container hits **CrashLoopBackOff** or gets
**OOMKilled**, Alertmanager calls this service. It collects evidence from the cluster, asks Claude
for a root-cause analysis and a patched manifest, checks the patch against guardrails, and opens
a **draft Pull Request** in your GitOps repo.

```mermaid
sequenceDiagram
    participant P as Prometheus
    participant AM as Alertmanager
    participant SH as self-healer (FastAPI)
    participant K as Kube API
    participant C as Claude
    participant GH as GitHub
    P->>AM: SelfHealContainerOOMKilled
    AM->>SH: POST /webhook/alertmanager (Bearer)
    SH-->>AM: 202 Accepted (queued)
    SH->>K: pod, logs (prev+current), events, Deployment
    SH->>GH: GET source manifest
    SH->>C: system prompt + evidence (forced tool call)
    C-->>SH: submit_remediation{rca, patched_manifest}
    SH->>SH: validate (allow-list, caps); retry w/ errors
    SH->>GH: branch -> commit -> draft PR (or Issue)
```

## Layout

```
k8s-self-healer/
├── app/
│   ├── main.py                     # FastAPI webhook receiver + worker queue
│   ├── config.py                   # pydantic-settings
│   ├── pipeline.py                 # orchestration + PR body rendering
│   ├── models/alertmanager.py      # webhook payload + IncidentTarget
│   ├── prompts/system_prompt.py    # Claude system prompt + tool schema
│   ├── services/
│   │   ├── k8s_collector.py        # logs / describe / deployment YAML
│   │   ├── llm_diagnoser.py        # Anthropic call + self-correction loop
│   │   ├── manifest_validator.py   # deterministic guardrails
│   │   └── github_pr.py            # branch / commit / PR / issue
│   └── core/                       # logging, dedup, redaction, quantities
├── deploy/
│   ├── prometheus/prometheusrule.yaml
│   ├── alertmanager/alertmanager-config.yaml
│   └── k8s/{rbac,deployment,secret.example}.yaml
├── tests/
├── Dockerfile
└── requirements.txt
```

## Quick start (local)

```powershell
python -m venv .venv; .\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
copy .env.example .env   # fill in tokens; set DRY_RUN=true first
pytest
uvicorn app.main:app --port 8080 --reload
```

## Mapping a Deployment to its Git manifest

Add an annotation to each Deployment (preferred):

```yaml
metadata:
  annotations:
    self-healer.io/manifest-path: "apps/payments/api/deployment.yaml"
```

If the annotation is missing, the service uses `MANIFEST_PATH_TEMPLATE`.
Helm/Kustomize users: point the annotation at the **values file / patch** that owns `resources`
and `env`. The validator expects the file to contain the `Deployment` object, so for Helm values
you'll need to adapt `manifest_validator.py`.

## Safety model

| Layer | Control |
|---|---|
| Cluster | Read-only RBAC; the service never writes to the cluster |
| Ingress | Bearer token (constant-time compare) + NetworkPolicy (Alertmanager only) |
| Data egress | Secret redaction on logs, events and env values before the LLM call |
| Prompt injection | Untrusted content wrapped in tags, closing tags neutralised, explicit instructions in the system prompt |
| Output | Forced tool call → Pydantic schema → YAML/semantic validator → up to N self-correction rounds |
| Blast radius | Only `resources/env/probes` may change; memory cap + max increase factor; denied namespaces |
| Change mgmt | Draft PR + labels; humans merge; Argo CD/Flux applies |
| Noise | Dedup at the pod and Deployment level + "open PR already exists" check |
