# Chainlink CCIP Cross-Chain NFT Bridge

This repository implements a production-style burn-and-mint NFT bridge between Avalanche Fuji and Arbitrum Sepolia using Chainlink CCIP.

## Included Artifacts

- `src/CrossChainNFT.sol`
- `src/CCIPNFTBridge.sol`
- `script/Deploy.s.sol`
- `script/ConfigureBridges.s.sol`
- `script/MintTestNFT.s.sol`
- `cli/transfer.js`
- `cli/verify-submission.js`
- `cli/verify-onchain.js`
- `cli/verify-contracts.js`
- `data/nft_transfers.json`
- `logs/transfers.log`
- `Dockerfile`
- `docker-compose.yml`
- `.env.example`
- `deployment.json`
- `foundry.toml`
- `package.json`

## Core Contract Behavior

### CrossChainNFT

- ERC-721 token with URI storage.
- `mint(address to, uint256 tokenId, string memory tokenUri)` callable only by bridge.
- `setBridge(address _bridge)` callable only by owner.
- `burn(uint256 tokenId)` callable by owner/approved.

### CCIPNFTBridge

- Inherits `CCIPReceiver`.
- `sendNFT(uint64 destinationChainSelector, address receiver, uint256 tokenId)` burns source NFT and sends metadata via CCIP.
- `_ccipReceive(Client.Any2EVMMessage memory message)` validates source bridge and mints destination NFT.
- `estimateTransferCost(uint64 destinationChainSelector)` returns LINK fee estimate.

## Test Token Documentation

- Source chain: Avalanche Fuji
- Documented pre-mint tokenId: `1`

## Setup

```bash
npm install
```

Install Solidity dependencies:

```bash
git clone --depth 1 https://github.com/OpenZeppelin/openzeppelin-contracts.git lib/openzeppelin-contracts
git clone --depth 1 https://github.com/foundry-rs/forge-std.git lib/forge-std
npm install @chainlink/contracts-ccip
```

## CLI Transfer

```bash
npm run transfer -- --tokenId=1 --from=avalanche-fuji --to=arbitrum-sepolia --receiver=0xYourReceiver
```

## Verification Commands

Local artifact verification:

```bash
npm run verify:submission
```

Solidity compile verification:

```bash
npm run verify:contracts
```

On-chain result verification:

```bash
npm run verify:onchain -- --tokenId=1 --sender=0xYourSender --receiver=0xYourReceiver --sourceTxHash=0xYourSourceTxHash --expectedTokenURI=ipfs://QmYourMetadataCID/1.json
```

## Docker

```bash
docker compose up -d --build
```

Execute transfer from container:

```bash
docker exec ccip-nft-bridge-cli npm run transfer -- --tokenId=1 --from=avalanche-fuji --to=arbitrum-sepolia --receiver=0xYourReceiver
```
