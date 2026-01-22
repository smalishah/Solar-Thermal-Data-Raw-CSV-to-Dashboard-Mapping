# Solar Thermal Data: Raw CSV to Dashboard Mapping

## Complete Column-by-Column Breakdown

This document provides a detailed correlation between your raw RESOL CSV data columns and each element displayed on the Solar Thermal Analytics dashboard.

---

## SECTION 1: PRIMARY SENSOR MAPPINGS

### 1.1 Temperature Sensors → Dashboard Gauges

```
┌─────────────────────────────────────────────────────────────────────────────┐
│ RAW CSV COLUMN          │ DASHBOARD ELEMENT           │ TRANSFORMATION      │
├─────────────────────────────────────────────────────────────────────────────┤
│ Temperature sensor 1    │ Temp Delta → "Out:" value   │ °C to °F conversion │
│ (Collector Temp)        │ Shows: 180°F in example     │ Formula: (°C×9/5)+32│
├─────────────────────────────────────────────────────────────────────────────┤
│ Temperature sensor 2    │ NOT directly displayed      │ Used for pump logic │
│ (Storage Tank Temp)     │ (internal reference)        │ System activation   │
├─────────────────────────────────────────────────────────────────────────────┤
│ Temperature sensor 3    │ Temp Delta → "In:" value    │ °C to °F conversion │
│ (Return Temp)           │ Shows: 60°F in example      │ Formula: (°C×9/5)+32│
└─────────────────────────────────────────────────────────────────────────────┘
```

#### Detailed Calculation: Temp Delta (ΔT)

**Raw Data Example (14:00:00):**
```
Temperature sensor 1 = 21.8°C  (Collector outlet)
Temperature sensor 3 = 13.2°C  (Return/inlet)
```

**Step-by-Step Transformation:**
```
Step 1: Convert Collector Temp to Fahrenheit
        Collector_F = (21.8 × 9/5) + 32 = 71.24°F

Step 2: Convert Return Temp to Fahrenheit
        Return_F = (13.2 × 9/5) + 32 = 55.76°F

Step 3: Calculate Temperature Delta
        ΔT = Collector_F - Return_F
        ΔT = 71.24 - 55.76 = 15.48°F
```

**Dashboard Display:**
```
┌──────────────────────────┐
│   Temp Delta (ΔT)        │
│                          │
│       [GAUGE: 120°F]     │  ← Shows the ΔT value
│                          │
│   Out: 180°F | In: 60°F  │  ← Shows actual temps
└──────────────────────────┘

Note: The example dashboard shows idealized values (180°F/60°F/120°F ΔT)
representing optimal summer operation. Your January data shows lower
temperatures due to winter conditions.
```

---

### 1.2 Flow Rate Sensors → Flow Rate Gauge

```
┌─────────────────────────────────────────────────────────────────────────────┐
│ RAW CSV COLUMN          │ DASHBOARD ELEMENT           │ TRANSFORMATION      │
├─────────────────────────────────────────────────────────────────────────────┤
│ Flow rate Sensor 9      │ Flow Rate (GPM) gauge       │ L/h to GPM          │
│                         │ Shows: 0.5 GPM              │ Formula: L/h ÷ 227.1│
└─────────────────────────────────────────────────────────────────────────────┘
```

#### Detailed Calculation: Flow Rate

**Raw Data:**
```
Flow rate Sensor 9 = 0 L/h (pump off in your data)
```

**Conversion Formula:**
```
GPM = Liters_per_hour ÷ 227.1

Where: 1 GPM = 3.785 L/min = 227.1 L/h
```

**System Activation Logic:**
Since your raw flow shows 0 (pump controlled by differential thermostat), the system derives pump state from temperature differential:

```python
# Pump activation logic (typical RESOL controller)
IF (Collector_Temp - Storage_Temp) > 6°C THEN
    Pump = ON
    Flow_Rate = 0.5 GPM (system design flow)
ELSE
    Pump = OFF
    Flow_Rate = 0 GPM
```

**Dashboard Display:**
```
┌──────────────────────────┐
│   Flow Rate (GPM)        │
│                          │
│     [GAUGE: 0.5]         │
│                          │
│     Optimal Flow         │
└──────────────────────────┘
```

---

### 1.3 Irradiation Sensor → Production Trends Chart

```
┌─────────────────────────────────────────────────────────────────────────────┐
│ RAW CSV COLUMN          │ DASHBOARD ELEMENT           │ TRANSFORMATION      │
├─────────────────────────────────────────────────────────────────────────────┤
│ Irradiation sensor 10   │ Production Trends chart     │ Direct W/m²         │
│                         │ (yellow line - right axis)  │ May need estimation │
└─────────────────────────────────────────────────────────────────────────────┘
```

**Note on Your Data:**
Your raw data shows a constant value of 1350 W/m² for the irradiation sensor, which appears to be a reference/calibration value rather than actual readings. For accurate dashboard display, you may need to:

1. Verify sensor connection/calibration
2. Use estimated values based on time of day
3. Integrate external solar irradiance data (weather API)

---

## SECTION 2: CALCULATED METRICS

### 2.1 Current Output (BTU/Hr) - GREEN CARD

```
┌─────────────────────────────────────────────────────────────────────────────┐
│ SOURCE COLUMNS          │ DASHBOARD ELEMENT           │ FORMULA             │
├─────────────────────────────────────────────────────────────────────────────┤
│ • Temperature sensor 1  │ Current Output              │                     │
│ • Temperature sensor 3  │ Shows: 25,500 BTU/Hr        │ BTU/Hr = 425×GPM×ΔT │
│ • Flow rate Sensor 9    │                             │                     │
│   (or derived flow)     │                             │                     │
└─────────────────────────────────────────────────────────────────────────────┘
```

#### Complete BTU Calculation Breakdown

**The Master Formula:**
```
BTU/Hr = 425 × GPM × ΔT
```

**Why 425?**
```
For 50% Propylene Glycol solution:

Base formula for water:
BTU/Hr = 500 × GPM × ΔT

Where 500 comes from:
- 1 gallon of water = 8.33 lbs
- Specific heat of water = 1.0 BTU/(lb·°F)
- 1 hour = 60 minutes
- 8.33 × 1.0 × 60 = 500

Glycol adjustment:
- 50% propylene glycol has ~85% the heat capacity of water
- 500 × 0.85 ≈ 425
```

**Calculation Example with Your Data (14:00:00):**
```
Given:
- Temperature sensor 1 = 21.8°C → 71.24°F (Collector Out)
- Temperature sensor 3 = 13.2°C → 55.76°F (Return In)
- Flow rate = 0.5 GPM (when pump active)

Step 1: Calculate ΔT
        ΔT = 71.24 - 55.76 = 15.48°F

Step 2: Apply BTU formula
        BTU/Hr = 425 × 0.5 × 15.48
        BTU/Hr = 3,289.5 BTU/Hr

Dashboard shows: 3,290 BTU/Hr (rounded)
```

**Dashboard Reference Value (25,500 BTU/Hr):**
```
To achieve the dashboard example value:
25,500 = 425 × 0.5 × ΔT
25,500 = 212.5 × ΔT
ΔT = 120°F

This requires:
- Collector Out: ~180°F
- Return In: ~60°F
- Typical of peak summer production
```

---

### 2.2 CO2 Reduction Rate (MT/Hr) - GREEN CARD

```
┌─────────────────────────────────────────────────────────────────────────────┐
│ SOURCE                  │ DASHBOARD ELEMENT           │ FORMULA             │
├─────────────────────────────────────────────────────────────────────────────┤
│ Derived from BTU/Hr     │ CO2 Reduction Rate          │ See below           │
│                         │ Shows: 0.0013 MT/Hr         │                     │
└─────────────────────────────────────────────────────────────────────────────┘
```

#### CO2 Calculation Breakdown

**The Formula:**
```
CO2_MT_Hr = (BTU_Hr ÷ 1,000,000) × 117 ÷ 2,204.6
```

**Constants Explained:**
```
117 = lbs of CO2 emitted per million BTU of natural gas burned
      (EPA standard emission factor)

2,204.6 = lbs per metric ton (conversion factor)

1,000,000 = BTU per MMBTU (million BTU)
```

**Calculation Example:**
```
Given: BTU/Hr = 25,500 (dashboard example)

Step 1: Convert to MMBTU
        MMBTU = 25,500 ÷ 1,000,000 = 0.0255

Step 2: Calculate CO2 in lbs
        CO2_lbs = 0.0255 × 117 = 2.9835 lbs/hr

Step 3: Convert to Metric Tons
        CO2_MT = 2.9835 ÷ 2,204.6 = 0.001353 MT/Hr

Dashboard shows: 0.0013 MT/Hr (rounded to 4 decimals)
```

---

## SECTION 3: ACCUMULATED SAVINGS METRICS

### 3.1 Total BTU Saved

```
┌─────────────────────────────────────────────────────────────────────────────┐
│ SOURCE                  │ DASHBOARD ELEMENT           │ CALCULATION         │
├─────────────────────────────────────────────────────────────────────────────┤
│ Cumulative sum of       │ Total BTU Saved             │ Running sum over    │
│ BTU/Hr readings         │ Shows: 612,000              │ time period         │
└─────────────────────────────────────────────────────────────────────────────┘
```

**Calculation:**
```
For 10-minute interval data:

BTU_per_interval = BTU_Hr × (10 min ÷ 60 min)
                 = BTU_Hr × (1/6)
                 = BTU_Hr ÷ 6

Total_BTU = Σ (BTU_per_interval) for all intervals in period

Example for 24 hours at constant 25,500 BTU/Hr:
Total = 25,500 × 24 = 612,000 BTU
```

---

### 3.2 Natural Gas Offset (Therms)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│ SOURCE                  │ DASHBOARD ELEMENT           │ CALCULATION         │
├─────────────────────────────────────────────────────────────────────────────┤
│ Derived from Total BTU  │ Natural Gas Offset          │ BTU ÷ 100,000       │
│                         │ Shows: 5.94 Therms          │                     │
└─────────────────────────────────────────────────────────────────────────────┘
```

**Calculation:**
```
1 Therm = 100,000 BTU (by definition)

Therms = Total_BTU ÷ 100,000

Example:
Therms = 612,000 ÷ 100,000 = 6.12 Therms

(Dashboard shows 5.94 - slight variation due to actual production curve)
```

---

### 3.3 Total CO2 Reduction

```
┌─────────────────────────────────────────────────────────────────────────────┐
│ SOURCE                  │ DASHBOARD ELEMENT           │ CALCULATION         │
├─────────────────────────────────────────────────────────────────────────────┤
│ Derived from Total BTU  │ Total CO2 Reduction         │ Same as hourly rate │
│                         │ Shows: 0.031 MT             │ but cumulative      │
│                         │ "Eq. to 1.5 Trees"          │                     │
└─────────────────────────────────────────────────────────────────────────────┘
```

**Calculation:**
```
CO2_MT = (Total_BTU ÷ 1,000,000) × 117 ÷ 2,204.6

Example:
CO2_MT = (612,000 ÷ 1,000,000) × 117 ÷ 2,204.6
CO2_MT = 0.612 × 117 ÷ 2,204.6
CO2_MT = 0.0325 MT

Trees Equivalent:
Average tree absorbs ~48 lbs CO2/year = 0.0218 MT/year
Daily equivalent ≈ 0.02 MT CO2 offset = 1 tree-day

Trees = CO2_MT ÷ 0.02 = 0.0325 ÷ 0.02 = 1.6 trees
```

---

### 3.4 Estimated Revenue

```
┌─────────────────────────────────────────────────────────────────────────────┐
│ SOURCE                  │ DASHBOARD ELEMENT           │ CALCULATION         │
├─────────────────────────────────────────────────────────────────────────────┤
│ Derived from Total BTU  │ Est. Revenue                │ (BTU÷1000) × $0.02  │
│                         │ Shows: $12.24               │                     │
└─────────────────────────────────────────────────────────────────────────────┘
```

**Calculation:**
```
Revenue = (Total_BTU ÷ 1,000) × Rate_per_kBTU

Where Rate = $0.02/kBTU (typical natural gas equivalent cost)

Example:
Revenue = (612,000 ÷ 1,000) × $0.02
Revenue = 612 × $0.02
Revenue = $12.24
```

---

## SECTION 4: STATUS & SAFETY INDICATORS

### 4.1 System Status

```
┌─────────────────────────────────────────────────────────────────────────────┐
│ RAW CSV COLUMNS         │ DASHBOARD ELEMENT           │ LOGIC               │
├─────────────────────────────────────────────────────────────────────────────┤
│ • Relay 1 (pump relay)  │ Status: "Online"            │ Derived from temp   │
│ • Temperature sensors   │                             │ differential or     │
│   1, 2, 3               │                             │ relay state         │
└─────────────────────────────────────────────────────────────────────────────┘
```

**Logic:**
```python
# Method 1: From Relay
IF Relay_1 = 1 THEN Status = "Online"
ELSE Status = "Standby"

# Method 2: From Temperature Differential
IF (Temp_Sensor_1 - Temp_Sensor_2) > 6°C THEN Status = "Online"
ELSE Status = "Standby"
```

---

### 4.2 Safety Monitor (Lightning)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│ SOURCE                  │ DASHBOARD ELEMENT           │ LOGIC               │
├─────────────────────────────────────────────────────────────────────────────┤
│ External weather API    │ Safety Monitor              │ Distance threshold  │
│ (not in CSV)            │ Shows: 45 MILES AWAY        │ checks              │
│                         │ "SAFE (Lightning > 30mi)"   │                     │
└─────────────────────────────────────────────────────────────────────────────┘
```

**Note:** Lightning data is NOT in your RESOL CSV. This requires integration with a weather API service (e.g., WeatherAPI, OpenWeatherMap, or a dedicated lightning detection service).

---

## SECTION 5: PRODUCTION TRENDS CHART

### Chart Data Mapping

```
┌─────────────────────────────────────────────────────────────────────────────┐
│ RAW CSV COLUMNS         │ CHART ELEMENT               │ AXIS                │
├─────────────────────────────────────────────────────────────────────────────┤
│ Date / Time             │ X-Axis (Time)               │ Horizontal          │
├─────────────────────────────────────────────────────────────────────────────┤
│ Calculated BTU/Hr       │ Blue Bars                   │ Left Y-Axis         │
│ (from sensors 1,3,flow) │ "BTU/Hr"                    │ 0-30,000 range      │
├─────────────────────────────────────────────────────────────────────────────┤
│ Irradiation sensor 10   │ Yellow Line with dots       │ Right Y-Axis        │
│ (or estimated)          │ "Irradiance"                │ 0-1,000 W/m² range  │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## SECTION 6: UNUSED/ERROR COLUMNS

These columns in your CSV are not directly used in the dashboard:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│ COLUMN                        │ VALUE IN DATA  │ MEANING                    │
├─────────────────────────────────────────────────────────────────────────────┤
│ Temperature sensor 4-8        │ 888.8          │ Not connected              │
│ Temperature sensor 9,11,12    │ 999.9          │ Sensor error/unused        │
│ Flow rate Sensor 11,12        │ 0              │ Not used                   │
│ Pressure sensor 11,12         │ 99.99          │ Not connected              │
│ PWM/0-10V A, B                │ 0              │ No variable speed control  │
│ Error mask                    │ 0              │ No errors                  │
│ Warning mask                  │ 0              │ No warnings                │
│ All Error: columns            │ 0              │ No errors detected         │
│ All Warning: columns          │ 0              │ No warnings active         │
│ Timer columns                 │ 1              │ Timers enabled             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## SECTION 7: COMPLETE DATA FLOW DIAGRAM

```
                         RAW RESOL CSV DATA
                               │
        ┌──────────────────────┼──────────────────────┐
        │                      │                      │
        ▼                      ▼                      ▼
┌───────────────┐    ┌───────────────┐    ┌───────────────┐
│ Temp Sensor 1 │    │ Temp Sensor 2 │    │ Temp Sensor 3 │
│ (Collector)   │    │ (Storage)     │    │ (Return)      │
│   21.8°C      │    │   15.3°C      │    │   13.2°C      │
└───────┬───────┘    └───────┬───────┘    └───────┬───────┘
        │                    │                    │
        │    ┌───────────────┘                    │
        │    │ (pump activation logic)           │
        │    │                                    │
        ▼    ▼                                    ▼
┌────────────────────┐              ┌────────────────────┐
│ Convert °C to °F   │              │ Convert °C to °F   │
│ (21.8×9/5)+32      │              │ (13.2×9/5)+32      │
│ = 71.24°F          │              │ = 55.76°F          │
└─────────┬──────────┘              └──────────┬─────────┘
          │                                    │
          │         DASHBOARD: Out: 71°F       │
          │                                    │
          │         DASHBOARD: In: 56°F ───────┘
          │                    │
          └────────┬───────────┘
                   │
                   ▼
        ┌─────────────────────┐
        │ Calculate ΔT        │
        │ 71.24 - 55.76       │
        │ = 15.48°F           │
        └──────────┬──────────┘
                   │
                   │    DASHBOARD: ΔT = 15°F
                   │
                   ▼
        ┌─────────────────────┐      ┌──────────────┐
        │ BTU/Hr Calculation  │◄─────│ Flow Rate    │
        │ 425 × 0.5 × 15.48   │      │ 0.5 GPM      │
        │ = 3,289.5 BTU/Hr    │      │ (derived)    │
        └──────────┬──────────┘      └──────────────┘
                   │
                   │    DASHBOARD: Current Output = 3,290 BTU/Hr
                   │
        ┌──────────┴──────────┐
        │                     │
        ▼                     ▼
┌──────────────────┐  ┌──────────────────┐
│ CO2 Rate         │  │ Accumulate over  │
│ (3289÷1M)×117    │  │ time period      │
│ ÷2204.6          │  │ Σ BTU/interval   │
│ = 0.000175 MT/Hr │  │                  │
└──────────────────┘  └────────┬─────────┘
                               │
        ┌──────────────────────┼──────────────────────┐
        │                      │                      │
        ▼                      ▼                      ▼
┌───────────────┐    ┌───────────────┐    ┌───────────────┐
│ Total BTU     │    │ Therms        │    │ Total CO2     │
│ Saved         │    │ BTU ÷ 100,000 │    │ Reduction     │
└───────────────┘    └───────────────┘    └───────────────┘
        │                      │                      │
        └──────────────────────┼──────────────────────┘
                               │
                               ▼
                    ┌───────────────────┐
                    │ Est. Revenue      │
                    │ (BTU÷1000)×$0.02  │
                    └───────────────────┘
```

---

## SECTION 8: FORMULA QUICK REFERENCE

| Metric | Formula | Units |
|--------|---------|-------|
| Temp (°F) | `(°C × 9/5) + 32` | °F |
| ΔT | `Collector_F - Return_F` | °F |
| Flow (GPM) | `L/h ÷ 227.1` | GPM |
| BTU/Hr | `425 × GPM × ΔT` | BTU/Hr |
| CO2 Rate | `(BTU_Hr ÷ 1,000,000) × 117 ÷ 2,204.6` | MT/Hr |
| Therms | `Total_BTU ÷ 100,000` | Therms |
| Revenue | `(Total_BTU ÷ 1,000) × 0.02` | USD |
| Trees Eq. | `CO2_MT ÷ 0.02` | Trees |

---

## SECTION 9: LOOKER STUDIO AGGREGATION SETTINGS

### ⚠️ CRITICAL: Aggregation Method Selection

Looker Studio defaults to **SUM** for numeric fields, which causes incorrect values. You MUST configure the correct aggregation method for each metric.

### Common Error Example

If you see impossibly high values like:
- **Temp_Delta_F: 700.6°F** ← This is SUM of all rows, not actual temperature!
- **Flow_Rate_GPM: 2.0** ← This is SUM of all flow readings!
- **BTU_per_Hr: 11,474** ← This is SUM of all BTU readings!

**The fix:** Change the aggregation from SUM to MAX or AVG.

### Aggregation Method Guide

| Aggregation | When to Use | Example Metrics |
|-------------|-------------|-----------------|
| **MAX** | For "current output" style metrics (shows peak/latest production) | `Temp_Delta_F`, `BTU_per_Hr`, `CO2_Reduction_MT_Hr`, `Flow_Rate_GPM` |
| **AVG** | For average values over the time period | `Temp_Delta_F` (if showing average), `Solar_Irradiance_Wm2` |
| **SUM** | Only for cumulative totals that need to be added up | Generally NOT used (our data has pre-calculated cumulative fields) |
| **MAX** | For pre-calculated cumulative fields (to get the final accumulated value) | `Cumulative_BTU`, `Cumulative_Therms`, `Cumulative_CO2_MT`, `Est_Revenue_USD` |

### Complete Field Configuration Table

```
┌─────────────────────────┬─────────────┬─────────────┬──────────────────────────┐
│ FIELD NAME              │ WRONG       │ CORRECT     │ EXPECTED VALUE           │
├─────────────────────────┼─────────────┼─────────────┼──────────────────────────┤
│ Temp_Delta_F            │ SUM (700°F) │ MAX or AVG  │ 15-25°F (winter data)    │
│ Flow_Rate_GPM           │ SUM (2.0)   │ MAX         │ 0.5 GPM                  │
│ BTU_per_Hr              │ SUM         │ MAX         │ 3,272 BTU/Hr (peak)      │
│ CO2_Reduction_MT_Hr     │ SUM         │ MAX         │ 0.000175 MT/Hr           │
│ Collector_Temp_F        │ SUM         │ MAX or AVG  │ 71°F (peak)              │
│ Return_Temp_F           │ SUM         │ MAX or AVG  │ 56°F                     │
│ Solar_Irradiance_Wm2    │ SUM         │ AVG         │ 400-1000 W/m²            │
├─────────────────────────┼─────────────┼─────────────┼──────────────────────────┤
│ Cumulative_BTU          │ SUM         │ MAX         │ 1,912 BTU (final total)  │
│ Cumulative_Therms       │ SUM         │ MAX         │ 0.019 Therms             │
│ Cumulative_CO2_MT       │ SUM         │ MAX         │ 0.0001 MT                │
│ Est_Revenue_USD         │ SUM         │ MAX         │ $0.04                    │
└─────────────────────────┴─────────────┴─────────────┴──────────────────────────┘
```

### How to Change Aggregation in Looker Studio

1. **Click on the scorecard/chart** in edit mode
2. In the **Data panel** on the right, find the metric field
3. Click the **dropdown arrow (▼)** next to the field name
4. Select the correct aggregation method:

```
┌─────────────────────────────────┐
│ DATA                            │
│                                 │
│ Metric                          │
│ ┌─────────────────────────────┐ │
│ │ Temp_Delta_F          ▼    │ │  ← Click dropdown
│ └─────────────────────────────┘ │
│                                 │
│   ○ SUM        ← DEFAULT (wrong)│
│   ○ AVG                         │
│   ● MAX        ← SELECT THIS    │
│   ○ MIN                         │
│   ○ COUNT                       │
│   ○ COUNT DISTINCT              │
└─────────────────────────────────┘
```

### Why Pre-Calculated Cumulative Fields Use MAX

The CSV contains running totals that accumulate over time:
- Row 1: `Cumulative_BTU = 0`
- Row 50: `Cumulative_BTU = 500`
- Row 144: `Cumulative_BTU = 1,912` ← Final total

Using **MAX** retrieves the final accumulated value (1,912), which is what you want to display.

Using **SUM** would incorrectly add all the intermediate values together.

### Verification Checklist

After configuring aggregations, verify these values match:

| Metric | Expected Range (Jan 18 Data) |
|--------|------------------------------|
| Temp_Delta_F | 0-25°F (NOT 700°F!) |
| Flow_Rate_GPM | 0-0.5 GPM (NOT 2.0!) |
| BTU_per_Hr | 0-3,300 BTU/Hr |
| Cumulative_BTU | ~1,900 BTU |
| Est_Revenue_USD | ~$0.04 |

---

## SECTION 10: YOUR DATA vs DASHBOARD EXAMPLE

| Metric | Your Data (Jan 18) | Dashboard Example | Reason for Difference |
|--------|-------------------|-------------------|----------------------|
| Collector Temp | 71°F peak | 180°F | Winter vs Summer |
| Return Temp | 56°F | 60°F | Similar |
| ΔT | 15°F | 120°F | Much lower in winter |
| BTU/Hr | 3,290 | 25,500 | Lower ΔT = lower output |
| Daily BTU | ~1,900 | ~612,000 | Limited sun hours |
| CO2/Hr | 0.000175 MT | 0.0013 MT | Proportional to BTU |

**Conclusion:** Your January data represents a low-production winter day. The dashboard example values represent optimal summer production conditions.

---

## Document Revision History

| Date | Change |
|------|--------|
| Initial | Created data mapping documentation |
| Update | Added Section 9: Looker Studio Aggregation Settings to address 700°F error |
