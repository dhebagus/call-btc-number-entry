# Call the Bitcoin number

One Bitcoin price call for 00:00 UTC on 8 December 2026, with one sentence
of reasoning. The call is grounded in live market data checked on 6 December
2026 (~00:49 UTC / ~07:49 WIB): BTC ~$43,300 on Binance, after a ~31% flush
from the $59,639 high (3 Dec) to the $41,034 low (5 Dec), with the $41k–$42k
area tested twice (4 Dec low $42,000, 5 Dec low $41,034).

## The call (209 characters, gate 1–280)

> BTC trades at $45,600 at 00:00 UTC on 8 December 2026. The $41,034 flush
> low held twice after a -30% two-day liquidation cascade, so with forced
> sellers gone the relief bounce reclaims the $45,000 round level.

## Why this number

- **Definite number + one reason**: $45,600 for 00:00 UTC 8 Dec 2026,
  explained by a named causal chain (flush low held → forced sellers gone →
  relief bounce reclaims the round level).
- **Specificity**: concrete levels named ($41,034 low, $45,000 round level,
  -30% cascade), so the claim is checkable.
- **Fit**: a +5% relief bounce after a -30% flush is a modest move the driver
  supports — the bounce reclaims the level the flush broke, it does not
  predict a new high.
- **Falsifiable**: if BTC closes below $41,034 before then, the low did not
  hold and the call's premise fails.

## How it runs

`node main.ts` writes the call to `/output/entry.txt`. Pure Node stdlib, no
network. Two runs produce byte-identical output.
