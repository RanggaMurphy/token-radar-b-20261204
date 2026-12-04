// Token Radar's model, exclusions, farm plans and dashboard: the full write-up.
//
// Snapshot: the sealed DefiLlama protocol index, dated 14 November 2026, fetched
// 2026-11-14T01:18:33.201Z. 758 protocols, a watchlist floor of $50,000,000 of TVL,
// and a watchlist of 40 slugs. Ten fields per protocol: slug, name, category, chains,
// tvl_usd, change_7d, mcap_usd, listed_at, gecko_id, symbol.

## The board

178 rows. The 40 watchlist protocols, plus 138 pre-token protocols below the $50M
floor that pass the same exclusion rule the watchlist uses. Ranked by implied value,
strongest first, ranks 1 to 178, no ties in implied value.

## The model (radar-2)

```
implied = round( tvl_usd x 0.25
  x (1 + clamp(change_7d, -60, 120) / 100 x 0.5)
  x (0.6 + min(age_days, 1095) / 1095 x 0.4)
  x (0.9 + min(chains, 10) / 10 x 0.2) )
```

Four factors, all from the snapshot's own figures:

- TVL x 0.25 is the base. TVL is the economic weight: the more value a protocol
  holds, the larger a launch could be.
- Growth: the seven-day change, clamped to -60..120 per cent, weighted 0.5. A
  growing protocol is more likely to launch soon and to launch into demand. The
  clamp keeps one wild week from deciding the ranking: the snapshot's largest
  seven-day change is +4,448 per cent, which the clamp reads as +120.
- Maturity: 0.6 plus up to 0.4 for age, over 1,095 days (three years). Age is the
  time since the protocol was first listed, the best record of how long it has
  run with no token. A protocol with no listing date is assumed 365 days old.
- Breadth: 0.9 plus up to 0.2 for chain count, capped at 10 chains. A protocol
  live on many chains has more users and more surface for a token than one
  confined to a single chain.

No protocol name is ever special-cased. One function scores every row, and the
dashboard recomputes each row live from the same figures and checks the number
board.json carries.

The top of the board: Steakhouse Financial ($598M implied), Gauntlet ($356M), Veda
($342M), USDD ($206M), Upshift ($123M). All five are watchlist protocols; the
biggest TVL leads, and growth, age and breadth nudge the order.

## The exclusion rule

A protocol is ranked only when it records no token (no market cap, no CoinGecko
id, no symbol) and is not a wrapped, staked or bridged product of a token that
already trades. The rule is the watchlist's own, applied to every row:

- category in Bridge, Canonical Bridge, Liquid Staking, Liquid Restaking,
  Restaked BTC or CEX;
- name carrying the whole word wrapped, staked or staking;
- name beginning with an exchange name (Binance, Coinbase, Bybit, Kraken, Bitget,
  OKX, Bitfinex, Gemini);
- name ending in a version marker (V2, v2, 2.0).

That is why 92 pre-token protocols above the floor are not ranked. Sixty-three of
them would pass a loose pre-token test but are wrapped, staked or bridged products:
wrapped bitcoin ($7.9B TVL), Binance staked ETH ($7.4B), Coinbase Bridge ($7.2B),
Binance Bitcoin ($4.7B), USDT0 ($3.6B), Base Bridge ($2.7B), and the rest. The
other 29 are exchanges or versioned pools. Ranking any of them as a launch
candidate would mistake a product for a protocol. The snapshot carries no
parent-protocol field, so that part of the rule cannot be checked from the sealed
input; the dashboard says so in its methodology.

Below the floor, the same rule leaves out 48 protocols a looser rule would have
included (mostly Liquid Staking and Bridge), leaving 138 early rows.

## The farm plans

Each row carries eight steps, each with a cost and a time, derived from the
protocol's own record and never from a hand-written list of names:

1. A fresh wallet, seed phrase offline.
2. The main position: the category picks the action (supply for Lending, provide
   liquidity for Dexs and Yield, deposit into a vault for Risk Curators and
   Allocators, mint for RWA and Stablecoins, stake for Staking, margin for
   Perpetuals and Derivatives, and so on), the TVL sizes the capital ($250 for
   TVL at or above $1B, $150 at or above $100M, $100 at or above $10M, $50
   below), on the protocol's first named chain.
3. A second qualifying action, different from the first, so the wallet shows
   real use (a borrow against a supply, a swap through a pool, a vote, a second
   vault, and so on).
4. One qualifying action each week.
5. A hold of 60 days for protocols listed less than 180 days ago, 45 days for
   less than a year, 30 days otherwise.
6. A weekly check of the protocol's own points or rewards page.
7. Claiming only from the link the protocol itself publishes, never paying
   anyone to claim.
8. A farm log: wallet, dates, every transaction.

The whole plan costs the capital plus roughly $15 of gas across the steps, and
takes the hold window plus about an hour of active work. No step promises a
token: an airdrop is never guaranteed.

## The risk notes

Each protocol's detail view carries risk notes derived from its own figures: a
sharp TVL fall (more than 20 per cent in seven days), a fall of any size, extreme
growth (over 100 per cent in a week, likely one large inflow), a listing less
than 90 days ago, a missing listing date, a missing seven-day change, a single
chain, ten or more chains, and the classic pre-token profile (a year or older,
$100M or more of TVL, still no token). Every note ends with the same caution:
implied value is a model estimate, not a price and not a promise that a token
will launch.

## The dashboard

A static page with no network. Search by name, slug, category or chain; filter
by category, chain, seven-day growth (growing, declining, no data) and watchlist
only; sort by rank, name, TVL, seven-day growth, age, chain count or implied
value; switch between the pre-token board and the live-token set aside (the top
24 live-token protocols by market cap). Tick up to three rows to compare them
side by side on every figure the model uses plus the farm capital and hold. The
model sandbox takes five constants (TVL multiple, growth weight, maturity floor,
maturity range, breadth range) and re-ranks the board live, proving the ranking
is a function and not a hand-picked list. The methodology section states the
formula, the exclusions and the caveats in full. State lives in the URL hash,
so a board, a filter and a detail view each have a link.

## Caveats

The snapshot is dated 14 November 2026. A DefiLlama record of no token is a
record, not proof: a protocol could have a token the index does not carry, and a
protocol ranked here could launch, delay or never launch. Implied value is an
estimate built from TVL, growth, age and chain breadth; it is not a price, a
valuation or investment advice.
