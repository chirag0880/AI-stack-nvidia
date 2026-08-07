# Kubernetes Homelab - Day 1 Setup

**Date:** 2026-08-06

## Objective

Build a production-style Kubernetes homelab environment with GitOps, MetalLB, Cilium, and GPU support for future AI workloads.

---

# Infrastructure

## Control Plane

| Item | Value |
|------|-------|
| Hostname | k8s-cp1 |
| OS | Ubuntu 24.04 LTS |
| Kubernetes | v1.34.10 |
| Runtime | containerd 2.2.1 |
| IP | 192.168.x.132 |

---

## Worker Node

| Item | Value |
|------|-------|
| Hostname | k8s-worker1 |
| OS | Ubuntu 24.04.4 LTS |
| Kubernetes | v1.34.10 |
| Runtime | containerd 2.2.1 |
| IP | 192.168.x.133 |
| GPU | NVIDIA GeForce GT 610 |

---

# Cluster Initialization

Successfully initialized Kubernetes control plane using kubeadm.

Configured:

- kubelet
- kubectl
- kubeadm
- containerd

---

# CNI

Installed:

- Cilium v1.19.5

Configuration:

- Tunnel Mode: VXLAN
- Kube Proxy Replacement: Disabled
- Cluster Pool IPAM

Cluster Health:

- 2/2 Reachable

---

# MetalLB

Installed MetalLB v0.15.2

Created:

## IPAddressPool

```
192.168.x.200-192.168.x.230
```

## L2Advertisement

```
production
```

---

# MetalLB Issue

## Problem

MetalLB assigned a LoadBalancer IP but the IP was unreachable from other LAN devices.

### Symptoms

- LoadBalancer IP assigned correctly
- Local curl from control plane worked
- Other LAN devices could not access the VIP
- ARP requests were received but not answered

---

## Root Cause

L2Advertisement had no interface specified.

MetalLB speaker was not advertising the VIP on the physical Ethernet interface.

---

## Resolution

Updated the MetalLB configuration to advertise on the correct interface.

Example:

```yaml
apiVersion: metallb.io/v1beta1
kind: L2Advertisement
metadata:
  name: production
  namespace: metallb-system
spec:
  interfaces:
    - enp1s0
```

After applying:

- ARP replies started working.
- LoadBalancer became reachable from the LAN.

---

# Argo CD

Installed Argo CD.

Changed Service type to:

```
LoadBalancer
```

Assigned VIP:

```
192.168.x.200
```

Verified:

```
https://192.168.x.200
```

Accessible from LAN.

Retrieved initial admin password.

Successfully logged into Argo CD.

---

# Worker Node Installation

Installed Ubuntu 24.04.

Configured:

- Static hostname
- Static IP
- Disabled swap
- Installed containerd
- Installed Kubernetes packages

Joined cluster using:

```
kubeadm join
```

---

# Worker Join Issue

## Error

```
ip_forward contents are not set to 1
```

---

## Resolution

Enabled:

```
net.ipv4.ip_forward=1
```

Applied sysctl configuration.

Worker joined successfully.

---

# Network Issue After Reboot

## Problem

Worker Ethernet became unusable after reboot.

Observed:

- Link Up
- No IP
- No route
- SSH unavailable

NIC:

```
Realtek RTL810xE
```

Driver:

```
r8169
```

---

## Investigation

Verified:

- Link status
- Driver
- DHCP
- Kernel modules
- Netplan
- Sophos switch
- Interface state

---

## Resolution

Configured a static IP using Netplan.

Example:

```yaml
network:
  version: 2
  ethernets:
    enp2s0:
      dhcp4: false
      addresses:
        - 192.168.x.133/22
      routes:
        - to: default
          via: 192.168.x.1
      nameservers:
        addresses:
          - 8.8.8.8
          - 1.1.1.1
```

Applied:

```
sudo netplan apply
```

Verified:

- Gateway reachable
- Internet reachable
- DNS working

---

# Cluster Status

```
kubectl get nodes
```

Result:

```
k8s-cp1       Ready
k8s-worker1   Ready
```

---

# Installed Components

- Kubernetes
- kubeadm
- kubelet
- kubectl
- containerd
- Cilium
- MetalLB
- Argo CD

---

# GPU Investigation

Detected GPU:

```
NVIDIA GeForce GT 610
```

Installed packages revealed multiple NVIDIA driver versions:

- 470
- 535
- 580

Current status:

```
nvidia-smi
```

Result:

```
NVIDIA-SMI has failed because it couldn't communicate with the NVIDIA driver.
```

Root cause investigation started.

Pending:

- Verify Secure Boot
- Remove conflicting drivers
- Install correct legacy driver
- Enable GPU inside Kubernetes

---

# Lessons Learned

- MetalLB L2 mode requires the correct physical interface.
- ARP debugging using tcpdump quickly identifies L2 advertisement problems.
- Worker nodes do not contain kubeconfig by default.
- `sudo kubectl` without specifying kubeconfig connects to localhost:8080.
- Static networking avoids repeated DHCP failures on problematic Realtek adapters.
- Always verify CNI initialization after joining new nodes.

---

# Current Cluster Topology

```
                    Sophos XGS2100
                           |
        ---------------------------------
        |                               |
   k8s-cp1                       k8s-worker1
192.168.x.132                 192.168.x.133
Control Plane                 Worker + GPU
      |                             |
      -------------------------------
                Cilium VXLAN
                     |
               MetalLB Layer2
                     |
             Argo CD LoadBalancer
```

---

# Current Status

✅ Control Plane Ready

✅ Worker Ready

✅ Cilium Healthy

✅ MetalLB Healthy

✅ Argo CD Running

✅ Static Networking Configured

🟡 NVIDIA Driver Investigation In Progress
