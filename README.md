# BTCFlashLoan

BTCFlashLoan is a cross-chain AMM liquidity pool for Bitcoin flash loans on Stacks blockchain. It enables instant, uncollateralized Bitcoin loans through AMM-style liquidity pools with cross-chain capabilities.

## Features

- **Flash Loans**: Instant, uncollateralized Bitcoin loans with atomic execution
- **AMM Liquidity Pools**: Automated market maker style liquidity provision
- **Cross-Chain Integration**: Support for cross-chain bridge protocols
- **LP Tokens**: Fungible tokens representing liquidity provider shares
- **Fee Collection**: 0.3% flash loan fee automatically collected
- **Emergency Controls**: Owner-controlled pause/unpause functionality
- **Loan Safety**: Maximum 80% of pool liquidity can be borrowed at once

## Technical Specifications

- **Blockchain**: Stacks
- **Language**: Clarity
- **Token Standard**: SIP-010 (Fungible Token)
- **Flash Loan Fee**: 0.3% (30 basis points)
- **Maximum Loan Ratio**: 80% of total pool liquidity
- **Minimum Liquidity**: 0.01 BTC (1,000,000 satoshis)

## Installation

### Prerequisites

- [Clarinet](https://github.com/hirosystems/clarinet) - Clarity development environment
- [Node.js](https://nodejs.org/) (v16 or higher)
- [Git](https://git-scm.com/)

### Setup

1. Clone the repository:
```bash
git clone <repository-url>
cd BTCFlashLoan
```

2. Install dependencies:
```bash
cd BTCFlashLoan_contract
npm install
```

3. Run tests:
```bash
npm test
```

## Usage Examples

### Adding Liquidity

```clarity
;; Add 1 BTC (100,000,000 satoshis) to the liquidity pool
(contract-call? .BTCFlashLoan add-liquidity u100000000)
```

### Removing Liquidity

```clarity
;; Remove liquidity by burning 50,000,000 LP tokens
(contract-call? .BTCFlashLoan remove-liquidity u50000000)
```

### Flash Loan

```clarity
;; Execute a flash loan of 0.5 BTC with callback contract
(contract-call? .BTCFlashLoan flash-loan u50000000 'SP1234567890.my-flash-loan-callback)
```

### Implementing Flash Loan Callback

```clarity
;; Example callback contract implementation
(impl-trait .BTCFlashLoan.flash-loan-callback)

(define-public (execute-flash-loan (amount uint) (fee uint) (borrower principal))
  (begin
    ;; Your arbitrage/trading logic here
    ;; Must ensure sufficient balance for repayment (amount + fee)
    (ok true)
  )
)
```

## Contract Functions Documentation

### Public Functions

#### `add-liquidity (amount uint)`
Adds liquidity to the pool and mints LP tokens to the caller.
- **Parameters**: `amount` - Amount of BTC to deposit (in satoshis)
- **Returns**: Number of LP tokens minted
- **Requirements**: Amount must be greater than 0, pool must not be paused

#### `remove-liquidity (lp-tokens uint)`
Burns LP tokens and returns proportional BTC to the caller.
- **Parameters**: `lp-tokens` - Number of LP tokens to burn
- **Returns**: Amount of BTC returned (in satoshis)
- **Requirements**: Caller must own sufficient LP tokens

#### `flash-loan (amount uint) (callback-contract <flash-loan-callback>)`
Executes a flash loan with atomic repayment verification.
- **Parameters**:
  - `amount` - Loan amount (in satoshis)
  - `callback-contract` - Contract implementing flash-loan-callback trait
- **Returns**: Success boolean
- **Requirements**: Amount within limits, no active loan, callback must succeed

#### `register-bridge (bridge-contract principal)`
Registers a cross-chain bridge contract (owner only).
- **Parameters**: `bridge-contract` - Principal of bridge contract
- **Returns**: Success boolean
- **Requirements**: Caller must be contract owner

#### `pause-pool()` / `unpause-pool()`
Emergency controls to pause/unpause pool operations (owner only).
- **Returns**: Success boolean
- **Requirements**: Caller must be contract owner

### Read-Only Functions

#### `get-pool-info()`
Returns comprehensive pool statistics.
- **Returns**:
  - `total-liquidity` - Total BTC in pool
  - `total-loans` - Number of flash loans executed
  - `total-fees` - Total fees collected
  - `pool-paused` - Pool pause status
  - `lp-token-supply` - Total LP tokens in circulation

#### `calculate-flash-loan-fee (amount uint)`
Calculates the fee for a given flash loan amount.
- **Parameters**: `amount` - Loan amount
- **Returns**: Fee amount (0.3% of loan)

#### `get-lp-balance (user principal)`
Gets LP token balance for a user.
- **Parameters**: `user` - User's principal
- **Returns**: LP token balance

#### `get-active-loan (user principal)`
Checks if user has an active flash loan.
- **Parameters**: `user` - User's principal
- **Returns**: Loan details or none

#### `get-max-loan-amount()`
Returns the maximum available loan amount (80% of pool).
- **Returns**: Maximum loan amount in satoshis

#### `is-bridge-registered (bridge principal)`
Checks if a bridge contract is registered.
- **Parameters**: `bridge` - Bridge contract principal
- **Returns**: Registration status boolean

## Deployment Guide

### Local Development

1. Start Clarinet console:
```bash
clarinet console
```

2. Deploy the contract:
```clarity
::deploy_contract BTCFlashLoan ./contracts/BTCFlashLoan.clar
```

### Testnet Deployment

1. Configure your deployment account in `Clarinet.toml`
2. Deploy to testnet:
```bash
clarinet deployments apply --devnet
```

### Mainnet Deployment

1. Update network configuration for mainnet
2. Deploy with proper security reviews:
```bash
clarinet deployments apply --mainnet
```

## Security Notes

### Flash Loan Security

- **Atomic Execution**: All flash loans must be repaid within the same transaction
- **Reentrancy Protection**: Active loan tracking prevents multiple concurrent loans
- **Callback Validation**: Callback contracts must implement the required trait
- **Amount Limits**: Maximum 80% of pool liquidity can be borrowed

### Access Controls

- **Owner Functions**: Only contract owner can pause/unpause and register bridges
- **Emergency Pause**: Pool can be paused to prevent operations during emergencies
- **Bridge Registration**: Cross-chain bridges must be explicitly registered

### Known Limitations

- **Wrapped BTC**: Current implementation uses STX as placeholder for wrapped BTC
- **Oracle Dependency**: Cross-chain operations may require price oracles
- **Bridge Trust**: Cross-chain bridges require careful security evaluation

### Recommended Security Practices

1. **Thorough Testing**: Comprehensive test coverage for all functions
2. **Formal Verification**: Consider formal verification for critical paths
3. **Code Audits**: Professional security audits before mainnet deployment
4. **Gradual Rollout**: Start with lower liquidity limits and increase gradually
5. **Monitoring**: Implement real-time monitoring for unusual activity

## Error Codes

- `ERR-UNAUTHORIZED (401)`: Caller lacks required permissions
- `ERR-INSUFFICIENT-LIQUIDITY (402)`: Not enough liquidity for operation
- `ERR-LOAN-NOT-REPAID (403)`: Flash loan repayment failed
- `ERR-INVALID-AMOUNT (404)`: Invalid amount parameter
- `ERR-POOL-PAUSED (405)`: Pool operations are paused
- `ERR-SLIPPAGE-TOO-HIGH (406)`: Price slippage exceeds limits
- `ERR-CALLBACK-FAILED (407)`: Flash loan callback execution failed

## Contributing

1. Fork the repository
2. Create a feature branch
3. Write comprehensive tests
4. Submit a pull request with detailed description

## License

This project is licensed under the ISC License.

## Disclaimer

This smart contract is provided as-is for educational and development purposes. It has not been audited and should not be used in production without proper security reviews. Users should understand the risks involved with flash loans and DeFi protocols.