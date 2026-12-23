# Kubernetes Practice

Practice manifests for core Kubernetes objects, run on a single-node `kubeadm` cluster on AWS EC2.

## Prerequisites

- Ubuntu EC2 instance (2 vCPU, 4 GB RAM)
- containerd, `kubeadm`, `kubelet`, `kubectl`
- Flannel for pod networking
- Control-plane taint removed, so pods can run on the single node:

```bash
kubectl taint nodes --all node-role.kubernetes.io/control-plane-
```

## How to use

`k8s.yml` is a collection of examples. **Do not apply the whole file**: the dashed separators and shell commands are not valid YAML. Copy the section you need into its own file, then run:

```bash
kubectl apply -f <file>.yml
kubectl delete -f <file>.yml   # clean up before the next exercise
```

Clean up between exercises because several examples share the label `app: nginx`.

## Topics

| Topic | Purpose | Check with |
|---|---|---|
| Pod | Runs one or more containers | `kubectl get pods -o wide` |
| ClusterIP | Access inside the cluster only | `kubectl get svc,endpoints` |
| NodePort | Access on port 30080 of the node | `curl http://localhost:30080` |
| LoadBalancer | External load balancer (stays `<pending>` on kubeadm) | `kubectl get svc` |
| ReplicationController | Keeps a number of pods running (older method) | `kubectl get rc` |
| ReplicaSet | Same, with set-based selectors | `kubectl get rs --show-labels` |
| Deployment | Manages ReplicaSets, rolling updates and rollbacks | `kubectl rollout status deploy/my-deploy` |
| StatefulSet | Stable pod names, with a headless Service | `kubectl get pods -l app=web` |
| DaemonSet | One pod on every eligible node | `kubectl logs -l app=node-logger` |
| PV and PVC | Manually created storage | `kubectl get pv,pvc` |
| StorageClass | Storage created automatically | `kubectl get sc,pvc,pv` |
| ConfigMap | Non-secret configuration | `kubectl exec cm-pod -- printenv APP_ENV` |
| Secret | Sensitive values (only base64-encoded by default) | `kubectl exec secret-pod -- printenv DB_USER` |
| HPA | Scales pods based on CPU | `kubectl get hpa -w` |
| Ingress | HTTP routing through Traefik | `curl -I http://localhost:30090` |

The three Service examples after ClusterIP use the same name, `nginx-service`, so each one updates the previous Service.

For the ReplicaSet exercise, save the three pods and the ReplicaSet as separate files, and apply the pods first.

## Extra setup

### StorageClass: local-path provisioner

```bash
kubectl apply -f https://raw.githubusercontent.com/rancher/local-path-provisioner/v0.0.31/deploy/local-path-storage.yaml
```

### HPA: Metrics Server

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
# practice clusters only: skips kubelet certificate checks
kubectl patch deploy metrics-server -n kube-system --type=json -p='[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'
```

Generate load:

```bash
kubectl run load --rm -it --restart=Never --image=busybox:1.36 -- sh -c 'while true; do wget -qO- http://hpa-demo >/dev/null; done'
```

### Ingress: Traefik

Install Helm, then Traefik:

```bash
curl -fsSL https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
helm repo add traefik https://traefik.github.io/charts
helm repo update
helm install traefik traefik/traefik -n traefik --create-namespace \
  --set service.spec.type=NodePort \
  --set ports.web.nodePort=30090
```

The Ingress sends traffic to `nginx-service`, so that Service and its pods must be running.

## Exposing through an AWS ALB

| Path | Target group port |
|---|---|
| ALB → NodePort Service → pod | 30080 |
| ALB → Traefik → Ingress → Service → pod | 30090 |

1. ALB security group: allow HTTP 80 from your IP.
2. Node security group: allow the target port from the ALB's security group.
3. Target group: type *Instances*, protocol HTTP, health check path `/`.
4. ALB: internet-facing, public subnets, including the node's Availability Zone.

Delete the ALB after practice to avoid charges.

## Troubleshooting

| Problem | Check |
|---|---|
| Browser times out | ALB security group, public subnets, `http://` instead of `https://` |
| 502 or unhealthy target | Target port, node security group, `curl` on the node |
| 503 from Traefik | `kubectl get endpoints nginx-service` |
| Target "Unused" | Enable the node's Availability Zone on the ALB |
| Pod or PVC `Pending` | `kubectl describe pod <name>` or `kubectl describe pvc <name>` |
