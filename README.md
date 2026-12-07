# The Emberlight Tavern

A small tavern at the edge of the chain — a fully on-chain guest house on
**Gno.land**. Travellers check in under a unique trail name, order from the
hearth menu, run up a tab in "coppers", pin notes to the board by the fire,
and raise toasts to fellow guests. There is no frontend server and no
backend: the realm *is* the tavern, and its `Render()` page is the door
everyone walks through.

Built for the **Gnome Tavern Hackathon** (Gno.land, DoraHacks).

## Live deployment

Status (2026-12-07): **deployed and live** on the Onyx testnet. The realm
renders at the link below, and the first guest has already checked in,
ordered, and pinned a note (smoke test, see deploy tx and call hashes).

- **Network:** Gno.land **Onyx testnet** (chain ID `onyx-1`)
- **Realm path:** `gno.land/r/g134hs9wl6ucmjf0m7xzpctrsq50th2w077tp26g/emberlight`
- **Browse it:** `https://onyx.testnets.gno.land/r/g134hs9wl6ucmjf0m7xzpctrsq50th2w077tp26g/emberlight`
- **Deployer:** `g134hs9wl6ucmjf0m7xzpctrsq50th2w077tp26g` (key name `emberlight-deployer`)
- **Deploy tx:** `Q5fRyHCusGRw1vWE6yeAeQO/jIsJ1e0y5+qubtryKis=` (block height 1692203)

## What you can do

| Action | Call | What happens |
| --- | --- | --- |
| Check in | `CheckIn("YourTrailName")` | Claim a unique trail name (1–24 chars). Re-checking in renames you and frees the old name. |
| Order | `Order("Honey Mead")` | Order anything on the menu; the price in coppers lands on your tab. Must be checked in. |
| Leave a note | `LeaveNote("...")` | Pin a note (≤280 chars) to the hearth board, signed with your trail name. |
| Raise a toast | `RaiseToast("SomeGuest")` | Raise a mug to another guest. The house forbids toasting yourself. |

Read-only views, rendered by the realm itself:

- `Render("")` — the full tavern page: menu with order counts, the guest
  ledger (toasts, orders, tabs), and the latest notes on the board.
- `Render("menu")`, `Render("guests")`, `Render("board")` — subpages
  (in gnoweb: append `:/menu`, `:/guests`, `:/board` to the realm URL).
- `GuestCount()`, `NoteCount()`, `TabOf(address)` — small query helpers.

## Design notes

- **Coppers are pure ledger.** Tabs are an in-realm accounting game; no
  tokens are escrowed or moved, so the realm needs no bank logic and can
  never lose anyone's funds.
- **Names are unique, addresses are forever.** The ledger is keyed by the
  caller's address, taken from the crossing context (`cur.Previous()`),
  while humans see trail names. Renames keep your toasts, tab and history.
  Visitor-supplied names and notes are markdown-sanitized before rendering.
- **Deterministic rendering.** Guests render in check-in order and the
  board shows the latest 10 notes, so the page is stable for every reader.

## Run it locally

Requires the Gno toolchain (`gno`, `gnokey`, `gnodev`) — see
[docs.gno.land](https://docs.gno.land/builders/install/).

```sh
gno fmt ./...
gno lint ./...
gno test ./... -v   # unit tests: check-in, ordering, notes, toasts, render
gnodev .            # local chain + gnoweb at http://localhost:8888
```

## Deploy to the Onyx testnet

```sh
# 1. Create a key and fund it at https://faucet.gno.land (Onyx faucet)
gnokey add tavernkeeper
gnokey query bank/balances/<your-g1-address> \
  -remote https://rpc.onyx.testnets.gno.land:443

# 2. Point gnomod.toml's module at your address namespace, then deploy
#    (module = "gno.land/r/<your-g1-address>/emberlight")
gnokey maketx addpkg \
  -pkgpath "gno.land/r/<your-g1-address>/emberlight" \
  -pkgdir . \
  -gas-fee 5000ugnot -gas-wanted 5000000 \
  -chainid onyx-1 -remote https://rpc.onyx.testnets.gno.land:443 \
  tavernkeeper

# 3. Walk in
gnokey maketx call -pkgpath "gno.land/r/<your-g1-address>/emberlight" \
  -func "CheckIn" -args "FirstGuest" \
  -gas-fee 2000ugnot -gas-wanted 2000000 \
  -chainid onyx-1 -remote https://rpc.onyx.testnets.gno.land:443 \
  tavernkeeper
```

## Files

- `emberlight.gno` — the realm: menu, guest ledger, hearth board, toasts, rendering.
- `emberlight_test.gno` — unit tests for every action and the rendered page.
- `gnomod.toml` — module declaration.

## License

MIT. Testnet demo; coppers are imaginary, the welcome is real.
