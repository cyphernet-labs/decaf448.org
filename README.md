# Decaf448 Website (`decaf448.org`)

Static multipage website for the **Decaf448** (`RFC 9496`) open-source cryptography ecosystem: auditable core implementations, language bindings, and security audit progress.

- **Repository:** <https://github.com/cyphernet-labs/decaf448.org>
- **Live URL:** <https://decaf448.org>
- **Stack:** Pure semantic **HTML5** + **CSS3+** (CSS keyframe animations, pure-CSS radio tabs, and `<details>` accordions).
- **Privacy & Security:** Zero JavaScript, zero cookies, zero analytics/trackers, strict `no-referrer` policy, strict `Content-Security-Policy` (`default-src 'none'; style-src 'self'; img-src 'self'; font-src 'self'`), and locally self-hosted `IBM Plex Mono` OpenType fonts and vector/bitmap graphics.

## Featured Ecosystem Repositories

- **[`cyphernet-labs/decaf448.zig`](https://github.com/cyphernet-labs/decaf448.zig)** — Freestanding `RFC 9496` `Decaf448` group, Goldilocks field, scalar field, and homomorphic key tweaking (`Zig`, `C`, `#![no_std] Rust`, `Python`).
- **[`cyphernet-labs/x448decaf`](https://github.com/cyphernet-labs/x448decaf)** — Symmetric prime-order ECDH (`x448decaf-v1`) over `Decaf448` and `SHAKE256` (`Zig`, `C`, `#![no_std] Rust`, `Python`).
- **[`BP-WG/schnorr448`](https://github.com/BP-WG/schnorr448)** — Hedged SHA-256 Schnorr signatures, HMAC-SHA256 BIP-32 HD derivation, and BIP-0327 `MuSig2*` (`Zig`, `C`, `#![no_std] Rust`, `Swift 6`, `Kotlin/JVM Panama FFM`, `Python`, `JavaScript/TypeScript Wasm`).

## Site Map

| File | Description |
| --- | --- |
| `index.html` | Overview, design principles with animated hacker-green vector diagrams, four-card bento summary, C ABI architecture, exported language wrappers matrix, audit progress table, and **Add your library** / **Add your audit** PR sections |
| `libraries.html` | Deep-dive technical profiles of `decaf448.zig`, `x448decaf`, and `schnorr448`, SLOC breakdowns, C ABI symbol inventories, Cortex-M4 stack metrics, and **Add your library** PR checklist |
| `wrappers.html` | Pure-CSS 7-language code explorer (`Zig`, `C/C++`, `Rust`, `Swift 6`, `Kotlin/JVM`, `Python`, `JS/TS Wasm`) and full 15-package registry & memory-hygiene catalog |
| `audits.html` | 4-stage assurance model, detailed summary of [`docs/audit-astra6.3max-361113.md`](https://github.com/BP-WG/schnorr448/blob/main/docs/audit-astra6.3max-361113.md), repository Human Audit Guides, Valgrind/disassembly commands, and **Add your audit** PR checklist |
| `curve.html` | `RFC 9496` Goldilocks prime & `edwards448` mathematics, curve comparison table, and canonical hexadecimal test vectors |
| `404.html` | Custom GitHub Pages 404 error page |

## Contributing: Add Your Library or Audit

Open a Pull Request at **<https://github.com/cyphernet-labs/decaf448.org/compare>**:

- **Add a library / language wrapper:** Update `libraries.html` (and `wrappers.html` / `index.html`) with the repository URL, SPDX license, supported RFC 9496 / protocol scope, target runtimes, conformance test command, and current audit status.
- **Add an audit / review:** Update `audits.html` and `index.html` with the audited repository & exact commit SHA(s), toolchain/CPU environment, review methodology, findings summary, and public report link.

## Local Preview

Open `index.html` directly in any browser, or run a local static server:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Then visit `http://127.0.0.1:8000/`.

## Deploying to `decaf448.org` via GitHub Pages

This repository is pre-configured for GitHub Pages deployment out of the box:

1. **`CNAME`** sets the custom domain to `decaf448.org`.
2. **`.nojekyll`** disables Jekyll processing so all static files are served verbatim.
3. **`.github/workflows/pages.yml`** deploys automatically via GitHub Actions `deploy-pages` on pushes to `main` / `master` (also compatible with classic **Deploy from a branch** mode pointing to `/ (root)`).
4. **DNS Configuration** at the `decaf448.org` registrar:
   - Apex `A` records (`@`) pointing to GitHub Pages IPs:
     - `185.199.108.153`
     - `185.199.109.153`
     - `185.199.110.153`
     - `185.199.111.153`
   - Optional IPv6 `AAAA` records (`@`):
     - `2606:50c0:8000::153`
     - `2606:50c0:8001::153`
     - `2606:50c0:8002::153`
     - `2606:50c0:8003::153`
   - Optional `CNAME` record for `www` pointing to `cyphernet-labs.github.io`.
   - Enable **Enforce HTTPS** in GitHub Repository → *Settings* → *Pages* once DNS propagates.

## Copyright & License

© 2026 Cyphernet Labs, Institute for Distributed and Cognitive Systems, Switzerland. Licensed under Apache-2.0 / CC-BY-4.0.
