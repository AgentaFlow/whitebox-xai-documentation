---
description: How an auditor verifies WhiteBox XAI evidence offline — checking an evidence pack's ES256 signature and RFC 3161 timestamp from its .sig.json file with openssl, and checking an audit trail export against its signed chain head.
---

# Verify evidence offline

An auditor shouldn't have to take our word, or yours, that a document hasn't changed. This page checks a
signed evidence pack and an audit trail export on your own machine, with no WhiteBox XAI account.

## What you need

| To check | Files |
| --- | --- |
| An evidence pack | The pack, its `.sig.json`, and the public key (`.pem`) for the key named in the signature |
| The audit trail | The audit export as JSON, its signed chain head, and the same kind of public key |

The signature file names its key in `kid`; the last part of that address is the key version. **Verify a
file** returns `public_keys_url`, the place where the public keys are published. A Business Cloud tenant's
keys are listed at `/.well-known/evidence-signing/tenants/{tenant}/index.json`, with a `.pem` per version.
If you can't find the key for a version, ask [support](mailto:support@whiteboxxai.com). A key sent to you
along with the document only shows that the two agree with each other.

## The signature file

```json
{
  "version": 1,
  "alg": "ES256",
  "kid": "https://<vault>.vault.azure.net/keys/evidence-signing/<version>",
  "signed_sha256": "<SHA-256 of the file, hex>",
  "signature_b64u": "<r||s, 64 bytes, base64url>",
  "signed_at": "2026-12-07T12:00:00+00:00",
  "timestamp": {
    "type": "RFC3161",
    "tsa": "...",
    "imprint": "sha256(signature)",
    "gen_time": "...",
    "tsr_b64": "..."
  }
}
```

The signature is made over the file's SHA-256 with a key held in Azure Key Vault. `timestamp` is present
when an independent timestamp authority (Microsoft's) stamped the signature. `signed_at` is our own clock.

## Check an evidence pack

1. **The file is the one that was signed.** Its SHA-256 must equal `signed_sha256`:

    ```bash
    openssl dgst -sha256 pack.pdf
    ```

2. **Convert the signature** from raw `r||s` to the DER form openssl reads, and write out the timestamp
   token. This needs only Python:

    ```python
    import base64, hashlib, json

    sig = json.load(open("pack.sig.json"))
    value = sig["signature_b64u"]
    raw = base64.urlsafe_b64decode(value + "=" * (-len(value) % 4))

    def der_int(b):
        b = b.lstrip(b"\x00") or b"\x00"
        if b[0] & 0x80:
            b = b"\x00" + b
        return b"\x02" + bytes([len(b)]) + b

    body = der_int(raw[:32]) + der_int(raw[32:])
    open("pack.sig.der", "wb").write(b"\x30" + bytes([len(body)]) + body)

    if "timestamp" in sig:
        open("pack.tsr", "wb").write(base64.b64decode(sig["timestamp"]["tsr_b64"]))
        print("signature digest:", hashlib.sha256(raw).hexdigest())
    ```

3. **The signature verifies:**

    ```bash
    openssl dgst -sha256 -verify key.pem -signature pack.sig.der pack.pdf
    ```

4. **The timestamp verifies**, using the digest printed above and the *Microsoft Identity Verification
   Root Certificate Authority 2020* certificate from Microsoft:

    ```bash
    openssl ts -verify -digest <signature digest> -in pack.tsr -CAfile microsoft-root-2020.pem
    ```

A valid signature shows the file was signed by the holder of that key and hasn't changed since. With a
valid timestamp it also shows the signature existed by that time. Neither shows that what the document says
is true; for that, follow its findings back to the records they cite.

PDF packs also carry an embedded signature, in a field named `WhiteBox XAI-Evidence`, which a PDF viewer
shows in its signature panel. The certificate is self-signed, so a viewer reports the signer as unknown
unless you choose to trust it.

## Check the audit trail

Download the verifier,
[`verify_audit_chain.py`](https://www.whiteboxxai.com/samples/audit-chain/verify_audit_chain.py), and
read it. It needs Python 3.9 or later, and the `cryptography` package for the signature check.

```bash
python verify_audit_chain.py export.json chain-head.json --public-key key.pem
```

The organization produces both files:

- **`export.json`**: a JSON audit export from `POST /api/v1/audit-trail/export`. The dashboard's export
  offers PDF and CSV, which the script can't read.
- **`chain-head.json`**: `GET /api/v1/audit-trail/export/{id}/chain-head` for that export, or **Download
  the signed head** on the [Audit trail](../user-guide/compliance-evidence.md#audit-trail) tab.

It recomputes every event's hash, checks each link, and checks that the signed head matches. Export without
filters: a filtered export has gaps the script can't tell from deletions. Events written after the signed
head aren't covered by its signature, and the script lists them as such.

## Try it on the sample pack

The public sample pack comes with its own verifier,
[`verify_sample.py`](https://www.whiteboxxai.com/samples/evidence-pack/verify_sample.py), which recomputes
the pack's numbers as well as its file hashes.
