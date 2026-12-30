# Provider development with Tilt

This directory contains a [Tilt](https://tilt.dev/) setup for developing
`provider-kubeai`. It installs the latest released OpenEverest v2 core and the
[KubeAI](https://www.kubeai.org/) operator, then builds and deploys this
provider, with live-reload on every code change.

You do **not** need a local checkout of the OpenEverest core.

## Prerequisites

- Docker
- kubectl
- Helm
- [k3d](https://k3d.io/)
- [Tilt](https://docs.tilt.dev/install.html)

## Quick start

```sh
# 1. (Optional) configure the environment
cp dev/.env.example dev/.env

# 2. Create the local cluster and start Tilt
make dev-up
```

Tilt opens its dashboard at <http://localhost:10350>. Once everything is green:

- The Everest UI/API is available at <http://localhost:8080>
  (default credentials: `admin` / `admin`).
- The KubeAI OpenAI-compatible API is port-forwarded to <http://localhost:8000>.

Apply an example Instance to exercise the provider (CPU/Ollama, safe on a
laptop):

```sh
kubectl apply -f examples/instance-simple.yaml
kubectl get instances -w
```

Wake the model and call it (use `/openai/v1/...`, not `/v1/...`):

```sh
curl http://127.0.0.1:8000/openai/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{"model":"qwen2-05b-cpu","messages":[{"role":"user","content":"hi"}],"max_tokens":32}'
```

Edit any provider Go code and Tilt rebuilds the binary and live-updates the
running pod without recreating it.

To tear things down:

```sh
make dev-down      # stop Tilt (keeps the cluster)
make dev-destroy   # stop Tilt and delete the cluster
```

## Troubleshooting

### `docker-credential-osxkeychain: executable file not found in $PATH`

Tilt fails while pulling `debian:bookworm-slim` with:

```text
error getting credentials - err: exec: "docker-credential-osxkeychain": executable file not found in $PATH
```

`~/.docker/config.json` points at Docker Desktop's macOS credential helper, but
that binary is not on your shell `PATH` (common when Docker Engine is installed
via Homebrew while Docker Desktop is also present).

**Quick fix for this session:**

```sh
export PATH="/Applications/Docker.app/Contents/Resources/bin:$PATH"
make dev-up
```

`make dev-up` also prepends that directory automatically when the helper exists.

**Permanent fix (pick one):**

- Add the `export PATH=...` line to your shell profile (`~/.zshrc`), or
- Remove `"credsStore": "osxkeychain"` from `~/.docker/config.json` if you only
  pull public images and do not use private registries.

## Using a cluster you already have

`make dev-up` creates a local k3d cluster, which is what we recommend for day-to-day
work. Development itself only needs *a* cluster, though - kind, GKE, or a shared dev
cluster work just as well, and are often faster for multi-node testing. Skip
`make dev-up`, point Tilt at the context, and push images to a registry the cluster
can pull from:

```bash
cp dev/.env.example dev/.env   # set K8S_CONTEXT and DOCKER_REGISTRY_URL
tilt up -f dev/Tiltfile
```

## Configuration

All settings live in `dev/.env` (see `dev/.env.example`). Common options:

| Variable | Default | Description |
| --- | --- | --- |
| `INSTALL_OPENEVEREST` | `true` | Install the released OpenEverest core. |
| `OPENEVEREST_VERSION` | `2.0.0-rc.1` | Pin the core chart version (required while v2 is pre-release). |
| `INSTALL_KUBEAI` | `true` | Install the KubeAI operator. |
| `KUBEAI_VERSION` | _(latest)_ | Pin the KubeAI chart version. |
| `KUBEAI_EXTRA_VALUES` | _(none)_ | Extra KubeAI values file, e.g. `deploy/kubeai/values-gpu.yaml`. |
| `PROVIDER_NAMESPACE` | `default` | Namespace for KubeAI, the provider, and Instances. |
| `K8S_CONTEXT` | _(unset)_ | Restrict Tilt to a specific Kubernetes context. |
| `DOCKER_REGISTRY_URL` | _(unset)_ | Push images here instead of the cluster's local registry. |

> **Note:** While OpenEverest v2 is in pre-release, the Helm repository only
> publishes pre-release tags (e.g. `2.0.0-alpha.2`). Helm's "latest" resolution
> skips pre-releases, so `OPENEVEREST_VERSION` must be set explicitly until
> v2.0.0 is generally available. It defaults to the release `go.mod` requires.
> Keep it an exact version that moves with `go.mod`: a range such as `>=2.0.0-0`
> picks `2.0.0-dev.4`, which SemVer ranks above `2.0.0-alpha.2`.
>
> While `go.mod` requires a commit of core `main` whose contract has changed since
> the last release, the chart's stamp is a development value, such as
> `2.0.0-alpha.2.next`, and no released core serves this provider: the chart
> refuses to install on one, and the provider would stay unready there. Run the
> core from that commit instead, as described in
> [Developing the core and the provider together](#developing-the-core-and-the-provider-together).

> **Namespace constraint:** KubeAI only serves `Model` resources from its own
> namespace, and this provider creates the Model in the same namespace as the
> Instance. Keep KubeAI, the provider, and your Instances in
> `PROVIDER_NAMESPACE` (default `default`).

## GPU profiles

The default KubeAI install is CPU-friendly for local dev. To exercise GPU
resource profiles (only meaningful on a cluster with `nvidia.com/gpu`), point
KubeAI at the GPU values file:

```sh
# dev/.env
KUBEAI_EXTRA_VALUES=deploy/kubeai/values-gpu.yaml
```

k3d on a laptop has no GPU — use this against a real GPU cluster via
`K8S_CONTEXT`. See `docs/gpu-runbook.md`.

## Developing the core and the provider together

When you need to test against a locally built core (not a release), run two
Tilt instances against the same cluster:

1. In the OpenEverest core repo, start the core dev environment (`make dev-up`).
   It manages `everest-system` and the core CRDs. To run the core this provider
   is built against, first check out what `go.mod` requires, as printed by
   `go list -m github.com/openeverest/openeverest/api/v2`: the tag for a release
   (such as `v2.0.0-alpha.2`), or, when `go.mod` pins a commit of core `main`,
   the commit named by the last twelve characters of the pseudo-version.

2. In this repo, start the provider Tilt instance on a different port with the
   core installation disabled:

   ```sh
   INSTALL_OPENEVEREST=false tilt up -f dev/Tiltfile --port 10351
   ```

The two instances manage disjoint Kubernetes objects, so they run side by side
without conflicting. With `INSTALL_OPENEVEREST=false`, the OpenEverest core CRDs
are expected to already exist in the cluster (installed by the core Tilt
instance). Set `INSTALL_KUBEAI=false` too if KubeAI is managed elsewhere.
