# Health Monitor — Product Requirements

**Purpose:** Provide a single, bundled web application that continuously evaluates the health of configured applications and services, exposes their current condition, and lets operators investigate the health checks and metrics behind that condition.

## 1. Delivery and architecture constraints

| ID | Requirement | Acceptance criteria | Priority |
|---|---|---|---|
| ARCH-01 | The backend shall be implemented in Java using Quarkus. | The production service builds and runs as a Quarkus application; health-monitor backend code is Java. | Must |
| ARCH-02 | The frontend shall be packaged with the Quarkus application and delivered in one deployable container image. | The frontend build output is copied into the Quarkus application's `src/main/resources/META-INF/resources` (or equivalent Quarkus static-resource location); one image serves UI and API. | Must |
| ARCH-03 | The preferred frontend implementation shall use Lit. An alternative is acceptable only if it compiles to static browser assets suitable for ARCH-02. | The selected frontend emits static HTML/CSS/JS assets with no separate runtime server. | Must |
| ARCH-04 | The application shall expose a documented configuration schema and validate configuration at startup. | Invalid YAML produces actionable validation errors and prevents monitoring with ambiguous configuration. | Must |
| ARCH-05 | The application should provide REST endpoints for the UI to retrieve the service list, selected health-check scope, check results, metric results, and calculated status when using a separate client-side frontend. Server-rendered options such as PrimeFaces or Qute may access backend services without REST. | If REST is used, its API contract is documented; server-rendered implementations may use in-process backend access. | Should |

## 2. Configuration requirements

| ID | Requirement | Acceptance criteria | Priority |
|---|---|---|---|
| CFG-01 | Operators shall configure any number of monitored applications/services through YAML. | A configuration can contain 0..N service definitions; the UI/API reflects all valid definitions after reload/restart. | Must |
| CFG-02 | Each service definition shall include a stable identifier, display name, base URL or host, optional port, and one or more health endpoints. | Configuration validation rejects missing IDs, duplicate IDs, malformed URLs, or endpoint definitions without a path/type. | Must |
| CFG-03 | Health endpoints shall support `startup`, `readiness`, and `liveness` types. | A service can configure one or more endpoints per type; results retain type and endpoint identity. | Must |
| CFG-04 | Each service should support configuration of the polling interval for health and metrics checks, with an application-level default. | When configured, the interval is used for the service; an omitted value falls back to the documented default. | Should |
| CFG-05 | Operators shall configure watched metrics per service, including metric name/query, source endpoint, type, unit (where applicable), status criticality (`amber` or `red`), and one or more thresholds. | Configuration supports Counter and Gauge at minimum and validation detects unsupported types/missing threshold values. | Must |
| CFG-06 | Metric thresholds shall support direction and comparison semantics appropriate to the metric (for example, `>=`, `>`, `<=`, `<`). | A configured threshold is evaluated deterministically against each sampled value. | Must |
| CFG-07 | The configuration shall support timeouts, optional request headers/auth references, and TLS verification settings needed to reach health/metrics endpoints. Secrets shall not be stored in plaintext in source-controlled YAML. | Connection settings are configurable; secret values are read through supported secret references/environment variables. | Should |
| CFG-08 | *(Optional)* Operators may configure log patterns per service and assign a status criticality (`amber` or `red`) to each match. | Pattern matches appear as health signals and affect the overall status according to their configured status criticality. | Could |

## 3. Health evaluation rules

| ID | Requirement | Acceptance criteria | Priority |
|---|---|---|---|
| EVAL-01 | The system shall evaluate configured health endpoints and watched metrics on their configured intervals. | Results record target, check time, duration, outcome/value, and error detail where applicable. | Must |
| EVAL-02 | A service is **green** when all considered health checks are UP/OK and no considered metric breaches a configured threshold. | Given healthy endpoint results and no breaches, calculated state is green. | Must |
| EVAL-03 | A service is **amber** when all considered health checks are UP/OK and one or more metrics with status criticality `amber` breach a threshold, with no red condition. | Given an amber-criticality metric breach and no red condition, calculated state is amber. | Must |
| EVAL-04 | A service is **red** when a considered health check is DOWN/failed, or a metric with status criticality `red` breaches a threshold. | Either condition takes precedence over green and amber. | Must |
| EVAL-05 | Red shall take precedence over amber; amber shall take precedence over green. | Mixed results always resolve Red > Amber > Green. | Must |
| EVAL-06 | On initial view, the overall state shall consider all configured health-check types and all configured metrics. | The default API/UI scope is “All checks” and the returned state uses all types. | Must |
| EVAL-07 | Users shall be able to filter/recalculate the displayed view by health-check type (`startup`, `readiness`, `liveness`, or `all`) and by metric status criticality (`amber` or `red`). | Changing a filter updates the list/detail state and clearly labels the applied scope; the underlying raw results remain available. | Must |
| EVAL-08 | The system shall distinguish an unreachable/timed-out/invalid response from a confirmed UP response and show the reason. | Failure detail includes endpoint, failure category, timestamp, and safe diagnostic message. | Must |
| EVAL-09 | The system should remember and display the latest evaluation status for each service; historical results and status trends are not required. | The latest status, its evaluation time, and the current check/metric results are available for display; prior evaluations need not be retained. | Should |

## 4. User experience requirements

| ID | Requirement | Acceptance criteria | Priority |
|---|---|---|---|
| UX-01 | The landing view shall list every configured service and show its current aggregate status with a clear green/amber/red visual indicator. | Each row/card contains name, indicator, status text, and last checked time; color is not the only status signal. | Must |
| UX-02 | The UI shall use a circular indicator, light, or equivalent compact status marker that is accessible to color-blind users. | Marker has text/status label, sufficient contrast, and non-color cue such as icon or word. | Must |
| UX-03 | Selecting a service shall reveal its details below the service list without losing the selected context. | Details identify the selected service and include health checks and watched metrics. | Must |
| UX-04 | Service details shall show each health-check result, type, endpoint, last check time, duration, and diagnostic state/error. | A user can identify which endpoint caused a non-green overall state. | Must |
| UX-05 | Service details shall show watched metric name, type, latest value/unit, configured threshold(s), criticality, evaluation result, and last sampled time. | A user can identify which metric breached and why it changes the status. | Must |
| UX-06 | The UI shall offer health-check-type and metric status-criticality filters, with “All” selected by default. | Available filter choices are clear and the active filter is visibly indicated. | Must |
| UX-07 | The UI should refresh automatically at a documented cadence and offer a manual refresh action. | Last refreshed time is shown; manual refresh updates data without a full page reload. | Should |

## 5. Reliability, security, and operability

| ID | Requirement | Acceptance criteria | Priority |
|---|---|---|---|
| OPS-01 | Failed calls to one monitored service shall not prevent evaluation or display of other services. | Tests demonstrate isolation of a failing target. | Must |
| OPS-02 | The monitor should enforce per-request timeouts and bounded concurrency. | Slow/unreachable services should not exhaust request workers or indefinitely delay a refresh cycle. | Should |
| OPS-03 | The monitor shall log configuration failures and evaluation errors without exposing credentials or secret values. | Security review/test confirms secret redaction. | Must |
| OPS-04 | The app shall expose its own liveness/readiness health endpoints. | Deployment platform can probe the Health Monitor independently of monitored targets. | Must |
| OPS-05 | The app shall emit operational logs for polling and evaluation activity. | Logs provide useful information about polling and evaluation outcomes without exposing credentials or secret values. | Must |

## 6. Proposed YAML model

```yaml
monitor:
  defaultInterval: 30s
  services:
    - id: orders
      name: Orders API
      baseUrl: https://orders.internal
      port: 8443
      interval: 30s
      connection:
        timeout: 5s
        tlsVerify: true
        authRef: ${ORDERS_MONITOR_TOKEN}
      healthEndpoints:
        - type: readiness
          path: /q/health/ready
        - type: liveness
          path: /q/health/live
      metrics:
        - name: http_server_requests_total
          endpoint: /q/metrics
          type: Counter
          criticality: amber
          threshold: { operator: ">=", value: 1000, window: 5m }
        - name: jvm_memory_used_bytes
          endpoint: /q/metrics
          type: Gauge
          criticality: red
          threshold: { operator: ">=", value: 1610612736 }
      # optional:
      # logPatterns:
      #   - pattern: "(?i)out of memory"
      #     criticality: red
```

## 7. UI wireframe

```
┌───────────────────────────────────────────────────────────────────────────────────────┐
│ HEALTH MONITOR                              All checks ▾   All status criticalities ▾  ↻ Now │
│ 12 services · last refreshed 14:32:05                                                   │
├───────────────────────────────────────────────────────────────────────────────────────┤
│ SERVICES                                                                              │
│ ● Orders API                         GREEN       All checks OK              14:32:02 │
│ ● Payments API                       AMBER       1 amber metric           14:32:01 │
│ ● Inventory                          RED         Readiness endpoint down    14:31:59 │
│ ● Customer Profile                   GREEN       All checks OK              14:32:00 │
├───────────────────────────────────────────────────────────────────────────────────────┤
│ SELECTED SERVICE: Payments API                                         ● AMBER         │
│ https://payments.internal:8443  ·  interval 30s  ·  last evaluated 14:32:01           │
│                                                                                         │
│ Health checks                                                                        │
│ TYPE          ENDPOINT                 RESULT   LAST CHECK       DURATION             │
│ Readiness     /q/health/ready          UP       14:32:01         82 ms                │
│ Liveness      /q/health/live           UP       14:32:01         41 ms                │
│                                                                                         │
│ Watched metrics                                                                      │
│ METRIC                     TYPE      VALUE       THRESHOLD       CRITICALITY  STATE   │
│ payment_declines_total     Counter   1,024       ≥ 1,000 / 5m    Amber        AMBER   │
│ jvm_memory_used_bytes      Gauge     0.9 GiB     ≥ 1.5 GiB       Red          OK      │
│                                                                                         │
│ Why amber? payment_declines_total breached its amber threshold.                      │
└───────────────────────────────────────────────────────────────────────────────────────┘
```

### Interaction notes
- The service list is the primary scan surface; status text and icons accompany color.
- The filter selections determine the scope used for the displayed state; **All checks** and **All status criticalities** are defaults.
- Selecting a row populates the details region beneath it. On narrow screens, details follow the selected row.
- Any down endpoint or red-criticality metric is explicitly called out in a “Why this status?” line.

## 8. Recommended GitHub Project workflow

1. Create a GitHub Project using the **Board** layout with a single-select **Status** field (`Backlog`, `Ready`, `In progress`, `Done`).
2. Import `github-project-requirements.csv`, mapping `Title` to the project title and `Status`, `Type`, and `Priority` to corresponding project fields. Map `Body` to the item body/notes field where supported; otherwise keep it as the authoritative acceptance-criteria reference when creating linked issues.
3. Start all items in `Backlog`; triage Must items into `Ready` before implementation. Use `Type` to group architecture, configuration, evaluation, UX, and operations work.
4. If repository issues are required, create issues from the imported draft items or import the same rows through the repository issue workflow, then add the resulting issues to the Project.

## 9. Scope decisions to confirm before implementation

1. **Metrics protocol:** confirm Prometheus/OpenMetrics scraping versus custom JSON endpoints (the proposed YAML supports either endpoint reference, but parser/evaluator details differ).
2. **Secrets:** confirm the secret delivery mechanism for endpoint credentials and other sensitive configuration.
3. **Configuration lifecycle:** choose restart-only configuration or file-watch reload.
4. **Optional logs:** confirm source and transport for log patterns (file, API, stream, or existing log platform) before committing to CFG-08.
