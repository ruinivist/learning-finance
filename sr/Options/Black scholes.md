# Black–Scholes

<!-- sr:bs-gbm-log-return -->
Under geometric Brownian motion (GBM) with [constant annual drift $\mu$ and volatility $\sigma$](#scope), the [log return](#focus) over $T$ years satisfies

$$\ln(S_T/S_0)\overset{d}{=}⟦(\mu-\tfrac12\sigma^2)T+\sigma\sqrt{T}Z⟧,\quad Z\sim N(0,1).$$

<!-- sr:bs-volatility-horizon -->
<details>
<summary>Under GBM with [annualized volatility $\sigma=20\%$](#scope), what is the [standard deviation](#focus) of the three-month log return?</summary>

$$\sigma\sqrt T=0.20\sqrt{3/12}=\htmlClass{focus}{10\%}.$$

<details><summary>Hint</summary>Which scales linearly with time, variance or standard deviation?</details>

<!-- explanation -->
Three months is a quarter of a year. The [variance](#key) falls to a quarter of the annual variance, so the standard deviation halves.
</details>

<!-- sr:bs-ito-correction -->
<details>
<summary>Under GBM with [$\sigma>0$](#scope), why is the [expected one-year log return](#focus) below the annual stock drift $\mu$?</summary>

Taking the log introduces the [Itô correction](#key), which subtracts half the annual variance.

$$\htmlClass{focus}{E[\ln(S_1/S_0)]}=\mu\underbrace{-\tfrac12\sigma^2}_{\small\textstyle\htmlClass{key}{\text{Itô correction}}}.$$

<!-- explanation -->
A 10% gain followed by a 10% loss turns 100 into 99. The log loss outweighs the log gain. The correction captures this asymmetry for small random moves.
</details>

## Pricing a call

<!-- sr:bs-call-assumptions -->
<details>
<summary>What [assumptions](#focus) does the basic Black–Scholes stock call formula make about exercise, dividends, stock dynamics, rates and trading?</summary>

- [European exercise](#key) only at expiry.
- No dividends ($q=0$).
- Geometric Brownian motion with constant volatility $\sigma>0$.
- Constant continuously compounded risk-free rate $r$.
- Continuous, frictionless trading.
</details>

<!-- sr:bs-call-price -->
<details>
<summary>Under Black–Scholes [$(q=0)$](#scope), express the [European call price $C_0$](#focus) using $N(d_1)$ and $N(d_2)$.</summary>

$$\htmlClass{focus}{C_0}=\underbrace{S_0N(d_1)}_{\small\textstyle\htmlClass{key}{\text{Stock received}}}-\underbrace{Ke^{-rT}N(d_2)}_{\small\textstyle\htmlClass{key}{\text{Strike paid}}}.$$

<details><summary>Hint</summary>If the call is exercised, what do you receive and what do you pay?</details>

<!-- explanation -->
Both terms are present values. The stock received depends on $S_T$, while the strike $K$ is fixed. The probability of paying $K$ under the risk-neutral measure $Q$ is $N(d_2)$.

$S_0$ is today's stock price, $r$ the continuously compounded annual risk-free rate, $T$ the years to expiry and $N$ the standard normal cumulative distribution function.
</details>

### The terms in $d_1$ and $d_2$

<!-- sr:bs-d2-standardized-distance -->
<details>
<summary>Under Black–Scholes [$(q=0)$](#scope), express [$d_2$](#focus) as the [standardized distance](#key) from $\ln K$ to $E^Q[\ln S_T]$ in terms of $S_0,K,r,\sigma,T$.</summary>

$$\htmlClass{focus}{d_2}=\frac{\overbrace{\ln(S_0/K)+(r-\tfrac12\sigma^2)T}^{\small\textstyle\htmlClass{key}{E^Q[\ln S_T]-\ln K}}}{\underbrace{\sigma\sqrt T}_{\small\textstyle\htmlClass{key}{\operatorname{SD}^Q(\ln S_T)}}}.$$

<details><summary>Hint</summary>Write the terminal log price as a fixed part plus a random shock. Which part determines the mean? Which determines the spread?</details>

<!-- explanation -->
Under the risk-neutral measure $Q$, with $T$ in years and $r$ continuously compounded,

$$\ln S_T=\ln S_0+(r-\tfrac12\sigma^2)T+\sigma\sqrt T Z,\quad Z\sim N(0,1).$$

The shock averages to zero. Subtracting $\ln K$ from the mean gives the numerator because $\ln S_0-\ln K=\ln(S_0/K)$. Only the shock varies, so the standard deviation is $\sigma\sqrt T$.
</details>

### How GBM leads to $N(d_2)$: probability of exercise

<!-- sr:bs-risk-neutral-drift -->
Under GBM [$(q=0)$](#scope), switching to the risk-neutral measure $Q$ replaces the [stock drift](#focus) $\mu$ with ⟦the continuously compounded annual risk-free rate $r$⟧. With annualized volatility $\sigma$ and $T$ in years, the [expected log return](#focus) is

$$E^Q[\ln(S_T/S_0)]=⟦(r-\tfrac12\sigma^2)T⟧.$$

<!-- sr:bs-exercise-probability -->
<details>
<summary>Under Black–Scholes, why is a European call's [risk-neutral exercise probability](#focus) $N(d_2)$ rather than $N(-d_2)$?</summary>

Exercise requires [$S_T>K$](#scope), so we need the [upper tail](#key) above $-d_2$.

$$P^Q(S_T>K)=P^Q(Z>-d_2)=\htmlClass{focus}{N(d_2)}.$$

<details><summary>Hint</summary>What does $N(-d_2)$ count on a standard normal curve?</details>

<!-- explanation -->
Standardizing $\ln S_T$ puts the log strike at $-d_2$. By symmetry of the standard normal $Z$, the area to the right of $-d_2$ equals the area to the left of $d_2$.
</details>

### What $N(d_1)$ means

<!-- sr:bs-stock-weighted-exercise -->
<details>
<summary>For a Black–Scholes call with [$K=100$](#scope), why do $S_T=110$ and $S_T=150$ contribute equally to the [exercise indicator](#focus) but differently to the [stock received](#focus)?</summary>

Both outcomes give $\mathbf1_{\{S_T>K\}}=1$. The share received is worth 110 in one outcome and 150 in the other.

<!-- explanation -->
$N(d_2)$ counts exercise under $Q$. For $N(d_1)$, each outcome gets an extra [stock-price weight](#key) of $S_T/E^Q[S_T]$. The higher price gets more weight.
</details>

<!-- sr:bs-conditional-stock-price -->
<details>
<summary>Under Black–Scholes [$(q=0)$](#scope), express [$E^Q[S_T\mid S_T>K]$](#focus) as a multiple of the unconditional mean $E^Q[S_T]$.</summary>

$$\htmlClass{focus}{E^Q[S_T\mid S_T>K]}=E^Q[S_T]\,\htmlClass{key}{\frac{N(d_1)}{N(d_2)}}.$$

<details><summary>Hint</summary>Divide the expected value of the stock received by the probability of exercise.</details>

<!-- explanation -->
The expected stock received is $E^Q[S_T]N(d_1)$ and exercise has probability $N(d_2)$. The ratio exceeds 1 because conditioning on exercise keeps only prices above $K$.
</details>

### Why does $d_1$ have a plus sign?

<!-- sr:bs-d1-volatility-sign -->
<details>
<summary>Why does the [volatility adjustment](#focus) in Black–Scholes change from $-\tfrac12\sigma^2T$ in the numerator of $d_2$ to $+\tfrac12\sigma^2T$ in $d_1$?</summary>

[Stock-price weighting](#key) shifts the mean of the standard normal shock from $0$ to $\sigma\sqrt T$. The exercise threshold stays at $-d_2$, so $d_1=d_2+\sigma\sqrt T$.

<details><summary>Hint</summary>Which shocks get more weight when each outcome is weighted by $S_T$?</details>

<!-- explanation -->
With the common denominator $\sigma\sqrt T$, adding $\sigma\sqrt T$ adds $\sigma^2T$ to the numerator.

$$-\tfrac12\sigma^2T+\sigma^2T=\htmlClass{focus}{+\tfrac12\sigma^2T}.$$
</details>

### Why is there no explicit discount factor in the stock component?

<!-- sr:bs-stock-discount-cancellation -->
<details>
<summary>In the Black–Scholes call price [$(q=0)$](#scope), why does $Ke^{-rT}N(d_2)$ show a discount factor while [$S_0N(d_1)$](#focus) does not?</summary>

Both terms are discounted. The stock's [risk-neutral growth](#key) cancels the discount factor. The fixed strike $K$ has no offsetting growth.

$$e^{-rT}S_0\htmlClass{key}{e^{rT}}N(d_1)=\htmlClass{focus}{S_0N(d_1)}.$$

<details><summary>Hint</summary>What is $E^Q[S_T]$ before discounting?</details>

<!-- explanation -->
With continuous compounding at annual rate $r$ over $T$ years, $E^Q[S_T]=S_0e^{rT}$. Multiplying by $N(d_1)$ gives the expected stock received at expiry. Discounting multiplies that amount by $e^{-rT}$.
</details>
