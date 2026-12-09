# Options

Start with **Early exercise** for contract basics or **Binomial option pricing** for a worked pricing example. Read **Black–Scholes** for the formula and **Brownian motion** for the derivation.

## Contracts and exercise

- Learn when American and European options can be exercised, when early exercise can make sense, and how it affects option value. Includes practice problems with answers. [Early exercise](Early%20exercise%20-%20American%20vs%20European%20options.md)
- See how cash dividends affect stock and option prices, and when an upcoming dividend can make early exercise of an American call worthwhile. [Dividends and option prices](Dividends%20and%20option%20prices.md)

## Pricing models

- Start with a stock that can move up or down. The notebook prices options in a tree, shows how to match an option’s payoff with stock and cash, and explains why that gives the same price as risk-neutral pricing. [Binomial option pricing notebook](Binomial%20Option%20Pricing.ipynb)
- See how the Black–Scholes formula prices a European call on a stock with no dividends and what $N(d_1)$ and $N(d_2)$ mean. [Black–Scholes](Black%20scholes.md)
- Follow the math from a random walk to geometric Brownian motion, the stock price model used in the Black–Scholes derivation. [Brownian motion](Brownian%20motion.md)
- See how binomial prices oscillate as the number of time steps increases. [Binomial convergence chart](binomial_estimate_vs_theoretical_limit.svg)

## Interest rates

- See why a higher risk-free rate raises European call prices and lowers European put prices in Black–Scholes when the stock pays no dividends and other inputs stay fixed. Includes an explanation based on the present value of the strike. [Factors and directions](Factors%20and%20directions.md)
- See how a higher risk-free rate can affect a risky asset’s required return and price when expected cash flows and the risk premium stay fixed. [Interest rates and risk premium](Interest%20rates%20and%20risk%20premium.md)
