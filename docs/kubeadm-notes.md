# kubeadm notes

## Versions
- Kubernetes: 1.34
  - Reason: I want to practise upgrading, from 1.34 to 1.35 (the exam's version) in S14.
- Calico: 3.31
  - Reason: tested against Kubernetes versions 1.34 and 1.35, to which I will upgrade.

## Pod network
- Pod CIDR: 10.244.0.0/16
  - Reason: not Calico's default 192.168.0.0/16, because it contains the lab network 192.168.150.0/24 and the pod routes would hide it.

## Node prep: what breaks without each step
- Step 1. Turned off swap, otherwise the kubelet refuses to start, and `kubeadm init` hangs at "waiting for the kubelet".
- Step 2. Loaded overlay for containerd (image layers) and br_netfilter, so traffic crossing a Linux bridge goes through iptables.
- Step 3. ip_forward makes the node act as a router for the pods' traffic; bridge-nf-call-iptables gets the bridged traffic to go through iptables.
- Step 4. If the cgroup drivers of containerd and the kubelet don't match (both systemd), the pods restart over and over, with no clear reason shown.
- Step 5. Without the hold, a normal `apt upgrade` could move the kubelet to a newer version than the control plane and break the node; the repo URL pins the minor version.

## Calico install (step 8)
- Pods failed with `failed to find plugin "calico" in path [/usr/lib/cni]`: Debian's containerd config had `bin_dir = "/usr/lib/cni"`, but Calico installs into `/opt/cni/bin`. Changed `bin_dir` to `/opt/cni/bin` in `/etc/containerd/config.toml` and restarted containerd.

## Joining a node (S2: storage01)
- The token from `kubeadm init` lives 24 h. Make a new one on the control plane:
  `sudo kubeadm token create --print-join-command`, and run the printed line with `sudo` on the new node.
- The token proves to the cluster that the node may join; the CA hash
  (`--discovery-token-ca-cert-hash`) lets the node check it is talking to the real control plane.
- Versions: the kubelet may be older than the API server, never newer. Install the cluster's exact
  version (`=1.34.13-1.1`), not the newest.
- After the join, DaemonSets put kube-proxy, calico-node and csi-node-driver on the node by themselves.

## Node prep: what changed for node 2
- `bin_dir = "/opt/cni/bin"` set in containerd's config **before** the join (the S1 Calico error).
- `cri-tools` (`crictl`) installed separately: kubeadm 1.34.13's package no longer pulls it in.
  `/etc/crictl.yaml`: `runtime-endpoint: unix:///run/containerd/containerd.sock`.
- Pause image `registry.k8s.io/pause:3.10.1`, the same as web01.

## Calico BGP
- Kept enabled (option A), 179/tcp opened between the nodes. It is Calico's default, and calico-node
  only becomes Ready on the new node when BGP between the nodes works.

## Control-plane taint
- Kept: `node-role.kubernetes.io/control-plane:NoSchedule` on web01. Workloads run on storage01 only.
- Numbers (2026-12-17): web01 has ~690 MiB available, with the control plane already requesting
  850m CPU and 240 MiB; storage01 has ~1.2 GiB available. An app pod without requests and limits on
  web01 could starve etcd and the API server.
- What the taint does: removing it moves no running pod; the scheduler only places new ones.
  Putting `NoSchedule` back evicts nothing; only `NoExecute` does.

## Debugging a broken control-plane static pod (S2 step 8)
- Back up the manifest outside `/etc/kubernetes/manifests/`: the kubelet runs every file in there.
- Bad flag: the container crashes. `sudo crictl ps -a --name kube-scheduler`, then
  `sudo crictl logs <id> 2>&1 | tail`, or `kubectl -n kube-system logs kube-scheduler-web01 --previous`.
- Broken YAML (a tab): no container and no mirror pod at all. Only `journalctl -u kubelet` shows it.
- While the scheduler is down, a new pod stays `Pending` with no Events; running pods keep running.
