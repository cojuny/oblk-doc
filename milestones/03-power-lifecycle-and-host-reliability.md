# Milestone 03 — Power Lifecycle and Host Reliability

**Status:** Complete. The operator verified the cold start, DNS smoke test, and encrypted off-host archive on 2026-12-13. An isolated restore drill remains open.

## Goal

Shut down Aorus and its four VMs cleanly, then verify that the host and Kubernetes recover after a full power-off without running Terraform or the bootstrap playbook. Aim for **10 minutes from power-on to foundation readiness**, and record the actual time. Take an encrypted, off-Aorus recovery backup before testing.

This procedure is for the current foundation: three Kubernetes guests and one database VM without application or database workloads. Before using it for a live application, add procedures to stop writes and take application-consistent backups.

## Files and responsibilities

| File in `oblk-infra`                                                                                                                   | Purpose                                                                                                                                                      |
| ---------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [`scripts/lifecycle/shutdown-aorus.sh`](https://github.com/cojuny/oblk-infra/blob/main/scripts/lifecycle/shutdown-aorus.sh)             | Runs on Aorus. Previews by default, then can request graceful guest shutdowns with bounded waits. Host power-off requires a separate flag.                   |
| [`scripts/lifecycle/verify-aorus-startup.sh`](https://github.com/cojuny/oblk-infra/blob/main/scripts/lifecycle/verify-aorus-startup.sh) | Runs from WSL/Linux. Checks host recovery, guest SSH, time sync, the cluster API, and system rollouts. The optional DNS test creates one temporary pod.      |
| [`scripts/backup/backup-aorus-foundation.sh`](https://github.com/cojuny/oblk-infra/blob/main/scripts/backup/backup-aorus-foundation.sh) | Runs from WSL/Linux. Collects the live etcd snapshot, Kubernetes recovery configuration, Terraform state, and libvirt definitions into an encrypted archive. |
| [Aorus Terraform root](https://github.com/cojuny/oblk-infra/blob/main/terraform/homelab/aorus/main.tf)                                    | Owns the four VM definitions and guest sizes. The lifecycle procedures use the existing definitions and autostart settings.                                  |

No host power settings are changed by the scripts.

## 1. Check the baseline

On **Aorus**, confirm the expected guests are running and autostart is enabled:

```bash
virsh -c qemu:///system list --all
for vm in oblk-k8s-worker-node-1 oblk-k8s-worker-node-2 oblk-k8s-control-plane oblk-prod-mariadb; do
  virsh -c qemu:///system dominfo "$vm" | grep -E '^(Name|State|Autostart):'
done
timedatectl status
systemd-analyze cat-config systemd/logind.conf
systemd-inhibit --list
systemctl list-unit-files 'libvirt*' 'virtqemud*'
```

Record lid-close behavior (AC power and battery), suspend/hibernate settings, libvirt startup, and whether physical power-on is required after power loss. `logind` settings are only one input; a desktop power manager or an inhibitor may override them. Review the effective behavior before changing anything. Do the cold-start test with console access and AC power.

Check that the **current** OBLK state is present before planning. The expected plan is **No changes**. If the MariaDB domain is still tainted, finish the Milestone 02 state reconciliation before applying any plan. Do not use Terraform apply as a startup check.

```bash
cd ~/oblk-terraform/homelab/aorus
test -s terraform.tfstate &&
  terraform state list &&
  TF_VAR_ssh_public_key="$(cat "$HOME/oblk_ed25519.pub")" terraform plan -input=false
```

On the **control plane**, record readiness, Kubernetes certificate expiry, and recent etcd warnings:

```bash
sudo kubectl --kubeconfig=/etc/kubernetes/admin.conf get --raw='/readyz?verbose'
sudo kubectl --kubeconfig=/etc/kubernetes/admin.conf get pods -n kube-system -o wide
sudo kubeadm certs check-expiration
sudo kubectl --kubeconfig=/etc/kubernetes/admin.conf -n kube-system \
  logs etcd-oblk-k8s-control-plane --since=20m
```

Previous checks found slow etcd requests and scheduler/controller-manager lease-renewal timeouts. During a recurrence, compare the timestamps with `vmstat 1 10` and, if sysstat is installed, `iostat -y -xz 1 10` on Aorus and the control plane. Record host disk latency, CPU wait/steal, and memory pressure before attributing the issue to the HDD. Confirm the control plane and system pods are stable enough for the test.

## 2. Take the recovery backup

Run from a **trusted Linux/WSL workstation** with `ssh`, `gpg`, GNU `tar` and coreutils, trusted host keys, and access to both Aorus and the control plane. If your guest key has a passphrase, load it into your SSH agent first. Choose a private off-Aorus backup directory outside every Git checkout and keep the passphrase separately. The script stages plaintext temporarily under your Linux home directory and removes it on normal exit; use an encrypted workstation disk. Do not run provisioning or change the VM definitions while collecting the backup.

```bash
cd /mnt/c/files/OBLK/oblk-infra
export GPG_TTY="$(tty)"
bash scripts/backup/backup-aorus-foundation.sh "$HOME/oblk-backups"
```

Create the destination directory first if needed. The script prints the snapshot status and final archive path. Verify that the passphrase works and that the archive is readable:

```bash
archive="$HOME/oblk-backups/oblk-foundation-REPLACE-WITH-ACTUAL-NAME.tar.gz.gpg"
set -o pipefail
gpg --decrypt "$archive" | tar -tzf -
```

Expect `aorus.tar.gz` and `control-plane.tar.gz`. They contain Terraform state and inactive libvirt XML, and an etcd snapshot plus `/etc/kubernetes` (including PKI and kubeconfigs), respectively. The backup does not include VM disks, database data, or future persistent volumes. Keep the last three successful backups off Aorus and retain the pre-change archive until the change is verified.

### What each backup file stores

The encrypted `oblk-foundation-*.tar.gz.gpg` archive contains the two inner archives below. Paths in the second column are relative to their inner archive.

| Inner archive | File or directory | What it stores | Recovery purpose and limits |
| --- | --- | --- | --- |
| `aorus.tar.gz` | `terraform.tfstate` | Terraform's recorded resources, attributes, and libvirt resource IDs | Helps reconcile infrastructure management with actual resources; does not contain VM disks or recreate their contents. |
| `aorus.tar.gz` | `<vm-name>.xml` for each of the four OBLK VMs | Persistent libvirt definitions: CPU, RAM, disk paths, network attachments, and other VM settings | Helps recreate VM definitions once referenced disks and host resources exist; the XML is not a full VM backup. |
| `control-plane.tar.gz` | `etcd.snapshot` | Kubernetes API state, including Deployments, Services, Secrets, ConfigMaps, node records, and PV/PVC definitions | Restores the cluster's recorded state using compatible etcd restore tooling; does not contain container images or the files inside persistent volumes. |
| `control-plane.tar.gz` | `etc/kubernetes/manifests/` | Static-pod manifests for etcd and the Kubernetes control-plane components | Restores component configuration; referenced software, images, paths, and networking must also be available. |
| `control-plane.tar.gz` | `etc/kubernetes/pki/` | Kubernetes and etcd certificates, private keys, and service-account signing keys present at backup time | Restores control-plane identity and trust material; certificate validity and address compatibility still need checking. |
| `control-plane.tar.gz` | `etc/kubernetes/*.conf` | Kubeconfigs present at backup time, including API endpoints and component/admin credentials | Restores client and component access configuration; credentials are sensitive and must match the recovered cluster. |
| `control-plane.tar.gz` | Other files under `etc/kubernetes/`, if present | Additional local Kubernetes configuration, such as a saved kubeadm configuration | Preserves files actually present in this directory; does not capture configuration elsewhere on the guest. |

**Recovery assumes working VMs and compatible Kubernetes prerequisites, or that these have first been rebuilt.** This backup restores control-plane state and supporting configuration, not guest operating systems, installed software, MariaDB records, or application persistent-volume contents. Those require separate VM, database, or volume backups.

For recovery, decrypt only into a private recovery location. Restore an etcd snapshot with version-compatible `etcdutl` in an **isolated environment** using the saved kubeadm configuration and PKI. Validate API readiness and known Kubernetes objects; do not point a test control plane at the production network or state. Terraform state should be restored only after checking its resource IDs against libvirt. Do not apply it to rebuild guest filesystems. Archive readability and `etcdutl snapshot status` do **not** prove a restore; record the isolated restore result separately.

## 3. Shut down gracefully

Run the startup checker from the **workstation** once as a preflight. Copy the shutdown script from the OBLK workspace to Aorus:

```bash
cd /mnt/c/files/OBLK
scp oblk-infra/scripts/lifecycle/shutdown-aorus.sh \
  daniel@192.168.100.250:~/shutdown-aorus.sh
```

On **Aorus**, preview the four expected VMs and their states:

```bash
bash ~/shutdown-aorus.sh
```

Once the backup and baseline are verified, choose one:

| Command on Aorus                                  | Effect                                                                 |
| ------------------------------------------------- | ---------------------------------------------------------------------- |
| `bash ~/shutdown-aorus.sh --execute`            | Stop the four VMs; leave Aorus running.                                |
| `bash ~/shutdown-aorus.sh --execute --poweroff` | Stop the VMs and request host power-off only after all guests are off. |

The script waits for both workers before stopping the control plane and database guest. It never force-stops a VM. If a VM fails to stop, inspect `virsh domstate <vm>` and its console or guest journal, then rerun after resolving the issue. If the script stops the VMs but sudo expires before power-off, check `virsh -c qemu:///system list --all` before issuing `sudo systemctl poweroff` yourself.

## 4. Verify a cold start

Confirm Aorus is fully off. On the **workstation**, note the time when you physically power it on. When Aorus SSH is reachable, run:

```bash
cd /mnt/c/files/OBLK/oblk-infra
bash scripts/lifecycle/verify-aorus-startup.sh
```

The checker may prompt for the **Aorus host** password; typing is hidden. `SSH connected to Aorus` confirms authentication succeeded. Each subsequent check prints its name, and retries show the last error or observed state and time remaining. Guests use the OBLK private key and must already have verified host keys in `known_hosts`. The checker waits for `br0`, host time sync, the libvirt pool, all four VMs and the database guest agent, guest SSH and database guest time sync, then Kubernetes API/node readiness and Calico/CoreDNS rollouts. It prints time since the checker started; compare the end time against your physical power-on timestamp for the milestone target.

To also check DNS from a workload:

```bash
bash scripts/lifecycle/verify-aorus-startup.sh --smoke-test
```

This option needs access to the BusyBox image and temporarily creates an `oblk-dns-check-*` pod in `default`. It checks `kubernetes.default.svc.cluster.local` and deletes the pod on exit. After an interrupted verification, inspect the namespace for a leftover test pod before removing it.

If verification fails, capture the message and determine which layer is unavailable. On Aorus inspect `ip -br address show br0`, `timedatectl status`, and `virsh -c qemu:///system list --all`. Once SSH to the control plane works, inspect `/readyz`, system pods, recent Kubernetes events, and guest service logs. Do not rerun provisioning to mask a startup failure.

## Completion checks

- All four guests stop gracefully and start automatically on the next host boot.
- The database guest passes SSH, QEMU agent, cloud-init, and clock checks; Kubernetes comes back with all three nodes `Ready` and healthy Calico/CoreDNS.
- DNS works from a scheduled test pod; no manual bootstrap or repair was required.
- The power-on and readiness timestamps, total time, and any interventions are recorded.
- Host power behavior and Terraform consistency are documented; any continuing etcd latency is tracked.
- The encrypted backup is readable off Aorus, with an explicit isolated-restore status.

| Evidence | Result |
| --- | --- |
| Baseline and Terraform plan | All four VMs configured to autostart; host and guest clocks synchronized. All three nodes were `Ready`, and API and etcd readiness passed. The final Terraform plan reported **No changes**. |
| Control-plane latency | The baseline logged 18 slow etcd requests in 30 minutes. Scheduler and controller-manager leases were current, with no new restarts since the prior check. HDD latency remains a hypothesis; the short disk sample showed no sustained saturation. Track this as a follow-up. |
| Host power settings and lid behavior | Libvirt and `libvirt-guests` are enabled. The test used AC power and an open lid. Closed-lid behavior and power-on after unexpected power loss were not tested. |
| Off-host backup and archive verification | The operator decrypted the AES-256 archive off Aorus and listed both expected entries, `aorus.tar.gz` and `control-plane.tar.gz`. |
| Isolated restore | Not yet tested. Successful archive verification does not prove a restore. |
| Graceful shutdown and cold start | Operator verified a cold start. Aorus booted at `2026-12-13 13:53:03 UTC`; all four VMs and the cluster passed checks 9 seconds after the checker started. The elapsed time from physical power-on was not recorded. |
| DNS smoke test | The temporary pod resolved `kubernetes.default.svc.cluster.local` to `10.96.0.1` through CoreDNS at `10.96.0.10`, exited successfully, and was deleted. |
