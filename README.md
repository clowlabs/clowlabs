<!-- clowlabs:setup-manifest v1 -->
```yaml
schema: clowlabs.setup-manifest/v1
owner: clowlabs
profile_url: https://github.com/clowlabs

upstream:
  finch:
    repo: https://github.com/0x4D31/finch
    commit: dab1338816b8277f08c538d21258e656c69f142b
    commit_short: dab1338
    license: Apache-2.0
    go_mod_version: "1.24"
  fingerproxy:
    repo: https://github.com/0x4D31/fingerproxy
    commit: 69308e3d6d1cda7325506961a5bd0ffe83553e90
    commit_short: 69308e3
    tag: v1.2.6-finch
    license: Apache-2.0
    go_mod_version: "1.21.7"

setup_package:
  status: public-setup
  repo_url: https://github.com/clowlabs/finch-har
  instructions: AGENTS.md
  notice: NOTICE
  license: Apache-2.0
  sibling_layout_required: true # finch/go.mod replaces fingerproxy => ../fingerproxy
  patches:
    - path: changes/finch.patch
      target_repo: finch
      base_commit: dab1338816b8277f08c538d21258e656c69f142b
    - path: changes/fingerproxy.patch
      target_repo: fingerproxy
      base_commit: 69308e3d6d1cda7325506961a5bd0ffe83553e90

fork_changes:
  - id: 1
    name: echo_cert_key
    repos: [finch]
    summary: Add --cert/-C and --key/-K flags (plus FINCH_CERT/FINCH_KEY) to finch echo.
  - id: 2
    name: http_host_and_event_host
    repos: [finch]
    summary: Add http_host HCL rule matcher with port normalization and Event.Host JSONL logging.
  - id: 3
    name: ja4_grease_sigalg_skip
    repos: [fingerproxy]
    summary: Skip GREASE values in TLS signature_algorithms when computing JA4 fingerprints.
  - id: 4
    name: h1_rst_count_and_graceful_return
    repos: [fingerproxy]
    summary: Replace HTTP/1.1 accept-loop panic on client RSTs with countingHTTP1Listener and graceful exit.
  - id: 5
    name: h2_per_stream_metadata_copy
    repos: [fingerproxy]
    summary: Copy per-stream Metadata in HTTP/2 newWriterAndRequest to prevent concurrent header overwrites.
  - id: 6
    name: per_connection_conn_id
    repos: [finch, fingerproxy]
    summary: Assign atomic monotonic conn-<N> IDs exposed on /fp/detail and Event.ConnID.

build:
  workdir: finch
  cgo_enabled: 0
  command_windows: "CGO_ENABLED=0 go build -o ../finch.exe ./cmd/finch"
  command_unix: "CGO_ENABLED=0 go build -o ../bin/finch ./cmd/finch"
  reference_go_version: "go1.27.0 windows/amd64"
  reference_pre_patch_sha256: "5f9ca3e528e67e1bd2ab989c0b037ba61fb06a124212c6ce53877af7cd76b42c"
  reference_post_patch_sha256: "09394a6f388133775d14d54ffd165dfdd9f2ed491bc678e75efec23e0c6d3cf6"

harness:
  status: private-reference
  modules_count: 16
  test_files_count: 3
  synthetic_fixtures: [demo_site, android_site, ios_site]
  axes_count: 9
  gate_codes_count: 12

related_public_repos:
  - https://github.com/clowlabs/synth-persona-engine
  - https://github.com/clowlabs/openchamber-skill-bundles
```

# clowlabs

Systems tooling focused on TLS/HTTP/2 protocol conformance, deterministic synthetic test data, and reproducible developer workflows.

## Finch & HAR Conformance Work

[Finch](https://github.com/0x4D31/finch) (built atop [Fingerproxy](https://github.com/0x4D31/fingerproxy), both Apache-2.0) is an open-source, fingerprint-aware TLS reverse proxy that inspects JA3, JA4, JA4H, and HTTP/2 Akamai fingerprints and evaluates HCL traffic rules in real time. Upstream authorship and project direction belong solely to their respective maintainers; nothing here redistributes full upstream source trees or claims upstream endorsement.

My local six-patch delta extends pinned upstream commits (`finch@dab1338` and `fingerproxy@69308e3` / `v1.2.6-finch`) to support deterministic local loopback verification and high-concurrency stability:

1. **TLS echo certificate flags** (`--cert`/`--key` on `finch echo`) for running under a local test CA.
2. **Host-aware rule matching and logging** (`http_host` HCL field with `:443`/listener-port normalization and `Event.Host` in JSONL logs).
3. **JA4 GREASE signature-algorithm filtering** so GREASE codepoints in `signature_algorithms` do not perturb JA4 digests.
4. **HTTP/1.1 RST resilience** replacing an accept-loop `panic` with counted, graceful connection error handling.
5. **Per-stream HTTP/2 metadata isolation** preventing concurrent multiplexed streams from overwriting each other's captured header frames.
6. **Per-connection `conn_id` tracking** on `/fp/detail` and JSONL events to prove multi-connection fingerprint stability across distinct TLS handshakes.

Alongside the fork, a private reference HAR conformance harness (16 Python modules, 3 test suites, 9 verification axes, and 12 fail-closed gate codes) validates HTTP client implementations offline against loopback mock servers. It verifies four simultaneous properties: wire structure, fresh per-run issuance, client-derived predicates, and TLS/HTTP/2 fingerprint fidelity.

## Public vs. Private Boundary

- **Public**: [clowlabs/synth-persona-engine](https://github.com/clowlabs/synth-persona-engine), [clowlabs/openchamber-skill-bundles](https://github.com/clowlabs/openchamber-skill-bundles), and the minimal patch-only setup package at [clowlabs/finch-har](https://github.com/clowlabs/finch-har) (status: `public-setup`).
- **Private (`private-reference`)**: the 16-module conformance harness, private captures, local certificates, network configurations, and compiled binaries. Only synthetic fixture designs (`demo_site`, `android_site`, `ios_site`) are referenced publicly.
