# Fabric AI Assistant

## Purpose

- Run the [Fabric AI framework](https://github.com/danielmiessler/fabric) CLI in Kubernetes.

## Usage

Apply the Pod manifest and wait for it to be ready:

```sh
kubectl apply -f fabric/pod-fabric.yml
kubectl wait --for=condition=Ready pod/fabric
```

Run Fabric commands in the container:

```sh
kubectl exec -it fabric -- fabric --setup
kubectl exec -it fabric -- fabric --listpatterns
```

Configuration and downloaded patterns are stored in the container and are lost if the Pod is deleted or recreated.

## Issues

- [x] Unable to complete setup. 
  - Setup fails with error that causes entire pod to reboot.

## Requirements

- Be able to send show note jobs via transcripts to fabric for processing.

> Copyright 2025 [JWH Consolidated LLC](https://www.jwhco.com/?utm_source=repository&utm_medium=github.com&utm_content=jwhco-containers-fabric) All rights reserved.
