# Introduction

Policy Discovery engine auto-discovers security policies for a k8s cluster by utilizing and aggregating visibility data/events that are emitted by the policy engines (such as KubeArmor and Cilium). Typically the policy-discovery engine has been made use of for discovering policy sets for a k8s cluster. However, the policy-discovery engine could also be made use of discover policy sets for workloads on VMs and bare-metals. This design document explains how the discovery would work for VMs/bare-metal machines.

## Terminology & Notes
* Note: The term VM and bare-metal is interchangeably used in the document. The policy discovery engine nor the policy engines (such as Cilium, KubeArmor) depend on the VM control plane or hypervisor for any additional metadata/data.

## High Level Architecture

### Policy Discovery at individual VM level/Bare-metal

Mode 1          | Mode 2
:--------------:|:--------------:
![image](https://user-images.githubusercontent.com/9133227/158046416-3f7d05e5-36cf-4410-91ea-006e4e718408.png) | ![image](https://user-images.githubusercontent.com/9133227/158046420-03e88c5a-31e1-4fa2-b02b-7f27bb2aba3e.png)

### Policy Discovery with [KVMService](https://github.com/kubearmor/kvm-service) Orchestration

![image](https://user-images.githubusercontent.com/9133227/158046672-bd0cd64a-57d3-467d-8878-ca645323d00f.png)

## Low Level Design

### How does policy-discovery engine gets data?

### How would the policy data for VMs be stored in MySQL?
