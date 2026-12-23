# Talos Installation Notes

## Overview

- Installation of Talos Kubernete for homelab depoloyment. An environment for using these containers.

## Platform

- Talos by Sidero, https://www.siderolabs.com/talos-linux
  - Talos Linux, Kubernetes OS

## Activate Onboard GPU for Nodes

- Don't bother to activate the GPU on Raspberry Pi 4, it is difficult and doesn't give you much performance gain if you have NVIDIA or AMD GPU in  your cluster.

### AMD or Intel Node

Extensions: 

- siderolabs/amd-ucode
- siderolabs/amdgpu
- siderolabs/i915
- siderolabs/intel-ucode

### Intel with NVIDIA GPU

Extensions:

- siderolabs/i915
- siderolabs/intel-ucode
- siderolabs/nonfree-kmod-nvidia-production
- siderolabs/nvidia-container-toolkit-production
- siderolabs/nvidia-open-gpu-kernel-modules-production

## Components

- Deploy the Metrics Server, https://docs.siderolabs.com/kubernetes-guides/monitoring-and-observability/deploy-metrics-server (Option 1, `enable-metrics.yaml`)



