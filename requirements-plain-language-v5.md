# Health Monitor — Requirements in Plain Language (v5)

A rewrite of `Health_Monitor_requirements_v5.md` that is organised around **what people need to do**, not around technical categories. Every v5 ID (e.g. `EVAL-03`) is shown in the **Ref** column so you can trace back to the source.

This replaces `requirements-plain-language.md`, which was based on the earlier version. Section 9 lists what changed.

**Priority key:** **Must** = needed for first release · **Should** = important, can follow shortly after · **Could** = nice to have

---

## 1. What are we building?

A small web app that keeps an eye on other applications and tells you, at a glance, whether each one is healthy.

- **Who uses it:** operators / support engineers who need to know "is anything broken, and what?"
- **How it works:** it regularly asks each monitored service "are you OK?" and reads its numbers (memory, request counts, etc.). It compares those against limits you set, and shows a **green / amber / red** light per service.
- **How it is set up:** a YAML file lists the services and limits. No database or admin screen.
- **How it is delivered:** one container image containing both the website and the backend.
- **What it remembers:** only the **latest** result for each service. There is no history or trend view.

---

## 2. How the colour is decided

Three kinds of signal feed the colour:

| Signal | What it is |
|---|---|
| **Health check** | A web address on the service that answers "up" or "down". Three types: *startup* (has it finished starting?), *readiness* (can it take traffic?), *liveness* (is it alive?). |
| **Metric** | A number the service publishes, e.g. memory used. Two kinds are required: **Counter** (only goes up, e.g. total requests) and **Gauge** (goes up and down, e.g. memory). |
| **Threshold** | A limit you set on a metric, e.g. "memory ≥ 1.5 GiB". Each metric is marked **amber** or **red**: this is its *status criticality*, i.e. the colour the service turns if the limit is broken. |

**The rules:**

| Colour | When | Meaning |
|---|---|---|
| 🔴 **Red** | Any health check is down or failed, **or** a metric marked *red* breaks its limit | Something is wrong now |
| 🟠 **Amber** | All health checks are up, **but** a metric marked *amber* breaks its limit | Heads-up, not an outage |
| 🟢 **Green** | All health checks are up and no limit is broken | All good |

If signals disagree, the worst one wins: **Red beats Amber beats Green.**

> **Simpler than before:** you now mark each metric directly as `amber` or `red`. There is no separate "warning/critical → colour" mapping to configure.

---

## 3. What the user can do

### 3.1 See the state of everything

| # | The system must… | Done when… | Priority | Ref |
|---|---|---|---|---|
| 1 | Open on a list of **every** configured service, each showing its colour, a status word, and when it was last checked | A user can scan the list and spot problems without clicking anything | Must | UX-01 |
| 2 | Never rely on colour alone to show status | Each indicator also has a word (GREEN/AMBER/RED) or icon, with enough contrast for colour-blind users | Must | UX-02 |
| 3 | Start with **all** checks and **all** metrics counted | On first load, the colour reflects everything configured, and the screen says so | Must | EVAL-06 |
| 4 | Let the user narrow the view by **check type** (all / startup / readiness / liveness) and by **metric status criticality** (all / amber / red) | "All" is selected by default; changing a filter recalculates the displayed colours; the active filter is clearly shown; the underlying raw results stay available | Must | UX-06, EVAL-07 |
| 5 | Refresh itself automatically and offer a **Refresh now** button | Last-refreshed time is visible; refreshing does not reload the whole page. The refresh interval is documented | Should | UX-07 |

### 3.2 Understand *why* something isn't green

| # | The system must… | Done when… | Priority | Ref |
|---|---|---|---|---|
| 6 | Show a service's details **below the list** when it is clicked, keeping the selection visible | The panel names the selected service and shows its checks and metrics | Must | UX-03 |
| 7 | List each **health check** with its type, address, result, last check time, duration and any error | A user can tell exactly which endpoint made the service non-green | Must | UX-04 |
| 8 | List each **watched metric** with its name, type, latest value and unit, the limit, criticality, result and sample time | A user can tell which metric broke a limit and why that changes the colour | Must | UX-05 |
| 9 | Say in one sentence **why** the service has its current colour (e.g. "payment_declines_total breached its amber threshold") | Any down endpoint or red metric is explicitly named | Must | Wireframe interaction note |
| 10 | Tell apart **"unreachable"**, **"timed out"**, **"invalid response"** and **"confirmed up"** | A failure shows the endpoint, the failure category, the time, and a safe (no secrets) message | Must | EVAL-08 |
| 11 | Remember the **latest** status of each service | The latest status, when it was evaluated, and the current check and metric results can be shown. Earlier results do **not** need to be kept | Should | EVAL-09 |

---

## 4. How the system checks services

| # | The system must… | Done when… | Priority | Ref |
|---|---|---|---|---|
| 12 | Check every health endpoint and metric on a schedule | Each result records what was checked, when, how long it took, the outcome/value, and any error | Must | EVAL-01 |
| 13 | Apply the colour rules in section 2 | Test cases for green, amber, red and mixed cases all produce the expected colour | Must | EVAL-02, EVAL-03, EVAL-04, EVAL-05 |
| 14 | Compare metrics against limits using `>=`, `>`, `<=` or `<` | The same value always gives the same answer | Must | CFG-06 |

---

## 5. How an operator sets it up (YAML)

| # | The system must… | Done when… | Priority | Ref |
|---|---|---|---|---|
| 15 | Support **any number** of services (including none) | Every valid service in the file appears in the UI after a restart/reload | Must | CFG-01 |
| 16 | Require each service to have a **unique ID**, a display name, a base URL or host, an optional port, and at least one health endpoint | Missing IDs, duplicate IDs, malformed URLs, or endpoints with no path/type are rejected | Must | CFG-02 |
| 17 | Support **startup, readiness and liveness** endpoints, several of each if needed | Results remember which type and which endpoint they came from | Must | CFG-03 |
| 18 | Allow a **check interval** per service, with an app-wide default | A service without its own interval uses the documented default | Should | CFG-04 |
| 19 | Allow **watched metrics** per service: name or query, where to read it, type (Counter or Gauge), unit, **amber or red** criticality, and limit(s) | Unsupported types or missing limit values are rejected | Must | CFG-05 |
| 20 | **Validate the whole file at startup** and publish a documented schema | Bad config gives clear, actionable error messages and monitoring does not run on ambiguous settings | Must | ARCH-04 |
| 21 | Allow **timeouts, custom headers/credentials, and TLS settings** per service | Secrets come from environment variables or secret references — **never** typed into the source-controlled file | Should | CFG-07 |
| 22 | *(Optional)* Allow **log patterns** (e.g. "out of memory") marked amber or red | A match shows up as a signal and affects the colour like a metric breach | Could | CFG-08 |

---

## 6. Reliability, security and monitoring of the monitor

| # | The system must… | Done when… | Priority | Ref |
|---|---|---|---|---|
| 23 | Keep working when one monitored service fails | A broken or slow service never stops the others from being checked or shown (proven by tests) | Must | OPS-01 |
| 24 | Limit how long each check can take and how many run at once | A slow service can't use up all workers or hold up a refresh cycle | Should | OPS-02 |
| 25 | Never write secrets to logs | A security review/test confirms credentials are masked in configuration and evaluation errors | Must | OPS-03 |
| 26 | Have its **own** liveness and readiness endpoints | The hosting platform can check the Health Monitor itself, independent of the services it watches | Must | OPS-04 |
| 27 | Write **logs** about checking and evaluation | Logs show useful polling and evaluation outcomes, with no credentials or secrets | Must | OPS-05 |

---

## 7. Technical constraints (how it must be built)

| # | Constraint | Done when… | Priority | Ref |
|---|---|---|---|---|
| 28 | Backend in **Java with Quarkus** | It builds and runs as a Quarkus application | Must | ARCH-01 |
| 29 | **One container image** serves both the UI and the API | Frontend build output is placed in Quarkus's static-resources folder (`META-INF/resources`) or equivalent | Must | ARCH-02 |
| 30 | Frontend uses **Lit** (another framework is OK only if it produces plain static files) | The result is HTML/CSS/JS with no separate frontend server | Must | ARCH-03 |
| 31 | If the UI is a separate browser-side app, provide a documented **REST API** for it | The UI can load services, selected scope, check results, metric results and calculated status. Server-rendered options (PrimeFaces, Qute) may reach the backend directly instead of via REST | Should | ARCH-05 |

---

## 8. Decisions still needed

| # | Question | Affects |
|---|---|---|
| 1 | **Metrics format:** Prometheus/OpenMetrics text, or custom JSON endpoints? | CFG-05, EVAL-01 |
| 2 | **Secrets:** how are credentials delivered to the monitor (env vars, secret store…)? | CFG-07 |
| 3 | **Config changes:** restart only, or automatic reload when the file changes? | CFG-01 |
| 4 | **Logs:** where would log patterns be read from (file, API, stream, existing log platform)? | CFG-08 |

### Points in v5 worth confirming

These aren't open questions in the source, but they look inconsistent and could cause confusion later:

1. **Lit vs. server-rendered.** ARCH-05 now allows PrimeFaces or Qute, which render on the server. But ARCH-03 says an alternative to Lit is acceptable only if it produces static files, which server-rendered options don't. Are PrimeFaces/Qute allowed or not?
2. **One or two limits per metric.** CFG-05 says "one or more thresholds", but each metric has a single amber/red marker, and the YAML example has one limit per metric. To get "amber at 80%, red at 95%" on the same metric, would you list the metric twice, or should a metric be able to hold both?
3. **Config reload.** The earlier version had a requirement for safe reload; it is gone, but decision 3 above still asks about it. Is reload now purely an optional choice?
4. **Wireframe is behind.** `Health_Monitor_UI_wireframe_v1.html` still uses the old wording ("Warning" / "Critical", "All criticalities", "1 warning metric"). v5 says "Amber" / "Red", "All status criticalities", "1 amber metric".
5. **CSV is behind.** v5 section 8 tells you to import `github-project-requirements.csv`, but that file still holds the old 38 requirements (including removed ones such as UX-08, CFG-09 and OPS-06).

---

## 9. What changed from the previous version

| Area | Before | Now (v5) |
|---|---|---|
| Colour mapping | Each metric had a criticality (e.g. warning / critical), mapped to a colour in config (CFG-07) | Each metric is marked **amber** or **red** directly; the mapping requirement is **removed** |
| Config reload | Safe reload without rebuilding (CFG-09), *Should* | **Removed** as a requirement |
| History | Bounded recent history with previous status and change time | **Latest status only**; history and trends explicitly not required |
| Screen states | Loading, empty, stale and config-error states were required (UX-08), *Must* | **Removed** |
| Sign-in / access control | Authentication with read-only baseline (OPS-05), *Should* | **Removed** (identity provider no longer an open question) |
| Monitor's own metrics | Structured logs **and** basic metrics (OPS-06) | **Logs only** (OPS-05) |
| REST API | *Must* | *Should*, and only needed for a separate browser-side frontend |
| Check interval (CFG-04) | *Must* | *Should* |
| Timeouts and concurrency limits (OPS-02) | *Must* | *Should* |
| Filter by criticality | By criticality level | By amber / red |

**Total:** 34 requirements, down from 38, shown as 31 rows here because related ones are combined (UX-06 + EVAL-07 in row 4; EVAL-02 to EVAL-05 in row 13). Row 9 comes from the wireframe notes, not from a numbered requirement.

| Priority | Count |
|---|---|
| Must | 27 |
| Should | 6 |
| Could | 1 |

---

## 10. Glossary

- **Service** — an application you want to monitor.
- **Health endpoint** — a web address on a service that reports up/down.
- **Metric** — a number published by a service.
- **Counter / Gauge** — a number that only increases / a number that can go up and down.
- **Threshold** — a limit on a metric.
- **Status criticality** — whether breaking a metric's limit turns the service **amber** or **red**.
- **Scope** — which checks and metrics currently count towards the displayed colour (set by the filters).
