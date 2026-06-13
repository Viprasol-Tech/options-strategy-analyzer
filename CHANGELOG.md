# Changelog

All notable changes to this project are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-06-13

### Added
- Initial release of the **options-strategy-analyzer** Agent Skill.
- `skill.md` methodology with a 9-step workflow: intake & scope, strategy
  selection (Direction × Volatility matrix), closed-form math, Greeks at
  entry, IV context, probability of profit & expected value, risk
  management & operational checks, red-flags scan, and a structured
  trade-memo output format with a verdict banner.
- **Closed-form math for 9 structures**: long call, long put, bull-put
  credit spread, bear-call credit spread, iron condor (equal-wing, with
  broken-wing condor caveat), iron butterfly, covered call, cash-secured
  put, and short strangle (undefined risk).
- **Direction × Volatility selection matrix** with defined-vs-undefined
  risk marked and one-line *best when* / *worst when* notes per
  structure.
- **Greeks at entry** — net position Δ, Γ, Θ (per day), ν (per 1 IV
  point), with the long-premium / short-premium trade-off (no positive Γ
  without negative Θ).
- **IV-rank / IV-percentile heuristics** — sell premium when IVR > 50,
  buy when < 30; vol skew and term-structure notes when relevant.
- **Probability-of-profit estimator with the PoP-vs-EV caveat** —
  `1 − |Δ_short|` for short premium, `1 − max_loss/width = credit/width`
  for credit spreads, and an iron-condor variant. Premium-implied
  probability ≠ edge; PoP ≠ EV.
- **Risk-management & operational checks** — position size as % of
  account (flag > 1–2%), 25–50% short-premium profit target, 21-DTE
  management rule for monthly cycles, assignment / ex-dividend /
  American-exercise risk, liquidity (bid-ask < 10% of mid; open
  interest), margin requirement for undefined-risk structures.
- **Red-flags scan** — selling premium in low IV, buying premium in high
  IV, naked short calls without thesis, earnings / FOMC crossing
  expiration without a vol plan, DTE mismatch, oversizing, illiquid
  options, high-PoP / poor-R:R mismatch.
- Verdict banners: ✅ Recommended / 🟡 Acceptable with caveats / 🟠
  Reconsider / ⛔ Avoid.
- Two worked example trade memos: a 30-DTE SPY iron condor ($1.40 credit,
  IVR 35) and a 45-DTE bull-put credit spread ($1.20 credit, IVR 62,
  $25k account).
- "Educational analysis, not investment advice" disclaimer in both
  `skill.md` and `README.md`.
- CI validator (`scripts/validate_skill.py`) and GitHub Actions workflow
  (`.github/workflows/validate.yml`).

[1.0.0]: https://github.com/Viprasol-Tech/options-strategy-analyzer/releases/tag/v1.0.0
