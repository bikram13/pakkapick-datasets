# PakkaPick Open Datasets

Original, India-specific reference datasets published by **[PakkaPick](https://pakkapick.in/)** — an independent buying-guide site for Indian shoppers, edited by [Bikram Nath](https://pakkapick.in/author/bikram-nath).

Every dataset here is **computed from published primary sources** (State Electricity Regulatory Commission / DISCOM tariff orders, BEE energy-efficiency labels, and standard engineering formulas) — **not scraped, not estimated by hand**. The exact formula used for each is embedded as a comment line at the top of the CSV, so any figure can be independently reproduced.

These are the same datasets that power the interactive tables on pakkapick.in. They are mirrored here so researchers, journalists, and data tools can download, verify, and cite them directly.

## Datasets

| Dataset | Rows | Live source (canonical) |
|---|---|---|
| [Air purifier CADR → honest room coverage (India 2026)](datasets/air-purifier-cadr-coverage-india-2026.csv) | 9 | [pakkapick.in/air-purifier-cadr-for-room-size-india-2026](https://pakkapick.in/air-purifier-cadr-for-room-size-india-2026) |
| [Appliance running cost by Indian state (2026)](datasets/appliance-running-cost-by-state-india-2026.csv) | 16 | [pakkapick.in/appliance-running-cost-by-state-india-2026](https://pakkapick.in/appliance-running-cost-by-state-india-2026) |
| [Ceiling fan running cost & BLDC savings (2026)](datasets/ceiling-fan-running-cost-india-2026.csv) | 3 | [pakkapick.in/ceiling-fan-running-cost-india-2026](https://pakkapick.in/ceiling-fan-running-cost-india-2026) |
| [Dehumidifier running cost in India (2026)](datasets/dehumidifier-running-cost-india-2026.csv) | 5 | [pakkapick.in/dehumidifier-running-cost-india-2026](https://pakkapick.in/dehumidifier-running-cost-india-2026) |
| [Geyser / water-heater running cost in India (2026)](datasets/geyser-running-cost-india-2026.csv) | 6 | [pakkapick.in/geyser-running-cost-india-2026](https://pakkapick.in/geyser-running-cost-india-2026) |
| [Humidifier running cost in India (2026)](datasets/humidifier-running-cost-india-2026.csv) | 4 | [pakkapick.in/humidifier-running-cost-india-2026](https://pakkapick.in/humidifier-running-cost-india-2026) |
| [Power bank real usable charges (2026)](datasets/power-bank-real-charges-india-2026.csv) | 4 | [pakkapick.in/power-bank-real-charges-india-2026](https://pakkapick.in/power-bank-real-charges-india-2026) |
| [Refrigerator running cost by BEE star (2026)](datasets/refrigerator-running-cost-india-2026.csv) | 5 | [pakkapick.in/refrigerator-running-cost-india-2026](https://pakkapick.in/refrigerator-running-cost-india-2026) |
| [RO water-purifier wastage in India (2026)](datasets/ro-water-wastage-india-2026.csv) | 7 | [pakkapick.in/ro-water-wastage-india-2026](https://pakkapick.in/ro-water-wastage-india-2026) |
| [Induction vs LPG gas cooking cost in India (2026)](datasets/induction-vs-gas-cooking-cost-india-2026.csv) | 18 | [pakkapick.in/induction-vs-gas-cooking-cost-india-2026](https://pakkapick.in/induction-vs-gas-cooking-cost-india-2026) |
| [Inverter battery backup time in India (2026)](datasets/inverter-battery-backup-time-india-2026.csv) | 7 | [pakkapick.in/inverter-battery-backup-time-india-2026](https://pakkapick.in/inverter-battery-backup-time-india-2026) |
| [RO water-purifier maintenance cost in India (2026)](datasets/ro-water-purifier-maintenance-cost-india-2026.csv) | 7 | [pakkapick.in/ro-water-purifier-maintenance-cost-india-2026](https://pakkapick.in/ro-water-purifier-maintenance-cost-india-2026) |
| [TV running cost in India (2026)](datasets/tv-running-cost-india-2026.csv) | 11 | [pakkapick.in/tv-running-cost-india-2026](https://pakkapick.in/tv-running-cost-india-2026) |
| [Washing machine running cost in India (2026)](datasets/washing-machine-running-cost-india-2026.csv) | 10 | [pakkapick.in/washing-machine-running-cost-india-2026](https://pakkapick.in/washing-machine-running-cost-india-2026) |

## License

All datasets are released under **[Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE)**. You are free to share and adapt them, including commercially, **as long as you credit PakkaPick** and link back to the source page.

**How to cite:**

> PakkaPick (2026). *<dataset title>*. Retrieved from https://pakkapick.in/<source-page>. CC BY 4.0.

## How the numbers are derived

Running costs use a transparent, reproducible model:

- **Electricity rate:** ₹8 / kWh is used as the illustrative all-India domestic rate in the single-appliance datasets; the *by-state* dataset instead applies each state regulator's **top-slab domestic energy charge** (energy charge only — it excludes fixed charges, electricity duty, and any state subsidy, which vary by household).
- **Energy use:** taken from current BEE label figures for a representative model in each class (stated per dataset).
- **Every formula is in the CSV.** Open any file and read the `#` comment lines at the top.

These are **estimates for comparison**, not billed amounts — your actual cost depends on your tariff slab, usage hours, and local duties.

## Dataset details

### Air purifier CADR → honest room coverage (India 2026)

- **File:** [`datasets/air-purifier-cadr-coverage-india-2026.csv`](datasets/air-purifier-cadr-coverage-india-2026.csv) — 9 data rows
- **Columns:** `CADR (m3/h)`, `CADR (CFM)`, `Honest coverage (sq ft) at 5 ACH and 10ft ceiling`
- **Source page:** https://pakkapick.in/air-purifier-cadr-for-room-size-india-2026

**Method (verbatim from the file):** honest_area_sqft = CADR(m3/h) / (ceiling_m x ACH) x 10.7639; ACH=5; ceiling=10ft=3.048m; CFM=m3h/1.699  ·  No product specs — pure unit math. Sources: AHAM (4.8 ACH certified basis + 2/3 rule), US EPA, US CDC (5 ACH), WHO 2021, CPCB.

### Appliance running cost by Indian state (2026)

- **File:** [`datasets/appliance-running-cost-by-state-india-2026.csv`](datasets/appliance-running-cost-by-state-india-2026.csv) — 16 data rows
- **Columns:** `State`, `Regulator`, `Top slab domestic energy charge (INR per kWh)`, `Slab threshold`, `Slab structure`, `AC annual cost INR (1.5T 5-star 730 kWh/yr)`, `Fridge annual cost INR (461 kWh/yr)`, `Verification`
- **Source page:** https://pakkapick.in/appliance-running-cost-by-state-india-2026

**Method (verbatim from the file):** Energy charge only (excludes fixed/demand charges, FAC/FPPCA/PPAC, electricity duty, and subsidies). Rates are the highest domestic slab from each state FY2025-26 (or in-force FY2026-27) tariff order. Appliance kWh from BEE labels (AC) and Prayas Energy Group field data (fridge). Source: PakkaPick, https://pakkapick.in/appliance-running-cost-by-state-india-2026 . License: CC-BY-4.0.

### Ceiling fan running cost & BLDC savings (2026)

- **File:** [`datasets/ceiling-fan-running-cost-india-2026.csv`](datasets/ceiling-fan-running-cost-india-2026.csv) — 3 data rows
- **Columns:** `fan_type`, `watts`, `kWh_per_year`, `Rs_per_year`, `saving_vs_75W_Rs_year`
- **Source page:** https://pakkapick.in/ceiling-fan-running-cost-india-2026

**Method (verbatim from the file):** kWh/yr=W/1000 x 10h/day x 240 days; cost=kWh x Rs8/unit; BLDC saving vs 75W  ·  Source: pakkapick.in/ceiling-fan-running-cost-india-2026

### Dehumidifier running cost in India (2026)

- **File:** [`datasets/dehumidifier-running-cost-india-2026.csv`](datasets/dehumidifier-running-cost-india-2026.csv) — 5 data rows
- **Columns:** `Size`, `Representative rated power (W)`, `Capacity`, `INR/hour`, `INR/month (8h/day)`, `INR/season (4 months at 8h/day)`, `Notes`
- **Source page:** https://pakkapick.in/dehumidifier-running-cost-india-2026

**Method (verbatim from the file):** Running cost = rated power (kW) x hours/day x days x tariff. Basis: INR 8/unit (kWh) higher-slab domestic tariff, 8 hours/day, season = 120 days (~4-month monsoon). Representative wattage per size; real units draw within the ranges shown on the page. Power ratings are from real dehumidifiers sold in India (Novita/Origin, Power Pye, White Westinghouse, Sharp) and manufacturer spec sheets. Costs scale linearly with your state tariff (INR 5.20 Gujarat to INR 17.68 Maharashtra). Source: PakkaPick, https://pakkapick.in/dehumidifier-running-cost-india-2026 . License: CC-BY-4.0.

### Geyser / water-heater running cost in India (2026)

- **File:** [`datasets/geyser-running-cost-india-2026.csv`](datasets/geyser-running-cost-india-2026.csv) — 6 data rows
- **Columns:** `tank_L`, `winter_kWh_per_heat`, `winter_Rs_per_heat`, `summer_kWh_per_heat`, `summer_Rs_per_heat`
- **Source page:** https://pakkapick.in/geyser-running-cost-india-2026

**Method (verbatim from the file):** energy(kWh)=litres x rise(C) x 1.163 /1000 /0.95; cost=kWh x Rs8/unit; winter rise=25C summer=15C to ~45C target  ·  Source: pakkapick.in/geyser-running-cost-india-2026  ·  monthly, 4-person family: winter 60L/day, summer 45L/day

### Humidifier running cost in India (2026)

- **File:** [`datasets/humidifier-running-cost-india-2026.csv`](datasets/humidifier-running-cost-india-2026.csv) — 4 data rows
- **Columns:** `Type`, `Representative rated power (W)`, `Typical use`, `INR/hour`, `INR/month (8h/night)`, `INR/season (4 months at 8h/night)`, `Notes`
- **Source page:** https://pakkapick.in/humidifier-running-cost-india-2026

**Method (verbatim from the file):** Running cost = rated power (kW) x hours/night x nights x tariff. Basis: INR 8/unit (kWh) higher-slab domestic tariff, 8 hours/night, season = 120 nights (~4-month dry winter, Nov–Feb interior India). Representative wattage per type; real units draw within the ranges shown on the page. Costs scale linearly with your state tariff (INR 5.20 Gujarat to INR 17.68 Maharashtra). Source: PakkaPick, https://pakkapick.in/humidifier-running-cost-india-2026 . License: CC-BY-4.0.

### Power bank real usable charges (2026)

- **File:** [`datasets/power-bank-real-charges-india-2026.csv`](datasets/power-bank-real-charges-india-2026.csv) — 4 data rows
- **Columns:** `rated_mAh`, `usable_mAh_at_5V`, `energy_Wh`, `charges_iPhone_15`, `charges_Galaxy_S24`, `charges_OnePlus_12`, `charges_Typical_5000mAh_Android`
- **Source page:** https://pakkapick.in/power-bank-real-charges-india-2026

**Method (verbatim from the file):** usable = rated x 0.65 (3.7V cell -> 5V USB + conversion loss); charges = usable / phone battery mAh; Wh = rated x 3.7V  ·  Source: pakkapick.in/power-bank-real-charges-india-2026

### Refrigerator running cost by BEE star (2026)

- **File:** [`datasets/refrigerator-running-cost-india-2026.csv`](datasets/refrigerator-running-cost-india-2026.csv) — 5 data rows
- **Columns:** `bee_star`, `kWh_per_year_label`, `Rs_per_year`, `saving_vs_3star_Rs_year`
- **Source page:** https://pakkapick.in/refrigerator-running-cost-india-2026

**Method (verbatim from the file):** representative kWh/year for a ~250L frost-free double-door (current BEE labels); cost=kWh x Rs8/unit; check your model BEE label  ·  Source: pakkapick.in/refrigerator-running-cost-india-2026

### RO water-purifier wastage in India (2026)

- **File:** [`datasets/ro-water-wastage-india-2026.csv`](datasets/ro-water-wastage-india-2026.csv) — 7 data rows
- **Columns:** `recovery_pct`, `reject_L_per_L`, `waste_L_day_10Lday`, `waste_L_month_10Lday`, `waste_L_year_10Lday`
- **Source page:** https://pakkapick.in/ro-water-wastage-india-2026

**Method (verbatim from the file):** reject_per_litre=(1/recovery)-1; household waste=reject x daily purified L  ·  25% = many older/installed units; 60% = efficient/new-generation unit. 2023 Rules cover reject-water; NGT 60%/TDS-500 mandate stayed by Supreme Court 2022.  ·  Source: pakkapick.in/ro-water-wastage-india-2026  ·  by usage at 25% recovery

---

*Maintained by [Bikram Nath](https://pakkapick.in/author/bikram-nath) · corrections & data questions: 31nathbikram@gmail.com · [pakkapick.in](https://pakkapick.in/)*

### Induction vs LPG gas cooking cost in India (2026)

- **File:** [`datasets/induction-vs-gas-cooking-cost-india-2026.csv`](datasets/induction-vs-gas-cooking-cost-india-2026.csv) — 18 data rows
- **Columns:** ``
- **Source page:** https://pakkapick.in/induction-vs-gas-cooking-cost-india-2026

**Method (verbatim from the file):** gas Rs/useful-kWh=(cyl/(14.2*12.8))/burner_eff; induction=tariff/0.85  ·  cylinder Rs900/14.2kg (~182 kWh); burner BIS-lab ~68%, field ~50-65% (base 62%); induction hob 85%  ·  Source: pakkapick.in/induction-vs-gas-cooking-cost-india-2026  ·  gas cost per useful kWh by burner efficiency (vs induction Rs9.41 at Rs8/unit)  ·  induction vs gas per useful kWh by electricity tariff (gas at 62% burner = Rs7.99)  ·  task costs at Rs8/unit + Rs900 cylinder + 62% burner  ·  crossover: induction wins below Rs6.8/unit, or above Rs1061/cylinder, or below ~55% burner

### Inverter battery backup time in India (2026)

- **File:** [`datasets/inverter-battery-backup-time-india-2026.csv`](datasets/inverter-battery-backup-time-india-2026.csv) — 7 data rows
- **Columns:** `battery_Ah`, `chemistry`, `nameplate_Wh`, `usable_Wh`, `hrs_120W`, `hrs_300W`, `hrs_500W`
- **Source page:** https://pakkapick.in/inverter-battery-backup-time-india-2026

**Method (verbatim from the file):** backup_hours = Ah x 12V x DoD x 0.85 inverter-eff / load_W; DoD 0.5 lead-acid, 0.9 lithium  ·  Source: pakkapick.in/inverter-battery-backup-time-india-2026

### RO water-purifier maintenance cost in India (2026)

- **File:** [`datasets/ro-water-purifier-maintenance-cost-india-2026.csv`](datasets/ro-water-purifier-maintenance-cost-india-2026.csv) — 7 data rows
- **Columns:** `part`, `price_low_Rs`, `price_high_Rs`, `replace`, `annual_low_Rs`, `annual_high_Rs`
- **Source page:** https://pakkapick.in/ro-water-purifier-maintenance-cost-india-2026

**Method (verbatim from the file):** annual = typical_price x replacements/yr; membrane spread over ~2.5 yrs; electricity = pump 40-60W x ~1hr/day x Rs8  ·  prices are indicative Indian market ranges (brand/seller vary); UV lamp only on RO+UV models  ·  Source: pakkapick.in/ro-water-purifier-maintenance-cost-india-2026  ·  electricity is only ~8% of the running cost — the rest is consumables

### TV running cost in India (2026)

- **File:** [`datasets/tv-running-cost-india-2026.csv`](datasets/tv-running-cost-india-2026.csv) — 11 data rows
- **Columns:** `size_inch`, `on_mode_watts`, `kwh_year`, `inr_month`, `inr_year`
- **Source page:** https://pakkapick.in/tv-running-cost-india-2026

**Method (verbatim from the file):** on-mode watts x 5 h/day x 365 days x Rs8/unit; standby = 0.5W x 24 x 365  ·  Source: pakkapick.in/tv-running-cost-india-2026  ·  55-inch (110W, 201 kWh/yr) by state tariff (Rs/unit)

### Washing machine running cost in India (2026)

- **File:** [`datasets/washing-machine-running-cost-india-2026.csv`](datasets/washing-machine-running-cost-india-2026.csv) — 10 data rows
- **Columns:** `wash_temperature`, `kwh_per_wash`, `inr_per_wash`, `inr_per_year`
- **Source page:** https://pakkapick.in/washing-machine-running-cost-india-2026

**Method (verbatim from the file):** per-cycle kWh x Rs8/unit; annual = per-cycle kWh x ~260 washes/yr (~5/week)  ·  heating water dominates: 1.163 Wh per litre per degC  ·  Source: pakkapick.in/washing-machine-running-cost-india-2026  ·  40C warm washes/year (234 kWh) by state tariff (Rs/unit)
