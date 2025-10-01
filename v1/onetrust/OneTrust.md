# OneTrust Integration API

The OneTrust Integration API provides advanced self-custodial account management using Shamir's Secret Sharing scheme. These endpoints enable users to create, manage, and recover blockchain accounts with enhanced security through distributed key management.

## Overview

The OneTrust endpoints allow users to:
- Create self-custodial accounts with distributed key management
- Reconstruct accounts from shards using Shamir's Secret Sharing
- Download complete account data for backup and migration
- Verify addresses from mnemonic phrases
- Implement enterprise-grade security for blockchain accounts

## Available Endpoints

### Account Creation & Management
- **[Create Self-Custodial Account](Create-Self-Custodial-Account)** - Create a new self-custodial account with shard distribution
- **[Reconstruct Self-Custodial Account](Reconstruct-Self-Custodial-Account)** - Reconstruct account mnemonic from shards
- **[Download Self-Custodial Account as JSON](Download-Self-Custodial-Account-as-JSON)** - Export complete account data
- **[Get Self-Custodial Account Address](Get-Self-Custodial-Account-Address)** - Get address from mnemonic phrase

## Authentication

All OneTrust endpoints require Knox token authentication:

```
Authorization: Token your_auth_token_here
```

## Prerequisites

OneTrust endpoints require:
1. **User Registration**: Create account via `/v1/auth/register/`
2. **Authentication**: Login via `/v1/auth/login/` to get token
3. **Self-Custodial Account**: Create via `/v1/onetrust/create_self_custodial_account/`

## Shamir's Secret Sharing

### Key Distribution Scheme
The OneTrust system uses Shamir's Secret Sharing with a 2-of-3 threshold:
- **Total Shards**: 3 shards are created from each mnemonic
- **Threshold**: Any 2 shards can reconstruct the original mnemonic
- **Security**: The complete mnemonic is never stored

### Shard Distribution
- **User Shard**: Returned to the user (must be stored securely)
- **Server Shard**: Stored in the database (middle shard)
- **Recovery Shard**: Returned to the user (backup shard)

### Cryptographic Implementation
- **Field Size**: Uses a large prime field (10^5) for mathematical operations
- **Random Coefficients**: Generates random coefficients for polynomial construction
- **Lagrange Interpolation**: Uses mathematical interpolation for secret reconstruction

## Usage Flow

### 1. Initial Setup
```bash
# Register and login
curl -X POST https://fennel.network/api/v1/auth/register/ \
  -d '{"username":"user","email":"user@example.com","password":"pass"}'

curl -X POST https://fennel.network/api/v1/auth/login/ \
  -d '{"username":"user","password":"pass"}'

# Create self-custodial account
curl -X POST https://fennel.network/api/v1/onetrust/create_self_custodial_account/ \
  -H "Authorization: Token your_token" \
  -d '{}'
```

### 2. Account Recovery
```bash
# Reconstruct account from shards
curl -X POST https://fennel.network/api/v1/onetrust/reconstruct_self_custodial_account/ \
  -H "Authorization: Token your_token" \
  -d '{"user_shard": "your_hex_encoded_shard"}'
```

### 3. Account Management
```bash
# Download complete account data
curl -X POST https://fennel.network/api/v1/onetrust/download_self_custodial_account_as_json/ \
  -H "Authorization: Token your_token" \
  -d '{"user_shard": "your_hex_encoded_shard"}'

# Get address from mnemonic
curl -X POST https://fennel.network/api/v1/onetrust/get_self_custodial_account_address/ \
  -H "Authorization: Token your_token" \
  -d '{"mnemonic": "your complete mnemonic phrase"}'
```

## Security Features

### Distributed Key Management
- **No Single Point of Failure**: No single entity has complete access to the mnemonic
- **Threshold Security**: Requires multiple shards for account reconstruction
- **Enhanced Security**: Provides enterprise-grade security for blockchain accounts

### Self-Custody
- **User Control**: Users maintain control over their key shards
- **Recovery Options**: Multiple ways to recover accounts
- **Backup Strategy**: Built-in backup through shard distribution

### Cryptographic Security
- **Shamir's Secret Sharing**: Industry-standard secret sharing scheme
- **Mathematical Security**: Based on polynomial interpolation mathematics
- **Secure Reconstruction**: Uses Lagrange interpolation for secret recovery

## Use Cases

### Enterprise Applications
- **Multi-Party Security**: Suitable for enterprise key management
- **Compliance**: Meets security requirements for sensitive applications
- **Audit Trail**: Provides clear audit trail for key operations

### High-Security Scenarios
- **Institutional Accounts**: Secure accounts for institutions and organizations
- **Regulatory Compliance**: Meets regulatory requirements for key management
- **Risk Mitigation**: Reduces risk through distributed key management

### Account Recovery
- **Disaster Recovery**: Recover accounts after system failures
- **Key Rotation**: Rotate keys while maintaining account continuity
- **Backup Verification**: Verify that backup procedures work correctly

## Integration Architecture

### Fennel Subservice Integration
- **Account Creation**: Uses Fennel subservice for mnemonic generation
- **Address Derivation**: Uses Fennel subservice for address generation
- **Account Data**: Retrieves account data from Fennel subservice

### Database Integration
- **UserKeys Model**: Stores account information and shards
- **Shard Storage**: Securely stores server shards
- **Account Metadata**: Stores address and public key information

### Security Layer
- **Authentication**: Knox token authentication for all endpoints
- **Authorization**: User-based access control
- **Rate Limiting**: API rate limiting for security

## Error Handling

### Common Error Scenarios
- **Invalid Shards**: Shard format or reconstruction errors
- **Missing Accounts**: User does not have a self-custodial account
- **Service Unavailability**: Fennel subservice connectivity issues
- **Authentication Errors**: Invalid or expired authentication tokens

### Error Response Format
All endpoints return consistent error responses:
- **401 Unauthorized**: Authentication required
- **400 Bad Request**: Invalid request parameters
- **404 Not Found**: Account or resource not found

## Best Practices

### Shard Management
- **Secure Storage**: Store shards in secure, encrypted locations
- **Backup Strategy**: Maintain multiple backups of shards
- **Access Control**: Limit access to shard storage

### Security
- **Shard Protection**: Protect shards from unauthorized access
- **Recovery Planning**: Plan for shard recovery scenarios
- **Regular Testing**: Regularly test reconstruction procedures

### Integration
- **Error Handling**: Implement comprehensive error handling
- **Service Monitoring**: Monitor Fennel subservice availability
- **Performance**: Consider rate limiting and performance optimization

## Comparison with Standard Accounts

| **Aspect** | **OneTrust Self-Custodial** | **Standard Fennel Account** |
|------------|----------------------------|----------------------------|
| **Key Management** | Shamir's Secret Sharing | Standard mnemonic |
| **Security** | Enhanced (distributed) | Standard |
| **Recovery** | Shard-based reconstruction | Standard mnemonic recovery |
| **Use Case** | High-security applications | General use |
| **Complexity** | Higher | Lower |
| **Backup** | Multiple shard backups | Single mnemonic backup |

## Dependencies

The OneTrust endpoints rely on:
- **Knox Authentication**: For secure API access
- **Fennel Subservice**: For blockchain operations and account management
- **PostgreSQL Database**: For shard storage and account metadata
- **Shamir's Secret Sharing**: For distributed key management
- **Fennel Blockchain**: For on-chain state and transactions

## Notes

- OneTrust provides enterprise-grade security for blockchain accounts
- Uses Shamir's Secret Sharing with 2-of-3 threshold for enhanced security
- Enables self-custody with distributed key management
- Suitable for high-security applications and institutional use
- Provides multiple recovery options through shard distribution
- Integrates seamlessly with the Fennel blockchain ecosystem
- Offers enhanced security compared to standard account management
- Requires careful shard management and backup procedures
- Designed for users who need maximum security for their blockchain accounts
