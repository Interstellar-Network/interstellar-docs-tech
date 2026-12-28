---
sidebar_label: 'Terraform (M7.3)'
sidebar_position: 2
---

# Terraform / OpenTofu Provisioning (M7.3)

Milestone 7.3 delivers the `terraform/` tree of the `containers` repository: the Kubernetes
namespace, the application/pull Secrets and the `interstellar-stack` Helm release are provisioned
with **Terraform or OpenTofu** instead of hand-run `kubectl`/`helm` commands. This page covers
setup and a shortcut path only — the authoritative walkthrough, variables and module internals
live upstream (see the info box below).

## Overview

| Unit | Purpose |
| --- | --- |
| [module `interstellar-platform`](https://github.com/Interstellar-Network/containers/tree/338-339-kubernetes-terraform/terraform/modules/interstellar-platform) | Cluster-agnostic module: optional namespace, the app Secret and the GHCR pull Secret plus the `helm_release` for the chart |
| [env `local-kind`](https://github.com/Interstellar-Network/containers/tree/338-339-kubernetes-terraform/terraform/environments/local-kind) | Self-contained: creates a kind cluster and deploys the stack into it (dev values + CLI init Job) |
| [env `vm-k3s`](https://github.com/Interstellar-Network/containers/tree/338-339-kubernetes-terraform/terraform/environments/vm-k3s) | Deploys the module onto an **existing** k3s/managed cluster reached through a kubeconfig |

- **Compatibility:** `terraform >= 1.7` or `tofu >= 1.8`. **No lockfile is committed** —
  `terraform init -upgrade` (or `tofu init -upgrade`) after switching binaries.
- **Issue:** roadmap [#339 `[7.3] Terraform`](https://github.com/Interstellar-Network/roadmap/issues/339).

:::info Full reference lives in the containers repo

This page only covers prerequisites and an illustrative shortcut. The complete walkthrough,
variable reference and caveats are in
[`containers/docs/m7-terraform.md`](https://github.com/Interstellar-Network/containers/blob/338-339-kubernetes-terraform/docs/m7-terraform.md).
Variable examples:
[`local-kind/terraform.tfvars.example`](https://github.com/Interstellar-Network/containers/blob/338-339-kubernetes-terraform/terraform/environments/local-kind/terraform.tfvars.example)
and
[`vm-k3s/terraform.tfvars.example`](https://github.com/Interstellar-Network/containers/blob/338-339-kubernetes-terraform/terraform/environments/vm-k3s/terraform.tfvars.example);
validation pipeline:
[`.github/workflows/infra-ci.yml`](https://github.com/Interstellar-Network/containers/blob/338-339-kubernetes-terraform/.github/workflows/infra-ci.yml).

All `containers` links on this page target branch `338-339-kubernetes-terraform` (the PR for
roadmap #338/#339) and will be repointed to the M7 release tag once it is merged.

:::

## Prerequisites

- Toolchain installed: follow [Ubuntu 26.04 Setup](/developers/Milestones/M7/setup-ubuntu) —
  `terraform` (`>= 1.7`) or `tofu` (`>= 1.8`), Docker or rootless Podman for `local-kind`.
- `kubectl` and `helm` are only needed for **manual** verification; the Terraform providers do
  not require them on `PATH`.
- `linux/amd64` host for `local-kind` (all images are `linux/amd64`).
- **8 GB RAM + swap (or 12+ GB without swap)** and **20 GB free disk**: the node runs
  `yosys`/`yosys-abc` during circuit initialisation and OOMs without swap.
- A GitHub PAT with `read:packages` (the GHCR images are private) and **real**
  `BITCOIN_TESTNET_API_KEY` / `MOONPAY_SECRET_KEY` — placeholders leave pods `NotReady` and the
  CLI Job incomplete; the module's preconditions fail loudly on empty credentials.
- The commands below assume your working directory is the `containers/` clone created in
  [Get the containers repo](/developers/Milestones/M7/setup-ubuntu#get-the-containers-repo).

## Quickstart (local-kind)

> **Illustrative entry-point commands.** The authoritative step-by-step is the upstream
> [`Quickstart (local-kind)`](https://github.com/Interstellar-Network/containers/blob/338-339-kubernetes-terraform/docs/m7-terraform.md#quickstart-local-kind)
> section — follow it if anything differs. No `*.tf`, `terraform.tfvars` or module content is
> reproduced here; the tfvars examples are linked below only.

1. **Enter the environment** —
   ```bash
   cd terraform/environments/local-kind
   ```
2. **Create your gitignored tfvars file** — `cp terraform.tfvars.example terraform.tfvars`
   (see [`terraform.tfvars.example`](https://github.com/Interstellar-Network/containers/blob/338-339-kubernetes-terraform/terraform/environments/local-kind/terraform.tfvars.example)),
   then populate `ghcr_username`, `ghcr_token`, `bitcoin_testnet_api_key` and
   `moonpay_secret_key`. It is gitignored — never commit it.
3. **Initialise, plan and apply** —
   ```bash
   terraform init      # or: tofu init
   terraform plan
   terraform apply
   ```
   `local-kind` defaults to `helm_wait = false` (apply returns before pods are Ready); set
   `helm_wait = true` in `terraform.tfvars` to block until the release is ready.
4. **Point `kubectl` at the new cluster** —
   ```bash
   export KUBECONFIG="$(terraform output -raw kubeconfig_path)"
   kubectl get ns interstellar
   kubectl -n interstellar get pods
   ```
5. **Wait for the CLI init Job and read its logs** —
   ```bash
   kubectl -n interstellar wait --for=condition=complete --timeout=15m job/$(terraform output -raw cli_job_name)
   kubectl -n interstellar logs job/$(terraform output -raw cli_job_name)
   ```
6. **Tear down** —
   ```bash
   terraform destroy
   ```
   If an apply was interrupted, remove the leftover cluster first:
   `kind delete cluster --name interstellar`.

Useful outputs: `terraform output -raw kubeconfig_path`, `terraform output -raw cluster_name` and
`terraform output verify_commands`. Full details (including the interactive pinpad demo pod) are
in the upstream
[`Quickstart (local-kind)`](https://github.com/Interstellar-Network/containers/blob/338-339-kubernetes-terraform/docs/m7-terraform.md#quickstart-local-kind)
section.

## Deploying to an Existing Cluster (vm-k3s)

Authoritative walkthrough:
[`Deploying to an Existing Cluster (vm-k3s)`](https://github.com/Interstellar-Network/containers/blob/338-339-kubernetes-terraform/docs/m7-terraform.md#deploying-to-an-existing-cluster-vm-k3s).

1. `cd terraform/environments/vm-k3s` and copy
   [`terraform.tfvars.example`](https://github.com/Interstellar-Network/containers/blob/338-339-kubernetes-terraform/terraform/environments/vm-k3s/terraform.tfvars.example)
   to `terraform.tfvars`.
2. Set `kubeconfig_path` to the target cluster kubeconfig (a k3s node's
   `/etc/rancher/k3s/k3s.yaml`, or an EKS/GKE/AKS/Hetzner kubeconfig) and optionally
   `kube_context`; point `existing_secret_name` / `ghcr_pull_secret_name` at pre-existing
   Secrets (or enable the create flags with real credentials).
3. `terraform init` (or `tofu init`), then `terraform plan` and `terraform apply`.
4. Verify with the exported outputs: `terraform output verify_commands`.

Production defaults apply here: `use_dev_values = false`, `deploy_cli_job = false`,
`helm_wait = true`. For HW SGX deployments, install and enable an SGX device plugin on the
cluster.

:::warning Secrets land in Terraform state

`kubernetes_secret_v1.data` is stored in **plaintext** in `terraform.tfstate` and plan files:
`sensitive = true` only redacts CLI output. For production use `create_ghcr_secret = false` and
`create_app_secret = false` together with `existing_secret_name` /
`ghcr_pull_secret_name` pointing at externally managed Secrets (External Secrets Operator,
Vault, sealed-secrets) — or at minimum an encrypted remote state backend plus `0600` local state.
Secret values written with `echo` pick up a trailing newline that is encoded verbatim into the
key; create the files with `printf '%s'`.

:::

## Troubleshooting

One line per known failure mode; the upstream
[`Troubleshooting`](https://github.com/Interstellar-Network/containers/blob/338-339-kubernetes-terraform/docs/m7-terraform.md#troubleshooting)
section is the authoritative, detailed version.

- **`terraform init -upgrade` when switching between Terraform and OpenTofu** — no lockfile is
  committed, so re-resolve providers with `init -upgrade` after changing binaries.
- **Podman rootless cgroup v2 delegation** — kind on rootless Podman needs `systemd` cgroup
  manager, cgroup v2 and `Delegate=yes` for your user slice.
- **Interrupted kind apply cleanup** — a failed `apply` can leave the cluster behind; run
  `kind delete cluster --name interstellar` before re-running.
- **Provider auth / kind cert smoke check** — verify credentials with `kubectl --kubeconfig
  "$(terraform output -raw kubeconfig_path)" get ns interstellar`; if provider configuration
  fails at apply time, use the two-step fallback `terraform apply -target=kind_cluster.this`
  then `terraform apply`.
- **`existingSecret` vs created Secret naming** — Terraform always passes the derived app
  Secret name as `secrets.existingSecret`; a custom `existing_secret_name` must already exist
  with the `BITCOIN_TESTNET_API_KEY` and `MOONPAY_SECRET_KEY` keys.
- **Preconditions failing on empty credentials** — a `create_*_secret = true` flag with empty
  credentials fails plan/apply by design; fill `terraform.tfvars` or point at an existing Secret.
- **Secret values with a trailing newline** — `echo` adds a newline that corrupts the API key;
  create the files with `printf '%s'`.
- **Snap Docker `/tmp` isolation** — kind nodes cannot see outside the snap-confined `/tmp`;
  run `mkdir -p "$HOME/tmp" && export TMPDIR="$HOME/tmp"` before `terraform apply`.
- **Docker 29 + `kind load docker-image` `--all-platforms` OCI digest error** — import the image
  into the kind node directly with `docker save "$img" | docker exec -i <kind-node> ctr
  --namespace=k8s.io images import --digests -`.
