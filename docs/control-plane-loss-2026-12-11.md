# Control plane loss and rebuild (2026-12-11 → in progress)

**Status:** mostly recovered. k3s, Longhorn, CNPG, `master-db`, Authentik, the Cloudflare tunnel, monitoring (Grafana history restored) and Jellyfin + Sonarr/Radarr/Prowlarr/qBittorrent (all data restored) are back. ArgoCD is still not installed and the old VMSingle/VictoriaLogs data has not been rescued. Longhorn now keeps **one replica per volume** (see below).

## What happened

| When (2026-12-11) | Event |
|---|---|
| 16:30 | A `terraform apply` (user `terraform-prov`) created a blank 40G disk `vm-102-disk-2` on VM 102 (`k8s-control-plane-01`, Proxmox host `proxmox`) and detached the original OS disk as `unused0`. Why Terraform re-created the disk is unconfirmed; the `scsi1` definition in `modules/k8s-vm` probably no longer matched the VM. |
| 16:35 | Terraform rebooted the VM. |
| 16:53 | `qm set 102 -delete unused0` (as `root@pam`) removed `vm-102-disk-0`, the original OS disk, from the thin pool. |
| after | VM looped on "No bootable device": boot order is `scsi1`, which only had blank disks. |

There were no vzdump backups, snapshots or other copies of VM 102, so the k3s datastore (all API objects, the cluster CA and tokens) was lost. Worker VMs and their disks were unaffected.

## Diagnosis notes

- VM 102 and worker-1 (VM 103) had identical Proxmox config (boot order, machine, controller, cloud-init). The only difference was the boot disk: `vm-103-disk-0` (created March, GPT with root/EFI/BIOS-boot partitions) vs `vm-102-disk-2` (created 16:30, no partition table, 0% used).
- `lvs` creation times and `/var/log/pve/tasks/index` (task UPIDs on the Proxmox host) gave the timeline above.

## Recovery performed

1. VM 102 re-provisioned from `debian-12-template-server`, k3s reinstalled (now **v1.37.3+k3s1**), workers re-joined as `k3s-worker-1..3`. Control plane node name is `k8s-control-plane-01`.
2. **Longhorn 1.11.2** reinstalled with `k8s/charts/values/longhorn/values.yaml`. The old disks on the workers were re-adopted (same disk UUIDs) and every replica directory under `/var/lib/longhorn/replicas/` was untouched. Scheduling disabled on the control-plane node. `longhorn-delete`/`longhorn-retain` StorageClasses applied.
3. **Old Longhorn volumes mapped** (read from each replica's `volume.meta`; see table below). They are not registered with Longhorn yet.
4. **`master-db` rescued at file level**: the 7Gi replica (`pvc-b4f12dbd…`) was copied on k3s-worker-1, mounted read-only, and a throwaway PostgreSQL 18.6 pod ran crash recovery on a writable copy and `pg_dump`ed `authentik` (303 MB, 212 tables). The volume was newer than the last S3 archive (~14:10 UTC) by ~80 minutes.
5. **CNPG operator** (chart `cnpg/cloudnative-pg` 0.30.0) installed **without cert-manager and without the barman-cloud plugin**. New `master-db` from `k8s/manifest/cnpg/cluster-initdb.yaml` (fresh `initdb`, database/owner `authentik`, archiving and backups off), then `pg_restore` of the dump: 4 users, 3 apps, 3 providers, 4 groups.
6. **Authentik 2026.2.3** reinstalled (`helm upgrade --install … -n apps`). "No migrations to apply"; health endpoints return 200.
7. **cloudflared** DaemonSet applied directly from `k8s/manifest/cloudflared/cloudflared.yaml` into ns `cloudflare` (ArgoCD not installed yet). 4 tunnel connections registered for `homelab-2`; `auth.osose.xyz` serves Authentik.
8. **Monitoring installed with plain Helm (no ArgoCD)**, same chart versions and values files the Argo apps used, into ns `monitoring`: `monitoring` (victoria-metrics-k8s-stack 0.79.1), `victoria-logs` (victoria-logs-single 0.13.9), `fluent-bit` (0.57.9), plus `k8s/manifest/monitoring/alertmanager-routes.yaml`. 25 scrape targets up / 0 down, 2.7k log lines in VictoriaLogs within minutes, grafana.osose.xyz answers. New **empty** volumes: Grafana 2Gi, VMSingle 20Gi, VictoriaLogs 3Gi (the old ones remain unadopted on the workers). Since ArgoCD is not installed these releases are now hand-managed: upgrade with `helm upgrade` using the values dirs; if ArgoCD is adopted later it must take them over.
9. Node housekeeping restored: `k3s-worker-2` labelled `use=monitoring`; control plane cordoned and tainted `reserved=true:PreferNoSchedule`.

## Secrets recreated

| Secret (ns) | How |
|---|---|
| `cert-pem-file-secret` (cloudflare) | from `env/cfd_cert.pem` |
| `cloudflared-credentials` (cloudflare) | env file was for the deleted old tunnel; fetched `homelab-2` credentials via the Cloudflare API using the token in the origin cert. Cloudflare tunnel-token fields: `t` = tunnel ID, `s` = secret |
| `authentik` (apps) | **new** `AUTHENTIK_SECRET_KEY` (old one lost: existing sessions and any encrypted fields will not decrypt) and a new DB password |
| `authentik-db-creds` (database) | basic-auth secret used by CNPG `initdb` for role `authentik` |
| `grafana-admin` (monitoring) | new generated password |
| `grafana-oidc-secret` (monitoring) | client ID/secret read from the restored Authentik DB (provider for app `grafana`) |
| `alertmanager-config` (monitoring) | **minimal**: everything routes to a null receiver, so no notifications. Add real receivers when wanted |

Still to create: `authentik-outpost-token` and ArgoCD's `oidc.authentik.clientSecret` (from the restored Authentik DB), `s3-creds` (only needed once archiving is re-enabled).

## Old Longhorn volumes (replica data still on the workers)

Likely-app column is inferred from size and manifests, not confirmed.

| Volume (pvc-…) | Size | Used | Nodes | Likely app |
|---|---|---|---|---|
| 12b74956 | 2Gi | 838M | .26, .27 | Grafana |
| 51b184ff | 20Gi | 9.9G | .26, .27 | VMSingle |
| b4f12dbd | 7Gi | 1.1G | .26, .27 | `master-db` (**rescued**) |
| dc98caed | 3Gi | 856M | .26, .27 | VictoriaLogs |
| aeea1abe | 20Gi | ~4G | .27 (two replicas) | old 20Gi `master-db` |
| e43a69bd | 10Gi | 3.3G | .27 only | unknown |
| a4fa128c | 30Gi | 22G | .28 only | Jellyfin |
| e525c9f1 | 3Gi | 521M | .28 only | Jellyfin |
| 1c54ce25, a545523a, b651499b, d9e137b1 | 500Mi each | 68–175M | .28 only | sonarr/radarr/prowlarr/qbittorrent config |

Do **not** delete `/var/lib/longhorn` on any worker until the matching new volume has been verified in use. The `master-db` rescue copies on k3s-worker-1 (`/root/rescue/`, `/mnt/rescue-db`) were deleted on 2026-12-12 after the dumps there were confirmed byte-identical (sha256) to `~/Documents/backups/master-db-rescue-2026-12-12/` (contains password hashes; keep out of git).

### Data rescued 2026-12-12

Each orphaned replica directory was exposed read-only with the Longhorn engine pod
(`launch-simple-longhorn`, ns `rescue`, pinned to the node holding the data) and copied
into a freshly provisioned PVC with `cp -a` from a privileged pod; the copies were verified
by file counts/sizes and, for the config volumes, by reading each app's `config.xml`.

| Old volume (pvc-…) | App | Copied | New PVC (`jellyfin` ns) |
|---|---|---|---|
| a4fa128c | Jellyfin media | 20.7G (movies 3.2G, tv 16.4G, downloads 1.1G) | `jellyfin-media` (28Gi, was 30Gi) |
| e525c9f1 | Jellyfin config | 106M | `jellyfin-config` (3Gi) |
| 1c54ce25 | Radarr | 60M | `radarr-config` (500Mi) |
| b651499b | Sonarr | 61M | `sonarr-config` (500Mi) |
| a545523a | Prowlarr | 17.5M | `prowlarr-config` (500Mi) |
| d9e137b1 | qBittorrent | 8.7M | `qbittorrent-config` (500Mi) |
| 12b74956 | Grafana | 276M (incl. `grafana.db`, 7.3M) | `monitoring-grafana` (copied in place) |

Notes:

- The app ↔ volume mapping was confirmed by mounting each replica and reading
  `<InstanceName>` from `config.xml`, not inferred from size.
- The new media PVC is 28Gi because worker budgets could not fit 30Gi with the 30% disk
  reserve; it holds the same 20.7G of data. Use `allowVolumeExpansion` later if needed.
- The media replica was first placed on `k3s-worker-1`, then migrated to `k3s-worker-2`
  on 2026-12-12 (temporarily 2 replicas → rebuild → delete the old replica) to free
  worker-1. The volume still attaches on worker-1, where the Jellyfin/qBittorrent/Sonarr/
  Radarr pods run, and reads its replica over the network.
- Grafana: the deployment was scaled to 0, the old `grafana.db` was copied over the new
  volume's contents, then the deployment was scaled back to 1. The restored DB kept the
  old `admin` password hash, so the admin password was reset to the value in the
  `grafana-admin` secret (`grafana cli admin-reset-admin-password`). All dashboards
  (including the custom "Java" folder) are back.

### Longhorn replication policy (changed 2026-12-12)

To conserve disk, **every Longhorn volume now has `numberOfReplicas: 1`** (no replication),
and both StorageClasses in `k8s/manifest/storage-classes.yaml` were changed from `"2"` to
`"1"`. Longhorn does not shrink an existing volume on its own, so the surplus replica
objects (master-db, VMSingle, VictoriaLogs, Grafana) were deleted manually; all volumes
then reported one replica and `healthy`. This trades redundancy for space: a node/disk loss
now means data loss. `storage-over-provisioning-percentage` was temporarily raised to 150
while the 28Gi media replica was scheduled, then set back to 100.

### worker-3 removed from the cluster (2026-12-12)

After every volume on it had been rescued and verified, `k3s-worker-3` was taken out of the
cluster:

1. All orphaned replica directories under `/var/lib/longhorn/replicas/` were deleted
   (media, Jellyfin config, and the four *arr/qBittorrent config volumes).
2. `k3s-agent` was stopped and disabled, the `Node` object and the Longhorn `Node` were
   deleted, and stale pods were force-deleted so the Deployments rescheduled on
   worker-1/worker-2. The node was rebooted to kill the surviving container shims; it now
   runs no Kubernetes processes and no kubelet mounts.
3. The VM stays powered on (89G disk: ~20G used, 65G free), empty and ready to re-join or
   be repurposed. Re-join with `ansible/playbooks/join-k3s-worker.yml`, then re-enable
   Longhorn scheduling for the node.

The old, unrescued VMSingle/VictoriaLogs replicas and the superseded 20Gi `master-db` copy
were also deleted from worker-1/worker-2, so the "data still on the workers" table above is
now historical: those directories no longer exist.



## Remaining work

- Install ArgoCD (Helm release `argo`) only if wanted; the monitoring releases are hand-managed until then.
- Create the remaining secrets above; rotate the `homelab-2` tunnel secret if desired (it was printed once in a Claude session during recovery).
- `k3s-worker-3` (VM 101) was deleted from Proxmox after leaving the cluster; its Terraform state entry was removed on 2026-12-14. Re-creating it is a fresh clone (uncomment the `worker_node_3` key in `terraform.tfvars`), not a re-join — there is no data to recover.
- Image content store on `k3s-worker-2` was found corrupt on 2026-12-13: the `jellyfin:12.4` image record pointed at layer blobs that had been deleted, while the unpacked snapshots remained, so every `pull` reported "already up to date" and Jellyfin died with `exec /jellyfin/jellyfin: exec format error` (`/jellyfin/jellyfin` was 0 bytes). Fix: remove the image + its content metadata so GC drops the stale snapshots, then `ctr -n k8s.io images pull --platform linux/amd64 jellyfin/jellyfin:12.4` (716 MiB re-downloaded). Only this image was affected; all other images on both workers validated layer-by-layer.
- ~~Resolve Terraform disk drift (boot disk is now 25G, `terraform.tfvars` says 40G) with a clean `terraform plan` **before** any apply.~~ **Done 2026-12-14:** the module now ignores `clone`/`full_clone`/`tpm_state` (they are unreadable create-time attributes, so an imported VM always planned a replacement), the CPU config uses the non-deprecated `cpu` block, and `disk_size` matches the rebuilt 25G disk. Verified plan: `0 to add, 3 to change, 0 to destroy`. See `docs/terraform-drift-fix-2026-12-14.md`. The static Ansible inventory still lists `k3s-worker-3`.
- 2026-12-13 state: `k3s-worker-1` and the control plane are cordoned, so everything (including `master-db`) runs on `k3s-worker-2`. `master-db` was moved there (pod + 964 MB Longhorn replica rebuilt onto worker-2) and its affinity now prefers worker-2. `worker-1` now holds **no Longhorn replicas at all** (the VMSingle replica was rebuilt onto worker-2 too): 0 GiB scheduled, 12G used / 73G free, container images and journal only. VictoriaLogs is scaled to 0 (3Gi volume detached) and `fluent-bit` is suspended via an unsatisfiable `nodeSelector`, so no logs are collected at all; nothing is written to Longhorn for logging. The media stack (sonarr/radarr/prowlarr/qBittorrent) is deliberately scaled to 0, and Authentik (`apps` ns) is at 0 replicas.
- **VMSingle shrunk 20Gi → 10Gi** (2026-12-13) because worker-2 was over its replica budget. It is a `VMSingle` CR (`monitoring-victoria-metrics-k8s-stack`) reconciled by the victoria-metrics operator, so scaling its Deployment is undone within seconds — patch the CR instead (`spec.replicaCount`, `spec.storage.resources.requests.storage`). Longhorn cannot shrink, so the data (59.9M) was copied into a fresh 10Gi volume and the old 20Gi PV/volume deleted.
- **`storage-reserved-percentage-for-default-disk` is now 15%** (was 30%). Changing the setting alone did *not* update the Longhorn `Node` disk specs, so `spec.disks[].storageReserved` was patched directly to 15% of `storageMaximum` on worker-1/worker-2.
- **`StorageClass.parameters` is immutable.** The earlier manifest change to `numberOfReplicas: "1"` had never taken effect, because `kubectl apply` cannot modify parameters — the live classes still asked for 2 replicas, and the VMSingle replacement volume came up wanting 2. The classes were deleted and re-created from `k8s/manifest/storage-classes.yaml` (existing PVs are unaffected; verified afterwards that a new claim gets exactly 1 replica). If a future volume reports `spec.numberOfReplicas: 2`, the class was recreated from an old manifest or reverted.
- Re-enable backups. Today `master-db` has none: no WAL archiving, no scheduled backup. Take a manual `pg_dump` in the meantime. Note that with single-replica Longhorn there is no replica to fall back on.

## Prevention

- Snapshot or vzdump the VM before any `terraform apply` that touches disks.
- `lifecycle { ignore_changes = [clone, full_clone, tpm_state] }` is now on the VM module (2026-12-14) so imported VMs are not offered for replacement; `automatic_reboot = false` keeps an apply from rebooting a node. Treat any `must be replaced` line in a plan as a stop sign, not as something to approve.
- Never `qm set … -delete unusedN` before confirming the replacement disk boots.
- Back up the k3s datastore (`k3s etcd-snapshot` or a copy of `/var/lib/rancher/k3s/server/db` and the token) off the VM.
- Keep `env/` backed up (it was missing from the checkout at the start of the incident) and record the Authentik secret key in a password manager.
