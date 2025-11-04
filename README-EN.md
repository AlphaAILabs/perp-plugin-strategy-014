# [014] Variational + Lighter Dual-Platform Hedging Strategy

**English** | [中文](README.md)

---

## Overview

**[014] Variational + Lighter** is AlphaLabs' advanced dual-platform hedging trading strategy plugin that implements intelligent hedging between Variational and Lighter perpetual futures platforms, capturing spread opportunities while maintaining position balance.

### Key Features

- **Dual-Platform Hedging**: Variational DEX + Lighter DEX synchronized trading
- **Maker-First Strategy**: Minimize trading fees
- **Smart Rebalancing System**: Real-time monitoring and automatic position correction
- **Order Splitting**: Automatically split large orders to comply with platform limits
- **Real-Time Risk Control**: Dynamic risk management based on volatility and margin ratios

---

## Strategy Mechanisms

### Opening Positions

1. **Variational Maker Limit Orders First**
   - Place Maker limit orders on Variational (better pricing)
   - Monitor order fill status

2. **Lighter Taker Immediate Hedge**
   - Immediately hedge with Taker market orders on Lighter after Variational fills
   - Minimize risk exposure time

3. **Auto Rebalancing**
   - Check position balance after all order monitoring completes
   - Execute rebalancing immediately when imbalance detected

### Closing Positions

1. **Lighter Maker Limit Orders First**
   - Place Maker limit orders on Lighter (lower fees)
   - Execute in rounds, closing partial positions each round

2. **Variational Taker Immediate Hedge**
   - Immediately hedge with Taker market orders on Variational after Lighter fills
   - Supports order splitting for large orders

3. **Rebalancing Fallback**
   - Check positions after each closing round
   - Handle hedge failures or partial fills

---

## Risk Control System

### Margin Monitoring

- **IM (Initial Margin)**: Initial margin ratio
- **MM (Maintenance Margin)**: Maintenance margin ratio
- Real-time monitoring of margin usage on both platforms
- Reject opening when margin insufficient

### Position Balance Check

- Check Variational and Lighter position consistency each strategy loop
- Allowed error: 0.0001
- Immediate rebalancing when imbalance detected (max 5 retries)

---

## Quick Start

### Prerequisites

1. **Chrome Browser**: Version 109+
2. **AlphaLabs Account**: Register at [alphalabs.app](https://alphalabs.app)
3. **Variational Account**:
   - Account created with API Token
   - Sufficient USDC balance
4. **Lighter Account**:
   - StarkNet wallet private key
   - Account Index and API Key Index
   - Signer Service URL configured
5. **AlphaLabs Signer Manager**: Installed and running (for Lighter signing)

### Installation Steps

1. Download and extract plugin package
2. Open Chrome and navigate to `chrome://extensions/`
3. Enable "Developer mode"
4. Click "Load unpacked" and select plugin directory
5. Click plugin icon to open control panel

### API Key Configuration

#### Variational API Setup
1. Go to API Keys page
2. Enter Variational Token
3. Save configuration

#### Lighter API Setup
1. Enter Lighter Private Key (StarkNet wallet private key)
2. Enter Account Index
3. Enter API Key Index
4. Configure Signer Service URL (default filled)
5. Save configuration

### Strategy Parameter Configuration

Go to Strategy Settings page and configure:

#### Basic Parameters
- **TOKEN1**: First trading contract (e.g., BTC)
- **TOKEN2**: Second trading contract (e.g., ETH)
- **Order Size**: Min/max order quantities

#### PNL Control
- **MIN_PNL_VARIATIONAL_PERCENT**: Variational PNL lower bound (e.g., -5%)
- **MAX_PNL_VARIATIONAL_PERCENT**: Variational PNL upper bound (e.g., 10%)
- **REQUIRED_PROFIT_RATE**: Target profit rate (e.g., 0%)

#### Volatility Thresholds
- **VOLATILITY_THRESHOLD_TOKEN1**: BTC volatility threshold (e.g., 0.1%)
- **VOLATILITY_THRESHOLD_TOKEN2**: ETH volatility threshold (e.g., 0.05%)

#### Execution Parameters
- **Strategy loop interval**: 30-60 seconds
- **Order monitoring timeout**: 60 seconds
- **Taker slippage**: 0.01%

---

## Usage Guide

### Starting Strategy

1. Ensure sufficient balance in both Variational and Lighter accounts
2. Verify API configuration is correct
3. Adjust strategy parameters (recommended to use defaults for first time)
4. Click "Start Strategy" button
5. Monitor Logs page for execution details

### Monitoring Operation

#### View Assets
- Assets page shows balances on both platforms
- Real-time IM/MM ratio updates
- Monitor available balance

#### View Positions
- Positions page shows current positions
- Separate displays for Variational and Lighter positions
- Includes quantity, value, avg entry price, current price, liquidation price

#### View Logs
- Logs page shows detailed execution logs
- Info: Normal operations (strategy loops, account updates)
- Success: Successful trades, closures completed
- Warning: Rebalancing needs, partial fills
- Error: Failed operations, API errors

### Stopping Strategy

1. Click "Stop Strategy" button
2. Strategy will:
   - Cancel all unfilled orders (Variational + Lighter)
   - Clear position data
   - Stop heartbeat validation
3. Wait for status to become "Stopped"

### Emergency Close

⚠️ **Use only in emergency situations**

1. Click "Emergency Close" button
2. System will:
   - Close all Variational and Lighter positions simultaneously
   - Use Taker market orders for fast execution
   - Execute split orders for each contract
3. Check remaining positions after completion

Note: Emergency close is **unavailable** during strategy execution, must stop strategy first.

---

## Key Parameter Explanation

### Understanding PNL Range

- **MIN_PNL and MAX_PNL define a "safe range"**
- **Within range**: Maintain positions, no closing
- **Outside range**: Trigger closing check (must also meet total profit conditions)

Example:
```
MIN_PNL = -5%, MAX_PNL = 10%

Scenario 1: Variational PNL = -3% (within range)
→ No closing trigger, continue holding

Scenario 2: Variational PNL = -7% (< -5%, below lower bound)
→ Trigger stop-loss check, close if total profit ≥ target×20%

Scenario 3: Variational PNL = 12% (> 10%, above upper bound)
→ Trigger take-profit check, close if total profit ≥ target×50%
```

### Volatility Threshold Purpose

- **Prevent frequent trading**: Don't consider closing during small price movements
- **Save fees**: Only execute closes during significant price changes
- **Improve strategy stability**: Avoid interference from minor fluctuations

### Force Close Timeout

- **Test environment**: 10-30 minutes (quick strategy validation)
- **Production environment**: Recommended 30-60 minutes

---

## Important Notes

### System Requirements

- **Continuous operation**: Don't close browser or sleep computer during strategy execution
- **Stable network**: Use stable network connection
- **Residential IP**: Recommended (avoid API restrictions from frequent IP changes)
- **Keep Chrome active**: Ensure Chrome isn't put to sleep by system


### Risk Management Recommendations

1. **Start small**: Recommended to test with minimum order sizes first
2. **Monitor IM/MM**: High margin ratios will reject opening
3. **Check logs**: Regularly review Logs to understand strategy execution
4. **Set reasonable PNL range**: Adjust stop-loss/take-profit parameters based on market volatility
5. **Sufficient balance**: Maintain adequate balance on both platforms to avoid liquidation

### Common Issues

#### Strategy Stuck in "Initializing"
- Check if API keys are correct
- View Logs for error messages
- Confirm both platform accounts have balance

#### Positions Data Not Updating
- Wait 2-6 seconds (blockchain confirmation time)
- Check network connection
- Refresh page to view again

#### Position Imbalance
- Strategy auto-rebalances, checks at end of each loop
- Rebalancing failures retry up to 5 times
- View Logs to understand rebalancing execution

#### Order Not Filling
- Maker orders monitored for max 60 seconds
- Auto-cancelled after timeout, re-placed next round
- Can adjust order size or slippage parameters

---

## Technical Architecture

### Core Components

- **Strategy Engine**: Main strategy loop (30-60 second intervals)
- **Variational Client**: RFQ quote system, WebSocket portfolio updates
- **Lighter Signer Client**: StarkNet order signing and execution
- **Lighter API Client**: Account queries and order book data
- **Heartbeat Worker**: Keep extension running and validate account status
- **Version Monitor**: Check for version updates every 5 minutes

## Security Features

### Data Protection
- Private keys stored in encrypted Chrome storage
- API tokens encrypted at rest
- No user data transmitted to third parties

### Error Handling
- Up to 5 retries for account info fetches
- Hedge failures don't interrupt monitoring flow
- Automatic retry for rebalancing failures

### Validation Mechanisms
- Heartbeat validation (verify account status using Variational address)
- Version monitoring (auto-stop strategy on version mismatch)
- API key validity checks
- Contract configuration validation

---

## Support

**Email**: contact@alphalabs.app
**Documentation**: https://docs.alphalabs.app/products/variational-lighter

---

## License

This software is licensed under the AlphaLabs Proprietary License Agreement. Authorized users only.

Unauthorized copying, modification, distribution, or reverse engineering is prohibited.

Copyright © 2025 AlphaLabs. All Rights Reserved.
