# GnomeSaver — DoraHacks submission package

**Hackathon:** Gnome Tavern Hackathon by Gno.land
**Submit here:** https://dorahacks.io/hackathon/gnome-tavern/detail
**Deadline:** 18 Dec 2026, 01:00 UTC (08:00 WIB) — verified 6 Dec 2026 via
DoraHacks-linked sources (detail page itself returned HTTP 405 to the text
fetcher; deadline confirmed identical across DoraHacks promo 4 Dec 2026,
competehub, moonhub, alphagrowth).
**Prize pool:** $40,000 in GNOT per DoraHacks' own promo (4 Dec 2026):
$10,000 upfront across 16 projects (1st $2,000, 2nd $1,000, 14 Builder
Awards @ $500) + up to $30,000 retention prizes. (Detail page listed
$20,000 when read 27 Nov 2026; upfront prizes unchanged either way.)

## What to submit

- **Project name:** GnomeSaver
- **Tagline:** "Set it and forget it" savings vault on Gno.land — every deposit
  auto-splits 90% spendable / 10% time-locked savings. No admin, no fees.
- **Track / theme:** none required (open theme).
- **Repo:** https://github.com/anggapandawa/gnomesaver (public, pushed 28 Nov 2026).
  Contains: `realm/gnomesaver.gno`, `realm/gnomesaver_test.gno`,
  `realm/gnomod.toml`, `README.md`, `BUILD_LOG.md`, `DEMO_SCRIPT.md`.
- **Live deployment (Onyx testnet) — LIVE ✅ 27 Nov 2026:**
  `gno.land/r/g1w5lxq7snhstdd98dt5wef4e627raayeh8htpa0/gnomesaver/v0`
  — browse at https://onyx.testnets.gno.land/r/g1w5lxq7snhstdd98dt5wef4e627raayeh8htpa0/gnomesaver/v0
  - Deploy tx `c0FyjWZTB/5CcRME/Px6OeKyLtpQHSNDLYBE9W64kg0=` (height 1448981).
  - Live loop: deposit 10,000 ugnot → BalanceOf (9000, 1000);
    WithdrawSpendable 4000 OK (tx `zAVtQ/W/nqQ/OL2Mcf54uOa8bLak7kPVXDHPyoEjlPI=`);
    WithdrawSavings correctly rejected ("savings still locked");
    final BalanceOf (5000, 1000). Deposit tx
    `G3mL/9ZyAtrE0/b4vcRTl99+8Scnj3VZ2hh9o44Igvw=`.
  Full proof in BUILD_LOG.md.
- **Demo video:** <3 minutes, script in DEMO_SCRIPT.md (FINAL — shows the
  EXISTING on-chain txs in the explorer, no new transaction on camera; do
  NOT re-deposit, it would break the narration numbers). Record after the
  testnet loop is live (it is — since 27 Nov 2026). Upload unlisted to
  YouTube, paste the link in the DoraHacks submission.
- **Description (paste-ready):**
  > GnomeSaver is a savings vault realm on the Gno.land testnet (Onyx).
  > Every deposit splits automatically: 90% stays spendable and 10% goes
  > into time-locked savings, released after the unlock date you choose
  > (0–365 days). There is no admin, no fee and no token — just native
  > GNOT held by the realm, with a public leaderboard of top savers and a
  > gnoweb dashboard. Built in Gno, tested with 8 unit tests, and verified
  > with a live loop on the Onyx testnet (deploy tx
  > `c0FyjWZTB/5CcRME/Px6OeKyLtpQHSNDLYBE9W64kg0=`; deposit 10,000 ugnot
  > → 9,000 spendable / 1,000 locked; spendable withdraw works; locked
  > withdraw correctly rejected before unlock). The idea ports the proven
  > AutoSaver pattern to Gno.land — saving, made automatic.

## Submission checklist (for aa / submitter)

1. [x] Faucet GNOT claimed (100 GNOT) and realm deployed on Onyx (tx hash in BUILD_LOG.md)
2. [x] One live deposit → withdraw loop on Onyx verified and recorded
3. [x] Code pushed to a public GitHub repo — done 28 Nov 2026: https://github.com/anggapandawa/gnomesaver
4. [ ] Demo video recorded (<3 min) and uploaded (YouTube unlisted is fine)
5. [ ] DoraHacks project created from the repo + video + live realm link
6. [ ] Submit before 18 Dec 2026 01:00 UTC — do not leave it to the last day

## What NOT to do

- Do not submit before the Onyx deploy is live — the rules require the
  project to be live on the testnet with public code.
- Do not paste any mnemonic, password, or private key anywhere. The deployer
  key is testnet-only and its secrets stay in `.gnokey/` (gitignored).
