# Nostr NIP-40 Expiration Validator

Validate NIP-40 expiration tags in Nostr events.

Validates a Nostr NIP-40 expiration tag offline: at most one expiration tag, a positive unix timestamp value, and the expired flag plus seconds remaining at a supplied --now time (expired when now reaches the timestamp). Events with no expiration tag are valid with expired=null.

Single-file offline Python (standard library only), with a built-in `--self-test`. No network calls.

## Sample output

```
$ python3 nip40_expiration.py event.json --now 1767225600  # event tags: [["expiration","1893456000"]]
{
  "valid": true,
  "errors": [],
  "expired": false,
  "expires_at": 1893456000,
  "seconds_remaining": 126230400
}
```

## Limits

Structural validation only; it does not verify the event signature, contact relays, or delete expired events.

## Get it

- **Payhip:** https://payhip.com/b/f9jJ2 ($7)

This repository is documentation only — it contains no source code. The tool itself is the paid download at the Payhip link above.
