# Black–Scholes

<!-- sr:bs-gbm-log-return -->
Under geometric Brownian motion with constant annual drift $\mu$ and annualized volatility $\sigma$, the log return over $T$ years has the same distribution as ==$(\mu-\tfrac12\sigma^2)T+\sigma\sqrt{T}Z$==, where $Z\sim N(0,1)$.

<!-- sr:bs-volatility-horizon -->
<details>
<summary>Under geometric Brownian motion, annualized volatility is 20%. What is the standard deviation of the three-month log return?</summary>

<details><summary>Hint</summary>Three months is $T=1/4$ of a year. How does the standard deviation scale with time?</details>

$\sigma\sqrt{T}=0.20\sqrt{1/4}=0.10$, or 10%. Variance scales with time, so standard deviation scales with its square root.
</details>

<!-- sr:bs-ito-correction -->
<details>
<summary>Under geometric Brownian motion, why is the expected one-year log return below the stock’s annual drift $\mu$ when volatility is positive?</summary>

Applying Itô’s formula to the log of the stock price subtracts half the annual variance. The expected one-year log return is $\mu-\tfrac12\sigma^2$, where $\sigma$ is annualized volatility.
</details>

## Pricing a call

<!-- sr:bs-call-assumptions -->
<details>
<summary>What assumptions about exercise, dividends, rates, volatility and trading underlie the basic Black–Scholes stock call formula?</summary>

The call is European, so it can be exercised only at expiry. The stock pays no dividends and follows geometric Brownian motion with constant positive volatility. The risk-free rate is constant, and trading is continuous and frictionless.
</details>

<!-- sr:bs-call-price -->
<details>
<summary>What is the Black–Scholes price of a European call on a non-dividend-paying stock in terms of $N(d_1)$ and $N(d_2)$?</summary>

<details><summary>Hint</summary>Subtract the present value of the expected strike payment from the present value of the stock you expect to receive.</details>

$$C_0=S_0N(d_1)-Ke^{-rT}N(d_2).$$

$S_0$ is the current stock price, $K$ the strike, $r$ the continuously compounded annual risk-free rate, $T$ the years to expiry and $N$ the standard normal cumulative distribution function.
</details>

### The terms in $d_1$ and $d_2$

<!-- sr:bs-d2-standardized-distance -->
<details>
<summary>In Black–Scholes without dividends, how do you express $d_2$ as the distance from the log strike to the risk-neutral expected log price, in standard deviations?</summary>

<details><summary>Hint</summary>Start with log moneyness $\ln(S_0/K)$. Add the expected risk-neutral log return, then divide by the log return’s standard deviation.</details>

$$d_2=\frac{\ln(S_0/K)+(r-\tfrac12\sigma^2)T}{\sigma\sqrt{T}}.$$

$S_0$ is the current stock price, $K$ the strike, $r$ the continuously compounded annual risk-free rate, $\sigma$ annualized volatility and $T$ the years to expiry.
</details>

### How GBM leads to $N(d_2)$: probability of exercise

<!-- sr:bs-risk-neutral-drift -->
For a non-dividend-paying stock under geometric Brownian motion, switching to risk-neutral pricing replaces the real-world stock drift $\mu$ with ==the continuously compounded risk-free rate $r$==. With annualized volatility $\sigma$, the expected log return over $T$ years becomes ==$(r-\tfrac12\sigma^2)T$==.

<!-- sr:bs-exercise-probability -->
<details>
<summary>Why is the risk-neutral probability that a European call finishes in the money $N(d_2)$ rather than $N(-d_2)$?</summary>

<details><summary>Hint</summary>After standardizing the terminal log price, the log strike is at $-d_2$. Which side of that threshold pays off?</details>

The call pays off above the strike. For a standard normal shock $Z$, that means $Z>-d_2$. By symmetry, $P(Z>-d_2)=P(Z<d_2)=N(d_2)$.
</details>

### What $N(d_1)$ means

<!-- sr:bs-stock-weighted-exercise -->
<details>
<summary>For a Black–Scholes call with a strike of \$100, why do terminal stock prices of \$110 and \$150 count equally toward the exercise indicator but differently toward the stock received?</summary>

Both prices exceed the strike, so the exercise indicator is 1 in either case. The share received is worth more in the \$150 outcome. While $N(d_2)$ uses risk-neutral probabilities, $N(d_1)$ weights each outcome by its terminal stock price relative to the mean, $S_T/E^Q[S_T]$.
</details>

<!-- sr:bs-conditional-stock-price -->
<details>
<summary>For a Black–Scholes call without dividends, how does the risk-neutral expected stock price conditional on exercise compare with the unconditional mean $E^Q[S_T]$?</summary>

<details><summary>Hint</summary>The expected stock received is $E^Q[S_T]N(d_1)$. Divide by the probability of exercise.</details>

$$E^Q[S_T\mid S_T>K]=E^Q[S_T]\frac{N(d_1)}{N(d_2)}.$$

The ratio exceeds 1 because conditioning on exercise keeps only terminal prices above the strike $K$.
</details>

### Why does $d_1$ have a plus sign?

<!-- sr:bs-d1-volatility-sign -->
<details>
<summary>Why does the volatility adjustment in Black–Scholes change from $-\tfrac12\sigma^2T$ in the numerator of $d_2$ to $+\tfrac12\sigma^2T$ in $d_1$?</summary>

<details><summary>Hint</summary>Weighting by the terminal stock price gives more weight to large normal shocks. What happens to the mean of the shock?</details>

Stock-price weighting shifts the standard normal shock’s mean from 0 to $\sigma\sqrt{T}$ without changing its variance. The exercise threshold stays at $-d_2$, so $d_1=d_2+\sigma\sqrt{T}$. With the common denominator $\sigma\sqrt{T}$, this adds $\sigma^2T$ to the numerator.
</details>

### Why is there no explicit discount factor in the stock component?

<!-- sr:bs-stock-discount-cancellation -->
<details>
<summary>In the Black–Scholes call price, why does the strike term show a discount factor while the stock term $S_0N(d_1)$ does not?</summary>

<details><summary>Hint</summary>What growth factor is already in the risk-neutral expected price of a non-dividend-paying stock?</details>

Both terms are discounted. With continuously compounded annual risk-free rate $r$ and $T$ years to expiry, the stock’s risk-neutral growth cancels the discount factor: $e^{-rT}S_0e^{rT}N(d_1)=S_0N(d_1)$. The fixed strike $K$ has no offsetting growth factor, so its term remains $Ke^{-rT}N(d_2)$.
</details>
