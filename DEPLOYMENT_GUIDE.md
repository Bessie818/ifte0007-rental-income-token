# Sepolia Deployment Guide

## 1. Install dependencies

```bash
npm install
```

## 2. Add local environment variables

Create a local `.env` file in the repository root and add your own values:

```bash
SEPOLIA_RPC_URL=your_sepolia_rpc_url
DEPLOYER_KEY=your_wallet_key
```

Do not commit your `.env` file.

## 3. Compile

```bash
npx hardhat compile
```

## 4. Deploy to Sepolia

```bash
npx hardhat run scripts/deploy.js --network sepolia
```

## 5. What to save for the coursework report

After deployment, record the following in your report:

- GitHub repository link
- Sepolia contract address
- Deployment screenshot
- Optional transaction or token transfer screenshot

## 6. Suggested report sentence

A minimal ERC-20 smart contract was implemented to demonstrate the feasibility of the proposed fungible-token structure. The contract fixes supply at 1,000,000 tokens, supports standard transferability, and represents a claim on distributable rental income rather than legal ownership of the property.
