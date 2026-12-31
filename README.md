# oss-issue-tracker

[![CI](https://github.com/marly10/oss-issue-tracker/actions/workflows/ci.yml/badge.svg)](https://github.com/marly10/oss-issue-tracker/actions/workflows/ci.yml)
[![Weekly Issue Scrape](https://github.com/marly10/oss-issue-tracker/actions/workflows/weekly-scrape.yml/badge.svg)](https://github.com/marly10/oss-issue-tracker/actions/workflows/weekly-scrape.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Python 3.11+](https://img.shields.io/badge/python-3.11%2B-blue)](pyproject.toml)

Dynamic contribution radar: scans every repo I've forked, resolves each one's real upstream, pulls its open issues, and scores them by how approachable they are — so I can decide what to work on next without manually digging through issue trackers. Refreshed every Monday by GitHub Actions, with a Slack summary and a chart, not just a wall of markdown.

## Why I built this

I wanted to start contributing to open source in the projects I actually use at work (OpenTelemetry/Bindplane, Grafana's BigQuery datasource, the GCP Terraform provider), but the actual bottleneck wasn't motivation — it was that "go look for a good issue" is a task I'd always defer indefinitely because it required opening ten tabs and skimming label lists. This tool turns that into a five-minute Monday-morning read: one Slack message, one chart, done.

It's also, deliberately, not just a personal script. Anyone can fork this repo, change one line in `config.toml`, and get the same weekly radar pointed at their own GitHub account.

## How it works

```
your forks (GitHub API)
      │
      ▼
resolve each fork's real upstream repo
      │
      ▼
pull open issues from the upstream (retries + rate-limit tracking)
      │
      ▼
score each issue 1-5★ (scoring.py — pure function, unit tested)
      │
      ├──► chart.py    → assets/issues_by_repo.png (stacked bar, by score)
      ├──► metrics.py  → metrics/history.jsonl (structured run telemetry)
      ├──► readme.py   → README.md (atomic write — never a half-written file)
      └──► slack.py    → weekly summary + top picks
```

Every box above is a separate, independently tested module under `src/oss_issue_tracker/` — see [`cli.py`](src/oss_issue_tracker/cli.py) for the orchestration.

## Using this for your own account

1. Fork this repo.
2. Edit `config.toml` — change `username` under `[github]` to yours.
3. Edit `excluded_repos.txt` to skip any forks that aren't real contribution targets (course projects, toy repos, etc).
4. Add a `SLACK_WEBHOOK_URL` repo secret if you want Slack notifications (Settings → Secrets and variables → Actions). Skip this and it just won't notify — everything else still works.
5. The weekly workflow runs automatically. Trigger it manually anytime from the Actions tab if you don't want to wait for Monday.

No code changes needed for a basic fork — that's the point.

## How scoring works

Each issue gets a 1-5★ approachability score, computed in [`scoring.py`](src/oss_issue_tracker/scoring.py) (formula is documented in the function's own docstring, and every branch of it is covered by [`tests/test_scoring.py`](tests/test_scoring.py)):

- `good first issue` / `beginner-friendly` label → +3
- `help wanted` / `up-for-grabs` label → +2
- `bug` or `enhancement` label → +1
- Zero comments (nobody's claimed or debated it) → +1
- More than 10 comments (likely contested or stale) → -1

Repos with no labeled beginner-friendly issues fall back to showing their most recently updated open issues, so quiet repos don't just disappear from the table. Label sets are configurable per-fork in `config.toml`, not hardcoded.

## Engineering notes

A few decisions worth explaining rather than leaving implicit:

- **`tomllib` over a YAML/config dependency.** Config parsing needed exactly one feature (typed key-value config), and Python 3.11+ ships that in the standard library. Pulling in PyYAML for this would be a dependency for a problem already solved.
- **Atomic README writes.** `readme.py` writes to a temp file and `os.replace()`s it into place. If the process dies mid-write (OOM-killed runner, network blip during a later step), the committed README is never left truncated — worst case, the update simply didn't happen this week.
- **Retries live in the HTTP adapter, not sprinkled through business logic.** `github_client.py` configures `urllib3`'s `Retry` once, at the session level, so `chart.py`/`readme.py`/`scoring.py` never need to know the network is unreliable. GitHub's primary rate limit (a 403 with `X-RateLimit-Remaining: 0`) is handled as a distinct case from generic 5xx/429s, since it needs a different response than "retry with backoff" — the run should stop and report it, not hammer an exhausted quota.
- **Structured metrics, human-readable logs — deliberately not the same thing.** Console output during a run is plain text, because its only consumer is a person reading the Actions log. `metrics/history.jsonl` is one structured JSON object per run instead, specifically so it could be ingested by a real metrics pipeline later without a format change. Conflating "what a human wants to read right now" with "what a machine should be able to query later" is a common source of bad logging; this repo keeps them separate on purpose.
- **`excluded_repos.txt` instead of auto-filtering "real" OSS repos.** I could try to heuristically guess which forks are course assignments vs. real contribution targets, but that's a judgment call that belongs to whoever's running the tool, not a heuristic. A plain-text opt-out file keeps that decision explicit and easy to audit.

## Development

```bash
pip install -e ".[dev]"
ruff check .
pytest -v
```

See [CONTRIBUTING.md](CONTRIBUTING.md) for the full contributor workflow — including, fittingly, guidance on what makes a good PR to a tool about making good PRs.

## Tracked issues

<!-- TRACKER:START -->

_Last updated: 2026-12-31 10:43 UTC_

_Tracking **18** upstream repos, **380** relevant open issues._

![Open issues by repo and score](assets/issues_by_repo.png)

### [GoogleCloudPlatform/bigquery-utils](https://github.com/GoogleCloudPlatform/bigquery-utils)

| Score | Issue | Labels | Comments | Updated |
|---|---|---|---|---|
| ★★★☆☆ | [#459](https://github.com/GoogleCloudPlatform/bigquery-utils/issues/459) Add Script for On Demand vs. Reservation Analysis | enhancement | 0 | 2024-10-01 |
| ★★☆☆☆ | [#549](https://github.com/GoogleCloudPlatform/bigquery-utils/issues/549) Root catalog links the geospatial notebook and third-party UDFs to absent directories | — | 0 | 2026-12-09 |
| ★★☆☆☆ | [#518](https://github.com/GoogleCloudPlatform/bigquery-utils/issues/518) bqutil resources are inaccessible via Workload Identity Federation | — | 0 | 2025-12-23 |
| ★★☆☆☆ | [#484](https://github.com/GoogleCloudPlatform/bigquery-utils/issues/484) Add unit testing for colab notebooks | — | 0 | 2025-03-19 |
| ★★☆☆☆ | [#465](https://github.com/GoogleCloudPlatform/bigquery-utils/issues/465) Fix CI/CD pipeline to prevent multiple builds from clobbering cloud storage folders | enhancement | 1 | 2025-01-06 |
| ★★☆☆☆ | [#453](https://github.com/GoogleCloudPlatform/bigquery-utils/issues/453) Unable to find module in theta_sketch.mjs for theta_sketch_int64 | bug | 2 | 2024-12-16 |
| ★★☆☆☆ | [#379](https://github.com/GoogleCloudPlatform/bigquery-utils/issues/379) Missing Datasource for Hourly Utilization Heatmap section | bug | 1 | 2024-10-03 |
| ★★☆☆☆ | [#422](https://github.com/GoogleCloudPlatform/bigquery-utils/issues/422) Add a queries_grouped_by_session.sql script to the optimization/ scripts | enhancement | 1 | 2024-09-18 |

### [GoogleCloudPlatform/opentelemetry-operations-go](https://github.com/GoogleCloudPlatform/opentelemetry-operations-go)

| Score | Issue | Labels | Comments | Updated |
|---|---|---|---|---|
| ★★☆☆☆ | [#912](https://github.com/GoogleCloudPlatform/opentelemetry-operations-go/issues/912) Dependency Dashboard | priority: p3, dependencies | 0 | 2026-11-28 |
| ★★☆☆☆ | [#1038](https://github.com/GoogleCloudPlatform/opentelemetry-operations-go/issues/1038) Disabling the normalizer breaks unknown metrics | bug, priority: p2 | 1 | 2026-11-03 |
| ★★☆☆☆ | [#1039](https://github.com/GoogleCloudPlatform/opentelemetry-operations-go/issues/1039) Cloud Trace does not display error span status description | bug, priority: p3, Blocked | 4 | 2025-06-02 |
| ★★☆☆☆ | [#733](https://github.com/GoogleCloudPlatform/opentelemetry-operations-go/issues/733) Remove HTTP method from span name | enhancement, priority: p2 | 5 | 2024-01-31 |
| ★★☆☆☆ | [#707](https://github.com/GoogleCloudPlatform/opentelemetry-operations-go/issues/707) Add metrics for export RPCs | enhancement, priority: p2 | 4 | 2023-08-15 |
| ★☆☆☆☆ | [#1229](https://github.com/GoogleCloudPlatform/opentelemetry-operations-go/issues/1229) exporter/collector: cumulative points with sub-microsecond intervals fail Cloud Monitoring validation | — | 3 | 2026-12-19 |
| ★☆☆☆☆ | [#1068](https://github.com/GoogleCloudPlatform/opentelemetry-operations-go/issues/1068) Duplicate label key encountered service_name on trace metrics | — | 22 | 2025-09-29 |
| ★☆☆☆☆ | [#1017](https://github.com/GoogleCloudPlatform/opentelemetry-operations-go/issues/1017) Client metrics for cross-project GCS traffic | — | 6 | 2025-02-19 |

### [GoogleCloudPlatform/opentelemetry-operations-python](https://github.com/GoogleCloudPlatform/opentelemetry-operations-python)

| Score | Issue | Labels | Comments | Updated |
|---|---|---|---|---|
| ★★★★★ | [#357](https://github.com/GoogleCloudPlatform/opentelemetry-operations-python/issues/357) Unsupported metric data type ExponentialHistogram in opentelemetry-exporter-gcp-monitoring | enhancement, good first issue, priority: p2, enhancement accepted | 2 | 2025-06-23 |

### [ansible-collections/community.general](https://github.com/ansible-collections/community.general)

| Score | Issue | Labels | Comments | Updated |
|---|---|---|---|---|
| ★★☆☆☆ | [#4851](https://github.com/ansible-collections/community.general/issues/4851) Unable to access lxd instances defined in a dynamic inventory | bug, needs_info, inventory, plugins | 10 | 2026-12-31 |
| ★★☆☆☆ | [#4523](https://github.com/ansible-collections/community.general/issues/4523) When importing an amazon correto certificate with java_cert, the response is lost. The following patch will fix it. | bug, module, needs_info, plugins, system | 8 | 2026-12-31 |
| ★★☆☆☆ | [#13724](https://github.com/ansible-collections/community.general/issues/13724) Netcup Legacy API is deprecated | bug, module, plugins | 3 | 2026-12-30 |
| ★★☆☆☆ | [#1815](https://github.com/ansible-collections/community.general/issues/1815) redhat_subscription module unregisters system if wrong credentials are used and force_register=true | bug, module, needs_info, needs_triage, plugins, python3, os, packaging, redhat_subscription | 9 | 2026-12-30 |
| ★★☆☆☆ | [#10162](https://github.com/ansible-collections/community.general/issues/10162) lxc_container: error starting containers with unprivileged user | bug, module, plugins | 3 | 2026-12-28 |
| ★☆☆☆☆ | [#4184](https://github.com/ansible-collections/community.general/issues/4184) apt_rpm not install from url | feature, module, needs_info, plugins, os, packaging | 9 | 2026-12-30 |
| ★☆☆☆☆ | [#13725](https://github.com/ansible-collections/community.general/issues/13725) terraform: locales should be set to utf-8 or be based on env vars | feature, module, plugins | 3 | 2026-12-30 |
| ★☆☆☆☆ | [#1806](https://github.com/ansible-collections/community.general/issues/1806) redhat_subscription module isn't idempotent? | bug, module, needs_info, needs_triage, plugins, python3, os, packaging, redhat_subscription | 25 | 2026-12-30 |

### [ansible/ansible](https://github.com/ansible/ansible)

| Score | Issue | Labels | Comments | Updated |
|---|---|---|---|---|
| ★★☆☆☆ | [#87814](https://github.com/ansible/ansible/issues/87814) password_hash: given salt is not used as-is when libxcrypt is available, so hashes change from 2.20 and between controllers | bug, has_pr, affects_2.21 | 4 | 2026-12-31 |
| ★★☆☆☆ | [#88156](https://github.com/ansible/ansible/issues/88156) ansible.builtin.user module warns when expected SSH key file exists | module, needs_triage, bug | 2 | 2026-12-31 |
| ★★☆☆☆ | [#80197](https://github.com/ansible/ansible/issues/80197) Fact "ansible_virtualization_type" incorrect on Microsoft laptops | bug, P3, affects_2.14 | 2 | 2026-12-30 |
| ★★☆☆☆ | [#85866](https://github.com/ansible/ansible/issues/85866) ansible.builtin.hostname sets FQDN as runtime hostname instead of short hostname until reboot | module, bug, has_pr, needs_verified, affects_2.18 | 3 | 2026-12-30 |
| ★★☆☆☆ | [#80883](https://github.com/ansible/ansible/issues/80883) --ask-become-pass not working when fingerprint is enabled (not MFA) | bug, has_pr, P3, affects_2.14 | 8 | 2026-12-30 |
| ★★☆☆☆ | [#88150](https://github.com/ansible/ansible/issues/88150) cron: cron_file tasks fail when the crontab command is not installed, although it is never run | module, needs_triage, bug, has_pr, affects_2.22 | 1 | 2026-12-29 |
| ★★☆☆☆ | [#87941](https://github.com/ansible/ansible/issues/87941) ansible-connection: persistent connection daemon closes its listening socket with a client request already queued, causing intermittent ECONNRESET | networking, bug, affects_2.20 | 3 | 2026-12-29 |
| ★☆☆☆☆ | [#86122](https://github.com/ansible/ansible/issues/86122) [WARNING]: Module invocation had junk after the JSON data: | bug, has_pr, P3, affects_2.18 | 42 | 2026-12-30 |

### [aws-observability/aws-otel-collector](https://github.com/aws-observability/aws-otel-collector)

| Score | Issue | Labels | Comments | Updated |
|---|---|---|---|---|
| ★★☆☆☆ | [#3282](https://github.com/aws-observability/aws-otel-collector/issues/3282) Adding transform processor following up resource+ processors being deprecated in Otelcol 0.165 | — | 0 | 2026-12-23 |
| ★★☆☆☆ | [#3280](https://github.com/aws-observability/aws-otel-collector/issues/3280) [exporter/awscloudwatchlogs] Records are sent twice after a failed log stream creation (e.g. PutRetentionPolicy denied) | — | 0 | 2026-12-17 |
| ★☆☆☆☆ | [#3239](https://github.com/aws-observability/aws-otel-collector/issues/3239) Add prometheusremotewritereceiver to ADOT Collector | stale | 1 | 2026-12-27 |
| ★☆☆☆☆ | [#3240](https://github.com/aws-observability/aws-otel-collector/issues/3240) Update method for verifying deb signatures | stale | 1 | 2026-12-27 |
| ★☆☆☆☆ | [#3245](https://github.com/aws-observability/aws-otel-collector/issues/3245) Add AWS Application Signals (awsapplicationsignals) processor to ADOT Collector | stale | 1 | 2026-12-27 |
| ★☆☆☆☆ | [#2462](https://github.com/aws-observability/aws-otel-collector/issues/2462) ECS FireLens compatibiltiy: Make it a drop in replacement for aws for fluent bit | logs | 40 | 2026-10-04 |
| ★☆☆☆☆ | [#1166](https://github.com/aws-observability/aws-otel-collector/issues/1166) spanmetricsprocessor for ADOT | feature-request, ADOT collector, processor | 9 | 2026-03-03 |
| ★☆☆☆☆ | [#556](https://github.com/aws-observability/aws-otel-collector/issues/556) Support host metrics receiver | metrics, feature-request, receiver, ADOT collector | 18 | 2025-02-11 |

### [collabnix/dockerlabs](https://github.com/collabnix/dockerlabs)

| Score | Issue | Labels | Comments | Updated |
|---|---|---|---|---|
| ★★☆☆☆ | [#544](https://github.com/collabnix/dockerlabs/issues/544) A New Modern Look for Docker Labs | — | 0 | 2026-03-25 |
| ★★☆☆☆ | [#452](https://github.com/collabnix/dockerlabs/issues/452) Define journey for Azure, AWS and Google Cloud Engineers | — | 0 | 2022-08-02 |
| ★★☆☆☆ | [#413](https://github.com/collabnix/dockerlabs/issues/413) A weird IP in this HA K8S deployment doc   10.10.40.10   ? | — | 0 | 2022-01-23 |
| ★☆☆☆☆ | [#549](https://github.com/collabnix/dockerlabs/issues/549) PWD lab plaform deprecated | — | 2 | 2026-03-25 |
| ★☆☆☆☆ | [#536](https://github.com/collabnix/dockerlabs/issues/536) docs: Capabilities page - Images can store file-based capabilities | — | 2 | 2024-01-09 |
| ★☆☆☆☆ | [#508](https://github.com/collabnix/dockerlabs/issues/508) [docker] Upgrade labs for cross-platform compatibility | — | 3 | 2023-09-30 |
| ★☆☆☆☆ | [#456](https://github.com/collabnix/dockerlabs/issues/456) Improve Sample Apps section - Add a showcase page | — | 2 | 2023-08-24 |
| ★☆☆☆☆ | [#293](https://github.com/collabnix/dockerlabs/issues/293) Etcd config mistake | — | 2 | 2022-12-02 |

### [grafana/google-bigquery-datasource](https://github.com/grafana/google-bigquery-datasource)

| Score | Issue | Labels | Comments | Updated |
|---|---|---|---|---|
| ★★☆☆☆ | [#414](https://github.com/grafana/google-bigquery-datasource/issues/414) Dependency Dashboard | — | 0 | 2026-12-31 |
| ★★☆☆☆ | [#639](https://github.com/grafana/google-bigquery-datasource/issues/639) Update plugin-ci-workflows to ci-cd-workflows/v13.0.1 | — | 0 | 2026-12-08 |
| ★★☆☆☆ | [#575](https://github.com/grafana/google-bigquery-datasource/issues/575) [bigquery] Re-enable e2e health check test on cloud | — | 0 | 2026-10-02 |
| ★★☆☆☆ | [#552](https://github.com/grafana/google-bigquery-datasource/issues/552) Incorrect interpolation of single quote for multi-value variable | — | 0 | 2026-08-04 |
| ★★☆☆☆ | [#548](https://github.com/grafana/google-bigquery-datasource/issues/548) Ensure BigQuery is React 19 compatible | — | 0 | 2026-07-24 |
| ★★☆☆☆ | [#533](https://github.com/grafana/google-bigquery-datasource/issues/533) Feature: GCE for Alerting | — | 0 | 2026-06-28 |
| ★☆☆☆☆ | [#372](https://github.com/grafana/google-bigquery-datasource/issues/372) feat: Allow to search datasets and get their metadata | stale | 1 | 2026-12-17 |
| ★☆☆☆☆ | [#502](https://github.com/grafana/google-bigquery-datasource/issues/502) NUMERIC / BIGNUMERIC values lose precision (converted via float64) | — | 2 | 2026-07-04 |

### [grafana/grafana-ansible-collection](https://github.com/grafana/grafana-ansible-collection)

| Score | Issue | Labels | Comments | Updated |
|---|---|---|---|---|
| ★★★★★ | [#268](https://github.com/grafana/grafana-ansible-collection/issues/268) Add Workflow to Upload collection verion to Ansible Galaxy | good first issue, help wanted | 0 | 2024-09-13 |

### [kubernetes/kubernetes](https://github.com/kubernetes/kubernetes)

| Score | Issue | Labels | Comments | Updated |
|---|---|---|---|---|
| ★★★★☆ | [#144333](https://github.com/kubernetes/kubernetes/issues/144333) retry.OnErrorWithContext / retry.RetryOnConflictWithContext | sig/api-machinery, help wanted, good first issue, needs-triage | 10 | 2026-11-30 |
| ★★★☆☆ | [#55722](https://github.com/kubernetes/kubernetes/issues/55722) Use `cmp.Equal` instead of DeepEqual? | kind/cleanup, sig/api-machinery, help wanted, lifecycle/frozen | 8 | 2026-12-30 |
| ★★★☆☆ | [#112733](https://github.com/kubernetes/kubernetes/issues/112733) Node lifecycle controller does not `markPodsNotReady` when the node `Ready` state changes from `false` to `unknown` | kind/bug, sig/node, help wanted, good first issue, triage/accepted | 38 | 2026-12-26 |
| ★★★☆☆ | [#115823](https://github.com/kubernetes/kubernetes/issues/115823) Give an indication in container events for probe failure as to whether the failure was ignored due to FailureThreshold | priority/backlog, kind/documentation, kind/cleanup, sig/node, help wanted, good first issue, triage/accepted | 25 | 2026-12-20 |
| ★★★☆☆ | [#118172](https://github.com/kubernetes/kubernetes/issues/118172) kubelet parameter(eviction-max-pod-grace-period ), not work as expected like officical comment. | kind/bug, priority/backlog, kind/documentation, sig/node, help wanted, priority/important-longterm, good first issue, triage/accepted | 48 | 2026-12-18 |
| ★★★☆☆ | [#127264](https://github.com/kubernetes/kubernetes/issues/127264) kube api audit log to a file | kind/bug, kind/support, sig/api-machinery, help wanted, triage/accepted | 10 | 2026-12-04 |
| ★★★☆☆ | [#144618](https://github.com/kubernetes/kubernetes/issues/144618) [Flaking Test] [sig-node] MirrorPod when recreating a static pod (volume failing to unmount): NFS mount does not return, static pod stays Pending | sig/node, kind/flake, help wanted, priority/important-longterm, triage/accepted | 7 | 2026-12-03 |
| ★★★☆☆ | [#144622](https://github.com/kubernetes/kubernetes/issues/144622) [Flaking Test] [sig-node] [Feature:CriProxy] specs fail when they run right after "should handle streaming timeout" or "Cgroup Driver From CRI ... CRI is outdated" | sig/node, kind/flake, help wanted, priority/important-longterm, triage/accepted | 7 | 2026-12-02 |

### [langfuse/langfuse](https://github.com/langfuse/langfuse)

| Score | Issue | Labels | Comments | Updated |
|---|---|---|---|---|
| ★★★☆☆ | [#23143](https://github.com/langfuse/langfuse/issues/23143) bug: transcript thread matching splits conversations with mixed tool_result messages | bug, feat-sessions, feat-tracing | 0 | 2026-12-31 |
| ★★★☆☆ | [#23140](https://github.com/langfuse/langfuse/issues/23140) bug(normalized-io): reasoning blocks no dialect claims drop signature and encrypted_content | bug, feat-tracing | 0 | 2026-12-31 |
| ★★☆☆☆ | [#22701](https://github.com/langfuse/langfuse/issues/22701) bug: Partial trace update un-publishes and un-bookmarks the trace | bug, feat-ingestion | 1 | 2026-12-31 |
| ★★☆☆☆ | [#21199](https://github.com/langfuse/langfuse/issues/21199) bug: OTLP ingestion bills `gen_ai.usage.reasoning_tokens` on top of `output`, double-charging OpenAI reasoning tokens | bug, feat-llm-cost-tracking, integration-otel, feat-otel, billing | 5 | 2026-12-31 |
| ★★☆☆☆ | [#22099](https://github.com/langfuse/langfuse/issues/22099) bug(sdk-python): cost_details and usage_details are dropped on span, tool, agent and other non-generation observations | bug, sdk-python, feat-llm-cost-tracking, feat-otel | 2 | 2026-12-31 |
| ★★☆☆☆ | [#18731](https://github.com/langfuse/langfuse/issues/18731) bug: stacked "Cost By Type" widget is 2x too high because Cost Type includes the "total" key | bug, 🐞❔ unconfirmed bug, feat-dashboard, feat-llm-cost-tracking, feat-metrics, dergeraet | 2 | 2026-12-31 |
| ★★☆☆☆ | [#22481](https://github.com/langfuse/langfuse/issues/22481) docs: cost_details with custom keys gets no total cost, and cost works on non-generation observations | bug, feat-llm-cost-tracking, documentation, feat-otel | 1 | 2026-12-31 |
| ★☆☆☆☆ | [#23067](https://github.com/langfuse/langfuse/issues/23067) Dataset "Add to dataset" pre-fills `expectedOutput` with trace output, which is misleading for error traces | bug, feat-datasets | 12 | 2026-12-31 |

### [nightscout/cgm-remote-monitor](https://github.com/nightscout/cgm-remote-monitor)

| Score | Issue | Labels | Comments | Updated |
|---|---|---|---|---|
| ★★★★☆ | [#7540](https://github.com/nightscout/cgm-remote-monitor/issues/7540) BASE_URL and sub-directories. | good-first-issue | 6 | 2025-07-22 |
| ★★★☆☆ | [#5742](https://github.com/nightscout/cgm-remote-monitor/issues/5742) Custom WebHook Support | help wanted, feature request | 2 | 2026-06-15 |

### [observIQ/bindplane-otel-collector](https://github.com/observIQ/bindplane-otel-collector)

| Score | Issue | Labels | Comments | Updated |
|---|---|---|---|---|
| ★★☆☆☆ | [#3861](https://github.com/observIQ/bindplane-otel-collector/issues/3861) Mirror from DBDOT: docs(updater): Correct the privileges the updater needs on Linux (#191) | dbdot-mirror-issue | 0 | 2026-12-18 |
| ★★☆☆☆ | [#3860](https://github.com/observIQ/bindplane-otel-collector/issues/3860) Mirror from DBDOT: fix(package): Never stop restarting the collector service (#190) | dbdot-mirror-issue | 0 | 2026-12-18 |
| ★★☆☆☆ | [#3786](https://github.com/observIQ/bindplane-otel-collector/issues/3786) Mirror from DBDOT: fix(ci): pass VERSION explicitly to release-test binary builds (#118) | dbdot-mirror-issue | 0 | 2026-12-17 |
| ★★☆☆☆ | [#3785](https://github.com/observIQ/bindplane-otel-collector/issues/3785) Mirror from DBDOT: refactor(updater): stamp collector identity via linker flags (#116) | dbdot-mirror-issue | 0 | 2026-11-30 |
| ★★☆☆☆ | [#3711](https://github.com/observIQ/bindplane-otel-collector/issues/3711) bindplane-agent_v2 source: self-metrics fail to export to Google Cloud with duplicate server_port / url_scheme labels | — | 0 | 2026-10-21 |
| ★★☆☆☆ | [#3674](https://github.com/observIQ/bindplane-otel-collector/issues/3674) RPM package fails to install with --prefix: package is not relocatable | — | 0 | 2026-10-01 |
| ★☆☆☆☆ | [#3857](https://github.com/observIQ/bindplane-otel-collector/issues/3857) Mirror from DBDOT: chore(release): generate SBOMs for the full build (#187) | dbdot-mirror-issue | 1 | 2026-12-18 |
| ★☆☆☆☆ | [#3781](https://github.com/observIQ/bindplane-otel-collector/issues/3781) Cannot find referenced version 1.74.1 | — | 1 | 2026-11-30 |

### [open-telemetry/opentelemetry-collector-contrib](https://github.com/open-telemetry/opentelemetry-collector-contrib)

| Score | Issue | Labels | Comments | Updated |
|---|---|---|---|---|
| ★★★★★ | [#54615](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/54615) [processor/transform] custom functions does not work in global conditions | bug, help wanted, good first issue, discussion needed, processor/transform | 7 | 2026-12-26 |
| ★★★★★ | [#52771](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/52771) Support ways to use custom dialer | enhancement, good first issue, pkg/kafka/configkafka | 7 | 2026-12-08 |
| ★★★★☆ | [#51845](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/51845) [receiver/kafka] Make the decompressed batch size limit configurable and recover from ErrDecompressTooLarge | good first issue, receiver/kafka | 6 | 2026-12-27 |
| ★★★★☆ | [#52509](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/52509) Use generated semantic conventions references instead of local ones | good first issue, priority:p2, processor/k8sattributes | 3 | 2026-12-12 |
| ★★★★☆ | [#49230](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/49230) awsfirehosereceiver per-record decompression amplification leads to remote DoS | bug, help wanted, receiver/awsfirehose | 6 | 2026-12-11 |
| ★★★★☆ | [#53747](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/53747) [exporter/prometheusremotewrite] Flat HTTP settings are silently dropped when an http block is present | good first issue, exporter/prometheusremotewrite | 9 | 2026-12-10 |
| ★★★★☆ | [#52962](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/52962) [CI CD] consider running AIX build and tests with a label | help wanted, good first issue, ci-cd | 4 | 2026-12-01 |
| ★★★★☆ | [#48079](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/48079) [pkg/pdatatest] New MTS-focused metric assertion framework | enhancement, help wanted, never stale, pkg/pdatatest | 2 | 2026-11-25 |

### [prometheus/prometheus](https://github.com/prometheus/prometheus)

| Score | Issue | Labels | Comments | Updated |
|---|---|---|---|---|
| ★★★★☆ | [#18805](https://github.com/prometheus/prometheus/issues/18805) Query functions are missing return values/no consistent docu style | help wanted, component/documentation, good first issue | 7 | 2026-12-30 |
| ★★★★☆ | [#1220](https://github.com/prometheus/prometheus/issues/1220) Preview alerts in expression browser | help wanted, kind/enhancement, component/ui, priority/P3 | 0 | 2024-02-13 |
| ★★★☆☆ | [#9848](https://github.com/prometheus/prometheus/issues/9848) Prometheus Agent: consider never moving samples to checkpoint | help wanted, kind/enhancement, priority/Pmaybe, component/agent | 7 | 2026-12-30 |
| ★★★☆☆ | [#11505](https://github.com/prometheus/prometheus/issues/11505) remote write: When ingesting, check that labels are indeed sorted lexicographically | help wanted, kind/bug, priority/P2, component/remote storage, good first issue | 43 | 2026-12-29 |
| ★★★☆☆ | [#7370](https://github.com/prometheus/prometheus/issues/7370) promtool: Allow inexact matches in exp_alerts | help wanted, kind/enhancement, priority/Pmaybe, component/promtool | 10 | 2026-12-28 |
| ★★★☆☆ | [#14926](https://github.com/prometheus/prometheus/issues/14926) feat: Avoid decay of our micro-benchmarks; test them on CI | help wanted, priority/P2, component/tests, area/ci-cd | 9 | 2026-12-27 |
| ★★★☆☆ | [#11964](https://github.com/prometheus/prometheus/issues/11964) Add support for ingesting openmetrics exemplars in promtool  | help wanted, component/tsdb | 3 | 2026-12-23 |
| ★★★☆☆ | [#12240](https://github.com/prometheus/prometheus/issues/12240) `remote_read` should support exemplars | help wanted, kind/enhancement, component/remote storage | 3 | 2026-12-15 |

### [splunk/ansible-role-for-splunk](https://github.com/splunk/ansible-role-for-splunk)

| Score | Issue | Labels | Comments | Updated |
|---|---|---|---|---|
| ★★★★★ | [#102](https://github.com/splunk/ansible-role-for-splunk/issues/102) Enhancement: Add support to perform rolling upgrades for shc and idx | enhancement, help wanted | 0 | 2021-09-15 |

### [splunk/splunk-sdk-python](https://github.com/splunk/splunk-sdk-python)

| Score | Issue | Labels | Comments | Updated |
|---|---|---|---|---|
| ★★☆☆☆ | [#871](https://github.com/splunk/splunk-sdk-python/issues/871) ML-KEM group list is not applied with verify=True or in Context.connect() | — | 0 | 2026-12-23 |
| ★★☆☆☆ | [#870](https://github.com/splunk/splunk-sdk-python/issues/870) EventWriter drops the event when output is a NamedTemporaryFile opened in text mode | — | 0 | 2026-12-21 |
| ★★☆☆☆ | [#867](https://github.com/splunk/splunk-sdk-python/issues/867) `verify=True` is not applied by `Index.attach`, AI remote tools and AI local tools | — | 0 | 2026-12-17 |
| ★★☆☆☆ | [#860](https://github.com/splunk/splunk-sdk-python/issues/860) Documentation suggestion: make TLS verification explicit in SDK connection examples | — | 0 | 2026-11-18 |
| ★★☆☆☆ | [#704](https://github.com/splunk/splunk-sdk-python/issues/704) Unverified SSL context | — | 0 | 2026-09-04 |
| ★★☆☆☆ | [#840](https://github.com/splunk/splunk-sdk-python/issues/840) mcp 2.x compatibility for splunklib.ai | — | 0 | 2026-09-03 |
| ★★☆☆☆ | [#828](https://github.com/splunk/splunk-sdk-python/issues/828) Search Result Export with SSL off doesn't work | — | 0 | 2026-08-18 |
| ★☆☆☆☆ | [#831](https://github.com/splunk/splunk-sdk-python/issues/831) `SPLUNK_HOME` absolute-path check in `splunklib.ai.tools` fails on Windows | — | 1 | 2026-08-19 |

### [traceloop/openllmetry](https://github.com/traceloop/openllmetry)

| Score | Issue | Labels | Comments | Updated |
|---|---|---|---|---|
| ★★★★☆ | [#2283](https://github.com/traceloop/openllmetry/issues/2283) 🚀 Feature: Add instruments support for httpx | enhancement, good first issue | 12 | 2026-12-29 |
| ★★★★☆ | [#417](https://github.com/traceloop/openllmetry/issues/417) 🐛 Bug Report: disabled tests for GCP / VertexAI | good first issue, help wanted, testing | 9 | 2026-11-12 |
| ★★★★☆ | [#2303](https://github.com/traceloop/openllmetry/issues/2303) 🚀 Feature: Support for Azure AI Search | enhancement, good first issue, help wanted | 16 | 2026-05-18 |
| ★★★☆☆ | [#3492](https://github.com/traceloop/openllmetry/issues/3492) 🐛 Bug Report: `opentelemetry-instrumentation-qdrant` is incompatible with `qdrant-client` version `1.16.1` | good first issue, help wanted | 13 | 2026-12-10 |
| ★★★☆☆ | [#4069](https://github.com/traceloop/openllmetry/issues/4069) 🚀 Feature: Suggestion: Add beginner-friendly example for LLM tracing | good first issue | 18 | 2026-12-10 |
| ★★★☆☆ | [#1618](https://github.com/traceloop/openllmetry/issues/1618) 🚀 Feature: Support new Pinecone APIs | good first issue, help wanted | 13 | 2026-10-28 |
| ★★★☆☆ | [#2803](https://github.com/traceloop/openllmetry/issues/2803) 🚀 Feature: Install less packages | good first issue, help wanted | 20 | 2026-10-14 |
| ★★★☆☆ | [#785](https://github.com/traceloop/openllmetry/issues/785) 🚀 Feature: Support runpod.ai | help wanted, new instrumentation | 4 | 2026-08-19 |


<!-- TRACKER:END -->

## Run metrics

<!-- METRICS:START -->

_Last run: 2026-12-31 10:42 UTC, took **95.5s**, **133** GitHub API calls, **4867/5000** rate limit remaining._

![Scrape metrics trend](assets/metrics_trend.png)

<!-- METRICS:END -->

## License

[MIT](LICENSE)
