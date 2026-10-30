# Understanding PV String & Solar Generation in Home Assistant

> [!NOTE]
> **Credits & Acknowledgements:**  
> This guide was originally researched and written by **[@DaiButt](https://github.com/DaiButt)** and **[@macxq](https://github.com/macxq)**.  
> This updated edition incorporates modern **FoxESS Cloud OpenAPI** endpoints, UI Helpers, monotonic ratchet safeguards (v0.52+), and multi-string expansion up to 18 strings (v0.43+ / v0.60+).

---

There are three primary ways to track and understand your solar photovoltaic (PV) generation using `foxess-ha`. Depending on whether you want a quick plug-and-play setup for the **Home Assistant Energy Dashboard** or detailed tracking of **individual solar strings/arrays**, choose the method that best fits your setup.

---

## Method 1: Direct Cloud Inverter Yield (Recommended for Energy Dashboard)

The FoxESS Cloud OpenAPI exposes direct inverter generation counters via `/op/v0/device/generation`:
* **`FoxESS - Energy Generated`** (`sensor.<device>_energy_generated`): Cumulative daily solar energy (kWh), resetting automatically at local midnight.
* **`FoxESS - Generation Power`** (`sensor.<device>_generation_power`): Real-time AC power output (kW).
* **`FoxESS - Energy Generated Cumulative`** (`sensor.<device>_energy_generated_cumulative`): Total lifetime inverter yield (kWh).
* **`FoxESS - PVEnergyTotal`** (`sensor.<device>_pvenergytotal`): Total PV production today for supported hybrid models.

```mermaid
flowchart LR
    PV["☀️ Solar PV Arrays<br/>(Strings 1–N)"]
    INV["⚡ FoxESS Inverter<br/><b>FoxESS - Energy Generated</b><br/><i>(Direct meter reading)</i>"]
    BAT["🔋 Battery Storage"]
    LOAD["🏠 Home Consumption"]
    GRID["🔌 Power Grid"]

    PV --> INV
    INV --> BAT
    INV --> LOAD
    INV --> GRID
```

### Why this is the recommended approach:
1. **Accurate & Reliable:** Directly matches the daily generation values reported in the official FoxESS Cloud mobile app and portal.
2. **Battery Compatible:** On modern FoxESS OpenAPI firmware, `Energy Generated` represents gross inverter generation.
3. **Built-in Spike Protection:** Protected by `foxess-ha`'s sanity check threshold (`energyGeneratedSanityCheck`, default 100 kWh) to prevent cloud telemetry corruption from impacting your long-term statistics.
4. **Energy Dashboard Ready:** Simply assign **`FoxESS - Energy Generated`** as your **Solar Production** source under **Settings ➔ Dashboards ➔ Energy**.

---

## Method 2: Calculated Energy Balance (`FoxESS - Solar`)

Historically, to derive real-time solar production when direct hardware registers were unavailable, `foxess-ha` computes a mathematical energy balance equation:

$$\text{In} - \text{Out} = \text{Accumulation}$$
$$(\text{Solar} + \text{Grid Consumption}) - (\text{House Load} + \text{FeedIn}) = \text{Battery Charge} - \text{Battery Discharge}$$

Rewritten for Solar:
$$\mathbf{Solar} = \mathbf{Loads} + \mathbf{Battery\ Charge} + \mathbf{FeedIn} - \mathbf{Grid\ Consumption} - \mathbf{Battery\ Discharge}$$

```mermaid
flowchart TD
    subgraph BalanceBox["⚖️ Energy Balance Equation"]
        direction TB
        L["+ Loads (House)"]
        C["+ Battery Charge"]
        F["+ Feed-in (Export)"]
        G["- Grid Consumption (Import)"]
        D["- Battery Discharge"]
    end

    L --> CALC["🧮 Result"]
    C --> CALC
    F --> CALC
    G --> CALC
    D --> CALC
    CALC --> SOLAR["☀️ FoxESS - Solar (Daily kWh)<br/>⚡ FoxESS - Solar Power (Real-time kW)"]
```

In `foxess-ha`, these are provided as:
* **`FoxESS - Solar`** (`sensor.<device>_solar`): Daily accumulated energy (kWh).
* **`FoxESS - Solar Power`** (`sensor.<device>_solar_power`): Instantaneous calculated power (kW).

### Improvements in Modern Versions (v0.52+ & v0.59):
* **No More Negative Bars (v0.52):** In older versions, nighttime inverter self-consumption or calculation drift caused `sensor.foxess_solar` to decrease slightly overnight, resulting in confusing "negative solar generation" bars in the Energy Dashboard. This is now fully eliminated using an internal **monotonic ratchet** (`max_today`), ensuring daily totals never decrease before midnight.
* **Midnight Rollover (v0.59):** Stale report cache retention across midnight is automatically discarded.
* **Note on Missing Meters:** If your installation lacks smart meters or CT clamps (or if FoxESS Cloud returns `0` for grid import/export during cloud latency), this formula will temporarily miscalculate (as seen in Issue #396). For the Energy Dashboard, **Method 1** remains preferred.

---

## Method 3: Individual PV String Monitoring (Strings 1 to 18)

If you have multiple solar arrays (e.g., East/West split, roof vs. garage) and want to analyze the individual performance of each string, FoxESS Cloud provides real-time power, current, and voltage for each string:

* **Strings 1–4:** `sensor.<device>_pv1_power` through `_pv4_power` (available on standard inverters).
* **Strings 5–6:** `sensor.<device>_pv5_power` and `_pv6_power` (supported on H3 Pro models).
* **Strings 7–18:** `sensor.<device>_pv7_power` through `_pv18_power` (enabled by turning on **Extended PV strings (`extendPV`)** in the integration's configuration options for Fox R-series or commercial inverters).

```mermaid
flowchart TD
    subgraph Arrays["☀️ Solar Arrays"]
        PV1["PV String 1 (e.g. East)"]
        PV2["PV String 2 (e.g. West)"]
    end

    subgraph Telemetry["⚡ Real-Time Power (kW)"]
        S1["sensor.foxess_pv1_power"]
        S2["sensor.foxess_pv2_power"]
    end

    subgraph Integrals["📈 Left Riemann Sum Integrals (kWh)"]
        R1["sensor.pv1_energy (Riemann Left)"]
        R2["sensor.pv2_energy (Riemann Left)"]
    end

    subgraph Dashboard["📊 Home Assistant Energy Dashboard"]
        DASH["Solar Production<br/>(Tracks separate array contributions & forecasts)"]
    end

    PV1 --> S1 --> R1 --> DASH
    PV2 --> S2 --> R2 --> DASH
```

Because string sensors report instantaneous power in **kW** rather than accumulated energy in **kWh**, they cannot be plugged directly into the Energy Dashboard. You can easily convert them into energy sensors using Home Assistant's built-in **Riemann Sum Integral** helper.

---

### Step-by-Step Setup: Converting String Power (kW) to Energy (kWh)

#### Option A: Via Home Assistant UI (Recommended)
1. Go to **Settings ➔ Devices & services ➔ Helpers**.
2. Click **+ Create Helper** and select **Integration - Riemann sum integral sensor**.
3. Configure the helper for each string:
   * **Name:** `PV1 Energy`
   * **Input sensor:** `sensor.foxess_pv1_power`
   * **Integration method:** **`Left Riemann sum`** *(CRITICAL: Do NOT use the default Trapezoidal method! Trapezoidal integration causes massive mathematical overestimations on intermittent solar profiles).*
   * **Metric prefix:** `None`
   * **Time unit:** `Hours`
4. Repeat for String 2 (`PV2 Energy`), etc.
5. In **Settings ➔ Dashboards ➔ Energy**, under **Solar Production**, add each generated helper (`sensor.pv1_energy`, `sensor.pv2_energy`).

#### Option B: Via `configuration.yaml`
```yaml
sensor:
  - platform: integration
    source: sensor.foxess_pv1_power
    name: pv1_energy
    unit_prefix: k
    round: 2
    method: left

  - platform: integration
    source: sensor.foxess_pv2_power
    name: pv2_energy
    unit_prefix: k
    round: 2
    method: left
```

---

## Method 4: Daily Totals per String via Utility Meter

If you want independent daily resetting entities for each string outside of the Energy Dashboard:

#### Option A: Via UI Helpers
1. Go to **Settings ➔ Devices & services ➔ Helpers ➔ + Create Helper**.
2. Select **Utility Meter**.
3. Choose your Riemann sum entity (`sensor.pv1_energy`), set the cycle to **Daily**, and save.

#### Option B: Via `configuration.yaml`
```yaml
utility_meter:
  daily_pv1_energy:
    source: sensor.pv1_energy
    cycle: daily

  daily_pv2_energy:
    source: sensor.pv2_energy
    cycle: daily
```

---

## 🌙 Tip: Handling Offline Inverters at Night (`show_unknown_zero`)

For solar-only inverters (T/G series) or micro-inverters that completely power off after dark:
* In older versions, PV power sensors would transition into `unavailable` or `unknown`, which could disrupt dashboard graphs or Riemann sum helpers.
* Starting in **v0.60.0b1**, enable the **"Show zero when inverter is offline" (`show_unknown_zero`)** option in the integration's settings (**Settings ➔ Devices & services ➔ FoxESS ➔ Configure**).
* When enabled, string powers and voltages cleanly report `0.0` while the inverter is offline, and cumulative daily totals are safely preserved.

---

## Comparison Summary

| Method | Target Entity | Battery Compatible? | Individual Strings? | Recommended For |
|---|---|:---:|:---:|---|
| **Method 1** | `FoxESS - Energy Generated` | ✅ Yes | ❌ Total only | **Home Assistant Energy Dashboard** (Fastest & most reliable) |
| **Method 2** | `FoxESS - Solar` | ✅ Yes | ❌ Total only | Real-time energy balance diagnostics |
| **Method 3** | `FoxESS - PV1/2/.. Power` + Riemann Helper | ✅ Yes | ✅ Yes (up to 18 strings) | Multi-array analysis & solar forecasting (Solcast / Forecast.Solar) |
