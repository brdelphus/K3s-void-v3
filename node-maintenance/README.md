# Node disk maintenance for Void Linux nodes

Weekly, node-local disk cleanup for the Void Linux k3s nodes (no cron daemon on
the host — it runs as a Kubernetes CronJob instead).

- namespace `node-maintenance` (Pod Security `privileged`) with ServiceAccount `node-cleanup`
- ConfigMap `cleanup-script` holds `cleanup.sh`
- one CronJob per node (`node-disk-cleanup-<hostname>`), Sunday 03:00,
  `nodeSelector` on `kubernetes.io/hostname`

Each run only cleans the node when `/` is at or above `THRESHOLD` (default 70%):

1. `k3s crictl rmi --prune` — unused container images
2. `xbps-remove -O` — xbps cache; `xbps-remove -y -o` — orphan packages
3. `vkpurge rm all` — old kernels (Void equivalent of apt autoremove old kernels)
4. rotated logs (`*.gz`, `*.1`, `*.2`, `*.old`) under `/var/log` (rsyslog + logrotate, no journald)
5. `/tmp` files older than 7 days
6. old k3s `data/*` binary dirs (keeps `current`, `previous`, `cni`)

All host commands run through `nsenter -t 1` (hostPID + privileged), and the
script refuses to run unless `/host/etc/os-release` is Void — the same
host-mount guard used in `../upgrade/README.md`.

## Why one CronJob per node

A single CronJob with `completions: 4` + `topologySpreadConstraints` does not
guarantee one pod per node: the pods finish in ~1s, the scheduler ignores
terminal pods when counting spread, and in practice two pods land on one node
while another node is never visited. Per-node CronJobs with a `nodeSelector`
are deterministic.

## Resource requests

The A1.Flex nodes run close to their CPU requests (a master sits at
985m/1000m). Keep `requests.cpu` at 10m — a 50m request stays Pending with
"Insufficient cpu".

## Usage

```bash
kubectl apply -f node-disk-cleanup.yaml
kubectl -n node-maintenance get cronjobs

# Run one node now (the threshold still applies):
kubectl -n node-maintenance create job --from=cronjob/node-disk-cleanup-rmaster-01 manual-rmaster-01
kubectl -n node-maintenance logs job/manual-rmaster-01
```

To exercise the full cleanup path on a single node, apply a Job from the same
template with `env: [{name: THRESHOLD, value: "0"}]` and the `nodeSelector` for
that node.

## Files

| File | Purpose |
|---|---|
| `node-disk-cleanup.yaml` | namespace, ServiceAccount, cleanup-script ConfigMap, one CronJob per node |
