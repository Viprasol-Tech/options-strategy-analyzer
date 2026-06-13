# Example: 45-DTE Bull-Put Credit Spread on a $100 Stock

> **Illustrative only — strikes, prices, IV, and the underlying are made up
> for the example. Not a recommendation. Not investment advice.**

## User input

> "Stock XYZ at $100. I'm modestly bullish over the next ~6 weeks — there's
> support around $95. I want to sell the 95 put / buy the 90 put,
> 45 DTE, for a $1.20 net credit. IV rank is 62. The short 95 put has
> Δ ≈ −0.25. Account = $25,000. Is this a good trade?"

---

## Verdict — ✅ Recommended

The structure fits the view (modestly bullish, want short premium), the IV
regime supports selling premium (IVR 62 > 50), the position is sized inside
policy (≈ 1.5% account max loss), and the management plan is standard
short-premium. The one honest caveat: a 0.32:1 R:R means a single loss
takes back ~3 wins, so stick to the 25–50% profit target and the 21-DTE
management rule.

---

## Strategy summary

- **Structure:** Bull-put credit spread (defined risk).
- **Legs:**
  - Short 1× XYZ 95 put (45 DTE)
  - Long 1× XYZ 90 put (45 DTE)
- **Net credit:** $1.20 per share = **$120 per contract**.
- **DTE:** 45.
- **Risk type:** Defined risk.

---

## Math table

Using the bull-put credit spread formulas with `K_short = 95`,
`K_long = 90`, `C = 1.20`, `W = K_short − K_long = 5`:

| Metric | Formula | Value |
|---|---|---|
| Width | `W = K_short − K_long = 95 − 90` | **$5.00** |
| Max profit | `C × 100` | **$120** (if XYZ ≥ $95 at expiry) |
| Max loss | `(W − C) × 100 = (5 − 1.20) × 100` | **$380** (if XYZ ≤ $90 at expiry) |
| Break-even | `K_short − C = 95 − 1.20` | **$93.80** |
| R:R | `$120 / $380` | **≈ 0.32 : 1** |

XYZ has to stay above **$93.80** at expiry for the trade to break even.
A pure max-profit outcome requires XYZ ≥ $95 at expiry; full max loss
requires XYZ ≤ $90 at expiry.

---

## Greeks table (rough — typical values for this structure)

| Greek | Position sign | Why |
|---|---|---|
| Δ | **Positive** (long Δ — bullish) | Short put dominates the net delta; consistent with the bullish view. |
| Γ | **Negative** | Net short premium near the strike. |
| Θ | **Positive** (≈ **+$2 to +$3 / day** at entry) | Net short premium — theta pays you each calendar day. |
| ν | **Negative** (≈ **−$3 to −$5 per +1 IV point**) | Short vol — a vol expansion hurts. |

Net Greeks are short-gamma, short-vega, long-theta, long-delta — exactly the
fingerprint you want for "bullish + want to sell premium."

---

## IV context

- **IV rank 62** → above the 50 threshold for selling premium. **Favorable
  regime** for short premium: credits are richer, vol tends to mean-revert
  lower, and a compression in IV after entry directly pays the position
  via the short-vega exposure.
- **Skew:** equity put skew is normal; the 95 put's IV is likely higher
  than a same-delta 105 call's IV, which is *why* the put-side credit is
  collectible at this delta.
- **Term structure:** assumed contango. No event-window concern stated.

---

## Probability of profit

Two estimates — report both and note any divergence.

**Delta-based (the short option's delta as a probability proxy):**

```
PoP ≈ 1 − |Δ_short| = 1 − 0.25 = 0.75    →   ≈ 75%
```

**Premium-implied (credit-to-width):**

```
PoP ≈ C / W = 1.20 / 5.00 = 0.24    →   that's the probability of MAX LOSS, not PoP.
PoP ≈ 1 − (max_loss / width) = 1 − 3.80 / 5.00 = 0.24    →   also not PoP — same number reframed.
```

The `credit / width = 0.24` figure is the **premium-implied probability of
finishing at max loss** (full assignment past the long strike). The
**PoP at break-even** (XYZ ≥ $93.80 at expiry) is a different number — for a
credit spread it falls between `C / W` and `1 − |Δ_short|`. The cleanest
honest answer:

- **Probability of any profit at expiry (XYZ ≥ $93.80):** ≈ **70–75%**
  (delta-based).
- **Probability of MAX profit (XYZ ≥ $95 at expiry):** ≈ **75%**
  (`1 − |Δ_short|`).
- **Probability of MAX loss (XYZ ≤ $90 at expiry):** ≈ **24%**
  (`(W − C) / W`... rough, premium-implied).

> **PoP is the premium-implied probability, not edge.** If IV is fairly
> priced for this name, EV ≈ 0 before fees and slippage. A 75% PoP with a
> 0.32:1 R:R means a single loss takes back about 3 winners — closing
> short-premium trades early at 25–50% of max profit is what turns this
> structure into a positive-expectancy operation, *not* the high PoP on
> its own.

---

## Risk-management plan

- **Position size:**
  `max_loss × contracts / account_size = $380 × 1 / $25,000 = 1.52%`.
  ✅ **Within the 1–2% target.** Do **not** scale to 2 contracts (would be
  3.04% — outside policy).
- **Profit target:** **Close at 50% of max credit** — buy back the spread
  at a $0.60 debit ($60 profit per contract). For a more aggressive book,
  25% (close at a $0.90 debit, $30 profit) raises annualized return on
  capital.
- **Time-stop:** **Manage at 21 DTE.** Inside 21 DTE, gamma risk
  dominates remaining theta. If the spread is still on near max profit,
  close. If XYZ has moved against you toward $95, roll the spread to
  the next cycle (collect more credit, push the break-even further out)
  or close for a defined loss.
- **Hard stop:** consider closing at 2× credit collected ($2.40 debit,
  ~$120 loss) — caps the realized loss at the credit received and
  prevents holding the spread to max loss into expiry.
- **Assignment / dividend risk:** the long put (90 strike) is deep OTM —
  no early exercise risk on it. If XYZ drops sharply and the short 95 put
  goes deep ITM near expiry, watch for early assignment into an ex-div
  date (less common on puts; mainly a call-side concern, but be aware
  for puts when the put is deep ITM and time value is near zero).
- **Liquidity:** verify in the broker — bid-ask < 10% of the $1.20 mid
  (so spread tighter than $0.12) and reasonable open interest at both
  strikes. If illiquid, drop to a more-liquid underlying or a wider
  strike.
- **Margin:** defined risk; margin requirement = max loss = $380 per
  contract.

---

## Red flags found

- **None.** IV regime is favorable (IVR > 50), the structure fits the
  view (bullish + short premium), sizing is inside policy, defined risk,
  break-even has room.
- The single honest caveat is the **R:R asymmetry** — 0.32:1 means one
  full loss ≈ three full wins. This is structural for credit spreads
  and is precisely why the 25–50% profit-target and 21-DTE management
  rules exist. Following them is mandatory, not optional.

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
