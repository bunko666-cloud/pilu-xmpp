> **Renamed & Archived**: Following the rename of extension #22 to **黑翅鳶 (`heichiyuan`)**, this unified Zero-Trust XMPP system has been renamed to **鳶 XMPP (`yuan-xmpp`)** and moved to **[bunko666-cloud/yuan-xmpp](https://github.com/bunko666-cloud/yuan-xmpp)**.

# pilu-xmpp

<p align="center"><img src="docs/logo.png" width="180" alt="pilu-xmpp logo" /></p>

Pure-Rust, zero-OpenSSL Enterprise Zero-Trust Anti-Fraud XMPP Server and Client integrating the Taiwan Wildlife PostgreSQL 19.0 Zero-Trust Trilogy:

- **#20 hufu (台灣狐蝠)**: Hybrid post-quantum at-rest sealing (`hfu_seal` / `hfu_open`) and keyed BLAKE3 blind indexing (`hfu_blind_index`).
- **#21 daguanjiu (大冠鷲)**: Hybrid post-quantum `Ed25519 + ML-DSA-65` enterprise CA, signed CRL revocation, anti-impersonation directives, M-of-N multi-signature approvals, and BLAKE3 audit hash chain.
- **#22 heimianpilu (黑面琵鷺)**: Post-quantum hybrid `X25519 + ML-KEM-768` Double Ratchet end-to-end encryption, Group Sender Keys with epoch rotation, 128-bit sliding-window anti-replay, large-payload chunking, and BLAKE3 transcript chain.

All private keys and Double Ratchet states remain strictly on the client. PostgreSQL 19.0 enforces identity, CRL, directive, multi-signature, anti-replay, and transcript integrity gates directly inside database memory while storing only `hufu`-sealed opaque `hmp-v1` ciphertexts.

## Architecture

```text
+-------------------------------------------------------------------+
|  pilu-xmpp-client (Pure Rust, Zero OpenSSL, 2.4 MiB)              |
|  - 3-Pane ratatui TUI  |  Embedded Localhost Web GUI (Zero CDN)   |
|  - Client-only keys: daguanjiu-core + heimianpilu-core            |
+---------------------------------+---------------------------------+
                                  | RFC 6120 TCP C2S (:5222)
                                  | RFC 7395 WebSocket (:5280)
                                  v
+-------------------------------------------------------------------+
|  pilu-xmpp-server (Pure Rust, Zero OpenSSL, 5.2 MiB)              |
|  - SASL DGJ-CERT challenge-response login gate                    |
|  - Anti-impersonation directive & M-of-N multi-sig routing        |
|  - Anti-replay window, MUC routing, XEP-0313 MAM archive          |
+---------------------------------+---------------------------------+
                                  | tokio-postgres (Pure Rust)
                                  v
+-------------------------------------------------------------------+
|  PostgreSQL 19.0 (hufu + daguanjiu + heimianpilu extensions)      |
|  - dgj_verify_cert / dgj_verify_directive / dgj_proposal_verify   |
|  - hmp_replay_check / hmp_transcript_link / hmp_transcript_verify |
|  - hfu_seal / hfu_open / hfu_blind_index / dgj_audit_link         |
+-------------------------------------------------------------------+
```

## Zero-Trust XMPP XML Stanza Examples

### 1. Certificate-Based SASL Login (`DGJ-CERT`)

```xml
<auth xmlns="urn:ietf:params:xml:ns:xmpp-sasl" mechanism="DGJ-CERT">
  base64({"jid":"cfo@island.tw","cert":{...},"challenge":"...","challenge_sig":"..."})
</auth>
```

### 2. Double Ratchet E2E Message (`urn:tw-wildlife:heimianpilu:1`)

```xml
<message type="chat" id="r-msg-2" from="cfo@island.tw" to="finance@island.tw">
  <body>[E2E:hmp-v1]</body>
  <hmp-ratchet xmlns="urn:tw-wildlife:heimianpilu:1" seq="2">{"format":"hmp-v1","kind":"ratchet_frame",...}</hmp-ratchet>
</message>
```

### 3. Signed Anti-Impersonation Directive (`urn:tw-wildlife:daguanjiu:1`)

```xml
<message type="chat" id="dir-01" from="ceo@island.tw" to="finance@island.tw">
  <dgj-directive xmlns="urn:tw-wildlife:daguanjiu:1" required-role="CEO">{"format":"dgj-v1","kind":"directive",...}</dgj-directive>
</message>
```

### 4. M-of-N Multi-Signature Wire Approval (`urn:tw-wildlife:daguanjiu:1`)

```xml
<message type="chat" id="ms-sign-cfo" from="cfo@island.tw" to="finance@island.tw">
  <dgj-multisig xmlns="urn:tw-wildlife:daguanjiu:1" action="sign" proposal-id="prop-wire-3500k">{"format":"dgj-v1","kind":"approval",...}</dgj-multisig>
</message>
```

## Quickstart

### Initialize PostgreSQL 19.0 Schema and Start Server

```bash
pilu-xmpp-server \
  --pg-url "postgres://pilu:pilu_local_dev@127.0.0.1:5432/pilu_xmpp" \
  --c2s-bind 127.0.0.1:5222 \
  --ws-bind 127.0.0.1:5280 \
  --domain island.tw \
  --init-db
```

### Launch Client (TUI or Localhost Desktop Web GUI)

```bash
# Interactive 3-pane ratatui TUI
pilu-xmpp-client tui

# Self-contained localhost Desktop Web GUI (zero external CDN)
pilu-xmpp-client gui --bind 127.0.0.1:8088
```

## Live PostgreSQL 19.0 Verification Results

Verified against live PostgreSQL 19.0 (`hufu 0.1.0`, `daguanjiu 0.1.0`, `heimianpilu 0.1.0`) over real TCP XMPP streams in **154.32 ms** (release build):

| Scenario | Security Gate Verified | Result |
| --- | --- | --- |
| 1. Enterprise CA & Valid Cert Login | `dgj_verify_cert` + hybrid challenge signature | PASS (4/4 valid certs accepted) |
| 2. Revoked Cert Login Rejection | `dgj_verify_cert` with signed CRL v2 | PASS (`not-authorized`, `cert_revoked`) |
| 3. PQ Handshake + Out-of-Order Double Ratchet + Replay Gate | `X25519+ML-KEM-768` + seq `2, 0, 1` + `hmp_replay_check` | PASS (all 3 decrypted; replay blocked with `replay_duplicate`) |
| 4. Fake-CEO Impersonation Blocked | `dgj_verify_directive` against NT$12.8M forged wire | PASS (rejected with `invalid_ca_signature`, logged in audit chain) |
| 5. Legitimate M-of-N (2-of-2) Wire Approval | `dgj_proposal_verify` (CEO + CFO for NT$3.5M) | PASS (`2/2 APPROVED` delivered to `finance@island.tw`) |
| 6. Group Sender Keys + Ex-Employee Rotation | MUC epoch 1 to epoch 2 rotation | PASS (active members decrypt epoch 2; `ex_staff` locked out) |
| 7. Zero-Plaintext DB Audit + Hash Chains | `hfu_seal`, `hmp_transcript_verify`, `dgj_audit_verify` | PASS (0 plaintext hits across 6 sealed rows; both chains `valid = true`) |

## License

Dual-licensed under MIT OR Apache-2.0.
