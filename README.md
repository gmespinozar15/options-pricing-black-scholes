# 📊 Options Pricing — Black-Scholes & Binomial Tree

## 📌 Description
Implementation of two classic quantitative finance models for options pricing:
Black-Scholes (closed-form) and Cox-Ross-Rubinstein Binomial Tree (numerical).
Applied to real AAPL market data with full Greeks calculation, price surface
visualization, and Put-Call Parity verification.

## 🎯 Objectives
- Price European and American options using two industry-standard models
- Calculate all five option Greeks (Delta, Gamma, Vega, Theta, Rho)
- Build an interactive option price surface (Strike × Volatility)
- Verify Put-Call Parity with real market data
- Quantify the early exercise premium for American options

## 🛠️ Tech Stack
- Python 3.11
- NumPy, SciPy — Black-Scholes & Binomial Tree implementation
- yfinance — real-time spot price & historical volatility
- Matplotlib — Greeks visualization
- Plotly — interactive option price surface

## 📊 Market Data (Real-Time via yfinance)
- **Underlying:** AAPL
- **Spot Price:** $270.23
- **Strike Price:** $270.00 (ATM)
- **Expiry:** 30 days
- **Historical Volatility:** 23.56%
- **Risk-Free Rate:** 5.00%

> ✅ No dataset download required — yfinance fetches data automatically.

## 📈 Results

### Model Comparison

| Model | Call Price | Put Price |
|-------|-----------|----------|
| Black-Scholes (European) | $7.9520 | $6.6147 |
| Binomial Tree (European, N=200) | $7.9488 | $6.6114 |
| Binomial Tree (American, N=200) | $7.9488 | $6.6902 |

**Key findings:**
- ✅ **Black-Scholes and Binomial Tree converge** — difference < $0.004,
  confirming the numerical accuracy of the CRR implementation
- 💰 **Early Exercise Premium (Put):** $0.0787 — American puts are worth
  more than European puts due to the right to exercise early
- 🔗 **Put-Call Parity:** Verified (error < $0.000001)

### Option Greeks (at Spot=$270.23, Strike=$270.00)

| Greek | Definition | Use |
|-------|-----------|-----|
| Delta | Price sensitivity to S | Directional hedge ratio |
| Gamma | Rate of Delta change | Convexity risk |
| Vega | Sensitivity to volatility | Vol trading |
| Theta | Time decay per day | Time risk |
| Rho | Sensitivity to rates | Interest rate risk |

## 📐 Models Implemented

### Black-Scholes Formula
d1 = [ln(S/K) + (r + σ²/2)·T] / (σ·√T)
d2 = d1 - σ·√T
C  = S·N(d1) - K·e^(-rT)·N(d2)
P  = K·e^(-rT)·N(-d2) - S·N(-d1)


### Cox-Ross-Rubinstein Binomial Tree

u = e^(σ·√Δt)     d = 1/u
p = (e^(r·Δt) - d) / (u - d)   [risk-neutral probability]


## 📁 Repository Structure
options-pricing-black-scholes/
├── notebooks/
│   └── 01_Options_Pricing.ipynb
├── reports/
│   └── figures/
│       ├── option_surface.html    # Interactive price surface
│       └── greeks.png             # All 5 Greeks vs Spot Price
├── src/
│   ├── black_scholes.py
│   ├── binomial_tree.py
│   └── greeks.py
├── requirements.txt
├── .gitignore
└── main.py


## 🚀 How to Run
git clone https://github.com/gmespinozar15/options-pricing-black-scholes
cd options-pricing-black-scholes
pip install -r requirements.txt
jupyter lab


## 📚 References
- Black, F. & Scholes, M. (1973). *The Pricing of Options and Corporate
  Liabilities.* Journal of Political Economy.
- Cox, J., Ross, S. & Rubinstein, M. (1979). *Option Pricing: A Simplified
  Approach.* Journal of Financial Economics.

## 👩‍💻 Author
Gabriela Espinoza — [LinkedIn](www.linkedin.com/in/gabriela-espinoza-a75447388) · [GitHub](https://github.com/gmespinozar15)
