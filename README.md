# Routineer: Cross-Chain Arbitrage Bot with MEV Protection

A sophisticated DeFi protocol for automated cross-chain arbitrage on the Stacks blockchain. Routineer enables capital-efficient arbitrage execution with built-in MEV (Miner Extractable Value) protection, flash loan integration, and multi-DEX routing capabilities.

## Overview

Routineer is a production-ready smart contract that revolutionizes arbitrage trading on Stacks by providing:

- **MEV Protection**: Signature-based execution with nonce verification prevents front-running attacks
- **Flash Loan Integration**: Execute arbitrage without upfront capital requirements
- **Multi-DEX Routing**: Support for up to 5-hop arbitrage paths across multiple decentralized exchanges
- **Performance Analytics**: Real-time route profitability tracking and optimization
- **Operator Reputation System**: Trust scoring mechanism for authorized bot operators
- **Capital Efficiency**: User deposit system for pre-funded, gas-efficient execution

## Key Features

### 1. MEV Protection Layer

Routineer implements a comprehensive MEV protection mechanism to ensure fair execution:

- **Signature Verification**: Each arbitrage execution requires a valid signature tied to operator nonce
- **Route Locking**: Configurable cooldown periods (10 blocks default) between route executions
- **Execution Hash Tracking**: Prevents replay attacks through unique transaction hashing
- **Deadline Enforcement**: Time-bound transactions prevent stale order execution

### 2. Flash Loan Arbitrage

Execute profitable arbitrage opportunities without holding capital:

```clarity
;; Execute flash loan arbitrage
(execute-flash-arbitrage 
    loan-id 
    token-principal 
    loan-amount 
    route-id 
    min-profit)
```

- **Fee Structure**: 0.3% flash loan fee (30 basis points)
- **Atomic Execution**: Borrow, execute, and repay in a single transaction
- **Automatic Validation**: Ensures profit covers loan repayment before completion

### 3. Multi-DEX Route Optimization

Support for complex arbitrage routes across multiple exchanges:

- **Dynamic Route Registration**: Admin-controlled route configuration
- **Path Validation**: Automatic circular arbitrage detection
- **Liquidity Checks**: DEX liquidity threshold enforcement
- **Performance Metrics**: Track success rates and average profits per route

### 4. Operator Authorization System

Decentralized operator management with reputation scoring:

- **Authorized Operators**: Only pre-approved addresses can execute arbitrage
- **Nonce Management**: Sequential nonce tracking prevents replay attacks
- **Reputation Scoring**: Performance-based trust metrics (0-100 scale)
- **Execution Statistics**: Track total executions and cumulative profits

## Architecture

### Core Components

#### DEX Registry
Manages supported decentralized exchanges with configurable parameters:
- DEX contract principal mapping
- Fee structure (in basis points)
- Liquidity thresholds
- Enable/disable status per DEX

#### Route Management
Pre-computed arbitrage routes with validation:
- Token path (up to 5 tokens)
- DEX path (corresponding DEX for each swap)
- Minimum profit thresholds
- Maximum trade amounts
- Success tracking

#### Balance Management
Gas-efficient user deposit system:
- Pre-fund execution capital
- Avoid repeated token transfers
- Instant withdrawals
- Per-token balance tracking

### Security Model

**Access Control Layers:**
1. **Contract Owner**: Full administrative control
2. **Authorized Operators**: Execute arbitrage with verified signatures
3. **Users**: Deposit/withdraw funds, view analytics

**Protection Mechanisms:**
- Emergency pause functionality
- Input validation on all parameters
- Slippage protection (5% maximum default)
- Flash loan attack prevention
- Integer overflow/underflow protection

## Usage Guide

### For Protocol Administrators

#### Register a DEX

```clarity
(register-dex 
    u1                          ;; dex-id
    'SP2C2YFP12AJZB4MABJBAJ55XECVS7E4PMMZ89YZR.dex-contract  ;; dex-contract
    u30                         ;; fee-bps (0.3%)
    u1000000)                   ;; liquidity-threshold
```

#### Register an Arbitrage Route

```clarity
(register-route
    u1                          ;; route-id
    (list token-a token-b token-c)  ;; token-path
    (list u1 u2)                ;; dex-path
    u100                        ;; min-profit-bps (1%)
    u1000000)                   ;; max-amount
```

#### Authorize an Operator

```clarity
(authorize-operator 'SP2C2YFP12AJZB4MABJBAJ55XECVS7E4PMMZ89YZR.operator)
```

### For Operators

#### Execute Standard Arbitrage

```clarity
(execute-arbitrage
    u1                          ;; route-id
    u500000                     ;; input-amount
    u505000                     ;; min-output-amount (1% profit)
    u150                        ;; deadline (block height)
    u0                          ;; nonce
    0x1234...)                  ;; signature
```

#### Execute Flash Loan Arbitrage

```clarity
(execute-flash-arbitrage
    u1                          ;; loan-id
    token-principal             ;; token
    u1000000                    ;; loan-amount
    u1                          ;; route-id
    u10000)                     ;; min-profit
```

#### Batch Execute Multiple Routes

```clarity
(batch-execute-arbitrage
    (list u1 u2 u3)             ;; route-ids
    (list u500000 u600000 u700000)  ;; input-amounts
    (list u505000 u606000 u707000)  ;; min-outputs
    u150)                       ;; deadline
```

### For Users

#### Deposit Tokens

```clarity
(deposit-token 
    'SP2C2YFP12AJZB4MABJBAJ55XECVS7E4PMMZ89YZR.token-contract
    u1000000)
```

#### Withdraw Tokens

```clarity
(withdraw-token 
    'SP2C2YFP12AJZB4MABJBAJ55XECVS7E4PMMZ89YZR.token-contract
    u500000)
```

## Read-Only Functions

### Protocol Analytics

#### Get Protocol Statistics

```clarity
(get-protocol-stats)
```

Returns:
- Total trading volume
- Total profit generated
- Number of arbitrage executions
- Current protocol fee
- Pause status
- MEV protection status

#### Get Route Information

```clarity
(get-route-info u1)  ;; route-id
```

Returns complete route configuration including token path, DEX path, and execution history.

#### Get Route Metrics

```clarity
(get-route-metrics u1)  ;; route-id
```

Returns performance analytics:
- Total executions
- Successful executions
- Total profit
- Average profit in basis points
- Last execution profit

#### Simulate Arbitrage

```clarity
(simulate-arbitrage u1 u500000)  ;; route-id, input-amount
```

Estimates potential profit without executing the trade.

#### Check Route Profitability

```clarity
(is-route-profitable u1 u500000 u1000000)  ;; route-id, input-amount, current-price
```

Returns boolean indicating if route is currently profitable.

### Operator Information

```clarity
(get-operator-info 'SP2C2YFP12AJZB4MABJBAJ55XECVS7E4PMMZ89YZR.operator)
```

Returns operator authorization status, nonce, execution stats, and reputation score.

### User Balances

```clarity
(get-user-balance 
    'SP2C2YFP12AJZB4MABJBAJ55XECVS7E4PMMZ89YZR.user
    'SP2C2YFP12AJZB4MABJBAJ55XECVS7E4PMMZ89YZR.token)
```

### Flash Loan Information

```clarity
(calculate-flash-loan-cost u1000000)  ;; loan-amount
```

Returns loan amount, fee, and total repayment required.

## Economic Model

### Fee Structure

**Protocol Fee:**
- Default: 0.25% (25 basis points)
- Range: 0% - 5% (configurable by admin)
- Applied to net arbitrage profits

**Flash Loan Fee:**
- Fixed: 0.3% (30 basis points)
- Applied to borrowed amount
- Must be repaid in same transaction

**Minimum Profit Threshold:**
- Default: 1% (100 basis points)
- Ensures execution costs are covered
- Configurable per route

### Slippage Protection

- Maximum slippage: 5% (500 basis points)
- Enforced at execution time
- Prevents sandwich attacks

## Security Considerations

### Audit Status

This contract demonstrates production-ready patterns but should undergo professional security audit before mainnet deployment.

### Known Limitations

1. **DEX Integration**: Current implementation uses simulated DEX calls. Production deployment requires integration with actual DEX contracts (Arkadiko, Alex, Velar, etc.)

2. **Price Oracle**: Uses cached price data. Consider integrating with established oracle solutions (Redstone, Pyth) for production use.

3. **Gas Optimization**: Batch operations can be further optimized for specific use cases.

### Best Practices

**For Operators:**
- Always use unique nonces for MEV protection
- Set appropriate deadline values (5-10 blocks ahead)
- Monitor route performance metrics
- Start with small amounts for new routes

**For Administrators:**
- Regularly review and update DEX liquidity thresholds
- Monitor operator reputation scores
- Adjust protocol fees based on market conditions
- Keep emergency pause readily available

**For Users:**
- Only deposit amounts you intend to use for arbitrage
- Withdraw profits regularly
- Monitor your balance before operations

## Constants Reference

| Constant | Value | Description |
|----------|-------|-------------|
| MAX_ROUTE_HOPS | 5 | Maximum number of swaps in a route |
| MIN_PROFIT_THRESHOLD | 100 | Minimum profit in basis points (1%) |
| MAX_SLIPPAGE | 500 | Maximum allowed slippage (5%) |
| FLASH_LOAN_FEE | 30 | Flash loan fee in basis points (0.3%) |
| MEV_PROTECTION_WINDOW | 10 | Blocks between route executions |
| BASIS_POINTS | 10000 | Base unit for percentage calculations |

## Integration Examples

### Off-Chain Bot Integration

```javascript
// Pseudocode for arbitrage bot
async function scanForOpportunities() {
    const routes = await getActiveRoutes();
    
    for (const route of routes) {
        const profit = await contract.simulateArbitrage(route.id, inputAmount);
        
        if (profit > minProfitThreshold) {
            const signature = await signExecution(route.id, nonce);
            await contract.executeArbitrage(
                route.id,
                inputAmount,
                minOutput,
                deadline,
                nonce,
                signature
            );
        }
    }
}
```

### Price Monitoring

```javascript
// Monitor price differentials across DEXes
async function monitorPrices() {
    const dexes = await getAllDexes();
    const priceMap = {};
    
    for (const dex of dexes) {
        priceMap[dex.id] = await fetchPrice(dex.contract, tokenPair);
    }
    
    // Identify arbitrage opportunities
    const opportunities = findArbitrage(priceMap);
}
```

## Governance

### Admin Functions

| Function | Access | Description |
|----------|--------|-------------|
| register-dex | Owner | Add new DEX to registry |
| toggle-dex | Owner | Enable/disable DEX |
| register-route | Owner | Create new arbitrage route |
| authorize-operator | Owner | Grant operator privileges |
| revoke-operator | Owner | Remove operator privileges |
| set-contract-paused | Owner | Emergency pause/unpause |
| set-protocol-fee | Owner | Adjust protocol fee (max 5%) |

## Roadmap

### Future Enhancements

**V2 Features:**
- Automated route discovery algorithm
- Multi-chain bridge integration
- Dynamic fee adjustment based on gas costs
- Governance token for protocol decisions
- Advanced MEV strategies (backrunning, sandwich protection)

**Optimization Targets:**
- Reduced gas costs for batch operations
- Improved route validation algorithms
- Enhanced price oracle integration
- Real-time liquidity monitoring

**Ecosystem Integration:**
- Native support for major Stacks DEXes
- Integration with Stacks DeFi aggregators
- Cross-chain bridge partnerships
- Institutional operator programs
