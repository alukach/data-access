# eoAPI Monitoring & Logging (Operations BB integration)

> **Status: Draft for discussion.** Focused first-delivery design for
> [EOEPCA/data-access#202](https://github.com/EOEPCA/data-access/issues/202), intentionally
> scoped to a single ~15h increment. Broader observability work (full OpenTelemetry: traces,
> per-collection analytics) is captured as future roadmap in the *Out of scope* section below.

## Goal & acceptance criterion

data-access#202 asks for one thing:

> *"Clarified dependencies and expectations of the Operations BB towards monitoring and logging
> capabilities of eoAPI."*

and notes that *"eoAPI already collects metrics and offers observability tools such as Grafana.
The goal of this ticket is to support that these metrics become part of the Operations Building
Block."*

So this delivery is fundamentally **clarification + reuse of what already exists**, not a new
instrumentation stack. Concretely it produces:

1. A written **contract** describing what eoAPI exposes and what a consuming platform provides.
2. A thin **demonstration** that makes that contract real: eoAPI service health visible in a
   Grafana that already exists, driven by metrics that already exist, plus a few alert rules.

**The work is delivered in eoAPI itself — the `eoapi-k8s` chart we maintain — as a generic,
opt-in capability** that works with any Prometheus-Operator + Grafana platform. **EOEPCA is
then reached with a few configuration (Helm values) changes**, not bespoke code. Doing it in the
chart (rather than as an EOEPCA-only overlay) keeps it reusable and low-maintenance for every
eoAPI deployment, EOEPCA included.

## What already exists (and is therefore reused, not rebuilt)

The split below is the heart of the contract: a few things ship with **eoAPI** (the `eoapi-k8s`
chart, generic), and the rest is provided by the **consuming platform** (here, EOEPCA's
Operations BB — but any Prometheus-Operator + Grafana stack works).

| Capability | Provided by | Already present |
|---|---|---|
| **Grafana dashboard + delivery mechanism** | **eoAPI** (`eoapi-k8s`) | Chart ships `eoAPI-Dashboard.json` and an `observability` values block + ConfigMap mechanism (label `eoapi_dashboard`) — `charts/eoapi/templates/monitoring/observability.yaml` |
| **Request metrics consumption** | **eoAPI** (`eoapi-k8s`) | Chart already consumes per-service request-rate metrics for autoscaling (HPA), so the query shapes are known |
| **Request metrics source** | **Platform** | Per-service / per-route request counts (by status) + request-duration histograms from the ingress controller |
| **Metrics backend** | **Platform** | Prometheus-Operator (e.g. kube-prometheus-stack: Prometheus + Grafana + Alertmanager); `ServiceMonitor`/`PodMonitor` is the scrape path. *(EOEPCA: 30d / 50Gi, `scrapeConfig` disabled.)* |
| **Logs** | **Platform** | Log shipper auto-collects pod stdout → Loki. *(EOEPCA: Alloy DaemonSet; Grafana Loki datasource `uid: loki`.)* |
| **Grafana access** | **Platform** | Auth/RBAC. *(EOEPCA: SSO/OIDC with roles.)* |

The gap is small: the bundled eoAPI dashboard is resource/autoscaling-oriented (CPU/mem/pods +
request rate). It lacks operator-facing **error-rate** and **latency-percentile per service**
views, and eoAPI ships no alert rules. **That gap — dashboard panels + alert rules, in the
chart — is what this delivery fills**, generically. (No new scrape target is needed: it reads
ingress metrics the platform already collects.)

## The contract — what eoAPI provides vs. what the platform provides

This is the acceptance artifact. It is written for **eoAPI in general**; the Operations BB is the
first consumer.

**What eoAPI provides (in the `eoapi-k8s` chart)**
- A **Grafana dashboard** ("eoAPI operations": request rate, error rate by status, latency
  p50/p95/p99 per service) shipped as a ConfigMap, with a **templated datasource** so it imports
  into any Grafana.
- A small set of opt-in **PrometheusRules** (availability / error-rate / latency), so any
  Prometheus-Operator platform alerts on eoAPI without bespoke wiring. *(An opt-in
  `ServiceMonitor` is added later, once eoAPI exposes its own `/metrics` — see U1/U3 in
  Upstream improvements; the first delivery needs none, because it reads ingress metrics the
  platform already scrapes.)*
- **Metrics** in Prometheus format (today: request rate / errors / latency at the ingress, per
  service and route-prefix; app-level metrics are a later increment — see *Upstream improvements*).
- **Logs** to **stdout** in a structured form, for the platform's log shipper to collect. eoAPI
  does not push logs.
- **Standards:** Prometheus exposition for metrics; OpenTelemetry (backend-neutral OTLP) is the
  chosen standard for the later traces increment.

**What the consuming platform provides (e.g. EOEPCA's Operations BB)**
- A **Prometheus-Operator** stack (scrapes targets via `ServiceMonitor`/`PodMonitor`; today it
  already scrapes the ingress controller's metrics), plus **Grafana** (with a dashboard sidecar)
  and **Alertmanager**.
- A **log pipeline** (shipper → Loki) that collects pod stdout.
- **Retention, access control, and alert routing.**

**Boundaries (explicit)**
- eoAPI does **not** run its own Prometheus/Grafana/Loki — it integrates with the platform's.
  The chart's bundled monitoring components stay disabled when a platform stack is present.
- Metric label cardinality is bounded by design (no per-collection / per-tile labels in this
  delivery) to respect platform budgets (EOEPCA: 30d / 50Gi).

### EOEPCA integration = a few config changes
Because the capability lives in the chart, bringing it to EOEPCA is **values only** in
`eoepca-plus` (`argocd/eoepca/data-access/parts/values/values-eoapi.yaml`):
1. **Enable** the chart's observability extension (dashboard ConfigMap + PrometheusRules).
2. **Match the dashboard sidecar** label/namespace so EOEPCA's Grafana imports it
   (`eoapi_dashboard` → confirm against the cluster's sidecar config).
3. **Confirm the scrape target** (ingress metric source: nginx vs APISIX) and leave the chart's
   bundled Prometheus **disabled** (the cluster stack is used instead).

No image rebuilds, no application changes — ArgoCD syncs the values and the dashboard/rules
appear in the existing Grafana/Prometheus.

## First delivery — scope and effort (~15h)

| # | Task | Effort |
|---|---|---|
| 1 | Write this contract (the acceptance artifact) and circulate for Operations BB review | 3h |
| 2 | Confirm on `develop` whether eoAPI is fronted by **nginx-ingress or APISIX**, that request-duration histograms are scraped, and capture exact metric names | 2h |
| 3 | **In `eoapi-k8s` (generic):** build the **"eoAPI operations" Grafana dashboard** (request rate, error rate by status, latency p50/p95/p99 per service) from existing metrics; templated datasource; ship via the chart's existing `observability` ConfigMap mechanism | 4h |
| 4 | **In `eoapi-k8s` (generic):** add opt-in **PrometheusRules** (availability / error-rate / latency) as chart values + template | 2h |
| 5 | **EOEPCA integration = a few config changes** — values PR to `eoepca-plus` (`argocd/eoepca/data-access/parts/values/values-eoapi.yaml`): enable the extension, match the dashboard sidecar, confirm the scrape | 2h |
| 6 | Finalize this doc + a short **#202 note**; hand off for Operations BB sign-off | 2h |
| | **Total** | **15h** |

No new container images, no application code changes, and no new backend services — that is what
keeps this within 15h.

## Out of scope (future roadmap, not this delivery)
- OpenTelemetry auto-instrumentation (DB spans, internal latency).
- Distributed **traces** and trace↔log correlation — also blocked by **Tempo not being deployed**
  on EOEPCA today.
- **Per-collection analytics** (the eoAPI#193 headline) — needs bounded custom code and a
  cardinality budget agreed with the Operations BB.

These are sketched in *Upstream improvements* below as costed, optional follow-ups.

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
