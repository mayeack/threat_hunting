# HTML Hunt Report (CISO-Ready)

Every hunt report is delivered as **two files with the same basename**:

| File | Audience | Content |
|------|----------|---------|
| `hunt-report-HUNT-YYYY-###.md` | Hunt team, detection engineering, version control | Full report per [HUNT_TEMPLATES.md](HUNT_TEMPLATES.md) |
| `hunt-report-HUNT-YYYY-###.html` | **CISO and executive stakeholders** | Same content, rendered with charts and visual summaries |

**The two files must carry the same content.** The HTML is a rendering of the Markdown, not a summary of it. Every section, finding, query, table, and metric in the `.md` appears in the `.html`. The HTML adds visual artifacts (charts, badges, callouts) on top — it never removes or abridges substance. If a finding is edited in one file, update the other in the same turn.

Write the `.md` first, then render the `.html` from it. Never ship one without the other.

---

## Hard Requirements

1. **Self-contained.** One file, no external assets. Inline CSS in a `<style>` block, charts as inline SVG, any raster image as a `data:` URI. No CDN links, no external fonts, no JavaScript required to read the report — it must render correctly from a local file, an email attachment, or an air-gapped review machine.
2. **Print-clean.** The CISO will print it or export to PDF. Include the print stylesheet in the template below.
3. **No live Splunk calls.** All numbers are baked in at authoring time from the hunt's actual query results. Never embed an iframe or link that requires Splunk auth to render the report.
4. **Data accuracy.** Chart values come from real query output recorded during the Execute phase. Never invent or round-for-looks a number that appears in a chart. If a value is unknown, omit the chart rather than fabricate it.
5. **Sanitize evidence.** Escape `<`, `>`, and `&` in any log excerpt, hostname, URL, or user-supplied string before placing it in HTML. Defang URLs and IPs in evidence (`hxxp://`, `10.0.0[.]5`) so a click in the report cannot navigate to attacker infrastructure.

---

## Required Sections (in order)

The HTML report leads with the executive layer, then carries the full technical body.

1. **Header** — hunt title, Hunt ID, hunt type, hunter(s), date range, status badge, report generation date.
2. **Executive Summary** — the `.md` summary text, plus a *Bottom Line* callout: one sentence a CISO can repeat in a board meeting.
3. **At-a-Glance KPI row** — cards for: findings by highest severity, Notable Events created, incidents escalated, ATT&CK techniques hunted, hypothesis result.
4. **Charts** — see [Required Charts](#required-charts) below.
5. **Findings** — one card per finding with a severity badge, description, evidence, and recommendation. Ordered most severe first.
6. **Risk & Recommendations** — what the CISO is being asked to decide, fund, or accept. Each recommendation gets an owner and a suggested timeframe.
7. **Full technical body** — Prepare / Execute / Act phases, all queries, all tables, metrics summary, appendices. Verbatim content match with the `.md`.

Put the technical body inside `<details>` blocks so the executive view is short by default but nothing is hidden. Print styles force them open.

---

## Required Charts

Generate these as **inline SVG**, computed from the hunt's real data. Skip any chart whose underlying data the hunt did not produce, and say so in one line rather than showing an empty frame.

| Chart | Data | Form |
|-------|------|------|
| **Findings by severity** | Count of findings per severity level | Horizontal bar, one row per severity present |
| **Findings timeline** | Event counts over the hunt time range, from the primary detection query | Sparkline / area chart with the anomaly window annotated |
| **MITRE ATT&CK coverage** | Techniques hunted, marked confirmed / refuted / not-observed | Tactic-grouped tile grid |
| **Top contributors** | Top N hosts, users, or destinations by event count from the finding query | Horizontal bar, max 10 rows |
| **Detection hierarchy outcome** | Where this hunt's outputs landed (levels 1–4) | Stacked bar or four labeled tiles |

**Severity colors** (use consistently across badges, bars, and tiles):

| Severity | Fill | Text on fill |
|----------|------|--------------|
| Critical | `#7f1d1d` | `#ffffff` |
| High | `#b91c1c` | `#ffffff` |
| Medium | `#c2740c` | `#ffffff` |
| Low | `#1d6fb8` | `#ffffff` |
| Informational | `#4b5563` | `#ffffff` |

Chart rules:
- Label every bar with its numeric value — a CISO should never have to measure a bar against an axis.
- Never use color as the only signal; every colored element also carries a text label.
- Keep total chart count to what the data supports. Four accurate charts beat eight padded ones.
- Charts describe findings; they never replace the finding text.

---

## Template

Fill the `{{...}}` placeholders and delete any block whose data the hunt did not produce.

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Hunt Report {{HUNT_ID}} — {{HUNT_TITLE}}</title>
<style>
  :root{
    --crit:#7f1d1d; --high:#b91c1c; --med:#c2740c; --low:#1d6fb8; --info:#4b5563;
    --ink:#111827; --muted:#6b7280; --line:#e5e7eb; --bg:#ffffff; --panel:#f9fafb;
  }
  *{box-sizing:border-box}
  body{margin:0;background:var(--bg);color:var(--ink);
       font:15px/1.6 -apple-system,BlinkMacSystemFont,"Segoe UI",Roboto,Helvetica,Arial,sans-serif}
  .wrap{max-width:960px;margin:0 auto;padding:40px 24px 72px}
  header{border-bottom:3px solid var(--ink);padding-bottom:20px;margin-bottom:28px}
  h1{font-size:26px;margin:0 0 6px}
  h2{font-size:20px;margin:36px 0 12px;padding-bottom:6px;border-bottom:1px solid var(--line)}
  h3{font-size:16px;margin:24px 0 8px}
  .meta{color:var(--muted);font-size:13px}
  .meta span{margin-right:18px;white-space:nowrap}

  .badge{display:inline-block;padding:3px 10px;border-radius:3px;font-size:12px;
         font-weight:700;letter-spacing:.04em;text-transform:uppercase;color:#fff}
  .b-critical{background:var(--crit)} .b-high{background:var(--high)}
  .b-medium{background:var(--med)}  .b-low{background:var(--low)}
  .b-informational{background:var(--info)}

  .bottomline{background:var(--panel);border-left:5px solid var(--ink);
              padding:16px 20px;margin:20px 0;font-size:16px}
  .bottomline strong{display:block;font-size:12px;letter-spacing:.06em;
                     text-transform:uppercase;color:var(--muted);margin-bottom:4px}

  .kpis{display:grid;grid-template-columns:repeat(auto-fit,minmax(150px,1fr));gap:12px;margin:20px 0}
  .kpi{border:1px solid var(--line);border-radius:6px;padding:14px}
  .kpi .n{font-size:28px;font-weight:700;line-height:1.1}
  .kpi .l{font-size:12px;color:var(--muted);text-transform:uppercase;letter-spacing:.04em;margin-top:4px}

  .finding{border:1px solid var(--line);border-left-width:5px;border-radius:6px;
           padding:16px 20px;margin:16px 0}
  .finding.critical{border-left-color:var(--crit)} .finding.high{border-left-color:var(--high)}
  .finding.medium{border-left-color:var(--med)}   .finding.low{border-left-color:var(--low)}
  .finding.informational{border-left-color:var(--info)}
  .finding h3{margin-top:0;display:flex;align-items:center;gap:10px;flex-wrap:wrap}
  .finding dt{font-size:12px;text-transform:uppercase;letter-spacing:.04em;
              color:var(--muted);margin-top:10px}
  .finding dd{margin:2px 0 0}

  table{border-collapse:collapse;width:100%;margin:12px 0;font-size:14px}
  th,td{border:1px solid var(--line);padding:8px 10px;text-align:left;vertical-align:top}
  th{background:var(--panel);font-size:12px;text-transform:uppercase;letter-spacing:.04em}

  pre{background:#0f172a;color:#e2e8f0;padding:14px 16px;border-radius:6px;
      overflow-x:auto;font-size:13px;line-height:1.5}
  code{font-family:ui-monospace,SFMono-Regular,Menlo,monospace}

  figure{margin:20px 0}
  figcaption{font-size:12px;color:var(--muted);margin-top:6px}
  svg{max-width:100%;height:auto}

  details{border:1px solid var(--line);border-radius:6px;padding:10px 16px;margin:12px 0}
  summary{cursor:pointer;font-weight:600}
  footer{margin-top:48px;padding-top:16px;border-top:1px solid var(--line);
         font-size:12px;color:var(--muted)}

  @media print{
    body{font-size:11pt}
    .wrap{max-width:none;padding:0}
    details{border:0;padding:0}
    details>*{display:block !important}
    details:not([open])>*:not(summary){display:block !important}
    .finding,figure,table{break-inside:avoid}
    h2{break-after:avoid}
    pre{white-space:pre-wrap;background:#f3f4f6;color:#111827;border:1px solid #d1d5db}
  }
</style>
</head>
<body>
<div class="wrap">

<header>
  <h1>Hunt Report: {{HUNT_TITLE}}</h1>
  <p class="meta">
    <span><strong>{{HUNT_ID}}</strong></span>
    <span>{{HUNT_TYPE}} hunt</span>
    <span>Hunter(s): {{HUNTERS}}</span>
    <span>Data range: {{DATE_RANGE}}</span>
    <span>Status: {{STATUS}}</span>
    <span>Report generated: {{REPORT_DATE}}</span>
  </p>
</header>

<h2>Executive Summary</h2>
<div class="bottomline">
  <strong>Bottom line</strong>
  {{ONE_SENTENCE_FOR_THE_BOARD}}
</div>
<p>{{EXEC_SUMMARY_PARAGRAPHS}}</p>

<div class="kpis">
  <div class="kpi"><div class="n">{{FINDING_COUNT}}</div><div class="l">Findings</div></div>
  <div class="kpi"><div class="n">{{HIGHEST_SEVERITY}}</div><div class="l">Highest severity</div></div>
  <div class="kpi"><div class="n">{{NOTABLE_COUNT}}</div><div class="l">Notable events</div></div>
  <div class="kpi"><div class="n">{{INCIDENT_COUNT}}</div><div class="l">Incidents escalated</div></div>
  <div class="kpi"><div class="n">{{TECHNIQUE_COUNT}}</div><div class="l">ATT&amp;CK techniques</div></div>
</div>

<h2>Findings by Severity</h2>
<figure>
  <!-- One <g> per severity present. y = 10 + 34*index. Bar width = 620 * (count / max_count). -->
  <svg viewBox="0 0 720 {{10 + 34*rows}}" role="img"
       aria-label="Bar chart of finding counts by severity">
    <g transform="translate(0,10)">
      <text x="0" y="14" font-size="13" fill="#111827">Critical</text>
      <rect x="90" y="2" width="{{W}}" height="16" fill="#7f1d1d"></rect>
      <text x="{{100+W}}" y="15" font-size="13" fill="#111827">{{N}}</text>
    </g>
    <!-- repeat for High #b91c1c, Medium #c2740c, Low #1d6fb8, Informational #4b5563 -->
  </svg>
  <figcaption>{{TOTAL}} findings across {{ROWS}} severity levels. Source: hunt findings register.</figcaption>
</figure>

<h2>Activity Over the Hunt Window</h2>
<figure>
  <!-- Area chart. Map each (time, count) to x = 40 + i*(660/(n-1)), y = 180 - 150*(count/max). -->
  <svg viewBox="0 0 720 210" role="img" aria-label="Event volume over the hunt time range">
    <line x1="40" y1="180" x2="700" y2="180" stroke="#e5e7eb"></line>
    <line x1="40" y1="20"  x2="40"  y2="180" stroke="#e5e7eb"></line>
    <polygon points="{{X0}},180 {{POINTS}} {{XN}},180" fill="#1d6fb8" fill-opacity="0.18"></polygon>
    <polyline points="{{POINTS}}" fill="none" stroke="#1d6fb8" stroke-width="2"></polyline>
    <!-- Annotate the anomaly window: -->
    <rect x="{{AX}}" y="20" width="{{AW}}" height="160" fill="#b91c1c" fill-opacity="0.10"></rect>
    <text x="{{AX}}" y="16" font-size="11" fill="#b91c1c">{{ANOMALY_LABEL}}</text>
    <text x="40" y="198" font-size="11" fill="#6b7280">{{START_TIME}}</text>
    <text x="640" y="198" font-size="11" fill="#6b7280">{{END_TIME}}</text>
    <text x="4"  y="24"  font-size="11" fill="#6b7280">{{MAX}}</text>
  </svg>
  <figcaption>{{METRIC_LABEL}} per {{BUCKET}}. Source: <code>{{SPL_SNIPPET}}</code></figcaption>
</figure>

<h2>MITRE ATT&amp;CK Coverage</h2>
<figure>
  <!-- One tile per technique, grouped by tactic. Fill: confirmed #b91c1c,
       refuted #4b5563, not observed #ffffff with #e5e7eb stroke. -->
  <svg viewBox="0 0 720 {{HEIGHT}}" role="img" aria-label="ATT&amp;CK techniques hunted by tactic">
    <text x="0" y="14" font-size="12" font-weight="700" fill="#111827">{{TACTIC}}</text>
    <rect x="0" y="24" width="150" height="30" fill="{{FILL}}" stroke="#e5e7eb"></rect>
    <text x="8" y="43" font-size="12" fill="{{TEXT}}">{{TECHNIQUE_ID}} {{SHORT_NAME}}</text>
  </svg>
  <figcaption>
    <span class="badge b-high">Confirmed</span>
    <span class="badge b-informational">Refuted</span>
    &nbsp;Unfilled = hunted, not observed.
  </figcaption>
</figure>

<h2>Findings</h2>
<!-- Repeat, most severe first. Class and badge must match the severity. -->
<div class="finding critical">
  <h3>{{FINDING_TITLE}} <span class="badge b-critical">Critical</span></h3>
  <dl>
    <dt>Description</dt><dd>{{DESCRIPTION}}</dd>
    <dt>Evidence</dt><dd>{{EVIDENCE_DEFANGED_AND_ESCAPED}}</dd>
    <dt>Business impact</dt><dd>{{WHAT_THIS_MEANS_FOR_THE_ORG}}</dd>
    <dt>Recommendation</dt><dd>{{RECOMMENDATION}}</dd>
    <dt>Notable event</dt><dd>{{RULE_NAME_OR_NOT_CREATED}}</dd>
  </dl>
</div>

<h2>Risk &amp; Recommendations</h2>
<table>
  <thead><tr><th>Recommendation</th><th>Rationale</th><th>Owner</th><th>Timeframe</th><th>Priority</th></tr></thead>
  <tbody><tr><td>{{REC}}</td><td>{{WHY}}</td><td>{{OWNER}}</td><td>{{WHEN}}</td><td>{{PRIORITY}}</td></tr></tbody>
</table>

<h2>Technical Detail</h2>

<details>
  <summary>Prepare phase — hypothesis, ABLE scope, data sources</summary>
  {{PREPARE_SECTION_HTML}}
</details>

<details>
  <summary>Execute phase — queries and analysis</summary>
  {{EXECUTE_SECTION_HTML_INCLUDING_ALL_SPL_IN_PRE_BLOCKS}}
</details>

<details>
  <summary>Act phase — notable events, detections, gaps</summary>
  {{ACT_SECTION_HTML}}
</details>

<details>
  <summary>Metrics summary</summary>
  {{METRICS_TABLE_HTML}}
</details>

<details>
  <summary>Appendix — full query log, notable event log, references</summary>
  {{APPENDIX_HTML}}
</details>

<footer>
  Hunt conducted with the PEAK framework (Prepare, Execute, Act with Knowledge).
  Companion Markdown report: <code>{{MD_FILENAME}}</code>.
  All figures derived from Splunk query results captured {{DATE_RANGE}}.
</footer>

</div>
</body>
</html>
```

---

## Pre-Delivery Checklist

Run through this before telling the user the report is ready:

- [ ] `.md` and `.html` exist, same basename, same directory
- [ ] Every section, finding, and query in the `.md` is present in the `.html`
- [ ] Every number in a chart traces to a recorded query result
- [ ] No external references — no CDN, no remote font, no remote image, no Splunk-authenticated link
- [ ] Evidence strings HTML-escaped; URLs and IPs defanged
- [ ] Severity badges, bar fills, and finding border colors agree for each finding
- [ ] Executive Summary and Bottom Line readable by a non-technical reader
- [ ] Every recommendation has an owner and a timeframe
- [ ] Opened in a browser and print-previewed — no clipped charts, no overflowing tables
