# Blockchain Voting System - Academic / Practice Project

> Complex trending-topic practice project for learning blockchain and smart contracts. Testnet/college demo only - not for real elections.

## Overview
A decentralised voting demo where votes are recorded by a Solidity smart contract, making the tally transparent and tamper-evident.

## Problem
Centralised voting systems require trust in one authority and results can be questioned. Blockchain offers transparent, auditable vote records.

## Features
- Voter registration by admin
- One-person-one-vote enforced in contract
- Candidate list and vote casting
- Transparent live tally from contract state
- Election start/end control
- Wallet-based identity concept (MetaMask)

## Tech stack
Solidity, Ethereum testnet concepts, Web3.js/ethers.js, React, MetaMask

## Architecture
React voting UI -> ethers.js -> Voting.sol smart contract on testnet -> events for vote audit trail. Voting.sol is the starter contract.

## Setup
1. Clone the repository.
2. Open Voting.sol in Remix IDE.
3. Compile with Solidity 0.8.x and deploy to a local/test network - never mainnet for a demo.

## Future scope
- Zero-knowledge proofs for vote privacy
- Biometric/Aadhaar-style identity verification concepts
- Layer-2 deployment to reduce gas costs

## Limitations
Wallet identity does not prove real-world eligibility, votes on a public chain can harm privacy, and coercion resistance is unsolved. Real elections need far stronger guarantees.
