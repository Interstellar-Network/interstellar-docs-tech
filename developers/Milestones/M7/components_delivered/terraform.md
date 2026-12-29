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

- Toolchain installed: follow [Ubuntu 26.04 Setup](../setup-ubuntu.md) — `docker.io` + `kind`
  from apt, `kubectl`/`helm`/`opentofu` via snap; `terraform` (`>= 1.7`) works as an
  alternative to `tofu` (`>= 1.8`). Docker or rootless Podman is required for `local-kind`.
- `kubectl` and `helm` are only needed for **manual** verification; the Terraform providers do
  not require them on `PATH`.
- `linux/amd64` host for `local-kind` (all images are `linux/amd64`).
- **8 GB RAM + swap (or 12+ GB without swap)** and **20 GB free disk**: the node runs
  `yosys`/`yosys-abc` during circuit initialisation and OOMs without swap.
- A GitHub PAT with `read:packages` (the GHCR images are private) and **real**
  `BITCOIN_TESTNET_API_KEY` / `MOONPAY_SECRET_KEY` — placeholders leave pods `NotReady` and the
  CLI Job incomplete; the module's preconditions fail loudly on empty credentials.
- The commands below assume your working directory is the `containers/` clone created in
  [Get the containers repo](../setup-ubuntu.md#get-the-containers-repo).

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
3. **Initialise, plan and apply** — `terraform` and `tofu` are interchangeable throughout (the
   [setup page](../setup-ubuntu.md) now defaults to OpenTofu):
   ```bash
   terraform init      # or: tofu init
   terraform plan      # or: tofu plan
   terraform apply     # or: tofu apply
   ```
   `local-kind` defaults to `helm_wait = false` (apply returns before pods are Ready); set
   `helm_wait = true` in `terraform.tfvars` to block until the release is ready.
4. **Point `kubectl` at the new cluster** —
   ```bash
   export KUBECONFIG="$(terraform output -raw kubeconfig_path)"   # or: tofu output -raw kubeconfig_path
   kubectl get ns interstellar
   kubectl -n interstellar get pods
   ```
5. **Wait for the CLI init Job and read its logs** —
   ```bash
   # with OpenTofu, replace every `terraform output` below by `tofu output`
   kubectl -n interstellar wait --for=condition=complete --timeout=15m job/$(terraform output -raw cli_job_name)
   kubectl -n interstellar logs job/$(terraform output -raw cli_job_name)
   ```
6. **Tear down** —
   ```bash
   terraform destroy   # or: tofu destroy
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
3. `terraform init` (or `tofu init`), then `terraform plan` and `terraform apply` (the same
   commands work with `tofu`).
4. Verify with the exported outputs: `terraform output verify_commands` (or: `tofu output verify_commands`).

Production defaults apply here: `use_dev_values = false`, `deploy_cli_job = false`,
`helm_wait = true`. For HW SGX deployments, install and enable an SGX device plugin on the
cluster.

:::warning Secrets land in Terraform state

`kubernetes_secret_v1.data` is stored in **plaintext** in `terraform.tfstate` and plan files:
`sensitive = true` only redacts CLI output. For production use `create_ghcr_secret = false` and
`create_app_secret = false` together with `existing_secret_name` /
`ghcr_pull_secret_name` pointing at externally managed Secrets (External Secrets Operator,
Vault, sealed-secrets) — or at minimum an encrypted remote state backend plus `0600` local state.
A trailing newline picked up by `echo` is encoded verbatim into the key — see the
`Secret values with a trailing newline` bullet under [Troubleshooting](#troubleshooting).

:::

## Troubleshooting

Top reviewer blockers only — the upstream
[`Troubleshooting`](https://github.com/Interstellar-Network/containers/blob/338-339-kubernetes-terraform/docs/m7-terraform.md#troubleshooting)
section is the authoritative, complete list.

- **`init -upgrade` when switching between Terraform and OpenTofu** — no lockfile is committed,
  so re-resolve providers with `terraform init -upgrade` (or `tofu init -upgrade`) after
  changing binaries.
- **Interrupted kind cleanup / `local-kind` two-step fallback** — a failed `apply` can leave
  the cluster behind; run `kind delete cluster --name interstellar` before re-running. If
  provider configuration fails at apply time, use the two-step fallback
  `terraform apply -target=kind_cluster.this` then `terraform apply`.
- **Preconditions failing on empty credentials** — a `create_*_secret = true` flag with empty
  credentials fails plan/apply by design; fill `terraform.tfvars` or point at an existing
  Secret.
- **Secret values with a trailing newline** — a newline written by `echo` corrupts the key when
  the value is read from a file or from a shell substitution. This happens in two places:
  `-var="bitcoin_testnet_api_key=$(cat key.txt)"` on the CLI (`$(...)` keeps the trailing
  newline), or `file(...)` inside `.tf` code. Create the secret files with
  `printf '%s' ... > key.txt` instead of `echo`. `trimspace(file("..."))` is a valid fix
  **only inside `.tf` code** — `.tfvars` files accept literal values only, so neither `file()`
  nor `trimspace()` is allowed there.
