# Installation & Setup

### Prerequisites

#### System Requirements

* Node.js (version 16 or higher)
* Yarn package manager
* Python 3.8 or higher for CLI tools
* Access to Midnight Testnet environment
* Access to Cardano Preprod testnet
* Sufficient test tokens for gas fees on both networks

#### Network Access

* Midnight Testnet credentials and endpoint configuration
* Cardano Preprod network access with funded test wallet
* Network connectivity to bridge relay services

#### Installation Procedure

#### Dependency Installation

```bash
# Clone the repository
git clone <https://github.com/Trivolve-Tech/cardano-midnight-zk-bridge>
cd cardano-midnight-zk-bridge

# Install project dependencies
yarn install

```

#### Contract Compilation

```bash
# Navigate to contract directory
cd contract

# Build Midnight contracts
yarn build

# Generate compact contract representation
yarn compact

# Return to project root
cd ..

```

#### Environment Configuration

#### User Configuration

```bash
# Navigate to CLI interface
cd contract-cli

# Start user interface for testnet operations
yarn testnet-remote

```

#### Operator Node Configuration

```bash
# Navigate to CLI interface
cd contract-cli

# Start operator node for testnet operations
yarn testnet-remote-operator

```

#### Configuration Files

* `config/testnet.json`: Testnet environment settings
* `config/wallet.json`: Wallet configuration and credentials
* `config/bridge.json`: Bridge operation parameters
