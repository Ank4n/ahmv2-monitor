# AHM v2 Migration Monitor

Stateless tracker for the Minimal Relay migration (RC → Coretime). The whole view is a pure
fold over a JSONL event stream — which is what makes replay, scrubbing and "go back to the
moment it broke" free.

Successor-in-spirit to [`paritytech/asset-hub-migration-monitor`](https://github.com/paritytech/asset-hub-migration-monitor)
(the AHM v1 dashboard at `migration.paritytech.io`), rebuilt around three ideas:

1. **The frontend holds no state.** `view = fold(events[0..cursor])`. Moving the cursor is replay.
2. **Events are the source of truth, state probes reconcile them.** Every block carries a `state`
   line (total issuance, stage, counts); drift between the event stream and the probes *is* the
   alert.
3. **The transport is a file.** Today the e2e test writes it; later a dumb capture daemon appends
   chain events to the same file and serves it over HTTP. No SQLite, no SSE backend.

## Run it

```sh
# open directly (then drop a .jsonl on the page), or serve the dir so ./events.jsonl auto-loads:
python3 -m http.server -d . 8000   # → http://localhost:8000
```

The page auto-loads `./events.jsonl`, falling back to `./events.sample.jsonl` (a real capture
from the e2e migration test against live Polkadot snapshots). `LIVE` re-polls the source file,
so a currently-running test can be watched as it happens.

Keys: `space` play/pause · `←`/`→` step one event.

## Generate a stream

From `polkadot-fellows/runtimes` (branch with the `minimal-relay` integration tests):

```sh
AHM_EVENTS=$PWD/events.jsonl \
  SNAP_RC=... SNAP_CT=... SNAP_AH=... \
  cargo test -p polkadot-integration-tests-minimal-relay full_migration_rc_to_ct
```

The sink lives in `integration-tests/minimal-relay/src/events.rs`.

## Event schema (v0)

One JSON object per line:

```json
{"seq": 17, "chain": "rc", "block": 27512345, "kind": "stage", "payload": {…}}
```

- `seq` — global monotonic ordering across all chains.
- `chain` — `rc` | `ct` | `ah`.
- `block` — the block of the emitting chain.
- Balances in payloads are **decimal strings in planck** (JSON-integer-safe).

| kind | chain | payload |
|---|---|---|
| `stage` | rc, ct | `{old, new}` — Debug-formatted stage; variant name is the prefix |
| `state` (rc) | rc | `{stage, ti, kept, ct_reserved, ct_free, ah_free, ti_corrected, paras, hrmp_channels}` — the destination-split tracker |
| `state` (ct) | ct | `{stage, ti, minted, reattributed, reattributed_hrmp, paras, hrmp_channels, hrmp_requests, failed_accounts, failed_paras, failed_hrmp, parked_shortfalls, parked_hrmp_shortfalls}` |
| `state` (ah) | ah | `{ti, checking}` — the checking account is AH's "DOT out on the RC" ledger; teleports drain it |
| `accounts_batch_sent` | rc | `{count}` — CT-bound accounts (deposits + working buffer) |
| `accounts_teleported` | rc | `{count, amount}` — free balances teleported to AH |
| `account_held_back` | rc | `{who, free, reserved}` — unattributable reserve; kept whole on RC for the proxy stage |
| `accounts_received` | ct | `{good, bad}` |
| `registrar_batch_sent` | rc | `{count}` |
| `registrar_received` | ct | `{good, bad}` |
| `deposit_shortfall_parked` | ct | `{para_id, shortfall}` |
| `hrmp_batch_sent` | rc | `{count}` |
| `hrmp_received` | ct | `{count}` |
| `hrmp_shortfall_parked` | ct | `{sender, recipient, shortfall}` |
| `deposit_refunded` | rc | `{who, amount}` — proxy deposit released; travels to AH as free |
| `proxy_batch_sent` | rc | `{count}` — manager-linked proxy sets to CT |
| `proxies_received` | ct | `{good, bad}` — written into the real proxy pallet, deposit-backed at CT rates |
| `hrmp_requests_sent` | rc | `{count}` — pending open-channel requests carried to CT |
| `hrmp_requests_received` | ct | `{count}` — stored in the placeholder map, sender deposits re-labelled `HrmpDeposit` |
| `account_swept` | rc | `{who, amount}` — leftover pot (treasury, …) emptied to the AH treasury/buffer |
| `dust_swept` | rc | `{count, amount}` — below-ED accounts reaped, sum to the AH treasury/buffer |
| `ti_corrected` | rc | `{expected, unaccounted, burned}` — phantom-issuance burn: `burned = min(expected, unaccounted)`; a remainder stays for investigation |
| `ti_correction_anomaly` | rc | `{expected, unaccounted}` — measured phantom BELOW the audited expectation; observability alarm |
| `migration_finished` | ct | `{rc_kept, rc_migrated, ct_minted}` — `rc_migrated` is the CT-bound burn only |
| `mq_failed` | rc, ct | `{}` — a message-queue processing failure |
| `storage_census` | rc, ct | `{phase: "before"\|"after", pallet, keys, bytes}` — one line per pallet from a full trie scan; pallets with zero keys emit no line (absence = 0). Feeds the STORAGE CENSUS tab. |

Unknown kinds are ignored by the panels but still shown in the event log, so producers can add
kinds before the frontend learns them.

## Not yet

- Live capture daemon for real networks (append + serve; the schema above is the contract).
- AH lazy-migration leg.
- Deployment (any static host works for the page itself).
