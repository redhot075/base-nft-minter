# Base NFT Minter Starter Kit

ERC721 minter for Base L2 (Sepolia/Mainnet). Deploy + mint NFTs with URI support.

## Quick Start

1. **Install deps:**
   ```
   npm init -y
   npm i hardhat @nomicfoundation/hardhat-toolbox @openzeppelin/contracts
   npx hardhat
   ```

2. **Config:** Edit `hardhat-config/hardhat.config.js` (add private key).

3. **Deploy:**
   ```
   npx hardhat run scripts/deploy.js --network baseSepolia
   ```

4. **Mint NFT:**
   ```
   const contract = await ethers.getContractAt("BaseNFT", "DEPLOYED_ADDRESS");
   await contract.mint(userAddress, "ipfs://Qm...");
   ```

## Full Guide

### Deploy
- Compile: `npx hardhat compile`
- Deploy: `npx hardhat run scripts/deploy.js --network baseSepolia`
- Verify: Base Sepolia Etherscan (tx hash)

### Contract
- `BaseNFT.sol`: Ownable ERC721URIStorage minter (`mint(to, uri)`).

### Structure
```
.
├── contracts/BaseNFT.sol
├── hardhat-config/hardhat.config.js
├── scripts/deploy.js
└── README.md
```

**Base ready!** 🚀
# Test signed commit\nSigned!
Verified GPG key uploaded ✅
GPG key uploaded to GitHub ✅ All commits verified!
