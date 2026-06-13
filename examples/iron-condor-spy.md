# Example: 30-DTE Iron Condor on SPY

> **Illustrative only — strikes, prices, and IV are made up for the example.
> Not a recommendation. Not investment advice.**

## User input

> "I want to put on a 30-DTE iron condor on SPY. Spot is $500. Strikes:
> 470 / 475 short put wing, 525 / 530 short call wing — so short the 475 put,
> long the 470 put, short the 525 call, long the 530 call. Net credit
> $1.40. IV rank is 35. Account = $50,000. No earnings or macro event in
> the window. Is this a good trade?"

---

## Verdict — 🟡 Acceptable with caveats

A textbook neutral structure with defined risk and a reasonable PoP, but
**IV rank 35 is below the > 50 threshold** for selling premium — the credit
isn't as rich as it should be for the downside. If you have a strong
range-bound view through expiry, take it small; otherwise wait for a better
vol regime.

---

## Strategy summary

- **Structure:** Iron condor (defined risk, equal wings).
- **Legs:**
  - Long 1× SPY 470 put (30 DTE)
  - Short 1× SPY 475 put (30 DTE)
  - Short 1× SPY 525 call (30 DTE)
  - Long 1× SPY 530 call (30 DTE)
- **Net credit:** $1.40 per share = **$140 per contract**.
- **DTE:** 30.
- **Risk type:** Defined risk.

---

## Math table

Using the equal-wing iron condor formulas with `C = 1.40`, wing width
`W = 5` (`475 − 470 = 530 − 525 = 5`):

| Metric | Formula | Value |
|---|---|---|
| Wing width | `W = K_sp − K_lp = K_lc − K_sc` | **$5.00** |
| Max profit | `C × 100` | **$140** (S between $475 and $525 at expiry) |
| Max loss | `(W − C) × 100 = (5 − 1.40) × 100` | **$360** (S ≤ $470 or S ≥ $530) |
| Lower break-even | `K_sp − C = 475 − 1.40` | **$473.60** |
| Upper break-even | `K_sc + C = 525 + 1.40` | **$526.40** |
| R:R | `$140 / $360` | **≈ 0.39 : 1** |

---

## Greeks table (rough — typical values for this structure)

| Greek | Position sign | Why |
|---|---|---|
| Δ | ≈ 0 | Balanced equal-delta strangles centered on spot. |
| Γ | **Negative** | Short the at-money body; convexity is against you. |
| Θ | **Positive** (≈ **+$3 to +$5 / day** at entry, all else equal) | Net short premium — calendar decay pays you. |
| ν | **Negative** (≈ **−$5 to −$10 per +1 IV point**) | Short vol — an IV expansion hurts. |

Net Greeks are short-gamma, short-vega, long-theta — the classic
short-premium fingerprint. You are paid to decay; you pay if SPY moves
sharply or IV rises.

---

## IV context

- **IV rank 35** → between the "no edge from vol" 20–50 range. The credit
  is fine but **not rich**; mean reversion of IV down is less compelling
  than at IVR > 50.
- **Skew:** SPY has persistent put skew; the put-side credit is naturally
  richer than the call-side credit at equal deltas. This trade is
  symmetric in *width* but the put side carries more of the credit and
  more of the risk.
- **Term structure:** assumed contango (back > front), normal. No event
  in window.

---

## Probability of profit

Two estimates (use both; they should agree to within a few points):

```
PoP ≈ 1 − (max_loss / width) = 1 − 3.60 / 5.00 = 1 − 0.72 = 0.28
```

That `0.28` is the *premium-implied probability that the spread loses its
max* — **not** the PoP. For the iron condor, PoP that the underlying stays
between the short strikes by expiry is:

```
PoP ≈ 1 − (|Δ_short_put| + |Δ_short_call|)
    ≈ 1 − (0.18 + 0.17)  (typical values for these strikes)
    ≈ 0.65   →   roughly 65–70%
```

So **PoP ≈ 65–70%**.

> **PoP is the premium-implied probability, not edge.** If IV is fair,
> EV ≈ 0 before fees. A 65–70% PoP with a 0.39:1 R:R means the math is
> close to break-even by design — your edge has to come from being more
> right about *range* than the option market implies, or from a vol
> regime that compresses *after* you enter.

---

## Risk-management plan

- **Position size:**
  `max_loss × contracts / account_size = $360 × 1 / $50,000 = 0.72%`.
  ✅ Within the 1–2% target. Up to 2 contracts (≈ 1.4%) would still be
  inside policy, but 1 is conservative given the borderline IV regime.
- **Profit target:** **Close at 25–50% of max credit** — i.e. at a debit
  of $0.70 to $1.05 ($35–$70 profit per contract).
- **Time-stop:** **Manage at 21 DTE.** Inside 21 DTE, gamma risk
  dominates remaining theta. Close, roll to next monthly, or take the
  untested side off.
- **Defend the tested side, not the winning side.** If SPY drifts toward
  $475, roll the *put* spread (down and out, or to the next cycle); do
  not roll the call side closer.
- **Assignment / dividend risk:** SPY pays quarterly dividends; if a
  short call goes ITM into ex-div with extrinsic < dividend, expect early
  exercise. Check the ex-date against expiry.
- **Liquidity:** SPY weekly/monthly options are among the most liquid in
  the world — assume bid-ask < 5% of mid and OI in the tens of
  thousands. ✅
- **Margin:** defined risk; margin requirement = max loss = $360 per
  contract.

---

## Red flags found

- **IV rank 35** — below the > 50 threshold for short premium. You are
  taking $1.40 credit for $3.60 of bounded downside in a regime where
  the credit isn't structurally rich. *Acceptable if you have a clear
  range-bound view; not the regime to scale this trade.*
- *No earnings or macro event flagged in the window* — good. If FOMC,
  CPI, or a payrolls print falls inside the 30 DTE, you would need an
  explicit plan for the vol expansion into and crush out of the event.
- *No other red flags*: defined risk, within sizing limits, liquid,
  symmetric wings.

---

## Disclaimer

> **Educational analysis — not investment advice, not a recommendation to
> trade, and not a guarantee of any outcome.** Options can lose **100% of
> premium** paid, and undefined-risk positions can lose **more than the
> cash deposited**. Past win rates do not predict future results, and the
> probability estimates above are the option chain's premium-implied
> probabilities, not measures of edge. This analysis reasons only over
> the inputs given; it cannot see live quotes, the live chain, or live
> IV. Verify every number in your broker before entering. Consult a
> qualified, licensed financial professional for personal investment
> decisions.
