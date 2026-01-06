# Project Purpose
Deploy the simplest version of Automq in Kubernetes.

**Dependent Components**:
- MinIO

1. **Minimal Deployment Method**:
```shell
kubectl apply -f configmap.yaml -n automq
kubectl apply -f statefulset.yaml -n automq
kubectl apply -f svc-headless.yaml -n automq
```

2. **Advanced Deployment Method**: Using HELM
```shell
# One-click deployment
helm install automq-release oci://registry-1.docker.io/bitnamicharts/kafka \
  -f demo-values-plain.yaml \
  --version 31.5.0 \
  --namespace automq \
  --create-namespace

# Uninstallation
helm uninstall automq-release --namespace automq

# Generate YAML template
helm template automq-release oci://registry-1.docker.io/bitnamicharts/kafka \
  -f demo-values-plain.yaml \
  --version 31.5.0 \
  --namespace automq \
  --create-namespace \
  --output-dir output
```

# Reference Documentation
[1]. https://www.automq.com/docs/en/automq/deployment/deploy-multi-nodes-cluster-on-kubernetes
