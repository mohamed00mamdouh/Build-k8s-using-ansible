
# Kubernetes Cluster Automation with Ansible

## Overview
This project automates the deployment of a multi-node Kubernetes cluster on Ubuntu servers using Ansible and kubeadm.

The cluster consists of:
- 1 Control Plane Node
- Multiple Worker Nodes

The automation handles:
- System preparation
- Container runtime installation
- Kubernetes components installation
- Cluster initialization
- Worker node joining
- Network plugin deployment using Calico

---

# Technologies Used
- Kubernetes
- kubeadm
- Ansible
- Ubuntu Server
- containerd
- Calico CNI
- YAML
- Linux

---

# Project Structure

```bash
.
├── inventory.ini
├── install-k8s.yml
├── master.yml
├── worker.yml
└── join-command.sh
````

---

# Cluster Architecture

```text
                    +-------------------+
                    |  Control Plane    |
                    | k8s-controlplane  |
                    +-------------------+
                              |
        ---------------------------------------------
        |                                           |
+-------------------+                 +-------------------+
|    Worker Node 1  |                 |    Worker Node 2  |
|     k8s-node1     |                 |     k8s-node2     |
+-------------------+                 +-------------------+
```

---

# Features

* Automated Kubernetes cluster setup
* Automated containerd installation and configuration
* Automated kubeadm initialization
* Automated worker node joining
* Calico network plugin deployment
* Infrastructure as Code using Ansible
* Easy cluster scaling by adding worker nodes

---

# Prerequisites

Before running the playbooks, ensure:

* Ubuntu servers are installed
* SSH access is enabled
* Passwordless SSH authentication is configured
* Ansible is installed on the control machine
* Python3 is installed on all nodes

---

# Inventory Configuration

Edit `inventory.ini`:

```ini
[master]


[workers]


```

---

# Setup Instructions

## 1. Install Ansible

```bash
sudo apt update
sudo apt install -y ansible
```

---

## 2. Verify Connectivity

```bash
ansible all -i inventory.ini -m ping
```

Expected output:

```text
SUCCESS
```

---

## 3. Install Kubernetes Dependencies

```bash
ansible-playbook -i inventory.ini install-k8s.yml
```

This playbook:

* Disables swap
* Configures kernel modules
* Installs containerd
* Installs kubelet, kubeadm, and kubectl
* Configures sysctl settings

---

## 4. Initialize Control Plane

```bash
ansible-playbook -i inventory.ini master.yml
```

This playbook:

* Initializes the Kubernetes cluster
* Configures kubectl
* Deploys Calico networking
* Generates the worker join command

---

## 5. Join Worker Nodes

```bash
ansible-playbook -i inventory.ini worker.yml
```

This playbook:

* Copies the join command
* Adds worker nodes to the cluster

---

# Verification

Check cluster nodes:

```bash
kubectl get nodes
```

Expected output:

```text
NAME               STATUS   ROLES           VERSION
k8s-controlplane   Ready    control-plane   v1.30.x
k8s-node1          Ready    <none>          v1.30.x
k8s-node2          Ready    <none>          v1.30.x
```

---



# Skills Demonstrated

* Kubernetes Administration
* Infrastructure Automation
* Container Orchestration
* Linux System Administration
* Cluster Networking
* DevOps Practices
* Ansible Automation

---

# Future Improvements

* Add Helm support
* Configure Ingress Controller
* Add Monitoring with Prometheus and Grafana
* Add CI/CD Integration
* Automate cluster scaling

---
# Testing 
![k8s test](img/image.png)