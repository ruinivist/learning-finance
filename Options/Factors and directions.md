# Factors and directions

**Assumptions**

- only the factor heading under discussion is assumed to be changing, rest are fixed.
  - so even if rising rates may cause stock prices to fall, it's not something we account for in this discussion. These are partial derivatives aka sensitivities

## Interest rate

Higher rates raise call premiums and lower put premiums, holding other inputs fixed. Assume European options on a stock with no dividends, constant volatility, and Black-Scholes pricing. Here $S_0$ is today's stock price, $K$ the strike, $\tau$ years to expiry, and $r$ the continuously compounded annual risk-free rate.

These are three ways to justify the same underlying financing effect; they do not add together as separate effects.

### 1. Black-Scholes

Under the risk-neutral measure $Q$,

$$E^Q[S_\tau]=S_0e^{r\tau}.$$

Higher $r$ shifts terminal stock prices upward while $K$ stays fixed. Calls benefit; puts lose value. A put's payoff is $\max(K-S_\tau,0)$: it falls as the stock rises, but stops at zero.

Discounting also matters. Let $A=e^{-r\tau}S_\tau=S_0e^{-\sigma^2\tau/2+\sigma\sqrt{\tau}Z}$ be the discounted terminal stock price, where $\sigma$ is annualized volatility and $Z\sim N(0,1)$ under $Q$. Unlike $E^Q[S_\tau]$, $A$ is random; its expectation is $E^Q[A]=S_0$. Today's premiums are

$$C_0=E^Q[\max(A-Ke^{-r\tau},0)].$$

$$P_0=E^Q[\max(Ke^{-r\tau}-A,0)].$$

Higher $r$ reduces $Ke^{-r\tau}$ while leaving $A$ unchanged. The call expression rises; the put expression falls, with each payoff floored at zero. This establishes the directions within the model, rather than predicting actual stock-price moves.

### 2. Paying or receiving the fixed strike later

A call lets you defer paying $K$ until expiry. Higher rates make that delay more valuable because the cash can earn more interest. A put lets you receive $K$ at expiry; higher rates make that future receipt worth less today. Both follow from the strike's present value, $Ke^{-r\tau}$, falling as $r$ rises.

### 3. Financing a delta hedge

A delta-neutral hedge offsets the option position's sensitivity to the stock price with shares.

- Short call or long put: buy shares to hedge. Higher rates increase borrowing costs or interest forgone on cash. A call seller needs more premium; a put buyer is willing to pay less.
- Long call or short put: short shares to hedge. In the model, the proceeds earn interest. Higher rates let a call buyer pay more or a put seller accept less. Lower rates hurt these positions.

For existing positions, higher rates help long calls and short puts, and hurt short calls and long puts. The premium already paid or received stays fixed; the price to close changes.

> Sensitivity to interest rate is $\rho$

### Practice

<details>
<summary>How do higher interest rates affect call and put prices?</summary>

For European equity options, higher rates increase call prices and decrease put prices, holding the current stock price, volatility, dividends, and time to expiry fixed. This sensitivity is called rho.

A call lets you defer paying the strike, which becomes more valuable at higher rates. A put gives you the right to receive the strike at expiry, and that future payment is worth less today when rates are higher.

</details>

<details>
<summary>What if the stock price also falls when rates rise?</summary>

A falling stock price hurts a long call and helps a long put. The overall move depends on the size of that effect and the direct rate effect, as well as changes in implied volatility or expected dividends.

</details>

<details>
<summary>How does risk-neutral pricing explain the rate effect?</summary>

With the current stock price fixed, a higher rate increases the risk-neutral forward price and also changes the discount factor. In Black-Scholes, the combined effect gives a European call positive rho and a European put negative rho.

The risk-neutral forward price is a pricing quantity, not a forecast that the stock will rise in reality.

</details>

---

Summary

- rates
  - call lets you defer paying a fixed $K$ so higher rates make it more attractive, opposite for puts as you receive fixed $K$ at expiry
  - TODO
