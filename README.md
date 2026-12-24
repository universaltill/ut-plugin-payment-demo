# Demo Card Terminal (`com.universaltill.payment-demo`)

A simulated tap-to-pay terminal for **Universal Till**: train staff, run
demos and test the whole tender path — approvals, declines, dead-reader
timeouts — with **zero hardware**. Also the reference implementation for
real payment terminal plugins (SumUp, Stripe Terminal, …).

## Test cards

There is no card-entry UI at the till, so the "test card" is encoded in
the **pence amount**, the same trick as Stripe's magic test amounts:

| Amount ends | Outcome | What it simulates |
|---|---|---|
| `.13` (e.g. £5.13) | **DECLINED** | Issuer declines — **the sale does not complete** |
| `.99` (e.g. £5.99) | **TIMEOUT** | Reader lost connection / never answers |
| anything else | **APPROVED** | Fake auth code `DEMO-xxxxxx` issued |

### Held payments (1.2.0, ut-docs#8590)

The entry declares `"hold": true` and the hooks `payment.demo.capture` and
`payment.demo.release`. A till with held payments switched on asks
`.authorize` with `"hold": true`. The plugin then answers `"held": true` and
reference `DEMO-HOLD-<event id>`. The `.13` and `.99` amounts work as above.
The capture amount picks the capture outcome. For a release, the held amount
picks it:

| Pence | Capture or release answer |
|---|---|
| `.98` | no answer (the till's deadline stops the call: outcome unknown) |
| `.97` | `still_held`: the hold stands, nothing captured |
| `.96` | `hold_gone`: the hold ended, nothing captured |
| anything else | `ok`; a capture reports exactly the amount asked |

A till without held payments ignores the flag and the two hooks.

Every outcome lands in the till's audit trail; approved transactions also
record a result in plugin storage (`txn:<sale_id>` + `last_txn`) via the
WASM host functions — this plugin is the first marketplace consumer of
them (`storage` permission).

## How it runs

`canonical_type: payment` — installing adds a **Demo Card** tender button.
Tender first fires **`payment.demo.authorize` (blocking)** — the module's
verdict decides whether the sale completes at all; after completion
`payment.demo.requested` settles the transaction under the sale id. Both
run in-process (wazero, WASI command, plain Go `GOOS=wasip1`).

## Develop

```bash
scripts/build.sh      # GOOS=wasip1 GOARCH=wasm go build → bin/plugin.wasm
scripts/validate.sh   # manifest sanity
scripts/package.sh    # dist/<id>_<version>_universal.tar.gz (+sha256)
```

Releases: tag `v<version>` (must match `manifest.json`) — CI packages,
publishes to the marketplace and (dev) auto-approves.
