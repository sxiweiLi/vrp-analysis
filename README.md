# Equity variance risk premium research
## (in phase 1 currently)

This project is the first phase of a larger quantitative reseach project stuyding the var risk premia (vrp) in the s&p 500 and individual equities

Goal of this phase is the test whether implied vol (IV) represented by the VIX has historically been priced above the realized vol (RV) that actually occurred over the matching forward horizon

This is an ex-post existance test. It does not attempt to build a live trading strategy yet. Instead, it asks whether the premium exists historically and how persistent it has been across multiple regimes.

# Research Q

Has the market's implied 30-day volatility historically been higher than the volatility that actually realized over the next 30 days?

# Concept

The VIX represents the market's annualized expectation of S&P 500 volatility over roughly the next 30 calendar days. 

Since 30 calendar days is approx 21 trading days, this project compares the VIX(t) with RV(t, t+21)
The basic vrp measure is:

VRP_t = VIX_t - RV(t+21), such that RV(t+21) = stdv of daily log return distribution scaled by sqrt(252).

Positive value: IV > RV (our edge)

Negative value: IV < RV
