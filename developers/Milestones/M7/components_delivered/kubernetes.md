---
sidebar_label: 'Kubernetes (M7.2)'
sidebar_position: 1
---

# Kubernetes Deployment (M7.2)

Milestone 7.2 delivers a Helm chart that deploys the Interstellar demo stack on Kubernetes:
the same four containers as `docker-compose.yml` (Kubo IPFS, Integritee node, Integritee
worker service, one-shot Integritee CLI demo Job) plus the application Secret — into any
Kubernetes cluster.

## Overview

The chart lives in the `containers` repo and renders, for the default release name
`interstellar`, the resources `Deployment`/`Service`/`PVC` (plus the IPFS init
`ConfigMap`) for `interstellar-ipfs`, `interstellar-node` and `interstellar-service`,
the `Job/interstellar-cli` one-shot CLI run, and (optionally) the Opaque Secret
`interstellar-app-secret`. Compose hostnames use underscores, which are not valid DNS
labels, so component names are normalized (`_` → `-`) and every in-cluster URL is built
from the same `<fullname>-<component>` helpers. The chart defaults are production-safe
whereas `values-dev.yaml` layers compose/dev parity — the exact mapping table and every
default live upstream, not here.

- Roadmap issue: [roadmap#338 — `[7.2] Kubernetes`](https://github.com/Interstellar-Network/roadmap/issues/338)
- Chart directory: [`k8s/charts/interstellar-stack`](https://github.com/Interstellar-Network/containers/tree/338-339-kubernetes-terraform/k8s/charts/interstellar-stack)
- Compose → Kubernetes mapping and architecture notes: [`docs/m7-kubernetes.md` — Overview & Architecture Mapping](https://github.com/Interstellar-Network/containers/blob/338-339-kubernetes-terraform/docs/m7-kubernetes.md#overview--architecture-mapping)

:::info Full reference lives in the containers repo
This page covers only the setup + shortcut path. The complete walkthrough, resource
mapping table, probe/securityContext rationale and production notes are in
[`containers/docs/m7-kubernetes.md`](https://github.com/Interstellar-Network/containers/blob/338-339-kubernetes-terraform/docs/m7-kubernetes.md)
— the chart itself is the source of truth:
- Chart sources: [`k8s/charts/interstellar-stack`](https://github.com/Interstellar-Network/containers/tree/338-339-kubernetes-terraform/k8s/charts/interstellar-stack) ([`Chart.yaml`](https://github.com/Interstellar-Network/containers/blob/338-339-kubernetes-terraform/k8s/charts/interstellar-stack/Chart.yaml))
- Values: production-safe [`values.yaml`](https://github.com/Interstellar-Network/containers/blob/338-339-kubernetes-terraform/k8s/charts/interstellar-stack/values.yaml) and compose/dev-parity [`values-dev.yaml`](https://github.com/Interstellar-Network/containers/blob/338-339-kubernetes-terraform/k8s/charts/interstellar-stack/values-dev.yaml)
- Post-install hints: [`templates/NOTES.txt`](https://github.com/Interstellar-Network/containers/blob/338-339-kubernetes-terraform/k8s/charts/interstellar-stack/templates/NOTES.txt)
- Chart validation CI: [`.github/workflows/infra-ci.yml`](https://github.com/Interstellar-Network/containers/blob/338-339-kubernetes-terraform/.github/workflows/infra-ci.yml)

All `containers` links on this page target branch
`338-339-kubernetes-terraform` (the PR for roadmap
[#338](https://github.com/Interstellar-Network/roadmap/issues/338) /
[#339](https://github.com/Interstellar-Network/roadmap/issues/339)) and will be repointed
to the M7 release tag once that PR is merged.
:::

## Prerequisites

Install the toolchain first — see [Ubuntu 26.04 Setup](../setup-ubuntu.md) (Ubuntu-archive
apt `docker.io` + `kind`; snap `kubectl`, `helm` and `opentofu`; Terraform is an optional
alternative).
The relevant requirements from upstream
[`Prerequisites`](https://github.com/Interstellar-Network/containers/blob/338-339-kubernetes-terraform/docs/m7-kubernetes.md#prerequisites):

- A `linux/amd64` host (all images are `linux/amd64`).
- At least **8 GB RAM + swap (or 12+ GB RAM without swap)** and **20 GB free disk**.
- Docker, or rootless Podman with kind (`export KIND_EXPERIMENTAL_PROVIDER=podman`).
- `kind`, `kubectl` and `helm` on `PATH`.
- A GitHub PAT with **`read:packages`** scope — the GHCR images are private and need an
  `imagePullSecret`.
- **Real** `BITCOIN_TESTNET_API_KEY` and `MOONPAY_SECRET_KEY` (ask Interstellar for testnet
  keys; placeholders never become ready).
- Commands below assume your working directory is your `containers/` clone (see
  [Get the containers repo](../setup-ubuntu.md#get-the-containers-repo)).

## Quickstart

The entry-point commands below are an illustrative shortcut — they use release name
`interstellar`, namespace `interstellar` and `values-dev.yaml`. The
[upstream `Quickstart` section](https://github.com/Interstellar-Network/containers/blob/338-339-kubernetes-terraform/docs/m7-kubernetes.md#quickstart)
is authoritative: if a command differs, follow upstream. Secrets, values and manifests are
never inlined here — only the values links above.

1. **Create a kind cluster** — one cluster per stack:

   ```bash
   kind create cluster --name interstellar
   ```

2. **Create the namespace:**

   ```bash
   kubectl create namespace interstellar
   ```

3. **Create the GHCR image pull Secret** without putting the PAT in shell history:

   ```bash
   read -rs -p "GitHub read:packages PAT: " GHCR_PAT; echo
   kubectl -n interstellar create secret docker-registry ghcr-pull \
     --docker-server=ghcr.io \
     --docker-username=<gh-user> \
     --docker-password="$GHCR_PAT" \
     --dry-run=client -o yaml | kubectl apply -f -
   unset GHCR_PAT
   ```

   `read -s` keeps the PAT out of shell history, and `--dry-run=client -o yaml | kubectl apply -f -`
   avoids writing the rendered Secret to disk. Never put a literal PAT on the command line
   (it would land in shell history/`ps`). Upstream reference:
   [upstream Quickstart](https://github.com/Interstellar-Network/containers/blob/338-339-kubernetes-terraform/docs/m7-kubernetes.md#quickstart).

4. **Create the application Secret** out of band (prefer this or an external secret manager
   over `helm --set`):

   ```bash
   read -rs -p "BITCOIN_TESTNET_API_KEY: " BTC_KEY; echo
   read -rs -p "MOONPAY_SECRET_KEY: " MP_KEY; echo
   kubectl -n interstellar create secret generic interstellar-app-secret \
     --from-literal=BITCOIN_TESTNET_API_KEY="$BTC_KEY" \
     --from-literal=MOONPAY_SECRET_KEY="$MP_KEY"
   unset BTC_KEY MP_KEY
   ```

   See the secret-handling warning below; upstream detail:
   [upstream Quickstart](https://github.com/Interstellar-Network/containers/blob/338-339-kubernetes-terraform/docs/m7-kubernetes.md#quickstart).

5. **Install the chart** with dev values and the pre-created Secret:

   ```bash
   helm upgrade --install interstellar k8s/charts/interstellar-stack \
     -n interstellar \
     -f k8s/charts/interstellar-stack/values-dev.yaml \
     --set 'global.imagePullSecrets[0].name=ghcr-pull' \
     --set secrets.existingSecret=interstellar-app-secret
   ```

6. **Verify the stack and the CLI init Job:**

   ```bash
   kubectl -n interstellar get pods
   kubectl -n interstellar wait --for=condition=complete --timeout=15m job/interstellar-cli
   kubectl -n interstellar logs job/interstellar-cli
   ```

   The Job runs `/usr/local/worker-cli/init_circuits.sh` non-interactively (checks
   `OCW_CIRCUITS_STORAGE`, inserts the `circ` key, submits the circuits package and polls
   until the storage is populated, then exits 0). Inserting `circ` requires the node to allow
   unsafe RPC (`--rpc-methods unsafe` from `values-dev.yaml`; production `values.yaml`
   defaults to `--rpc-methods safe`). The Job is immutable and does not rerun on upgrade;
   delete it (`kubectl -n interstellar delete job interstellar-cli --ignore-not-found`)
   before any re-run. The full interactive pinpad demo and its one-off pod invocation are in
   the [upstream Quickstart](https://github.com/Interstellar-Network/containers/blob/338-339-kubernetes-terraform/docs/m7-kubernetes.md#quickstart).

7. **Clean up:**

   ```bash
   helm uninstall interstellar -n interstellar && kind delete cluster --name interstellar
   ```

:::warning Secret handling
- Never commit real keys. Helm stores **all** user-supplied values verbatim in the
  `sh.helm.release.v1.*` release Secret — including `--set-file` content and untracked `-f`
  files (`--set-file` only avoids shell history/`ps`). Only creating the Secret out of band
  (`kubectl` or an external secret manager) and referencing it via `secrets.existingSecret`
  keeps key values out of the release Secret.
- If you let the chart create the Secret (`secrets.create=true`), create the key files with
  `printf '%s'` — `--set-file` reads the file verbatim, so a trailing newline from `echo` is
  embedded in the API key and breaks `/is_initialized`.
- With a missing/invalid GHCR PAT or missing/invalid API keys, pods stay `NotReady` and the
  CLI Job stays pending or incomplete. That is expected — supply real credentials.
- Before any rerun or `helm upgrade`, delete the Job:
  `kubectl -n interstellar delete job interstellar-cli --ignore-not-found`.
:::

## Production notes

The `values.yaml` defaults are production-safe, but the chart is not a production platform
by itself:

- **SGX / dev flags** — production HW deployments need an SGX device plugin and SGX device
  mounts in the cluster (not included in the chart); the dev flags (`--skip-ra --dev`,
  `--rpc-methods unsafe`) exist only in `values-dev.yaml`.
- **Storage** — set a persistent `StorageClass` and size for your cluster instead of relying
  on the cluster default; enable `node.volumePermissions` only where the PV is root-owned and
  ignores fsGroup (e.g. kind `local-path`).
- **Secrets** — manage them outside Helm and outside Terraform state (Vault, External
  Secrets Operator, sealed-secrets) via `secrets.existingSecret`; when Terraform creates the
  Secrets, their plaintext lands in `terraform.tfstate`.
- **Image tags** — the GHCR demo images are published as `:dev`; pin a semver tag or an
  immutable digest for production, and enable the CLI Job only when you actually need a
  one-shot `init_circuits.sh` run.

The complete production checklist is upstream:
[`Production / Non-dev Notes`](https://github.com/Interstellar-Network/containers/blob/338-339-kubernetes-terraform/docs/m7-kubernetes.md#production--non-dev-notes).

## Troubleshooting

The four reviewer-blocking failures; the full list (Kubo POST probes, portless `ws://`
URLs, `--set-file` newline corruption, `CreateContainerConfigError`, Docker 29 image import,
and more) is in the
[upstream `Troubleshooting` section](https://github.com/Interstellar-Network/containers/blob/338-339-kubernetes-terraform/docs/m7-kubernetes.md#troubleshooting).

- **`ImagePullBackOff` / `ErrImagePull`** — the `ghcr.io` images are private; create the
  `ghcr-pull` docker-registry Secret with a `read:packages` PAT (Quickstart step 3) and pass
  `global.imagePullSecrets[0].name=ghcr-pull`.
- **`integritee-node` `CrashLoopBackOff` or pods stuck `NotReady` / CLI Job waiting** — on kind
  `local-path` the PV is root:root and ignores fsGroup, so set
  `node.volumePermissions.enabled=true`; and `http://interstellar-service:4545/is_initialized`
  (polled by the CLI Job's `wait-for-service` initContainer) returns 200 only with live
  `BITCOIN_TESTNET_API_KEY` / `MOONPAY_SECRET_KEY`.
- **Job immutable / does not rerun** — a `batch/v1` Job spec cannot be updated in place;
  `kubectl -n interstellar delete job interstellar-cli --ignore-not-found` before re-running
  or upgrading.
- **Snap Docker `/tmp` isolation** — only if snap Docker was used despite the setup warning:
  kind nodes cannot see files outside the snap-confined `/tmp`, so run
  `mkdir -p "$HOME/tmp" && export TMPDIR="$HOME/tmp"` before creating the cluster.

**Full troubleshooting, with exact commands and explanations:**
[`docs/m7-kubernetes.md` — Troubleshooting](https://github.com/Interstellar-Network/containers/blob/338-339-kubernetes-terraform/docs/m7-kubernetes.md#troubleshooting).
