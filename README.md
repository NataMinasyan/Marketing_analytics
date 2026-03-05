# Marketing_analytics
# Bass Diffusion Analysis: Tecno Megabook S14 Launch

## 1. Innovation Selection
* **Target Innovation:** Tecno Megabook S14 (2025).
* **Look-alike Innovation:** Apple Mac (Historical Quarterly Shipments).
* **Justification:** The Apple Mac serves as the ideal benchmark for the premium Ultrabook segment. Both devices target a high-end demographic of professionals and students. While Tecno is a "challenger" brand, it aims to replicate the adoption speed and social contagion (ecosystem prestige) characteristic of the MacBook series.

---

## 2. Methodology & Parameters
The analysis utilizes the **Bass Diffusion Model** to forecast market adoption based on two primary coefficients and a market potential estimate.

### Derived Parameters from Historical Data
By applying Non-Linear Least Squares (NLS) regression to the historical Apple Mac shipment data, the following coefficients were derived:
* **$p$ (Coefficient of Innovation) = 0.004918:** Reflects adoption driven by advertising and initial brand reputation.
* **$q$ (Coefficient of Imitation) = 0.400145:** Reflects adoption driven by word-of-mouth and social proof.
* **$M$ (Market Potential):** Scaled using Fermi Estimation for a realistic challenger brand trajectory.

### Fermi Estimation for Tecno ($M$)
To ground the forecast in market reality, a top-down Fermi estimation was performed:
1.  **Global annual PC shipments:** ~186M units (IDC, 2024).
2.  **Ultrabook segment share:** 38% (~70M units/year).
3.  **Total User Pool (5-year replacement cycle):** ~350M users.
4.  **Target Share (Challenger Brand):** Assuming a potential 7% market share (benchmarked against ASUS), the total potential market for the Megabook lifecycle is estimated at **24.5 Million Units**.

---

## 3. Diffusion Prediction
The diffusion of the Tecno Megabook S14 follows a classic bell curve for periodic sales and an S-curve for cumulative adoption.



### Key Forecast Highlights:
* **Introduction Phase:** Q1 starts with approximately **147,000 units**, primarily driven by tech innovators ($p$).
* **Takeoff:** Between Q6 and Q10, the imitation effect ($q$) takes over, leading to rapid market acceleration.
* **Peak Adoption:** The product reaches its maximum quarterly volume in **Quarter 11**, with **2.49 million new units** sold.
* **Maturity:** After Quarter 20, the market reaches saturation as the majority of the potential 24.5M users have adopted the device.

---

## 4. Scope & Justification
* **Selected Scope:** Global (Worldwide).
* **Justification:** 1.  **Data Consistency:** The Apple Mac look-alike data is reported on a global scale. Maintaining a global scope ensures the mathematical integrity of the $p$ and $q$ coefficients.
    2.  **Brand Strategy:** Tecno is an international brand with a significant presence in Africa and expanding operations in SE Asia and Europe. A global analysis captures the full strategic potential of the Megabook's expansion.

---

## 5. Adopter Estimation Table
The following table provides the quarterly forecast for new and cumulative adopters (in millions).

| Quarter | New Adopters (M) | Cumulative Adopters (M) | Phase |
| :--- | :--- | :--- | :--- |
| 1 | 0.148 | 0.148 | Launch |
| 4 | 0.464 | 1.149 | Early Adoption |
| 8 | 1.632 | 5.625 | Growth |
| **11** | **2.490** | **12.451** | **Peak** |
| 15 | 1.524 | 20.594 | Maturity |
| 20 | 0.288 | 23.903 | Saturation |

---

## 6. Technical Appendix (Python Implementation)
The forecast was generated using the following discrete Bass Model logic:

```python
import numpy as np

def bass_cumulative(t, p, q, M):
    return M * (1 - np.exp(-(p + q) * t)) / (1 + (q / p) * np.exp(-(p + q) * t))

# Parameters
p, q, M = 0.004918, 0.400145, 24.5
quarters = np.arange(1, 41)
cumulative = bass_cumulative(quarters, p, q, M)
periodic = np.diff(cumulative, prepend=0)