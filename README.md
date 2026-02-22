# XRPL Oracle & Web3 Bridge for Apple Health

Flask server acting as a decentralized Oracle and Web3 bridge for an iOS Apple Health app. Connects to **XRPL Testnet** (`wss://s.altnet.rippletest.net:51233`).

## Setup

```bash
python -m venv .venv
.venv\Scripts\activate   # Windows
pip install -r requirements.txt
```

Optional: set `ORACLE_SEED` to use an existing wallet; otherwise the app creates one via the Testnet faucet on first request.

## Run

```bash
python app.py
```

Server listens on `http://0.0.0.0:5000`.

## Endpoints

All webhooks expect **POST** with **`Content-Type: application/x-www-form-urlencoded`** (not JSON).

### `POST /webhook/acute` (7-day high-fidelity data)

| Field              | Description        |
|--------------------|--------------------|
| session_id         | Required           |
| hrv_data           |                    |
| respiratory_rate   |                    |
| resting_hr         |                    |
| step_count         |                    |
| walking_asymmetry  |                    |
| sleep_analysis     |                    |
| wrist_temp         |                    |

- **Prong 1 (Privacy):** Mock XLS-40 DID assignment for `session_id` via DIDSet.
- **Prong 3 (Tokenization):** Strips PII and mints an MPT with anonymized metadata.

### `POST /webhook/longitudinal` (6-month baseline)

| Field               | Description                                      |
|---------------------|--------------------------------------------------|
| session_id          | Required                                         |
| rhr_6_months        |                                                  |
| systolic_bp_6_months|                                                  |
| escrow_owner        | XRPL address of clinic that created the escrow   |
| offer_sequence      | Sequence number of the EscrowCreate transaction  |

- **Prong 2 (Programmability):** Oracle submits EscrowFinish to release RLUSD from the clinic’s escrow.

### `GET /health` — Liveness  
### `GET /oracle` — Oracle wallet address (no secret)

## Testnet note

If `wss://s.altnet.rippletest.net:51233` is unavailable, set the URL in `app.py` to `https://s.altnet.rippletest.net:51234` (JSON-RPC over HTTPS).
