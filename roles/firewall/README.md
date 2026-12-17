# `firewall`

Applies a default-deny UFW policy with source-restricted rules.

## What it does

Every rule is restricted by **source address**, not merely by port. Source IPs are resolved at
run time from other hosts' gathered facts via `hostvars`, so the rules follow the inventory.

## Role variables

| Variable | Default | Description |
| --- | --- | --- |
| `firewall_bastion_ip` | *(set in `group_vars/lab.yml`)* | Only source permitted to reach SSH |
| `firewall_ssh_port` | `22` | SSH |
| `firewall_nfs_port` | `2049` | NFSv4 |
| `firewall_alloy_port` | `3100` | Loki ingest |
| `firewall_node_exporter_port` | `9100` | Node Exporter scrape |
| `firewall_default_incoming_policy` | `deny` | Default inbound policy |
| `firewall_default_outgoing_policy` | `allow` | Default outbound policy |

## Kubernetes ports (to be implemented in S9)

Opened by hand in Module 7 S2, when `storage01` joined the cluster on `web01`. Every rule goes on
the node that listens, from the other node's address only. Always give `proto`.

| Port | Listens on | Allowed from | Why |
| --- | --- | --- | --- |
| 6443/tcp | web01 | storage01 (.30), laptop (.1) | Kubernetes API server: the join, then the kubelet all the time |
| 10250/tcp | storage01 | web01 (.20) | kubelet API: the API server calls it for `kubectl logs/exec` |
| 4789/udp | both | the other node | Calico VXLAN: pod traffic between nodes |
| 5473/tcp | both | the other node | Calico Typha: runs on web01 today, but can move |
| 179/tcp | both | the other node | Calico BGP (kept enabled): nodes exchange pod routes |
| 2379–2380/tcp | web01 | **nobody** | etcd: only the API server, over 127.0.0.1. Never opened |

Calico puts its own `cali-INPUT` chain ahead of UFW's in `INPUT` and accepts VXLAN from the
cluster nodes itself, so the 4789/udp rule is not what lets that traffic in. It stays in the
table as the documented port.

## Dependencies

**Requires facts from every referenced host.** Running with `--limit` skips fact gathering for
the hosts that are excluded, leaving `hostvars[...]` undefined and the rules wrong. Run this
role against the whole `lab` group.

## Example

```yaml
- name: Configure firewall
  hosts: lab
  become: true
  roles:
    - firewall
```
