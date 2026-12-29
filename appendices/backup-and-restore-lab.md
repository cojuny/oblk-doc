# Appendix A — KVM Snapshots, Full VM Backups, and Project Recovery Backups

**Status:** Prepared learning procedures; not executed or validated by this appendix.

## Purpose

Demonstrate three different data-protection mechanisms on the OBLK lab. They are complementary, not interchangeable.

| Method                       | What is captured                                                                                      | Primary use                                             | Main limitation                                                                                     |
| ---------------------------- | ----------------------------------------------------------------------------------------------------- | ------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| Offline libvirt VM snapshot  | VM disk state at a point in time, plus libvirt snapshot metadata                                      | Roll back a planned change                              | Normally resides on the same VM storage and does not survive loss of that storage                   |
| Offline full VM backup       | Self-contained VM disk contents, libvirt configuration, and cloud-init media                          | Recover or clone an entire VM                           | Requires downtime and substantial storage; this procedure does not preserve RAM or snapshot history |
| OBLK project recovery backup | etcd snapshot, Kubernetes recovery configuration and PKI, Terraform state, and libvirt VM definitions | Recover infrastructure and the Kubernetes control plane | Does not contain VM disks, MariaDB records, or persistent-volume contents                           |

An offline disk-only snapshot does **not** include RAM. The full VM procedure below flattens the active qcow2 disk into a standalone image, so the backup does not depend on `oblk-ubuntu-24.04-base.qcow2`. Flattening preserves the current guest-visible disk contents, not older libvirt snapshots.

A successful file copy, checksum, or archive listing is not a restore. Record creation and restoration as separate tests.

## Safety and scope

- The examples use `oblk-prod-mariadb` because it is the smallest current guest and has no database workload in the completed database-VM foundation milestone. Once it contains wanted data, use a dedicated disposable test VM instead.
- Creating a snapshot or copying a VM is non-destructive to the guest, but requires downtime in these exercises. **Snapshot reversion discards all changes made after the snapshot.**
- Do not revert one member of a live multi-node cluster independently. That can reintroduce stale cluster identities, certificates, and data. For a whole-environment recovery, stop all four guests and recover a consistent set.
- Do not run `qemu-img` against a disk while QEMU is using it. Do not use `virsh destroy` to stop a guest for these exercises.
- Never attach a restored clone to `br0` with the original VM's identity or IP address. Use an isolated network or no network until names, UUIDs, MAC addresses, and addresses have been changed.
- Keep all backups outside Git. VM disks, Terraform state, kubeconfigs, and PKI are sensitive. Use an encrypted backup device and keep recovery passphrases separately.
- Do not overwrite the original VM disk during the learning exercise. The full VM restore drill below creates an isolated clone.

The four current OBLK guests are:

```text
oblk-k8s-control-plane
oblk-k8s-worker-node-1
oblk-k8s-worker-node-2
oblk-prod-mariadb
```

## 1. Prepare the KVM exercises

Run the following on **Aorus**. Select the test VM and inspect its actual storage rather than assuming the paths:

```bash
vm=oblk-prod-mariadb

sudo virsh -c qemu:///system list --all
sudo virsh -c qemu:///system dominfo "$vm"
sudo virsh -c qemu:///system domblklist "$vm" --inactive --details
sudo virsh -c qemu:///system snapshot-list "$vm"
```

For the Terraform-managed VM in the current design, the expected file-backed disks are:

```bash
disk=/var/lib/libvirt/images/oblk-prod-mariadb.qcow2
seed=/var/lib/libvirt/images/oblk-prod-mariadb-cloudinit.iso
```

Confirm these paths against `domblklist`. The example assumes one writable qcow2 root disk (`vda`) and its cloud-init ISO. If the VM has additional writable disks, block-backed storage, existing external snapshots, encryption, or a different firmware layout, stop and extend the procedure for every disk and required firmware file. Do not treat this one-disk example as a complete backup of a different layout.

Required tools on Aorus are `virsh`, `qemu-img`, `virt-xml-validate`, `sha256sum`, and standard GNU coreutils. Check them without changing the host:

```bash
command -v virsh qemu-img virt-xml-validate sha256sum
virsh version --daemon
qemu-img --version
```

### Stop and start the selected VM

When instructed to stop the VM, run on Aorus:

```bash
sudo virsh -c qemu:///system shutdown "$vm"

for _ in {1..60}; do
  state=$(sudo virsh -c qemu:///system domstate "$vm")
  [[ $state == 'shut off' ]] && break
  sleep 3
done

sudo virsh -c qemu:///system domstate "$vm"
```

Continue only after the final command prints `shut off`. If it does not stop within three minutes, inspect the guest console or journal and resolve the shutdown problem; do not force it off for a backup.

When instructed to start it, run:

```bash
sudo virsh -c qemu:///system start "$vm"
sudo virsh -c qemu:///system domstate "$vm"
```

`running` means QEMU started the guest, not that its OS or services are healthy. Verify SSH and relevant services after boot.

## 2. Demonstrate an offline VM snapshot

This exercise creates an **internal, disk-only qcow2 snapshot** while the VM is off. It demonstrates fast rollback without copying the full virtual disk. It does not demonstrate recovery after Aorus storage failure.

### 2.1 Create a pre-snapshot marker

While the selected VM is running and healthy, run from **WSL/Linux on the workstation**:

```bash
guest=daniel@192.168.100.201

ssh -i ~/.ssh/oblk_ed25519 "$guest" \
  'sudo test ! -e /var/tmp/oblk-snapshot-before &&
   sudo test ! -e /var/tmp/oblk-snapshot-after &&
   printf "Created before the snapshot\n" |
     sudo tee /var/tmp/oblk-snapshot-before >/dev/null && sync'
```

The `test` commands prevent an earlier exercise from confusing the result. If either marker already exists, inspect it rather than assuming it is disposable.

### 2.2 Stop the VM and create the snapshot

Stop the selected VM using [Stop and start the selected VM](#stop-and-start-the-selected-vm), then run on **Aorus**:

```bash
snapshot=oblk-learning-$(date -u +%Y%m%dT%H%M%SZ)

sudo virsh -c qemu:///system snapshot-create-as \
  "$vm" "$snapshot" 'OBLK offline internal disk-only learning snapshot'

sudo virsh -c qemu:///system snapshot-list "$vm"
sudo virsh -c qemu:///system snapshot-list "$vm" --internal --inactive
sudo virsh -c qemu:///system snapshot-info "$vm" "$snapshot"
sudo virsh -c qemu:///system snapshot-dumpxml "$vm" "$snapshot"
sudo qemu-img snapshot -l "$disk"
```

With the guest offline and no `--disk-only` or `--memspec` option, libvirt defaults to an internal snapshot and cannot include running memory. Adding `--disk-only` would instead select libvirt's external-snapshot path, which is not this exercise. Confirm that the named snapshot appears in the `--internal --inactive` listing and in the qcow2 snapshot list. The XML and qcow2 output let you compare libvirt's snapshot metadata with the disk metadata. Keep the recorded snapshot name exact.

### 2.3 Make a harmless post-snapshot change

Start the VM, wait for SSH, then run from **WSL/Linux**:

```bash
ssh -i ~/.ssh/oblk_ed25519 "$guest" \
  'printf "Created after the snapshot\n" |
     sudo tee /var/tmp/oblk-snapshot-after >/dev/null && sync &&
   sudo cat /var/tmp/oblk-snapshot-before /var/tmp/oblk-snapshot-after'
```

Both markers should be visible before reversion.

### 2.4 Revert only when newer state is disposable

**Destructive rollback:** this removes the post-snapshot marker and every other disk change made since the snapshot. Use a full VM backup first if any newer state must be retained.

Stop the VM on Aorus, then run:

```bash
sudo virsh -c qemu:///system snapshot-revert "$vm" "$snapshot"
sudo virsh -c qemu:///system start "$vm"
```

After SSH becomes available, run from WSL/Linux:

```bash
ssh -i ~/.ssh/oblk_ed25519 "$guest" \
  'sudo cat /var/tmp/oblk-snapshot-before &&
   sudo test ! -e /var/tmp/oblk-snapshot-after &&
   echo "PASS: pre-snapshot state returned; post-snapshot change was discarded"'
```

This is a snapshot-reversion demonstration. It does not prove that the snapshot can be recovered independently after disk loss.

### 2.5 Retain or retire the snapshot

Keep the snapshot while the tested change may need rollback. Snapshots consume additional storage and lengthen backing chains; they are not a long-term retention strategy.

After accepting the change, inspect the snapshot tree. Only for this standalone test snapshot, with no children and no remaining rollback need, retire it through libvirt:

```bash
sudo virsh -c qemu:///system snapshot-list "$vm" --tree
sudo virsh -c qemu:///system snapshot-delete "$vm" "$snapshot"
sudo virsh -c qemu:///system snapshot-list "$vm"
```

Do not manually delete qcow2 layers or the shared Ubuntu base image. Do not use `snapshot-delete --metadata` as routine cleanup; that removes libvirt metadata while leaving snapshot contents behind.

### 2.6 Demonstrate an online full-system snapshot

This alternative takes an **internal snapshot of a running VM**, capturing its writable qcow2 disks and RAM/device state. It does not require shutdown, but QEMU can pause the guest while saving the snapshot. On slow storage or a VM with substantial RAM, the interruption can be noticeable. “Online” does not mean zero interruption.

Use the disposable-test-VM rule from section 1. This procedure assumes the inspected one-disk qcow2 layout, read-only cloud-init media, and no external snapshot chain, UEFI variable store, or virtual TPM requiring additional handling. If the actual XML differs, establish snapshot support for that layout before proceeding. External services and storage outside the included disks are not captured.

#### Check the running guest and storage

On **Aorus**, use the selected VM from section 1:

```bash
export LC_ALL=C
sudo virsh -c qemu:///system domstate "$vm"
sudo virsh -c qemu:///system domblklist "$vm" --details
sudo virsh -c qemu:///system dumpxml "$vm"
sudo virsh -c qemu:///system snapshot-list "$vm" --tree
sudo virsh -c qemu:///system dominfo "$vm"
df -h /var/lib/libvirt/images
```

Continue only when the guest is `running`, its storage matches the expected layout, and free space accommodates saved RAM, subsequent disk changes, and normal VM growth. Verify SSH and service health first. Do not run `qemu-img check`, `convert`, or `snapshot` against the running guest's disk.

For a visible rollback test, create a marker from **WSL/Linux**. Set `guest` to the selected VM's actual address:

```bash
guest=daniel@192.168.100.201
ssh -i ~/.ssh/oblk_ed25519 "$guest" \
  'sudo test ! -e /var/tmp/oblk-online-before &&
   sudo test ! -e /var/tmp/oblk-online-after &&
   printf "Before online snapshot\n" |
     sudo tee /var/tmp/oblk-online-before >/dev/null && sync'
```

If either marker already exists, inspect it before repeating the exercise.

#### Create and verify the snapshot

Run on **Aorus**, retaining this shell and the snapshot name:

```bash
online_snapshot=oblk-online-$(date -u +%Y%m%dT%H%M%SZ)

if [[ $(sudo virsh -c qemu:///system domstate "$vm") == running ]]; then
  sudo virsh -c qemu:///system snapshot-create-as \
    "$vm" "$online_snapshot" 'OBLK running internal disk and memory snapshot'
else
  printf 'Stop: the selected guest is not running.\n' >&2
fi
```

Check that creation succeeded before continuing:

```bash
sudo virsh -c qemu:///system snapshot-list "$vm" --internal --active
sudo virsh -c qemu:///system snapshot-info "$vm" "$online_snapshot"
sudo virsh -c qemu:///system snapshot-dumpxml "$vm" "$online_snapshot"
sudo virsh -c qemu:///system domstate "$vm"
```

Expect the named snapshot in the internal/active listing, snapshot state `running`, and internal memory storage in the snapshot XML. The VM should return to `running`; verify SSH and services again. If creation fails, inspect its error and current metadata before retrying.

This command deliberately has **no `--disk-only`, `--memspec`, or `--live` option**:

- For a running guest, the default internal snapshot includes disks and memory.
- `--disk-only` selects an external disk snapshot without RAM. That changes the active disk chain and needs its own restore and consolidation procedure.
- `--live` applies to supported external full-system snapshots; it is not a generic requirement for snapshotting a running guest.
- `--quiesce` requires a working QEMU guest agent and disk-only mode. It freezes/thaws guest filesystems; it does not automatically provide a database-consistent backup.

Saving RAM preserves the guest's in-memory database state alongside its disks, but does not coordinate transactions with other machines. Connections can time out, clocks must resynchronize, and external systems do not roll back with the VM. Continue to use database-aware backups for MariaDB recovery.

#### Optional rollback demonstration

From **WSL/Linux**, create a post-snapshot change:

```bash
ssh -i ~/.ssh/oblk_ed25519 "$guest" \
  'printf "After online snapshot\n" |
     sudo tee /var/tmp/oblk-online-after >/dev/null && sync &&
   sudo cat /var/tmp/oblk-online-before /var/tmp/oblk-online-after'
```

**Reversion discards newer disk and memory state.** Perform it only when the test VM's newer state is disposable. Do not independently roll back an active Kubernetes node or a database participating in live cross-service operations.

For a supervised rollback, gracefully stop the test VM using section 1 and confirm `shut off`. Then on **Aorus**:

```bash
sudo virsh -c qemu:///system snapshot-revert \
  "$vm" "$online_snapshot" --running
sudo virsh -c qemu:///system domstate "$vm"
```

The VM resumes saved execution state rather than doing a normal cold boot. Existing SSH sessions may fail; reconnect after recovery. If libvirt refuses the revert, inspect the reason rather than adding `--force`.

Verify from **WSL/Linux**:

```bash
ssh -i ~/.ssh/oblk_ed25519 "$guest" \
  'sudo cat /var/tmp/oblk-online-before &&
   sudo test ! -e /var/tmp/oblk-online-after &&
   timedatectl status &&
   echo "PASS: online snapshot markers restored"'
```

Also verify service health and actual clock synchronization. The markers prove disk rollback; the saved-memory XML and successful full-system resume provide evidence for memory-state recovery.

#### Retire the online snapshot

After recording the result and confirming no rollback is needed, gracefully stop the test VM and inspect the snapshot tree. Delete only this exercise's snapshot if it has no children:

```bash
sudo virsh -c qemu:///system snapshot-list "$vm" --tree
sudo virsh -c qemu:///system snapshot-delete "$vm" "$online_snapshot"
sudo virsh -c qemu:///system snapshot-list "$vm"
sudo virsh -c qemu:///system start "$vm"
```

Deleting a snapshot retires the recovery point; it does not revert current guest state. The snapshot remains on Aorus's storage and is not an independent backup. Record snapshot duration, observed service interruption, reversion results, and interventions in section 5. This online procedure is prepared, not yet validated on Aorus.

## 3. Demonstrate a full VM backup

This exercise copies the selected VM's current disk state to an **encrypted, separate physical device** attached to Aorus. The destination should use a Linux filesystem that supports Unix permissions and sparse files; avoid FAT/exFAT for qcow2 backups.

### 3.1 Stop the VM and inspect the disk

Stop the selected VM as described above. To back up the entire four-VM environment consistently, instead stop all four using the Milestone 03 lifecycle procedure and copy every VM before restarting any of them.

For the one-VM exercise, run on **Aorus**:

```bash
sudo virsh -c qemu:///system domstate "$vm"
sudo qemu-img info --backing-chain "$disk"
sudo qemu-img check "$disk"
sudo qemu-img measure -O qcow2 "$disk"
```

Proceed only with `shut off` and a source-disk check reporting no errors. `measure` estimates the converted image's storage requirement; retain additional free space for metadata, filesystem overhead, and future backups.

### 3.2 Prepare the independent destination

Substitute the actual mountpoint of the encrypted backup device. Do not create a directory on Aorus's root filesystem and mistake it for an off-host backup:

```bash
backup_mount=/mnt/oblk-backup-disk

mountpoint -q "$backup_mount" && echo "Backup device is mounted"
findmnt -T "$backup_mount"
lsblk -o NAME,TYPE,FSTYPE,SIZE,MOUNTPOINTS,MODEL
df -hT "$backup_mount"
```

Confirm from `findmnt` and `lsblk` that this is the intended, separate device with enough free space. If `mountpoint` fails, mount and unlock the correct device before continuing.

### 3.3 Save configuration and create a self-contained disk copy

```bash
umask 077
backup="$backup_mount/oblk-vm-backups/${vm}-$(date -u +%Y%m%dT%H%M%SZ)"
sudo install -d -m 0700 -o "$(id -u)" -g "$(id -g)" "$backup"

sudo virsh -c qemu:///system dumpxml --inactive "$vm" > "$backup/domain.xml"
sudo virsh -c qemu:///system domblklist "$vm" --inactive --details \
  > "$backup/source-domblklist.txt"
sudo qemu-img info --backing-chain "$disk" > "$backup/source-disk-info.txt"

sudo qemu-img convert -p -O qcow2 \
  "$disk" "$backup/${vm}-vda.qcow2"
sudo cp -- "$seed" "$backup/${vm}-cloudinit.iso"

sync
sudo chown -R "$(id -u):$(id -g)" -- "$backup"
```

`qemu-img convert` reads the active disk and its backing chain and writes a new standalone qcow2 image. It does not modify the source disk. The copied cloud-init ISO ensures that a source entry referring to it can also be restored. Do not rerun this procedure into an existing timestamped backup directory.

### 3.4 Verify the backup while the source is still offline

```bash
virt-xml-validate "$backup/domain.xml" domain
qemu-img check "$backup/${vm}-vda.qcow2"
qemu-img info "$backup/${vm}-vda.qcow2"
sudo qemu-img compare "$disk" "$backup/${vm}-vda.qcow2"
```

Expected results:

- XML validation succeeds.
- The backup disk check reports no errors.
- Backup disk information has **no backing-file entry**.
- `qemu-img compare` reports identical guest-visible content. The default comparison ignores allocation differences, which is appropriate for the flattened copy.

Create checksums for later transfer and integrity checks:

```bash
(
  cd "$backup"
  sha256sum \
    domain.xml \
    "${vm}-vda.qcow2" \
    "${vm}-cloudinit.iso" \
    source-disk-info.txt \
    source-domblklist.txt > SHA256SUMS
  sha256sum -c SHA256SUMS
)
printf 'Full VM backup: %s\n' "$backup"
```

Repeat `sha256sum -c SHA256SUMS` from the backup directory after copying it to another location. Checksums detect later changes; they do not replace the source-to-backup comparison or a boot test.

Start the original VM and verify SSH and its services. Keep the backup device disconnected when it is not needed, and retain a second independent copy if the data is important.

### 3.5 Perform an isolated restore drill

A restore must not silently boot a second copy of the production VM. Use a separate libvirt host or an isolated storage/network setup.

1. Copy the backup into a new private restore directory. **Use the copy, not the only backup image, for the drill.**
2. Verify `SHA256SUMS`, run `qemu-img check` on the restore copy, and confirm that it has no backing file.
3. Make a working copy of `domain.xml`. Give the clone a new libvirt name and UUID, remove or replace every MAC address, and point disk and cloud-init sources to the copied files. Preserve required CPU and firmware settings, but replace host-specific paths and resources.
4. Replace the `br0` attachment with an isolated libvirt network or remove the NIC for the initial boot. Do not reuse `.201` or the original hostname on the production LAN.
5. Validate the edited XML with `virt-xml-validate`, review its name, UUID, MAC addresses, disk paths, and network, then define and start only the new clone.
6. Verify from the console or isolated network that the OS boots, the expected files are present, and required services start. For the current database VM, this proves VM recovery only; future MariaDB recovery also requires service-level consistency tests.
7. Record the result. A readable disk image alone is not a successful restore.

Do not run `virsh define` with the unedited backup XML: it can conflict with the existing domain and refer to the original storage. For an eventual in-place disaster recovery, take a fresh backup of current state, stop the affected VM, review storage and Terraform ownership, and prepare a separate approved recovery plan rather than copying over the live disk.

## 4. Create the OBLK project recovery backup

Use the existing tested collection script rather than manually copying Kubernetes files. It operates at the infrastructure/control-plane level and complements the KVM procedures above.

Run from **trusted WSL/Linux on the workstation**, not on Aorus. Ensure the Aorus host and control plane are reachable, the SSH host keys are trusted, and no Terraform or VM-definition changes are in progress. If the guest key has a passphrase, load it into the SSH agent first.

```bash
cd /mnt/c/files/OBLK/oblk-infra

mkdir -p "$HOME/oblk-backups"
chmod 700 "$HOME/oblk-backups"
export GPG_TTY="$(tty)"

bash scripts/backup/backup-aorus-foundation.sh "$HOME/oblk-backups"
```

The script expects `daniel@192.168.100.250`, `daniel@192.168.100.206`, and `~/.ssh/oblk_ed25519`. It uses passwordless sudo on the control plane, obtains an authenticated etcd snapshot, and prints the etcd snapshot status and encrypted archive path.

Verify decryption and archive readability using the actual filename:

```bash
archive="$HOME/oblk-backups/oblk-foundation-REPLACE-WITH-ACTUAL-NAME.tar.gz.gpg"
set -o pipefail
gpg --decrypt "$archive" | tar -tzf -
```

Expected entries are `aorus.tar.gz` and `control-plane.tar.gz`.

| Archive                  | Contents                                                                  |
| ------------------------ | ------------------------------------------------------------------------- |
| `aorus.tar.gz`         | Terraform state and inactive libvirt XML for all four VMs                 |
| `control-plane.tar.gz` | Live etcd snapshot and `/etc/kubernetes`, including PKI and kubeconfigs |

The archive does **not** include VM disks, database contents, application files, or persistent-volume contents. Encryption protects the archive only while its passphrase remains separate and protected.

For the isolated project restore, use a separate recovery environment and a compatible `etcdutl` version. Restore etcd with the saved PKI and kubeadm configuration, then validate API readiness and known objects. Check Terraform resource IDs against actual libvirt resources before restoring state; never use an old state file as proof that guest disks still exist. Do not point a test control plane at production addresses or production state.

See [Milestone 03 — Power Lifecycle and Host Reliability](../milestones/03-power-lifecycle-and-host-reliability.md) for the authoritative operating procedure. Its archive-readability check is complete, but the isolated restore remains open.

## 5. Record demonstration evidence

Use one row per actual run. Do not mark a method complete merely because its commands were documented or its files were created.

| Date/time UTC | VM or archive      | Method           | Backup/snapshot identifier | Integrity result                              | Restore/revert result                  | RPO/RTO observations | Issues |
| ------------- | ------------------ | ---------------- | -------------------------- | --------------------------------------------- | -------------------------------------- | -------------------- | ------ |
| Not run       | Example VM         | Offline snapshot | Pending                    | Snapshot listed                               | Pending                                | Pending              | —     |
| Not run       | Example VM         | Full VM backup   | Pending                    | Disk check, comparison, and checksums pending | Isolated boot pending                  | Pending              | —     |
| Not run       | Foundation archive | Project backup   | Pending                    | Decryption and archive listing pending        | Isolated control-plane restore pending | Pending              | —     |

Suggested retention for the learning environment:

- Retain pre-change snapshots only until the change is accepted and no rollback is needed.
- Retain full VM backups according to available independent storage and the VM's rate of change. Do not automatically delete the only known-good copy.
- Keep the last three successful project recovery backups off Aorus and retain the pre-change archive until its change is verified.
- Add service-consistent MariaDB, Vault, and application-data backups when those workloads are introduced. A VM image does not replace those recovery procedures.

## References

- [Milestone 03 recovery backup and lifecycle procedure](../milestones/03-power-lifecycle-and-host-reliability.md)
- [`backup-aorus-foundation.sh`](https://github.com/cojuny/oblk-infra/blob/main/scripts/backup/backup-aorus-foundation.sh)
- [libvirt `virsh` manual: snapshot commands](https://libvirt.org/manpages/virsh.html#snapshot-commands)
- [QEMU `qemu-img` manual](https://www.qemu.org/docs/master/tools/qemu-img.html)
