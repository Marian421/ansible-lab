# CKA drills

*Written by Claude at my request (S3 wrap-up, 2026-12-19), from the S3 practice I did on the laptop.*

The lab cluster (kubeadm on web01 + storage01, v1.34) is for the project and for understanding.
Exam speed is practised on throwaway **kind** clusters, on the exam's Kubernetes version (v1.37 in Dec 2026).
Timed drills run as break/fix challenges (`bf start S3-a` …, kind target), which also log the times.

## Laptop tools
| Tool | Version (2026-12-19) | For |
|---|---|---|
| `kubectl` | 1.37.1 (Arch) | kind clusters |
| `kubectl-1.34` | 1.34 | the lab (kubectl is supported only ±1 minor from the API server) |
| `kind` | 0.33.0 (Arch) | default node image `kindest/node:v1.37.0` |
| Docker | 29.9.2, my user in the `docker` group | kind nodes are containers (the group is root-equivalent) |
| `vim` | 9.x | the exam's editor; nvim doesn't read `~/.vimrc` |

## Exam shell setup
On the exam hosts `k` and completion are already set up. On the laptop, typed at the start of a drill
(not in `.bashrc`, so `k` never points kubectl 1.37 at the lab):
```bash
alias k=kubectl
source <(kubectl completion bash)
complete -o default -F __start_kubectl k
export do="--dry-run=client -o yaml"
```
`~/.vimrc`:
```
set expandtab tabstop=2 shiftwidth=2
```
Generate → edit → apply:
```bash
k create deployment web --image=nginx:1.27 --replicas=2 $do > web.yaml   # creates nothing
vim web.yaml
k apply -f web.yaml
```

## A drill cluster
`~/cka/kind-3node.yaml`:
```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
- role: control-plane
- role: worker
- role: worker
```
```bash
export KUBECONFIG=~/.kube/kind.conf          # in the drill window only, FIRST
kind create cluster --name drill --config ~/cka/kind-3node.yaml   # ~1 min, context kind-drill
docker exec -it drill-control-plane bash     # a node; crictl, /etc/kubernetes/manifests, kubelet
kind delete cluster --name drill             # removes the cluster and its kubeconfig entries
```

## Contexts without breaking the lab
- `.bashrc` exports `KUBECONFIG=~/.kube/lab.conf`. kind writes into whatever `KUBECONFIG` points at, so a
  cluster created without the export above lands in `lab.conf`. That happened in S3: `kind-drill` and `kind-solo`
  ended up in `lab.conf`; `kind delete` with each `KUBECONFIG` cleaned them up.
- With `KUBECONFIG=a:b`, kubectl merges in memory (no merged file). `use-context` writes `current-context` into
  the file that already has it, usually the first one: back up `lab.conf` before experiments.
- `kubectl config get-contexts` (the `*`), `kubectl config use-context NAME`, `kubectl --context NAME ...` for
  one command. In the exam: run the task's context/ssh line first, every task.

## Drill log
Times are in `bf` (`bf status`, `bf review`). S3 set on kind, 2026-12-19:

| Challenge | Topic | Time | Hints | Target |
|---|---|---|---|---|
| S3-a | wrong current context | 7 min | 0 | 3 min |
| S3-b | Deployment with requests + pod label (generate → edit → apply) | 13 min | 0 | 5 min |
| S3-c | manifest that won't apply (Tab, field name, selector) | 21 min | 0 | 6 min |
| S3-d | node NotReady (kubelet disabled) | 8 min | 3 | 4 min |
