# kube

Pure-Blood Kubernetes client library (`namespace kube`, Blood `0.0.19`) built on Blood's `http` and `yaml` packages.

## Status

Phase 1 + Watch Event Decoder implemented:

- **Core types (`src/types.blood`)**: `KubeError`, `TypeMeta`, `ObjectMeta`, `OwnerReference`, `ListMeta`, `Status`, `ListOptions`, `PatchType`, `ApiResource`, `WatchEventKind`, `WatchEvent`.
- **Configuration (`src/config.blood`)**:
  - `KubeConfig.in_cluster()` via `std.sys.Env` + `std.sys.Fs` (fully testable with `std.sys.MemFs`).
  - `KubeConfig.from_yaml()` / `KubeConfig.from_yaml_with_fs()` parsing standard kubeconfig YAML (`current-context`, `contexts`, `clusters`, `users`, base64-decoded `certificate-authority-data`, `certificate-authority`, `token`, `namespace`).
  - `KubeConfig.from_env()` preferring `KUBECONFIG` and falling back to `in_cluster()`.
- **REST client & watch decoder (`src/client.blood`)**:
  - `KubeClient` CRUD (`get_raw`, `list_raw`, `create_raw`, `replace_raw`, `patch_raw`, `delete_raw`) and `/status` subresource helpers (`get_status_raw`, `patch_status_raw`).
  - `410 Gone` mapped to `KubeError.Gone`; non-2xx `Status` JSON parsed into `KubeError.ApiStatus`.
  - `parse_watch_events(ndjson)` NDJSON decoder yielding `Vec<WatchEvent>` with verbatim `raw_object` JSON.

### Roadmap

- **Phase 2**: Streaming watch loop (`http.Client.open` / `read_body`) with `resourceVersion` bookmark tracking, backoff, and `410 Gone` relist recovery feeding an informer cache.
- **Phase 3**: `Reconciler` controller runtime with workqueue deduplication, requeue semantics, finalizers, and `vitals` (OTel) observability integration.

## Blood `0.0.19` Constraints

- `http.Client.Live` / `http.ClientFetch` currently load TLS trust anchors only from `std.sys.TlsRoots` (`tls.TrustStore.system()`). `KubeConfig.ca_cert_pem` is parsed and preserved, but custom CA PEM bundles and mTLS client certificates are not yet exposed by `http.ClientFetchConfig`.
- `namespace` is a keyword in Blood, so `ObjectMeta`'s field is declared as `r#namespace`.

## Verification

```sh
blood pkg fetch
blood check --all-errors
blood lint
blood test
blood test --release
```

## License

MIT License — Copyright (c) 2026 Scott Cabrinha.
