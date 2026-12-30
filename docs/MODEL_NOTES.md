# Model notes — LAB 63 (educational, simplified models labelled)

Educational only. Not grid design, protection settings or interconnection
approval. Every simplified model below is labelled in the UI where it appears.

## 1 Load profile (labelled synthetic default)
`load_h = base + (peak − base)·shape_h` with three labelled synthetic shapes
(residential/commercial/industrial), or the user's strict CSV. Energy
`E = Σ load_h·1h`, load factor `LF = avg/peak`. The synthetic shapes are
teaching profiles, not measured data; source is always labelled.

## 2 Dispatch (rule-based educational dispatch — NOT EMS/OPF)
Hourly priority rules, stated in the UI: renewables first; surplus charges the
battery (charge/discharge efficiencies, SOC window, power limits), then
exports up to the limit, then curtails; deficit is met by battery discharge,
then grid import, then diesel; remainder is unmet energy. Solar shape is a
labelled synthetic sine `P_pv·max(0,sin(π(h+0.5−6)/12))^1.35` (06–18) unless a
CSV `pv_kW` column replaces it; wind is a sine around the entered mean
capacity factor *before clamping to [0,1]* — clamping can change the actual
mean, and the lab warns when it does (the input is labelled accordingly). Renewable fraction `(renGen − curtailed − exported)/load` and
self-sufficiency (simplified) `(load − unmet − import)/load` counts diesel
as local generation; both are simplified daily accounting (battery losses/net SOC change sit inside the approximation).
Equivalent cycles = discharged kWh / nameplate kWh. Diesel litres and CO₂ use
entered factors. No AC power flow, unit commitment, forecasting, degradation
or inverter dynamics.

## 3 Demand response (standalone, energy conserved)
Shiftable % of peak-window load is removed proportionally and added evenly to
the valley window; peak before/after and demand-charge saving at the entered
tariff. It does not feed back into section 2 dispatch. Windows must not
overlap; no rebound, comfort or participation modelling.

## 4 Frequency (closed-form educational estimate — NOT dynamic simulation)
Steady-state `Δf_ss = −R·f₀·ΔP/P_resp` (droop relation), initial
`RoCoF₀ = −f₀·ΔP/(2·H·S_base)` (swing equation), crude nadir estimate
`−max(|RoCoF₀|·t_delay, |Δf_ss|)`. The nadir formula is a labelled heuristic
bound, not a simulated nadir: no load damping, governor/turbine dynamics,
secondary control, deadbands or valve limits. Not a stability certification.

## 5 Feeder (linear approximation — NOT power flow/interconnection study)
Voltage rise `ΔV ≈ (R_tot·P + X_tot·Q)/V_LL`, `Q = ±P·tan(acos pf)`
(inject/absorb/unity selectable). Voltage hosting limit solves the same
linear formula at the entered ΔV limit; thermal limit `√3·V·I·pf`; hosting
capacity is the minimum. Losses `3·I²·R_tot` use the injection current alone.
Current, hosting capacity and voltage rise are all on a **gross-injection**
basis at the feeder end, not net of feeder load (feeder load only flags
reverse flow). When the voltage denominator is non-positive the voltage
limit is reported as “not voltage-limited” text, never ∞. `pf` is not
required (and is disabled) when Q mode is unity; grid import/export limits
are not required (and are disabled) in islanded mode.
No regulators, capacitors, phase imbalance, existing load flow or protection.

## 6 Reliability (entered events, assumed one year)
`SAIDI = Σ(Nᵢ·rᵢ)/N_T`, `SAIFI = ΣNᵢ/N_T`, `CAIDI = SAIDI/SAIFI` (undefined,
shown as —, at SAIFI = 0), `ENS = Σ(Nᵢ·rᵢ)·kW_cust`, availability
`(8760 − SAIDI_h)/8760`. Customer counts (total and per-event) must be
integers, and aggregate validation `Σ(Nᵢ·rᵢ) ≤ 8760·N_T` rejects event sets
that would drive availability negative. Conceptual IEEE 1366 definitions; no major-event
exclusion or momentary-interruption (MAIFI) treatment.

## 7 Economics (labelled simplified; one day annualised)
The current dispatch day ×365 represents the year (explicit limit). Cash flow
values locally served energy at the entered purchase price, plus export
revenue and demand-charge saving, minus OPEX and diesel fuel. NPV with a
numerically stable annuity factor (economic life is an integer number of
years), simple payback, and LCOE-lite
`(CAPEX·CRF + OPEX + fuel + net grid cost)/served kWh`, where annual net
grid cost `= 365·(import kWh·purchase price − export kWh·export price)` —
imported energy inside the served denominator is paid for in the numerator,
not treated as free. Default LCOE-lite is $0.1095/kWh. At zero served
energy LCOE-lite is undefined (shown as — with an explanation). If the
demand-response section is invalid, its saving is excluded from cash flow
with an explicit note, not silently zeroed. Excludes taxes, replacements,
degradation, salvage, financing and carbon price.

## 8 Strict CSV
Headers exactly `hour,load_kW[,pv_kW]` (24 rows, hours 0–23 complete and in
order) or `timestamp,load_kW[,pv_kW]` (24 consecutive on-the-hour ISO
timestamps, real calendar dates). Strict numeric cells (quoted fields parsed,
BOM stripped, CRLF accepted), stray spaces, blank lines, extra columns,
formulas, negatives, non-finite/underflow values and >1,000,000 kW rejected
with line numbers; no silent normalization; a rejected file leaves the
previous profile untouched. All parse errors are localized (Arabic/English)
and re-render on language toggle, as do the accepted-status kind/source and
the hourly-table headers. Input text/files are capped at ~1 MB with a
localized rejection. A true zero with an exponent (`0e5`, `0.0e-5`) is
accepted; genuine underflow (`1e-999`) is rejected. The synthetic sample is
generated only from validated inputs (0 respected; base ≤ peak; caps), and
is not logged as loaded unless accepted.

## 9 Validation floors, finite checks, export labelling
Denominator inputs have realistic floors (feeder kV ≥ 0.1, pf ≥ 0.1,
ampacity ≥ 1 A, H ≥ 0.1 s, responsive MW ≥ 0.1, system MVA ≥ 1,
frequency limit ≥ 0.01 Hz, life ≥ 1 yr) and every section post-checks its
metrics for finiteness, clearing results with a localized error instead of
showing ∞/—. Validation errors name the localized field label (never raw
ids), cross-field errors are localized, and offending fields get
`aria-invalid`. Export source is labelled per metric honestly: synthetic
PV shape vs CSV `pv_kW` column vs synthetic wind shape vs mixed dispatch
vs profile+tariff (demand-response savings) vs dispatch+economics inputs.
CSV exports carry a UTF-8 BOM (Arabic labels) and neutralize leading
`= + - @` formula injection in text cells (negative numbers untouched).
