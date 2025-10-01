# Fennel Blockchain API

The Fennel API provides comprehensive blockchain interaction capabilities for the Fennel network. These endpoints handle account management, token transfers, signal messaging, and blockchain state queries.

## Overview

The Fennel endpoints allow users to:
- Create and manage blockchain accounts
- Transfer FNL tokens between addresses
- Send and retrieve signals (messages) on the blockchain
- Calculate transaction fees dynamically
- Manage unsynced transactions
- Search and filter signals by content
- Perform batch signal operations
- Export account data for backup and migration

## Available Endpoints

### Account Management
- **[Create Account](Create-Account)** - Create a new blockchain account
- **[Get Address](Get-Address)** - Get your blockchain address
- **[Get Account Balance](Get-Account-Balance)** - Check your FNL token balance

### Token Operations
- **[Get Fee For Transfer Token](Get-Fee-For-Transfer-Token)** - Calculate transfer fees
- **[Transfer Token](Transfer-Token)** - Send FNL tokens to another address

### Signal Operations
- **[Get Fee For New Signal](Get-Fee-For-New-Signal)** - Calculate signal sending fees
- **[Send New Signal](Send-New-Signal)** - Send a message to the blockchain
- **[Get Signals](Get-Signals)** - Retrieve blockchain messages with filtering
- **[Get Unsynced Signals](Get-Unsynced-Signals)** - Get failed/pending signals
- **[Sync Signal](Sync-Signal)** - Retry sending unsynced signals
- **[Confirm Signal](Confirm-Signal)** - Acknowledge receipt of a message

### Advanced Signal Operations
- **[Search Signals](Search-Signals)** - Search signals by content with filtering
- **[Get Signal by ID](Get-Signal-by-ID)** - Retrieve a specific signal by its ID
- **[Get Signals in Range](Get-Signals-in-Range)** - Get signals within an ID range
- **[Get Fee For Send Signal List](Get-Fee-For-Send-Signal-List)** - Calculate fees for multiple signals
- **[Send Signal List](Send-Signal-List)** - Send multiple signals in a batch

### Account Data Management
- **[Download Account as JSON](Download-Account-as-JSON)** - Export complete account data

### Analytics & Monitoring
- **[Get Fee History](Get-Fee-History)** - Historical transaction fee data
- **[Healthcheck](healthcheck)** - Check subservice connectivity

## Authentication

All Fennel endpoints (except healthcheck) require Knox token authentication:

```
Authorization: Token your_auth_token_here
```

## Prerequisites

Most Fennel endpoints require:
1. **User Registration**: Create account via `/v1/auth/register/`
2. **Authentication**: Login via `/v1/auth/login/` to get token
3. **Blockchain Account**: Create via `/v1/fennel/create_account/`

## Usage Flow

### 1. Initial Setup
```bash
# Register and login
curl -X POST https://fennel.network/api/v1/auth/register/ \
  -d '{"username":"user","email":"user@example.com","password":"pass"}'

curl -X POST https://fennel.network/api/v1/auth/login/ \
  -d '{"username":"user","password":"pass"}'

# Create blockchain account
curl -X POST https://fennel.network/api/v1/fennel/create_account/ \
  -H "Authorization: Token your_token"
```

### 2. Basic Operations
```bash
# Get your address and balance
curl -X POST https://fennel.network/api/v1/fennel/get_address/ \
  -H "Authorization: Token your_token"

curl -X POST https://fennel.network/api/v1/fennel/get_account_balance/ \
  -H "Authorization: Token your_token"
```

### 3. Send Messages
```bash
# Check fee and send signal
curl -X POST https://fennel.network/api/v1/fennel/get_fee_for_new_signal/ \
  -H "Authorization: Token your_token" \
  -d '{"signal":"Hello Fennel!"}'

curl -X POST https://fennel.network/api/v1/fennel/send_new_signal/ \
  -H "Authorization: Token your_token" \
  -d '{"signal":"Hello Fennel!"}'
```

## Token Economics

- **Base Unit**: 1 FNL = 1,000,000,000,000 planck (smallest unit)
- **Transaction Fees**: Dynamically calculated based on network conditions
- **Balance Requirements**: Must cover amount + fees for successful transactions

## Dependencies

The Fennel endpoints rely on:
- **Knox Authentication**: For secure API access
- **Fennel Subservice**: For blockchain operations
- **PostgreSQL Database**: For signal and transaction storage
- **Fennel Blockchain**: For on-chain state and transactions
