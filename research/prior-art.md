# Prior art in cryptography visualizers

Research for issue #5. Checked 2026-12-02 against the tools themselves (opened in a browser and operated, or their own source/README), not third-party write-ups. Vocabulary follows `GLOSSARY.md` (primitive, protocol, high level, low level).

Each entry says how it was observed:

- **Ran** = opened in a browser and operated.
- **Source** = read the tool's own shipped script or README; behaviour not watched.
- **Static** = read the served HTML only.

## Short answer

- No single tool covers all five topics, and none offers the same topic at both a high level and a low level with a switch between them. Each one picks a level and stays there.
- Best low level per topic: CrypTool-Online "AES (step-by-step)" (AES), CrypTool-Online "RSA (explained step by step)" (RSA), sha256algorithm.com (SHA-256), The Illustrated TLS 1.3 Connection and bytebybyte.dev (TLS 1.3).
- Best high level per topic: the Rijndael/AES Animation (AES), paint-mixing labs (Diffie-Hellman).
- Diffie-Hellman is the gap: only small classroom tools exist, with toy numbers. CrypTool-Online has no Diffie-Hellman, TLS or (on its current site) AES app.
- Common failings: walls of hex or bits with no plain-language layer; no stepping (everything rendered at once); toy or fixed inputs; desktop-only layouts; no link from a protocol step to the primitive it uses.

## Coverage

| Tool | AES | RSA | DH | SHA-256 | TLS 1.3 |
|---|---|---|---|---|---|
| CrypTool-Online AES Animation (Rijndael Animation port) | high level | | | | |
| CrypTool-Online AES (step-by-step) | low level | | | | |
| CrypTool-Online RSA (explained step by step) | | low level, toy numbers | | | |
| CrypTool-Online RSA visual / RSA didactic | | number theory / calculator | | | |
| CrypTool-Online SHA256 (legacy) | | | | low level | |
| sha256algorithm.com | | | | low level | |
| in3rsha/sha256-animation | | | | low level (terminal) | |
| The Illustrated TLS 1.3 Connection | | | X25519 values only | | low level |
| bytebybyte.dev (subtls) | | | ECDH values only | | low level, live |
| Hands-on X25519 (x25519.xargs.org) | | | elliptic-curve DH | | |
| Paint-mixing DH tools (three) | | | high level, toy numbers | | |

## AES

### CrypTool-Online: AES Animation (port of Enrique Zabala's Rijndael Animation)

- URL: <https://legacy.cryptool.org/en/cto/aes-animation> (app frame: <https://legacy.cryptool.org/_ctoApps/aes-animation/frame.html>). `www.cryptool.org/en/cto/aes-animation` redirects to the legacy site; the current CrypTool-Online index (<https://www.cryptool.org/en/cto/>) no longer lists any AES app. The legacy site labels itself "This website is outdated".
- Origin: Zabala's Flash animation (2003, v4 with slide controller; HTML5 version 2019) and Rijndael Inspector (2008, Flash, 128-bit block, made for CrypTool): <https://formaestudio.com/rijndaelinspector/>. The CrypTool version is a PixiJS re-implementation whose values follow the user's input (stated in the app's own page-1 text).
- Observed: **Source**. The canvas stayed on "loading..." in my browser pane, so the animation itself was not watched. Everything below is from the strings in the app's shipped `main.js`.
- Step breakdown (15 pages, a linear timeline):
  1. Intro
  2. Encryption overview (plaintext + cipher key in, ciphertext out)
  3. Encryption process and cipher key (state and key as 4x4 byte arrays)
  4. A) Encryption process (section title)
  5. Process overview: initial round (AddRoundKey), 9 main rounds (SubBytes, ShiftRows, MixColumns, AddRoundKey), final round (no MixColumns)
  6. The four transformation types
  7. SubBytes (round 1, S-box as "byte substitution table")
  8. ShiftRows (rotate by 1, 2, 3 bytes)
  9. MixColumns
  10. AddRoundKey
  11. Rounds 1-5 (state after each transformation)
  12. Rounds 6-10, ciphertext
  13. B) Key schedule (section title)
  14. Key expansion (RotWord, SubBytes, Rcon, XOR with W[i-4])
  15. Finish page (jump back to encryption or key schedule)
- Controls: play/pause, jump backwards/forwards by a configurable number of seconds, direct page navigation, speed, theme, EN/DE. Input form: plaintext (ASCII or hex) and a 32-hex-char key.
- Lowest level: 4x4 state matrices in hex after each transformation of each round, plus round keys. The four transformations are shown in detail once (round 1), then rounds 1-10 are shown as before/after grids.
- Does badly / omits:
  - AES-128 only; only the first block is animated (longer input is ECB-encrypted into the output field).
  - MixColumns is not computed visibly: the page's info text says only that the four bytes of a column "are combined using an invertible linear transformation", and page 1 sends the reader to "the according literature" for the maths.
  - No decryption, no modes, no padding.
  - Time-based (seek by seconds), not discrete Step/Back.
  - Key schedule comes after the rounds that consume it, so round keys appear before they are explained.

### CrypTool-Online: AES (step-by-step)

- URL: <https://legacy.cryptool.org/en/cto/aes-step-by-step> (legacy site only).
- Observed: **Ran** (page rendered with its default "colored AES-128" vector; I did not tap bytes, so the dependency highlight and "Calculation" dialog are described from the page's own text only).
- Step breakdown: not a stepper. One long page with collapsible sections: Configuration (variant/test-vector presets, number of rounds, S-box, permutation, chaining None/CBC/ECB, IV), Key, Expanded Key, Input, Encoding Rounds, Encoded, Reference, Decoding Rounds, Decoded. Each round lists six rows: input to round, after S-Box, after permutation, after mult, used subkey, after mix with key.
- Lowest level: every state byte of every round in hex, for AES-128/192/256, with FIPS and ECB/CBC test vectors. Tapping a byte shows the earlier bytes it depends on ("backwards dependence"). S-box, permutation and round count are editable, so the reader can break the cipher and see the effect.
- Does badly / omits:
  - No narrative and no animation: a reference dump, unreadable without already knowing AES.
  - Uses its own names ("permutation", "mult", "mix with key") instead of ShiftRows, MixColumns, AddRoundKey.
  - Bytes are laid out as a flat row of 16, not the 4x4 state, so ShiftRows and MixColumns have no visible geometry.
  - Input must be whole 16-byte blocks; no padding.

## RSA

### CrypTool-Online: RSA (explained step by step)

- URL: <https://www.cryptool.org/en/cto/rsa-step-by-step/> (client-rendered web component; a plain fetch returns only the title).
- Observed: **Ran**.
- Step breakdown:
  - Step 1: Set prime numbers (p, q; defaults 11 and 13)
  - Step 2: Calculate key values
    - 2.1 n = p * q (and its bit length)
    - 2.2 phi(n) = (p-1)(q-1)
    - 2.3 choose e, check gcd(e, phi(n)) = 1
    - 2.4 d = inverse of e mod phi(n)
    - Resulting keys: private (n, d), public (n, e)
  - Step 3: Encrypt, c = m^e mod n
  - Step 4: Decrypt, m' = c^d mod n
- Lowest level: each formula shown symbolically, then with the numbers substituted, then the result (for example `c = 88^17 mod 143 = 121`). All inputs are editable and everything recomputes. Side notes cover key-length guidance (BSI TR-02102-1), Carmichael's lambda as the practical alternative to phi, why e is usually a sparse number, and signatures as the same operation in the other order.
- Does badly / omits:
  - Textbook RSA only. The page says so itself: it "shows the pure algorithm, which works only with integers and does not encrypt text messages". No padding (OAEP/PSS), no hybrid use, nothing on why textbook RSA is unsafe.
  - The two hard computations are named but not shown: d is "calculated with the extended Euclidean algorithm" with no working, and modular exponentiation appears only as a result.
  - No actors (who holds which key), no animation, no stepping: a static worksheet.
  - Toy primes; no view of a real 2048-bit key.

### CrypTool-Online: RSA visual and RSA didactic

- URLs: <https://www.cryptool.org/en/cto/rsa-visual/>, <https://www.cryptool.org/en/cto/rsa-didactic/>. Observed: **Ran** (opened, tabs and tables of contents read; tutorials not worked through).
- RSA visual: three geometric views (RSA-2D, two-line mapping, circle mapping), each with a Guide and an Experiment tab. The guide's contents are number theory (Chinese remainder theorem, zero divisors, calculation of phi, orbits, a series of "misconception" pages). It explains why RSA works, not the steps of using it, and assumes mathematical appetite.
- RSA didactic: a calculator with three tabs (Generate keys, Encrypt & decrypt, Manage keys), generating up to real-sized keys and encoding text to numbers. No step sequence.
- Neither is a model for our step breakdown. RSA didactic's split into three tabs is a usable grouping of RSA's operations.

## Diffie-Hellman

CrypTool-Online has no Diffie-Hellman app on either its current or legacy index. What exists is small classroom tooling.

### Paint-mixing tools

Observed: **Ran** (opened, default state read; not every step clicked through).

- Diffie-Hellman Paint Lab: <https://sands-mvcc.github.io/MVCC/diffie.html>
  - Actors: Alice, Bob, a public channel in the middle, and Eve with a "notebook" listing what she has seen.
  - Steps: 1 Agree on a public paint, 2 Pick secret paints, 3 Mix and send, 4 Add your own secret. Back / Next step buttons; later panels are locked until their step.
  - Two toggles: "Show the math under each paint" and "See only what Eve sees". A closing section titled "Where the paint analogy breaks".
- Diffie-Hellman Key Exchange Simulator: <https://bytelipi-steam-labs.github.io/Diffie-Hellman-Key-Exchange/>
  - Steps: 1 Publicly agreed numbers (p, g), 2 private keys a and b, 3 Alice's public key A = g^a mod p, 4 Bob's public key B = g^b mod p, 5 the shared secret (B^a mod p and A^b mod p). Alice and Bob columns with arrows for A and B between them; a colour swatch beside each number.
  - Lowest level: formula, then substituted numbers, then result (`5^15 mod 997 = 343`). Defaults p = 997, g = 5.
- Chemeketa Diffie-Hellman Visualizer: <https://computerscience.chemeketa.edu/courses/cs160/nine-algorithms/diffiehellman/sharedsecretcolorapp/>
  - No steps. One diagram of overlapping colour regions with walls, and a view switch: Your View / Arnold's View / Public View / All Views. "Show Math" adds private number, public base and public clock (modulus).
- Does badly / omits (all three):
  - Toy numbers only; nothing at real size, nothing on choosing p and g.
  - No authentication, so no mention that plain Diffie-Hellman is open to a person in the middle.
  - The shared secret is the end of the story: no key derivation, no link to its use in TLS.
  - Only finite-field DH; none shows the elliptic-curve form that TLS 1.3 actually uses.

### Hands-on: X25519 Key Exchange

- URL: <https://x25519.xargs.org/> (same author as The Illustrated TLS 1.3 Connection). Observed: **Static** (server-rendered text read; calculators not operated).
- Sections: Overview, Math on the curve, Hands on, Odds and ends. Interactive calculators: secret-key multiplier (n times base point x = 9, with +1, x2 and Clamp buttons), public-key multiplier, y-coordinate calculator.
- Lowest level: x-coordinate scalar multiplication mod 2^255 - 19 and bit-level clamping. No Montgomery ladder or field arithmetic (it points to RFC 7748).
- Does badly / omits: no actors or message flow; examples use secrets 7 and 5; says key derivation and authentication are needed but shows neither.

## SHA-256

### sha256algorithm.com

- URL: <https://sha256algorithm.com/>, source <https://github.com/dmarman/sha256algorithm> (React, create-react-app).
- Observed: **Ran** (typed "abc", jumped to the last step and stepped back).
- Step breakdown: one global step counter. For a one-block message the last step is 113. Step 0 is the padded message block; the following steps fill the message schedule one word at a time (w16 to w63 each computed from sigma0, sigma1 and two earlier words); the remaining steps are the 64 compression rounds; the last adds the working variables into the hash values.
- Layout: all stages on screen at once in columns (message block and padding rules, message schedule w0-w63, working variables a-h with the Sigma1 / Choice / Temp1 / Sigma0 / Majority / Temp2 working, K constants, hash values). The current step's operands are colour-coded, and the left column shows the formula for that step in words.
- Controls: step forward/back, play, forward/back 10, first/last. Input as text, binary or hex.
- Lowest level: individual bits. Every rotate, shift, XOR, AND and 32-bit addition is drawn as stacked 32-bit rows.
- Does badly / omits:
  - No high level at all: it opens on a wall of zeros with no statement of what a hash is for or what the stages are.
  - Binary only. There is no hex view of words, so values cannot be compared with any reference output or other tool.
  - Desktop only (the page asks for a desktop browser). At an 800 px wide viewport the columns ran off the right edge.
  - At step 0 with empty input it rendered `NaN` in some operand rows.
  - A flat counter with no named phases: nothing tells the reader that step 49 is where the schedule ends and compression begins.
  - No explanation of where the K constants and initial hash values come from.

### CrypTool-Online: SHA256 (legacy)

- URL: <https://legacy.cryptool.org/en/cto/sha2> (legacy site only; the current index has no hash app). Observed: **Ran** (hashed "abc", read the generated page; loop steppers not clicked through).
- Step breakdown (a generated scrolling page):
  1. Input split into characters: table of character, code point, 8-bit binary
  2. Message size: decimal, binary, padded to 64 bits
  3. Building the block, with three cases by message size (< 448, 448-512, > 512 bits), then Steps 1-5: concatenate bytes, append a 1, append zeros, append the length, cut into 512-bit chunks
  4. Loop 1 (message schedule): definitions of rotr, shr, add, xor; chunk selector; Reset / back / forward / Play; cells [00]-[63]
  5. Loop 2 (compression): counter "1 / 64" with back/forward; a table of Previous Constants and New Constants for a-h
- Lowest level: bits, with padding built up visibly piece by piece. Handles multi-chunk messages (chunk selector).
- Does badly / omits:
  - Non-standard vocabulary ("Loop 1", "Loop 2", "constants" for the working variables a-h), so it does not map onto FIPS 180-4 or other material.
  - Long unbroken binary strings with no grouping.
  - Padding is prose-heavy; its English is rough.
- Worth noting: its padding walkthrough (bytes table, then the five build steps, with the three size cases) is the clearest treatment of padding among the tools checked.

### in3rsha/sha256-animation

- URL: <https://github.com/in3rsha/sha256-animation>. Observed: **Source** (README only; a Ruby terminal program, not run).
- Step breakdown (README order, one script each): operations (shr, rotr, xor, add); functions (sigma0, sigma1, Sigma0, Sigma1, choice, majority); constants; message; padding; message blocks; message schedule; initial hash value; compression (T1, T2); final hash value. It follows the structure of NIST FIPS 180-4.
- Lowest level: bits. Each primitive operation and each function has its own standalone animation that takes binary arguments.
- Does badly / omits: terminal only, needs Ruby, so nothing to link to; the README says fast playback redraws badly; the expansion, T1 and T2 animations are left out of the main run "to keep the flow moving".
- Worth noting: it teaches the building blocks before the algorithm, which no web tool does.

## TLS 1.3 (HTTPS)

### The Illustrated TLS 1.3 Connection

- URL: <https://tls13.xargs.org/>, source <https://github.com/syncsynchalt/illustrated-tls13> (MIT). Server-rendered.
- Observed: **Static** (full page text read; records not clicked open in a browser). The bytes are a real connection between the project's own client and server built on a patched OpenSSL that removes randomness, so it is reproducible (README).
- Step breakdown (one card per record or calculation, alternating client and server):
  1. Client Key Exchange Generation
  2. Client Hello
  3. Server Key Exchange Generation
  4. Server Hello
  5. Server Handshake Keys Calc
  6. Client Handshake Keys Calc
  7. Server Change Cipher Spec
  8. Server Encrypted Extensions (wrapped record)
  9. Server Certificate
  10. Server Certificate Verify
  11. Server Handshake Finished
  12. Server Application Keys Calc
  13. Client Application Keys Calc
  14. Client Change Cipher Spec
  15. Client Handshake Finished
  16. Client Application Data
  17. Server New Session Ticket 1 and 2
  18. Server Application Data
- Lowest level: every byte of every record, annotated per field. Encrypted records show ciphertext, auth tag, and a decryption walkthrough (key, IV, record number, additional data). Calc cards show the key schedule (HKDF-Extract / Expand-Label, transcript hashes) with shell commands that reproduce each value. Controls: open/close each card, "Open All", "Show Code".
- Does badly / omits:
  - No high level. It starts at the client's private key bytes; a reader new to cryptography gets no outline of what the handshake is for.
  - No sequencing aid: a long scroll with no Play/Step, no network diagram, no "you are here".
  - One fixed session: X25519, TLS_AES_256_GCM_SHA384, one certificate with no chain, no client certificate. No HelloRetryRequest, PSK/resumption use, or 0-RTT.
  - Primitives are black boxes: AES-GCM, SHA-384, HKDF and X25519 are invoked by command, never opened (X25519 gets a separate site, above).
  - Certificate chain validation (the trust decision) is not walked through.

### bytebybyte.dev ("TLS, byte by byte")

- URL: <https://bytebybyte.dev/> (formerly subtls.pages.dev, which redirects), source <https://github.com/jawj/subtls>. Client-rendered: the fetched HTML has only the intro; the content exists after pressing "Get this page, byte by byte".
- Observed: **Ran**. It performed a real TLS 1.3 connection from the browser (pure-JS TLS over a WebSocket proxy) and logged it; that run reported 436 bytes sent, 7723 received.
- Step breakdown (a top-to-bottom narrated log; prose paragraph, then annotated hex):
  1. Generate an ECDH key pair on P-256 (d, then x and y shown)
  2. Client hello
  3. Server hello
  4. Meaningless change-cipher-spec record (middlebox compatibility)
  5. Handshake key calculation: shared secret, hellos hash, early secret, derived secret, handshake secret, client/server secrets, keys, IVs
  6. Encrypted server handshake records, decrypted and parsed: certificates in full
  7. Certificate checks: host matches subjectAltName, key usage, each signature in the chain verified up to a trusted root, certificate-verify checked
  8. Finished messages and application keys
  9. The HTTP request and response (HTTP/1.1 or HTTP/2), decrypted
  10. Close-notify alert
- Lowest level: every byte, indented by nesting depth, each with a one-line annotation and RFC section reference; outgoing and incoming annotations in different colours. Named intermediate secrets in hex. Controls: Expand all / Collapse all, Top / Bottom, HTTP/2 toggle, a postgresql:// tab.
- Does badly / omits:
  - Fresh random values each run, so nothing can be cross-referenced or cited.
  - Narrow configuration: it offers one cipher (TLS_AES_128_GCM_SHA256) and one group (P-256).
  - A log, not a lesson: no steps, no diagram, no actors; about 109,000 characters of output in my run.
  - Needs a live proxy; not reproducible offline.
  - Primitives are black boxes (WebCrypto calls).
- Worth noting: it is the only tool that walks certificate chain verification, and the only one that carries on to the actual HTTP exchange.

## Not verified

- **CrypTool 2** (Windows desktop, <https://www.cryptool.org/en/ct2/>) and **JCrypTool** were not installed or run. Their product page does not list AES, SHA-256, RSA, Diffie-Hellman or TLS visualizations, so I make no claim about what they contain.
- **Zabala's original Flash animation and its 2019 HTML5 version** were not run; only the CrypTool port's script was read.
- **AES Animation**: the animation itself was not watched (canvas did not finish loading in my browser pane). Page list, labels and stated limits are from its script.
- **AES (step-by-step)**: byte tapping and the "Calculation" dialog not exercised.
- **tls13.xargs.org** and **x25519.xargs.org**: read as served HTML; interactive parts not operated.
- **sha256algorithm.com**: the 113-step total was seen for one single-block input; multi-block behaviour not tested.
- The search for Diffie-Hellman tools was one web search plus CrypTool's indexes. A better DH visualizer may exist that I did not find.

## Step breakdowns worth adopting

These are the splits, not the presentation. Each high-level step should expand into the low-level steps listed under it.

### AES (from the Rijndael Animation; values as in AES step-by-step)

1. Inputs: plaintext block and key laid out as 4x4 byte grids
2. Key expansion: one key becomes 11 round keys (RotWord, SubBytes, Rcon, XOR)
3. Initial round: AddRoundKey
4. Main round, shown in full once: SubBytes, ShiftRows, MixColumns, AddRoundKey
5. Rounds 2-9: same four steps, state grid after each
6. Final round: SubBytes, ShiftRows, AddRoundKey (no MixColumns)
7. Ciphertext

Changes from prior art: put key expansion before the rounds (the animation puts it after); keep the standard step names (not "permutation"/"mult"); keep the 4x4 grid at the low level; actually show one MixColumns column multiplication, which both tools skip. Adopt from AES step-by-step: FIPS test vectors as the default input so values can be checked, and "tap a byte to see what it depends on".

### RSA (from CrypTool's RSA step by step)

1. Choose two primes p, q
2. Build the keys: n = p * q; phi(n); choose e with gcd(e, phi) = 1; d = inverse of e mod phi; result: public (n, e), private (n, d)
3. Encrypt: c = m^e mod n
4. Decrypt: m = c^d mod n

Adopt the three-line pattern at the low level: formula, substituted numbers, result. Add what it omits: actors (who generates, who publishes, who encrypts); a step stating that real RSA pads the message and normally encrypts only a small key or signs a hash; the extended Euclid working for d.

### Diffie-Hellman (from the Paint Lab and the bytelipi simulator)

1. Agree on public values (p, g), visible to everyone
2. Each side picks a private value (a, b)
3. Each side computes and sends its public value (A = g^a mod p, B = g^b mod p)
4. Each side combines the other's public value with its own private value; both get the same secret

Adopt: Alice / public channel / Bob as three columns; the eavesdropper's view listing exactly what was seen on the wire; paint at the high level and `formula, numbers, result` at the low level, with the two kept as separate levels rather than mixed on one screen. Add what all three omit: a closing step that the secret is fed into key derivation, and that the exchange is unauthenticated on its own. TLS 1.3 uses the elliptic-curve form, so say so and point at the TLS topic.

### SHA-256 (phases from in3rsha and FIPS 180-4; stepping from sha256algorithm.com; padding from CrypTool)

1. Message to bytes
2. Padding: append a 1 bit, zeros, then the 64-bit length
3. Split into 512-bit blocks
4. Message schedule: 16 words from the block, expanded to 64
5. Initial hash values (eight words)
6. Compression: 64 rounds over working variables a-h (T1, T2)
7. Add the result into the hash values; repeat 4-7 for each block
8. Output: concatenate the eight words

Adopt: named phases with a step counter inside each phase (sha256algorithm.com's flat 113 hides the structure); colour-coding the operands of the current step; in3rsha's idea of explaining rotate, shift, XOR, choice and majority once before they are used. Show words in hex with bits available on demand, since bits-only is the main readability failure of the existing tools.

### TLS 1.3 handshake (from The Illustrated TLS 1.3 Connection, grouped; certificate checks from bytebybyte.dev)

The illustrated site's 18-plus cards are the right low-level rows. They fit the reference product's packet table directly. Grouped for the high level:

1. Client key share generation, Client Hello
2. Server key share generation, Server Hello
3. Both sides derive handshake keys (shared secret, transcript hash, HKDF)
4. Server proves identity, now encrypted: Encrypted Extensions, Certificate, Certificate Verify, Finished
5. Client checks the certificate chain and the signature
6. Both sides derive application keys
7. Client Finished
8. Application data (the HTTP request and response)
9. Session tickets, close

Adopt: one fixed, reproducible session (as the illustrated site does) so every value is stable and checkable; per-field byte annotation with RFC references; "calc" rows that are not packets but local computation, kept visually distinct from wire rows; bytebybyte.dev's explicit chain-verification step and its inclusion of the HTTP exchange, which is what makes it "HTTPS" rather than only TLS. Each group that uses a primitive (key share: Diffie-Hellman; record protection: AES; transcript hash: SHA-256; certificate signature: RSA) should link to that primitive's topic. No existing tool does this.

## Sources

- CrypTool-Online index (current): <https://www.cryptool.org/en/cto/>
- CrypTool-Online index (legacy): <https://legacy.cryptool.org/en/cto/>
- AES Animation: <https://legacy.cryptool.org/en/cto/aes-animation>, script <https://legacy.cryptool.org/_ctoApps/aes-animation/main.js>
- Rijndael Animation / Inspector (Enrique Zabala): <https://formaestudio.com/rijndaelinspector/>
- AES (step-by-step): <https://legacy.cryptool.org/en/cto/aes-step-by-step>
- RSA (explained step by step): <https://www.cryptool.org/en/cto/rsa-step-by-step/>
- RSA visual: <https://www.cryptool.org/en/cto/rsa-visual/>
- RSA didactic: <https://www.cryptool.org/en/cto/rsa-didactic/>
- SHA256 (legacy): <https://legacy.cryptool.org/en/cto/sha2>
- CrypTool 2: <https://www.cryptool.org/en/ct2/>
- sha256algorithm.com: <https://sha256algorithm.com/>, <https://github.com/dmarman/sha256algorithm>
- sha256-animation: <https://github.com/in3rsha/sha256-animation>
- The Illustrated TLS 1.3 Connection: <https://tls13.xargs.org/>, <https://github.com/syncsynchalt/illustrated-tls13>
- Hands-on X25519: <https://x25519.xargs.org/>
- TLS, byte by byte: <https://bytebybyte.dev/>, <https://github.com/jawj/subtls>
- Diffie-Hellman Paint Lab: <https://sands-mvcc.github.io/MVCC/diffie.html>
- Diffie-Hellman Key Exchange Simulator: <https://bytelipi-steam-labs.github.io/Diffie-Hellman-Key-Exchange/>
- Chemeketa Diffie-Hellman Visualizer: <https://computerscience.chemeketa.edu/courses/cs160/nine-algorithms/diffiehellman/sharedsecretcolorapp/>
