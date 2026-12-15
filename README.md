# Lucky Gnome Raffle

A tavern raffle realm on Gno.land, built for the Gnome Tavern hackathon.

**Live on Onyx testnet:**
- v2: https://onyx.testnets.gno.land/r/g17l9srpekuwd9qr9lju75wdl53at59320gxen7r/raffle2
- v1: https://onyx.testnets.gno.land/r/g17l9srpekuwd9qr9lju75wdl53at59320gxen7r/raffle

## How it works

- One ticket costs exactly 1 GNOT (`-send 1000000ugnot`), max 3 tickets per address per round (v2; v1 was 1 per address).
- 10 tickets fill a round. The moment the round fills, the draw seed is locked: v2 mixes the fill-time block height with an FNV-1a hash of the full ticket list, so the result depends on who entered and in what order.
- Anyone can then call `Draw`; the winner takes the whole 10 GNOT pot.
- Before a round fills, `Refund` returns one ticket, so funds are never stuck.
- v2 keeps a persistent leaderboard (wins and pot won per address) and lifetime stats, all rendered on the gnoweb page with per-holder odds.

Randomness honesty: height + ticket-list hash is deterministic and a block producer could in principle influence height. It is a fair tavern game, not a casino-grade VRF.

## Verified on testnet

- v2 deployed 15 Dec 2026, tx `FZ/yiseceUWzuyLfTzYIOu79eP4c0Xg5RUK+OdG4rs0=`.
- Full round played end to end: 10 tickets from 8 addresses (one address holding 3), Draw tx `b3SBsHUrUimS/BQHoikJnSgkrgfnSTzqImn50hv0tRc=` paid exactly 10 GNOT to the winner, seed recorded on-chain.
- v1 round 0 and refund flow verified 9 Dec 2026.
- Unit tests: `gno test .` in `raffle2/` passes 4/4 (seed dependence, winner index range, ticket counting, render odds).

## Play

```bash
gnokey maketx call \
  -pkgpath gno.land/r/g17l9srpekuwd9qr9lju75wdl53at59320gxen7r/raffle2 \
  -func BuyTicket -send 1000000ugnot \
  -gas-fee 10000ugnot -gas-wanted 5000000 \
  -chainid onyx-1 -remote https://rpc.onyx.testnets.gno.land \
  <your-key>
```

Demo video: https://youtu.be/kVUmPMgqQVA
