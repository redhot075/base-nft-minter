# Base NFT Minter Starter\n\nERC721 minter for Base Sepolia/Mainnet. Deploy + mint NFTs.\n\n## Quick Start\n1. Install: \`npm init -y && npm i hardhat @nomicfoundation/hardhat-toolbox @openzeppelin/contracts\`\n2. Config: Edit hardhat.config.js (private key)\n3. Deploy: \`npx hardhat run scripts/deploy.js --network baseSepolia\`\n4. Mint: Call mint(tokenId, uri) on contract\n\nSee full guide below.

## Verification

1. Build: `npx hardhat compile`
2. Deploy: `npx hardhat run scripts/deploy.js --network baseSepolia`
3. Verify on Base Sepolia Etherscan (paste tx hash)

## Mint Example


Full deps: `npm i @openzeppelin/contracts @nomicfoundation/hardhat-toolbox`
