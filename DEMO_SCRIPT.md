# GnomeSaver — demo video script (~2:00)

Record AFTER the realm is live on the Onyx testnet with one real
deposit/withdraw loop done. Screen-record the explorer + the gnoweb page.
Keep it under 3 minutes. Speak in English (or Indonesian with English
subtitles) — simple sentences, show don't tell.

IMPORTANT: every transaction is ALREADY on-chain (27 Nov 2026). Do NOT
send any new transaction on camera — a second deposit or withdrawal
would change the balances and break the narration. Show the existing
transactions in the explorer instead.

## 0:00–0:20 — The problem (show gnoweb page)
- "Saving is hard because it takes willpower every time."
- "GnomeSaver fixes that: every deposit auto-splits — 90% spendable,
  10% locked savings. Set it and forget it."
- Show the realm page on Onyx gnoweb with the stats dashboard.

## 0:20–0:55 — Live deposit (explorer, no new transaction)
- Open the EXISTING deposit tx in the Hazen explorer (do NOT deposit
  again — the loop is already done):
  https://explorer.hazennetworksolutions.com/gnoland-onyx/tx/?hash=1B798BFFD67202DAC4D3F6F8BDC45397DF7EF127278F7559DA187DA38E0882FC
  Deposit 10,000 ugnot, lock 7 days, height 1449003, hash
  `G3mL/9ZyAtrE0/b4vcRTl99+8Scnj3VZ2hh9o44Igvw=`.
- Then show the realm dashboard with `BalanceOf` → (9000, 1000).
- Say: "Ten thousand in, nine thousand spendable, one thousand locked
  for seven days — automatically."

## 0:55–1:25 — Withdrawals (explorer, no new transaction)
- Open the EXISTING WithdrawSpendable tx in the explorer:
  https://explorer.hazennetworksolutions.com/gnoland-onyx/tx/?hash=CC056D43F5BF9EA43F38BD8C71FE78B8E6BC6CB6A4EE43D55C31CFCA812394F2
  4,000 ugnot returned, height 1449009, hash
  `zAVtQ/W/nqQ/OL2Mcf54uOa8bLak7kPVXDHPyoEjlPI=`. Balance now (5000, 1000).
- Show the dashboard: savings still 1000, locked. Say: "Spendable money
  is always yours. Locked savings stay locked until the date you chose —
  a WithdrawSavings call before that date aborts with 'savings still
  locked'. That's the whole trick."

## 1:25–1:50 — Leaderboard + code (gnoweb + repo)
- Show `Leaderboard()` output and the public GitHub repo.
- Say: "One realm file, eight unit tests, no admin, no fees. Built in
  Gno for the Gnome Tavern Hackathon."

## 1:50–2:00 — Close
- Show the realm URL on screen.
- "GnomeSaver — set it and forget it. Thank you."

## Recording notes
- Browser + explorer only; no terminal transactions on camera.
- Zoom the browser to 110–125% so text is readable on video.
- Do NOT show the `.gnokey` folder, passwords, or mnemonics on screen.
- Export as 1080p, upload unlisted to YouTube, paste the link in the
  DoraHacks submission.
