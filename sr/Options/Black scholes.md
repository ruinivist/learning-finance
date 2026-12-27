# Black–Scholes

<!-- sr:bs-gbm-log-return -->
Under geometric Brownian motion (GBM) with [constant annualized drift $\mu$ and volatility $\sigma$](#scope) over $T$ years, the [log return](#focus) satisfies

$$\ln(S_T/S_0)\overset{d}{=}⟦(\mu-\tfrac12\sigma^2)T⟧+⟦\sigma\sqrt{T}Z⟧,\quad Z\sim N(0,1).$$

<details>
<summary>Explanation</summary>

Here $\sigma$ is log-return volatility, [not simple-return volatility](#warn). The deterministic terms scale with $T$, while the random shock has standard deviation $\sigma\sqrt{T}$.

</details>

<!-- sr:bs-ito-correction -->
<details>
<summary>Under GBM with [$\sigma>0$](#scope), why is the [expected log return](#focus) over $T$ years smaller than $\mu T$?</summary>

The logarithm is concave, so random moves drag down average log growth by the [Itô correction](#key):

$$\htmlClass{focus}{E[\ln(S_T/S_0)]}=\mu T\htmlClass{key}{-\tfrac12\sigma^2T}.$$

<details>
<summary>Explanation</summary>

A $+10\%$ gain followed by a $-10\%$ loss turns $100$ into $99$. Log returns add, and $|\ln 0.90|>|\ln 1.10|$, so volatility reduces expected log growth.

</details>
</details>

<!-- sr:bs-volatility-horizon -->
<details>
<summary>Under GBM with [annualized volatility $\sigma=20\%$](#scope), what is the [standard deviation](#focus) of a [3-month](#scope) log return?</summary>

$$\sigma\sqrt{T}=0.20\sqrt{3/12}=\htmlClass{focus}{10\%}.$$

<details><summary>Hint</summary>Variance scales linearly with $T$, [not standard deviation](#warn).</details>
</details>

## Core pricing formulas

<!-- sr:bs-call-assumptions -->
The basic Black–Scholes European call formula [$(q=0)$](#scope) relies on [five core assumptions](#scope):

- Exercise style: ⟦European only⟧ (at expiry).
- Dividends: ⟦none ($q=0$)⟧.
- Stock dynamics: ⟦GBM with constant $\sigma>0$⟧.
- Interest rate: constant continuously compounded ⟦risk-free rate $r$⟧.
- Market frictions: ⟦continuous, frictionless trading⟧.

<!-- sr:bs-call-price -->
Under Black–Scholes [$(q=0)$](#scope), with $T$ in years and continuously compounded annual rate $r$, the [European call price](#focus) is

$$C_0=⟦S_0N(d_1)⟧-⟦Ke^{-rT}N(d_2)⟧.$$

<details>
<summary>Explanation</summary>

Both terms are [present values](#key): $S_0N(d_1)$ is the discounted expected stock received and $Ke^{-rT}N(d_2)$ is the discounted expected strike paid under the risk-neutral measure $Q$. $N$ is the standard normal CDF.

</details>

<!-- sr:bs-put-price -->
Under Black–Scholes [$(q=0)$](#scope), with $T$ in years and continuously compounded annual rate $r$, the [European put price](#focus) is

$$P_0=⟦Ke^{-rT}N(-d_2)⟧-⟦S_0N(-d_1)⟧.$$

<details>
<summary>Explanation</summary>

From put–call parity ($P_0=C_0+Ke^{-rT}-S_0$) and standard normal symmetry $1-N(x)=N(-x)$, the call's two terms flip sign and argument.

</details>

<!-- sr:bs-put-call-parity -->
For European options with the same strike $K$ and expiry $T$ in years, [put–call parity](#focus) with [continuous dividend yield $q$](#scope) and continuously compounded rate $r$ is

$$C_0-P_0=⟦S_0e^{-qT}⟧-⟦Ke^{-rT}⟧.$$

<details><summary>Hint</summary>Match the payoff of a long call plus short put to buying one share for $K$ at expiry.</details>

<details>
<summary>Explanation</summary>

This is a model-free [no-arbitrage identity](#key) and does [not require GBM](#warn) or constant volatility. Setting $q=0$ gives $C_0-P_0=S_0-Ke^{-rT}$.

</details>

<!-- sr:bs-dividend-yield-q -->
<details>
<summary>Adding a [continuous dividend yield $q$](#scope) to the Black–Scholes European call formula requires what [two substitutions](#scope) (with $r,q$ continuously compounded and $T$ in years)?</summary>

- Replace $S_0$ with [$S_0e^{-qT}$](#key) in the stock term.
- Replace $r$ with [$r-q$](#key) inside $d_1$ and $d_2$.

The strike term [$Ke^{-rT}$ stays unchanged](#warn).

<details>
<summary>Explanation</summary>

Under $Q$, total return is $r$ and dividends pay $q$, so the stock price grows at $r-q$. Discounting $E^Q[S_T]=S_0e^{(r-q)T}$ at $r$ gives $S_0e^{-qT}$. Substituting $S_0\mapsto S_0e^{-qT}$ throughout the $(q=0)$ formula yields the same result because $\ln(S_0e^{-qT}/K)=\ln(S_0/K)-qT$.

</details>
</details>

## $d_1$ and $d_2$ intuition

<!-- sr:bs-d2-standardized-distance -->
<details>
<summary>Under Black–Scholes [$(q=0)$](#scope), write [$d_2$](#focus) in terms of $S_0,K,r,\sigma,T$ and interpret it as a [standardized distance](#key).</summary>

$$\htmlClass{focus}{d_2}=\frac{\ln(S_0/K)+(r-\tfrac12\sigma^2)T}{\sigma\sqrt{T}}=\frac{E^Q[\ln S_T]-\ln K}{\operatorname{SD}^Q(\ln S_T)}.$$

It is the number of standard deviations $\ln K$ lies below $E^Q[\ln S_T]$ under $Q$.

<details><summary>Hint</summary>Under $Q$, $\ln S_T=\ln S_0+(r-\tfrac12\sigma^2)T+\sigma\sqrt{T}Z$ with $Z\sim N(0,1)$.</details>
</details>

<!-- sr:bs-risk-neutral-drift -->
Under GBM [$(q=0)$](#scope), moving to the risk-neutral measure $Q$ replaces the [stock drift](#focus) $\mu$ with ⟦$r$⟧ (continuously compounded, annual). Over $T$ years with annualized $\sigma$,

$$E^Q[\ln(S_T/S_0)]=⟦(r-\tfrac12\sigma^2)T⟧.$$

<!-- sr:bs-exercise-probability -->
<details>
<summary>Under Black–Scholes, what is $P^Q(S_T>K)$ for a European call, and why is it [$N(d_2)$](#focus) rather than [$N(-d_2)$](#warn)?</summary>

Exercise requires $S_T>K$, i.e. $Z>-d_2$, an [upper tail](#key). By standard normal symmetry,

$$P^Q(S_T>K)=P^Q(Z>-d_2)=P^Q(Z<d_2)=\htmlClass{focus}{N(d_2)}.$$

<details>
<summary>Explanation</summary>

This is the [risk-neutral](#scope) exercise probability, [not the real-world probability](#warn) $P(S_T>K)$, which replaces $r$ with physical drift $\mu$.

</details>
</details>

<!-- sr:bs-nd1-vs-nd2 -->
<details>
<summary>In the Black–Scholes European call formula [$(q=0)$](#scope), how do [$N(d_1)$ and $N(d_2)$](#focus) differ in meaning?</summary>

- [$N(d_2)$](#focus) is the [risk-neutral probability](#key) of exercise, $P^Q(S_T>K)$.
- [$N(d_1)$](#focus) is the [stock-price-weighted](#key) exercise probability under $Q$ (weighted by $S_T/E^Q[S_T]$), and also equals call delta.

<details>
<summary>Explanation</summary>

For $K=100$, terminal prices $S_T=110$ and $S_T=150$ both contribute $1$ to $\mathbf1_{\{S_T>K\}}$ in $N(d_2)$, but $150$ gets more weight than $110$ in $N(d_1)$. Thus $N(d_1)>N(d_2)$ whenever $\sigma\sqrt{T}>0$.

</details>
</details>

<!-- sr:bs-conditional-stock-price -->
<details>
<summary>Under Black–Scholes, express [$E^Q[S_T\mid S_T>K]$](#focus) as a multiple of $E^Q[S_T]$.</summary>

$$\htmlClass{focus}{E^Q[S_T\mid S_T>K]}=E^Q[S_T]\,\htmlClass{key}{\frac{N(d_1)}{N(d_2)}}.$$

<details><summary>Hint</summary>Divide $E^Q[S_T\mathbf1_{\{S_T>K\}}]$ by $P^Q(S_T>K)$.</details>

<details>
<summary>Explanation</summary>

The ratio exceeds $1$ because conditioning on $S_T>K$ keeps only the upper tail. For $q=0$, $E^Q[S_T]=S_0e^{rT}$; for dividend yield $q$, $E^Q[S_T]=S_0e^{(r-q)T}$.

</details>
</details>

<!-- sr:bs-d1-volatility-sign -->
<details>
<summary>Why does the [volatility term](#focus) in Black–Scholes flip from $-\tfrac12\sigma^2T$ in $d_2$ to $+\tfrac12\sigma^2T$ in $d_1$?</summary>

[Stock-price weighting](#key) multiplies the standard normal density by $S_T/E^Q[S_T]=e^{\sigma\sqrt{T}Z-\tfrac12\sigma^2T}$, shifting the mean of $Z$ from $0$ to $\sigma\sqrt{T}$ while keeping variance $1$. The threshold stays $-d_2$, so

$$d_1=d_2+\sigma\sqrt{T}.$$

<details><summary>Hint</summary>Which factor in $S_T=S_0e^{(r-\tfrac12\sigma^2)T+\sigma\sqrt{T}Z}$ depends on the random shock $Z$?</details>

<details>
<summary>Explanation</summary>

Adding $\sigma\sqrt{T}$ over the common denominator $\sigma\sqrt{T}$ adds $+\sigma^2T$ to the numerator: $-\tfrac12\sigma^2T+\sigma^2T=+\tfrac12\sigma^2T$.

</details>
</details>

<!-- sr:bs-stock-discount-cancellation -->
<details>
<summary>In the Black–Scholes call price [$(q=0)$](#scope), why does $Ke^{-rT}N(d_2)$ show a discount factor while [$S_0N(d_1)$](#focus) does not?</summary>

Both terms are discounted. The stock's [risk-neutral growth](#key) cancels $e^{-rT}$, while the fixed strike $K$ does not grow:

$$e^{-rT}S_0\htmlClass{key}{e^{rT}}N(d_1)=\htmlClass{focus}{S_0N(d_1)}.$$

<details><summary>Hint</summary>What is $E^Q[S_T]$ before discounting?</details>
</details>

## Delta and sanity checks

<!-- sr:bs-call-put-delta -->
Under Black–Scholes with [continuous dividend yield $q$](#scope), continuously compounded rate $r$, and $T$ in years:

- European call delta: $\Delta_C=\partial C_0/\partial S_0=$ ⟦$e^{-qT}N(d_1)$⟧
- European put delta: $\Delta_P=\partial P_0/\partial S_0=$ ⟦$-e^{-qT}N(-d_1)$⟧

<details>
<summary>Explanation</summary>

At $q=0$, $\Delta_C=N(d_1)$ and $\Delta_P=-N(-d_1)=N(d_1)-1$. Differentiating $C_0$ leaves only $e^{-qT}N(d_1)$ because the $N'(d_1)$ and $N'(d_2)$ terms [cancel exactly](#key): $S_0e^{-qT}N'(d_1)=Ke^{-rT}N'(d_2)$ and $\partial d_1/\partial S_0=\partial d_2/\partial S_0$.

</details>

<!-- sr:bs-atm-call-delta -->
<details>
<summary>Under Black–Scholes [$(q=0,\,r\ge 0,\,\sigma,T>0)$](#scope), how does an [at-the-money call's delta](#focus) ($S_0=K$) compare to $0.5$?</summary>

It is [strictly greater than $0.5$](#key). Setting $S_0=K$ makes $\ln(S_0/K)=0$, so

$$d_1=\frac{(r+\tfrac12\sigma^2)T}{\sigma\sqrt{T}}>0\implies N(d_1)>0.5.$$

<details><summary>Hint</summary>Check the sign of $d_1$ at $S_0=K$.</details>

<details>
<summary>Explanation</summary>

Even at $r=0$, the $+\tfrac12\sigma^2T$ term gives $d_1=+\tfrac12\sigma\sqrt{T}>0$ (so $N(d_1)>0.5$), while $d_2=-\tfrac12\sigma\sqrt{T}<0$ (so $N(d_2)<0.5$). The lognormal distribution is right-skewed, putting the median below the mean.

</details>
</details>
