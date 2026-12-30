[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE) [![Platform](https://img.shields.io/badge/platform-tracebloc-00C9A7.svg)](https://ai.tracebloc.io)

# tracebloc CLI

The customer-facing CLI for tracebloc: log in, provision this machine as a client, ingest and manage datasets, inspect and diagnose the environment, size tracebloc's compute share, and offboard — no Helm, no YAML, no kubectl. The data path wraps the same `POST /internal/submit-ingestion-run` protocol the [`tracebloc/ingestor`](https://github.com/tracebloc/client/tree/main/ingestor) Helm chart uses, so any cluster running the parent [`tracebloc/client`](https://github.com/tracebloc/client) chart can be targeted directly from a developer's workstation.

## About the public repository

The public [`tracebloc/cli`](https://github.com/tracebloc/cli) repository is a **publish-only mirror**. It holds the released binaries, install scripts and checksums on the [releases page](https://github.com/tracebloc/cli/releases), this README, the [license](LICENSE) and the [user docs](docs/). Every stable release rewrites it automatically from a private source repository, which means:

- **Pull requests are not accepted there.** It carries no source tree, and anything merged into it would be overwritten by the next publish.
- **Bug reports about the released binary are welcome** as [issues](https://github.com/tracebloc/cli/issues) — include the output of `tracebloc version`, your platform, and the command you ran. Roadmap and internal work are tracked privately.
- **Security vulnerabilities go privately, never as an issue:** see [docs/SECURITY.md](docs/SECURITY.md).
- **Every release is cosign-signed**, and the installer verifies the signature before it installs — see [Customer experience](#customer-experience).

## Status

**The latest stable [release](https://github.com/tracebloc/cli/releases/latest) is the one to install** — the releases page, not this file, says which version that is. It covers the whole client lifecycle:

| Area | Commands |
|---|---|
| Your account | `login` (browser device flow), `logout`, `auth status`, `account` (choose the account this CLI works in), `open` (your dashboard in the browser) |
| This machine's client | `client create` (guided provisioning), `client status`, `machine` / `machine set` (its name and provider), `resources` / `resources set` (compute share), `upgrade` (update the CLI and this machine's install), `prepare-host` (an administrator readies a shared Linux machine, once), `delete` (offboard) |
| Other clients on your account | `client remove <environment-key>` (revoke a client whose machine is gone, or one on a cluster you administer from here such as EKS; its history stays on tracebloc) |
| Datasets | `data ingest`, `data list`, `data delete`, `data validate` (checks an ingest YAML) |
| Environment | `cluster info`, `doctor` (✔/⚠/✖ health checks + remedies), `outbound` (the record of what left your secure environment) |
| Meta | `version`, `completion`, and the status-aware home screen — run bare `tracebloc` (or its alias `tb`) |

Shipped in v0.9.0, after the v0.8.0 cut: `resources` / `resources set`, the status-aware home screen, top-level `doctor` (v0.8.0 had it only as `cluster doctor`), and `semantic_segmentation` support. The full navigation map — every command, decision point, and exit path — lives in [`docs/cli-navigation.md`](docs/cli-navigation.md).

`data ingest` covers **all 18 task categories**: `image_classification`, `object_detection`, `keypoint_detection`, `semantic_segmentation`, `text_classification`, `multi_label_text_classification`, `text_regression`, `token_classification`, `sentence_pair_classification`, `masked_language_modeling`, `causal_language_modeling`, `seq2seq`, `embeddings`, `tabular_classification`, `tabular_regression`, `time_series_forecasting`, `time_series_classification`, and `time_to_event_prediction` (`semantic_segmentation` — the 16th — landed in v0.9).

The release pipeline ships every release as **cosign-signed binaries** for Linux (`amd64`, `arm64`), macOS (`arm64`: Apple silicon with macOS 26 or later) and Windows (`amd64`; Windows 11 on ARM runs it under its built-in x64 emulation), each beside a signed, compressed archive of itself (`.tar.gz`, or `.zip` on Windows) that the install scripts download, with `SHA256SUMS` and the install scripts. 32-bit Linux (`386`, `arm`), Windows 10 on ARM, Intel Macs and macOS 15 or older are not supported; `install.sh` refuses them by name. GitHub releases plus the cosign-verified `install.sh` are the install path — see [Customer experience](#customer-experience) or [build from source](#building-from-source).

The Helm chart remains a sibling interface for the Kubernetes-native workflow: `helm install tracebloc/ingestor --set-file ingestConfig=./ingest.yaml` (see the chart's [README](https://github.com/tracebloc/client/blob/main/ingestor/README.md)).

## Why a CLI in addition to the chart?

The chart works well for one persona — a Kubernetes-fluent ML engineer at a customer who already has data staged on a shared cluster filesystem. For everyone else (data scientists with local data, ML engineers with cloud sources, platform engineers running GitOps, repeat-ingest users), the chart hands them at least three foreign mental models in a trench coat.

The CLI is a sibling interface to the chart, not a replacement. Both translate to the same protocol; the customer picks the one that matches their workflow.

```
Customer interfaces (pick one or many):
┌─────────────────────────────────────────────────┐
│  Web UI       Studio for clicking through       │  ← future
│  CLI          `tracebloc data ingest ./data`   │  ← this repo
│  Python SDK   `IngestConfig(...).submit()`      │  ← future
│  K8s CRD      `kubectl apply` Ingestion CR      │  ← future
│  Helm chart   tracebloc/ingestor                │  ← today
└─────────────────────────────────────────────────┘
                       │
                       │  All translate to the same protocol —
                       │  no special-casing in jobs-manager
                       ▼
┌─────────────────────────────────────────────────┐
│  POST /internal/submit-ingestion-run            │
│  Protocol: ingest.v1.json schema                │
└─────────────────────────────────────────────────┘
```

The protocol — the v1 schema + the POST endpoint — is the stable point. Everything above is interchangeable.

## Customer experience

> Installs the latest stable release. Pin a specific version with `--version vX.Y.Z` (`sh`) or `$env:TRACEBLOC_RELEASE_VERSION` (PowerShell), or [build from source](#building-from-source).
>
> Installer environment overrides: `TRACEBLOC_RELEASE_VERSION` (same as `--version`), `TRACEBLOC_INSTALL_PREFIX` (same as `--prefix`; the install directory) and, `sh` only, `TRACEBLOC_COSIGN_VERSION` (the cosign release bootstrapped to verify the signature when cosign is not installed) with `TRACEBLOC_COSIGN_SHA256` (that build's SHA-256, needed for any version but the default). Both installers also read `TRACEBLOC_COSIGN`, the path of a cosign the tracebloc client installer has already downloaded; it is used only when its SHA-256 is the pinned cosign build's, and downloaded otherwise. The older unprefixed `RELEASE_VERSION`, `COSIGN_VERSION` and `INSTALL_PREFIX` are no longer read, so an unrelated variable of the same name in your environment never pins the install.

```bash
# Install — Linux / macOS
curl -fsSL https://github.com/tracebloc/cli/releases/latest/download/install.sh | sh
# Install — Windows (PowerShell)
irm https://github.com/tracebloc/cli/releases/latest/download/install.ps1 | iex
# The installer also creates a short alias: tb works everywhere tracebloc does.

# Per dataset
tracebloc data ingest ./my-data \
  --name cats_dogs_train \
  --task image_classification \
  --intent train \
  --label-column label
```

> **`tracebloc: command not found` after installing?** The binary installs to `~/.local/bin` when `/usr/local/bin` isn't writable, and an already-running shell won't see the new PATH entry until you open a new terminal (or `. ~/.bashrc`). See **[Troubleshooting installation](docs/troubleshooting.md)**.

> **Signature verification is mandatory.** The installer verifies the binary's
> SHA256 **and** its cosign signature before installing. If `cosign` isn't on
> PATH it bootstraps a pinned, checksum-verified copy; if it can't, the install
> **fails closed** rather than trusting the same-channel checksum alone (it no
> longer silently skips the signature). The one escape, for a genuinely
> constrained environment, is to re-run with `TRACEBLOC_ALLOW_UNVERIFIED=1` —
> which prints a loud warning. For the highest trust, pre-install `cosign`
> (your package manager, or the [released binary](https://github.com/sigstore/cosign/releases)) before running the installer.

What that runs under the curtain:

1. Reads kubeconfig, discovers the parent `tracebloc/client` release in the cluster
2. Validates the implied `ingest.yaml` against the v1 schema locally (instant feedback)
3. Mints an `ingestor` ServiceAccount token via TokenRequest
4. Stages the local files into the cluster's shared PVC via an ephemeral Pod
5. POSTs the request to jobs-manager
6. Watches the ingestor Job; streams logs; prints the summary

The customer never touches Helm, never edits YAML, never runs `kubectl cp`.

## Building from source

The source is developed in a private repository; the public [`tracebloc/cli`](https://github.com/tracebloc/cli) repository is its publish-only mirror (see [About the public repository](#about-the-public-repository)) and carries no source tree. From a checkout of the source:

```bash
go build -o tracebloc ./cmd/tracebloc
./tracebloc version
```

Requires Go 1.27 or newer (the sigstore dependencies set the floor; see `go.mod`). The binary self-reports its build metadata; a `go build` without `-ldflags` reports `dev / unknown / unknown` for version/git-sha/build-date so support can tell a local hack apart from a release build.

```bash
# Release-style build with version metadata
go build -ldflags "\
  -X main.version=$(git describe --tags --always) \
  -X main.gitSHA=$(git rev-parse --short HEAD) \
  -X main.buildDate=$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
  -o tracebloc ./cmd/tracebloc
```

## Roadmap

All v0.1 phases are merged:

| Phase | What | Status |
|---|---|---|
| 0 | Repo bootstrap + Go module + CI + `tracebloc version` | ✅ |
| 1 | Embed `ingest.v1.json` + `tracebloc data validate <path>` (local-only) | ✅ |
| 2 | Cluster discovery + ingestor SA token via TokenRequest | ✅ |
| 3 | Stage data into the shared PVC via ephemeral Pod | ✅ |
| 4 | Submit to jobs-manager + watch ingestor Job + summary | ✅ |
| 5 | GitHub Releases + install.sh distribution (Homebrew tap dropped) | ✅ — [`v0.1.0`](https://github.com/tracebloc/cli/releases/tag/v0.1.0) released |

Beyond the original phases, `data ingest` was widened from image-classification-only to every task category listed under [Status](#status), and the test suite gained unit-coverage wins plus a kind-based integration harness for the real-I/O seams.

**v0.2–v0.3** added guided `data ingest`, `dataset list` / `dataset rm`, and home-screen polish. **v0.4–v0.5** added browser sign-in (`login` / `logout` / `auth status`), one-command client provisioning, `cluster doctor`, and the `dataset` → `data` rename. **v0.6–v0.8** hardened ingest end to end: namespace discovery, plain-language copy, flag renames, flexible file-or-folder input, tabular schema confirmation, and the five text tasks. **v0.9** added `resources` / `resources set`, the status-aware home screen, top-level `doctor`, and `semantic_segmentation`; the v0.10 line followed, and the [releases page](https://github.com/tracebloc/cli/releases) carries the changelog from there on. **Next:** cloud-source ingestion (S3/GCS/HTTPS) (planned). Found a bug in a released binary? [Open an issue](https://github.com/tracebloc/cli/issues); the roadmap itself is tracked privately.

## Related

- [tracebloc/client](https://github.com/tracebloc/client) — the parent Helm chart this CLI submits to, and where the [`tracebloc/ingestor`](https://github.com/tracebloc/client/tree/main/ingestor) subchart lives.
- The ingest JSON schema (`ingest.v1.json`) ships embedded in the binary — `tracebloc data validate <path>` checks an ingest YAML against it locally, with no cluster in reach.

## License

Apache 2.0 — see [LICENSE](LICENSE).
