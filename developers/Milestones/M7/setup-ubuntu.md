---
sidebar_label: 'Ubuntu 26.04 Setup'
sidebar_position: 1
---

# Install the Toolchain on Ubuntu 26.04

:::info Tested Environment
A fresh **Ubuntu 26.04 LTS (x86_64)** VM with Docker Engine from the Ubuntu archive. Podman works too — set `KIND_EXPERIMENTAL_PROVIDER=podman`.
:::

## What you need

| Requirement | Notes |
| --- | --- |
| **Host** | `linux/amd64` — the stack images are `linux/amd64` only. |
| **Memory** | **8 GB RAM + swap**, or **12+ GB RAM without swap**. Check with `swapon --show`; if empty, add one: `sudo fallocate -l 8G /swapfile && sudo chmod 600 /swapfile && sudo mkswap /swapfile && sudo swapon /swapfile` and persist it with `echo '/swapfile none swap sw,nofail 0 0' | sudo tee -a /etc/fstab`. The node runs `yosys`/`yosys-abc` synthesis, which is OOM-killed without swap. |
| **Disk** | **20 GB free** (images + kind cluster + OpenTofu/Terraform state). |
| **GitHub access** | Read access to the **private** [`containers`](https://github.com/Interstellar-Network/containers/tree/338-339-kubernetes-terraform) repo and to the [`roadmap`](https://github.com/Interstellar-Network/roadmap) issues, **plus** a PAT with `read:packages` (the GHCR images are private). |
| **API keys** | Live `BITCOIN_TESTNET_API_KEY` and `MOONPAY_SECRET_KEY` — **ask Interstellar**; placeholders fail the `/is_initialized` check. |

## 1. Install the dependencies

One copy-paste block for a standard Ubuntu 26.04 VM:

```bash
sudo apt-get update && sudo apt-get install -y ca-certificates curl git docker.io kind
sudo snap install kubectl --classic --channel=1.34/stable
sudo snap install helm --classic
sudo snap install opentofu --classic
sudo usermod -aG docker "$USER" && newgrp docker
```

- **`newgrp docker`** opens a subshell that already has the new group — no logout needed. Alternatively log out and back in, or use Podman: `sudo apt-get install -y podman` + `export KIND_EXPERIMENTAL_PROVIDER=podman`.
- **snapd** is preinstalled on standard Ubuntu 26.04 VMs. On a minimal image, install `snapd` first or use the upstream install links below.
- **`docker-compose-v2` is not needed for M7** — the compose files are only used in M1–M6.
- **Do not use snap for Docker or kind.** Snap Docker's confinement isolates `/tmp` and breaks kind; the kind snap is unofficial. Use the Ubuntu archive packages (`docker.io`, `kind` 0.30.0, which ships default node image v1.34.0 — matching the kubectl `1.34/stable` channel and its skew policy).
- **Helm** does have an official Buildkite-hosted Debian/Ubuntu apt repo; snap is simply cleaner and newer. The Helm snap is maintained by snapcrafters and ships Helm 4 (note this if you depend on Helm 3 behaviour).
- **OpenTofu**: the `opentofu` snap is from the official Verified publisher `opentofu-core-team`; the containers repo and CI support `tofu >= 1.8` identically to `terraform >= 1.7`.

**Optional — Terraform instead of OpenTofu.** Skip the `opentofu` snap and use the official HashiCorp apt repo ([install docs](https://developer.hashicorp.com/terraform/install)):

```bash
sudo apt-get update && sudo apt-get install -y gnupg ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor --yes -o /etc/apt/keyrings/hashicorp-archive-keyring.gpg
echo "deb [signed-by=/etc/apt/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(. /etc/os-release && echo "$VERSION_CODENAME") main" | sudo tee /etc/apt/sources.list.d/hashicorp.list >/dev/null
sudo apt-get update && sudo apt-get install -y terraform
```

`gnupg` is required for `gpg --dearmor` above; it is not part of the main OpenTofu block.

There is also an unofficial community `terraform` snap (snapcrafters) — prefer the HashiCorp repo above.

Other distributions / install methods — follow the upstream instructions:

- [Docker Engine](https://docs.docker.com/engine/install/)
- [kind](https://kind.sigs.k8s.io/docs/user/quick-start/#installation)
- [kubectl](https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/)
- [Helm](https://helm.sh/docs/intro/install/)
- [OpenTofu](https://opentofu.org/docs/intro/install/)
- [Terraform](https://developer.hashicorp.com/terraform/install)

## 2. Get the containers repo {#get-the-containers-repo}

```bash
git clone -b 338-339-kubernetes-terraform https://github.com/Interstellar-Network/containers.git
cd containers
```

SSH alternative: `git clone -b 338-339-kubernetes-terraform git@github.com:Interstellar-Network/containers.git`.

:::note Private repo and branch
[`Interstellar-Network/containers`](https://github.com/Interstellar-Network/containers/tree/338-339-kubernetes-terraform) is **private**: HTTPS cloning needs a GitHub PAT with `repo` scope (or fine-grained Contents: Read), otherwise use SSH with a registered key. The `338-339-kubernetes-terraform` branch becomes a release tag once the [#338](https://github.com/Interstellar-Network/roadmap/issues/338)/[#339](https://github.com/Interstellar-Network/roadmap/issues/339) PR merges.

All relative paths in the M7 pages (`k8s/charts/...`, `terraform/environments/...`) assume your working directory is this `containers/` clone.
:::

## 3. Verify

```bash
docker --version
kind --version
kubectl version --client
helm version
tofu --version
```

If you installed Terraform instead, run `terraform version` in place of `tofu --version`.

## Next steps

- [Shortcut Path for Reviewers](./quick-start-evaluator.md) — the fast path through the M7 deliverables
- [Terraform / OpenTofu Provisioning (M7.3)](./components_delivered/terraform.md) — one-command local-kind deployment
- [Kubernetes Deployment (M7.2)](./components_delivered/kubernetes.md) — kind + Helm chart walkthrough
