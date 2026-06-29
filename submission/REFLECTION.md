# Day 23 Lab Reflection

> Fill in each section. Grader reads the "What I'd change" paragraph closest.

**Student:** Trần Tiến Đạt
**Submission date:** 2026-06-29
**Lab repo URL:** https://github.com/DTA-Child/Day23-Track2-Observability-Lab

---

## 1. Hardware + setup output

Paste output of `python3 00-setup/verify-docker.py`:

```
Docker:        OK  (28.5.1)
Compose v2:    OK  (2.40.3-desktop.1)
RAM available: 7.67 GB (OK)
Ports free:    BOUND: [8000, 9090, 9093, 3000, 3100, 16686, 4317, 4318, 8888]
Report written: 00-setup/setup-report.json
```

---

## 2. Track 02 — Dashboards & Alerts

### 6 essential panels (screenshot)

Drop `submission/screenshots/dashboard-overview.png`.

### Burn-rate panel

Drop `submission/screenshots/slo-burn-rate.png`.

### Alert fire + resolve

| When | What | Evidence |
|---|---|---|
| _T0_ | killed `day23-app`         | screenshot `alertmanager-firing.png` |
| _T0+90s_ | `ServiceDown` fired   | screenshot `slack-firing.png` |
| _T1_ | restored app              | — |
| _T1+60s_ | alert resolved        | screenshot `slack-resolved.png` |

### One thing surprised me about Prometheus / Grafana

I was surprised that `inference_active_gauge` stayed at 0 even when I was sending requests, until I realized it is a snapshot taken only at scrape time and most of my requests were finishing before the next scrape. It taught me that choosing the right metric type and understanding scrape timing are just as important as instrumenting the code correctly.

---

## 3. Track 03 — Tracing & Logs

### One trace screenshot from Jaeger

Drop `submission/screenshots/jaeger-trace.png` showing `embed-text → vector-search → generate-tokens` spans.

### Log line correlated to trace

Paste the log line and the trace_id it links to:

```json
{
  "model": "llama3-mock",
  "input_tokens": 4,
  "output_tokens": 63,
  "quality": 0.774,
  "duration_seconds": 0.3154,
  "trace_id": "8c6e5c47578e461d585b6516b09bb916",
  "event": "prediction served",
  "level": "info",
  "timestamp": "2026-06-29T11:18:05.472456Z"
}
```

`trace_id`: `8c6e5c47578e461d585b6516b09bb916`

### Tail-sampling math

The OTel Collector tail-sampling policy is a composite OR of three rules:

1. Keep all traces with an **ERROR** status span.
2. Keep all traces with any span **slower than 2000 ms**.
3. Keep **1%** of the remaining healthy, fast traces.

If the service produces `N` traces/sec, with `E` error traces and `S` slow traces, the kept fraction is:

```
kept = E + S + 0.01 * (N - E - S)
fraction_kept = kept / N
```

Example: `N = 100` traces/sec, `E = 5` errors, `S = 3` slow traces:

```
kept = 5 + 3 + 0.01 * (100 - 5 - 3) = 5 + 3 + 0.92 = 8.92
fraction_kept = 8.92 / 100 = 8.92%
```

So the policy keeps ~8.92% of traces while guaranteeing every error and every slow request is retained for debugging.

---

## 4. Track 04 — Drift Detection

### PSI scores

Paste `04-drift-detection/reports/drift-summary.json`:

```json
{
  "prompt_length": {
    "psi": 3.461,
    "kl": 1.7982,
    "ks_stat": 0.702,
    "ks_pvalue": 0.0,
    "drift": "yes"
  },
  "embedding_norm": {
    "psi": 0.0187,
    "kl": 0.0324,
    "ks_stat": 0.052,
    "ks_pvalue": 0.133853,
    "drift": "no"
  },
  "response_length": {
    "psi": 0.0162,
    "kl": 0.0178,
    "ks_stat": 0.056,
    "ks_pvalue": 0.086899,
    "drift": "no"
  },
  "response_quality": {
    "psi": 8.8486,
    "kl": 13.5011,
    "ks_stat": 0.941,
    "ks_pvalue": 0.0,
    "drift": "yes"
  }
}
```

### Which test fits which feature?

| Feature | Best test | Why |
|---|---|---|
| `prompt_length` | **KS** | Continuous count-like input. KS is non-parametric, requires no binning, robust to outliers, and returns a p-value for hypothesis testing. |
| `embedding_norm` | **MMD** | Derived from high-dimensional embedding vectors. MMD compares distributions in a reproducing-kernel Hilbert space (RKHS) without assuming a density, so it is well suited to embedding-derived or vector-valued features. |
| `response_length` | **KS** | Continuous output metric; same rationale as `prompt_length`. KS is the safest default for univariate continuous features. |
| `response_quality` | **PSI** | Bounded score/probability in `[0, 1]`. PSI is the industry-standard “population stability index” for score/probability drift, easy to threshold (`PSI > 0.2` = drift), and interpretable for business stakeholders. |

**General guidance:**
- **PSI** — best for bounded scores or any continuous feature where you want an interpretable stability number and are okay with binning.
- **KS** — best default for univariate continuous features because it is distribution-free and avoids binning artifacts.
- **KL** — useful when you have reliable density estimates and want an information-theoretic divergence, but sensitive to bin width / smoothing.
- **MMD** — shines for high-dimensional or structured features (e.g., embeddings, images) where density estimation is hard.

---

## 5. Track 05 — Cross-Day Integration

### Which prior-day metric was hardest to expose? Why?

I did not have the prior-day services running locally, so I used the stub path. Based on the integration scripts, the hardest source to expose would be **Day 20 llama.cpp**: unlike Qdrant, which natively exposes a `/metrics` endpoint, llama.cpp requires either compiling with Prometheus support or running a sidecar exporter, and getting `host.docker.internal` routing correct on Windows adds another networking hurdle.

---

## 6. The single change that mattered most

> **Grader reads this closest.** What one thing about your stack design — a metric you added, a label you dropped, a panel you reorganized, an alert threshold you tuned — made the biggest difference between "works" and "useful"? Write 1-2 paragraphs. Connect it to a concept from the deck.

The single change that mattered most was fixing the Alertmanager Slack routing. The dashboard and Prometheus rules were already emitting alerts, but the alertmanager config still pointed to a placeholder webhook and a non-existent `#oncall` channel, so critical alerts never reached anyone. Once I made the config read `SLACK_WEBHOOK_URL` from the environment and pointed both receivers at the real `#observability` channel, the `ServiceDown` alert produced both a firing and a resolved Slack message. That turned a passive metrics page into an actionable notification loop.

This connects to the deck’s emphasis on "closing the observability loop": collecting metrics and traces is only useful if they drive a response. A metric without a reliable alert is just a chart; an alert that never notifies anyone is just noise in Prometheus. Getting the notification path right — correct channel, resolved messages enabled, and webhook injected securely — was the difference between a demo stack and a stack I would actually trust on call.
