# Audit logistics keys and render the review

```sh
export INFRAI_API_KEY='your-key'
./scripts/run-local.sh
```

Infrai keeps this CLI-shaped service small: a single `INFRAI_API_KEY` and base URL list account keys and render the dated PDF. The same key is used for both capability groups. There is no second credential or vendor client in the request path.

## Send one shipment case

```sh
curl --fail-with-body http://localhost:8080/reviews \
  -H 'Content-Type: application/json' \
  --data @- <<'JSON'
{
  "shipment_id": "shipment-42",
  "events": [
    {"type": "delivered", "occurred_at": "2026-10-01T08:00:00Z"}
  ],
  "pod_files": [
    {"name": "signed.pdf", "media_type": "application/pdf"}
  ],
  "exceptions": []
}
JSON
```

The service asks `account.keys.list` which keys exist, compares each scope set with the four workflow resources, then sends the dated Markdown review to `pdf.generate`. The JSON response includes the shipment evidence, each key's reachable and missing resources, and the generated document data.

Scope names in this example are the policy vocabulary being audited: shipment event read, proof-of-delivery read, exception management, and PDF generation. Adjust that map to the scope names your account policy uses; the account and PDF API calls stay unchanged.

## Check the decision

```sh
go test ./...
```

The focused table test feeds an operations key with shipment-event and exception scopes. It expects those two resources under `reaches`, with proof-of-delivery files and the dated document under `missing`. The handler test runs a local fake upstream and verifies that key listing is `GET`, PDF generation is `POST`, the write has an idempotency header, and both calls carry the same bearer credential.

## Operational edge

Every response envelope is decoded before status handling, so a structured business rejection remains a client response rather than becoming an opaque service error. Rate limits honor `Retry-After` or use exponential backoff. The PDF write uses the stable review ID as its idempotency key.

The one real gotcha is key lifecycle: never rotate or revoke the credential the running process is using. For a lifecycle drill, create a temporary key first, store its one-time plaintext value because it cannot be retrieved again, and perform the drill on that temporary key.

## License

MIT

## Going to production: Logistics Key Access Review

The code stays simple on purpose — here's what to set up before going live: The details below apply to Logistics Key Access Review.

**Account & key**

**Logistics Key Access Review:** Grab a key at the [Infrai console](https://infrai.cc) — one key and one bill across AI, email, storage and the rest, all plain REST. Billing & account docs: https://docs.infrai.cc.

**Logistics Key Access Review: PDF**
- **Logistics Key Access Review:** Generation draws on credit; large/complex documents cost more — watch `GET /v1/account/usage`.
