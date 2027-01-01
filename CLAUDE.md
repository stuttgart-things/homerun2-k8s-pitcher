# CLAUDE.md

## Project

homerun2-k8s-pitcher — Go microservice that watches a Kubernetes cluster via informers and collectors, pitching real-time events and periodic snapshots to Redis Streams.

## Tech Stack

- **Language**: Go 1.24+
- **K8s client**: `k8s.io/client-go` (dynamic informers)
- **Queue**: Redis Streams via `homerun-library`
- **Config**: YAML profile (`K8sPitcherProfile`)
- **Build**: ko (`.ko.yaml`), no Dockerfile
- **CI**: Dagger modules (`.dagger/homerun2-k8s-pitcher/main.go`), Taskfile
- **Deploy**: KCL manifests (`kcl/`), GitHub Actions, semantic-release

## Architecture

```
K8s API → informers (real-time add/update/delete)  → Redis Streams
        → collectors (periodic snapshots)           → Redis Streams
```

## Key Paths

- `main.go` — entrypoint: flag parsing, profile loading, orchestration
- `internal/profile/` — K8sPitcherProfile types and YAML loader
- `internal/kube/` — K8s client init (kubeconfig + in-cluster), secret resolution
- `internal/collector/` — periodic gatherers: built-in kinds (Node, Pod, Event) or any GVR; `mode: snapshot` = one message per run with all objects as payload (#103)
- `internal/inventory/` — inventory snapshot (`kind: Inventory`, #108): server version, nodes, images in use, Flux/Argo CD/Crossplane releases, payload `inventory/v1`
- `internal/summary/` — message text per kind; `k8sgpt.go`: K8sGPT Results as findings (title, severity, error texts, #99), `Fingerprint`, `SnapshotHeader` (#103)
- `internal/informer/` — dynamic informer manager (any GVR including CRDs); `conditions.go` filters condition flips (ignoreStatuses, ignoreReasons, minDuration timers, injectable clock, #89); `flipEvent` severity with `reasonSeverity` overrides (#98)
- `internal/pitcher/` — K8sEvent → Redis Streams via homerun-library
- `internal/config/` — logging setup
- `internal/throttle/` — cooldown and rate limit around the pitcher (#87)
- `internal/probe/` — endpoint probes (#109): `discover.go` Ingress/HTTPRoute hosts (opt-out annotation, unserved HTTPRoute skipped), `prober.go` GET + cert checks (injectable client, roots, clock), `findings.go` findings/v1 payload + fingerprint, `manager.go` rounds, state-change events, snapshots, `metrics.go` Prometheus `/metrics` (own server, `spec.probes.metricsPort`)
- `profiles/` — example YAML profiles (dev, production, crossplane-inventory, important-events, k8sgpt-results, inventory, endpoint-probes)

## CLI Usage

```bash
# CLI mode with kubeconfig
homerun2-k8s-pitcher --profile profiles/dev.yaml --kubeconfig ~/.kube/config

# In-cluster (profile mounted as ConfigMap)
homerun2-k8s-pitcher --profile /etc/k8s-pitcher/profile.yaml
```

## Git Workflow

**Branch-per-issue with PR and merge.**

### Branch naming

- `fix/<issue-number>-<short-description>` for bugs
- `feat/<issue-number>-<short-description>` for features
- `test/<issue-number>-<short-description>` for test-only changes

### Commit messages

- Use conventional commits: `fix:`, `feat:`, `test:`, `chore:`, `docs:`
- End with `Co-Authored-By: Claude Opus 4.6 <noreply@anthropic.com>` when Claude authored
- Include `Closes #<issue-number>` to auto-close issues

## Code Conventions

- No Dockerfile — use ko for image builds
- Config via YAML profile, secrets resolved from K8s or inline
- Tests: `go test ./...` — unit tests must not require Redis or K8s cluster

## Testing

```bash
go test ./...
task lint
task build-test-binary
task build-scan-image-ko
```
