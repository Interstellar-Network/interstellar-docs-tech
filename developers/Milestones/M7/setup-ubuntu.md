---
sidebar_label: 'Ubuntu 26.04 Setup'
sidebar_position: 1
---

# Install the Toolchain on Ubuntu 26.04

:::info Tested Environment
A fresh **Ubuntu 26.04 LTS (x86_64)** VM with Docker Engine. Podman works too — set `KIND_EXPERIMENTAL_PROVIDER=podman`.
:::

## What you need

| Requirement | Notes |
| --- | --- |
| **Host** | `linux/amd64` — the stack images are `linux/amd64` only. |
| **Memory** | **8 GB RAM + swap**, or **12+ GB RAM without swap** — the node runs `yosys`/`yosys-abc` circuit synthesis, which is OOM-killed without swap. |
| **Disk** | **20 GB free** (images + kind cluster + Terraform state). |
| **GitHub access** | Read access to the **private** [`containers`](https://github.com/Interstellar-Network/containers/tree/338-339-kubernetes-terraform) repo **and** a PAT with `read:packages` (the GHCR images are private). |
| **API keys** | Real `BITCOIN_TESTNET_API_KEY` and `MOONPAY_SECRET_KEY` — **ask Interstellar**; placeholders fail the `/is_initialized` check. |

:::tip Swap on an 8 GB host
Check with `swapon --show` (empty output means no swap). If you have none, add an 8 GB swapfile:

```bash
sudo fallocate -l 8G /swapfile && sudo chmod 600 /swapfile && sudo mkswap /swapfile && sudo swapon /swapfile
echo '/swapfile none swap sw,nofail 0 0' | sudo tee -a /etc/fstab
```
:::

## 1. Install the dependencies

Copy-paste the blocks in order — each one is self-contained.

**Ubuntu 26.04 archive** (`universe` must be enabled): Docker, kind, git.

```bash
sudo apt-get update && sudo apt-get install -y ca-certificates curl gnupg git docker.io docker-compose-v2 kind
sudo usermod -aG docker "$USER"   # then log out and back in (or prefix docker/kind with sudo)
```

Podman instead of Docker: `sudo apt-get install -y podman` and `export KIND_EXPERIMENTAL_PROVIDER=podman`.

**kubectl** — official Kubernetes apt repo (the binary is not in the Ubuntu archive):

```bash
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.38/deb/Release.key | sudo gpg --dearmor --yes -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
echo "deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.38/deb/ /" | sudo tee /etc/apt/sources.list.d/kubernetes.list >/dev/null
sudo apt-get update && sudo apt-get install -y kubectl
```

**Terraform** — official HashiCorp apt repo (supports `resolute`):

```bash
curl -fsSL https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor --yes -o /etc/apt/keyrings/hashicorp-archive-keyring.gpg
echo "deb [signed-by=/etc/apt/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(. /etc/os-release && echo "$VERSION_CODENAME") main" | sudo tee /etc/apt/sources.list.d/hashicorp.list >/dev/null
sudo apt-get update && sudo apt-get install -y terraform
```

**Helm** — not in the Ubuntu archive and it has no official apt repo, so use snap:

```bash
sudo snap install helm --classic
```

Other distributions / alternatives — follow the upstream install instructions:

- [Docker Engine](https://docs.docker.com/engine/install/)
- [kind](https://kind.sigs.k8s.io/docs/user/quick-start/#installation)
- [kubectl](https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/)
- [Helm](https://helm.sh/docs/intro/install/)
- [Terraform](https://developer.hashicorp.com/terraform/install)
- [OpenTofu](https://opentofu.org/docs/intro/install/) — also has an official apt repo (suite `any`)

## 2. Get the containers repo {#get-the-containers-repo}

```bash
git clone -b 338-339-kubernetes-terraform https://github.com/Interstellar-Network/containers.git
cd containers
```

SSH alternative: `git clone -b 338-339-kubernetes-terraform git@github.com:Interstellar-Network/containers.git`.

:::note Private repo and branch
`Interstellar-Network/containers` is a **private** repository: HTTPS cloning needs a GitHub PAT with `repo` scope (or a fine-grained token with Contents: Read), otherwise use SSH with a registered key. The `338-339-kubernetes-terraform` branch becomes a release tag once the [#338](https://github.com/Interstellar-Network/roadmap/issues/338)/[#339](https://github.com/Interstellar-Network/roadmap/issues/339) PR merges.

All relative paths in the M7 pages (`k8s/charts/...`, `terraform/environments/...`) assume your working directory is this `containers/` clone.
:::

## 3. Verify

```bash
docker --version
kind --version
kubectl version --client
helm version
terraform version
```

## Next steps

- [Shortcut Path for Reviewers](/developers/Milestones/M7/quick-start-evaluator) — the fast path through the M7 deliverables
- [Terraform / OpenTofu Provisioning (M7.3)](/developers/Milestones/M7/components_delivered/terraform) — one-command local-kind deployment
- [Kubernetes Deployment (M7.2)](/developers/Milestones/M7/components_delivered/kubernetes) — kind + Helm chart walkthrough
