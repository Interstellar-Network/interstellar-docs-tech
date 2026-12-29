---
sidebar_label: '🧭 Shortcut for Reviewers'
sidebar_position: 0
---


# Shortcut Path for Reviewers

If you're reviewing Milestone 7 and prefer to start **immediately** — without first exploring the full documentation — this shortcut provides direct access to the milestone's deployment deliverables: the **toolchain setup** and the **Kubernetes / Terraform deployment paths**.

:::info Work-in-progress links

All `containers` links on this page point to the branch [`338-339-kubernetes-terraform`](https://github.com/Interstellar-Network/containers/tree/338-339-kubernetes-terraform), the working branch for the pull request covering roadmap issues [#338](https://github.com/Interstellar-Network/roadmap/issues/338) (M7.2 Kubernetes) and [#339](https://github.com/Interstellar-Network/roadmap/issues/339) (M7.3 Terraform). Existing links must be repointed to the M7 release tag **before** deleting that branch on PR merge (or the branch must be kept until every link is repointed).

Note that the [`roadmap`](https://github.com/Interstellar-Network/roadmap) repository is **also private** (like `containers`), so reviewers need GitHub access to both org repositories for the #338, #339 and #92 links to resolve.

:::

### 👉 [Install the Toolchain on Ubuntu 26.04](./setup-ubuntu.md)

This is the **new** content of the M7 delivery and the recommended entry point:

- installs the required dependencies on **Ubuntu 26.04** via APT + the official apt repos (Docker or Podman, kind, kubectl, Helm, Terraform) as ordered copy-paste blocks, and links the upstream install instructions for other distributions
- clones the [`containers` repo](https://github.com/Interstellar-Network/containers/tree/338-339-kubernetes-terraform) on the working branch (private repo — authentication required)
- ends with a short toolchain verification block and next steps

### 👉 [Deploy the Stack with Terraform/OpenTofu (local-kind)](./components_delivered/terraform.md)

The one-command path: Terraform/OpenTofu provisions the kind cluster **and** installs the Helm chart in a single `terraform apply`.

### 👉 [Or walk through it with kind + Helm + kubectl](./components_delivered/kubernetes.md)

The step-by-step path: create the cluster, apply the pull/app secrets and install the chart with Helm directly.

The milestone's **new** deliverables:

- the **Helm chart** `interstellar-stack` — documented in [Kubernetes Deployment (M7.2)](./components_delivered/kubernetes.md), with the full reference walkthrough in [`containers/docs/m7-kubernetes.md`](https://github.com/Interstellar-Network/containers/blob/338-339-kubernetes-terraform/docs/m7-kubernetes.md#quickstart) (authoritative source);
- the **Terraform / OpenTofu provisioning** — documented in [Terraform / OpenTofu Provisioning (M7.3)](./components_delivered/terraform.md), with the full reference walkthrough in [`containers/docs/m7-terraform.md`](https://github.com/Interstellar-Network/containers/blob/338-339-kubernetes-terraform/docs/m7-terraform.md#quickstart-local-kind) (authoritative source);
- the **Ubuntu 26.04 toolchain setup** — see [Install the Toolchain on Ubuntu 26.04](./setup-ubuntu.md).

## Milestone 7 scope

Milestone 7 delivers the **deployment** layer of the Interstellar stack for orchestrated environments: **M7.2 Kubernetes** ([roadmap #338](https://github.com/Interstellar-Network/roadmap/issues/338)) packages the compose stack as a Helm chart, and **M7.3 Terraform** ([roadmap #339](https://github.com/Interstellar-Network/roadmap/issues/339)) provisions that chart with Terraform/OpenTofu. The continuous-delivery work spanning the milestone is tracked in the umbrella issue [#92 M7 Continuous Delivery](https://github.com/Interstellar-Network/roadmap/issues/92).

The **compose stack path from M1–M6 still works locally**, but it was modified by the M7 containers PR: [`docker-compose.yml`](https://github.com/Interstellar-Network/containers/blob/338-339-kubernetes-terraform/docker-compose.yml) now runs `init_circuits.sh` as a non-interactive entrypoint for `integritee_cli` instead of the interactive `demo_interstellar.sh`, and `stdin_open`/`tty` were removed from that service. `demo_interstellar.sh` can still be run manually by overriding the service entrypoint. The [`docker-ipfs-init.sh`](https://github.com/Interstellar-Network/containers/blob/338-339-kubernetes-terraform/docker-ipfs-init.sh) init script is unchanged — see the [Milestone 6 shortcut](../M6/quick-start-evaluator.md) for the previously validated flows.

:::info Milestone 7 Scope Clarification

During **Milestone 7**, the primary objective is to deliver **deployment tooling**: the Kubernetes Helm chart and the Terraform/OpenTofu provisioning, plus the toolchain setup documentation for Ubuntu 26.04. There are **no wallet-app, SDK or pallet feature changes** in this milestone — the integration flows validated in M1–M6 remain exactly as delivered.

Production readiness is **not claimed**: the upstream documentation is usage-focused and carries explicit non-dev/production caveats.

:::

## Delivered in M7

| Deliverable | Roadmap issue | `containers` path | Full reference |
| --- | --- | --- | --- |
| M7.2 Kubernetes — Helm chart `interstellar-stack` | [#338](https://github.com/Interstellar-Network/roadmap/issues/338) | [chart directory](https://github.com/Interstellar-Network/containers/tree/338-339-kubernetes-terraform/k8s/charts/interstellar-stack) | [`docs/m7-kubernetes.md`](https://github.com/Interstellar-Network/containers/blob/338-339-kubernetes-terraform/docs/m7-kubernetes.md) |
| M7.3 Terraform — module + `local-kind` / `vm-k3s` environments | [#339](https://github.com/Interstellar-Network/roadmap/issues/339) | [`terraform/modules/interstellar-platform`](https://github.com/Interstellar-Network/containers/tree/338-339-kubernetes-terraform/terraform/modules/interstellar-platform), [`terraform/environments/local-kind`](https://github.com/Interstellar-Network/containers/tree/338-339-kubernetes-terraform/terraform/environments/local-kind), [`terraform/environments/vm-k3s`](https://github.com/Interstellar-Network/containers/tree/338-339-kubernetes-terraform/terraform/environments/vm-k3s) | [`docs/m7-terraform.md`](https://github.com/Interstellar-Network/containers/blob/338-339-kubernetes-terraform/docs/m7-terraform.md) |
| Toolchain setup on Ubuntu 26.04 | — | [Ubuntu 26.04 Setup](./setup-ubuntu.md) | this repo |

## Notes

- All commands are run from your local `containers/` clone — relative paths such as `k8s/charts/...` and `terraform/environments/...` assume that working directory
- Requirements: `linux/amd64`, **8 GB RAM + swap** (or 12+ GB without swap) and **20 GB free disk**, Docker (or rootless Podman), a GitHub PAT with `read:packages`, and **real** `BITCOIN_TESTNET_API_KEY` + `MOONPAY_SECRET_KEY` values
- Manifests, values, templates and `terraform.tfvars` are **never copied into this docs repo** — they live behind the links above, so the upstream `containers` files stay the single source of truth
- The chart is validated in CI by [`.github/workflows/infra-ci.yml`](https://github.com/Interstellar-Network/containers/blob/338-339-kubernetes-terraform/.github/workflows/infra-ci.yml)

:::note

You can return at any time to the full documentation, which offers detailed walkthroughs of the delivered features, runtime components, trusted execution flows, and cryptographic guarantees implemented in Milestone 7.

:::
