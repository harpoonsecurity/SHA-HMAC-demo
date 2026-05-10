# SHA-HMAC-demo

An interactive walkthrough of cryptographic hashing — one self-contained
HTML file with a from-scratch SHA-256 implementation, a real HMAC-SHA-256
walkthrough, and a working birthday-attack collision finder.

Open `index.html` in any modern browser and step through SHA-256's
compression rounds one at a time, watch HMAC-SHA-256 build a tag from a
key and a message, and watch a real collision emerge in a truncated
SHA-256 through the birthday paradox.

- **Live (GitHub Pages):** <https://harpoonsecurity.github.io/SHA-HMAC-demo/>
- **Live (mirror):** <https://theqissilent.app/apps/sha-hmac.html>

## What it shows

### The five properties of cryptographic hashes
- Deterministic, fixed-size, avalanche, pre-image resistant,
  collision resistant — explained with one line each, plus the
  birthday-bound caveat that means an n-bit hash gives n/2-bit
  collision resistance.

### SHA-256, hand-cranked (interactive)
- A from-scratch SHA-256 implementation built from the FIPS 180-4
  primitives (rotr, Ch, Maj, Σ₀, Σ₁, σ₀, σ₁, 64 round constants).
- Per-round step controls: prev / next / skip block / finish / reset.
- The 8 working variables (`a` through `h`) are shown as a hex grid;
  cells highlight when their value just changed.
- Each round shows `K[i]`, `W[i]`, the intermediate `Σ₁(e)`,
  `Ch(e,f,g)`, `T1`, `Σ₀(a)`, `Maj(a,b,c)`, `T2`, and the new `a` and
  `e`.
- The padded message is shown byte-by-byte with the original input,
  the `0x80`+zeros padding, and the 64-bit length highlighted in
  different colors.
- A Merkle-Damgård flow diagram shows the structure: `H₀` → block 1
  compress → block 2 compress → ... → final hash.
- Verified against five test vectors including the empty string,
  `"abc"`, the pangram, and a 56-byte input that triggers the
  two-block edge case.

### The sponge — SHA-3 (diagram only)
- An SVG diagram of the absorb/squeeze structure, showing message
  blocks XOR'd into the rate, the permutation `f` (24 rounds for
  Keccak-f[1600]), and output bits squeezed from the rate.
- Notes on SHAKE and how ML-KEM/ML-DSA quietly depend on SHA-3
  internally even though they're lattice-based.

### HMAC-SHA-256 (interactive)
- Pick a key and a message; watch HMAC build the tag in five steps:
  1. Normalize key → K' (hash if too long, zero-pad to block size)
  2. Compute K' ⊕ ipad
  3. Inner hash: SHA-256((K' ⊕ ipad) ∥ message)
  4. Compute K' ⊕ opad
  5. Outer hash: SHA-256((K' ⊕ opad) ∥ inner) → final HMAC
- Verified against three RFC 4231 test vectors (test 1, 2, and 3).
- Educational notes on why two passes (length-extension immunity)
  and where HMAC shows up in practice (TLS, JWT, HKDF).

### Birthday-attack collision finder (interactive)
- Real SHA-256 truncated to 8–32 bits.
- Click "Find collision" and the simulator hashes random inputs
  until two of them produce the same truncated digest.
- Live progress bar and stats: tries so far, unique digests seen,
  birthday-paradox expected (`√(π·2^n / 2)`).
- When a collision is found, both inputs and full SHA-256 hashes are
  shown — proving they really do truncate to the same bits.
- 24-bit truncation finds a collision in ~4000 tries (a fraction of
  a second). 32-bit takes a couple of minutes. Full 256-bit SHA-256
  would take ~10<sup>18</sup> years at current bitcoin-network hash
  rates.

### The hash families (reference table)
- MD5, SHA-1, SHA-256, SHA-384/512, SHA3, SHAKE, BLAKE2/3 — output
  size, family, security status, deployment notes.
- Practical guidance: SHA-256 for most things, SHA-384 for things
  needing post-quantum collision resistance, SHAKE for variable-length
  output.

## Implementation notes

Everything is in one file (`index.html`) — HTML, CSS, and a from-scratch
JavaScript implementation including:

- SHA-256 padding (FIPS 180-4 § 5.1.1) with the 64-bit big-endian
  length encoding.
- The full SHA-256 compression function with per-round trace
  generation for the UI.
- HMAC-SHA-256 (RFC 2104) with key normalization for keys longer
  than the block size.
- A birthday-attack search loop that yields to the UI every ~60ms
  so the page stays responsive during long runs.

Verified against:

- 5 SHA-256 test vectors (NIST + custom edge cases including
  empty input and the 56-byte two-block case).
- 3 RFC 4231 HMAC-SHA-256 test vectors (key-shorter-than-block,
  block-equal key, and very-long-message tests).

## Part of

This is one app in a small, growing collection of cryptography
demonstrations at <https://theqissilent.app/>.

## License

The MIT License (MIT)

Copyright (c) 2026 Jim Walker (<https://www.linkedin.com/in/jimwalker80/>)
