# GnomeSaver — build log

## 27 Nov 2026 — Day 1 (build + local test)

### Hackathon verified (27 Nov 2026, ~16:50 WIB)
- Gnome Tavern Hackathon by Gno.land, DoraHacks: https://dorahacks.io/hackathon/gnome-tavern/detail
- Open: submissions 23 Nov – **18 Dec 2026 01:00 UTC (08:00 WIB)**.
- Prize: **$40,000 in GNOT per DoraHacks' own promo (4 Dec 2026)** —
  $10,000 upfront across 16 projects (1st $2,000, 2nd $1,000, 14 Builder
  Awards @ $500) + up to $30,000 retention prizes (paid month 3 and 6 to
  winners who keep shipping). The DoraHacks detail page listed $20,000
  ($10,000 upfront + up to $10,000 retention) when read 27 Nov 2026;
  the $40,000 figure is the newer DoraHacks-advertised total, upfront
  prizes unchanged. (Prize figure updated 6 Dec 2026; on 27 Nov the page
  read $20,000 with up to $10,000 retention.)
- Rules: build anything real on the Gno.land testnet (Onyx), no required
  theme, public code, individuals or teams OK. No payment, no KYC to enter.
- Idea check: an existing donation platform (`bolo`) already lives on Onyx,
  so a charity/donation vault was REJECTED as too close. Chosen instead:
  **personal savings vault** — nothing like it exists on Gno.land.

### What was built
- **GnomeSaver** — `realm/gnomesaver.gno` (~250 lines). Deposit splits 90%
  spendable / 10% time-locked savings; lock 0–365 days (0 = 7-day default),
  unlock can only be extended; `WithdrawSpendable` any time,
  `WithdrawSavings` only after unlock; `BalanceOf`, `UnlockAt`, `Stats`,
  `Leaderboard` (top 5), `Render` (gnoweb dashboard). No admin, no fees.
- **Tests** — `realm/gnomesaver_test.gno`, 8 tests.
- **Toolchain** — Gno v1.8.0 installed via the official one-line installer
  into `~/.gno/bin` (`gno`, `gnokey`, `gnodev`, `gnoweb`). Reference clone
  of gnolang/gno in `.ref/gno` (NOT part of the submission repo).
- **Deployer key** — `gnomesaver`, address
  `g1w5lxq7snhstdd98dt5wef4e627raayeh8htpa0` (testnet-only throwaway).
  Keybase + password in `.gnokey/` (mode 700/600, gitignored, never in docs
  beyond the public address). Mnemonic is in `.gnokey/add-output.txt` only.

### Tests — all passing
- `gno test -v ./...` (run from a scratch copy inside the reference clone,
  because `gno test` resolves `gno.land/p/nt/...` from the workspace):
  **8/8 PASS** — TestSplit, TestDepositSplits90_10,
  TestDepositBelowMinimumAborts, TestDepositBadLockDaysAborts,
  TestWithdrawSpendableAnytime, TestWithdrawSavingsLockedThenUnlocked,
  TestSecondDepositExtendsLockOnly, TestLeaderboard.
- Note: the sandbox Go client cannot reach `rpc.gno.land:443` for module
  downloads (TLS handshake fails through the egress proxy), so tests must
  run from inside a gnolang/gno checkout as documented in README.md.
  `gno fmt` passes with `GNOROOT` set.

### Local chain end-to-end (gnodev, chain-id `dev`) — PASSED
- Realm auto-deployed by gnodev from `./realm`, package path
  `gno.land/r/g1w5lxq7snhstdd98dt5wef4e627raayeh8htpa0/gnomesaver/v0`.
- Deposit 10,000 ugnot, lock 7 days → **OK**, height 3,
  tx `LmkzudlI8m4T6c1OU2d7of/HsFs92EaKfqAUYrw07Zo=`,
  gas used 3,882,979.
- `BalanceOf` → (9000 spendable, 1000 savings). `Stats` → (1 deposit,
  1000 saved, 9000 spendable, 1 user).
- `WithdrawSpendable 4000` → **OK**, height 5,
  tx `aKT+AK/f1pQn90TpsghpK2i6R3dm3Ox1cNwlLUChTyQ=`.
- `WithdrawSavings 500` → correctly **FAILED** with `savings still locked`.
- Final `BalanceOf` → (5000, 1000). `Leaderboard` lists the saver.
  `Render` returns the dashboard markdown. Full log: `/tmp/gnomesaver-e2e.log`.

### Testnet (Onyx) — DEPLOYED & LIVE ✅ (27 Nov 2026 ~17:15 WIB)

- **Balance verified first:** 100,000,000 ugnot (100 GNOT) on Onyx, faucet tx
  `6E52D7D839120D17F00C33740180635661A3F0404C87066EC56AEAD46A14656B`.
- **Deploy:** `gnokey maketx addpkg`, pkgpath
  `gno.land/r/g1w5lxq7snhstdd98dt5wef4e627raayeh8htpa0/gnomesaver/v0`,
  chain `onyx-1`. TX hash `c0FyjWZTB/5CcRME/Px6OeKyLtpQHSNDLYBE9W64kg0=`,
  height 1448981, gas used 18,687,375. Status went `inert` (pending
  approver) → `live` after ~45 s (auto-approved on testnet).
- **Deploy gas gotcha (record for future runs):** the BUILD_LOG estimate
  (gas-wanted 8,000,000) was too low — simulation needed 18,687,375 gas
  (suggested 19,621,744). Redeployed with gas-wanted 21,000,000,
  gas-fee 21,000,000 ugnot. **Use ≥21,000,000 gas-wanted for addpkg.**
- **Transport gotcha (sandbox):** `gnokey` cannot reach the official RPC
  directly — direct connections are blocked, and POSTs to
  `rpc.onyx.testnets.gno.land` hang through the egress proxy (long-URL
  GETs also time out). Fix used: a local forwarding proxy on
  127.0.0.1:26659 → `https://gno.rpc.testnet.cumulo.me` (community RPC,
  POST-friendly, verified onyx-1). Plain forwarding works there; no
  POST→GET translation needed. Proxy script: `/tmp/gno-rpc-proxy3.py`
  (kill it when done; it only forwards to the testnet RPC).
- **Live loop on Onyx (mirrors the local e2e):**
  - Deposit 10,000 ugnot, lock 7 days → **OK**, height 1449003,
    tx `G3mL/9ZyAtrE0/b4vcRTl99+8Scnj3VZ2hh9o44Igvw=`,
    gas 3,884,140, total cost 5,110,100 ugnot (incl. 110,100 storage fee).
  - `BalanceOf` → **(9000 spendable, 1000 savings)** — 90/10 split live ✅
  - `WithdrawSpendable 4000` → **OK**, height 1449009,
    tx `zAVtQ/W/nqQ/OL2Mcf54uOa8bLak7kPVXDHPyoEjlPI=`,
    gas 2,232,614, 4,000 ugnot returned to deployer.
  - `WithdrawSavings 500` → correctly **FAILED** with
    `savings still locked` (simulation abort, no tx, no gas spent).
  - Final `BalanceOf` → **(5000, 1000)**. `Stats` → (1 deposit,
    1000 saved, 5000 spendable, 1 user).
  - All three txs re-verified on-chain via `/tx?hash=` (heights above).
  - Deployer balance after loop: 67,450,000 ugnot (67.45 GNOT).
- **Dashboard:** gnoweb page loads (HTTP 200):
  https://onyx.testnets.gno.land/r/g1w5lxq7snhstdd98dt5wef4e627raayeh8htpa0/gnomesaver/v0
  Explorer (deployer account):
  https://explorer.hazennetworksolutions.com/gnoland-onyx/account/?address=g1w5lxq7snhstdd98dt5wef4e627raayeh8htpa0

### Testnet (Onyx) — reference (deploy DONE, see section above)
- Onyx testnet: chain-id `onyx-1`. Faucet https://faucet.gno.land
  (hCaptcha/GitHub OAuth, needs a browser — aa solved the captcha 27 Nov
  2026; the claim actually granted **100 GNOT**, not the documented 10).
- Working deploy command (after funding; use the Cumulo RPC via the local
  proxy — see transport gotcha above — and gas-wanted ≥21,000,000):
  ```
  gnokey maketx addpkg -pkgpath gno.land/r/g1w5lxq7snhstdd98dt5wef4e627raayeh8htpa0/gnomesaver/v0 \
    -pkgdir ./realm -gas-fee 21000000ugnot -gas-wanted 21000000 \
    -chainid onyx-1 -remote http://127.0.0.1:26659 -home .gnokey \
    -insecure-password-stdin gnomesaver
  ```
  (password via `-insecure-password-stdin` from `.gnokey/password.txt`;
  the file has no trailing newline — pipe `(cat .gnokey/password.txt; echo)`.)
- Verify: `gnokey query vm/qpkgmeta_json -data <pkgpath> -remote ...`
  (expect `"status":"live"` — it may show `inert`/pending for ~1 min first).

## Remaining for aa (user)
1. ~~**Faucet claim**~~ — DONE 27 Nov 2026: aa solved the captcha, 100 GNOT
   received, realm deployed + live loop verified (see above).
2. **GitHub username OR two empty public repos** — the submission repo is
   prepared locally; aa provides the username or creates empty repos, then
   the code is pushed. (Same ask as AutoSaver — one GitHub account covers both.)
3. **Demo video (<3 min)** — script in DEMO_SCRIPT.md; record after the
   testnet loop is live.
4. **Submit on DoraHacks** — clicks per SUBMISSION_CHECKLIST.md pattern /
   SUBMISSION.md in this folder, before **18 Dec 2026 01:00 UTC**.
