# vessel

[![CI](https://github.com/cabrinha/vessel/actions/workflows/ci.yml/badge.svg)](https://github.com/cabrinha/vessel/actions/workflows/ci.yml)
![Blood 0.0.19](https://img.shields.io/badge/blood-0.0.19-crimson)
![License: MIT](https://img.shields.io/badge/license-MIT-blue)

**A native Kubernetes client for [Blood](https://blood-lang.org).**

*Blood flows through vessels, and vessels carry containers.*

`vessel` is a lean, zero-cluster-testable Kubernetes API client built on Blood's first-party `http` and `yaml` packages, designed to pair naturally with [`vitals`](https://github.com/cabrinha/vitals) (OpenTelemetry).

## Ecosystem

| Package | Purpose |
| --- | --- |
| [`vitals`](https://github.com/cabrinha/vitals) | OpenTelemetry (Traces, Metrics, Logs) |
| **`vessel`** | **Kubernetes client SDK** |
| `artery` | Kubernetes controller / operator runtime *(planned)* |
| `pulse` | Health checks and readiness *(planned)* |
| `plasma` | Distributed caching *(planned)* |
| `marrow` | Code generation and API schemas *(planned)* |
| `bloodkube` | Standalone `kubectl` alternative written in Blood *(planned)* |

## Install

No `--name` flag needed — `vessel` is a valid Blood package identifier:

```sh
blood pkg add github:cabrinha/vessel@v0.1.0
```

## Quick start

```blood
let cfg: vessel.KubeConfig = vessel.KubeConfig.from_env()?
let client: vessel.KubeClient = vessel.KubeClient.new(move cfg)

let pods_res: vessel.ApiResource = vessel.ApiResource.core("v1", "pods", true)
let raw_pods: str = client.list_raw(pods_res, "default", vessel.ListOptions.default())?
```

## What's included (Phase 1)

- **Core Kubernetes types** ([`src/types.blood`](src/types.blood)): `KubeError` (`Config`, `Http`, `ApiStatus`, `Json`, `Io`, `Gone`), `TypeMeta`, `ObjectMeta` (`r#namespace`), `OwnerReference`, `ListMeta`, `Status`, `ListOptions`, `PatchType` (`StrategicMerge`, `Merge`, `JsonPatch`, `ServerSideApply`), `ApiResource` (core `/api/v1` + grouped `/apis/<g>/<v>`), `WatchEventKind`, and `WatchEvent` (`.decode_object<T>()`).
- **Config loading** ([`src/config.blood`](src/config.blood)): `KubeConfig.in_cluster()` (reads `KUBERNETES_SERVICE_HOST`/`PORT` and ServiceAccount files via `std.sys.Env` + `std.sys.Fs`), `KubeConfig.from_yaml()` (via `pkg/yaml` + base64 CA decode), and `KubeConfig.from_env()`.
- **REST client & watch decoder** ([`src/client.blood`](src/client.blood)): `KubeClient` (`get_raw`, `list_raw`, `create_raw`, `replace_raw`, `patch_raw`, `delete_raw`, `get_status_raw`, `patch_status_raw`), `410` → `KubeError.Gone`, JSON `Status` error decoding, and `parse_watch_events(ndjson)`.
- **Zero-cluster tests** ([`src/vessel_tests.blood`](src/vessel_tests.blood)): runs entirely over `http.Client.Stub`, `std.sys.MemFs`, and fake `std.sys.Env`.

## Known Blood `0.0.19` limitation

`http.Client.Live` / `ClientFetchConfig` does not yet support per-client custom CA bundles or client-certificate mTLS (tracked in [anomalyco/blood#2936](https://github.com/anomalyco/blood/issues/2936)). In-cluster bearer-token auth works via a custom `std.sys.TlsRoots` layer returning `ca.crt`, and local dev works via `kubectl proxy` or a token-based kubeconfig context.

## Development

```sh
blood pkg fetch
blood check --all-errors
blood lint
blood test
blood test --release
```

## License

[MIT](LICENSE)
