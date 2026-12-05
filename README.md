# GnomeSaver — "Set it and forget it" savings vault on Gno.land

**Hackathon:** Gnome Tavern Hackathon by Gno.land (DoraHacks)
**Submission page:** https://dorahacks.io/hackathon/gnome-tavern/detail
**Deadline:** 18 Dec 2026, 01:00 UTC (08:00 WIB)
**Prize pool:** $40,000 in GNOT per DoraHacks' own promo (4 Dec 2026):
$10,000 upfront across 16 projects (1st $2,000, 2nd $1,000, 14 Builder
Awards @ $500) + up to $30,000 retention prizes for winners who keep
shipping. (The DoraHacks detail page listed $20,000 when read 27 Nov 2026
— $10,000 upfront + up to $10,000 retention; the $40,000 figure is the
newer DoraHacks-advertised total. Upfront prizes unchanged either way.)

## What it is

A savings vault realm on the Gno.land testnet (Onyx). Every deposit splits
automatically:

- **90% spendable** — withdraw any time.
- **10% locked savings** — withdrawable only after the unlock date you choose
  (0–365 days, 0 = 7-day default). A later deposit can only extend the unlock
  date, never shorten it.

No admin, no fee, no token — just native GNOT (`ugnot`) held by the realm,
with all accounting visible on chain. A public leaderboard shows the top 5
savers, and the realm renders a dashboard in gnoweb.

Why this, and why it is not a clone: Gno.land already has a donation platform
(`bolo`), token wrappers (`grc20wrap`), a faucet and social boards. There is
no personal savings vault with an automatic save-rate and time-lock. The idea
is a port of the proven AutoSaver pattern (live on Base Sepolia / Lasna) to
Gno — "set it and forget it", now in Gno.

## Live deployment (Onyx testnet)

- **Realm:** `gno.land/r/g1w5lxq7snhstdd98dt5wef4e627raayeh8htpa0/gnomesaver/v0`
- **Chain:** Onyx (`onyx-1`), RPC `https://rpc.onyx.testnets.gno.land:443`
- **Deployer key:** `gnomesaver`, address `g1w5lxq7snhstdd98dt5wef4e627raayeh8htpa0`
  (testnet-only throwaway key; keybase lives in `.gnokey/`, never committed)
- **Browse it:** https://onyx.testnets.gno.land/r/g1w5lxq7snhstdd98dt5wef4e627raayeh8htpa0/gnomesaver/v0

> Status: **LIVE on the Onyx testnet since 27 Nov 2026 ~17:15 WIB** —
> realm `gno.land/r/g1w5lxq7snhstdd98dt5wef4e627raayeh8htpa0/gnomesaver/v0`,
> deploy tx `c0FyjWZTB/5CcRME/Px6OeKyLtpQHSNDLYBE9W64kg0=` (height 1448981),
> one live loop verified: deposit 10,000 ugnot → BalanceOf (9000, 1000),
> WithdrawSpendable 4000 → final (5000, 1000). Dashboard:
> https://onyx.testnets.gno.land/r/g1w5lxq7snhstdd98dt5wef4e627raayeh8htpa0/gnomesaver/v0
> — see BUILD_LOG.md for full proof.

## How to use (on testnet)

```bash
# Deposit 10,000 ugnot (0.01 GNOT), lock the 10% savings for 7 days
gnokey maketx call \
  -pkgpath gno.land/r/g1w5lxq7snhstdd98dt5wef4e627raayeh8htpa0/gnomesaver/v0 \
  -func Deposit -args 7 -send 10000ugnot \
  -gas-fee 1000000ugnot -gas-wanted 8000000 \
  -chainid onyx-1 -remote https://rpc.onyx.testnets.gno.land:443 <your-key>

# Check your balances (spendable, savings)
gnokey query vm/qeval \
  -data 'gno.land/r/g1w5lxq7snhstdd98dt5wef4e627raayeh8htpa0/gnomesaver/v0.BalanceOf("<your-g1-address>")' \
  -remote https://rpc.onyx.testnets.gno.land:443

# Withdraw 4,000 ugnot from spendable (any time)
gnokey maketx call -pkgpath <realm> -func WithdrawSpendable -args 4000 \
  -gas-fee 1000000ugnot -gas-wanted 8000000 \
  -chainid onyx-1 -remote https://rpc.onyx.testnets.gno.land:443 <your-key>

# Withdraw locked savings (only after the unlock date)
gnokey maketx call -pkgpath <realm> -func WithdrawSavings -args 500 \
  -gas-fee 1000000ugnot -gas-wanted 8000000 \
  -chainid onyx-1 -remote https://rpc.onyx.testnets.gno.land:443 <your-key>
```

Read-only queries (no gas): `BalanceOf(addr)`, `UnlockAt(addr)`,
`Stats()`, `Leaderboard()`, `Render("")`.

Rules: minimum deposit 1000 ugnot; lock 0–365 days (0 = 7 days).

## Repo layout

```
gnome-tavern/
├── realm/
│   ├── gnomesaver.gno       # the realm (all logic + Render)
│   ├── gnomesaver_test.gno  # 8 unit tests (go through `gno test`)
│   └── gnomod.toml          # module gno.land/r/<addr>/gnomesaver/v0
├── README.md
├── SUBMISSION.md            # what to submit on DoraHacks, click by click
├── DEMO_SCRIPT.md           # ~2 min demo video script
├── BUILD_LOG.md             # build log + testnet proof + remaining steps
└── .gnokey/                 # deployer keybase (LOCAL ONLY, never committed)
```

## Tests

```bash
# Needs the Gno toolchain (gno v1.8.0) and GNOROOT pointing at a gnolang/gno
# checkout, because `gno test` resolves gno.land/p/nt/... test packages
# from the workspace. The reference checkout used here is .ref/gno
# (not part of the submission repo).
export PATH="$PATH:$HOME/.gno/bin"
export GNOROOT="$PWD/.ref/gno"   # or wherever your gnolang/gno clone lives
cp realm/* <gnolang-repo>/examples/gno.land/r/<addr>/gnomesaver/v0/
cd <that dir> && gno test -v ./...
```

8/8 tests pass: split math, 90/10 deposit, minimum-deposit abort,
bad-lock-days abort, spendable withdraw (incl. overdraw abort), savings lock
then unlock, lock only ever extends, leaderboard order.

Local chain end-to-end (gnodev, chain-id `dev`) also verified — see
BUILD_LOG.md for transaction hashes.

## Faucet

Testnet GNOT comes from https://faucet.gno.land — paste the deployer
address `g1w5lxq7snhstdd98dt5wef4e627raayeh8htpa0`, pick Onyx (`onyx-1`),
solve the captcha. Tokens arrive in seconds. (A browser is needed for the
captcha; the deploy itself is one `gnokey maketx addpkg` command — see
BUILD_LOG.md.)
