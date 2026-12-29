# Rent Receipts

Portable rent history without a bank account.

Built for thin-file renters and landlords. Renters who pay cash have no portable proof when they move. Rent Receipts anchors a landlord-confirmed payment hash each month, building history without exposing address or amount on chain.

## How it works
1. The private record stays off chain with the owner.
2. The app creates a SHA-256 hash from subject ID, category, timestamp, and record text.
3. `npm run demo` anchors that hash on Stellar testnet with ManageData (`rent_receipt`) and a hash memo.
4. A verifier recomputes the hash from the record the owner chooses to reveal.

Categories: rent-paid, deposit, lease-renewal.

## Stellar testnet proof
See `proof.json` after running the demo. Explorer: https://stellar.expert/explorer/testnet/tx/b8272c64b0b4e306031f203c5336102cbee0be9f344d99237862bf443e8440c9

No personal data or document text is stored on chain. The demo key is a throwaway testnet key generated in memory and never saved or printed.

## Run
```bash
npm install
npm test
npm run demo
npm start
```
Open http://localhost:4173 after `npm start`.

## Honest scope
Working testnet proof of concept built during Stellar Hacks: Full Orbit by James Hensley, Reclaimed Ventures. Production identity, sponsor countersignature, payments, and mainnet deployment are not claimed.
