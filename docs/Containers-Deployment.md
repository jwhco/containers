# Deployment of General Kubernetes Environment


## To Check GPU Availabilty

- Talos wouldn't let me deploy a container with GPU use on generic nodes with limited on-board GPU.

1. Apply, `tests/generic-device-plugin.yaml`
2. Run, `kubectl get nodes -o custom-columns=NAME:.metadata.name,DRI:.status.allocatable."devic\.es/dri"` which will list available DRI GPU.
3. Apply, `tests/igpu-test.yaml` 

The pod should work at this point. Then after running, `kubectl logs igpu-test` will show the `rederD128` on-board GPU.


