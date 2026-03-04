# Q Blockchain Governance API Reference

Base URL (Mainnet): `https://rpc.q.org`  
Base URL (Testnet): `https://rpc.qtestnet.org`

Q is an EVM-compatible blockchain. All standard Ethereum JSON-RPC methods apply. This reference covers Q-specific governance endpoints.

All requests use JSON-RPC 2.0 over HTTPS.

---

## Authentication

Q's RPC endpoints are public and do not require an API key for read operations. Write operations require a signed transaction from a wallet holding QGOV tokens.

---

## Request format

```json
POST https://rpc.q.org
Content-Type: application/json

{
  "jsonrpc": "2.0",
  "method": "<method_name>",
  "params": [...],
  "id": 1
}
```

---

## Governance endpoints

### Get active proposals

Returns all governance proposals currently open for voting.

**Method:** `governance_getActiveProposals`

**Parameters:** None

**Example request**

```json
{
  "jsonrpc": "2.0",
  "method": "governance_getActiveProposals",
  "params": [],
  "id": 1
}
```

**Example response**

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": [
    {
      "proposal_id": "0x3a1f...",
      "title": "Increase validator set to 125",
      "proposer": "0xABC123...",
      "status": "active",
      "votes_for": "4200000000000000000000",
      "votes_against": "810000000000000000000",
      "deadline": "2025-04-01T00:00:00Z"
    }
  ]
}
```

**Response fields**

| Field            | Type   | Description                                      |
|------------------|--------|--------------------------------------------------|
| proposal_id      | string | Unique identifier for the proposal.              |
| title            | string | Proposal title.                                  |
| proposer         | string | Wallet address of the proposing account.         |
| status           | string | `active`, `passed`, `rejected`, or `expired`.    |
| votes_for        | string | Total QGOV tokens (in wei) voted in favor.       |
| votes_against    | string | Total QGOV tokens (in wei) voted against.        |
| deadline         | string | UTC timestamp when voting closes.                |

---

### Get proposal by ID

Returns details for a single governance proposal.

**Method:** `governance_getProposal`

**Parameters**

| Position | Type   | Description         |
|----------|--------|---------------------|
| 0        | string | The `proposal_id`.  |

**Example request**

```json
{
  "jsonrpc": "2.0",
  "method": "governance_getProposal",
  "params": ["0x3a1f..."],
  "id": 1
}
```

**Example response**

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "proposal_id": "0x3a1f...",
    "title": "Increase validator set to 125",
    "description": "This proposal expands the active validator set from 100 to 125 to improve network decentralization.",
    "proposer": "0xABC123...",
    "status": "active",
    "votes_for": "4200000000000000000000",
    "votes_against": "810000000000000000000",
    "quorum_required": "5000000000000000000000",
    "deadline": "2025-04-01T00:00:00Z",
    "created_at": "2025-03-01T12:00:00Z"
  }
}
```

---

### Cast a vote

Submits a signed vote on an active governance proposal.

**Method:** `governance_castVote`

**Parameters**

| Position | Type    | Description                                         |
|----------|---------|-----------------------------------------------------|
| 0        | string  | The `proposal_id`.                                  |
| 1        | boolean | `true` to vote in favor, `false` to vote against.   |
| 2        | string  | Signed transaction data from the voter's wallet.    |

**Example request**

```json
{
  "jsonrpc": "2.0",
  "method": "governance_castVote",
  "params": ["0x3a1f...", true, "0xSignedTxData..."],
  "id": 1
}
```

**Example response**

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "tx_hash": "0xDEF456...",
    "status": "submitted",
    "voter": "0xABC123...",
    "vote": true
  }
}
```

**Error responses**

| Code   | Message                     | Description                                     |
|--------|-----------------------------|-------------------------------------------------|
| -32001 | `proposal_not_found`        | No proposal exists with the given ID.           |
| -32002 | `proposal_not_active`       | The proposal is closed or expired.              |
| -32003 | `already_voted`             | This wallet has already voted on the proposal.  |
| -32004 | `insufficient_token_balance`| Wallet holds no QGOV tokens.                    |
| -32005 | `invalid_signature`         | Signed transaction data is invalid.             |

---

## Validator endpoints

### Get active validators

Returns the current set of active validators on the Q network.

**Method:** `validator_getActive`

**Parameters:** None

**Example request**

```json
{
  "jsonrpc": "2.0",
  "method": "validator_getActive",
  "params": [],
  "id": 1
}
```

**Example response**

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": [
    {
      "address": "0xVAL001...",
      "stake": "10000000000000000000000",
      "delegators": 42,
      "uptime_percent": 99.8,
      "slashings": 0
    }
  ]
}
```

**Response fields**

| Field           | Type    | Description                                          |
|-----------------|---------|------------------------------------------------------|
| address         | string  | Validator wallet address.                            |
| stake           | string  | Total QGOV tokens staked (in wei).                   |
| delegators      | integer | Number of token holders delegating to this validator.|
| uptime_percent  | float   | Node uptime over the last 30 days.                   |
| slashings       | integer | Number of slashing events recorded.                  |

---

### Delegate tokens to a validator

Submits a delegation of QGOV tokens to a validator.

**Method:** `validator_delegate`

**Parameters**

| Position | Type   | Description                                      |
|----------|--------|--------------------------------------------------|
| 0        | string | Validator wallet address.                        |
| 1        | string | Amount of QGOV tokens to delegate (in wei).      |
| 2        | string | Signed transaction data from the delegator.      |

**Example request**

```json
{
  "jsonrpc": "2.0",
  "method": "validator_delegate",
  "params": [
    "0xVAL001...",
    "1000000000000000000000",
    "0xSignedTxData..."
  ],
  "id": 1
}
```

**Example response**

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "tx_hash": "0xGHI789...",
    "status": "submitted",
    "delegator": "0xABC123...",
    "validator": "0xVAL001...",
    "amount": "1000000000000000000000"
  }
}
```

**Error responses**

| Code   | Message                      | Description                                  |
|--------|------------------------------|----------------------------------------------|
| -32010 | `validator_not_found`        | No active validator at this address.         |
| -32011 | `insufficient_token_balance` | Delegator does not hold enough QGOV tokens.  |
| -32012 | `invalid_signature`          | Signed transaction data is invalid.          |

---

## Token endpoints

### Get account balance

Returns the QGOV token balance for a wallet address.

**Method:** `token_getBalance`

**Parameters**

| Position | Type   | Description            |
|----------|--------|------------------------|
| 0        | string | Wallet address.        |

**Example request**

```json
{
  "jsonrpc": "2.0",
  "method": "token_getBalance",
  "params": ["0xABC123..."],
  "id": 1
}
```

**Example response**

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "address": "0xABC123...",
    "balance": "5000000000000000000000",
    "balance_formatted": "5000.00 QGOV",
    "delegated": "1000000000000000000000",
    "available": "4000000000000000000000"
  }
}
```

---

## Error handling

All errors follow the JSON-RPC 2.0 error format.

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "error": {
    "code": -32001,
    "message": "proposal_not_found",
    "data": "No proposal found with id 0x3a1f..."
  }
}
```

**Standard error codes**

| Code   | Description                             |
|--------|-----------------------------------------|
| -32700 | Parse error. Request is not valid JSON. |
| -32600 | Invalid request object.                 |
| -32601 | Method not found.                       |
| -32602 | Invalid method parameters.              |
| -32603 | Internal server error.                  |

---

## Rate limiting

Public RPC endpoints allow 50 requests per minute per IP address.

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "error": {
    "code": -32099,
    "message": "rate_limit_exceeded",
    "data": {
      "retry_after": 30
    }
  }
}
```

---

## Resources

- [Q Documentation](https://docs.q.org)
- [Q Testnet RPC](https://rpc.qtestnet.org)
- [Q GitLab](https://gitlab.com/q-dev)
- [Q Discord](https://discord.gg/YTgkvJvZGD)

---

## Changelog

| Version | Date       | Change                                          |
|---------|------------|-------------------------------------------------|
| 1.0.0   | 2025-03-04 | Initial release. Governance, validator, token endpoints. |
