# QA Report — GnomeSaver (Gnome Tavern Hackathon)

**Auditor:** Tim QA (independent — did not build this project)
**Date:** 27 Nov 2026, ~17:54 WIB
**Scope:** read-only audit. No code changed, no deploy, no commit, no submit.
**Verdict: NOT READY to submit yet — 2 major documentation fixes needed. No code or on-chain problems.**

---

## Checks

### 1. Unit tests re-run — PASS
Re-ran exactly as documented in README.md/BUILD_LOG.md: fresh copy of `realm/*` into the reference gnolang/gno checkout (`.ref/gno/examples/gno.land/r/<addr>/gnomesaver/v0/`), `GNOROOT` set, `gno test -v ./...`.
Result: **8/8 PASS, `ok . 2.29s`** — TestSplit, TestDepositSplits90_10, TestDepositBelowMinimumAborts, TestDepositBadLockDaysAborts, TestWithdrawSpendableAnytime, TestWithdrawSavingsLockedThenUnlocked, TestSecondDepositExtendsLockOnly, TestLeaderboard.

### 2. Live realm dashboard renders with expected stats — PASS
Fetched https://onyx.testnets.gno.land/r/g1w5lxq7snhstdd98dt5wef4e627raayeh8htpa0/gnomesaver/v0 (27 Nov ~17:54 WIB):
- Stats: Deposits 1, Total locked savings 1000 ugnot, Total spendable 5000 ugnot, Savers 1.
- Leaderboard: 1. deployer address — 1000 ugnot.
- Matches BUILD_LOG final state (5000, 1000) exactly.

### 3. Deploy tx exists on-chain — PASS
Verified via Cumulo community RPC (`https://gno.rpc.testnet.cumulo.me/tx?hash=`, base64 hash converted to hex):
- `c0FyjWZTB/5CcRME/Px6OeKyLtpQHSNDLYBE9W64kg0=`, height **1448981**, `success:true`, GasWanted 21,000,000, GasUsed 18,687,375. Matches BUILD_LOG and SUBMISSION.md.

### 4. Live loop txs exist on-chain — PASS
- Deposit `G3mL/9ZyAtrE0/b4vcRTl99+8Scnj3VZ2hh9o44Igvw=`, height **1449003**: bank TransferEvent 10,000 ugnot deployer → realm address `g126tcqttv4g8dkguaa9wxcr73ll7veqe765696t`, storage fee 110,100 ugnot. Matches BUILD_LOG (total cost 5,110,100 ugnot incl. 110,100 storage fee).
- Withdraw `zAVtQ/W/nqQ/OL2Mcf54uOa8bLak7kPVXDHPyoEjlPI=`, height **1449009**: bank TransferEvent 4,000 ugnot realm → deployer, GasUsed 2,232,614. Matches BUILD_LOG.
- WithdrawSavings rejection: no tx exists (it was a simulation abort, by design). Corroborated by unit test TestWithdrawSavingsLockedThenUnlocked and by the unchanged locked balance (1000 ugnot) on the dashboard. No discrepancy.

### 5. Faucet tx exists on-chain — PASS
`6E52D7D839120D17F00C33740180635661A3F0404C87066EC56AEAD46A14656B`, height **1448401**: bank TransferEvent 100,000,000 ugnot (100 GNOT) from faucet `g1jf3xq3yur9tp9ts0h9qkl9t96kptvzq8cwshyw` to deployer. Matches the faucet claim report.

### 6. SUBMISSION.md complete and consistent — PASS
Realm path, deploy tx + height, both loop txs + heights, dashboard link, and the paste-ready description all match BUILD_LOG and the on-chain data verified above. Checklist items 1–2 are correctly checked; items 3–6 correctly unchecked (pending aa: GitHub push, video, submit).

### 7. No secret material staged or committed — PASS
- Tracked files (8): `.gitignore`, `BUILD_LOG.md`, `DEMO_SCRIPT.md`, `README.md`, `SUBMISSION.md`, `realm/gnomesaver.gno`, `realm/gnomesaver_test.gno`, `realm/gnomod.toml`. No `.gnokey/`, no `.env`, no key files.
- `.gnokey/` is gitignored and appears in **0** commits (`git log --all -- .gnokey` empty). **0** 64-hex strings in full git history. Nothing staged (`git diff --cached` empty).
- Unstaged diff (BUILD_LOG.md, SUBMISSION.md) mentions only the *path* `.gnokey/password.txt` and the `-insecure-password-stdin` flag — no secret values.

### 8. Demo script followable — FAIL (see Major issue 2)
Timing fits: shots total **~2:00**, under the 3-minute limit. But the 0:20–0:55 segment instructs the recorder to run a fresh deposit on camera — see Major issue 2.

---

## Issues (ranked)

### MAJOR 1 — README.md status line is stale and contradicts the live deployment
README.md lines 39–40 still say: "Status: built + unit-tested (8/8) + end-to-end tested on a local chain. Testnet deploy is pending faucet GNOT." The deploy has been live since 27 Nov ~17:15 WIB. Judges read the README; a "deploy pending" line directly contradicts the submission's core claim. The README also lists no deploy tx hash or live-loop summary.
**Fix:** update the status line to LIVE with the realm path, deploy tx hash, and loop summary (same facts as SUBMISSION.md).

### MAJOR 2 — DEMO_SCRIPT.md instructs a second live deposit; narration numbers will not match the screen
The script (0:20–0:55) says "Run the deposit command: 10,000 ugnot, lock 7 days. Show the OK + tx hash, then query BalanceOf → (9000, 1000)" and narrates "Ten thousand in, nine thousand spendable, one thousand locked." But the live loop is already done: a fresh deposit would be a SECOND deposit, so BalanceOf would show (14000, 2000), and after the scripted 4000 spendable withdrawal the final balance would be (10000, 2000) — not the (5000, 1000) the narration claims. The WithdrawSavings failure would still work (lock extends), but every number on screen would contradict the script.
**Fix (pick one):** (a) do not re-deposit on camera — show the existing deposit tx on the explorer instead and narrate the recorded numbers; or (b) re-run the deposit and rewrite all narration numbers for the new state. Option (a) is cheaper and keeps the documented evidence intact. Also print the full deposit command in the script (currently it just says "Run the deposit command"; the full command is only in README.md).

### MINOR 1 — Deploy documentation uncommitted
`BUILD_LOG.md` and `SUBMISSION.md` are modified but uncommitted; repo is still at commit `4c9ac01`. The deploy proof exists only in the working tree until committed. **Fix:** commit before pushing (Submission & Demo team).

### MINOR 2 — Demo script "public GitHub repo" shot depends on the push
Shot 1:25–1:50 says "Show Leaderboard() output and the public GitHub repo" — the repo is not pushed yet. The script does not state that the push must happen first. **Fix:** add one line: record this shot only after the repo is public.

### MINOR 3 — Direct qeval state query returned empty (audit limitation, not a project issue)
My direct `abci_query` (vm/qeval) calls for `BalanceOf`/`Stats`/`Leaderboard` via the Cumulo RPC returned empty values — likely my query format, not the realm. State was instead confirmed via the gnoweb Render output and the tx events above, which is sufficient. No action needed.

---

## Verdict
**NOT READY — fix Major 1 and Major 2 first (both are documentation-only, ~10 minutes).** The code, tests, deployment, and live loop are all verified and sound. After the two fixes, the project is ready pending aa's three steps: GitHub push, demo video, DoraHacks submit before 18 Dec 2026 01:00 UTC.
