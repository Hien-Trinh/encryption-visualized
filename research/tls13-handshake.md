# What a TLS 1.3 handshake needs

Research for issue #2. Scope: the full (non-resumed, 1-RTT, server-authenticated) TLS 1.3 handshake behind an HTTPS page load.

Sources were fetched and read on 2026-12-02. Section numbers refer to RFC 8446 unless another document is named.

## Answer in brief

- A full handshake is **one round trip and six handshake messages**: ClientHello, ServerHello, EncryptedExtensions, Certificate, CertificateVerify, Finished (server), then Finished (client). Only the two Hellos are plaintext; everything after ServerHello is encrypted (§2, Figure 1; §1.2).
- It combines **five kinds of Primitive**: a key exchange group, HKDF (built on HMAC, built on a hash such as SHA-256), an AEAD cipher for records, a digital signature, and an X.509 certificate chain.
- TLS 1.3 permits **exactly ten named groups in its base spec**: five elliptic-curve (secp256r1, secp384r1, secp521r1, x25519, x448) and five finite-field (ffdhe2048, ffdhe3072, ffdhe4096, ffdhe6144, ffdhe8192) (§4.2.7). Custom DH groups and RSA key transport are gone (§1.2).
- **Classic finite-field Diffie-Hellman is therefore a legal TLS 1.3 key exchange**, but it is neither mandatory nor recommended: secp256r1 is MUST, X25519 is SHOULD (§9.1), and IANA lists every ffdhe group as Recommended = N.
- Of the v1 Primitives, **SHA-256 and Diffie-Hellman map onto TLS 1.3 honestly; AES appears only inside an AEAD mode (GCM); RSA appears only as a signature (RSASSA-PSS), never as encryption.**

## Which spec is current

RFC 8446 (August 2018) was **obsoleted by RFC 9846 (July 2026)**, which has the same title and keeps the same protocol version. RFC 9846 §1.2 calls itself "a minor update" that is backward compatible. Changes that touch this ticket:

- The term "master" is replaced by "main": the third key-schedule stage is **Main Secret** in RFC 9846 (§7.1 of RFC 9846) and **Master Secret** in RFC 8446. The HKDF labels on the wire are unchanged (`"exp master"`, `"res master"` still appear in the RFC 9846 diagram).
- Key exchange language is generalised from "(EC)DHE" to cover KEM-based exchange.
- The sentence requiring RSA signatures in CertificateVerify to use RSASSA-PSS was removed "matching RFC 9963" (RFC 9846 §1.2). RSASSA-PKCS1-v1_5 code points are still described as "not defined for use in signed TLS handshake messages" (RFC 9846 §4.3.3 area, line "RSASSA-PKCS1-v1_5 algorithms").
- Reuse of key share values between connections is forbidden.

The NamedGroup enum and the mandatory-to-implement list are **identical** in both RFCs (RFC 8446 §4.2.7 and §9.1; RFC 9846 §4.3.7 area and §9.1). Everything below holds for both unless noted.

## Message flow

From Figure 1 (§2). `{}` = encrypted under handshake traffic keys, `[]` = encrypted under application traffic keys.

```
Client                                   Server
ClientHello (+ key_share)    -------->
                                          ServerHello (+ key_share)
                                          {EncryptedExtensions}
                                          {Certificate}
                                          {CertificateVerify}
                             <--------    {Finished}
{Finished}                   -------->
[Application Data]           <------->    [Application Data]
```

The RFC groups these into three phases (§2): Key Exchange (the Hellos), Server Parameters (EncryptedExtensions), Authentication (Certificate, CertificateVerify, Finished).

## Each message

| # | Message | Sender | Carries | Primitive involved | On the wire |
|---|---|---|---|---|---|
| 1 | ClientHello (§4.1.2) | Client | 32-byte random; `legacy_version` = 0x0303; `legacy_session_id`; list of cipher suites (AEAD + hash pairs); extensions, including `supported_versions`, `supported_groups`, `key_share` (one public value per group the client guesses), `signature_algorithms`, `server_name` | Key exchange group: client generates an ephemeral key pair and sends the public half | **Plaintext** |
| 2 | ServerHello (§4.1.3) | Server | 32-byte random; echo of session id; the one chosen cipher suite; `supported_versions` (selected version); `key_share` (the server's one public value, same group as a client share) | Key exchange group: server's ephemeral public value. Both sides can now compute the shared secret | **Plaintext** |
| 3 | EncryptedExtensions (§4.3.1) | Server | Extensions not needed to establish keys, e.g. ALPN and the `server_name` acknowledgement (table in §4.2). Mandatory in every handshake, may be empty | None of its own | Encrypted, server handshake key |
| 4 | Certificate (§4.4.2) | Server | Chain of DER-encoded X.509 certificates, server's own first; a trust-anchor certificate may be omitted. Per-certificate extensions may carry OCSP status and SCTs | Certificate chain. The signatures inside the certificates were made earlier by CAs and may be RSASSA-PKCS1-v1_5, RSASSA-PSS, ECDSA or EdDSA (§4.2.3) | Encrypted, server handshake key |
| 5 | CertificateVerify (§4.4.3) | Server | Signature algorithm id + signature over: 64 bytes of 0x20, the string `TLS 1.3, server CertificateVerify`, a 0x00 byte, then Transcript-Hash(ClientHello ... Certificate) | Digital signature with the private key matching the certificate: RSASSA-PSS, ECDSA or EdDSA. Hash for the transcript | Encrypted, server handshake key |
| 6 | Finished (§4.4.4) | Server | `verify_data` = HMAC(finished_key, Transcript-Hash(ClientHello ... CertificateVerify)), length = hash output length | HMAC with the cipher suite hash; finished_key comes from HKDF | Encrypted, server handshake key |
| 7 | Finished (§4.4.4) | Client | `verify_data` = HMAC over the transcript through the server Finished | Same as 6, with the client's finished_key | Encrypted, client handshake key |
| - | Application Data | Both | HTTP request and response | AEAD cipher | Encrypted, application keys |

Notes on what each proves:

- CertificateVerify is "explicit proof that an endpoint possesses the private key corresponding to its certificate" and gives integrity for the handshake so far (§4.4.3). The server does not sign its key share directly; it signs a hash of the whole transcript, which includes both key shares.
- Finished provides "authentication of the handshake and of the computed keys" (§4.4.4). Each side must verify the other's.
- A server may send application data right after its Finished, before receiving the client's (§4.4.4). A client sends its HTTP request after its own Finished.

### Messages that exist but are not part of the minimal flow

| Message | When it appears | Source |
|---|---|---|
| HelloRetryRequest + second ClientHello | Client sent no key share for a group the server accepts; costs one extra round trip | §4.1.4, §4.2.8 |
| CertificateRequest, client Certificate, client CertificateVerify | Client authentication (not used for ordinary HTTPS page loads) | §2 Figure 1, §4.3.2 |
| NewSessionTicket | Server may send any time after the client Finished, to enable later resumption. Encrypted under application keys. It is post-handshake, not part of the handshake proper | §4.6.1 |
| KeyUpdate | Post-handshake re-keying | §4.6.3 |
| EndOfEarlyData, `pre_shared_key`, `early_data` | Resumption and 0-RTT only | §2.2, §2.3, §4.5 |
| change_cipher_spec record | A dummy record with no cryptographic effect, sent for "middlebox compatibility"; must be ignored by the peer. If the client sends a non-empty session id the server MUST send it, so it shows up in real captures | Appendix D.4, §5 |
| Alerts, including `close_notify` | Errors and connection close | §6 |

## Primitives

### Key exchange group

- Negotiated by `supported_groups` (client's preference list) and `key_share` (actual public values) (§4.2.7, §4.2.8).
- The client sends shares speculatively. The server picks one group and replies with exactly one share (§4.2.8).
- Shares are ephemeral, which is why "all public-key based key exchange mechanisms now provide forward secrecy" (§1.2).
- Finite-field share: `Y = g^X mod p`, big-endian, left-padded to the size of p. Peers MUST check `1 < Y < p-1` (§4.2.8.1). Shared secret: the DH result Z, big-endian, left-padded to the size of p (§7.4.1).
- Elliptic-curve share: for secp curves an uncompressed point (`legacy_form = 4`, X, Y); for x25519 a 32-byte string, for x448 56 bytes (§4.2.8.2). Shared secret: the x-coordinate for secp curves; the raw function output for x25519/x448, with an all-zero check (§7.4.2).

### HKDF and the hash

- HKDF (RFC 5869) has two steps. `HKDF-Extract(salt, IKM) = HMAC-Hash(salt, IKM)` (RFC 5869 §2.2). `HKDF-Expand(PRK, info, L)` chains HMAC calls: `T(n) = HMAC-Hash(PRK, T(n-1) | info | n)` (RFC 5869 §2.3). So HKDF is HMAC, and HMAC is the hash, applied repeatedly.
- TLS wraps Expand as `HKDF-Expand-Label(Secret, Label, Context, Length)`, whose info is a struct of the length, the label prefixed with `"tls13 "`, and the context; and `Derive-Secret(Secret, Label, Messages) = HKDF-Expand-Label(Secret, Label, Transcript-Hash(Messages), Hash.length)` (§7.1).
- The hash is fixed by the cipher suite: SHA-256 for `TLS_AES_128_GCM_SHA256` (§7.1, Appendix B.4).
- The same hash is used three ways: Transcript-Hash, which is `Hash(M1 || M2 || ... || Mn)` over handshake messages without record headers (§4.4.1); HKDF; and the Finished HMAC.

### AEAD cipher

- "All ciphers are modeled as Authenticated Encryption with Associated Data" (§5.2). There is no separate MAC on records.
- A TLS 1.3 cipher suite names only an AEAD and a hash (Appendix B.4). Key exchange and signature are negotiated separately (§1.2).
- Suites defined by RFC 8446: `TLS_AES_128_GCM_SHA256` (MUST implement), `TLS_AES_256_GCM_SHA384` and `TLS_CHACHA20_POLY1305_SHA256` (SHOULD), `TLS_AES_128_CCM_SHA256`, `TLS_AES_128_CCM_8_SHA256` (Appendix B.4, §9.1). The IANA registry also lists two AEGIS suites from an Internet-Draft, Recommended = N.
- For AES-128-GCM: 16-byte key, 12-byte nonce, 16-byte authentication tag appended to the ciphertext (RFC 5116 §5.1).
- Per-record nonce: the 64-bit record sequence number, left-padded to the IV length, XORed with the static write IV. Sequence numbers restart at 0 whenever the key changes (§5.3).
- Additional data = the 5-byte record header (§5.2).

### Signature

- Schemes are negotiated by `signature_algorithms` (§4.2.3). Must implement: `rsa_pkcs1_sha256` (certificates only), `rsa_pss_rsae_sha256` (CertificateVerify and certificates), `ecdsa_secp256r1_sha256` (§9.1).
- RFC 8446 §4.4.3: "RSA signatures MUST use an RSASSA-PSS algorithm" in CertificateVerify, and SHA-1 MUST NOT be used there. RFC 9846 dropped the first sentence (see "Which spec is current").
- RSA is used **only to sign**. "Static RSA and Diffie-Hellman cipher suites have been removed" (§1.2); nothing in a TLS 1.3 handshake is encrypted with RSA.

### Certificate chain

- Type MUST be X.509v3 unless negotiated otherwise (§4.4.2.2). The server's list MUST be non-empty, its own certificate first (§4.4.2).
- How the client validates the chain against trust anchors is delegated to RFC 5280; RFC 8446 says only that trust anchors are "distributed independently" (§4.4.2).

## Key schedule

From the diagram in §7.1. With no PSK, the PSK input is a string of zeros and "Early Secret will still be HKDF-Extract(0, 0)".

| Stage | Computation | Derived from it | Transcript covered |
|---|---|---|---|
| 1. Early Secret | `HKDF-Extract(salt = 0, IKM = PSK or zeros)` | Only PSK and 0-RTT secrets, unused in a full handshake | - |
| 2. Handshake Secret | `HKDF-Extract(salt = Derive-Secret(Early Secret, "derived", ""), IKM = (EC)DHE shared secret)` | `client_handshake_traffic_secret` (`"c hs traffic"`), `server_handshake_traffic_secret` (`"s hs traffic"`) | ClientHello ... ServerHello |
| 3. Master Secret (Main Secret in RFC 9846) | `HKDF-Extract(salt = Derive-Secret(Handshake Secret, "derived", ""), IKM = 0)` | `client_application_traffic_secret_0` (`"c ap traffic"`), `server_application_traffic_secret_0` (`"s ap traffic"`), plus exporter and resumption secrets | ClientHello ... server Finished (resumption: ... client Finished) |

From each traffic secret (§7.3, §4.4.4):

```
write_key    = HKDF-Expand-Label(secret, "key", "", key_length)
write_iv     = HKDF-Expand-Label(secret, "iv", "", iv_length)
finished_key = HKDF-Expand-Label(handshake traffic secret, "finished", "", Hash.length)
```

So a full handshake produces **four key/IV pairs**: client and server, each for the handshake phase and for application data. Because the transcript hash feeds every traffic secret, two connections with the same DH secret but different Hellos get different keys.

## What is encrypted on the wire

- ClientHello and ServerHello are plaintext records of type handshake (22). This includes the server name (`server_name` is a ClientHello extension, §4.2 table), both randoms, the offered cipher suites and groups, and both public key shares.
- "All handshake messages after the ServerHello are now encrypted" (§1.2).
- Every encrypted record has the outer header `opaque_type = 23 (application_data)`, `legacy_record_version = 0x0303`, then a length. The real content type is the last non-zero byte inside the decrypted payload (§5.2, §5.4). An observer cannot tell an encrypted Certificate from encrypted HTTP data by the header.
- Version fields say TLS 1.2 (0x0303) in the record header and in `legacy_version` of both Hellos; the real version is in `supported_versions` (§4.1.2, §4.1.3, §4.2.1).
- Records may carry zero padding to hide lengths (§5.4).

## Permitted key exchange groups

### In the TLS 1.3 specification (§4.2.7; identical in RFC 9846)

| Family | Groups (code point) | Defined in |
|---|---|---|
| Elliptic curve (ECDHE) | secp256r1 (0x0017), secp384r1 (0x0018), secp521r1 (0x0019), x25519 (0x001D), x448 (0x001E) | FIPS 186-4 / RFC 7748 |
| Finite field (DHE) | ffdhe2048 (0x0100), ffdhe3072 (0x0101), ffdhe4096 (0x0102), ffdhe6144 (0x0103), ffdhe8192 (0x0104) | RFC 7919 |

Requirement levels (§9.1): **MUST** support secp256r1; **SHOULD** support X25519. No ffdhe group is required.

### ffdhe groups (RFC 7919)

- They are ordinary Diffie-Hellman modulo a prime: public value `g^X mod p` (RFC 8446 §4.2.8.1).
- Every group uses generator `g = 2` and a safe prime p, with group size `q = (p-1)/2` (RFC 7919 Appendix A.1 to A.5).
- The groups are fixed and named. The server no longer sends p and g; RFC 7919 §1 explains that a client "receiving an arbitrary p and g has no efficient way to verify" them. RFC 8446 §1.2 lists "custom Ephemeral Diffie-Hellman (DHE) groups" among removed features.
- Estimated symmetric-equivalent strength: ffdhe2048 103 bits, ffdhe3072 125, ffdhe4096 150, ffdhe6144 175, ffdhe8192 192 (RFC 7919 Appendix A).
- Cost on the wire: an ffdhe2048 share is 256 bytes (padded to the size of p); an x25519 share is 32 bytes.

### IANA "TLS Supported Groups" registry (read 2026-12-02)

| Group | Recommended |
|---|---|
| secp256r1, secp384r1, x25519, x448 | Y |
| X25519MLKEM768 (4588, RFC 10024) | Y |
| secp521r1 | N |
| ffdhe2048 ... ffdhe8192 | N |
| brainpool*tls13, curveSM2, GOST, pure ML-KEM, other hybrids | N |

- The registry is shared with TLS 1.2, so it also holds old curves that TLS 1.3 does not use (many marked D, discouraged).
- Groups added since RFC 8446 include post-quantum hybrids. RFC 10024 (August 2026) defines X25519MLKEM768, SecP256r1MLKEM768 and SecP384r1MLKEM1024, combining ML-KEM with ECDHE.
- "Recommended = N" does not mean forbidden or broken; it means the IETF has not recommended it for general use.

### What this means for a walkthrough built on the Diffie-Hellman Primitive

A handshake whose key exchange is ffdhe2048 is a real, spec-conformant TLS 1.3 handshake. It is honest to animate it with classic modular-exponentiation DH. It is not honest to present it as the typical or the required choice: the spec's required group is an elliptic curve, and the published example traces (RFC 8448) all use x25519.

## Mapping to the v1 Primitives

| v1 Primitive | Role in TLS 1.3 | Fit |
|---|---|---|
| SHA-256 | Transcript hash, HKDF, Finished HMAC (with a `_SHA256` suite) | Direct. Used as is |
| Diffie-Hellman | Key exchange with an ffdhe group | Direct but atypical. The common case is the same idea on an elliptic curve |
| AES | Block cipher inside AES-GCM | Partial. GCM adds a counter mode and an authentication tag; "AES" alone does not describe record protection |
| RSA | Signature in CertificateVerify (RSASSA-PSS) and in certificates | Partial. Signing only; an RSA encrypt/decrypt walkthrough does not correspond to any TLS 1.3 step |

Not v1 Primitives but required: HMAC and HKDF (both reducible to SHA-256), the AEAD mode, X.509 certificates, and elliptic-curve groups if the typical case is shown.

## What a simplified walkthrough can omit

### Safe to leave out entirely

These are optional or situational in the spec, so a handshake without them is still a complete, real one.

- Resumption, PSK, 0-RTT, EndOfEarlyData (§2.2, §2.3).
- HelloRetryRequest (§4.1.4).
- Client authentication (§4.3.2).
- Post-handshake messages: NewSessionTicket, KeyUpdate (§4.6).
- Alerts and connection close (§6).
- Record padding (§5.4).
- Exporter and resumption secrets (§7.1, §7.5).
- OCSP and SCT certificate extensions (§4.4.2.1).
- Extensions beyond the mandatory core.
- Cipher suites and groups other than the one being shown.

### Safe to summarise at High level, with care

| Topic | A summary that stays true | Why care is needed |
|---|---|---|
| Key schedule | "Both sides feed the shared secret and a hash of the messages so far through a key derivation function to get separate keys for each direction, first for the rest of the handshake, then for application data" | There are four keys, not one, and the shared secret is never used as a key directly |
| Early Secret | Skip it, or say the first stage is a placeholder when no pre-shared key exists | It is still computed (`HKDF-Extract(0, 0)`), so Low level values must include it or they will not reproduce |
| HKDF | "A key derivation function built from SHA-256" | True via HMAC (RFC 5869 §2) |
| AEAD | "AES in an authenticated mode (GCM) that both encrypts and detects tampering" | Saying only "encrypted with AES" omits integrity and the mode |
| Certificate validation | "The client checks the chain leads to a certificate authority it already trusts and that the name matches" | The details live in RFC 5280, outside RFC 8446 |
| CertificateVerify | "The server signs a hash of the whole conversation so far with its certificate's private key" | It is not a signature over the key share alone |
| change_cipher_spec | Omit at High level | It appears in real captures; at Low level it needs a one-line note that it is a compatibility dummy |

### Statements that would be false

- "The client encrypts a secret with the server's RSA public key." That is TLS 1.2 static RSA, removed in 1.3 (§1.2).
- "The certificate is sent in the clear." It is encrypted under the server handshake key (§2 Figure 1).
- "The Diffie-Hellman result is the session key" or "there is one session key." See the key schedule.
- "The handshake takes two round trips." A full handshake is 1-RTT (§2).
- "The whole handshake is encrypted" or "the site name is hidden." Both Hellos, including `server_name`, are plaintext in RFC 8446.
- "TLS 1.3 uses X25519" as a rule. It is one of ten permitted groups and only a SHOULD.
- "Finite-field Diffie-Hellman is not allowed in TLS 1.3." It is allowed with the five ffdhe groups.
- "ChangeCipherSpec turns on encryption." In 1.3 it does nothing (Appendix D.4).
- "The record says it is a handshake message." Encrypted records are all labelled application_data (§5.2).

### Low level caveats

- Wire bytes will show 0x0303 (TLS 1.2) version fields and type 23 on encrypted handshake records. These need a short explanation rather than being hidden.
- RFC 8448 gives complete byte-level traces of a "Simple 1-RTT Handshake" using x25519, an RSA server certificate, and intermediate key-schedule values. It is the reference for checking computed values. It contains no ffdhe trace.

## Not verified

- **How widely ffdhe groups are deployed for TLS 1.3 in browsers and servers.** The RFCs and IANA say what is permitted and recommended, not what is implemented. This needs checking against browser and library source or documentation before the walkthrough claims a real site would negotiate ffdhe.
- **RFC 9963** ("Legacy RSASSA-PKCS1-v1_5 Code Points for TLS 1.3") was not read; only RFC 9846's reference to it was.
- **Encrypted Client Hello** and any other post-8446 mechanism that hides the server name was not researched; the plaintext-SNI statement is scoped to RFC 8446.
- RFC 9846 was compared with RFC 8446 only for the group list, mandatory-to-implement list, key schedule naming, and signature rules. Section numbers given for RFC 9846 are approximate where marked "area".
- X.509 path validation (RFC 5280), HMAC (RFC 2104), and the internals of GCM were not read.

## Sources

- RFC 8446, The Transport Layer Security (TLS) Protocol Version 1.3: https://www.rfc-editor.org/rfc/rfc8446
- RFC 9846, The Transport Layer Security (TLS) Protocol Version 1.3 (obsoletes 8446): https://www.rfc-editor.org/rfc/rfc9846
- RFC 7919, Negotiated Finite Field Diffie-Hellman Ephemeral Parameters for TLS: https://www.rfc-editor.org/rfc/rfc7919
- RFC 5869, HMAC-based Extract-and-Expand Key Derivation Function (HKDF): https://www.rfc-editor.org/rfc/rfc5869
- RFC 5116, An Interface and Algorithms for Authenticated Encryption (§5.1 only): https://www.rfc-editor.org/rfc/rfc5116
- RFC 8448, Example Handshake Traces for TLS 1.3 (headings and setup only): https://www.rfc-editor.org/rfc/rfc8448
- RFC 10024, PQ/T Hybrid Key Agreement Mechanisms for TLS 1.3 (abstract only): https://www.rfc-editor.org/rfc/rfc10024
- IANA TLS Supported Groups registry: https://www.iana.org/assignments/tls-parameters/tls-parameters.xhtml#tls-parameters-8
- IANA TLS Cipher Suites registry: https://www.iana.org/assignments/tls-parameters/tls-parameters.xhtml#tls-parameters-4
