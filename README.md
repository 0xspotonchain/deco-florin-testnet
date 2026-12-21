# deco-florin-testnet

**Florin on the Robinhood Chain testnet.** Testnet only, zero real money, no mainnet claims, no secrets in this repo.

> **Publishing limitation:** this public repo was created through the GitHub web UI from a cloud browser, which cannot upload the VM ZIP raw source. This README is the public summary; the ZIP delivered in chat is the full source.

## What was done

Florin was exercised on Robinhood Chain testnet (chain ID `46630`) on 2026-12-21: **trove opened with 10 SPY collateral and 2,000 FUSD borrowed (collateral ratio 364.43%)**, and **1,000 FUSD provided to the Stability Pool**. Wallet now: **1,000 FUSD + 1,090 SPY** (crossed 1,000 SPY milestone; latest tx https://explorer.testnet.chain.robinhood.com/tx/0x933a7228fe6e294b0d307fb0bafc3db3c187ec2346089bf05aefd34c63155dad, next claim 22:31 GMT+7).

- Latest claim transaction: https://explorer.testnet.chain.robinhood.com/tx/0x933a7228fe6e294b0d307fb0bafc3db3c187ec2346089bf05aefd34c63155dad (crossed 1,000 SPY milestone; next claim 22:31 GMT+7); recorded-run claim transaction: https://explorer.testnet.chain.robinhood.com/tx/0x4283b0abf6a6c68016b320ef572e8f624e3761f7263c92356385a3371b2fe83f
- openTrove transaction: https://explorer.testnet.chain.robinhood.com/tx/0xa7e62175ba4c9f2943f7c5c13899b0403a3baa35251bd99c4448c7ecfdb78c31
- Stability Pool provide transaction: https://explorer.testnet.chain.robinhood.com/tx/0x7e1467eb27183d0542461a8d52ee5f3e9e751ec192b7e04081573e964bee5f98
- Explorer: https://explorer.testnet.chain.robinhood.com/
- Chain ID: `46630`
- Trove collateral: 10 SPY (testnet)
- Borrowed: 2,000 FUSD
- Collateral ratio: 364.43%
- Stability Pool: 1,000 FUSD provided
- Wallet: 1,000 FUSD + 1,090 SPY (crossed 1,000 SPY milestone; next claim 22:31 GMT+7)
- Reward: **no confirmed reward** — nothing here promises points, an airdrop, or mainnet value.

## Step by step

1. Unzip the full-source ZIP delivered in chat (this repo holds the summary only, per the limitation above).
2. Add Robinhood Chain testnet (chain ID `46630`) to a fresh testnet burner wallet. Never use a mainnet seed phrase.
3. Get testnet gas from the official Robinhood Chain testnet faucet route linked from the explorer / official docs, then confirm the balance on the explorer above.
4. Open Florin on the testnet and claim the test SPY position (100 SPY was claimed in the recorded claim run — see the transaction above; 390 SPY remained in wallet after opening the trove).
5. Verify the claim on the explorer before trusting the UI balance.
6. Open the trove: deposit 10 SPY as collateral and borrow 2,000 FUSD, checking the collateral ratio (364.43% in the recorded run) before confirming.
7. Provide 1,000 FUSD to the Stability Pool, keep 1,000 FUSD in wallet, then re-check the explorer and record the openTrove and provide transaction hashes before claiming any result.

## Status (exact)

- 100 SPY claimed in recorded run: done, transaction above. Latest claim crossed 1,000 SPY milestone (wallet 1,090 SPY + 1,000 FUSD), latest transaction above, next claim 22:31 GMT+7.
- Trove: open — 10 SPY collateral, 2,000 FUSD borrowed, collateral ratio 364.43%, openTrove transaction above.
- Stability Pool: 1,000 FUSD provided, provide transaction above.
- Wallet: 1,000 FUSD + 1,090 SPY (crossed 1,000 SPY milestone; next claim 22:31 GMT+7).
- Reward: no confirmed reward.

## Safety

- Testnet only. Test SPY has no real-money value and is not a real security position.
- No secrets, seed phrases, or private keys are in this repo.
- No mainnet claims: nothing here says Florin or Robinhood Chain mainnet will reward testnet activity.

## Links

- Website: https://0xspotonchain.github.io/deco/
- GitHub: https://github.com/0xspotonchain
- Explorer: https://explorer.testnet.chain.robinhood.com/

## Built with Muse

Built with [Muse](https://muse.ai) — invite code `3TPA8I` (Settings > Redeem).
