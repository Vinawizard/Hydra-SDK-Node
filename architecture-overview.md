# Architecture Overview

### System Components

#### Core Components

* **Midnight Smart Contract** (`bridge.compact`): Handles token deposits and zkAsset minting operations on the Midnight blockchain
* **Cardano Aiken Validator** (`validator.ak`): Manages proof validation and token unlocking operations on the Cardano blockchain
* **Offchain Infrastructure**: Comprises proof generation servers, event listeners, and relay services for cross-chain communication
* **REST API Services**: Provides system monitoring, transaction tracking, and status reporting capabilities

<figure><img src=".gitbook/assets/image.png" alt=""><figcaption></figcaption></figure>

#### Blockchain Environments

| Component               | Configuration                      | Purpose                                                    |
| ----------------------- | ---------------------------------- | ---------------------------------------------------------- |
| Midnight Chain          | Midnight Testnet                   | Handles zkCNT minting and burning operations               |
| Cardano Chain           | Cardano Preprod                    | Manages token locking and unlocking operations             |
| Offchain Infrastructure | Proof server, relayer, API Gateway | Facilitates cross-chain communication and proof generation |

#### Data Flow Architecture

The Cardano-Midnight zkBridge employs a carefully structured architecture to facilitate the locking of tokens on the Cardano blockchain, wrapping them as zkCNT tokens in the Midnight environment, and enabling unwrapping while maintaining privacy and compliance. This section provides an in-depth explanation of how the bridge operates, including the data stored in the Aiken smart contract, the bridge's API design, and the Zero-Knowledge (ZK) circuits on Midnight.

<figure><img src=".gitbook/assets/image (1).png" alt=""><figcaption></figcaption></figure>

#### Token Locking and Wrapping Process

1. **User Initiation**: User initiates a token locking transaction on Cardano through the Aiken smart contract interface
2. **Contract Validation**: The Aiken contract verifies token ownership, validates transaction parameters, and updates the contract state to reflect locked tokens
3. **Metadata Generation**: Unique transaction metadata including nonce and ownership information is generated for traceability
4. **Cross-Chain Communication**: Bridge infrastructure securely transmits validated metadata to the Midnight network
5. **zkCNT Minting**: Midnight smart contract mints equivalent zkCNT tokens using zero-knowledge proofs to validate the locked state on Cardano

#### Unwrapping and Unlocking Process

1. **Unwrapping Request**: User initiates an unwrapping request in the Midnight network, providing proof of zkCNT ownership
2. **Zero-Knowledge Validation**: Midnight's ZK circuits validate ownership credentials without disclosing user identity
3. **Token Burning**: Verified zkCNT tokens are burned on the Midnight network, removing them from circulation
4. **Unlocking Signal**: Bridge infrastructure communicates the successful unwrapping to the Cardano Aiken contract
5. **Token Release**: Aiken contract verifies the unwrapping request and transfers the corresponding locked tokens back to the user's Cardano wallet
