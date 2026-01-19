# Full Stack DApp Template

![React](https://img.shields.io/badge/frontend-React-blue)
![Ethers](https://img.shields.io/badge/lib-Ethers.js-yellow)
![License](https://img.shields.io/badge/license-MIT-green)

## Overview

This repository demonstrates the "Glue" between the blockchain and the browser. It uses **Ethers.js** to talk to the smart contracts you deployed in the previous 30 repositories.

## Features

-   **Connect Wallet**: Handling MetaMask connection states.
-   **Read Contract**: Fetching state variables (e.g., `balanceOf`).
-   **Write Contract**: Sending transactions (e.g., `transfer`).
-   **Event Listening**: Updating the UI when the blockchain updates.

## Structure

-   `/contracts`: The Solidity code (Backend).
-   `/frontend`: The React app (Frontend).

## Usage

```bash
# 1. Install & Deploy Contract
cd root
npm install
npx hardhat node                 # Terminal 1: Start local blockchain
npx hardhat run deploy.js --network localhost  # Terminal 2: Deploy

# 2. Start Frontend
cd frontend
npm install
npm start                        # Opens http://localhost:3000
