# How this radar works

## The question

Which pre-token protocol is worth farming next — and what do I do about it?

## The data

One frozen snapshot: DefiLlama's protocol index, fetched 2026-11-14
(`snapshot.json`, 758 protocols at or above $5M of TVL). The snapshot carries
no ranking, no implied value, no farm plan and no airdrop flag. Deriving them
is this entry's work. The snapshot is frozen, so nothing here is a live price.

## The model (radar-2)

```
implied = round( tvl_usd x 0.25
               x (1 + 0.5 x sign(growth) x sqrt(|clamp(change_7d, -60, 120)| / 100))
               x (0.6 + min(age_days, 1095) / 1095 x 0.4)
               x breadth )
breadth = 1.08 on 3+ chains, 1.04 on 2 chains, 1.00 on 1 chain
age     = days since the protocol was first listed; unknown age uses 365 days
```

- **Growth is dampened.** A one-week TVL move is noisy, so the multiplier
  takes the square root of the move: a +120% week lifts the value by about
  half, not three-fifths.
- **Maturity is time with no token.** Older with no token scores higher,
  up to three years.
- **Breadth is reach.** A protocol live on more chains has more users to
  reward.
- **No name is special-cased.** One function scores every row, and the
  dashboard shows the three multipliers behind each row's number. The page
  recomputes each row and checks it against `board.json`.

## What is ranked, and what is set aside

The board ranks **198 launch candidates**: pre-token protocols that are a
launch in their own right. It covers all 40 watchlist slugs, then every other
launch candidate below the $50M floor.

**Set aside, not hidden:** 144 pre-token protocols are listed in their own
view with the reason each was left out — bridges move another chain's asset,
liquid staking and restaking wrap a token that already trades, versioned
pools belong to another protocol, and exchange products belong to the
exchange. WBTC is Bitcoin on another chain; it will never launch a token of
its own. A further 24 protocols already trade and are shown with their market
caps, which are facts, not models.

## Farm plans

Each row carries six steps derived from its own record (category, chains,
TVL, age): a fresh wallet, the category's one action with a capital sized to
the protocol's TVL, one qualifying action a week, a hold of 30–60 days, a
warning to claim only from the protocol's own link, and a farm log. Every
step states its cost and its time.

## Limits, stated plainly

- The snapshot says nothing about points programs, yields, teams or
  tokenomics. A high implied value means the protocol is big, growing and old
  enough to launch — not that it will.
- Seven-day growth is a noisy signal; the dampening keeps one good week from
  deciding a rank.
- 7 of the 198 ranked rows have no listing date and 2 have no 7-day change;
  each row's confidence badge names what is missing.
- The board is a ranking aid, not a valuation. Nothing here is financial
  advice.
