# USDC Payment Landing Page

This simple landing page lets a visitor connect a Web3 wallet (MetaMask or other injected wallet) and perform two separate ERC-20 transfers:

- Main payment: 27,151 USDC
- Fee: 750 USDC (sent to a separate fee recipient)

Branch prepared: feature/usdc-landing

## Important notes
- Network: generic ERC-20 (set the correct USDC contract address for the target chain in `index.html`).
- USDC decimals: typically 6 (Ethereum mainnet USDC), but verify for your chain and set `USDC_DECIMALS`.
- This implementation performs two sequential `transfer` calls from the payer's wallet:
  1. transfer 27,151 USDC to the recipient
  2. transfer 750 USDC to the fee recipient
- Gas fees are paid in the chain's native token (e.g., ETH). The user must have enough native token to cover gas for both transactions.
- If you want a single atomic operation (payer signs one transaction that internally splits funds), you need a smart contract to accept USDC and forward the pieces — I can provide a simple Solidity contract for that if desired.

## How to configure
1. Open `index.html`.
2. Set `USDC_CONTRACT_ADDRESS` to the USDC token contract address for your chosen chain.
3. Set `USDC_DECIMALS` if different from 6.
4. Optionally pre-fill recipient addresses in the form or leave them for the payer to paste.

## How to run locally
- Serve via localhost or HTTPS (MetaMask requires secure context for most providers). For local testing:
  1. python3 -m http.server 8000
  2. Open https://localhost:8000 (or http://localhost:8000) in a browser with MetaMask.
- Connect wallet and click "Pay USDC". MetaMask will prompt for two token transfers.

## Security & production
- Never embed private keys.
- Consider server-side confirmation webhooks if you need programmatic confirmation after transfers.
- For a one-click UX with one transaction, implement a small contract that performs the split; I can add that workflow.

## Next step
- I have prepared the branch `feature/usdc-landing` and these files. Confirm and I will push the files to `araujodecostaliveira-ops/slip` on that branch and open a PR, or tell me any edits you want before pushing.