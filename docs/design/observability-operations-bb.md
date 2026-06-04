# Monitoring & Logging integration with the Operations BB

> **Status: Draft for discussion.** Focused first-delivery design for
> [EOEPCA/data-access#202](https://github.com/EOEPCA/data-access/issues/202). A broader,
> longer-term observability roadmap (full OpenTelemetry: traces, per-collection analytics) is
> tracked separately in [observability.md](./observability.md); this document is intentionally
> narrower and scoped to a single ~15h increment.

## Goal & acceptance criterion

data-access#202 asks for one thing:

> *"Clarified dependencies and expectations of the Operations BB towards monitoring and logging
> capabilities of eoAPI."*

and notes that *"eoAPI already collects metrics and offers observability tools such as Grafana.
The goal of this ticket is to support that these metrics become part of the Operations Building
Block."*

So this delivery is fundamentally **clarification + reuse of what already exists**, not a new
instrumentation stack. Concretely it produces:

1. A written **contract** describing what eoAPI exposes and how the Operations BB consumes it.
2. A thin **demonstration** that makes that contract real: eoAPI service health visible in the
   Operations BB's existing Grafana, driven by metrics that already exist, plus a few alert rules
   — shipped through the eoapi-k8s chart and enabled on EOEPCA by values only.

**Primary target: eoapi-k8s** (the chart we maintain), then a values-only adaptation for the
EOEPCA deployment.

## What already exists (and is therefore reused, not rebuilt)

| Layer | Already present | Source |
|---|---|---|
| **Request metrics** | Per-service / per-route request counts (by status) and request-duration histograms at the ingress | ingress controller metrics, already scraped by the cluster Prometheus (the chart's autoscaling uses them) |
| **Metrics backend** | kube-prometheus-stack (Prometheus + Grafana + Alertmanager), 30d / 50Gi retention; `ServiceMonitor`/`PodMonitor` is the scrape path (`scrapeConfig` disabled) | `eoepca-plus` `argocd/operations/monitoring/` |
| **Logs** | Alloy DaemonSet auto-collects **every pod's stdout → Loki**; Grafana has a Loki datasource (`uid: loki`) | `eoepca-plus` `argocd/operations/monitoring/alloy/` |
| **Dashboards** | eoapi-k8s ships `eoAPI-Dashboard.json` and an `observability` values block + ConfigMap mechanism (label `eoapi_dashboard`) | `charts/eoapi/templates/monitoring/observability.yaml` |
| **Grafana access** | SSO/OIDC with RBAC roles | `eoepca-plus` kube-prometheus-stack values |

The gap is small: the bundled eoAPI dashboard is resource/autoscaling-oriented (CPU/mem/pods +
request rate). It lacks operator-facing **error-rate** and **latency-percentile per service**
views, and there are no eoAPI-specific alert rules. That gap is what this delivery fills.

## The contract — eoAPI ↔ Operations BB (the acceptance artifact)

**What eoAPI exposes**
- **Metrics:** Prometheus-format metrics. Today these are request rate / errors / latency at the
  **ingress layer** (per service and route-prefix), already scraped by the cluster Prometheus.
  (App-level metrics — DB pool, internal latency — are a documented later increment; see
  *Upstream improvements*.)
- **Logs:** structured logs to **stdout**, collected by the platform's Alloy → Loki pipeline. No
  log push from eoAPI; the platform owns collection.
- **Standards:** Prometheus exposition for metrics; OpenTelemetry is the chosen standard for the
  later traces increment (backend-neutral via OTLP).

**What the Operations BB provides / owns**
- Scrapes eoAPI metrics via the existing kube-prometheus-stack (`ServiceMonitor`/`PodMonitor`).
- Stores and visualizes metrics (Prometheus + Grafana) and logs (Loki, fed by Alloy).
- Owns **retention, access control (SSO/RBAC), and alert routing** (Alertmanager).

**Shared / handed over by this delivery**
- An "eoAPI operations" **Grafana dashboard** (shipped as a ConfigMap by the chart, imported by
  the Operations BB's Grafana sidecar).
- A small set of **PrometheusRules** (availability / error-rate / latency), opt-in via chart
  values, wired into the existing Alertmanager.

**Boundaries (explicit)**
- eoAPI does **not** run its own Prometheus/Grafana/Loki in the cluster — it integrates with the
  Operations BB's. The chart's bundled monitoring components stay disabled on EOEPCA.
- Metric label cardinality is bounded by design (no per-collection / per-tile labels in this
  delivery) to respect the cluster's 30d/50Gi budget.

## First delivery — scope and effort (~15h)

| # | Task | Effort |
|---|---|---|
| 1 | Write this contract (the acceptance artifact) and circulate for Operations BB review | 3h |
| 2 | Confirm on `develop` whether eoAPI is fronted by **nginx-ingress or APISIX**, that request-duration histograms are scraped, and capture exact metric names | 2h |
| 3 | Build the **"eoAPI operations" Grafana dashboard** (request rate, error rate by status, latency p50/p95/p99 per service) from existing metrics; templated datasource; ship via the chart's existing `observability` ConfigMap mechanism | 4h |
| 4 | Add **opt-in PrometheusRules** (availability / error-rate / latency) as chart values + template | 2h |
| 5 | **EOEPCA enablement = values only** — PR to `eoepca-plus` (`argocd/eoepca/data-access/parts/values/values-eoapi.yaml`) enabling the dashboard + rules and confirming the scrape | 2h |
| 6 | Finalize this doc + a short **#202 note**; hand off for Operations BB sign-off | 2h |
| | **Total** | **15h** |

No new container images, no application code changes, and no new backend services — that is what
keeps this within 15h.

## Out of scope (tracked in the roadmap, not this delivery)
- OpenTelemetry auto-instrumentation (DB spans, internal latency).
- Distributed **traces** and trace↔log correlation — also blocked by **Tempo not being deployed**
  on EOEPCA today.
- **Per-collection analytics** (the eoAPI#193 headline) — needs bounded custom code and a
  cardinality budget agreed with the Operations BB.

See [observability.md](./observability.md) for the full roadmap and the rationale.

## Upstream improvements (do-it-well, if time allows)

Because we maintain eoAPI and eoapi-k8s, the lowest-maintenance home for these is upstream — not
a per-deployment overlay. These are **separate allocations**, not part of the 15h. Estimates are
engineering hours (tests/docs/PR/release included); upstream PRs also carry review/CI/release
latency beyond these hours.

| # | Upstream item | Effort |
|---|---|---|
| U1 | **eoapi-k8s** — opt-in `observability` extension: `ServiceMonitor` template + values toggle, and the ops panels folded into the bundled dashboard | 6–9h |
| U2 | **eoapi-k8s** — shared `OTEL_*` env passthrough scaffolding (a `telemetry` block) | 3–5h |
| U3 | **eoAPI apps** (titiler-pgstac / stac-fastapi-pgstac / tipg) — opt-in native Prometheus `/metrics` endpoint, off by default (app-level latency/error + DB-pool metrics) | 4–6h per app (~12–18h all three) |
| U4 | **eoAPI apps** — opt-in OpenTelemetry baked into images (env-driven, off by default); riskiest (dependency-conflict + multi-worker validation); only worthwhile once traces are wanted and Tempo exists | 5–7h per app (~15–20h all three) |
| U5 | **eoAPI apps** — bounded, opt-in per-collection metric (#193) with cardinality guards + dashboard panel | 8–14h |

**Suggested packaging:**
- *Phase A (~10–15h)* — U1 + U3 (one app): make app-level metrics first-class in the chart and
  one app. A natural second ~15h slot after this delivery.
- *Phase B (~12–18h)* — U3 across the remaining apps.
- *Phase C (~20–25h)* — U2 + U4 (traces), gated on Tempo being deployed on EOEPCA.
- *Phase D (~8–14h)* — U5 (per-collection), gated on a cardinality budget agreed with Ops BB.

## Verification / acceptance
- **AC met:** the contract above is reviewed and accepted by the Operations BB — the single #202
  checkbox.
- **Demonstration:** on `develop`, eoAPI service health (request rate / error rate / latency
  percentiles per service) is visible in the **existing** Grafana via the shipped dashboard; the
  alert rules load; logs are queryable in the **existing** Loki — with no new images and no app
  changes.
- **Metric-source check (task 2)** confirms nginx vs APISIX and that duration histograms are
  scraped before the dashboard queries are finalized.
