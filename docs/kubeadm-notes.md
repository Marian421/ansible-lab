Versions:
Kubernetes: 
Version: 1.34
Reason: I want to test upgrading the version to 1.34
Calico: 1.31
Reason: Tested against Kubernestes verions 1.34 and 1.35, to which I will upgrade.
Step1. turned of swap, otherwise, the kubelet may refuse to start, or the pods would go down with no apparent Reason
Step2. Installing Overlay for containerd, and br_netfilter in order to turn the node in a router, to allow traffic between pods
Step3. In order to ensure that the pod can be a router, we need to activate ip_forward, and the other one is for getting the traffic to go through the ip-tables
Step4. If we wouldn't do this, we wouldn't be sure if the cgroups match for both containerd and kubelet, which would cause the pods to silently fail
Step5. without the hold, a normal `apt upgrade` could move the kubelet to a newer version than the control plane and break the node; the repo URL pins the minor version.
