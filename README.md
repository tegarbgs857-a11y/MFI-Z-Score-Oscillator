# MFI Z-Score Oscillator (Pine Script v6)

An advanced volume-weighted momentum oscillator developed in Pine Script v6. This system normalizes the standard Money Flow Index (MFI) using a rolling Z-Score framework, transforming a bounded indicator into a dynamic statistical distribution tracker to identify institutional volume anomalies and hidden market accumulation.

## 🧮 Quantitative Framework

While the standard MFI oscillates strictly between 0 and 100 based on fixed thresholds (e.g., 80/20), it fails to account for shifting market regimes and cyclical volatility changes. This indicator solves that structural limitation by converting raw money flow into standardized units ($\sigma$) away from its historical rolling mean.

### Mathematical Modeling

1. **Volume-Weighted Price Extraction ($MFI$):**
   Calculates the typical price velocity multiplied by volume over period $k$.

2. **Rolling Statistical Normalization ($Z$):**
   Extracts the moving average ($\mu$) and sample standard deviation ($\sigma$) over a larger historical sample lookback window ($m$), where $m > k$ to avoid high autocorrelation distortions.

   $$\mu_{MFI} = \frac{1}{m} \sum_{i=0}^{m-1} MFI_{t-i}$$

   $$\sigma_{MFI} = \sqrt{\frac{1}{m-1} \sum_{i=0}^{m-1} (MFI_{t-i} - \mu_{MFI})^2}$$

3. **Z-Score Synthesis:**
   $$Z_{MFI} = \frac{MFI_{t} - \mu_{MFI}}{\sigma_{MFI}}$$

---

## 🚦 System Signals & UI Color Interpretation

The oscillator dynamic line and background colors adapt instantly based on standard deviation breaches:

| Signal Color | Market State | Technical Condition | Analytical Action |
| :--- | :--- | :--- | :--- |
| 🔴 **Red** | **Overbought Expansion** | $Z_{MFI} \ge +1.5\sigma$ | Anticipate Trend Exhaustion / Take Profit |
| 🔵 **Blue** | **Oversold Expansion** | $Z_{MFI} \le -1.5\sigma$ | Watch for Hidden Accumulation / Long Entries |
| ⚪ **Gray** | **Statistical Equilibrium** | Between $-1.5\sigma$ and $+1.5\sigma$ | Normal Mean-Reverting Flow |

---

## 📈 Analytical Use Cases & Market Interpretation (Case Study)
<img width="1818" height="887" alt="ANTM_2026-07-18_23-40-52" src="https://github.com/user-attachments/assets/8d7e46c6-599d-427c-bc90-9d9abe08b384" />

Unlike lagging retail indicators, the MFI Z-Score excels at capturing institutional footprints through divergence and volume anomalies before price expansions occur.

### 1. Hidden Institutional Accumulation (Volume-Price Anomalies)
* **Price Behavior:** The asset enters a strict horizontal range or sideways consolidation structure, showing no clear directional bias to the retail eye.
* **Z-Score Behavior:** The oscillator drops into the **Oversold Zone (Blue)**, but as price continues ranging, the Z-Score begins making distinct higher lows, tracking a steady upward trajectory back toward the statistical mean.
* **Market Synthesis:** This significant divergence represents **hidden accumulation**. Institutional players are aggressively absorbing selling pressure and building long liquidity within the range without driving the spot price up prematurely. This setup provides high-probability entries right before a major bullish expansion.

### 2. Statistical Divergence for Risk Mitigation & Take Profit
The indicator serves as an objective tool for trend exhaustion:
* When the price prints a higher high but the MFI Z-Score prints a significantly lower high near or above the **Overbought Zone (Red)**, it signals volume-weighted momentum exhaustion (Bearish Divergence).
* Traders can utilize this behavior to systematically scale out of positions, tighten trailing stops, or anticipate localized mean-reversion zones.

---

## 🛠️ Input Configuration

### Core Statistical Settings
* `MFI Execution Period` (Default: 14): The calculation loop window for the primary money flow capture.
* `Z-Score Sample Window` (Default: 100): The broad historical lookback matrix used to formulate stable mean and variance thresholds.

## 📜 License
This project is open-source under the MIT License. Created by **Tegar Kusuma**.
