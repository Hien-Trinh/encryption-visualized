# Official test vectors with intermediate values

Research for issue #4. Question: which official sources give test vectors for AES-128, SHA-256, RSA and Diffie-Hellman, and which include intermediate values per round or step?

Researched 2026-12-02. Every source below was fetched and read on that date unless marked **not verified**.

## Answer in short

| Primitive | Official per-step vectors exist? | Use this |
|---|---|---|
| AES-128 | Yes, three independent sets | FIPS 197 Appendix A (key expansion), Appendix B (cipher), original FIPS 197 Appendix C.1 (cipher + both inverse ciphers), NIST `AES_Core128.pdf` |
| SHA-256 | Yes | NIST `SHA256.pdf` example values: message schedule input and `a..h` after every one of the 64 rounds, for a one-block and a two-block message |
| RSA | No per-step vectors, and nothing at toy size | Final-output only, 2048-bit and up (CAVP, ACVP). The only primary-source toy example is the 1978 RSA paper (n = 2773) |
| Diffie-Hellman | No per-step vectors, and nothing at toy size | Final-output only, 1024-bit and up (RFC 5114 Appendix A, NIST SP 800-56A examples, ACVP). No official toy example found |

Consequence: AES and SHA-256 **Low level** views can be checked at every step against NIST values. RSA and Diffie-Hellman toy-number steps cannot be checked against any official vector; see [Checking the toy primitives](#checking-the-toy-primitives).

## AES-128

### FIPS 197 (2023 update), Appendix A.1 and Appendix B

- URL: <https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.197-upd1.pdf>
- **Appendix A.1, "Expansion of a 128-bit Key"**: key `2b7e151628aed2a6abf7158809cf4f3c`. A table for `i` = 4..43 with one column per sub-step: `temp`, after `RotWord()`, after `SubWord()`, `Rcon[i/Nk]`, after XOR with Rcon, `w[i-Nk]`, and the resulting `w[i]`. This is per-step, finer than per-round. (A.2 and A.3 do the same for 192 and 256-bit keys.)
- **Appendix B, "Cipher Example"**: input `3243f6a8885a308d313198a2e0370734`, same key as A.1. For each of rounds 1..10 it shows the state as a 4x4 byte matrix at: start of round, after SubBytes, after ShiftRows, after MixColumns, and the round key value. Output `3925841d02dc09fbdc118597196a0b32`. Encryption only.
- **Appendix C** in this edition is one sentence pointing to the NIST example-values site (below). The change log (Appendix D, item 23) says the examples "were removed in favor of a reference to the detailed example vectors".
- Intermediate values: **yes, per step** (A.1 and B).
- Format note: Appendix B prints states as matrices in column-major order (first input byte top-left, second byte below it), so a flat hex string must be read down the columns.

### Original FIPS 197 (2001), Appendix C.1

- URL: <https://csrc.nist.gov/files/pubs/fips/197/final/docs/fips-197.pdf>
- **C.1 "AES-128 (Nk=4, Nr=10)"**: plaintext `00112233445566778899aabbccddeeff`, key `000102030405060708090a0b0c0d0e0f`, ciphertext `69c4e0d86a7b0430d8cdb78070b4c55a`.
- One flat 32-hex-digit line per step, labelled `round[r].start`, `.s_box`, `.s_row`, `.m_col`, `.k_sch`, plus `input` and `output`. Easiest of all the AES sources to parse into fixtures.
- Also covers the **Inverse Cipher** (`istart`, `is_box`, `is_row`, `ik_sch`, `ik_add`) and the **Equivalent Inverse Cipher** (adds `im_col`), which Appendix B does not.
- Intermediate values: **yes, per step**, encrypt and decrypt.
- Caveat: this edition is superseded by the 2023 update, which dropped these tables. The algorithm is unchanged, so the values remain valid.

### NIST "Example Values" for AES

- Index: <https://csrc.nist.gov/projects/cryptographic-standards-and-guidelines/example-values>
- AES-128 file: <https://csrc.nist.gov/CSRC/media/Projects/Cryptographic-Standards-and-Guidelines/documents/examples/AES_Core128.pdf>
- This is what the current FIPS 197 Appendix C points to. Key `2b7e151628aed2a6abf7158809cf4f3c`; four plaintext blocks (the SP 800-38A blocks, first is `6bc1bee22e409f96e93d7e117393172a`, ciphertext `3ad77bb40d7a3660a89ecaf32466ef97`).
- For every block, encryption and decryption: initial `KeyAddition`, then per round `Substitution`, `ShiftRow`, `MixColumn`, `KeyAddition`.
- Intermediate values: **yes, per step**. It does **not** show the key expansion or the round keys themselves (the file has no key-schedule section), so use FIPS 197 A.1 for that.
- The same index links `AES_ModesA_All.pdf`, `AES_CBC.pdf` and others for modes of operation; out of scope here.

### NIST CAVP (AESAVS)

- Page: <https://csrc.nist.gov/projects/cryptographic-algorithm-validation-program/block-ciphers>
- Spec: <https://csrc.nist.gov/CSRC/media/Projects/Cryptographic-Algorithm-Validation-Program/documents/aes/AESAVS.pdf>
- Downloads: `KAT_AES.zip` (Known Answer Tests: GFSbox, KeySbox, Variable Key, Variable Text), `aesmmt.zip` (Multi-block Message Test), `aesmct.zip` (Monte Carlo Test), `aesmct_intermediate.zip`.
- Intermediate values: **no round states.** The "intermediate" MCT file is, per the page, "the output for each of the first five (5) iterations of the 10,000 as well as the final (10,000th) output", meaning whole-cipher outputs along the Monte Carlo chain, not states inside a round.
- Use: broad final-output coverage (many keys and plaintexts) to complement the few per-step examples.
- Not verified: the zip files themselves were not downloaded; contents are as described by the page and AESAVS.

### NIST ACVP

- Specs: <https://pages.nist.gov/ACVP/> (AES: <https://pages.nist.gov/ACVP/draft-celi-acvp-symmetric.html>)
- Sample vectors (JSON): <https://github.com/usnistgov/ACVP-Server/tree/master/gen-val/json-files/ACVP-AES-ECB-1.0>
- Test cases carry only `tcId`, `key`, `pt`, `ct`, grouped as GFSBox / KeySBox / VarTxt / VarKey for 128, 192 and 256-bit keys.
- Intermediate values: **no.** Machine-readable successor to the CAVP files; same use.
- Not verified: only the first 100 KB of the 619 KB file was read, so Monte Carlo groups later in the file were not seen.

## SHA-256

### FIPS 180-4

- URL: <https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.180-4.pdf> (landing page <https://csrc.nist.gov/pubs/fips/180-4/upd1/final>)
- The standard defines the algorithm and constants. The landing page links no examples; the worked examples live on the example-values site.
- Intermediate values: **none in the standard itself.**
- Not verified: the PDF body was not read in this pass; the claim rests on the landing page and on NIST hosting the examples separately.

### NIST "Example Values" for SHA-256

- URL: <https://csrc.nist.gov/CSRC/media/Projects/Cryptographic-Standards-and-Guidelines/documents/examples/SHA256.pdf> (labelled "FIPS 180-2 SHA-256" on the index; SHA-256 is unchanged in 180-4)
- Two examples:
  - One-block: `"abc"` → `ba7816bf 8f01cfea 414140de 5dae2223 b00361a3 96177a9c b410ff61 f20015ad`
  - Two-block: `"abcdbcdecdefdefgefghfghighijhijkijkljklmklmnlmnomnopnopq"` → `248d6a61 d20638b8 e5c02693 0c3e6039 a33ce459 64ff2167 f6ecedd4 19db06c1`
- For each block it lists: the initial hash value `H[0..7]`, the padded block as `W[0..15]`, the eight working variables `A..H` after each round `t=0..63`, and the feed-forward additions (`H[0] = 6A09E667 + 506E3058 = BA7816BF`, etc.). The two-block example shows the intermediate hash carried from block 1 into block 2.
- Intermediate values: **yes, per round.**
- Gaps: the expanded message schedule `W[16..63]` is **not** printed, and neither are `T1`, `T2`, `Ch`, `Maj`, `Σ0`, `Σ1` within a round. These are checked indirectly: any error in them changes `A` or `E` on the same round.
- Related: `SHA2_Additional.pdf` on the same index is explicitly "without intermediate values".

### NIST CAVP (SHAVS)

- Page: <https://csrc.nist.gov/projects/cryptographic-algorithm-validation-program/secure-hashing>
- Spec: <https://csrc.nist.gov/CSRC/media/Projects/Cryptographic-Algorithm-Validation-Program/documents/shs/SHAVS.pdf>
- Downloads: `shabytetestvectors.zip`, `shabittestvectors.zip`. Three test types: Short Messages, Selected Long Messages, and Pseudorandomly Generated Messages (Monte Carlo: 100,000 chained digests with a checkpoint every 1,000).
- Intermediate values: **no round states.** Monte Carlo checkpoints are whole digests.
- Use: final-digest coverage across message lengths, which exercises padding edge cases (lengths 55, 56, 64 bytes) that the two worked examples do not.
- Not verified: zip contents not downloaded.

### NIST ACVP

- Spec: <https://pages.nist.gov/ACVP/draft-celi-acvp-sha.html>
- Sample vectors: <https://github.com/usnistgov/ACVP-Server/tree/master/gen-val/json-files/SHA2-256-1.0>
- Test cases carry only `tcId`, `msg`, `len`, `md`.
- Intermediate values: **no.**
- Not verified: only the first 100 KB of about 1 MB was read.

## RSA

Honest summary: official RSA vectors exist, but all are at real key sizes (2048 bits and up, with some legacy 1024) and give inputs and final outputs only. None is usable on screen at toy size, and none shows the steps of key generation or modular exponentiation.

### RFC 8017 (PKCS #1 v2.2)

- URL: <https://www.rfc-editor.org/rfc/rfc8017>
- Defines the primitives RSAEP / RSADP / RSASP1 / RSAVP1 and the padding schemes. Contains **no test vectors** and no worked numeric example; the only hex is fixed constants (empty-label hashes, DigestInfo prefixes).
- Intermediate values: **none.**
- Not verified: RSA Laboratories once distributed companion OAEP/PSS vector files for PKCS #1 v2.1. They are not referenced from the RFC and no first-party URL was found, so they are not relied on here. They concern padding, which the toy view does not show anyway.

### NIST CAVP (RSA2VS, FIPS 186-4)

- Page: <https://csrc.nist.gov/projects/cryptographic-algorithm-validation-program/digital-signatures>
- Spec: <https://csrc.nist.gov/CSRC/media/Projects/Cryptographic-Algorithm-Validation-Program/documents/dss2/rsa2vs.pdf>
- Downloads: `186-3rsatestvectors.zip`, `186-2rsatestvectors.zip`. Covers key generation, signature generation and signature verification.
- Intermediate values: **not for the arithmetic.** RSA2VS mentions "intermediate values" only for prime generation (auxiliary primes `p1`, `p2`, `q1`, `q2` leading to `p`, `q`, `n`, `d`), at real key sizes.
- Not verified: zip contents and exact modulus sizes not checked.

### NIST ACVP

- Spec: <https://pages.nist.gov/ACVP/draft-celi-acvp-rsa.html>
- Sample vectors: <https://github.com/usnistgov/ACVP-Server/tree/master/gen-val/json-files> (folders `RSA-DecryptionPrimitive-Sp800-56Br2`, `RSA-decryptionPrimitive-1.0`, `RSA-SignaturePrimitive-2.0`, `RSA-KeyGen-FIPS186-5`, `RSA-SigGen-*`, `RSA-SigVer-*`).
- The decryption-primitive vectors are the closest official match to "textbook RSA": each case gives `n`, `e`, `d`, `p`, `q`, `ct` and expected `pt`, with no padding. Modulus sizes seen: 2048 and 3072 bits.
- Intermediate values: **no** (the CRT fields `dmp1`, `dmq1`, `iqmp` are present but empty).
- Use: these can validate a BigInt `modpow` implementation at real size, which is the same code path the toy numbers run through.
- Not verified: only the first 100 KB of 408 KB was read.

### NIST example values

- The example-values index lists RSA under FIPS 186-4 but links **no** RSA example file.

### The 1978 RSA paper (primary source, not a standards vector)

- URL: <https://people.csail.mit.edu/rivest/Rsapaper.pdf> — Rivest, Shamir, Adleman, "A Method for Obtaining Digital Signatures and Public-Key Cryptosystems", Section VIII "A Small Example".
- `p = 47`, `q = 59`, `n = 2773`, `φ(n) = 2668`, `d = 157`, `e = 17`. Message block `M = 920` encrypts to `C = 948`; the full message "ITS ALL GREEK TO ME" (blank = 00, A = 01, ...) encrypts to `0948 2342 1084 1444 2663 2390 0778 0774 0219 1655`.
- Intermediate values: **partly.** It shows the extended-Euclid steps that derive `e` from `d` and the square-and-multiply shape of `M^17`, but not each intermediate product.
- This is the only toy-sized RSA example found in a primary source. It is authoritative as the inventors' own example, but it is not an "official test vector".

## Diffie-Hellman

Honest summary: official finite-field DH vectors exist only at 1024 bits and up, and give private keys, public keys and the shared secret only. No official toy-sized example and no per-step values were found.

### RFC 5114, Appendix A

- URL: <https://www.rfc-editor.org/rfc/rfc5114>
- Test data for three MODP groups: 1024-bit prime with 160-bit subgroup, 2048/224, 2048/256. Each gives `xA`, `yA`, `xB`, `yB` and shared secret `Z`. The RFC says the data is a subset of the NIST SP 800-56A examples.
- Intermediate values: **no.**
- The best official "plain DH" vector: both key pairs and the secret, no protocol wrapping.

### NIST SP 800-56A example values (FFC)

- URL: <https://csrc.nist.gov/CSRC/media/Projects/Cryptographic-Standards-and-Guidelines/documents/examples/KS_FFC_All.pdf>
- Same three parameter sizes. Per scheme (dhHybrid1, dhEphem, and others) it gives `P`, `Q`, `G`, private and public keys, the shared secret(s) `Z` / `Zs` / `Ze`, then key-derivation and key-confirmation values.
- Intermediate values: **protocol-level only** (Z, KDF input, derived key, MAC tag). Nothing inside the modular exponentiation.

### RFC 3526 and RFC 7919

- URLs: <https://www.rfc-editor.org/rfc/rfc3526>, <https://www.rfc-editor.org/rfc/rfc7919>
- Group parameters only (primes from 1536 and 2048 bits up, generator 2). **No test vectors.**

### RFC 2631

- URL: <https://www.rfc-editor.org/rfc/rfc2631>
- Gives the formula `ZZ = g^(xb*xa) mod p` but no numbers for it. Its two numeric examples are key-derivation only and start from a given `ZZ`.

### NIST ACVP

- Specs: <https://pages.nist.gov/ACVP/draft-hammett-acvp-kas-ssc-ffc.html>, <https://pages.nist.gov/ACVP/draft-hammett-acvp-safe-primes.html>
- Sample vectors: <https://github.com/usnistgov/ACVP-Server/tree/master/gen-val/json-files/KAS-FFC-SSC-Sp800-56Ar3> (also `safePrimes-keyGen-1.0`, `safePrimes-keyVer-1.0`).
- dhEphem cases give `p`, `q`, `g` at group level and both parties' ephemeral private/public keys plus shared secret `z`. All 2048-bit.
- Intermediate values: **no.**

### Toy-sized DH

- No official or primary-source toy example was found. Not verified: the original Diffie-Hellman 1976 paper was not read in this pass.

## Checking the toy primitives

Because no official vector covers toy-sized RSA or Diffie-Hellman, their steps have to be checked another way. What the sources above support:

1. **Real-size final-output check.** Run the same step-emitting implementation on an official real-size vector (ACVP RSA decryption primitive; RFC 5114 Appendix A for DH) and compare the final output. This validates the arithmetic the toy numbers flow through.
2. **Toy-size anchor for RSA.** The 1978 paper's `n = 2773` example gives known-good key values and ciphertext.
3. **Mathematical identities.** Toy steps are small enough that each one is checkable by definition: `e·d ≡ 1 (mod φ(n))`, `(M^e)^d ≡ M (mod n)`, and for DH `(g^a)^b ≡ (g^b)^a (mod p)`.

## Cross-checks run

Final values quoted above were recomputed locally with independent implementations (Python `hashlib`, Python `pow`, OpenSSL `aes-128-ecb`) and matched:

- SHA-256 of both example messages.
- AES-128 for the Appendix B, Appendix C.1 and `AES_Core128.pdf` first-block key/plaintext pairs.
- RSA paper: `920^17 mod 2773 = 948`, `948^157 mod 2773 = 920`, `17·157 mod 2668 = 1`.

Intermediate (per-round) values were read from the sources but not independently recomputed.
