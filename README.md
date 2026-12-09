# Speedrun Ethereum: Dice Game

A dice game that uses on-chain pseudo-randomness, and a `RiggedRoll` contract that exploits it. Built for the Speedrun Ethereum dice game challenge with Solidity, Hardhat and Scaffold-ETH 2, and deployed on Sepolia.

## Live links

- App: <your Vercel link>
- DiceGame contract (Sepolia, verified): <https://sepolia.etherscan.io/address/0x7cd8d8d8cb5206e20e38dae07b0b9934666c4505>
- RiggedRoll contract (Sepolia): <https://sepolia.etherscan.io/address/0x3446935fd6c503041eefc3047524e9a32814358f>

## How it works

- `DiceGame` (provided by the challenge) charges at least 0.002 ETH per roll. The roll is `keccak256(previous block hash, contract address, nonce) % 16`, and a roll of 0 to 5 wins the prize.
- `RiggedRoll` (my code) recomputes the same hash before rolling. `riggedRoll()` calls `rollTheDice()` with 0.002 ETH only when the predicted roll is a winner. Otherwise it reverts with `NotWinningRoll`, so a losing roll costs nothing. It also reverts with `NotEnoughETH` if it holds less than 0.002 ETH.
- `receive()` lets the contract take ETH, both for funding and for the prize payout. `withdraw(address, amount)` is `onlyOwner`.
- The test suite covers funding, the rigged roll (winning and losing predictions) and withdrawing.

## What I learned

- Everything that feeds the hash is public, so another contract in the same block can predict the result before deciding whether to play. Block data isn't a safe source of randomness. Real contracts use a verifiable random source such as Chainlink VRF.

## Credits

Based on [Scaffold-ETH 2](https://github.com/scaffold-eth/scaffold-eth-2) and the [Speedrun Ethereum](https://speedrunethereum.com) challenges.
