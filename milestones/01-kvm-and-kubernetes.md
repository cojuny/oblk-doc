# Milestone 01 — Aorus KVM and Kubernetes

**Status:** Complete. All three nodes reached `Ready` with the expected addresses and labels. Ansible completed with zero failures or unreachable hosts, including its Calico and CoreDNS rollout checks. The full host power-cycle acceptance test is tracked separately in Milestone 03.

## Goal

Use the existing Ubuntu/KVM host at `192.168.100.250` to run one Kubernetes control plane and two workers. Terraform registers the VMs and their disks with system libvirt. Cloud-init configures each guest's hostname, static IP, and SSH public key. Ansible then installs containerd and Kubernetes, initializes the control plane with kubeadm, installs Calico, and joins the workers.

| VM                         | LAN address         | vCPU |    RAM | Virtual disk |
| -------------------------- | ------------------- | ---: | -----: | -----------: |
| `oblk-k8s-control-plane` | `192.168.100.206` |    2 |  4 GiB |       40 GiB |
| `oblk-k8s-worker-node-1` | `192.168.100.207` |    4 | 10 GiB |      100 GiB |
| `oblk-k8s-worker-node-2` | `192.168.100.208` |    4 |  8 GiB |      100 GiB |

This milestone stops at the working cluster. MariaDB, Kubernetes storage, ingress, and GitOps come later. All nodes share one physical host, so this cluster does not provide physical high availability.

## Files and responsibilities

| File                                                                                                                                                                                                                                                                                                                  | What it controls                                                                                                                                                                                                                |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Aorus Terraform root][aorus-root], [versions and backend][aorus-backend], [SSH key input][ssh-key] | Declares the three VM sizes and IPs, connects to `qemu:///system`, and creates an OBLK-owned base volume. The backend stores OBLK state in this root. The key input accepts the public key contents. |
| [libvirt VM module][vm-module], [cloud-init][cloud-init], [metadata][metadata], [network template][network] | Creates one guest disk, cloud-init ISO, and VM per node. The VM attaches to `br0` and is configured to autostart. Cloud-init sets up the `daniel` account with SSH-key login and gives the guest its static LAN address. |
| [Ansible configuration][ansible-config], [inventory][inventory], [cluster variables][cluster-vars] | Maps the VM names and IPs to control-plane and worker groups, enables SSH host-key checking, and sets Kubernetes `1.36.8`, Calico `3.33.0`, and the pod and service CIDRs. Keep inventory addresses in sync with Terraform. |
| [Kubernetes playbook][kube-playbook], [common role][kube-common] | Runs the bootstrap in order. On every node it disables swap, configures kernel networking, installs containerd with systemd cgroups, and installs the pinned Kubernetes packages. |
| [Control-plane role][control-plane], [kubeadm template][kubeadm], [Calico overlay][calico] | Initializes the API at `192.168.100.206:6443` and sets Calico's IP pool to match the kubeadm pod network. |
| [Worker role][worker] | Generates a 15-minute join token for each unjoined worker and labels the workers for preferred platform or application placement. |

[aorus-root]: https://github.com/cojuny/oblk-infra/blob/main/terraform/homelab/aorus/main.tf
[aorus-backend]: https://github.com/cojuny/oblk-infra/blob/main/terraform/homelab/aorus/versions.tf
[ssh-key]: https://github.com/cojuny/oblk-infra/blob/main/terraform/homelab/aorus/variables.tf
[vm-module]: https://github.com/cojuny/oblk-infra/blob/main/terraform/modules/libvirt-vm/main.tf
[cloud-init]: https://github.com/cojuny/oblk-infra/blob/main/terraform/modules/libvirt-vm/cloud-init.tpl
[metadata]: https://github.com/cojuny/oblk-infra/blob/main/terraform/modules/libvirt-vm/meta-data.tpl
[network]: https://github.com/cojuny/oblk-infra/blob/main/terraform/modules/libvirt-vm/network-config.tpl
[ansible-config]: https://github.com/cojuny/oblk-infra/blob/main/ansible/ansible.cfg
[inventory]: https://github.com/cojuny/oblk-infra/blob/main/ansible/inventory/homelab/hosts.yml
[cluster-vars]: https://github.com/cojuny/oblk-infra/blob/main/ansible/inventory/homelab/group_vars/kubernetes.yml
[kube-playbook]: https://github.com/cojuny/oblk-infra/blob/main/ansible/playbooks/kubernetes.yml
[kube-common]: https://github.com/cojuny/oblk-infra/blob/main/ansible/roles/kubernetes_common/tasks/main.yml
[control-plane]: https://github.com/cojuny/oblk-infra/blob/main/ansible/roles/kubernetes_control_plane/tasks/main.yml
[kubeadm]: https://github.com/cojuny/oblk-infra/blob/main/ansible/roles/kubernetes_control_plane/templates/kubeadm-init.yml.j2
[calico]: https://github.com/cojuny/oblk-infra/blob/main/ansible/roles/kubernetes_control_plane/templates/calico-kustomization.yml.j2
[worker]: https://github.com/cojuny/oblk-infra/blob/main/ansible/roles/kubernetes_worker/tasks/main.yml

## How to operate

### 1. Verify Aorus and the network

On Aorus, check the wired bridge, libvirt inventory, default storage pool, and free disk space:

```bash
ip -br address show br0
virsh -c qemu:///system list --all
virsh -c qemu:///system pool-list --all
df -h /var/lib/libvirt/images
```

`br0` should hold `192.168.100.250/24` and the `default` pool should be active. The bridge and pool already exist; Terraform creates the guests, not the host bridge. Confirm `.206`–`.208` are free and excluded from router DHCP. Check that the Kubernetes pod CIDR (`10.244.0.0/16`) and service CIDR (`10.96.0.0/12`) do not overlap local or VPN routes. See the [infrastructure runbook](https://github.com/cojuny/oblk-infra/blob/main/README.md#1-plan-the-vms-on-aorus) for node-to-node traffic requirements.

### 2. Provide the SSH key and source code

From the workstation's Debian WSL shell, use the OBLK key pair: `~/.ssh/oblk_ed25519` (private) and `~/.ssh/oblk_ed25519.pub` (public). The public file should be one line starting with `ssh-ed25519`.

Copy only the public key to Aorus. From the OBLK project root in WSL, also copy the Terraform source to a fresh directory on Aorus:

```bash
scp ~/.ssh/oblk_ed25519.pub daniel@192.168.100.250:~/oblk_ed25519.pub
scp -r oblk-infra/terraform daniel@192.168.100.250:~/oblk-terraform
```

The private key stays in WSL. Terraform reads the public key's **contents** on Aorus; `ansible.cfg` sets the **path to the private key** in WSL.

### 3. Review and apply the VM plan on Aorus

```bash
cd ~/oblk-terraform/homelab/aorus
umask 077

terraform init -reconfigure
export TF_VAR_ssh_public_key="$(cat "$HOME/oblk_ed25519.pub")"
terraform plan -out=oblk-cluster.tfplan
terraform show oblk-cluster.tfplan
```

OBLK writes state to `~/oblk-terraform/homelab/aorus/terraform.tfstate` on the first apply. The plan should show **10 to add, 0 to change, 0 to destroy**: one OBLK base volume plus one domain, one guest disk, and one cloud-init ISO per node. The separate volume `oblk-ubuntu-24.04-base.qcow2` uses the host's Ubuntu source image. No FPRP state import or migration is needed. Use the new `oblk-cluster.tfplan`; the earlier `cluster.tfplan` targets the FPRP-backed setup.

```bash
terraform apply oblk-cluster.tfplan
virsh -c qemu:///system list --all
terraform output kubernetes_node_addresses
```

At this point `virsh` should list the three new Ubuntu guests. It does not report Kubernetes health.

### 4. Bootstrap the cluster from WSL

#### Connect to each worker manually

Before starting Ansible, connect to both workers from Debian WSL:

```bash
ssh -i ~/.ssh/oblk_ed25519 daniel@192.168.100.207 hostname
ssh -i ~/.ssh/oblk_ed25519 daniel@192.168.100.208 hostname
```

If SSH prompts you to trust a new host, compare the fingerprint with the one printed by cloud-init on that VM's boot console on Aorus. Type `yes` only once they match. A successful connection prints `oblk-k8s-worker-node-1` or `oblk-k8s-worker-node-2`, respectively.

If SSH reports `REMOTE HOST IDENTIFICATION HAS CHANGED` for a worker you rebuilt, verify the replacement fingerprint and remove the old entry for **only the affected IP**. Then rerun that worker's SSH command and accept the verified key:

```bash
# Worker 1, if affected:
ssh-keygen -f ~/.ssh/known_hosts -R 192.168.100.207
# Worker 2, if affected:
ssh-keygen -f ~/.ssh/known_hosts -R 192.168.100.208
```

Ansible cannot prompt you to trust these host keys. If it reports `Host key verification failed` during `Wait for SSH`, finish the manual SSH checks before rerunning the playbook.

#### Run the playbook

Once both workers and the control plane are reachable over SSH, run:

```bash
cd oblk-infra/ansible
export ANSIBLE_CONFIG="$PWD/ansible.cfg"
ansible-inventory --graph
ansible-playbook playbooks/kubernetes.yml --syntax-check
ansible-playbook playbooks/kubernetes.yml
```

Ansible waits for cloud-init before installing packages. On a normal rerun it skips kubeadm initialization and joins for nodes that are already configured. If kubeadm fails partway through, inspect the failing task and `sudo journalctl -u kubelet -b` on that node before retrying; the playbook does not automatically reset nodes.

### Troubleshoot: SSH host key changed after reusing an IP

When a replacement VM takes an IP used by the old lab, WSL can report `REMOTE HOST IDENTIFICATION HAS CHANGED`. Verify the replacement VM's host key fingerprint through its boot console on Aorus or through its QEMU guest agent if connected. Compare that fingerprint with the one SSH presents before trusting the key.

In Debian WSL, remove the entry for only the affected address, then reconnect. This example uses `.201`; substitute the affected VM's IP:

```bash
ssh-keygen -f ~/.ssh/known_hosts -R 192.168.100.201
ssh -i ~/.ssh/oblk_ed25519 daniel@192.168.100.201
```

Type `yes` when the displayed fingerprint matches the one you verified. `ssh-keygen -R` updates WSL's `known_hosts` file; it does not change the VM or your `oblk_ed25519` login key.

### Troubleshoot: Calico requires x86-64-v2

If nodes stay `NotReady` and Calico's `upgrade-ipam` logs say it requires AMD64 v2, check the libvirt CPU model. The early OBLK VMs used `qemu64`, which hides CPU features that Aorus supports. The Terraform module now uses `host-passthrough` for new VMs.

For an existing VM, change its persistent CPU configuration in place. Run on Aorus and repeat for each of the three VM names:

```bash
vm=oblk-k8s-control-plane
virt-xml --connect qemu:///system "$vm" --edit --cpu host-passthrough,clearxml=yes --print-diff
virt-xml --connect qemu:///system "$vm" --edit --cpu host-passthrough,clearxml=yes --define
virsh -c qemu:///system shutdown "$vm"
virsh -c qemu:///system domstate "$vm"
```

Once `domstate` reports `shut off`, run `virsh -c qemu:///system start "$vm"`. A guest reboot alone does not reload the persistent CPU definition. This procedure preserves the existing disks, VM identities, and Kubernetes state, but stopping the control plane briefly interrupts the API. Once all three guests are back, check node readiness and Calico, then rerun the Ansible playbook to complete its verification.

## Completion checks

1. `virsh -c qemu:///system list --all` shows all three guests running on Aorus.
2. The Ansible playbook completes, including readiness checks for Calico and CoreDNS.
3. The control plane reports all three nodes `Ready` with the expected LAN IPs, and shows the two workload labels:

   ```bash
   ssh -i ~/.ssh/oblk_ed25519 daniel@192.168.100.206 \
     'sudo kubectl --kubeconfig=/etc/kubernetes/admin.conf get nodes -o wide -L oblk.io/workload'
   ```
