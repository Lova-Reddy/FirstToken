# MyToken (MTK) - ERC-20 Implementation

## Overview
MyToken is a standard ERC-20 smart contract built on the Ethereum blockchain using Solidity. This project demonstrates the core functionality of fungible tokens, including transferring assets, tracking balances, and delegating spending permissions.

## Token Details
* [cite_start]**Name:** MyToken [cite: 50]
* [cite_start]**Symbol:** MTK [cite: 50]
* [cite_start]**Decimals:** 18 [cite: 50]
* [cite_start]**Total Supply:** 1,000,000 MTK (minted to creator upon deployment) [cite: 51]

## Features Implemented
1. [cite_start]**Transfer:** Users can send tokens to other addresses[cite: 53].
2. [cite_start]**Approve:** Users can authorize third parties (spenders) to use their tokens[cite: 55].
3. [cite_start]**TransferFrom:** Spenders can move tokens on behalf of the owner within allowance limits[cite: 55].
4. [cite_start]**Balance Tracking:** Review token holdings of any address[cite: 52].
5. [cite_start]**Events:** Emits `Transfer` and `Approval` events for transparency on the blockchain[cite: 56].
6. [cite_start]**Safety:** Includes checks for zero addresses and sufficient balances[cite: 57].

## How to Deploy (Using Remix IDE)
1. Open [Remix IDE](https://remix.ethereum.org/).
2. Create a new file `MyToken.sol` and paste the contract code.
3. [cite_start]Compile using Solidity compiler version 0.8.x[cite: 99].
4. Navigate to the "Deploy & Run Transactions" tab.
5. Select "Remix VM" as the environment.
6. In the Deploy box, enter the initial supply with 18 zeros (e.g., `1000000000000000000000000` for 1 million tokens).
7. Click **Deploy**.

## Testing Scenarios
* **Transfer:** Successfully transferred 100 MTK from Deployer to Account 2. Verified balances updated correctly.
* **Insufficient Balance:** Attempted to transfer more tokens than available; transaction reverted as expected.
* **Zero Address:** Attempted transfer to address(0); transaction reverted for safety.

## What I Learned
* [cite_start]**ERC-20 Standard:** Learned that ERC-20 is a unified interface that ensures tokens work with wallets and exchanges[cite: 328].
* **State Management:** Understood how `mapping` is used to maintain a ledger of balances on-chain.
* **Events:** Learned that emitting events is crucial for frontend applications to detect blockchain activity.