# User Guide

### Overview

The Cardano-Midnight ZKBridge enables seamless transfer of Cardano Native Assets (CNTs) to the Midnight network as zero-knowledge assets (zkCNTs). This guide provides comprehensive instructions for bridging assets between the two blockchains.

### Prerequisites

#### System Requirements

* Node.js (version 16 or higher)
* Yarn package manager
* Git
* Access to Cardano Preprod testnet with test ADA
* Access to Midnight testnet environment

#### Repository Setup

```bash
# Clone the repository
git clone <https://github.com/Trivolve-Tech/cardano-midnight-zk-bridge.git>
cd cardano-midnight-zk-bridge

# Install dependencies
yarn install

# Build the contracts
cd contract
yarn build
yarn compact
cd ..

```

### Initialize the Bridge Environment

#### Start the User Interface

```bash
cd contract-cli
yarn testnet-remote

```

The system will present the main menu:

```
You can do one of the following:
  1. Create a bridge wallet
  2. Load a bridge wallet
  3. Exit

```

#### Create Bridge Wallet

Select option `1` to create a new bridge wallet:

```
[13:37:46.678] INFO (12857): bridge wallet seed stored locally.
Your Bridge Address: 4ded1d7f311a8697aa397d7f5668bfcf29466ffc34cc03ba25b963a47c7668a2

```

**Important**: Save your bridge address and ensure the seed phrase is securely stored. The bridge address is your identity for cross-chain operations.

### Start the Operator Node

In a new terminal window, start the operator node which handles proof generation and cross-chain communication:

```bash
cd cardano-midnight-zk-bridge/contract-cli
yarn testnet-remote-operator

```

The operator node will initialize and display:

```
(node:13482) [DEP0180] DeprecationWarning: fs.Stats constructor is deprecated.
Checking for unprocessed transactions...
[13:40:25.935] INFO (13482): Your wallet seed is: 5cc8bd27deb8faa78ab9cc4fe7c3ec5bf72d566c17fd5be593b5f4aebc750b15
[13:40:25.936] INFO (13482): Your wallet address is: mn_shield-addr_test1qhrsHoeuj38rxuczpgrcpnd7rep2mjnju6j5jgx342uzna7thu5qxqrfycanea86mjsxxqmfdbprdqda48f8d3972m7mmn2pno36d9qqaacdschaq
[13:40:25.937] INFO (13482): Your wallet balance is: 0
[13:40:25.937] INFO (13482): Waiting to receive tokens...

```

Wait for the operator to synchronize and display a balance. Once funded, it will deploy the counter contract:

```
[13:40:38.773] INFO (13482): Your wallet balance is: 1991288744
[13:40:38.789] INFO (13482): Deploying counter contract...
[13:41:03.041] INFO (13482): Deployed contract at address: 020951f80eedb06e892813213b2a51b47ba0fb5bb46d4ff22786d409df14bbceb3f9

```

**Note**: Keep the operator node running throughout the bridging process.

### Bridge Cardano Assets to Midnight

#### Initiate Asset Bridging

Return to the user interface terminal and select option `1` to bridge an asset:

```
You can do one of the following:
  1. Enter your asset id you want to bridge
  2. Enter your asset id you want to withdraw
  3. Manage your Bridge wallet

Which would you like to do? 1

```

#### Provide Asset Details

Enter the required information:

```
Enter your seedphrase: [Your Cardano wallet seed phrase holding the asset]
Enter your asset id you want to bridge: [Your Cardano Native Asset ID]

```

**Example Input:**

* Seedphrase: `wood bench lock genuine relief coral guard reunion follow radio jewel cereal actual erosion recall`
* Asset ID: `5066154a102ee037390c5236f78db23239b49c5748d3d349f3ccf0db5553458`

The system will process the transaction:

```
addr_test1wq94y5afgdew7hlg7k86qj6sq6zjvqzhpx67rytz8t8wsq45y6fs
Transaction 1f94ad1361f2107c7cdf008b657cf0d0dfc5cdb7b05b68823157bf5907632e confirmed at index 0

```

#### Monitor Operator Processing

Check the operator terminal for processing status:

```
Processing transaction: 1f94ad1361f2107c7cdf808b657cf61d04ffc5cdb7b05b68823157bf5907632e
0 INDEX
Waiting for 2 minutes before the next check...

```

### Verify and Prove zkAsset Ownership

#### List Bridged Assets

In the user interface, select option `1` to list your bridged assets:

```
You can do one of the following:
  1. List your bridged assets
  2. Prove zkAsset
  3. Exit

Which would you like to do? 1

```

The system displays asset information including:

* `policyID`: The Cardano policy ID of the bridged asset
* `assetID`: The complete asset identifier

#### Prove zkAsset Ownership

Select option `2` to prove ownership of your zkAsset:

```
Which would you like to do? 2

```

Provide the required credentials:

```
Enter your bridge secretkey: [Your bridge wallet secret key]
Enter your zkAsset address you want to prove: [zkAsset address from operator deployment]

```

**Example Input:**

* Bridge secretkey: `1d6e8eeec26a3a4ff3c9023331363d65d33c5ff94e7ae2df3e0266283943a12dd`
* zkAsset address: `020051f80eedbd9e892813213b2a51b47ba0fb5bb4644ff227864b90df14bbceb3f9`

#### Monitor Ownership Verification

The system will verify ownership:

```
[13:46:49.848] INFO (14197): Joined contract at address: 020051f80eedbdbe892813213b2a51bd7ba9fb5bb4644ff227864b99df14bbcebf9
[13:46:49.848] INFO (14197): Verifying ownership via challenge...
[13:47:21.281] INFO (14197): Ownership proven in tx 0000000036884046c62099eaafbe61e5d374918ae3azbb2d366bb19429eafd3@3b2cel0e (block 659983)
Proved ownership completed: 511747bf3ae812f181298c34dd416a8ebd709add82a94c0edd8ad7110846666c

```

### Withdraw Assets (Midnight to Cardano)

#### Initiate Withdrawal Process

To reverse the process and bring assets back to Cardano, select option `2` in the main menu:

```
You can do one of the following:
  1. Enter your asset id you want to bridge
  2. Enter your asset id you want to withdraw
  3. Manage your Bridge wallet

Which would you like to do? 2

```

#### Provide Withdrawal Details

Enter the required information for withdrawal:

```
Enter your seedphrase: [Your Cardano wallet seed phrase]
Enter your asset id you want to withdraw: [The asset ID to withdraw from Midnight]

```

The system will:

1. Burn the zkAsset on the Midnight network
2. Generate a zero-knowledge proof of burning
3. Submit the proof to the Cardano validator
4. Unlock the original Cardano Native Asset

### Troubleshooting

#### Common Issues and Solutions

**Transaction Timeouts**

* Ensure operator node is running and synchronized
* Verify sufficient testnet ADA for transaction fees
* Check network connectivity to both Cardano and Midnight testnets

**Asset Not Found**

* Confirm correct asset ID format
* Verify asset ownership in the provided wallet
* Check if asset is already locked in bridge contract

**Proof Generation Failures**

* Ensure operator node has sufficient balance
* Verify zkAsset address is correct
* Check bridge secret key matches the bridge wallet

**Operator Node Stuck**

* Restart the operator node if unresponsive
* Verify contract deployment completed successfully
* Check for error messages in operator logs

#### Log Interpretation

Understanding log messages:

* `Backend lag: 0, wallet lag: 0`: Systems synchronized
* `Processing transaction: [hash]`: Cross-chain operation in progress
* `Ownership proven in tx [hash]`: Successful zkAsset verification
* `Waiting for funds`: Operator requires funding for gas fees

### Security Best Practices

#### Key Management

* Store seed phrases and private keys securely
* Use different wallets for testing and mainnet operations
* Never share bridge secret keys publicly

#### Transaction Verification

* Always verify transaction hashes on block explorers
* Confirm asset states on both chains after operations
* Monitor both user and operator terminals for errors

#### Network Security

* Operate on secure, trusted networks
* Keep software dependencies updated
* Monitor for unusual activity in bridge operations

### Support Resources

* **Repository**: [GitHub - Trivolve-Tech/cardano-midnight-zk-bridge](https://github.com/Trivolve-Tech/cardano-midnight-zk-bridge)
* **Documentation**: Technical specifications and architecture documents
* **Community**: Issue tracking and discussion forums

#### User Responsibilities

* Initiate and manage token locking operations for transfers to Midnight network
* Execute unwrapping operations for token retrieval to Cardano wallet
* Maintain secure storage of private keys and authentication credentials
* Monitor transaction status and bridge operations
* Verify token balances and transaction completion

#### User Privileges

* Execute zkCNT minting and burning operations through CLI interface
* Query personal token locking status and history
* Access transaction-specific information and proof status
* Monitor personal bridge operation metrics
