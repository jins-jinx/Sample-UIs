# ParkGov Analytics — Revenue & Financials: Build Plan

## Context

This is a rebuild of `parkgov_analytics_revenue.html` — the Analytics > Revenue & Financials page for **ParkGov**, a government parking enforcement and revenue management system operating in Metro Manila, Philippines. Currency is Philippine Peso (₱).

**Primary audience:** Finance and admin staff reviewing revenue — not real-time operators.  
**Primary job of this page:** Answer "How are we doing on revenue, where is it coming from, and when does it happen?"

---

## What to Keep from the Original

- Sidebar navigation structure (ParkGov branding, nav items, active states)
- KPI strip: Total Revenue, Avg Daily Revenue, Collection Rate, Outstanding Fines
- Daily Revenue bar chart (parking sessions in blue `#1E40AF`, fine collections in amber `#F59E0B`)
- Revenue by Location table (Rizal Ave, Mabuhay St, Abad Santos, Matulungin St) with share bar and MoM change
- Revenue Composition panel (Parking Sessions 83% / Fine Collections 17%)
- Payment Channels breakdown (GCash 54%, Maya 31%, Internal Wallet 15%)
- Collection Health metrics (Grace-period overstays 14.2%, Citation match rate 94.6%, Avg dispute resolution 42 min, Recovered leakage ₱1,250/day)
- Liquidation Status panel (Settled ₱792,400 / In-transit ₱31,600)
- Live Transaction Log (recent feed, pulse dot indicator)
- Insight banner (anomaly callout with actionable CTA)
- Font stack: `Inter` (UI), `JetBrains Mono` (data/numbers), `DM Serif Display` (hero number)
- Icon library: Tabler Icons webfont (`https://cdn.jsdelivr.net/npm/@tabler/icons-webfont@latest/tabler-icons.min.css`)

---

## What Was Wrong (Problems Solved in This Rebuild)

1. **No date range picker** — only a 7D/30D/90D toggle on one chart. Replace with a proper date range picker in the topbar that controls the whole page.
2. **No comparison period** — deltas were hardcoded "+14% vs prior 30 days" with no way to change what you're comparing against. *(Priority feature — see below.)*
3. **No peak hours / time-of-day view** — zero visibility into when revenue happens during the day. *(Priority feature — see below.)*
4. **Duplicate transaction log** — appeared twice on the page. Keep only one instance with a "View all →" link.
5. **Jargon labels** — "Real-time gateway clearing ledger loops", "Volume allocation metrics by payment profile channels" etc. Rewrite all labels in plain finance language.
6. **Insight banner had no action** — static yellow text. Make it actionable with a CTA button.
7. **Four stacked right-column panels** — created dense, unscrollable sidebar. Consolidate using tabs where content is related (Revenue Breakdown + Payment Channels → one tabbed panel).
8. **Static canvas chart** — no interactivity. Add hover tooltips showing exact values per bar.
9. **No hierarchy** — everything felt equally important. Establish reading flow: Summary → Trend → Breakdown → Drill-down.

---

## Priority Features to Add

### Priority 1 — Comparison Period

**What it is:** The ability to choose what the current period is being compared against, so all deltas on the page update accordingly.

**Where it lives:** In the topbar filter bar, next to the date range picker. A dropdown labeled "Compare to:" with options:
- Prior period (default) — e.g. if viewing Jun 1–18, compare to May 14–31
- Same period last year — e.g. Jun 1–18, 2025
- Last month — full calendar month prior
- No comparison

**How it affects the page:**
- All KPI delta labels update (e.g. "+14% vs prior period" → "+14% vs same period last year")
- The daily revenue chart optionally overlays a second line/bar set in a muted color showing the comparison period
- The Revenue by Location table MoM column header updates to reflect the selected comparison
- KPI delta badges change color/sign accordingly

**Implementation notes:**
- Comparison data can be simulated/randomly generated for the prototype (same structure as primary data, slightly lower values)
- Store selected comparison in a JS variable `comparisonMode` and re-render all affected components on change
- The chart overlay for comparison period should use dashed bars or a muted line (e.g. `rgba(148,163,184,0.5)`) so it doesn't compete with the primary data

---

### Priority 2 — Peak Hours / Time-of-Day Breakdown

**What it is:** A visualization showing revenue distribution across 24 hours (or grouped into shift blocks), so finance and operations staff can see when revenue peaks and troughs happen.

**Where it lives:** A new panel in the main content area, positioned after the daily revenue chart and before the location breakdown table. It is a prominent addition — not a sidebar widget.

**Visualization type:** A horizontal heatmap or a grouped bar chart by hour. Recommended: **hourly bar chart** split by revenue type (parking in blue, fines in amber), with hour labels on the X axis (00:00 to 23:00, or grouped as 3-hour blocks).

**Data breakdown:**
- X axis: Hours of day (00:00, 03:00, 06:00, 09:00, 12:00, 15:00, 18:00, 21:00) — 3-hour blocks work well visually
- Y axis: Revenue in ₱
- Two series: Parking Sessions (blue) and Fine Collections (amber)
- Expected pattern: morning peak 07:00–10:00, midday plateau, evening peak 17:00–20:00, low overnight

**Additional callouts below or beside the chart:**
- Peak window: "Highest revenue: 07:00–10:00 · ₱8,240 avg"
- Lowest window: "Lowest revenue: 01:00–04:00 · ₱320 avg"
- Shift summary strip: Day Shift (06:00–14:00) / Mid Shift (14:00–22:00) / Night (22:00–06:00) with total revenue and % of daily total for each

**Implementation notes:**
- Data is simulated in JS — generate a realistic parking revenue curve (bell-curve-ish with morning and evening peaks, low overnight)
- Chart should respond to the location and payment method filters already on the page (re-generate data on filter change)
- Shift summary strip uses the same color coding as shift filter options in the filter bar

---

## Page Layout (Section Order)

```
[Topbar: Page title | Date range picker | Compare to: dropdown | Export button]

[Filter bar: Location · Shift · Payment method | Data freshness]

[Hero strip: ₱824K total (large serif) | Avg daily | Collection rate | Outstanding fines]
  ↳ All deltas show selected comparison label

[Insight banner: Anomaly text + CTA button]

[Daily Revenue chart — 7D / 30D / 90D toggle]
  ↳ Optional comparison overlay (muted, dashed)

[NEW: Peak Hours panel — hourly bar chart + shift summary strip]  ← Priority 2

[Two-column grid]
  Left:
    - Revenue by Location table (with MoM/comparison column)
  Right (stacked):
    - Tabbed panel: "Revenue Breakdown" / "Payment Channels"
    - Collection Health (2×2 metric grid)
    - Liquidation Status
    - Live Transaction Log (with "View all →")
```

---

## Design Tokens

| Token | Value |
|---|---|
| Background | `#F1F5F9` |
| Surface | `#FFFFFF` |
| Ink (primary) | `#0F172A` |
| Ink mid | `#475569` |
| Ink soft | `#94A3B8` |
| Border | `#E2E8F0` |
| Blue (primary) | `#1E40AF` |
| Blue light | `#EFF6FF` |
| Blue mid | `#3B82F6` |
| Green | `#059669` |
| Green light | `#ECFDF5` |
| Amber | `#D97706` |
| Amber light | `#FFFBEB` |
| Red | `#DC2626` |
| Red light | `#FEF2F2` |
| Border radius | `10px` (cards), `6px` (inputs/buttons) |
| Font — UI | `Inter` |
| Font — data | `JetBrains Mono` |
| Font — hero number | `DM Serif Display` |

---

## Data (Simulated — use these values)

### KPIs
| Metric | Value | Delta |
|---|---|---|
| Total Revenue (30d) | ₱824,000 | +14% |
| Avg Daily Revenue | ₱27,467 | +8% |
| Collection Rate | 87.4% | +2.1pp |
| Outstanding Fines | ₱9,000 | 3 violations |

### Revenue by Location (30d)
| Location | Parking | Fines | Total | Share | MoM |
|---|---|---|---|---|---|
| Rizal Ave | ₱294,000 | ₱52,000 | ₱346,000 | 42% | +18% |
| Mabuhay St | ₱220,000 | ₱48,000 | ₱268,000 | 32% | +11% |
| Abad Santos | ₱128,000 | ₱22,000 | ₱150,000 | 18% | –3% |
| Matulungin St | ₱52,000 | ₱8,000 | ₱60,000 | 7% | +5% |

### Revenue Composition
- Parking Sessions: ₱684,000 (83%) · 15,200 sessions
- Fine Collections: ₱140,000 (17%) · 312 citations cleared

### Payment Channels
- GCash: ₱445,000 (54%)
- Maya: ₱255,000 (31%)
- Internal Wallet: ₱124,000 (15%)

### Collection Health
- Grace-period overstays: 14.2%
- Citation match rate: 94.6%
- Avg dispute resolution: 42 min
- Recovered leakage/day: ₱1,250

### Liquidation
- Settled to main account: ₱792,400 (96.1%)
- Clearing in-transit: ₱31,600 (3.9%) — expected within 24h

### Peak Hours (simulated — generate a realistic curve)
Generate hourly parking revenue with:
- Low overnight (00:00–05:00): ₱200–₱500/hr
- Morning ramp (05:00–07:00): rising
- Morning peak (07:00–10:00): ₱3,000–₱4,500/hr
- Midday plateau (10:00–14:00): ₱1,800–₱2,500/hr
- Afternoon dip (14:00–16:00): ₱1,200–₱1,800/hr
- Evening peak (17:00–20:00): ₱2,500–₱3,800/hr
- Evening wind-down (20:00–23:00): ₱800–₱1,500/hr

Fines: roughly 15–20% of parking revenue at each hour, with a spike during 08:00–10:00 (enforcement rush).

### Shift Summary (derived from peak hours data)
- Day Shift (06:00–14:00): ~₱18,400 · 55% of daily
- Mid Shift (14:00–22:00): ~₱12,600 · 38% of daily
- Night (22:00–06:00): ~₱2,300 · 7% of daily

---

## Comparison Period — Implementation Detail

```js
// Comparison modes
const COMPARE_OPTIONS = [
  { value: 'prior',     label: 'Prior period' },
  { value: 'last_year', label: 'Same period last year' },
  { value: 'last_month',label: 'Last month' },
  { value: 'none',      label: 'No comparison' },
];

// When comparison changes:
// 1. Update all delta labels: "+14% vs [label]"
// 2. Regenerate comparison data (simulated — multiply primary by 0.82–0.93 random factor)
// 3. Redraw revenue chart with comparison overlay (muted gray bars or dashed line)
// 4. Update location table header: "vs [label]"
```

---

## Output File

Single self-contained HTML file. No external dependencies except:
- Google Fonts: `Inter`, `JetBrains Mono`, `DM Serif Display`
- Tabler Icons: `https://cdn.jsdelivr.net/npm/@tabler/icons-webfont@latest/tabler-icons.min.css`

All charts drawn on `<canvas>` using vanilla JS (no Chart.js or D3 required — keep it dependency-free).

Output filename: `parkgov_analytics_revenue_v2.html`
