# Ubuntu/Manjaro/NixOS/Flatcar/CoreOS Linux Unattended Installation with Packer, Vagrant and Ansible

<p><img src="images/packer_vagrant_ansible.jpg" width="50%" height="50%" /></p>

<img src="https://img.shields.io/badge/Ubuntu-f24e20?style=flat&logo=ubuntu&labelColor=ffffff&logoColor=f24e20" /> <img src="https://img.shields.io/badge/Manjaro-00bfa5?style=flat&logo=manjaro&labelColor=ffffff&logoColor=00bfa5" /> <img src="https://img.shields.io/badge/NixOS-5277C3?style=flat&logo=nixos&labelColor=ffffff&logoColor=5277C3" /> <img src="https://img.shields.io/badge/Fedora%20CoreOS-51A2DA?style=flat&logo=fedora&labelColor=ffffff&logoColor=51A2DA" /> <img src="https://img.shields.io/badge/Flatcar%20Container%20Linux-51A2DA?style=flat&logo=linux&labelColor=ffffff&logoColor=51A2DA" /> <img src="https://img.shields.io/badge/virtualbox-033467?logo=virtualbox&logoColor=white&style=flat" /> <img src="https://img.shields.io/badge/Packer-00affb?logo=packer&logoColor=white&style=flat" /> <img src="https://img.shields.io/badge/Ansible-d5000e?logo=ansible&logoColor=white&style=flat" /> <img src="https://img.shields.io/badge/Vagrant-0e6aec?logo=vagrant&logoColor=white&style=flat" /> <img src="https://img.shields.io/badge/sops-3e484d?logo=gnuprivacyguard&logoColor=white&style=flat" />

---

## Description

This project automates the creation of my Ubuntu and Manjaro desktop VMs in VirtualBox.<br>
The goal is to quickly provide reproducible Linux test environments without manual installation and configuration.

The setup is divided into three stages:
1. **Packer (Image Build)**
   - Uses an Ubuntu/Manjaro ISO (local or remote)
   - Performs an unattended installation (autoinstall/cloud-init)
   - Builds a minimal, reusable Vagrant base image
2. **Vagrant (VM Lifecycle)**
   - Starts a VM based on the generated base image
   - Manages networking, resources, and SSH access
   - Provides a reproducible runtime environment
3. **Ansible (Provisioning)**
   - Configures the VM after startup
   - Installs packages and applications
   - Applies system-wide configuration using roles (e.g. base, apps, desktop)

---

### Table of Contents

* [Ubuntu Packer Build and Vagrant Startup](packer/ubuntu/README.md)
* [Manjaro Packer Build and Vagrant Startup](packer/manjaro/README.md)
* [NixOS Vagrant Startup](vagrant/nixos/README.md)
* [CoreOS Packer Build and Vagrant Startup](packer/coreos/README.md)
* [Flatcar Packer Build and Vagrant Startup](packer/flatcar/README.md)
* [The Ansible Playbook and Roles Section](ansible/README.md)

---

### Kubernetes Homelab

This repository also provides the infrastructure for the Kubernetes homelab.
The central entry point with all installation variants and applications is the
[hth-kubernetes README](https://github.com/hth73/hth-kubernetes/blob/main/README.md).

| Variant | Image / VMs (this repo) | Cluster (this repo) | Documentation (hth-kubernetes) |
| ------- | ----------------------- | ------------------- | ------------------------------ |
| K3s | [packer/coreos](packer/coreos/README.md), [vagrant/coreos](vagrant/coreos/) (`Vagrantfile_k3s_cluster`) | – | [README_k3s.md](https://github.com/hth73/hth-kubernetes/blob/main/README_k3s.md) |
| kubeadm | [packer/coreos](packer/coreos/README.md), [vagrant/coreos](vagrant/coreos/) (`Vagrantfile_k8s_cluster`) | – | [README_k8s_kubeadm.md](https://github.com/hth73/hth-kubernetes/blob/main/README_k8s_kubeadm.md) |
| Kubespray | [packer/coreos](packer/coreos/README.md), [vagrant/coreos](vagrant/coreos/) | [inventory/kubespray](inventory/kubespray/), submodule [kubespray/upstream](kubespray/) | [README_k8s_kubespray.md](https://github.com/hth73/hth-kubernetes/blob/main/README_k8s_kubespray.md) |
| KubeOne | [packer/flatcar](packer/flatcar/README.md), [vagrant/flatcar](vagrant/flatcar/) | [inventory/kubeone](inventory/kubeone/), [Makefile](Makefile) (`make bootstrap`, `make platform`; full build via `make cluster` in hth-kubernetes), submodule [kubeone](kubeone/) | [README_k8s_kubeone.md](https://github.com/hth73/hth-kubernetes/blob/main/README_k8s_kubeone.md) |

Current KubeOne stack: KubeOne `v1.15.2`, Kubernetes `v1.37.4`, Flatcar `4757.2.6`, Cilium `1.20.6`.
Versions are maintained centrally in [hth-kubernetes/versions.env](https://github.com/hth73/hth-kubernetes/blob/main/versions.env).
The complete build (KubeOne, cert-manager, Traefik, Argo CD) runs with `make cluster` in
[hth-kubernetes](https://github.com/hth73/hth-kubernetes); MetalLB, OpenBao and the apps are managed by Argo CD.

Submodules:

```bash
git submodule update --init --recursive
```
