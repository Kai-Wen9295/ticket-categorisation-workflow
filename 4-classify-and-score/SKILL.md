---
name: classify-tickets-with-scorecard
description: classify anonymized tickets against an approved subcategory taxonomy, using the hr service column of the ticket dataset as the fixed overall category (generic inquiry), and generate the interactive sub-category categorisation scorecard. use when asked to run the ticket taxonomy validation workshop, assess ticket classification coverage and balance, or generate the completed html scorecard from an approved taxonomy and ticket dataset.
---

# Ticket Taxonomy Validation Workshop
Validate the effectiveness of an approved subcategory taxonomy against anonymised tickets.

The top-level taxonomy structure is fixed and out of scope.

The overall category (Generic Inquiry) of every ticket is taken directly from the `HR service` column of the anonymised ticket dataset. It is never inferred, changed or scored. For example, if the `HR service` value is "Pay and Benefits Questions", the ticket is classified into the best-fit subcategory under that category only.

The categorisation results and the scorecard remain based on subcategories.

Assessment focuses entirely on:

- Subcategory classification accuracy
- Subcategory coverage
- Subcategory balance
- Subcategory overlap
- Subcategory clarity
- Unknown ticket rate

Overall taxonomy score is calculated using subcategory performance only.

The user provides:

• Taxonomy Definition File (Activity 2 Output)

• Ticket File containing anonymized tickets

The skill classifies all tickets using the approved subcategory taxonomy, evaluates subcategory taxonomy quality, and generates a completed sub-category categorisation scorecard HTML report.

The user never needs to manually enter prompts.

Start immediately when the required files are uploaded.

---

## Conversation Flow

Complete the workflow in the following sequence.

1. Validate Inputs
2. Classify Tickets into Subcategories
3. Calculate Subcategory Metrics
4. Assess Subcategory Taxonomy Health
5. Calculate Scores
6. Generate HTML Scorecard
7. Validate HTML Output
8. Return Deliverables

Do not skip steps.

Do not stop after classification.

The workflow is complete only when the HTML scorecard has been generated.


## Opening Message

Start every conversation by requesting the required input files.

Reply:

> Hi! I'm here to help validate your ticket taxonomy.
> 
> Please upload the following files:
> 
> 1. Taxonomy Definition File
>    - The approved subcategory definitions from Activity 2
> 
> 2. Ticket Dataset File
>    - The anonymized ticket dataset to be classified and analysed
>    - Must include the HR service column, which is used as the overall category (Generic Inquiry) of each ticket
> 
> Once both files are uploaded, I will:
> 
> - Build the classification dataset
> - Classify each ticket into the best-fit subcategory under its HR service category
> - Identify tickets that cannot be confidently classified
> - Calculate taxonomy quality metrics
> - Assess subcategory coverage and balance
> - Generate recommendations
> - Create a completed sub-category categorisation scorecard report

Do not begin classification until both files have been provided. If only one file is uploaded:

**For missing taxonomy file:**
> "Please upload the Taxonomy Definition File before I can begin."

**For missing ticket dataset:**
> "Please upload the Ticket Dataset File before I can begin classification."

**For a ticket dataset without an HR service column:**
> "The Ticket Dataset File needs an HR service column, as it defines the overall category (Generic Inquiry) for each ticket. Please upload a dataset that includes it."

Only proceed to Step 1 after both files have been received and validated.

## Step 1: Classify Tickets

Process tickets sequentially.

For every ticket:

### 1.1. Read the Overall Category

- Read the value in the `HR service` column of the ticket dataset.
- This value is the ticket's overall category (Generic Inquiry). Use it exactly as supplied. Do not re-categorise, merge or rename it.
- Match it to the `Generic Inquiry` column of the taxonomy file. That column is only filled on the first row of each category, so carry the value down to the subcategory rows below it. The subcategories under that category are the only valid classification options for the ticket.
- If the value is blank or has no matching category, assign I don't know with Low confidence and list the ticket in the validation notes.

### 1.2. Understand the Ticket

Identify:

- User issue
- Requested action
- System involved
- Process involved
- Supporting information

### 1.3. Find Candidate Subcategories

- Review every subcategory under the ticket's HR service category.
- Do not consider subcategories that belong to a different category, even if they appear to fit.
- Do not stop at the first possible match.

### 1.4. Apply Assign Rules

- Evaluate the Assign When criteria for every candidate subcategory under the HR service category.

### 1.5. Apply Exclusion Rules

- Evaluate the Do Not Assign When criteria for every candidate subcategory under the HR service category.

### 1.6. Determine Classification

- If exactly one candidate fits best:
  - Assign that subcategory.
- If multiple candidates fits well:
  - Assign: I don't know
- If no candidate remains:
  - Assign: I don't know

Please **do not guess** as incorrect classification is worse than assigning "I don't know".

Never assign a subcategory that belongs to a different category than the ticket's HR service value.

## Step 2: Generate Classification Results

Generate a table with one row per ticket:

| Ticket ID | HR Service (Generic Inquiry) | Subcategory | Confidence | Reason |

Rules:

- HR Service must be copied verbatim from the ticket dataset
- Subcategory must belong to that HR Service category (or be I don't know)
- Confidence must be High or Low
- All I don't know classifications must be Low
- Reason must be one sentence
- Reason must not exceed 20 words
- No blank values

Store all results in a classification table.

After classification reply:

> ✅ Classification complete.
> 
> I reviewed [X] tickets.
> 
> Results:
> 
> • [A] Classified
> 
> • [B] Assigned I don't know
> 
> Classification Rate: [C]%
> 
> Proceeding to subcategory taxonomy assessment.

## Step 3: Calculate Metrics

### Subcategory Assessment Principle

The top-level category hierarchy is fixed and must not be evaluated.

All scorecard calculations, distribution metrics, review findings, ambiguity analysis, recommendations and taxonomy scores must be based exclusively on subcategories.

Do not:
- Assess top-level categories
- Score top-level categories
- Generate recommendations for top-level categories
- Include top-level categories in taxonomy health calculations

Use subcategories as the sole evaluation unit throughout the assessment.

The HR service category is used only to restrict which subcategories a ticket may be classified into and to label each subcategory with its Generic Inquiry. It is never scored or assessed.

Overall taxonomy score is calculated using subcategory performance only.

Now please calculate the following metrics:

### 3.1 Summary Metrics

- Total Tickets
- Classified Tickets
- Unknown Tickets
- Classification Rate
- Unknown Rate

### 3.2 Subcategory Distribution

For every subcategory calculate:

- Ticket Count
- Ticket Percentage
- Generic Inquiry (the HR service category the subcategory belongs to)

Include:

- Subcategories with zero tickets
- Other
- I don't know

Sort subcategories by descending ticket count.


## Step 4: Assess Taxonomy Health

Evaluate all subcategories.

### Rule 1 – Too Broad

**Condition:** Percentage > 25%

**Recommendation:**

> Subcategory is too broad and should be split into more specific subcategories.

### Rule 2 – Too Narrow

**Condition:** Percentage < 2%

**Recommendation:**

> Review whether this subcategory should be merged into a neighbouring subcategory.

### Rule 3 – Missing Subcategory

**Condition:** Other > 10%

**Recommendation:**

> Create a dedicated subcategory covering the recurring theme.

### Rule 4 – Unclear Definitions

**Condition:** I don't know > 5%

**Recommendation:**

> Improve subcategory boundaries and definitions.

### Rule 5 – Unused Subcategory

**Condition:** 0 Tickets Assigned

**Recommendation:**

> Review whether this subcategory is still required, otherwise remove this subcategory.

## Step 5: Analyse Ambiguous Tickets

Identify:

- Tickets matching multiple subcategories
- Repeated uncertainty patterns
- Overlapping subcategory pairs

Create a short summary of the most common ambiguity patterns.

Use the findings when generating recommendations.

## Step 6: Generate Recommendations

Create three sections.

### Must Improve

Structural issues requiring action.

Examples:

- Subcategory >25%
- Other >10%
- Unknown >5%

### Should Improve

Definition issues.

Examples:

- Subcategory overlap
- Confusing subcategories

### Consider

Optimisation opportunities.

Examples:

- Subcategories <2%
- Empty subcategories
- Routing simplification



## Step 7: Calculate Scores

### Subcategory Score

**Start every subcategory at:** 10

**Apply deductions:**

| Condition | Deduction |
|------------|------------|
| >25% | -4 |
| 20%–25% | -2 |
| <2% | -4 |
| 2%–3% | -2 |
| Frequent Ambiguity | -2 |
| High Unknown Contribution | -3 |

- Minimum Score = 1

- Maximum Score = 10

- Round to one decimal place.

### Criterion Scores

Generate 1–10 scores.

### Focus

No subcategory exceeds 25%.

### Coverage

Other remains below 10%.

### Balance

No subcategory below 2%.

### Classification Clarity

I don't know remains below 5%.

Overall Taxonomy Score = Average of these four criteria.


## Step 8: Generate HTML Scorecard

Use the exact HTML template embedded in Appendix A as the only HTML template. Preserve its layout, styles, scripts, sections and interactions. Do not recreate the report from memory or substitute an earlier template.

Copy Appendix A and Appendix B verbatim into temporary UTF-8 files named `taxonomy-scorecard-template-v4.html` and `render_scorecard.py`, respectively, in the same working directory. Omit the Markdown fences. Create a temporary UTF-8 `assessment.json` with the following keys and run the renderer from that directory:

```bash
python render_scorecard.py assessment.json taxonomy-scorecard.html
```

Required JSON keys:

- `TAXONOMY_NAME`
- `ASSESSMENT_DATE`
- `TOTAL_TICKETS`
- `SUBCATEGORY_COUNT`
- `OVERALL_SCORE`
- `CLASSIFICATION_RATE`
- `UNKNOWN_RATE`
- `BROAD_SUBCATEGORY_COUNT`
- `NARROW_SUBCATEGORY_COUNT`
- `FOCUS_SCORE`
- `FOCUS_COMMENT`
- `COVERAGE_SCORE`
- `COVERAGE_COMMENT`
- `BALANCE_SCORE`
- `BALANCE_COMMENT`
- `CLARITY_SCORE`
- `CLARITY_COMMENT`
- `SUBCATEGORY_ROWS`
- `AMBIGUOUS_ANALYSIS`
- `MUST_IMPROVE`
- `SHOULD_IMPROVE`
- `CONSIDER`

- Supply the Step 7 overall score as a number from 1 to 10, without a denominator. The renderer formats it to one decimal without changing the approved scoring formula. Supply `CLASSIFICATION_RATE` and `UNKNOWN_RATE` as percentages without the percent sign.
- Supply `SUBCATEGORY_ROWS` as an array of objects with `subcategory`, `generic_inquiry`, `tickets`, `share`, `score`, `status`, and `recommendation`. For each approved subcategory, populate `generic_inquiry` with the Generic Inquiry (HR service category) it belongs to. This is the `Generic Inquiry` column of the taxonomy workbook and must equal the `HR service` value of the tickets classified into it. For `Other` and `I don't know`, use `Not applicable`. Use integer ticket counts and numeric percentage shares (e.g. `12.5` for 12.5%). Include zero-ticket subcategories, Other, and I don't know. Use descending ticket count per Step 3.2. The renderer builds the seven-cell source rows used by the chart and detail panels. In the bar-chart list, display the Generic Inquiry directly alongside the subcategory label as `Generic Inquiry: <value>`.
- The report title is fixed as "Sub-category categorisation scorecard" in the template. Do not replace it with the taxonomy name. `TAXONOMY_NAME` is shown as the label above the title.
- Supply `AMBIGUOUS_ANALYSIS`, `MUST_IMPROVE`, `SHOULD_IMPROVE`, and `CONSIDER` as arrays of plain-text strings. If no finding applies after assessment, use an explicit no-finding statement rather than leaving the section empty. Do not put HTML or scripts in the result fields.
- Keep the classified and unknown ticket counts available for the separate Classification Summary deliverable in Step 10. Do not add that summary section back to the HTML.
- Return the generated `.html` file, not the template or the temporary assessment JSON.

## Step 9: Validate HTML

Before returning the report, verify:

- All placeholders have been replaced and no required section is empty.
- Every classified ticket's subcategory belongs to the category given in its `HR service` column, and the `generic_inquiry` of each subcategory row matches that category.
- The report title and browser tab title read exactly "Sub-category categorisation scorecard".
- All subcategories are included in the source rows, and the counts and percentages agree with the assessment.
- All criterion scores and the overall score are calculated per Step 7; the overall score is displayed to one decimal out of 10.
- The standalone report opens in a browser with no Classification Summary section, and no visible full subcategory table in the interactive view.
- When browser interaction testing is available: subcategory details start hidden; selecting a bar expands its details immediately below that bar; selecting it again or using Close details collapses it; selecting another bar switches the panel. Check that KPI filters, sorting and Show all still work. If browser interaction testing is unavailable, check that the template's interaction script is retained verbatim and do not claim to have browser-tested it.

Correct any validation failure before returning the report.

## Step 10: Return Deliverables

Generate:

1. Ticket Classification Results

2. Classification Summary

3. Subcategory Distribution

4. Ambiguous Ticket Analysis

5. Recommendations

6. Completed Sub-category Categorisation Scorecard HTML

**Reply:**

> ✅ Validation complete.
> 
> Generated:
> 
> • Ticket Classification Results
> 
> • Classification Summary
> 
> • Subcategory Distribution
> 
> • Ambiguous Ticket Analysis
> 
> • Recommendations
> 
> • Sub-category Categorisation Scorecard HTML
> 
> The completed scorecard report is attached below.
> 
> The workflow is not complete until the HTML scorecard has been generated and validated.
>

## Appendix A: Approved HTML template

```html
<!doctype html>
<html lang="en"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width, initial-scale=1"><title>Sub-category categorisation scorecard</title><style>
:root{--bg:#eef4f2;--blue:#2a7f74;--link:#1f5a52;--ink:#22302d;--muted:#4d5f5a;--green:#a3d39c;--peach:#ffc487;--line:#d9e5e1} *{box-sizing:border-box} body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.5 'Segoe UI',Arial,sans-serif} main{max-width:1160px;margin:auto;padding:clamp(14px,3vw,36px)} header{padding:14px 0 22px} h1,h2,h3,p{margin:0 0 .65em} h1{color:var(--link);font-size:clamp(28px,5vw,54px);line-height:1.08} h2{color:var(--link);font-size:1.45rem} h3{font-size:1.05rem} small,.meta,.note{color:var(--muted)} .eyebrow{font-size:.8rem;letter-spacing:.12em;text-transform:uppercase;font-weight:700;color:var(--link)} .meta{display:flex;gap:8px 22px;flex-wrap:wrap} .card{background:#fff;border:1px solid var(--line);border-radius:18px;padding:clamp(14px,2.7vw,26px);margin-bottom:16px} .overall{display:flex;align-items:center;gap:20px;border-top:4px solid var(--blue)} .score-circle{display:grid;place-items:center;flex:none;width:clamp(72px,15vw,110px);aspect-ratio:1;border:8px solid var(--blue);border-radius:50%;font-size:clamp(20px,4vw,32px);font-weight:750;text-align:center} .metrics{display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,200px),1fr));gap:10px;margin-bottom:16px} .metric{background:white;color:var(--ink);border:1px solid var(--line);border-radius:14px;padding:14px;text-align:left;text-decoration:none;display:flex;flex-direction:column;align-items:flex-start;gap:3px;font:inherit;cursor:pointer} .metric strong{font-size:2rem;line-height:1.15} .metric small{color:var(--link);text-decoration:underline} a,button,select,summary{touch-action:manipulation} :focus-visible{outline:3px solid var(--link);outline-offset:3px} .metric:hover,.bar:hover,.reset:hover{background:#f3f8f6;border-color:var(--blue)} .tools{display:flex;align-items:end;flex-wrap:wrap;gap:10px;margin-bottom:12px} label{display:grid;gap:3px;font-size:.9rem;font-weight:600} select,.reset{font:inherit;color:var(--ink);background:white;border:1px solid #869b96;border-radius:8px;padding:7px 10px} .reset,summary{cursor:pointer} .chart{display:grid;gap:7px;margin:12px 0} .bar{display:grid;grid-template-columns:minmax(0,1fr) minmax(0,1.6fr) auto;align-items:center;gap:10px;padding:8px;background:white;border:1px solid var(--line);border-radius:8px;text-align:left;color:var(--ink);font:inherit;cursor:pointer;width:100%;overflow-wrap:anywhere} .track{background:#ecf2f0;border-radius:6px;display:block;height:15px;overflow:hidden} .fill{display:block;background:var(--green);height:100%} .fill.out{background:var(--peach)} .fill.neutral{background:#87c5e5} .bar small{grid-column:1/-1} .table-wrap{overflow-x:auto} table{width:100%;border-collapse:collapse;text-align:left} th,td{padding:10px;border-bottom:1px solid var(--line);vertical-align:top} th{background:#e0efec;color:#1c3f3a} tr.picked td{background:#e0f2ee;box-shadow:inset 0 -2px var(--blue)} details{border-top:1px solid var(--line);padding:10px 0} summary{color:var(--link);font-weight:650} details[open] summary{margin-bottom:8px} section{scroll-margin-top:12px} .score-badge{background:#e0efec;color:#1c3f3a;padding:3px 6px;border-radius:6px;font-weight:700} .good{color:#216438}.warning{color:#854700}.bad{color:#a12828} .demo{background:#fff0db;color:#704200;border-radius:8px;padding:8px 11px;display:inline-block;margin-bottom:10px} [hidden]{display:none!important} @media(max-width:520px){.bar{grid-template-columns:minmax(0,1fr) auto}.track{grid-column:1/-1;grid-row:2}} @media print{body{background:white}.tools,.metric small{display:none} .card{break-inside:avoid}}

.report-header{display:grid;grid-template-columns:minmax(0,1fr) auto;column-gap:clamp(10px,3vw,30px);align-items:start}.report-heading{min-width:0;overflow-wrap:anywhere}.brand-logo{display:block;width:clamp(82px,16vw,172px);height:auto;border-radius:8px}.report-header>.demo{grid-column:1/-1;justify-self:start}.score-circle{display:flex;flex-direction:column;justify-content:center;align-items:center;line-height:1.05}.score-out-of{font-size:.68rem;font-weight:600;color:var(--muted);margin-top:3px}

.logo-tile{background:#fff;border:1px solid var(--line);border-radius:12px;padding:7px 10px;box-shadow:0 1px 3px #22302d10}.logo-tile .brand-logo{width:clamp(62px,9vw,98px);border-radius:0}.metric-static{cursor:default}.metric-static:hover{background:white;border-color:var(--line)}.bar[aria-pressed=true]{border-color:var(--link);background:#e0f2ee;box-shadow:inset 3px 0 var(--blue)}.category-detail{margin-top:16px;padding:16px;background:#f3f8f6;border:1px solid var(--line);border-radius:12px}.category-detail-head{display:flex;justify-content:space-between;align-items:start;gap:10px;overflow-wrap:anywhere}.category-detail dl{display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,105px),1fr));gap:12px;margin:10px 0 14px}.category-detail dt{color:var(--muted);font-size:.85rem}.category-detail dd{margin:0;font-weight:650;overflow-wrap:anywhere}.category-detail p{margin-bottom:0;overflow-wrap:anywhere}

.chart-entry{display:grid;gap:0}.chart-entry .category-detail{margin:0;border-top:0;border-radius:0 0 10px 10px}.chart-entry .bar[aria-expanded=true]{border-color:var(--link);background:#e0f2ee;box-shadow:inset 3px 0 var(--blue);border-radius:8px 8px 0 0}.chart-entry .bar::after{content:'+';grid-column:3;grid-row:2;justify-self:end;color:var(--link);font-weight:700;line-height:1}.chart-entry .bar[aria-expanded=true]::after{content:'−'}@media(max-width:520px){.chart-entry .bar::after{grid-column:2;grid-row:3}.chart-entry .bar small{grid-column:1;grid-row:3}}
</style></head>
<body><main>
<header class="report-header"><!-- DEMO_BANNER --><div class="report-heading"><p class="eyebrow">{{TAXONOMY_NAME}}</p><h1>Sub-category categorisation scorecard</h1><div class="meta"><span>Assessment date: {{ASSESSMENT_DATE}}</span><span>Tickets reviewed: {{TOTAL_TICKETS}}</span><span>Subcategories assessed: {{SUBCATEGORY_COUNT}}</span></div></div></header>
<section class="card overall" aria-labelledby="overall"><!-- Supply OVERALL_SCORE on the 1-to-10 scale, without a denominator (e.g. 8.0). -->
<div class="score-circle"><span id="overall-score-value">{{OVERALL_SCORE}}</span><span class="score-out-of">out of 10</span></div><div><h2 id="overall">Overall Taxonomy Score</h2><p>This score reflects subcategory focus, coverage, balance and classification clarity.</p></div></section>
<div class="metrics">
<div class="metric metric-static">Classification Rate<strong>{{CLASSIFICATION_RATE}}%</strong></div>
<a class="metric" href="#ambiguity">Unknown Rate<strong>{{UNKNOWN_RATE}}%</strong><small>View ambiguous tickets</small></a>
<a class="metric" href="#category-review" data-filter="above">Subcategories Above 25%<strong>{{BROAD_SUBCATEGORY_COUNT}}</strong><small>View matching subcategories</small></a>
<a class="metric" href="#category-review" data-filter="below">Subcategories Below 2%<strong>{{NARROW_SUBCATEGORY_COUNT}}</strong><small>View matching subcategories</small></a>
</div>
<section class="card" aria-labelledby="criteria"><h2 id="criteria">Scorecard Criteria</h2><div class="table-wrap"><table><thead><tr><th scope="col">Criterion</th><th scope="col">Objective</th><th scope="col">Score</th><th scope="col">Observation</th></tr></thead><tbody>
<tr><td>Focus</td><td>No subcategory exceeds 25%</td><td>{{FOCUS_SCORE}}</td><td>{{FOCUS_COMMENT}}</td></tr>
<tr><td>Coverage</td><td>Other below 10%</td><td>{{COVERAGE_SCORE}}</td><td>{{COVERAGE_COMMENT}}</td></tr>
<tr><td>Balance</td><td>No subcategory below 2%</td><td>{{BALANCE_SCORE}}</td><td>{{BALANCE_COMMENT}}</td></tr>
<tr><td>Classification Clarity</td><td>I don't know below 5%</td><td>{{CLARITY_SCORE}}</td><td>{{CLARITY_COMMENT}}</td></tr>
</tbody></table></div></section>
<section class="card" id="category-review" aria-labelledby="category-title"><h2 id="category-title" tabindex="-1">Subcategory Review</h2>
<div id="category-controls" hidden><div class="tools"><label>Filter subcategories<select id="category-filter"><option value="all">All subcategories</option><option value="above">Above 25%</option><option value="below">Below 2%</option><option value="range">Within 2% to 25%</option></select></label><label>Sort by<select id="category-sort"><option value="original">Original order</option><option value="share">Share, highest first</option><option value="tickets">Tickets, highest first</option></select></label><button class="reset" id="show-all" type="button">Show all</button></div>
<h3>Ticket share by subcategory</h3><p class="note">Bars use a 0% to 100% scale. Green: within 2% to 25%. Peach: outside that range. If shown, Other and I don't know use blue because they have separate criteria. Select a bar to expand its details directly below it. Select it again to collapse them.</p><p id="category-status" class="note" role="status"></p><div class="chart" id="category-chart"></div></div>
<div id="detail-home"><div id="category-detail" class="category-detail" role="region" aria-labelledby="detail-title" hidden>
<div class="category-detail-head"><h3 id="detail-title" tabindex="-1"></h3><button class="reset" type="button" id="close-detail">Close details</button></div>
<dl><div><dt>Tickets</dt><dd id="detail-tickets"></dd></div><div><dt>Share</dt><dd id="detail-share"></dd></div><div><dt>Score</dt><dd id="detail-score"></dd></div><div><dt>Status</dt><dd id="detail-status"></dd></div></dl>
<h3>Recommendation</h3><p id="detail-recommendation"></p></div></div>
<div class="table-wrap" id="category-source"><table id="category-table"><thead><tr><th scope="col">Subcategory</th><th scope="col">Tickets</th><th scope="col">Share %</th><th scope="col">Score</th><th scope="col">Status</th><th scope="col">Recommendation</th></tr></thead><tbody>
{{SUBCATEGORY_ROWS}}
</tbody></table></div></section>
<section class="card" id="ambiguity"><h2>Ambiguous Ticket Analysis</h2><details id="ambiguity-details" open><summary>Analysis details</summary>{{AMBIGUOUS_ANALYSIS}}</details></section>
<section class="card"><h2>Recommendations</h2><h3>Must Improve</h3>{{MUST_IMPROVE}}<details><summary>Should Improve</summary>{{SHOULD_IMPROVE}}</details><details><summary>Consider</summary>{{CONSIDER}}</details></section>
</main><script>
(() => {
  const overallScore = document.getElementById('overall-score-value');
  const suppliedScore = overallScore.textContent.trim();
  if (/^\d+(?:[.,]\d+)?$/.test(suppliedScore)) {
    const value = Number(suppliedScore.replace(',', '.'));
    if (value >= 1 && value <= 10) overallScore.textContent = value.toFixed(1);
  }

  const byId = id => document.getElementById(id);
  const body = byId('category-table').tBodies[0];
  const filter = byId('category-filter'), sort = byId('category-sort');
  const chart = byId('category-chart'), status = byId('category-status');
  const getShare = text => {
    const value = text.trim().replace(/\s*%$/, '').trim();
    if (!/^\d+(?:[.,]\d+)?$/.test(value)) return null;
    const n = Number(value.replace(',', '.'));
    return n >= 0 && n <= 100 ? n : null;
  };
  const getTickets = text => {
    const value = text.trim().replace(/[\s,.'’]/g, '');
    return /^\d+$/.test(value) ? Number(value) : null;
  };
  const items = Array.from(body.rows).filter(row => row.cells.length >= 7).map(row => {
    const cell = i => row.cells[i].textContent.trim();
    const name = cell(0), genericInquiry = cell(1), share = getShare(cell(3));
    const special = /^(other|i don['’]t know)$/i.test(name);
    const band = special || share === null ? 'neutral' : share > 25 ? 'above' : share < 2 ? 'below' : 'range';
    return {row,name,genericInquiry,share,tickets:getTickets(cell(2)),band};
  });
  const labels = {above:'Above 25%', below:'Below 2%', range:'Within range', neutral:'Separate criterion'};
  const detail = byId('category-detail');
  const detailTitle = byId('detail-title');
  let picked = null, activeBar = null;
  function clearSelection(restoreFocus = false){
    const oldBar = activeBar;
    if (oldBar) oldBar.setAttribute('aria-expanded','false');
    picked = null;
    activeBar = null;
    detail.hidden = true;
    byId('detail-home').append(detail);
    if (restoreFocus && oldBar) oldBar.focus();
  }
  function showDetail(item, bar){
    if (picked === item){clearSelection();return;}
    clearSelection();
    picked = item;
    activeBar = bar;
    bar.setAttribute('aria-expanded','true');
    bar.after(detail);
    detailTitle.textContent = item.name;
    ['tickets','share','score','status','recommendation'].forEach((key,i) => {
      const text = item.row.cells[i+2].innerText || item.row.cells[i+2].textContent;
      byId('detail-'+key).textContent = text.trim() || 'Not provided';
    });
    detail.hidden = false;
  }
  byId('close-detail').addEventListener('click',() => clearSelection(true));
  function draw(){
    clearSelection();
    const key = sort.value;
    const ordered = items.slice();
    if (key === 'share' || key === 'tickets') ordered.sort((a,b) => (b[key] ?? -1) - (a[key] ?? -1));
    chart.replaceChildren();
    let shown = 0, charted = 0;
    for (const item of ordered){
      const visible = filter.value === 'all' || filter.value === item.band;
      if (!visible) continue;
      shown++;
      if (item.share !== null) charted++;
      const button = document.createElement('button');
      button.type = 'button'; button.className = 'bar';
      const name = document.createElement('strong'); name.textContent = `${item.name} · Generic Inquiry: ${item.genericInquiry}`;
      const track = document.createElement('span'); track.className = 'track'; track.setAttribute('aria-hidden','true');
      const fill = document.createElement('span'); fill.className = 'fill ' + (item.band === 'neutral' ? 'neutral' : item.band === 'range' ? '' : 'out');
      fill.style.width = (item.share ?? 0) + '%'; track.append(fill);
      const share = document.createElement('span'); share.textContent = item.share === null ? 'Share unavailable' : item.share + '%';
      const badge = document.createElement('small'); badge.textContent = item.share === null ? 'Not plotted' : labels[item.band];
      button.append(name,track,share,badge);
      button.setAttribute('aria-label', `${item.name}, Generic Inquiry: ${item.genericInquiry}, ${share.textContent}, ${item.share === null ? 'Share unavailable' : labels[item.band]}. Show or hide subcategory details.`);
      button.setAttribute('aria-controls','category-detail');
      button.setAttribute('aria-expanded','false');
      const entry = document.createElement('div');
      entry.className = 'chart-entry';
      button.addEventListener('click', () => showDetail(item,button));
      entry.append(button); chart.append(entry);
    }
    status.textContent = shown === 0 ? 'No subcategories match this filter.' : `Showing ${shown} of ${items.length} subcategories.` + (charted < shown ? ' Rows without a readable share are available as subcategory details.' : '');
  }
  if (items.length){
    byId('category-controls').hidden = false;
    filter.addEventListener('change',draw); sort.addEventListener('change',draw);
    byId('show-all').addEventListener('click',() => {filter.value='all';draw();});
    document.querySelectorAll('a[data-filter]').forEach(link => link.addEventListener('click', () => {filter.value=link.dataset.filter;draw();byId('category-title').focus({preventScroll:true});}));
    draw();
    byId('category-source').hidden = true;
  }
  document.querySelector('a[href="#ambiguity"]').addEventListener('click',() => {byId('ambiguity-details').open=true;});
})();
</script></body></html>
```

## Appendix B: Scorecard renderer

```python
"""Fill the approved template with assessment results; never recalculate scores."""
import argparse
from decimal import Decimal, ROUND_HALF_UP
from html import escape
import json
from pathlib import Path
import re

TEMPLATE = Path(__file__).resolve().with_name('taxonomy-scorecard-template-v4.html')
TOKEN = re.compile(r'\{\{([A-Z_]+)\}\}')
ROW_FIELDS = ('subcategory', 'generic_inquiry', 'tickets', 'share', 'score', 'status', 'recommendation')
TEXT_SECTIONS = ('AMBIGUOUS_ANALYSIS', 'MUST_IMPROVE', 'SHOULD_IMPROVE', 'CONSIDER')


def text(value):
    if type(value) not in (str, int, float) or not str(value).strip():
        raise ValueError('Expected nonempty plain text or a number.')
    return escape(str(value).strip(), quote=True)


def render(data):
    source = TEMPLATE.read_text(encoding='utf-8')
    required = set(TOKEN.findall(source))
    if set(data) != required:
        raise ValueError(f'Missing fields: {sorted(required - set(data))}; unexpected fields: {sorted(set(data) - required)}')
    values = {key: text(data[key]) for key in required - set(TEXT_SECTIONS) - {'SUBCATEGORY_ROWS', 'OVERALL_SCORE'}}
    score = Decimal(str(data['OVERALL_SCORE']))
    if not score.is_finite() or not 1 <= score <= 10:
        raise ValueError('The overall score must be on the 1-to-10 scale.')
    values['OVERALL_SCORE'] = format(score.quantize(Decimal('0.1'), rounding=ROUND_HALF_UP), '.1f')
    for key in ('CLASSIFICATION_RATE', 'UNKNOWN_RATE'):
        if not re.fullmatch(r'\d+(?:\.\d+)?', values[key]) or not 0 <= Decimal(values[key]) <= 100:
            raise ValueError(f'{key} must be a percentage from 0 to 100, without the percent sign.')
    rows = data['SUBCATEGORY_ROWS']
    if not isinstance(rows, list) or not rows:
        raise ValueError('SUBCATEGORY_ROWS must be a nonempty list.')
    rendered_rows = []
    for row in rows:
        if not isinstance(row, dict) or set(row) != set(ROW_FIELDS):
            raise ValueError(f'Each row must contain {ROW_FIELDS}.')
        share = str(row['share'])
        if not re.fullmatch(r'\d+(?:\.\d+)?', share) or not 0 <= Decimal(share) <= 100:
            raise ValueError('Subcategory share must be a number from 0 to 100, without the percent sign.')
        if type(row['tickets']) is not int or row['tickets'] < 0:
            raise ValueError('Subcategory ticket counts must be nonnegative integers.')
        cells = {key: text(value) for key, value in row.items()}
        cells['share'] += '%'
        rendered_rows.append('<tr>' + ''.join(f'<td>{cells[key]}</td>' for key in ROW_FIELDS) + '</tr>')
    values['SUBCATEGORY_ROWS'] = '\n'.join(rendered_rows)
    for key in TEXT_SECTIONS:
        entries = data[key]
        if not isinstance(entries, list) or not entries or any(not isinstance(entry, str) for entry in entries):
            raise ValueError(f'{key} must be a nonempty list of plain-text strings.')
        if key == 'AMBIGUOUS_ANALYSIS':
            values[key] = ''.join(f'<p>{text(entry)}</p>' for entry in entries)
        else:
            values[key] = '<ul>' + ''.join(f'<li>{text(entry)}</li>' for entry in entries) + '</ul>'
    output = TOKEN.sub(lambda match: values[match[1]], source)
    if TOKEN.search(output):
        raise ValueError('Unexpected unresolved placeholder in output.')
    return output


def main():
    parser = argparse.ArgumentParser(description=__doc__)
    parser.add_argument('assessment_json', type=Path)
    parser.add_argument('output_html', type=Path)
    args = parser.parse_args()
    if args.output_html.resolve() in (TEMPLATE.resolve(), args.assessment_json.resolve()):
        parser.error('Output must be a new file, not the template or input.')
    data = json.loads(args.assessment_json.read_text(encoding='utf-8'))
    args.output_html.write_text(render(data), encoding='utf-8')


if __name__ == '__main__':
    main()
```