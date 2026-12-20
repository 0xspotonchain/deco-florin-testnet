# deco-florin-testnet

**Florin on the Robinhood Chain testnet.** Testnet only, zero real money, no mainnet claims, no secrets in this repo.

> **Publishing limitation:** this public repo was created through the GitHub web UI from a cloud browser, which cannot upload the VM ZIP raw source. This README is the public summary; the ZIP delivered in chat is the full source.

## What was done

Florin was exercised on Robinhood Chain testnet (chain ID `46630`) on 2026-12-21: **100 SPY claimed** on testnet, with the borrow step **scheduled for market open**.

- Claim transaction: https://explorer.testnet.chain.robinhood.com/tx/0x4283b0abf6a6c68016b320ef572e8f624e3761f7263c92356385a3371b2fe83f
- Explorer: https://explorer.testnet.chain.robinhood.com/
- Chain ID: `46630`
- Claimed: 100 SPY (testnet)
- Borrow: scheduled at market open (not yet executed at publish time)
- Reward: **no confirmed reward** — nothing here promises points, an airdrop, or mainnet value.

## Step by step

1. Unzip the full-source ZIP delivered in chat (this repo holds the summary only, per the limitation above).
2. Add Robinhood Chain testnet (chain ID `46630`) to a fresh testnet burner wallet. Never use a mainnet seed phrase.
3. Get testnet gas from the official Robinhood Chain testnet faucet route linked from the explorer / official docs, then confirm the balance on the explorer above.
4. Open Florin on the testnet and claim the test SPY position (100 SPY was claimed in the recorded run — see the transaction above).
5. Verify the claim on the explorer before trusting the UI balance.
6. Wait for market open, then run the borrow step; it was scheduled, not completed, at publish time.
7. Re-check the explorer after the borrow and record the transaction hash before claiming any result.

## Status (exact)

- 100 SPY claimed: done, transaction above.
- Borrow: scheduled at market open.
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
