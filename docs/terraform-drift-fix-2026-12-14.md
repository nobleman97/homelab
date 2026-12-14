# Terraform drift after the 2026-12-11 rebuild — fix plan

**Status: config fixed, plan verified (`0 to add, 3 to change, 0 to destroy`), apply not yet run.**
Validated 2026-12-14 with Telmate/proxmox `3.0.2-rc07` against the S3 state
(`homelab/proxmox/terraform.tfstate`).

## The dangerous part

The old plan said:

```
# module.vms["control_plane"].proxmox_vm_qemu.vm must be replaced
```

The three forcing attributes were `clone`, `full_clone` and `tpm_state`. All three are
**create-time attributes that the provider cannot read back from the Proxmox API**, so
they are empty in the state of an imported VM even though the VM really was cloned and
really has a TPM:

```
$ qm config 102 | grep -E 'scsi1|tpmstate0'
scsi1     = local-lvm:vm-102-disk-0,discard=on,format=raw,replicate=0,size=25G
tpmstate0 = local-lvm:vm-102-disk-1,size=4M,version=v2.0
```

Applying that plan would have destroyed and re-created `k8s-control-plane-01` — the same
class of event as 2026-12-11. **Do not apply a plan that contains `must be replaced` for
these VMs.**

## What each diff line actually was

| Diff in the old plan | Cause | Fix |
|---|---|---|
| `must be replaced` (`clone`, `full_clone`, `tpm_state`) | VM was rebuilt by hand and `terraform import`ed, so create-only attrs are empty in state | `lifecycle { ignore_changes = [clone, full_clone, tpm_state] }` in `modules/k8s-vm/main.tf` |
| `cores 0 -> 4`, `sockets 0 -> 1`, `- cpu { cores = 4 ... }` | Imported state stores CPU in the **`cpu` block** and leaves the deprecated top-level `cores`/`sockets` at 0; config used the deprecated form | Config migrated to `cpu { cores, sockets, type = "host" }` (same values the API already has: all VMs are `cpu=host`) |
| `numa`, `qemu_os`, `vcpus` → null | Deprecated attributes dropped by the provider schema | Gone with the `cpu` migration |
| `target_node` added, `target_nodes ["david"]` removed | Import populated `target_nodes`; config uses `target_node` | One-time normalization on the next apply; same host (`david`), not a migration |
| `+ tpm_state`, `- smbios { uuid }` | Replacement artefacts only | Gone once replacement is suppressed |
| `macaddr -> (known after apply)` | Replacement artefact (provider regenerates it when replacing) | Gone; MAC stays `bc:24:11:8f:3a:63` |
| `define_connection_info false -> true` | Provider default; imported VM has `false` | Set `define_connection_info = false` explicitly (nothing here uses `provisioner`/remote-exec) |
| `tags` order changed | Cosmetic string reorder | No action |
| `scsi1 size "25G" -> "40G"` | **Real drift**: the rebuilt control-plane disk is 25G, `terraform.tfvars` still said 40G | `disk_size = "25G"` (matches reality; 5.6G used of 25G) |
| `Warning: Resource (david/qemu/101) was deleted outside Terraform` (`worker_node_3`) | VM 101 was deleted after worker-3 left the cluster | Key already commented out of `tfvars`; state entry removed with `terraform state rm` |
| `vm_ips` loses `worker_node_3` | Output follows the state | Expected |

## Changes made

`terraform/modules/k8s-vm/main.tf`

- `lifecycle { ignore_changes = [clone, full_clone, tpm_state] }` — keeps an imported VM
  adopted in place. New VMs still get cloned and still get a TPM, because `ignore_changes`
  only applies to objects already in state.
- `cpu { cores = var.cores, sockets = 1, type = "host" }` replaces the deprecated
  `cores`/`sockets` arguments (removes the provider's deprecation warnings too).
- `define_connection_info = false`.
- `automatic_reboot = false` — a `terraform apply` must never reboot a node by itself;
  worker-2 is the only schedulable node and hosts every pod and volume. If a change needs
  a reboot, the provider flags `reboot_required` and we do it deliberately.

`terraform/proxmox/terraform.tfvars`

- `control_plane.disk_size` `"40G"` → `"25G"`, with a comment explaining the rebuild.
- `worker_node_3` already commented out (VM 101 deleted).

State

- `terraform state rm 'module.vms["worker_node_3"].proxmox_vm_qemu.vm'` (VM no longer
  exists; without it every plan also emits a drift warning).

## Verified plan (current)

```
Plan: 0 to add, 3 to change, 0 to destroy.
```

The three remaining in-place updates only:

- add client-side defaults to the imported control-plane state (`additional_wait`,
  `agent_timeout`, `clone_wait`, `skip_ipv4/6`, `automatic_reboot`),
- normalize `target_node`/`target_nodes` on the control plane (same node),
- replace legacy `cores` with the equivalent `cpu` block on worker-1/worker-2
  (`3`/`3` cores, 1 socket, `type=host` — identical to the live VM config),
- `define_connection_info true → false`, `automatic_reboot true → false` on both workers.

None of these change a VM's effective hardware, and `automatic_reboot = false` means
nothing reboots even if one did. No `forces replacement` / `must be replaced` lines.

## Completing the fix

AWS credentials: the `default` and `bridge` profiles are expired (`InvalidClientTokenId`);
`lab` works. The Proxmox token comes from `TF_VAR_proxmox_api_token_secret`.

```bash
cd terraform/proxmox
export AWS_PROFILE=lab
terraform plan -out=tfplan        # expect: 0 add, 3 change, 0 destroy, no replacements
terraform apply tfplan
```

Verify afterwards:

```bash
# Proxmox side: nothing changed physically
curl .../nodes/david/qemu/102/config | jq '.data | {cores, sockets, cpu, scsi1, net0}'
# expect cores=4 sockets=1 cpu=host scsi1=...size=25G net0 virtio=BC:24:11:8F:3A:63

# VM did not reboot
ssh debian@192.168.100.25 uptime

# Cluster unaffected
KUBECONFIG=/tmp/kubeconfig-test kubectl get nodes    # 3 nodes, worker-2 Ready

# Idempotent
terraform plan        # expect: No changes
```

If `terraform apply` instead reports `reboot_required = true` on any VM, stop and inspect
before rebooting — worker-2 hosts the only Longhorn replica of every volume.

## Deliberately *not* done

- **Growing the control-plane disk back to 40G.** 25G is plenty (5.6G used, 18G free) and
  growing a live root disk is a separate operation: Proxmox disk resize →
  `growpart /dev/sda 1` → `resize2fs /dev/sda1`, then set `disk_size = "40G"`. Do it as a
  planned change, never as a side effect of an unrelated apply.
- **Re-creating `worker_node_3`.** Its tfvars key is commented out and the cluster runs
  three nodes. Uncomment and apply only if worker-3 is wanted back.
- **Changing the cloud-init/`sshkeys` handling.** `ciupgrade = true` still regenerates the
  cloud-init drive on each apply; harmless, but it is why "cloud-init" shows up in diffs.
