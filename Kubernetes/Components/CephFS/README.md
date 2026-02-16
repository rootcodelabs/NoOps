# CephFS Application Helm Chart

## Overview
Helm chart for deploying applications with CephFS ReadWriteMany (RWX) storage support.

## Prerequisites
- Kubernetes cluster (1.19+)
- Rook-Ceph operator installed
- CephFS filesystem installed via the setup 
- Helm 3.x

## Installation

```bash
# Default installation (from parent directory)
helm install cephfs-app ./CephFS

# Or from within CephFS directory
helm install cephfs-app .

# Custom values
helm install cephfs-app ./CephFS \
  --set deployment.replicas=5 \
  --set pvc.storage=10Gi
```

## Configuration

| Parameter | Description | Default |
|-----------|-------------|---------|
| `storageClass.name` | StorageClass name | `cephfs-rwx` |
| `storageClass.fsName` | CephFS filesystem name | `cephfs` |
| `pvc.storage` | Storage size | `5Gi` |
| `deployment.replicas` | Number of replicas | `3` |
| `deployment.image.repository` | Container image | `ljishen/fio` |
| `deployment.volumeMount.mountPath` | Mount path | `/data` |

## Validation

```bash
# Helm validation (from parent directory)
helm install cephfs-app ./CephFS --dry-run --debug

# Kubernetes validation (requires cluster)
helm template cephfs-app ./CephFS | kubectl apply --dry-run=client -f -
```

## Verification

```bash
kubectl get storageclass cephfs-rwx
kubectl get pvc rwx-pvc
kubectl get deployment fio-test
kubectl get pods -l app=fio
```

## Uninstall
```bash
helm uninstall cephfs-app
```


