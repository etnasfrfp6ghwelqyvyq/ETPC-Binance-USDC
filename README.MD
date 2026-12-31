ETPC – Binance USDC Transaction Verification
A GitHub-ready, read-only Ethereum verification project. It checks a supplied transaction hash against an Ethereum JSON-RPC endpoint and produces a factual report for the user to submit to Binance Support.
This project does not transfer tokens, access Binance accounts, or submit support tickets automatically. It does not prove wallet ownership or source of funds.
Transaction currently configured
Network: Ethereum Mainnet (chain ID 1)
Token: USDC ERC-20
Token contract: 0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48
Claimed amount: 280328.2615 USDC
Claimed sender: 0x6aAFF8af0ae8017725312C388bA3745dfE91185B
Claimed recipient: 0x4B156e0D4dA496F866DC15cF125B0F98eda4644e
Transaction hash: 0xfcbee39903b3c4c8529ce8ec3d343bb6ca2b40bd28afe0a70fdeec1aa654ae9f
These are user-supplied claims until verified by the script.
Run locally
Create a private GitHub repository. Avoid publishing personal correspondence or documents publicly.
Install Python 3.11+ and dependencies:
python -m pip install -r requirements.txt
Set an Ethereum Mainnet JSON-RPC URL in the environment variable ETH_RPC_URL. Use a trusted RPC provider. Never put provider credentials in source code.
Run:
python src/verify_usdc.py
Review reports/verification-report.md and reports/verification-result.json. Only submit a report whose on-chain status is VERIFIED_MATCH after independently reviewing the evidence.
Run with GitHub Actions
Add repository secret ETH_RPC_URL under Settings → Secrets and variables → Actions.
Open Actions → Verify USDC transaction → Run workflow.
Download the generated usdc-verification-report artifact.
The workflow is manual only. It does not send anything to Binance.
Binance submission
Open Binance's official support page: https://www.binance.com/en/chat
Attach the generated report and relevant supporting records. Do not claim the transfer succeeded unless the report confirms the transaction receipt status and matching ERC-20 Transfer event. Binance may require proof of account ownership and source of funds separately.
Security
Never commit seed phrases, private keys, exchange passwords, API secrets, or identity documents.
Keep this repository private unless you intentionally want the transaction details public.
The verifier makes read-only JSON-RPC requests. It never signs or broadcasts transactions.
