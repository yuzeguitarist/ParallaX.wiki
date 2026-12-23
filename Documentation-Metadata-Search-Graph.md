# Documentation Metadata & Search Graph

> Navigation: [Index](Home) | [Overview](ParallaX-Overview) | [Core Architecture](Core-Architecture) | [Glossary](Glossary)

This page is the searchable metadata layer for the ParallaX documentation set.
Use it when you need to answer "where is this described?", "which source files
own this behavior?", or "what else must be updated if this code path changes?".

The current documentation contract is:

- **Product path:** TCP/TLS camouflage, local SOCKS5 ingress, authenticated
  ClientHello, fallback passthrough, profile-specific PQ rekey, pinned server
  identity, AEAD data records.
- **Research path:** the GFW simulator and QUIC detection research under
  [`../tests/gfw_sim/`](https://github.com/yuzeguitarist/ParallaX/tree/main/tests/gfw_sim/) and
  [`../tests/gfw_simulator.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/tests/gfw_simulator.rs).
- **Experimental path:** an off-by-default UDP/QUIC fast plane (`[udp].enabled`
  on both ends) is wired into the client/server runtimes for single-Connect
  relays, mux-over-QUIC substreams, and `plx speed`'s optional QUIC run; there is
  still no `--quic` CLI flag. When enabled, its QUIC client already emits a
  Safari-27 H3-shaped ClientHello by default, but the plane stays off by default
  and is not yet a production-ready operator mode.

## Metadata schema

Each row in the catalog below follows the same logical schema.

| Field | Meaning | How to use it |
|---|---|---|
| `doc-id` | Stable search handle for a page or concept. | Search the repo for `doc-id:crypto.pq` or copy it into issues/PR notes. |
| `page` | Maintained Markdown entry point. | Start reading here before diving into source. |
| `audience` | Primary reader group. | `operator`, `implementer`, `reviewer`, `researcher`, or `maintainer`. |
| `owns` | Behavior or concept the page is responsible for explaining. | If that behavior changes, update this page. |
| `source paths` | Code, script, or test files treated as source of truth. | Verify wording against these files before editing docs. |
| `related docs` | Neighboring pages that should stay semantically aligned. | Follow these links when making multi-page updates. |
| `search tags` | Plain-English aliases, command names, protocol words, and error domains. | Use with `rg`, editor search, DeepWiki search, or GitHub search. |

Recommended local searches:

```bash
rg -n "doc-id:runtime.server|fallback passthrough|authorized SNI" ParallaX-DeepWiki
rg -n "plx speed|network evidence|runtime guard" README.md ParallaX-DeepWiki
rg -n "ML-KEM|ML-DSA|identity proof|sandwich rekey" README.md ParallaX-DeepWiki src tests
```

## Project identity card

| Metadata | Current value | Source of truth |
|---|---|---|
| Package | `parallax` | [`../Cargo.toml`](https://github.com/yuzeguitarist/ParallaX/blob/main/Cargo.toml) |
| Binaries | `parallax`, `plx` | [`../src/main.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/main.rs), [`../src/bin/plx.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/bin/plx.rs), [`../Cargo.toml`](https://github.com/yuzeguitarist/ParallaX/blob/main/Cargo.toml) |
| Toolchain | Recent stable Rust. `Cargo.toml` declares Rust 1.89 as its minimum. | [`../Cargo.toml`](https://github.com/yuzeguitarist/ParallaX/blob/main/Cargo.toml), [`../Cargo.lock`](https://github.com/yuzeguitarist/ParallaX/blob/main/Cargo.lock) |
| CLI commands | `check`, `keygen`, `crypto-self-test`, `serve`, `client`, `speed`, `netmatrix`, `bench`, `config-template`, `probe`, `init`, `seal` | [`../src/cli.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/cli.rs), `plx --help` |
| Default product transport | TCP with TLS-shaped camouflage records; experimental opt-in UDP/QUIC fast plane via `[udp].enabled` | [`../src/transport/tcp.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/transport/tcp.rs), [`../src/transport/udp/`](https://github.com/yuzeguitarist/ParallaX/tree/main/src/transport/udp/), [`Transport Layer`](Transport-Layer) |
| Local ingress | Loopback-only SOCKS5 CONNECT | [`../src/client/socks.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/client/socks.rs), [`Client Runtime & SOCKS5 Proxy`](<Client-Runtime-&-SOCKS5-Proxy>) |
| Server probe behavior | Malformed, unauthorized, or partial traffic is relayed to fallback origin | [`../src/handshake/server.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/handshake/server.rs), [`Server Runtime & Probing Resistance`](<Server-Runtime-&-Probing-Resistance>) |
| Data plane | Inner AEAD records with a configured post-rekey suite policy and a 96-bit nonce | [`../src/config.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/config.rs), [`../src/protocol/data.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/protocol/data.rs), [`Session Key Derivation & AEAD Transport`](<Session-Key-Derivation-&-AEAD-Transport>) |
| PQ rekey and identity | ML-KEM-1024 rekey and ML-DSA-87 proof. Fortress adds FrodoKEM. Absolute also requires SLH-DSA and an independent PSK input. | [`../src/crypto/pq.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/crypto/pq.rs), [`../src/crypto/identity.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/crypto/identity.rs) |
| Protocol proofs and Rust correspondence | Lean record and cipher-policy proofs with executable witnesses, source correspondence and mutation tests | [`../formal/README.md`](https://github.com/yuzeguitarist/ParallaX/blob/main/formal/README.md), [`../formal/lean/`](https://github.com/yuzeguitarist/ParallaX/tree/main/formal/lean/) |
| Deployment model | Local build, binary-only VPS upload, hardened systemd service | [`../scripts/deploy-vps.sh`](https://github.com/yuzeguitarist/ParallaX/blob/main/scripts/deploy-vps.sh), [`Deployment`](Deployment) |
| Validation anchors | Rust tests, ignored loopback tests, GFW simulator, fixed benchmark suite, speed evidence report | [`../tests/`](https://github.com/yuzeguitarist/ParallaX/tree/main/tests/), [`../src/bench.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/bench.rs), [`../src/speed.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/speed.rs) |

## High-level document graph

```mermaid
flowchart TD
  RootReadme["Root README"] --> DeepWiki["DeepWiki index"]
  DeepWiki --> Metadata["Documentation metadata graph"]
  DeepWiki --> Operator["Operator path"]
  DeepWiki --> Architecture["Architecture path"]
  DeepWiki --> Crypto["Cryptography path"]
  DeepWiki --> Camouflage["Camouflage path"]
  DeepWiki --> Validation["Validation and research path"]

  Operator --> GettingStarted["Getting started and CLI"]
  Operator --> Config["Configuration reference"]
  Operator --> Deployment["Deployment"]
  Operator --> Systemd["Systemd hardening"]

  Architecture --> Client["Client runtime"]
  Architecture --> Server["Server runtime"]
  Architecture --> Protocol["Protocol records"]
  Architecture --> Transport["Transport layer"]

  Crypto --> ClientHelloAuth["ClientHello authentication"]
  Crypto --> Session["Session AEAD"]
  Crypto --> PQ["Post-quantum crypto"]
  Crypto --> Replay["Replay protection"]

  Camouflage --> TLS["TLS camouflage"]
  Camouflage --> BrowserProfile["Browser profiles"]
  Camouflage --> HTTP2["HTTP/2 fingerprinting"]
  Camouflage --> Traffic["Traffic obfuscation"]

  Validation --> Probe["Camouflage target probe"]
  Validation --> Bench["Protocol benchmarks"]
  Validation --> GFW["GFW simulator and QUIC research"]
```

## Search-first index

| If you search for... | Use these terms | Start with |
|---|---|---|
| First install, local build, CLI overview | `quick start`, `cargo install`, `plx init`, `plx client`, `plx check` | [`Getting Started & CLI Reference`](<Getting-Started-&-CLI-Reference>) |
| VPS rollout, remote service, binary-only deploy | `deploy-vps`, `systemd`, `BBR`, `fq`, `parca-agent`, `Polar Signals` | [`Deployment`](Deployment), [`VPS Deployment Script`](VPS-Deployment-Script) |
| Config fields or validation failures | `mode`, `crypto.psk`, `low-entropy PSK`, `accept_language`, `cover_min_interval_ms`, `authorized_sni`, `strict_tls13`, `replay_cache_path` | [`Configuration Reference`](Configuration-Reference) |
| Local SOCKS behavior | `SOCKS5`, `CONNECT`, `loopback`, `runtime guard`, `client.listen` | [`Client Runtime & SOCKS5 Proxy`](<Client-Runtime-&-SOCKS5-Proxy>) |
| Probe-safe server behavior | `fallback`, `active probe`, `partial prefix`, `authorized SNI`, `strict TLS 1.3` | [`Server Runtime & Probing Resistance`](<Server-Runtime-&-Probing-Resistance>) |
| Browser-shaped TLS | `Safari 27`, `ClientHello`, `GREASE`, `ALPN`, `handwritten TLS`, `HTTP/2 preface` | [`TLS Camouflage Layer`](TLS-Camouflage-Layer) |
| Authentication before data plane | `ClientHello.random`, `SessionID`, `PSK`, `X25519`, `replay cache` | [`ClientHello Authentication (PSK + X25519)`](<ClientHello-Authentication-(PSK-+-X25519)>) |
| PQ rekey and server identity | `ML-KEM`, `ML-DSA`, `identity proof`, `server key exchange`, `sandwich rekey` | [`Post-Quantum Cryptography (ML-KEM & ML-DSA)`](<Post-Quantum-Cryptography-(ML-KEM-&-ML-DSA)>) |
| Encrypted records and relay payloads | `PX1C`, `PX1Q`, `PX1K`, `PX1S`, `ApplicationData`, `ChaCha20-Poly1305`, `AES-256-GCM` | [`Protocol Commands & Data Records`](<Protocol-Commands-&-Data-Records>) |
| Performance or throughput evidence | `plx speed`, `runs`, `quic`, `plx bench`, `network evidence`, `benchmark`, `59 cases` | [`Probing & Benchmarking`](<Probing-&-Benchmarking>), [`Protocol Benchmarks`](Protocol-Benchmarks) |
| Censorship model and QUIC notes | `GFW`, `JA3`, `JA4`, `active prober`, `QUIC Initial`, `research-only` | [`GFW Simulator & QUIC Research`](<GFW-Simulator-&-QUIC-Research>) |
| Experimental QUIC fast plane internals | `[udp].enabled`, `mux-over-QUIC`, `0-RTT`, `BBR`, `origin splice`, `quic_marker` | [`QUIC Fast Plane`](QUIC-Fast-Plane), [`QUIC Origin-Splice & Active-Probing Resistance`](<QUIC-Origin-Splice-&-Active-Probing-Resistance>) |
| Machine-bound secret sealing | `plx seal`, `sealed bundle`, `host.key`, `KEK`, `machine-bind` | [`Secret Store & Sealed Configs`](<Secret-Store-&-Sealed-Configs>) |
| Hand-rolled ML-DSA implementation | `ML-DSA-87`, `FIPS 204`, `PQClean`, `pqcrypto oracle`, `ACVP` | [`Hand-Rolled ML-DSA-87`](Hand-Rolled-ML-DSA-87) |
| Terminology | `product path`, `fallback origin`, `camouflage`, `AEAD`, `sandwich rekey` | [`Glossary`](Glossary) |

## Page catalog

| doc-id | Page | Audience | Owns | Source paths | Related docs | Search tags |
|---|---|---|---|---|---|---|
| `doc-id:index.deepwiki` | [`DeepWiki index`](Home) | all | Reading paths, page index, maintenance rules. | Markdown tree | This page, [`Glossary`](Glossary) | index, reading path, navigation, knowledge base |
| `doc-id:metadata.search` | This page | maintainer, reviewer | Search schema, page graph, source-to-doc mapping. | [`../Cargo.toml`](https://github.com/yuzeguitarist/ParallaX/blob/main/Cargo.toml), [`../src/`](https://github.com/yuzeguitarist/ParallaX/tree/main/src/), [`../tests/`](https://github.com/yuzeguitarist/ParallaX/tree/main/tests/) | [`DeepWiki index`](Home), [`Glossary`](Glossary) | metadata, graph, search, doc-id, source of truth |
| `doc-id:overview.product` | [`ParallaX Overview`](ParallaX-Overview) | operator, reviewer | Product boundaries, threat model at a glance, TCP/TLS product path. | [`../src/cli.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/cli.rs), [`../src/transport/tcp.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/transport/tcp.rs) | [`Core Architecture`](Core-Architecture), [`Transport Layer`](Transport-Layer) | overview, product path, TCP, TLS, not QUIC |
| `doc-id:operator.cli` | [`Getting Started & CLI Reference`](<Getting-Started-&-CLI-Reference>) | operator | Build, install, command surface, first run. | [`../src/cli.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/cli.rs), [`../Cargo.toml`](https://github.com/yuzeguitarist/ParallaX/blob/main/Cargo.toml) | [`Configuration Reference`](Configuration-Reference), [`Deployment`](Deployment) | plx, init, check, probe, speed, bench |
| `doc-id:config.schema` | [`Configuration Reference`](Configuration-Reference) | operator, implementer | TOML fields, defaults, validation constraints. | [`../src/config.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/config.rs), [`../src/cli.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/cli.rs) | [`Getting Started & CLI Reference`](<Getting-Started-&-CLI-Reference>), [`Systemd Service & Security Hardening`](<Systemd-Service-&-Security-Hardening>) | parallax.toml, psk, authorized_sni, replay_cache_path |
| `doc-id:architecture.core` | [`Core Architecture`](Core-Architecture) | implementer, reviewer | End-to-end topology and layer boundaries. | [`../src/lib.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/lib.rs), [`../src/cli.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/cli.rs) | [`Client Runtime & SOCKS5 Proxy`](<Client-Runtime-&-SOCKS5-Proxy>), [`Server Runtime & Probing Resistance`](<Server-Runtime-&-Probing-Resistance>) | topology, layer boundary, startup flow |
| `doc-id:runtime.client` | [`Client Runtime & SOCKS5 Proxy`](<Client-Runtime-&-SOCKS5-Proxy>) | implementer, operator | SOCKS5 ingress, client handshake, relay lifecycle. | [`../src/client/runtime.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/client/runtime.rs), [`../src/client/socks.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/client/socks.rs), [`../src/runtime_guard.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/runtime_guard.rs) | [`Core Architecture`](Core-Architecture), [`Session Key Derivation & AEAD Transport`](<Session-Key-Derivation-&-AEAD-Transport>) | SOCKS5, loopback, CONNECT, runtime guard, relay |
| `doc-id:runtime.server` | [`Server Runtime & Probing Resistance`](<Server-Runtime-&-Probing-Resistance>) | implementer, reviewer | First-record classification, fallback forwarding, authenticated data mode. | [`../src/handshake/server.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/handshake/server.rs), [`../src/tls/record.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/tls/record.rs) | [`TLS Camouflage Layer`](TLS-Camouflage-Layer), [`Replay Protection`](Replay-Protection) | fallback, active probe, authorized SNI, data mode |
| `doc-id:protocol.records` | [`Protocol Commands & Data Records`](<Protocol-Commands-&-Data-Records>) | implementer, reviewer | Command magics, record framing, AEAD payload shape. | [`../src/protocol/command.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/protocol/command.rs), [`../src/protocol/data.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/protocol/data.rs) | [`Session Key Derivation & AEAD Transport`](<Session-Key-Derivation-&-AEAD-Transport>), [`Transport Layer`](Transport-Layer) | PX1C, PX1Q, PX1K, PX1S, record, ApplicationData |
| `doc-id:crypto.index` | [`Cryptographic Subsystems`](Cryptographic-Subsystems) | implementer, reviewer | Crypto subsystem map and trust boundaries. | [`../src/crypto/`](https://github.com/yuzeguitarist/ParallaX/tree/main/src/crypto/) | [`ClientHello Authentication (PSK + X25519)`](<ClientHello-Authentication-(PSK-+-X25519)>), [`Post-Quantum Cryptography (ML-KEM & ML-DSA)`](<Post-Quantum-Cryptography-(ML-KEM-&-ML-DSA)>) | crypto, PSK, X25519, AEAD, PQ |
| `doc-id:crypto.clienthello_auth` | [`ClientHello Authentication (PSK + X25519)`](<ClientHello-Authentication-(PSK-+-X25519)>) | implementer, reviewer | Authentication material hidden in ClientHello entropy fields. | [`../src/crypto/auth.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/crypto/auth.rs), [`../src/tls/client_hello.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/tls/client_hello.rs) | [`TLS Camouflage Layer`](TLS-Camouflage-Layer), [`Replay Protection`](Replay-Protection) | ClientHello.random, SessionID, PSK, X25519 |
| `doc-id:crypto.session` | [`Session Key Derivation & AEAD Transport`](<Session-Key-Derivation-&-AEAD-Transport>) | implementer, reviewer | HKDF chain secrets, directional keys, AEAD codec, parallel AEAD fan-out. | [`../src/crypto/session.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/crypto/session.rs), [`../src/protocol/data.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/protocol/data.rs), [`../src/crypto/parallel.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/crypto/parallel.rs) | [`Protocol Commands & Data Records`](<Protocol-Commands-&-Data-Records>), [`Post-Quantum Cryptography (ML-KEM & ML-DSA)`](<Post-Quantum-Cryptography-(ML-KEM-&-ML-DSA)>) | HKDF, chain secret, ChaCha20-Poly1305, AES-256-GCM, nonce, crypto pool |
| `doc-id:crypto.pq_identity` | [`Post-Quantum Cryptography (ML-KEM & ML-DSA)`](<Post-Quantum-Cryptography-(ML-KEM-&-ML-DSA)>) | implementer, reviewer | Hybrid rekey and pinned server identity proof. | [`../src/crypto/pq.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/crypto/pq.rs), [`../src/crypto/identity.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/crypto/identity.rs), [`../src/handshake/client.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/handshake/client.rs) | [`Session Key Derivation & AEAD Transport`](<Session-Key-Derivation-&-AEAD-Transport>), [`Protocol Commands & Data Records`](<Protocol-Commands-&-Data-Records>) | ML-KEM, ML-DSA, identity proof, sandwich rekey |
| `doc-id:crypto.mldsa_impl` | [`Hand-Rolled ML-DSA-87`](Hand-Rolled-ML-DSA-87) | implementer, reviewer | Hand-rolled FIPS 204 ML-DSA-87 implementation and the de-pqcrypto migration. | [`../src/crypto/mldsa/`](https://github.com/yuzeguitarist/ParallaX/tree/main/src/crypto/mldsa/) | [`Post-Quantum Cryptography (ML-KEM & ML-DSA)`](<Post-Quantum-Cryptography-(ML-KEM-&-ML-DSA)>), [`Cryptographic Subsystems`](Cryptographic-Subsystems) | ML-DSA-87, FIPS 204, PQClean, pqcrypto oracle, ACVP |
| `doc-id:crypto.replay` | [`Replay Protection`](Replay-Protection) | implementer, reviewer | Persistent replay cache and authenticated handshake uniqueness. | [`../src/crypto/replay.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/crypto/replay.rs), [`../src/handshake/server.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/handshake/server.rs) | [`ClientHello Authentication (PSK + X25519)`](<ClientHello-Authentication-(PSK-+-X25519)>), [`Configuration Reference`](Configuration-Reference) | replay cache, nonce reuse, handshake uniqueness |
| `doc-id:ops.secret_store` | [`Secret Store & Sealed Configs`](<Secret-Store-&-Sealed-Configs>) | operator, reviewer | Machine-bound secret sealing, host keyfile, sealed-bundle threat model. | [`../src/secret_store.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/secret_store.rs), [`../src/config.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/config.rs) | [`Configuration Reference`](Configuration-Reference), [`Systemd Service & Security Hardening`](<Systemd-Service-&-Security-Hardening>) | plx seal, sealed bundle, host.key, KEK, machine-bind |
| `doc-id:camouflage.tls` | [`TLS Camouflage Layer`](TLS-Camouflage-Layer) | implementer, researcher | TLS record shape, handwritten Safari 27 state machine, fallback interaction. | [`../src/tls/safari27.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/tls/safari27.rs), [`../src/tls/record.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/tls/record.rs), [`../src/tls/server_hello.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/tls/server_hello.rs) | [`ClientHello Builder & Browser Profiles`](<ClientHello-Builder-&-Browser-Profiles>), [`Stateful Safari TLS Camouflage Backend`](Stateful-Safari-TLS-Camouflage-Backend) | TLS 1.3, handwritten TLS, Safari, ApplicationData |
| `doc-id:camouflage.clienthello_builder` | [`ClientHello Builder & Browser Profiles`](<ClientHello-Builder-&-Browser-Profiles>) | implementer, researcher | Browser profile fields, GREASE, ALPN, extension ordering. | [`../src/tls/safari27.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/tls/safari27.rs), [`../tests/fixtures/`](https://github.com/yuzeguitarist/ParallaX/tree/main/tests/fixtures/) | [`TLS Camouflage Layer`](TLS-Camouflage-Layer), [`HTTP/2 Fingerprinting`](HTTP-2-Fingerprinting) | Safari 27, GREASE, ALPN, cipher suites, fixtures |
| `doc-id:camouflage.safari_backend` | [`Stateful Safari TLS Camouflage Backend`](Stateful-Safari-TLS-Camouflage-Backend) | implementer | Stateful ClientHello construction and patched entropy slots. | [`../src/tls/safari27.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/tls/safari27.rs), [`../src/tls/client_hello.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/tls/client_hello.rs) | [`ClientHello Authentication (PSK + X25519)`](<ClientHello-Authentication-(PSK-+-X25519)>), [`TLS Camouflage Layer`](TLS-Camouflage-Layer) | Safari TLS, random patching, entropy slots |
| `doc-id:camouflage.http2` | [`HTTP/2 Fingerprinting`](HTTP-2-Fingerprinting) | implementer, researcher | HTTP/2 preface and browser-like fallback traffic hints. | [`../src/fingerprint/http2.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/fingerprint/http2.rs), [`../tests/fixtures/`](https://github.com/yuzeguitarist/ParallaX/tree/main/tests/fixtures/) | [`TLS Camouflage Layer`](TLS-Camouflage-Layer), [`Traffic Obfuscation`](Traffic-Obfuscation) | h2, HTTP/2 preface, ALPN, headers |
| `doc-id:camouflage.http3` | [`HTTP/3 Fingerprint Façade`](HTTP-3-Fingerprint-Facade) | implementer, researcher | H3/QPACK codec façade: Safari-27 SETTINGS, control/encoder uni streams, request fields. | [`../src/fingerprint/http3.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/fingerprint/http3.rs) | [`HTTP/2 Fingerprinting`](HTTP-2-Fingerprinting), [`QUIC Fast Plane`](QUIC-Fast-Plane) | h3, QPACK, SETTINGS, GREASE, uni stream |
| `doc-id:traffic.obfuscation` | [`Traffic Obfuscation`](Traffic-Obfuscation) | operator, researcher | Padding, timing, cover traffic, and operational caveats. | [`../src/traffic.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/traffic.rs), [`../src/config.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/config.rs) | [`Padding & Timing Profiles`](<Padding-&-Timing-Profiles>), [`Cover Traffic`](Cover-Traffic) | padding, jitter, cover traffic, traffic profile |
| `doc-id:traffic.padding_timing` | [`Padding & Timing Profiles`](<Padding-&-Timing-Profiles>) | operator, researcher | Padding and delay configuration semantics. | [`../src/traffic.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/traffic.rs), [`../src/config.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/config.rs) | [`Traffic Obfuscation`](Traffic-Obfuscation), [`Configuration Reference`](Configuration-Reference) | min_padding, max_padding, min_delay_ms, max_delay_ms |
| `doc-id:traffic.cover` | [`Cover Traffic`](Cover-Traffic) | operator, researcher | Cover interval semantics and disabled-by-default stance. | [`../src/traffic.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/traffic.rs) | [`Traffic Obfuscation`](Traffic-Obfuscation), [`Configuration Reference`](Configuration-Reference) | cover_min_interval_ms, cover_max_interval_ms, dummy traffic |
| `doc-id:transport.index` | [`Transport Layer`](Transport-Layer) | implementer, operator | Transport boundaries: TCP default plus the experimental opt-in UDP/QUIC fast plane. | [`../src/transport/`](https://github.com/yuzeguitarist/ParallaX/tree/main/src/transport/) | [`TCP Camouflage Transport`](TCP-Camouflage-Transport), [`GFW Simulator & QUIC Research`](<GFW-Simulator-&-QUIC-Research>) | TCP, transport, experimental UDP/QUIC, [udp].enabled, no --quic flag |
| `doc-id:transport.tcp` | [`TCP Camouflage Transport`](TCP-Camouflage-Transport) | implementer, operator | TCP socket tuning, relay buffers, lifecycle behavior. | [`../src/transport/tcp.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/transport/tcp.rs), [`../src/client/runtime.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/client/runtime.rs) | [`Transport Layer`](Transport-Layer), [`Client Runtime & SOCKS5 Proxy`](<Client-Runtime-&-SOCKS5-Proxy>) | TCP_NODELAY, keepalive, relay buffer, half-close |
| `doc-id:transport.quic_plane` | [`QUIC Fast Plane`](QUIC-Fast-Plane) | implementer, reviewer | Experimental UDP/QUIC fast plane: clean-room QUIC, mux-over-QUIC, 0-RTT, BBR, H3 face. | [`../src/transport/udp/`](https://github.com/yuzeguitarist/ParallaX/tree/main/src/transport/udp/), [`../src/tls/quic/`](https://github.com/yuzeguitarist/ParallaX/tree/main/src/tls/quic/) | [`Transport Layer`](Transport-Layer), [`QUIC Origin-Splice & Active-Probing Resistance`](<QUIC-Origin-Splice-&-Active-Probing-Resistance>) | UDP, QUIC, fast plane, mux-over-QUIC, 0-RTT, BBR, [udp].enabled |
| `doc-id:transport.quic_splice` | [`QUIC Origin-Splice & Active-Probing Resistance`](<QUIC-Origin-Splice-&-Active-Probing-Resistance>) | implementer, reviewer | QUIC origin-splice marker, replay guard, and the bounded ~50ms timing residual. | [`../src/crypto/quic_marker.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/crypto/quic_marker.rs), [`../src/transport/udp/marker_replay.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/transport/udp/marker_replay.rs), [`../src/transport/udp/quic/`](https://github.com/yuzeguitarist/ParallaX/tree/main/src/transport/udp/quic/), [`../src/transport/udp/stable.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/transport/udp/stable.rs) | [`QUIC Fast Plane`](QUIC-Fast-Plane), [`Replay Protection`](Replay-Protection) | origin splice, marker, active probing, DCID, 50ms residual |
| `doc-id:validation.gfw_quic_research` | [`GFW Simulator & QUIC Research`](<GFW-Simulator-&-QUIC-Research>) | researcher, reviewer | Source-level DPI model and research-only QUIC detection. | [`../tests/gfw_simulator.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/tests/gfw_simulator.rs), [`../tests/gfw_sim/`](https://github.com/yuzeguitarist/ParallaX/tree/main/tests/gfw_sim/) | [`Probing & Benchmarking`](<Probing-&-Benchmarking>), [`Transport Layer`](Transport-Layer) | GFW, JA3, JA4, QUIC Initial, active prober |
| `doc-id:validation.probe_bench` | [`Probing & Benchmarking`](<Probing-&-Benchmarking>) | operator, reviewer | When to use probe, speed, bench, tests. | [`../src/probe.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/probe.rs), [`../src/speed.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/speed.rs), [`../src/bench.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/bench.rs) | [`Camouflage Target Probe`](Camouflage-Target-Probe), [`Protocol Benchmarks`](Protocol-Benchmarks) | probe, speed, bench, validation, evidence |
| `doc-id:validation.probe` | [`Camouflage Target Probe`](Camouflage-Target-Probe) | operator | Fallback-origin suitability checks and score interpretation. | [`../src/probe.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/probe.rs), [`../src/cli.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/cli.rs) | [`Getting Started & CLI Reference`](<Getting-Started-&-CLI-Reference>), [`Deployment`](Deployment) | plx probe, fallback origin, TLS 1.3, ALPN |
| `doc-id:validation.benchmarks` | [`Protocol Benchmarks`](Protocol-Benchmarks) | reviewer, maintainer | Fixed CPU benchmark suite and result interpretation. | [`../src/bench.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/bench.rs) | [`Probing & Benchmarking`](<Probing-&-Benchmarking>), [`Protocol Commands & Data Records`](<Protocol-Commands-&-Data-Records>) | 59 cases, quick, JSON, CPU benchmark |
| `doc-id:ops.deployment` | [`Deployment`](Deployment) | operator | Deployment workflow and operator checks. | [`../scripts/deploy-vps.sh`](https://github.com/yuzeguitarist/ParallaX/blob/main/scripts/deploy-vps.sh), [`../scripts/uninstall-vps.sh`](https://github.com/yuzeguitarist/ParallaX/blob/main/scripts/uninstall-vps.sh) | [`VPS Deployment Script`](VPS-Deployment-Script), [`Systemd Service & Security Hardening`](<Systemd-Service-&-Security-Hardening>) | VPS, deploy, binary-only, BBR, Polar Signals |
| `doc-id:ops.deploy_script` | [`VPS Deployment Script`](VPS-Deployment-Script) | operator, maintainer | Script flags, staging layout, build modes, remote install. | [`../scripts/deploy-vps.sh`](https://github.com/yuzeguitarist/ParallaX/blob/main/scripts/deploy-vps.sh) | [`Deployment`](Deployment), [`Configuration Reference`](Configuration-Reference) | --reuse-config, --dry-run, --build-mode, --profile-mode |
| `doc-id:ops.systemd_hardening` | [`Systemd Service & Security Hardening`](<Systemd-Service-&-Security-Hardening>) | operator, reviewer | Unit hardening, process dump resistance, secret handling. | [`../scripts/deploy-vps.sh`](https://github.com/yuzeguitarist/ParallaX/blob/main/scripts/deploy-vps.sh), [`../src/process_hardening.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/process_hardening.rs), [`../src/config.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/config.rs) | [`Deployment`](Deployment), [`Configuration Reference`](Configuration-Reference) | systemd, ProtectSystem, NoNewPrivileges, mlock, DONTDUMP |
| `doc-id:glossary` | [`Glossary`](Glossary) | all | Canonical vocabulary and aliases. | Documentation set | This page, [`DeepWiki index`](Home) | glossary, vocabulary, alias, term |

## Source-to-document ownership

| Source path | Primary docs | Also check |
|---|---|---|
| [`../src/cli.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/cli.rs) | [`Getting Started & CLI Reference`](<Getting-Started-&-CLI-Reference>), [`Configuration Reference`](Configuration-Reference) | [`ParallaX Overview`](ParallaX-Overview), [`Probing & Benchmarking`](<Probing-&-Benchmarking>) |
| [`../src/config.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/config.rs) | [`Configuration Reference`](Configuration-Reference) | [`Systemd Service & Security Hardening`](<Systemd-Service-&-Security-Hardening>), [`Traffic Obfuscation`](Traffic-Obfuscation) |
| [`../src/client/runtime.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/client/runtime.rs) | [`Client Runtime & SOCKS5 Proxy`](<Client-Runtime-&-SOCKS5-Proxy>) | [`TCP Camouflage Transport`](TCP-Camouflage-Transport), [`Session Key Derivation & AEAD Transport`](<Session-Key-Derivation-&-AEAD-Transport>) |
| [`../src/client/socks.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/client/socks.rs) | [`Client Runtime & SOCKS5 Proxy`](<Client-Runtime-&-SOCKS5-Proxy>) | [`Configuration Reference`](Configuration-Reference) |
| [`../src/handshake/server.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/handshake/server.rs) | [`Server Runtime & Probing Resistance`](<Server-Runtime-&-Probing-Resistance>) | [`Replay Protection`](Replay-Protection), [`Protocol Commands & Data Records`](<Protocol-Commands-&-Data-Records>) |
| [`../src/handshake/client.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/handshake/client.rs) | [`Post-Quantum Cryptography (ML-KEM & ML-DSA)`](<Post-Quantum-Cryptography-(ML-KEM-&-ML-DSA)>) | [`Session Key Derivation & AEAD Transport`](<Session-Key-Derivation-&-AEAD-Transport>) |
| [`../src/crypto/auth.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/crypto/auth.rs) | [`ClientHello Authentication (PSK + X25519)`](<ClientHello-Authentication-(PSK-+-X25519)>) | [`Replay Protection`](Replay-Protection) |
| [`../src/crypto/session.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/crypto/session.rs) | [`Session Key Derivation & AEAD Transport`](<Session-Key-Derivation-&-AEAD-Transport>) | [`Protocol Commands & Data Records`](<Protocol-Commands-&-Data-Records>) |
| [`../src/crypto/parallel.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/crypto/parallel.rs) | [`Session Key Derivation & AEAD Transport`](<Session-Key-Derivation-&-AEAD-Transport>) | [`Cryptographic Subsystems`](Cryptographic-Subsystems) |
| [`../src/crypto/pq.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/crypto/pq.rs), [`../src/crypto/identity.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/crypto/identity.rs) | [`Post-Quantum Cryptography (ML-KEM & ML-DSA)`](<Post-Quantum-Cryptography-(ML-KEM-&-ML-DSA)>) | [`Cryptographic Subsystems`](Cryptographic-Subsystems) |
| [`../src/crypto/replay.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/crypto/replay.rs) | [`Replay Protection`](Replay-Protection) | [`Server Runtime & Probing Resistance`](<Server-Runtime-&-Probing-Resistance>) |
| [`../src/tls/safari27.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/tls/safari27.rs) | [`TLS Camouflage Layer`](TLS-Camouflage-Layer), [`ClientHello Builder & Browser Profiles`](<ClientHello-Builder-&-Browser-Profiles>) | [`Stateful Safari TLS Camouflage Backend`](Stateful-Safari-TLS-Camouflage-Backend) |
| [`../src/tls/client_hello.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/tls/client_hello.rs), [`../src/tls/record.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/tls/record.rs) | [`TLS Camouflage Layer`](TLS-Camouflage-Layer) | [`ClientHello Authentication (PSK + X25519)`](<ClientHello-Authentication-(PSK-+-X25519)>), [`Protocol Commands & Data Records`](<Protocol-Commands-&-Data-Records>) |
| [`../src/fingerprint/http2.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/fingerprint/http2.rs) | [`HTTP/2 Fingerprinting`](HTTP-2-Fingerprinting) | [`ClientHello Builder & Browser Profiles`](<ClientHello-Builder-&-Browser-Profiles>) |
| [`../src/protocol/command.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/protocol/command.rs), [`../src/protocol/data.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/protocol/data.rs) | [`Protocol Commands & Data Records`](<Protocol-Commands-&-Data-Records>) | [`Session Key Derivation & AEAD Transport`](<Session-Key-Derivation-&-AEAD-Transport>) |
| [`../src/transport/tcp.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/transport/tcp.rs) | [`TCP Camouflage Transport`](TCP-Camouflage-Transport), [`Transport Layer`](Transport-Layer) | [`Deployment`](Deployment) |
| [`../src/transport/udp/`](https://github.com/yuzeguitarist/ParallaX/tree/main/src/transport/udp/) (incl. `quic/`), [`../src/tls/quic/`](https://github.com/yuzeguitarist/ParallaX/tree/main/src/tls/quic/) | [`QUIC Fast Plane`](QUIC-Fast-Plane) | [`QUIC Origin-Splice & Active-Probing Resistance`](<QUIC-Origin-Splice-&-Active-Probing-Resistance>), [`Transport Layer`](Transport-Layer), [`Configuration Reference`](Configuration-Reference) |
| [`../src/crypto/quic_marker.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/crypto/quic_marker.rs), [`../src/transport/udp/marker_replay.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/transport/udp/marker_replay.rs), [`../src/transport/udp/stable.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/transport/udp/stable.rs) | [`QUIC Origin-Splice & Active-Probing Resistance`](<QUIC-Origin-Splice-&-Active-Probing-Resistance>) | [`Replay Protection`](Replay-Protection), [`QUIC Fast Plane`](QUIC-Fast-Plane) |
| [`../src/fingerprint/http3.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/fingerprint/http3.rs) | [`HTTP/3 Fingerprint Façade`](HTTP-3-Fingerprint-Facade) | [`HTTP/2 Fingerprinting`](HTTP-2-Fingerprinting), [`QUIC Fast Plane`](QUIC-Fast-Plane) |
| [`../src/crypto/mldsa/`](https://github.com/yuzeguitarist/ParallaX/tree/main/src/crypto/mldsa/) | [`Hand-Rolled ML-DSA-87`](Hand-Rolled-ML-DSA-87) | [`Post-Quantum Cryptography (ML-KEM & ML-DSA)`](<Post-Quantum-Cryptography-(ML-KEM-&-ML-DSA)>), [`Cryptographic Subsystems`](Cryptographic-Subsystems) |
| [`../src/secret_store.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/secret_store.rs) | [`Secret Store & Sealed Configs`](<Secret-Store-&-Sealed-Configs>) | [`Configuration Reference`](Configuration-Reference), [`Systemd Service & Security Hardening`](<Systemd-Service-&-Security-Hardening>) |
| [`../src/netmatrix.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/netmatrix.rs) | [`Probing & Benchmarking`](<Probing-&-Benchmarking>) | [`Getting Started & CLI Reference`](<Getting-Started-&-CLI-Reference>) |
| [`../src/traffic.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/traffic.rs) | [`Traffic Obfuscation`](Traffic-Obfuscation), [`Padding & Timing Profiles`](<Padding-&-Timing-Profiles>), [`Cover Traffic`](Cover-Traffic) | [`Configuration Reference`](Configuration-Reference) |
| [`../src/probe.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/probe.rs) | [`Camouflage Target Probe`](Camouflage-Target-Probe) | [`Deployment`](Deployment), [`Getting Started & CLI Reference`](<Getting-Started-&-CLI-Reference>) |
| [`../src/speed.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/speed.rs) | [`Probing & Benchmarking`](<Probing-&-Benchmarking>) | [`Getting Started & CLI Reference`](<Getting-Started-&-CLI-Reference>) |
| [`../src/bench.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/bench.rs) | [`Protocol Benchmarks`](Protocol-Benchmarks) | [`Probing & Benchmarking`](<Probing-&-Benchmarking>) |
| [`../src/process_hardening.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/src/process_hardening.rs) | [`Systemd Service & Security Hardening`](<Systemd-Service-&-Security-Hardening>) | [`Configuration Reference`](Configuration-Reference) |
| [`../scripts/deploy-vps.sh`](https://github.com/yuzeguitarist/ParallaX/blob/main/scripts/deploy-vps.sh) | [`Deployment`](Deployment), [`VPS Deployment Script`](VPS-Deployment-Script) | [`Systemd Service & Security Hardening`](<Systemd-Service-&-Security-Hardening>) |
| [`../tests/gfw_simulator.rs`](https://github.com/yuzeguitarist/ParallaX/blob/main/tests/gfw_simulator.rs), [`../tests/gfw_sim/`](https://github.com/yuzeguitarist/ParallaX/tree/main/tests/gfw_sim/) | [`GFW Simulator & QUIC Research`](<GFW-Simulator-&-QUIC-Research>) | [`Probing & Benchmarking`](<Probing-&-Benchmarking>) |

## Freshness and drift checks

Run these checks after broad documentation edits:

```bash
cargo run --locked --quiet -- --help
cargo fmt --all -- --check
cargo test --locked --test gfw_simulator
```

Then run a local Markdown link pass and stale-reference search:

```bash
python3 - <<'PY'
from pathlib import Path

root = Path('.')
missing = []

def markdown_links(line):
    start = 0
    while True:
        label_end = line.find('](', start)
        if label_end == -1:
            return
        if label_end > 0 and line[label_end - 1] == '\\':
            start = label_end + 2
            continue
        pos = label_end + 2
        if pos < len(line) and line[pos] == '<':
            close = line.find('>)', pos)
            if close == -1:
                start = pos
                continue
            yield line[pos + 1:close]
            start = close + 2
            continue
        depth = 0
        end = pos
        while end < len(line):
            ch = line[end]
            if ch == '(':
                depth += 1
            elif ch == ')':
                if depth == 0:
                    yield line[pos:end]
                    break
                depth -= 1
            end += 1
        start = end + 1

for md in root.glob('**/*.md'):
    in_fence = False
    for n, line in enumerate(md.read_text(encoding='utf-8').splitlines(), 1):
        if line.startswith('```'):
            in_fence = not in_fence
            continue
        if in_fence:
            continue
        for raw in markdown_links(line):
            target = raw.strip()
            if '://' in target or target.startswith('#') or target.startswith('mailto:'):
                continue
            target = target.split('#', 1)[0].strip('<>')
            if not target:
                continue
            if not (md.parent / target).exists():
                missing.append(f'{md}:{n}: {raw}')
if missing:
    print('\n'.join(missing))
    raise SystemExit(1)
print('all local markdown links resolve')
PY

rg -n "QUIC-Transport|ParallaxDeepWiki|blob/[0-9a-f]{7}|Devin" \
  README.md ParallaX-DeepWiki --glob '!Documentation-Metadata-Search-Graph.md' || true
rg -n "\.\./docs/" README.md ParallaX-DeepWiki \
  --glob '!Documentation-Metadata-Search-Graph.md' || true
```

Use this interpretation:

- Root deployment material should link to [`Deployment`](Deployment) or the
  root deployment file deliberately, not through stale prose copied from older
  docs.
- The `--quic` spelling should appear only as a negative statement that the CLI has no
  such flag; the experimental UDP/QUIC fast plane is configured via `[udp].enabled`,
  not a CLI flag.
- A parent-level docs-directory reference should not appear unless a real
  documentation directory exists again.
