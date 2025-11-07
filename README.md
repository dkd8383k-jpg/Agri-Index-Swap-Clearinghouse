# Agri-Index-Swap-Clearinghouse

Central clearing for bilateral swaps on weather and crop indices.

## Overview

The Agri-Index-Swap-Clearinghouse is a blockchain-based clearing system designed to facilitate bilateral swaps on agricultural indices, including weather patterns and crop yields. This system provides a trustless, transparent, and efficient mechanism for managing agricultural risk through derivative instruments.

## Features

### Swap Matcher Contract
- **Quote RFQ (Request for Quote)**: Enables participants to request quotes for swap agreements
- **Matching Engine**: Automatically matches counterparties based on their swap requirements
- **Novation to Clearing Pool**: Transfers matched swaps to a centralized clearing pool for settlement

### Margin Clearing Contract
- **Initial Margin Management**: Calculates and manages initial margin requirements for open positions
- **Variation Margin**: Handles daily mark-to-market adjustments
- **Price Oracle Integration**: Connects to reliable price feeds for accurate index valuation
- **Liquidation Mechanism**: Automatically liquidates positions that fall below maintenance margin requirements

## Smart Contracts

This project includes two primary smart contracts:

1. **swap-matcher.clar**: Handles the quote request, matching, and novation processes
2. **margin-clearing.clar**: Manages margin requirements, oracle price feeds, and liquidation events

## Use Cases

- **Weather Derivatives**: Hedge against adverse weather conditions affecting crop yields
- **Crop Index Swaps**: Trade based on agricultural commodity price indices
- **Risk Management**: Farmers and agribusinesses can transfer risk to willing counterparties
- **Price Discovery**: Market-driven pricing for agricultural risk instruments

## Technology Stack

- **Blockchain**: Stacks blockchain
- **Smart Contract Language**: Clarity
- **Development Tool**: Clarinet

## Getting Started

### Prerequisites

- [Clarinet](https://github.com/hirosystems/clarinet) installed
- Basic understanding of Clarity smart contracts
- Node.js (for testing)

### Installation

```bash
# Clone the repository
git clone https://github.com/dkd8383k-jpg/Agri-Index-Swap-Clearinghouse.git

# Navigate to project directory
cd Agri-Index-Swap-Clearinghouse

# Check contract syntax
clarinet check

# Run tests
clarinet test
```

### Development

```bash
# Create a new contract
clarinet contract new <contract-name>

# Check contracts
clarinet check

# Run console
clarinet console
```

## Architecture

### Swap Lifecycle

1. **Initiation**: Party A submits an RFQ for a swap on a specific agricultural index
2. **Matching**: The matching engine finds a suitable counterparty (Party B)
3. **Novation**: The bilateral swap is novated to the clearinghouse
4. **Margin Posting**: Both parties post initial margin
5. **Daily Settlement**: Variation margin is calculated and exchanged daily
6. **Termination**: Swap matures or is liquidated if margin requirements aren't met

### Margin Management

- Initial margin calculated based on volatility and notional value
- Variation margin calculated using oracle price feeds
- Automated liquidation when margin falls below maintenance threshold
- Transparent margin call notifications

## Security Considerations

- All margin calculations are auditable on-chain
- Oracle price feeds are verified and tamper-resistant
- Liquidation logic is deterministic and transparent
- No centralized custody of funds

## Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Open a pull request

## License

This project is open source and available under the MIT License.

## Contact

For questions or support, please open an issue in the GitHub repository.

## Disclaimer

This smart contract system is provided for educational and development purposes. Users should conduct thorough testing and auditing before deploying to production environments. Agricultural derivatives carry significant financial risk.
