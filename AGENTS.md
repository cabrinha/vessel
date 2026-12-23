# AGENTS.md — `vessel`

A native Kubernetes client SDK for Blood (`0.0.19`), built on first-party `http` and `yaml`.

## Repository Layout

- `package.blood` / `package.lock` — manifest (`name: "vessel"`, `toolchain: "0.0.19"`, deps: `http`, `yaml`).
- `src/types.blood` — `KubeError`, `TypeMeta`, `OwnerReference`, `ObjectMeta`, `ListMeta`, `Status`, `ListOptions`, `PatchType`, `ApiResource`, `WatchEventKind`, `WatchEvent`.
- `src/config.blood` — `KubeConfig` (`.in_cluster()`, `.from_yaml()`, `.from_yaml_with_fs()`, `.from_env()`).
- `src/client.blood` — `KubeClient` REST methods (`get_raw`, `list_raw`, `create_raw`, `replace_raw`, `patch_raw`, `delete_raw`, `get_status_raw`, `patch_status_raw`) and `parse_watch_events(ndjson)`.
- `src/vessel_tests.blood` — zero-cluster unit tests over `http.Client.Stub`, `std.sys.MemFs`, and fake `std.sys.Env`.

## Verification Commands

Run before finishing any change:

```sh
blood check --all-errors
blood lint 2>&1 | grep -E '^(src/|vessel\.)'   # must produce no output
blood test
blood test --release
```

## Blood `0.0.19` Conventions & Constraints

- Keep dependencies lean (`http`, `yaml`). Do not add heavy transitive deps without good reason.
- Keep `src/` lint-clean (`0` warnings, `0` advice). Avoid `unsafe` and unnecessary `.copy()`.
- `namespace` is a reserved keyword in Blood: use `r#namespace` on structs (e.g., `ObjectMeta`) and `ns` for function parameters.
- `match (try ...)` requires parentheses around `try`.
- Test everything without a live cluster using `http.Client.Stub`, `std.sys.MemFs`, and an in-memory `std.sys.Env` layer.
- **Known upstream TLS gap ([anomalyco/blood#2936](https://github.com/anomalyco/blood/issues/2936)):** `http.Client.Live` / `ClientFetchConfig` only exposes `allow_http` and `allow_private_ips` and reads trust anchors solely from `std.sys.TlsRoots`. `KubeConfig` preserves `ca_cert_pem`; for in-cluster HTTPS today, supply a custom `std.sys.TlsRoots` layer returning `/var/run/secrets/kubernetes.io/serviceaccount/ca.crt` alongside a ServiceAccount bearer token. Client-cert mTLS (e.g., admin k3s/kind kubeconfigs) requires upstream support or a `kubectl proxy` sidecar.

## Kubernetes Client & Operator Best Practices

- **URL & API group correctness:** Core resources use `/api/v1/...`; named groups use `/apis/<group>/<version>/...`. Always percent-encode query parameter values (`labelSelector`, `fieldSelector`, `continue`, `fieldManager`).
- **Status & errors:** Treat HTTP `410 Gone` as a distinct `KubeError.Gone` error (not a generic HTTP failure) so watch/informer loops immediately clear their bookmark and relist. Parse Kubernetes JSON `Status` objects on all non-2xx responses to preserve `reason`, `message`, and `code`.
- **Optimistic concurrency & patching:** Respect `metadata.resourceVersion` on `replace` calls and handle `409 Conflict` by re-reading and retrying. Prefer `ServerSideApply` (`application/apply-patch+yaml` / JSON with explicit `fieldManager`) or `Merge` / `StrategicMerge` patches for partial updates; update status through the `/status` subresource (`patch_status_raw`) rather than overwriting `.spec`.
- **Watch & informer hygiene:** Track the latest `resourceVersion` from `LIST` and `WATCH` (`ADDED`, `MODIFIED`, `DELETED`, `BOOKMARK`) events. Treat `ERROR` events with `code == 410` identically to HTTP `410 Gone`. Use bounded backoff with jitter on reconnects.
- **Operator reconciliation:** Reconcilers must be idempotent and level-triggered (derive desired state from current cluster state, not event sequence). Use `ownerReferences` for automatic garbage collection of owned child resources, and finalizers only when external cleanup is genuinely required (always remove the finalizer on delete completion so resources don't stick in `Terminating`).
- **Least-privilege RBAC & secrets:** Never log bearer tokens, kubeconfig keys, or `Secret` payloads. Document the minimal `verbs` and `resources` required for any controller/operator built on `vessel`.
- **Graceful shutdown:** On `SIGTERM`/`SIGINT`, stop accepting new work and drain active reconciliations cleanly (use `std.sys.Signals.open([.Term, .Int])` on the main thread before spawning worker threads on Linux).
