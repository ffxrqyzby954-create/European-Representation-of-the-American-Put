# European representation of the American put depends on the interest-to-variance ratio

**Zhouding Liu** · Preliminary research draft · Version 2.0 · December 30, 2026

[Paper (PDF)](European_Representation_of_the_American_Put.pdf) · [LaTeX source](European_Representation_of_the_American_Put.tex) · [Interval arithmetic supplement (ZIP)](American_Put_Interval_Certificate.zip)

Can one European payoff dominate immediate exercise at every date and agree with the American put price wherever waiting is optimal? The paper studies this question in the Black–Scholes model without dividends. Write $k=2r/\sigma^2$.

## Results

- **Theorem 1.1.** For all sufficiently small positive $k$, representation fails on every positive horizon, even for nonnegative measure payoffs. There is a strict price gap at every continuation point.
- **Theorem 6.1.** For any $k>0$, complete monotonicity of a family of transforms of the exercise boundary characterizes representation by a measure.
- **Theorems 8.1 and 10.1.** At $k=1$ and throughout an open interval containing it, each model admits a continuous payoff that represents the put at every maturity. At $k=1$ the payoff is asymptotic to $K^2/(4S)$ as the stock price $S$ tends to zero, for strike $K$.

The paper leaves the interval endpoints and the case $k=0.75$ undetermined. Corollary 8.3 distinguishes representation on the continuation set from a lower-envelope identity on the entire state space.

## Original question

[Jourdain and Martini (2002)](https://doi.org/10.1214/aoap/1015961161) excluded a restricted family of candidates. [Lenga (2017), Definition 2.8 and Section 3.2](https://d-nb.info/1135607788/34) gives the definition and records the general nonrepresentability conjecture addressed here. See also [Christensen, Kallsen and Lenga (2022)](https://doi.org/10.1214/21-AAP1698).

## Reproducing the interval calculations

Extract the supplement and open its directory. With Python 3.12 in a virtual environment, run

```sh
python -m pip install -r requirements.txt
python verify.py
```

The default run checks the stored quadrature tables and recomputes 39 sample points. To regenerate all 10,203 nodes, run `python verify.py --rebuild`. The scripts check the finite estimates at $k=1$. Sections 8–10 and Appendices A–B give the analytical arguments and error bounds.
