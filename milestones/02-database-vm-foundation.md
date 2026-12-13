# Milestone 02 — Database VM Foundation

**Status:** In progress. Terraform validated against a copy of the active Aorus state: three additions and no changes or deletions. The Ansible baseline passed syntax and host-selection checks. Apply, guest checks, and restart verification are still pending.

## Goal

Add `oblk-prod-mariadb`, the fourth and final planned VM on Aorus, and verify that it can be managed independently of Kubernetes. MariaDB installation, database access rules, and backups are part of Milestone 06.

| VM                         | Address             |         vCPU |              RAM |      Virtual disk |
| -------------------------- | ------------------- | -----------: | ---------------: | ----------------: |
| `oblk-k8s-control-plane` | `192.168.100.206` |            2 |            4 GiB |            40 GiB |
| `oblk-k8s-worker-node-1` | `192.168.100.207` |            4 |           10 GiB |           100 GiB |
| `oblk-k8s-worker-node-2` | `192.168.100.208` |            4 |            8 GiB |           100 GiB |
| `oblk-prod-mariadb`      | `192.168.100.201` |            2 |            2 GiB |            40 GiB |
| **Total**            |                     | **12** | **24 GiB** | **280 GiB** |

Aorus has about 31.29 GiB usable RAM, leaving about 3.29 GiB above the planned 4 GiB host reserve. The VM disks share the host's HDD, which had about 841 GiB available at discovery. The three Kubernetes VMs had the expected memory, CPU mode, and autostart settings; all nodes were `Ready` and Calico and CoreDNS passed rollout checks.

## Files and responsibilities

| File                                                                                                                                       | What it controls                                                                                                                            |
| ------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------- |
| [Aorus Terraform root](https://github.com/cojuny/oblk-infra/blob/main/terraform/homelab/aorus/main.tf) | Adds a separate `module.mariadb` call, reuses OBLK's base volume, and keeps the existing Kubernetes resource addresses. |
| [libvirt VM module](https://github.com/cojuny/oblk-infra/blob/main/terraform/modules/libvirt-vm/main.tf) | Creates the VM, disk, and cloud-init ISO. The database guest uses `br0`, `host-passthrough`, autostart, and a QEMU guest-agent channel. |
| [Ansible inventory](https://github.com/cojuny/oblk-infra/blob/main/ansible/inventory/homelab/hosts.yml) | Places `oblk-prod-mariadb` in its own `mariadb` group, outside the Kubernetes plays. |
| [Baseline playbook](https://github.com/cojuny/oblk-infra/blob/main/ansible/playbooks/baseline.yml) and [common role](https://github.com/cojuny/oblk-infra/blob/main/ansible/roles/common/tasks/main.yml) | Wait for SSH and cloud-init, ensure the guest agent and CA certificates are installed, and check that the guest clock synchronizes. |

## How to operate

### 1. Confirm the address and review the plan

Confirm in the router that `.201` is excluded from DHCP and has no other owner. Aorus received no ping reply or resolved ARP entry for `.201` during discovery; this does not establish router ownership.

On Aorus, use the existing OBLK checkout and its local Terraform state:

```bash
cd ~/oblk-terraform/homelab/aorus
umask 077
terraform state list
backup="$(mktemp -d "$HOME/oblk-state-backup.XXXXXXXX")"
cp -- terraform.tfstate "$backup/"
export TF_VAR_ssh_public_key="$(cat "$HOME/oblk_ed25519.pub")"
terraform plan -out=oblk-m02.tfplan
terraform show oblk-m02.tfplan
```

Expect **3 additions, 0 changes, 0 deletions**: `module.mariadb`'s VM definition, guest disk, and cloud-init ISO. The existing base image and Kubernetes resources should have no changes. If the plan differs, review it before applying. Do not reuse a saved plan from Milestone 01.

Once reviewed, apply manually and check libvirt:

```bash
terraform apply oblk-m02.tfplan
virsh -c qemu:///system dominfo oblk-prod-mariadb
```
