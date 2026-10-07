# Manual Longhorn upgrade overlays

ArgoCD remains disabled. Apply exactly one reviewed version from the repository
root, then complete the volume-engine upgrades and health checks before moving
to the next minor:

```bash
kubectl --context homelab apply -k infrastructure/longhorn/upgrades/v1.12.1
```

Each `upstream.yaml` is the unmodified official release manifest from
`https://raw.githubusercontent.com/longhorn/longhorn/<version>/deploy/longhorn.yaml`.
The Kustomize overlays preserve manager/UI/driver resource limits, AMD64
selectors and existing storage-class defaults.

Manager CPU requests are temporarily 200m, explicitly approved to accommodate
old and new instance managers during upgrades. The original request is 500m;
restore it after checking node capacity and instance-manager cleanup.

The 1.7.3 overlay preserves `disable-revision-counter: false` and uses the
official `longhorn-share-manager:v1.7.3-hotfix-1` image in both the manager
command and pre-pull container. This avoids the documented non-root RWX
permission regression in the unpatched 1.7.3 image.

## Maintenance state

Longhorn 1.8.2 includes the RWX permission fix without a separate hotfix.
The 1.8 upgrade migrates the removed global backup settings to
`BackupTarget/default`. Its URL remains
`nfs://192.168.1.7:/mnt/longhorn-backups/`, with a five-minute poll interval;
the target reported available after the upgrade. This is a connectivity
check, not a new backup or restore test.

On 2026-10-06, manager/components progressed from 1.6.0 through 1.6.4 to
1.7.3, 1.8.2, 1.9.2 and then 1.10.2. On 2026-10-07, after all three K3s
servers reached `v1.34.12+k3s1`, managers and CSI components upgraded to
1.11.3, followed by serial volume-engine upgrades with health gates.
The same staged process then completed the 1.12.1 upgrade.
All 21 volume desired/current engine images report 1.12.1, with all five
attached volumes healthy and 16 volumes detached. Detached volume health
is reported as unknown until attached.

The 11 explicitly selected application Deployments, plus the approved
Paperless and Firefly stacks, remain scaled to zero.
Their original replica counts are saved in the session workspace, not Git.
Other enabled Deployments remained available at the final check.

Some active engines still reside in a 1.10.2 instance-manager container.
Updating a volume engine image does not necessarily replace its containing
instance manager. The Unbound RWX share-manager also remains running 1.10.2;
detaching and reattaching its volume is required to pick up the current image.
Do not delete active instance managers or interrupt DNS without a separate
maintenance decision.

The original `../longhorn.yaml` still describes 1.6.0 and must not be reapplied
over the upgraded cluster. These overlays are the deployment source during
the staged migration. Reconcile the older root manifests before any future
ArgoCD adoption.

The 1.9 upgrade migrated `orphan-auto-deletion: true` to
`orphan-resource-auto-deletion: replica-data`, preserving the existing
replica-data cleanup behavior without enabling automatic instance deletion.
The volume CRD stores `v1beta2`; 1.9 no longer serves the deprecated
`v1beta1` API.

Before the 1.10 upgrade, all 22 Longhorn CRDs were verified to store only
`v1beta2`, meeting the API-removal prerequisite. The overlay includes the
official `backing-image-manager:v1.10.2-hotfix-1` fix for proxy-enabled
backing-image uploads. The 1.10 settings migration preserved V1 instance
manager CPU reservations at 12 percent, now represented by the JSON setting
`{"v1":"12","v2":"31"}`. V2 remains disabled.

The 1.11 upgrade migrated `offline-replica-rebuilding` from the per-engine
JSON value `{"v1":"false","v2":"false"}` to the global value `false`,
preserving the disabled behavior. The backup target remains available and
enabled Deployments and StatefulSets were ready after the upgrade. These
checks do not replace a fresh backup or representative restore test.

The 1.12.1 overlay retains all six upstream internal ingress NetworkPolicies.
An additive `longhorn-manager-prometheus` policy permits only the named
Prometheus instance's pods in `monitoring` to reach manager TCP port 9500.
Metrics access from the Prometheus pod to all three managers was verified.
Before this upgrade, Prometheus already had no active Longhorn scrape targets
despite the existing `longhorn-metrics` ServiceMonitor. Connectivity is
working, but scrape discovery still needs separate investigation.

All volumes use the V1 data engine, with no backing images or encrypted
volumes; the 1.12 V2 backing-image removal, legacy linked-clone changes and
encrypted-volume capacity changes do not affect these volumes. V2 remains
disabled. One 1.10.2 instance manager and the Unbound 1.10.2 share-manager
remain active; do not force-delete them to make image versions match.

## Post-upgrade backup and restore validation

On 2026-10-07, `post-upgrade-validation-20261007`, created from the
`weekly-full-backup` CronJob, completed with new completed backups for all five
attached volumes. The 16 detached maintenance volumes were skipped because
`allow-recurring-job-while-volume-detached` remains `false`. Despite its name,
the recurring job uses task `backup` without full-backup parameters; its
name alone does not establish that every data block was re-uploaded.

Paperless Redis was then mounted read-only by a temporary validation pod,
without starting Redis or the application. A new snapshot and an explicitly
`full` backup, `backup-redis-validation-20261007`, completed under Longhorn
1.12.1. That backup was restored through a dedicated StorageClass to a
separate 1 GiB, two-replica test PVC. The restored volume became healthy and
all four regular-file paths and SHA-256 hashes matched the source.
`redis-check-rdb` validated the RDB checksum, and `redis-check-aof` validated
the multipart AOF manifest, base RDB and incremental AOF. The AOF checker
requires writable handles even without repair, so it ran against scratch
copies in the test pod's shared memory, not against either volume.

Both validation pods, the test PVC/volume and dedicated StorageClass were
removed. The original Redis PVC remains Bound and its volume detached with
no attachment tickets. The validation backup and snapshot were retained;
checksums and test manifests are saved in the session workspace, not Git.
All 21 production volumes remained present and attached volumes healthy.

This demonstrates restoreability of one Redis backup, not every application's
recovery procedure or a full-cluster restore.

The current NFS backupstore, including the six fresh backup records, was
subsequently copied to the independent desktop recovery directory
`/home/sgorey/k3s-recovery/post-longhorn1121-2026-10-07/`.
All 49,830 regular files (51,770,196,178 bytes) passed SHA-256 verification.
Source checksum inventories before and after transfer matched, confirming
content and inventory stability. The directory is mode 700 and copied files
are mode 600; a private backup catalog and checksum manifest are included.
The earlier pre-upgrade recovery copy was preserved. Backup and cleanup
CronJobs were temporarily suspended and all three were verified restored
to `suspend: false` afterward.

## References

- [Longhorn 1.7.3 release](https://github.com/longhorn/longhorn/releases/tag/v1.7.3)
- [Longhorn 1.8.2 release](https://github.com/longhorn/longhorn/releases/tag/v1.8.2)
- [Longhorn 1.9.2 release](https://github.com/longhorn/longhorn/releases/tag/v1.9.2)
- [Longhorn 1.10.2 release](https://github.com/longhorn/longhorn/releases/tag/v1.10.2)
- [Longhorn 1.11.3 release](https://github.com/longhorn/longhorn/releases/tag/v1.11.3)
- [Longhorn 1.12.1 release](https://github.com/longhorn/longhorn/releases/tag/v1.12.1)
- [Longhorn internal network policies](https://longhorn.io/docs/1.12.1/important-notes/#internal-network-policies)
- [Archived 1.7.3 important notes](https://github.com/longhorn/website/blob/master/content/docs/archives/1.7.3/important-notes/_index.md)
- [Old instance-manager cleanup](https://longhorn.io/kb/troubleshooting-some-old-instance-manager-pods-are-still-running-after-upgrade/)

## Kubernetes prerequisite

The 1.11.3 release requires Kubernetes 1.34 or newer because it uses CSI
external provisioner 6.3.0. This prerequisite was met before applying the
1.11.3 overlay and retained for the completed 1.12.1 stage. Earlier advice to reach
1.12.1 entirely before upgrading K3s overlooked this intermediate prerequisite.

See [Longhorn 1.11.3 release requirements](https://github.com/longhorn/longhorn/releases/tag/v1.11.3).
