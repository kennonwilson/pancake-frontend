# Agent Guidelines - Pancake Frontend

## Project Overview
A decentralized exchange (DEX) frontend for PancakeSwap, focusing on Web3 integrations and DeFi features.

## Agent Focus Areas
- **Web3 Connectivity**: Ensuring robust connection logic with various wallets.
- **Smart Contract Interaction**: Correctly mapping frontend actions to contract methods.
- **Performance**: Optimizing data fetching from the blockchain and subgraphs.

## Workflow
1. Update ABIs and run `yarn typechain` when contract interfaces change.
2. Follow existing Redux patterns for global state.
3. Use SWR for caching and real-time blockchain data updates.
