# Lucky Gnome Raffle

A tavern raffle on Gno.land — built for the **Gnome Tavern Hackathon** (Gno.land × DoraHacks, Nov–Dec 2026).

One ticket costs exactly **1 GNOT**. Ten tickets fill a round. Anyone can then call `Draw`, and the winner takes the whole **10 GNOT pot**. No backend, no server: the realm is the app, and the static web UI reads live state straight from the testnet RPC.

## Live deployment (Onyx testnet)

- Realm: [`gno.land/r/g17l9srpekuwd9qr9lju75wdl53at59320gxen7r/raffle`](https://latest.testnets.gno.land/r/g17l9srpekuwd9qr9lju75wdl53at59320gxen7r/raffle)
- Deploy TX: `QzP9lYgTIGZZnnjoVtdM5tmYs03Xm00QErKtWJgBOe8=` (height 1730463)
- Web UI: [`web/index.html`](web/index.html) — static page, fetches live state via the testnet RPC (`abci_query`, CORS open). Open it from any static host or locally with `python3 -m http.server`.
- Demo video: [`video/demo.mp4`](video/demo.mp4) (56 s, no audio)

## How it works

| Function | What it does |
|---|---|
| `BuyTicket` | Buys one ticket for exactly 1 GNOT (`-send 1000000ugnot`). Max one ticket per address per round. When the 10th ticket lands, the block height of that moment is locked in as the draw seed. |
| `Draw` | Callable by anyone once the round is full. Winner = `tickets[seed % 10]`; the whole 10 GNOT pot is paid to the winner. Round increments. |
| `Refund` | Before a round fills, a ticket holder gets their 1 GNOT back and the ticket is removed — funds are never stuck in an unfilled round. |
| `Render` | Markdown status page: round, tickets sold, pot, ticket holders, past winners. |

Read-only getters for the UI: `GetRound`, `TicketsSold`, `PotSize`, `IsFull`, `GetDrawSeed`, `TicketHolder(i)`, `TotalSold`, `WinnersCount`, `WinnerAt(i)`.

## Verified live on testnet (9 Dec 2026)

Full round played end-to-end with 10 different buyers:

- 10 × `BuyTicket` — all OK (TX hashes in [`video/demo.mp4`](video/demo.mp4) and below)
- `Draw` TX `H6B0FU1FP3h4hvY7v6vgQ4VBFO8/wZnRCE63NdTKP30=` → winner Round 0: `g1a043wyxp8gj82apngv35fqh409q22hqweh40p6` won **10 GNOT**
- Winner balance after Draw: **10,983,900 ugnot** (2 GNOT funded − 1 ticket − gas + 10 GNOT pot — exact)
- `Refund` on Round 1: buy 1 GNOT → refund → **+1,000,000 ugnot back**, tickets back to 0/10

## Try it (testnet)

```bash
# 1. Get test GNOT: https://faucet.gno.land/ (Onyx Faucet, 100 GNOT)
# 2. Buy a ticket
gnokey maketx call \
  -pkgpath "gno.land/r/g17l9srpekuwd9qr9lju75wdl53at59320gxen7r/raffle" \
  -func BuyTicket -send 1000000ugnot \
  -gas-fee 5000ugnot -gas-wanted 5000000 \
  -chainid onyx-1 -remote https://rpc.latest.testnets.gno.land:443

# 3. When the round is full (10/10), draw
gnokey maketx call \
  -pkgpath "gno.land/r/g17l9srpekuwd9qr9lju75wdl53at59320gxen7r/raffle" \
  -func Draw \
  -gas-fee 5000ugnot -gas-wanted 5000000 \
  -chainid onyx-1 -remote https://rpc.latest.testnets.gno.land:443

# 4. Changed your mind before the round fills? Refund (same flags, -func Refund)
```

## Tests

```bash
export GNOROOT=<path to gno repo v1.8.1>
gno test .
# ok — 3 unit tests (winner math, ticket lookup, Render) + 2 filetests
# (buy + refund flow; full 10-ticket round + draw payout), 0 errors
```

Note: `gno test ./...` also tries to fetch the realm from the **mainnet** RPC into the module cache for the filetest import; that step fails because this realm lives on the Onyx **testnet**, not mainnet. It is a tooling artifact, not a code failure — the local package run (`gno test .`) is green, and the money flows above were verified with real transactions on testnet.

## Randomness — honest note

The draw seed is the block height when the round filled. It is deterministic and locked in *before* anyone calls `Draw`, so the drawer cannot pick a favourable moment — but a block producer could in principle influence the height. Good enough for a testnet tavern game; a mainnet version would use a VRF or commit-reveal scheme.

## Security notes

- Payment checks follow the Gno guide (`effective-gno.md`, "Verifying inbound Coin payments"): `BuyTicket`/`Refund` require `cur.Previous().IsUserCall()` (pure EOA, not `IsUser()` which also accepts `maketx run` ephemeral realms) **plus** an exact `OriginSend` amount check. The two checks are a pair — either alone can be bypassed.
- Payouts read one balance with `banker.GetCoin(addr, "ugnot")`, never `GetCoins` (see `AGENTS.md` in the Gno repo — `GetCoins` cost can be inflated by a third party sending a new denom).
- `Render` never echoes user input; ticket holders are on-chain addresses only.

## Why a raffle?

The testnet already has a quest board, a bounty board with escrow, a split-bill escrow, an arisan savings circle, a vesting stream, and a fishing game. A raffle is the one tavern game nobody built yet: one rule, real money moving on-chain, and a full round is verifiable in a single demo.

## Files

| Path | What it is |
|---|---|
| `raffle.gno` | The realm |
| `raffle_test.gno` | Unit tests |
| `filetests/z_0_filetest.gno` | Buy + refund flow |
| `filetests/z_1_filetest.gno` | Full round + draw payout |
| `web/index.html` | Static web UI (live RPC reads) |
| `video/demo.mp4` | Demo video (56 s, silent) |
| `video/slide-*.html` | Video slide sources |

## Disclosure

Built with AI assistance (Muse, an AI agent) under the direction of the submitter; every line was reviewed and tested before submission. The code, tests, and deployment are original work for this hackathon. Payment and banker patterns follow the public Gno examples (`disperse`, `atomicswap`) and the Gno security guide, cited in the code comments.
