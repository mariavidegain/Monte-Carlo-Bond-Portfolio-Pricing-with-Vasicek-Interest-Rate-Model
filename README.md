# Monte-Carlo-Bond-Portfolio-Pricing-with-Vasicek-Interest-Rate-Model
Monte Carlo simulation with bond portfolio pricer and calculation of duration and convexity, using Vasicek interest rate model to calculate rates

# What it does
We calculate how interest rates evolve using the Vasicek interest rate model. With it, we calculate the next day rate, and based on that, how rates evolve over x years — this is one interest rate path.
With a specific path, we calculate a bond's price by discounting each coupon payment and the face value back to today using the rates accumulated along the path. Using that function, we price three bonds within the same interest rate path as part of a portfolio. For each bond we also calculate Modified Duration and Convexity, and aggregate them as weighted averages across the portfolio.
After, we run a Monte Carlo simulation — we simulate different portfolio prices across many interest rate paths to get a distribution of possible outcomes.
From that distribution we calculate Value at Risk (VaR) at 95% and 99% confidence levels, and we plot the frequency of each portfolio price and how rates evolve (capped at 20 paths, otherwise it's not readable).

# Risk metrics
Modified Duration — measures how sensitive the portfolio price is to a 1% change in interest rates
Convexity — corrects for the curvature in the price/rate relationship that duration alone misses
VaR 95% — maximum expected loss with 95% confidence
VaR 99% — maximum expected loss with 99% confidence

# Parameters
initial_rate: Starting interest rate
theta: Long-run mean rate (Vasicek pulls toward this)
k: Mean reversion speed
annual_volatility: Annual volatility of interest rates

# Libraries
numpy
matplotlib

# Output
The average price of the portfolio is $24705.49
VaR at 95% confidence is $2257.42.
VaR at 99% confidence is $3196.22.
The average portfolio modified duration is 5.47.
The average portfolio convexity is 37.25.
