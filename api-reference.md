# API Reference

#### REST API Endpoints

#### System Status Endpoint

**GET /status** Retrieves current system status including bridge operations, transaction states, and zkAsset minting information.

**Request:**

```
GET /api/v1/status HTTP/1.1
Host: bridge-api.example.com
Authorization: Bearer <api_key>

```

**Response:**

```json
{
  "status": "operational",
  "timestamp": "2024-01-15T10:30:00Z",
  "components": {
    "midnight_chain": "connected",
    "cardano_chain": "connected",
    "proof_service": "active",
    "relay_service": "active"
  },
  "metrics": {
    "total_transactions": 1542,
    "pending_operations": 3,
    "success_rate": 100.0,
    "average_processing_time": 3.2
  },
  "transactions": [
    {
      "id": 2,
      "bridge_address": "18f1fe89cc064931623b8349eae96972b518fc7fc2912cebaac100327",
      "asset_id": "fd3a074992aaf8043624590d231bed021a353b3f1489338100c81af00014df104e4d49",
      "amount": 1,
      "tx_hash": "e2f679fde3a82b930bf35d204d5a98d336c78e032b377634fcdee9118dad08",
      "index": 0,
      "created_at": "2024-01-15T05:03:47Z",
      "is_processed": 1,
      "zk_asset": "0200fa7ee6fe0ea373b30f5f56f68d35bb208fcf600badedc4aa998d094e8f",
      "is_burn_requested": null,
      "burn_tx_hash": null
    }
  ]
}

```

**Response Codes:**

* `200 OK`: Successful retrieval of system status
* `401 Unauthorized`: Invalid or missing API key
* `503 Service Unavailable`: System undergoing maintenance

#### Transaction Query Endpoint

**GET /transactions/{tx\_hash}** Retrieves detailed information for a specific transaction.

**Request:**

```
GET /api/v1/transactions/0200221636ff848f75fc0f422f3ca4e42664715eee4c27526c1b2c8c48d43ec
Authorization: Bearer <api_key>

```

#### CLI Command Reference

#### User Commands

**Token Locking:**

```bash
zkbridge lock --amount <amount> --token <token_id> --wallet <wallet_address>

```

**Parameters:**

* `-amount`: Quantity of tokens to lock (required)
* `-token`: Token identifier on Cardano (required)
* `-wallet`: Source wallet address (required)
* `-fee`: Transaction fee override (optional)

**zkCNT Minting:**

```bash
zkbridge mint --proof <proof_file> --key <private_key>

```

**Token Unwrapping:**

```bash
zkbridge unwrap --amount <amount> --zkasset <zkasset_id> --midnight-wallet <wallet>

```

**Balance Query:**

```bash
zkbridge balance --wallet <wallet_address> --chain <cardano|midnight>

```

#### Administrator Commands

**System Control:**

```bash
zkbridge admin pause --reason "<reason_text>" --duration <minutes>

```

**Parameter Management:**

```bash
zkbridge admin update-params --locking-duration <seconds> --min-amount <amount>

```

**Audit Operations:**

```bash
zkbridge admin audit-logs --start <YYYY-MM-DD> --end <YYYY-MM-DD> --output <format>
```
