# ParallaX DeepWiki

> Interlinked technical knowledge base for the current ParallaX `main` branch.
> These pages describe the shipped TCP/TLS product path — the default and only
> fingerprint-hardened transport. An experimental, off-by-default UDP/QUIC fast
> plane (`[udp].enabled`) is also wired into the runtimes; QUIC otherwise appears
> as research/simulator context. There is no `--quic` CLI flag.

## Fast orientation

| If you want to know... | Start here |
|---|---|
| What ParallaX is and what it is not | [ParallaX Overview](ParallaX-Overview) |
| How to build, generate configs, run, and verify | [Getting Started & CLI Reference](<Getting-Started-&-CLI-Reference>) |
| How the client, server, TLS camouflage, crypto, and relay fit together | [Core Architecture](Core-Architecture) |
| How the experimental UDP/QUIC fast plane works (off by default) | [QUIC Fast Plane](QUIC-Fast-Plane) |
| What every TOML field means | [Configuration Reference](Configuration-Reference) |
| How pages, concepts, source files, and search terms relate | [Documentation Metadata & Search Graph](Documentation-Metadata-Search-Graph) |
| How VPS deployment works | [Deployment](Deployment) and [VPS Deployment Script](VPS-Deployment-Script) |
| Definitions for project-specific vocabulary | [Glossary](Glossary) |

## Reading paths

### Operator path

1. [ParallaX Overview](ParallaX-Overview)
2. [Getting Started & CLI Reference](<Getting-Started-&-CLI-Reference>)
3. [Configuration Reference](Configuration-Reference)
4. [Camouflage Target Probe](Camouflage-Target-Probe)
5. [Deployment](Deployment)
6. [Systemd Service & Security Hardening](<Systemd-Service-&-Security-Hardening>)

### Architecture path

1. [Core Architecture](Core-Architecture)
2. [Documentation Metadata & Search Graph](Documentation-Metadata-Search-Graph)
3. [Client Runtime & SOCKS5 Proxy](<Client-Runtime-&-SOCKS5-Proxy>)
4. [Server Runtime & Probing Resistance](<Server-Runtime-&-Probing-Resistance>)
5. [TLS Camouflage Layer](TLS-Camouflage-Layer)
6. [Protocol Commands & Data Records](<Protocol-Commands-&-Data-Records>)
7. [Transport Layer](Transport-Layer)

### Cryptography path

1. [Cryptographic Subsystems](Cryptographic-Subsystems)
2. [ClientHello Authentication (PSK + X25519)](<ClientHello-Authentication-(PSK-+-X25519)>)
3. [Session Key Derivation & AEAD Transport](<Session-Key-Derivation-&-AEAD-Transport>)
4. [Post-Quantum Cryptography (ML-KEM & ML-DSA)](<Post-Quantum-Cryptography-(ML-KEM-&-ML-DSA)>)
5. [Replay Protection](Replay-Protection)

### Camouflage and traffic-shaping path

1. [TLS Camouflage Layer](TLS-Camouflage-Layer)
2. [ClientHello Builder & Browser Profiles](<ClientHello-Builder-&-Browser-Profiles>)
3. [Stateful Safari TLS Camouflage Backend](Stateful-Safari-TLS-Camouflage-Backend)
4. [HTTP/2 Fingerprinting](HTTP-2-Fingerprinting)
5. [Traffic Obfuscation](Traffic-Obfuscation)
6. [Padding & Timing Profiles](<Padding-&-Timing-Profiles>)
7. [Cover Traffic](Cover-Traffic)

### Experimental QUIC fast plane

1. [Transport Layer](Transport-Layer)
2. [QUIC Fast Plane](QUIC-Fast-Plane)
3. [QUIC Origin-Splice & Active-Probing Resistance](<QUIC-Origin-Splice-&-Active-Probing-Resistance>)
4. [HTTP/3 Fingerprint Façade](HTTP-3-Fingerprint-Facade)

### Validation and research path

1. [Probing & Benchmarking](<Probing-&-Benchmarking>)
2. [Protocol Benchmarks](Protocol-Benchmarks)
3. [GFW Simulator & QUIC Research](<GFW-Simulator-&-QUIC-Research>)
4. Source-level simulator fixtures and detectors under [`../tests/gfw_sim/`](https://github.com/yuzeguitarist/ParallaX/tree/main/tests/gfw_sim/)

## Search-first entry points

| Query / intent | Search terms | Best starting page |
|---|---|---|
| "How do I deploy this without copying source to the VPS?" | `binary-only`, `deploy-vps`, `systemd`, `BBR`, `Polar Signals` | [Deployment](Deployment) |
| "Which docs must change if a source file changes?" | `doc-id`, `source-to-document ownership`, source path | [Documentation Metadata & Search Graph](Documentation-Metadata-Search-Graph) |
| "Where is the transport documented (TCP default, experimental UDP/QUIC)?" | `product path`, `TCP/TLS`, `no --quic`, `[udp].enabled`, `experimental QUIC` | [ParallaX Overview](ParallaX-Overview), [Transport Layer](Transport-Layer) |
| "Where are config validation rules documented?" | `authorized_sni`, `strict_tls13`, `replay_cache_path`, `loopback` | [Configuration Reference](Configuration-Reference) |
| "What proves this still works?" | `plx check`, `plx speed`, `plx bench`, `gfw_simulator` | [Probing & Benchmarking](<Probing-&-Benchmarking>) |
| "How do the proofs track Rust behavior?" | `Lean`, `correspondence`, `mutation tests`, `nonce`, `data_aead` | [Formal verification](Cryptographic-Subsystems#formal-verification) |

## Complete page index

- [ParallaX Overview](ParallaX-Overview)
- [Documentation Metadata & Search Graph](Documentation-Metadata-Search-Graph)
- [Getting Started & CLI Reference](<Getting-Started-&-CLI-Reference>)
- [Configuration Reference](Configuration-Reference)
- [Core Architecture](Core-Architecture)
- [Client Runtime & SOCKS5 Proxy](<Client-Runtime-&-SOCKS5-Proxy>)
- [Server Runtime & Probing Resistance](<Server-Runtime-&-Probing-Resistance>)
- [Protocol Commands & Data Records](<Protocol-Commands-&-Data-Records>)
- [Cryptographic Subsystems](Cryptographic-Subsystems)
- [ClientHello Authentication (PSK + X25519)](<ClientHello-Authentication-(PSK-+-X25519)>)
- [Session Key Derivation & AEAD Transport](<Session-Key-Derivation-&-AEAD-Transport>)
- [Post-Quantum Cryptography (ML-KEM & ML-DSA)](<Post-Quantum-Cryptography-(ML-KEM-&-ML-DSA)>)
- [Hand-Rolled ML-DSA-87](Hand-Rolled-ML-DSA-87)
- [Replay Protection](Replay-Protection)
- [Secret Store & Sealed Configs](<Secret-Store-&-Sealed-Configs>)
- [TLS Camouflage Layer](TLS-Camouflage-Layer)
- [ClientHello Builder & Browser Profiles](<ClientHello-Builder-&-Browser-Profiles>)
- [Stateful Safari TLS Camouflage Backend](Stateful-Safari-TLS-Camouflage-Backend)
- [HTTP/2 Fingerprinting](HTTP-2-Fingerprinting)
- [HTTP/3 Fingerprint Façade](HTTP-3-Fingerprint-Facade)
- [Traffic Obfuscation](Traffic-Obfuscation)
- [Padding & Timing Profiles](<Padding-&-Timing-Profiles>)
- [Cover Traffic](Cover-Traffic)
- [Transport Layer](Transport-Layer)
- [TCP Camouflage Transport](TCP-Camouflage-Transport)
- [QUIC Fast Plane](QUIC-Fast-Plane)
- [QUIC Origin-Splice & Active-Probing Resistance](<QUIC-Origin-Splice-&-Active-Probing-Resistance>)
- [GFW Simulator & QUIC Research](<GFW-Simulator-&-QUIC-Research>)
- [Probing & Benchmarking](<Probing-&-Benchmarking>)
- [Camouflage Target Probe](Camouflage-Target-Probe)
- [Protocol Benchmarks](Protocol-Benchmarks)
- [Deployment](Deployment)
- [VPS Deployment Script](VPS-Deployment-Script)
- [Systemd Service & Security Hardening](<Systemd-Service-&-Security-Hardening>)
- [Glossary](Glossary)

## Maintenance rules

- Prefer relative links to pages and source paths; avoid stale GitHub line links.
- Update [Documentation Metadata & Search Graph](Documentation-Metadata-Search-Graph)
  whenever a page, source owner, command, or validation hook changes.
- When a code path is removed, update or delete the page instead of leaving a
  historical transport as if it were still active.
- Keep command references aligned with `plx --help`.
- Keep configuration docs aligned with `src/config.rs` and generated templates
  in `src/cli.rs`.
- Keep validation docs aligned with `cargo test`, ignored loopback tests, and
  `tests/gfw_simulator.rs`.
