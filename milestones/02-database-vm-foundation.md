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

### 2. Connect to the guest, then run the baseline

On Aorus, record the SSH host fingerprint that cloud-init prints on the boot console (`virsh -c qemu:///system console oblk-prod-mariadb`; **Ctrl+]** to exit). If WSL already remembers a key for `.201`, remove the old entry with `ssh-keygen -R 192.168.100.201` only after verifying the replacement fingerprint.

From Debian WSL, verify the SSH fingerprint, then run:

```bash
ssh -i ~/.ssh/oblk_ed25519 daniel@192.168.100.201 hostname
cd /mnt/c/files/OBLK/oblk-infra/ansible
export ANSIBLE_CONFIG="$PWD/ansible.cfg"
ansible-playbook playbooks/baseline.yml
```

Run these checks inside the database VM:

```bash
sudo -n true
cloud-init status --long
ip -br address
ip route
nproc
free -h
lsblk
df -h /
getent hosts archive.ubuntu.com
timedatectl show --property=NTPSynchronized --value
```

The disk should appear as 40 GiB, and the root filesystem should grow to use the available partition space. Filesystem capacity is slightly lower than virtual disk capacity. On Aorus, confirm the guest agent responds:

```bash
virsh -c qemu:///system qemu-agent-command oblk-prod-mariadb \
  '{"execute":"guest-ping"}'
```

If cloud-init reports an error, inspect `sudo journalctl -u cloud-final -b` in the guest. If synchronization never completes, check the guest gateway and DNS, then inspect `timedatectl status` and the guest's time service logs.

### 3. Verify restart and repeatability

On Aorus, request a graceful guest shutdown. Wait until `domstate` reports `shut off` before starting it:

```bash
virsh -c qemu:///system shutdown oblk-prod-mariadb
virsh -c qemu:///system domstate oblk-prod-mariadb
# Once it reports shut off:
virsh -c qemu:///system start oblk-prod-mariadb
```

Verify `.201` is reachable again, rerun the baseline playbook, and check that Terraform reports no pending changes. On the Kubernetes control plane, verify all nodes remain `Ready` and the Calico and CoreDNS rollouts are healthy. A full Aorus power cycle is a separate test in Milestone 03.

## Completion checks

- Four libvirt guests have the intended sizes and autostart settings.
- The database guest passes SSH, sudo, cloud-init, disk, network, guest-agent, and time synchronization checks.
- A graceful guest restart restores SSH access without reapplying Terraform.
- The second Ansible run succeeds without unexpected changes; Terraform reports no changes.
- Kubernetes remains healthy.
