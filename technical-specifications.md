# Technical Specifications

#### Smart Contract Specifications

#### Midnight Contract (`bridge.compact`)

**Core Functions:**

* Deposit recording and validation with cryptographic verification
* Zero-knowledge proof validation and verification
* zkAsset minting authorization and execution
* Replay protection through transaction hash tracking
* Event emission for offchain infrastructure monitoring

**Key Validation Checks:**

* Token deposit authorization and amount validation
* Proof format integrity and cryptographic verification
* Minting authorization based on validated proofs
* Ownership verification through zero-knowledge proofs
* Replay attack prevention through transaction history tracking

**Unit Test Coverage:**

* UT-M1: Token Deposit - Validates proper recording of sender, token, and amount data
* UT-M3: Proof Format Check - Ensures rejection of invalid proof payloads
* UT-M4: Minting Authorization - Verifies zk asset creation upon valid proof submission
* UT-M5: Ownership Verification - Confirms valid proof triggers proper zkAsset minting
* UT-M6: Replay Detection - Prevents duplicate proof submission and processing

#### Cardano Validator (`validator.ak`)

**Core Functions:**

* Zero-knowledge proof metadata validation and parsing
* Cryptographic signature verification and authentication
* Timestamp validation for proof freshness
* Hash integrity checking for data tampering detection
* Edge case handling for robust operation

**Validation Parameters:**

* Datum format compliance and field validation
* Signature verification against authorized signers
* Input size validation and boundary checking
* Timestamp freshness verification
* Transaction hash uniqueness checking

**Unit Test Coverage:**

* UT-C1: Datum Format Validation - Ensures correct parsing of all proof datum fields
* UT-C2: Signature Check - Requires valid signer authorization for validation passage
* UT-C3: Edge Case Handling - Manages large inputs and missing field scenarios
* UT-C4: Timestamp + Hash Checks - Rejects tampered metadata or expired proofs
* UT-C5: Replay Detection - Prevents reuse of previously accepted proofs

#### Security Specifications

#### Cryptographic Security

* Zero-knowledge proof implementation using Midnight's compact framework
* EdDSA signature scheme for transaction authorization
* SHA-256 hashing for data integrity verification
* Nonce generation for transaction uniqueness
* Timestamp-based replay protection

#### Access Control

* Role-based access control with Administrator and User roles
* Multi-signature requirements for administrative actions
* Session management for CLI tool interactions
* API key authentication for service access
* Wallet signature verification for blockchain operations
