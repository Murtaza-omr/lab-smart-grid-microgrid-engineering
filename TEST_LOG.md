# TEST_LOG — LAB 63 Smart Grid & Microgrid Engineering Lab

Date: 2026-12-30. Builder self-tests only (local build; NOT published).
The 20-tester round and publishing are done by the parent agent after this
build. No live browser/iPhone was available to the builder.

## Builder self-tests
- `node --check` on both extracted scripts (main + animation v2): PASS.
- Node DOM-stub harness (862 assertions, all PASS) loading the real page
  scripts: default metrics, 14 finite KPIs, i18n completeness (every
  `data-i18n` key present in Arabic and English, dictionary parity),
  Sabouna routing (current-values local in both languages, general questions
  not hijacked, identity/contact/compliance local, fetch payload to
  `https://sabouna-ai-production.up.railway.app/api/assistant/chat` with
  history ≤ 10), CSV apply/reset/sample source labelling, export rows finite
  with bilingual labels and labelled source, language toggle RTL↔LTR
  re-render, hero scene draw operations, footer contacts/credit, no API-key
  or password field, no provider mention, mobile CSS guards (viewport,
  `minmax(min(...))` grids, panel `calc(100vw - 24px)`, nav horizontal
  scroll, `prefers-reduced-motion`, content never `opacity:0`).
- Independent Python recomputation of every default matched the page exactly:
  peak 850 kW, energy 14,872.5 kWh, load factor 72.904%, PV 7,629.20 kWh,
  wind 3,072 kWh, renewable fraction 67.137%, self-sufficiency 70.942%,
  import 4,321.62 kWh, export 544.71 kWh, curtailed 171.49 kWh, unmet 0,
  diesel 97.46 kWh / 26.315 L / CO₂ 70.525 kg, charged 1,431.58 kWh,
  discharged 1,900 kWh, cycles 1.1875, final SOC 10%, shifted 291.48 kWh,
  peak 850→806 kW (shaved 44, $528/month), Δf −0.080 Hz, RoCoF −0.100 Hz/s,
  nadir −0.200 Hz, ΔV 0.07964 kV (0.724%), hosting 3,314.7 kW (thermal
  3,620.0), current 44.20 A, losses 4.396 kW, SAIDI 56.16 min, SAIFI 0.48,
  CAIDI 1.95 h, ENS 11,232 kWh, availability 99.9893%, cash flow
  $576,882.72/yr, NPV $3,216,799.33, payback 5.8937 yr, CRF 0.087185,
  LCOE-lite $0.109503/kWh (after the 20-agent fix below; originally $0.064842 before net grid cost was included). These exact values are asserted in the harness.
- Strict CSV rejection probes (16 cases, all rejected with line numbers):
  bad header, duplicate/out-of-order hour, 23 rows, 25 rows, formula cell,
  blank line, stray spaces, negative, NaN text, extra column, garbage after
  closing quote, negative underflow `-1e-999`, fractional hour, timestamp
  gap, invalid calendar date (2026-02-30), value above cap. Accepted:
  BOM+CRLF, quoted numerics, `hour,...` and `timestamp,...` 24-row files.
- Edge cases (no NaN/Infinity in any metric): zero battery + zero PV/wind,
  islanded (unmet 1,548.7 kWh, curtailed 716.2 kWh), extreme droop 20%
  (Δf −5 Hz) and 0.01% (Δf −0.0002 Hz), zero diesel/grid (unmet
  4,419.1 kWh), PV 1,000,000 kWp, zero interruption events (SAIDI 0,
  CAIDI null → "—" with explanation), 0% discount rate, Q-absorb pf 0.5.
- Invalid-input stale-clearing: droop 0 invalidates module 4 and its KPI
  shows "—"; overlapping/inverted demand-response windows invalidate
  module 3 only.

## 20-agent testing round — bugs found and fixed (2026-12-30)
Twenty tester agents reviewed the build; all verified findings were fixed
locally (still NOT published by the fixer):
1. Sample generation: validated with the same specs (base ≤ peak, caps),
   valid 0 respected, localized error, no "sample loaded" log before acceptance.
2. Strict-number underflow: `0e5`/`0.0e-5` accepted; genuine `1e-999` rejected.
3. LCOE-lite understated: numerator now includes annual net grid cost
   (365×(import×price − export×export price)); default LCOE-lite changed
   $0.064842 → $0.109503/kWh (displayed $0.1095). NPV/cash flow unchanged.
   Disclosed in section 7 note/equation, README and MODEL_NOTES.
4. Reliability: aggregate Σ(Nᵢ·rᵢ) ≤ 8760·N_T validation (availability can no
   longer go negative); total/event customers and economic life are integers.
5. Tiny denominators: realistic floors (feeder kV/pf/ampacity/H/resp MW/
   system MVA/freq limit/life) plus per-section post-compute finite checks
   with localized errors; literal ∞ replaced by localized
   "not voltage-limited"; LCOE null at zero served energy explained.
6. CSV errors fully localized (structured keys, line numbers kept) and
   re-rendered on language toggle; accepted status stores kind/source as
   keys; hourly headers re-render on toggle even when dispatch is invalid.
7. Validation errors use localized field labels (no raw ids), cross-field
   errors localized, `aria-invalid` on offending fields.
8. Sabouna: ~20 s AbortController fetch timeout; local answers while busy;
   input not cleared on dropped submit; server `error` never shown verbatim
   (localized unavailable instead); SAIDI+NPV chip answers both; keyword gaps
   fixed («كم الذروة؟»/"What's my peak?", «كيف أصدّر النتائج؟», dead
   `\bcertif\b`); "current values" respects per-section validity; history
   and DOM capped at 50; `aria-expanded` on FAB, `aria-label` on input;
   touchstart/touchmove pupil tracking.
9. Export source labelled per metric honestly (synthetic PV/wind shape vs
   CSV pv_kW column vs mixed dispatch vs profile+tariff vs
   dispatch+economics inputs); UTF-8 BOM on CSV exports; csvEscape
   neutralizes leading `= + - @` in text cells (negative numbers untouched).
10. SOC chart axis fixed at 100 (no ×1.12 → 112%); failed export no longer
    logs a CSV rejection; no-op reset no longer logs; DR-invalid exclusion
    noted in economics; DR creating a new peak warns; frequency status
    considers nadir vs limit, not only steady state; feeder note/status
    disclose gross-injection basis; pf not required at unity Q; grid limit
    fields disabled/not required when islanded.
11. Visual/mobile: KPI/card tilt via pointer delegation (works for
    later-rendered KPIs and wide cards, pointer:fine only); hover/active/
    disabled styles incl. visible disabled inputs, icon hover, table
    zebra/hover; Sabouna panel `dvh` after `vh` fallback; textarea (and
    Sabouna input) 16 px; language button pinned outside the nav scroll
    strip; footer links ≥44 px; hero canvas loop fully stops when hidden/
    off-screen (IntersectionObserver) and resumes on return; hourly table
    gained a curtailment column; self-sufficiency labelled (مبسّط)/
    (simplified) with diesel-counts-as-local note; wind mean CF labelled
    "before clamping" with a clamp warning; chart/hero aria-labels
    localized; `.tblwrap`/`.eq` focusable; skip target `tabindex=-1`;
    CSV text/file ~1 MB cap with localized error; invalid-path canvas
    realloc guard.
12. README: hourly table located in section 2 (not dashboard top); exact
    button name «تحليل وتطبيق CSV» / "Analyze & apply CSV".

Fix-round verification: `node --check` PASS on both scripts; DOM-stub
harness re-run (219 assertions main + 9 animation, all PASS) covering
unchanged defaults (peak 850 kW, energy 14,872.5 kWh, NPV $3,216,799.33,
cash flow $576,882.72/yr), new default LCOE-lite $0.1095033401/kWh, and a
spot-check of every fix above; static checks for the CSS/HTML items PASS;
i18n Arabic/English key parity asserted.

## Not tested
- Live browser rendering, GitHub Pages serving, iPhone appearance (parent
  publishes and verifies live; Mortada's phone is the final verdict).
- The remote Sabouna assistant endpoint was stubbed in the harness (payload
  and honest-failure path verified in code; no live call made).
- 20-agent testing round: parent agent runs it before publishing.
