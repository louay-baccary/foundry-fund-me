# Foundry Fund Me

A crowdfunding smart contract built with [Foundry](https://book.getfoundry.sh/), where users can fund a contract with ETH as long as they send above a minimum USD value, and only the contract owner can withdraw the funds. The USD conversion is powered by a Chainlink ETH/USD price feed.

This project is part of the [Cyfrin Updraft Foundry course](https://updraft.cyfrin.io/).

## How it works

- `FundMe.sol` lets any address call `fund()` and send ETH, provided the ETH value converts to at least `MINIMUM_USD` (5 USD, 18 decimals).
- `PriceConverter.sol` is a library that queries a Chainlink `AggregatorV3Interface` price feed to convert ETH amounts to their USD value.
- Only the contract owner (the deployer) can call `withdraw()` / `cheaperWithdraw()` to pull all funds out and reset the funders list.
- `HelperConfig.s.sol` picks the right price feed automatically:
  - Sepolia (`chainid == 11155111`): uses the real Chainlink ETH/USD feed.
  - Any other network (e.g. local Anvil): deploys a `MockV3Aggregator` so the contract can be tested without a live feed.
- `src/exampleContracts/FunWithStorage.sol` and `script/DeployStorageFun.s.sol` are a small side example demonstrating how to read raw contract storage slots with `cast`/`vm.load`.

## Project structure

```
src/
├── FundMe.sol                     # Main crowdfunding contract
├── PriceConverter.sol             # Library for ETH → USD conversion via Chainlink
└── exampleContracts/
    └── FunWithStorage.sol         # Storage-layout example contract

script/
├── DeployFundMe.s.sol             # Deploys FundMe with the right price feed
├── HelperConfig.s.sol             # Network-specific config (Sepolia vs. Anvil mock)
└── DeployStorageFun.s.sol         # Deploys FunWithStorage and prints storage slots

test/
├── FundMeTest.t.sol               # Unit tests for FundMe
└── mocks/MockV3Aggregator.sol     # Mock Chainlink price feed for local testing
```

## Requirements

- [Foundry](https://book.getfoundry.sh/getting-started/installation) (`forge`, `cast`, `anvil`)
- [Git](https://git-scm.com/)

## Setup

```shell
git clone <this-repo-url>
cd foundry-fund-me-f23
forge install
```

## Usage

### Build

```shell
forge build
```

### Test

```shell
forge test
```

Run a specific test with traces:

```shell
forge test --match-test testFundUpdatesFundedDataStructures -vvv
```

### Format

```shell
forge fmt
```

### Gas snapshots

```shell
forge snapshot
```

### Local node

```shell
anvil
```

## Deployment

### Local (Anvil)

Start Anvil in one terminal:

```shell
anvil
```

Deploy in another terminal using one of Anvil's default private keys:

```shell
forge script script/DeployFundMe.s.sol:DeployFundMe \
    --rpc-url http://127.0.0.1:8545 \
    --private-key <anvil_private_key> \
    --broadcast
```

### Sepolia testnet

Set the following environment variables (e.g. in a `.env` file):

```
SEPOLIA_RPC_URL=<your_sepolia_rpc_url>
PRIVATE_KEY=<your_private_key>
ETHERSCAN_API_KEY=<your_etherscan_api_key>
```

Then run:

```shell
forge script script/DeployFundMe.s.sol:DeployFundMe \
    --rpc-url $SEPOLIA_RPC_URL \
    --private-key $PRIVATE_KEY \
    --broadcast \
    --verify \
    --etherscan-api-key $ETHERSCAN_API_KEY
```

> Never commit a real private key or `.env` file to version control.

### Interacting via Cast

```shell
# Fund the contract
cast send <FUNDME_CONTRACT_ADDRESS> "fund()" --value 0.1ether --rpc-url $SEPOLIA_RPC_URL --private-key $PRIVATE_KEY

# Withdraw (owner only)
cast send <FUNDME_CONTRACT_ADDRESS> "withdraw()" --rpc-url $SEPOLIA_RPC_URL --private-key $PRIVATE_KEY
```

## Dependencies

Installed as git submodules under `lib/`:

- [forge-std](https://github.com/foundry-rs/forge-std) — Foundry's standard testing/scripting library.
- [chainlink-brownie-contracts](https://github.com/smartcontractkit/chainlink-brownie-contracts) — Chainlink contract interfaces (`AggregatorV3Interface`).

## License

MIT
