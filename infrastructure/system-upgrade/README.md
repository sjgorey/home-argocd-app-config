# K3s upgrades with System Upgrade Controller

Manually deployed using the official upstream manifests, not a Helm chart.
ArgoCD is not required or enabled by this setup. The controller and upgrade
Plan are separate so installing the controller does not start an upgrade.
No ArgoCD Application is added to the infrastructure app-of-apps.

## Observed cluster and upgrade path

The `homelab` context has three Ready Linux/amd64 servers with embedded etcd.
After the completed 2026-10-07 maintenance stages, all run `v1.36.5+k3s1`:

- `dell-192-168-1-7`
- `hp-192-168-1-6`
- `thinkpad-192-168-1-5`

There are no agent nodes, so only a server Plan is installed. If agents are
added, create a separate agent Plan with a `prepare` step waiting for
`k3s-server`, as described in the official K3s upgrade guide.

The K3s channel service reported these targets when checked:

| Stage | Version |
|-------|---------|
| First patch within the existing minor | `v1.33.13+k3s2` |
| Next minor | `v1.34.12+k3s1` |
| Next minor | `v1.35.9+k3s1` |
| Next minor | `v1.36.5+k3s1` |
| Stable channel at time of inspection | `v1.36.5+k3s1` |

These are available versions, not a certification of add-on compatibility.
Do not skip Kubernetes minor versions. Complete and validate each stage on
all nodes before changing the Plan's version. The Plan deliberately uses a
pinned `version`, not the moving `stable` channel.

### Storage and ingress compatibility review

The official Longhorn 1.13.0 installation requirements specify Kubernetes
**1.34 or newer**; the cluster now meets this prerequisite on K3s 1.35.9.
Longhorn 1.12.1 documentation/release notes have conflicting requirements:
some state Kubernetes **1.25 or newer**, while its release notes also reference
a minimum-version correction to **1.34**. More importantly, the intervening
Longhorn 1.11.3 release explicitly requires Kubernetes **1.34 or newer** due
to CSI external provisioner 6.3.0. Stop the storage-first sequence at 1.10.2
on Kubernetes 1.33; upgrade K3s to 1.34 before proceeding to 1.11.3.

Longhorn supports only sequential minor upgrades, and successful upgrades
cannot be downgraded. Start by updating 1.6.0 to 1.6.4, then progress through
1.7, 1.8, 1.9 and 1.10 using reviewed patch releases. Upgrade Kubernetes
to at least 1.34 before the 1.11.3 and subsequent storage stages. At every
stage review that release's prerequisites, upgrade managers and volume
engines as required, and wait for healthy volumes and replicas before
continuing. System Upgrade Controller is for K3s node upgrades; it does not
replace Longhorn's documented manager/engine upgrade process.

Inspection found no Longhorn Helm release: the repository contains rendered
1.6.0 chart manifests. Do not run a fresh Helm install over these existing
resources without an explicit migration plan.

Current Traefik arguments enable `kubernetescrd` and `kubernetesingress`,
not the renamed ingress-nginx migration provider, and there are no
HelmChartConfig resources in kube-system. The provider rename mentioned in
the K3s release notes therefore does not appear applicable to the live
configuration; other bundled component changes still require review.

All 20 attached Longhorn volumes have completed backup records dated
2026-10-05. Six failed backup records also exist, so these records do not
establish restoreability. The backup store occupies approximately 54 GiB
on Dell and should have an independent verified copy before storage
upgrades. The off-node etcd snapshot and token are not a PVC-data backup.

## Installation

Run from the repository root:

```bash
kubectl --context homelab apply -k infrastructure/system-upgrade/controller
kubectl --context homelab wait --for=condition=Established \
  crd/plans.upgrade.cattle.io --timeout=60s
kubectl --context homelab -n system-upgrade rollout status \
  deployment/system-upgrade-controller --timeout=180s
kubectl --context homelab apply -f infrastructure/system-upgrade/plans/k3s-server.yaml
```

The controller is pinned to `v0.20.2`. Unmodified `crd.yaml` and
`system-upgrade-controller.yaml` release assets are vendored in `controller/`
so deployment does not depend on Kustomize fetching remote resources.
Download replacements from the pinned upstream release when updating the
controller, then review the local patch against the new defaults.
Its upstream default drain image uses
kubectl 1.30; the Kustomize patch uses `rancher/kubectl:v1.33.13` to stay within
supported client/server version skew for this cluster. Update this image as
you progress through minor versions, keeping it within one minor of the API
servers. A changed controller ConfigMap requires restarting the Deployment:

```bash
kubectl --context homelab -n system-upgrade rollout restart \
  deployment/system-upgrade-controller
kubectl --context homelab -n system-upgrade rollout status \
  deployment/system-upgrade-controller --timeout=180s
```

Installing the Plan is inactive **only while no nodes have
`upgrade.homelab/approved=true`**. Reapplying or changing a Plan with approved
nodes can start upgrade jobs immediately.
With no approved nodes, the controller can report the Plan as `Complete=True`
because there is nothing to do. This does not mean any node was upgraded;
check node versions and Jobs.

## Before approving a node

- Take a fresh etcd snapshot on a server with
  `sudo k3s etcd-snapshot save --name pre-system-upgrade`.
  Verify it with `sudo k3s etcd-snapshot ls` and copy it off-cluster.
  Securely back up the matching server token and K3s configuration too;
  do not commit these to Git. An etcd snapshot does not back up PVC data.
- Verify recent, recoverable application/Longhorn backups. The current
  Longhorn backup target is on the Dell server, so it is not an independent
  off-cluster disaster-recovery copy.
- Review Longhorn compatibility and its supported upgrade path before
  approving a K3s upgrade. Installed Longhorn is now `v1.12.1`; healthy
  attached volumes alone do not establish compatibility with newer
  Kubernetes versions.
- Review K3s release notes for every hop, including bundled components.
  `v1.33.13+k3s2` includes Traefik chart v40 with a breaking provider rename
  for ingress-nginx migration. The original inspection found Traefik
  3.5.1/chart 37.1.1; the 1.34 target bundles Traefik 3.7.13. Before the
  1.35 upgrade, all three servers were verified to use cgroup v2 and none
  contained Kubernetes 1.35's removed `--pod-infra-container-image` kubelet
  option.
- Check all three servers are Ready, etcd is healthy, storage replicas are
  healthy, and remaining nodes have capacity for evicted workloads.
  Single-replica applications can experience downtime during drain.
- Review pods using `emptyDir` before approving each node. On 2026-10-07,
  deletion of reviewed disposable temporary data was approved and the Plan
  uses `drain.deleteEmptydirData: true`. This authorizes deleting `emptyDir`
  data, not PVC data. Do not assume every workload's temporary data is
  disposable; resolve unsafe blockers before approval.

The Plan uses eviction, preserving PodDisruptionBudgets, and does not force
deletion of unmanaged pods. Longhorn's current drain policy is
`block-for-eviction-if-contains-last-replica`; do not bypass its protection to
get an upgrade through. Drain times out after 15 minutes; the entire Job has
a 30-minute deadline.

## Controlled rollout

On 2026-10-07, SUC completed the Dell, HP and ThinkPad server upgrades through
`v1.33.13+k3s2`, `v1.34.12+k3s1` and `v1.35.9+k3s1` and `v1.36.5+k3s1`, one node at a time at each stage.
All three are Ready and schedulable,
their local API readiness checks passed, attached Longhorn volumes recovered
to healthy, and enabled Deployments were available. Approval labels were
removed after each upgrade. Prometheus and Loki replicas needed rebuild
time after node drains; during the 1.35 stage four Prometheus-related volumes
temporarily degraded after the HP drain and recovered through normal replica
rebuilds before ThinkPad was approved. The rollout waited for storage recovery
before proceeding or declaring the stage healthy. The backup target is available.
Paperless and Firefly stacks remain stopped for maintenance alongside the
previously selected 11 Deployments. After meeting the cluster-wide 1.34
prerequisite, Longhorn managers, CSI components and all 21 volume engine
images upgraded through 1.11.3 to 1.12.1 with attached volumes healthy.
The 1.35 stage used drain image `rancher/kubectl:v1.34.9`; the 1.36 stage
used `rancher/kubectl:v1.35.6`, both within supported client/server skew.
Before the 1.36 stage, the K3s 1.36 metric renames were reviewed; no custom
Prometheus rules use either renamed metric. The built-in Traefik arguments
were also confirmed not to use the ingress-nginx migration provider. A fresh
pre-upgrade etcd snapshot and its matching token were copied off-node and
checksum-verified on the desktop before approval.

ThinkPad's 1.34 drain was blocked by the stopped Paperless Redis volume:
an orphaned snapshot-controller attachment ticket kept its engine attached,
so Longhorn correctly retained the instance-manager PDB. After confirming
there were no Paperless pods, no Kubernetes VolumeAttachment, no matching
Snapshot CR and no active backups, the stale ticket was saved and removed.
Longhorn detached the volume normally and SUC completed without bypassing
the PDB. For similar blockers, inspect attachment tickets and their owning
resources first; do not blindly clear `spec.nodeID`, remove live tickets,
delete an instance manager or disable eviction protection.

Approve exactly one server initially; do not label all nodes at once:

```bash
kubectl --context homelab label node dell-192-168-1-7 \
  upgrade.homelab/approved=true
kubectl --context homelab -n system-upgrade get plans,jobs,pods
kubectl --context homelab get nodes -o wide
```

The approval label starts the upgrade; it is not a dry run. Inspect the Plan's
conditions and Job logs. Verify the node reports the target version and is
Ready and uncordoned, then check etcd, application health, ingress and Longhorn
replicas before approving the next server. Remove approval from the completed
node before moving on:

```bash
kubectl --context homelab label node dell-192-168-1-7 upgrade.homelab/approved-
kubectl --context homelab label node hp-192-168-1-6 upgrade.homelab/approved=true
```

Repeat the checks and approval removal for HP, then ThinkPad.
`concurrency: 1` limits simultaneous jobs, and `postCompleteDelay: 5m` adds
settling time. Neither verifies application health nor guarantees etcd quorum;
manual health checks between approvals remain required.

For the next minor version, first remove approval labels from all three
nodes, update the pinned version and compatible drain image, apply them,
then repeat the backup, review and one-node-at-a-time approval process.

## Pausing and troubleshooting

Remove approval labels to prevent new jobs for those nodes. This does not
cancel an already running Job. To stop the controller scheduling new jobs:

```bash
kubectl --context homelab -n system-upgrade scale \
  deployment/system-upgrade-controller --replicas=0
```

Existing jobs continue even with the controller stopped. Inspect them before
intervening; deleting a privileged upgrade Job mid-upgrade can leave a node
inconsistent. Failed drains/upgrades can leave nodes cordoned. Investigate
Job logs and node health before manually uncordoning. Reinstalling the
controller manifests can restore its replica count.

There is no automatic rollback. K3s rollback is a separate recovery
procedure, potentially requiring the pre-upgrade datastore snapshot and
matching token. Do not try to roll back simply by lowering the Plan version.

## References

- [K3s automated upgrades](https://docs.k3s.io/upgrades/automated)
- [K3s rollback](https://docs.k3s.io/upgrades/roll-back)
- [K3s etcd snapshots](https://docs.k3s.io/cli/etcd-snapshot)
- [System Upgrade Controller v0.20.2](https://github.com/rancher/system-upgrade-controller/releases/tag/v0.20.2)
- [First-hop K3s release notes](https://github.com/k3s-io/k3s/releases/tag/v1.33.13%2Bk3s2)
- [K3s release channels](https://update.k3s.io/v1-release/channels)
- [Longhorn 1.12.1 installation requirements](https://longhorn.io/docs/1.12.1/deploy/install/)
- [Longhorn 1.13.0 installation requirements](https://longhorn.io/docs/1.13.0/deploy/install/)
- [Longhorn upgrade path enforcement](https://longhorn.io/docs/1.13.0/deploy/upgrade/)
