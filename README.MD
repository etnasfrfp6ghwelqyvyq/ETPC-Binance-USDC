ETPC – Binance USDC Verification System

<p align="center">
  <strong>Ethereum Mainnet | USDC ERC-20 | Blockchain Verification</strong>
</p>"Network" (https://img.shields.io/badge/Network-Ethereum_Mainnet-blue)
"Asset" (https://img.shields.io/badge/Asset-USDC-2775CA)
"Standard" (https://img.shields.io/badge/Standard-ERC--20-green)
"Python" (https://img.shields.io/badge/Python-3.11%2B-yellow)
"GitHub Actions" (https://img.shields.io/badge/GitHub-Actions-black)
"Verification" (https://img.shields.io/badge/Mode-Read--Only-orange)

1. Project Overview

ETPC USDC Verification System is a blockchain verification project designed to inspect Ethereum transactions involving USD Coin (USDC).

The system provides:

- Ethereum transaction verification.
- ERC-20 Transfer event inspection.
- Sender and recipient address verification.
- USDC contract verification.
- Transaction amount validation.
- Automated verification reports.
- GitHub Actions integration.
- Supporting documentation for Binance compliance review.

Important: This project performs read-only blockchain verification. It does not transfer assets or submit requests to Binance automatically.

2. Transaction Configuration

Parameter| Value
Network| Ethereum Mainnet
Chain ID| 1
Asset| USD Coin (USDC)
Token Standard| ERC-20
Token Decimals| 6
Amount| 280,328.2615 USDC

Token Contract

0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48

Source Wallet

0x6aAFF8af0ae8017725312C388bA3745dfE91185B

Destination Wallet

0x4B156e0D4dA496F866DC15cF125B0F98eda4644e

Transaction Hash

0xfcbee39903b3c4c8529ce8ec3d343bb6ca2b40bd28afe0a70fdeec1aa654ae9f

Transaction status: Pending independent on-chain verification.

3. System Architecture

ETPC USDC SYSTEM
       |
       v
Ethereum Mainnet
       |
       v
Transaction Hash
       |
       v
Ethereum JSON-RPC
       |
       v
Transaction & Receipt
       |
       v
ERC-20 Transfer Event
       |
       v
Address / Amount Validation
       |
       v
Verification Engine
       |
       v
JSON + Markdown Report
       |
       v
Binance Support Submission

4. Repository Structure

ETPC-Binance-USDC/
│
├── README.md
│
├── config/
│   └── transaction.json
│
├── src/
│   ├── verify_usdc.py
│   └── etherscan_client.py
│
├── reports/
│   └── verification-report.md
│
├── .github/
│   ├── workflows/
│   │   └── verify.yml
│   │
│   └── ISSUE_TEMPLATE/
│       └── binance-support.yml
│
├── BINANCE_SUPPORT_MESSAGE.md
├── requirements.txt
└── .gitignore

5. Installation

Requirements:

- Python 3.11 or higher
- Git
- GitHub Repository
- Ethereum Mainnet JSON-RPC endpoint

Install dependencies:

python -m pip install -r requirements.txt

Configure the Ethereum RPC endpoint:

Linux / macOS:

export ETH_RPC_URL="YOUR_ETHEREUM_RPC_URL"

Windows PowerShell:

$env:ETH_RPC_URL="YOUR_ETHEREUM_RPC_URL"

Never commit RPC credentials or API secrets to a public repository.

6. Run Verification

Execute:

python src/verify_usdc.py

The verification engine checks:

1. Ethereum chain ID.
2. Transaction existence.
3. Transaction receipt.
4. Sender address.
5. Successful execution status.
6. USDC token contract.
7. ERC-20 Transfer event.
8. Recipient address.
9. Exact token amount.

7. Verification Results

Possible system statuses:

Status| Meaning
VERIFIED_MATCH| All implemented checks match
MISMATCH_OR_INCOMPLETE| One or more checks failed
NOT_VERIFIED| Verification has not been completed

A "VERIFIED_MATCH" result confirms the implemented on-chain checks only. It does not establish beneficial ownership, source of funds, or Binance account crediting.

8. Automated GitHub Actions

The project supports manual verification through GitHub Actions.

Setup:

1. Open Repository Settings.
2. Select Secrets and variables.
3. Select Actions.
4. Add "ETH_RPC_URL".
5. Open the Actions tab.
6. Run "Verify USDC transaction".

The workflow generates:

reports/
├── verification-result.json
└── verification-report.md

9. Binance Compliance Documentation

Supporting documents:

- Transaction Hash.
- Sender wallet.
- Recipient wallet.
- USDC token contract.
- Blockchain transaction receipt.
- ERC-20 Transfer event.
- Verification report.
- Source-of-funds evidence, if requested.
- Wallet ownership evidence, if requested.

Official Binance Support:

https://www.binance.com/en/chat

This repository does not have permission to access Binance accounts or automatically submit compliance requests.

10. Security Policy

- Never publish private keys.
- Never publish seed phrases.
- Never store Binance passwords.
- Never commit confidential identity documents.
- Use private repositories for sensitive transaction records.
- Use read-only RPC access for verification.

11. Project Information

Organization: ETPC
Project: Binance USDC Verification System
Network: Ethereum Mainnet
Asset: USDC
Technology: Python / JSON-RPC / GitHub Actions
Purpose: Digital Asset Transaction Verification

---

Disclaimer

This software is an independent verification utility.

It is not affiliated with, endorsed by, or operated by Binance, Circle, or Ethereum Foundation.

All transaction information must be independently verified against the blockchain before being submitted as evidence.

ETPC – DIGITAL ASSET VERIFICATION SYSTEM
