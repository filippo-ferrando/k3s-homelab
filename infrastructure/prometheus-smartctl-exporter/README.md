# prometheus-smartctl-exporter

Exports SMART data of every node's drives to Prometheus: overall health, attributes (temperature, reallocated and pending sectors, power-on hours) and the error log count. It does not export the self-test log.

- **Namespace:** `monitoring`
- **Dashboard:** `infrastructure/kube-prometheus-stack/dashboards/storage/smartctl.yaml`

## Self-tests

The exporter only reads SMART data with `smartctl --json`. It never starts a self-test. Self-tests are scheduled on each host by `smartd`, configured by `ansible/provision/08_smart.yml`:

| Test | Schedule |
|---|---|
| Short | Daily at 02:00 |
| Long | First Sunday of the month at 00:00 |

The drive firmware runs the test in the background and writes the result to its self-test log. The exporter does not export that log. Where results are visible:

- **Failed test:** `smartd` logs it to the journal (`journalctl -u smartd`).
- **Defects found by a test:** a read failure during a test marks the sector as pending, so `Current_Pending_Sector` (197) rises and shows on the dashboard.
- **Full log:** `smartctl -d sat -l selftest /dev/sdX` on the node.

## Instance label

The exporter pods use the pod network, so the default `instance` label is the pod IP (`10.42.x.y:9633`), which changes on every pod restart. A ServiceMonitor relabeling in `values.yaml` sets `instance` to the node IP (`192.168.10.x`), so dashboards and alerts identify the node and its series stay continuous across restarts.

## Longhorn volumes

Longhorn attaches every volume to its node as an iSCSI disk (`IET VIRTUAL-DISK`), so the exporter also reports those. They have no SMART data, and their device names change on every reattach, so they can't be excluded by name in `values.yaml`. Instead, the `storage/smartctl` dashboard joins every query with `smartctl_device{scsi_vendor!="IET"}` and shows only the physical disks.

## Files

| File | Description |
|---|---|
| `application.yaml` | Argo CD Application for the `prometheus-smartctl-exporter` chart, with values from this repo. |
| `values.yaml` | Auto-discovery of all drives (rescan every 10 minutes), ServiceMonitor (node IP as `instance`), alert rules, resource limits. |
