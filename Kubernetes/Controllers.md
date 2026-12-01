# Kubernetes: Controllers

Production add-ons: Metrics Server, MetalLB load balancer, NGINX ingress.

← [Kubernetes](README.md)

- [Metrics Server](#metrics-server)
- [Bare-Metal Load Balancer (MetalLB)](#bare-metal-load-balancer-metallb)
- [NGINX Ingress Controller](#nginx-ingress-controller)



- Cert-Manager: Automates the issuance and renewal of TLS certificates from Let's Encrypt or private HashiCorp Vault instances using HTTP-01 or DNS-01 challenges.

- Prometheus Operator (kube-prometheus-stack): Deploys Prometheus, Grafana, and Alertmanager with pre-configured rules to monitor cluster metrics, control-plane health, and node resources.

<br>


## Metrics Server

```bash
kubectl apply -f \
https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
```

```bash
kubectl get pods -n kube-system | grep metrics
```

```bash
kubectl top nodes
kubectl get pods
```

<br>

## Bare-Metal Load Balancer (MetalLB)
check version [github](https://github.com/metallb/metallb/releases)

```bash
kubectl apply -f https://raw.githubusercontent.com/metallb/metallb/v0.15.3/config/manifests/metallb-native.yaml
```

Create a ConfigMap with IP Range

```YAML
apiVersion: v1
kind: ConfigMap
metadata:
  name: metallb-config
  namespace: metallb-system
data:
  config: |
    address-pools:
    - name: default
      protocol: layer2
      addresses:
      - 10.244.0.0.240-10.244.0.0.250
```
apply the config:
```bash
kubectl apply -f metallb-config.yaml
```

```
kubectl get pods -n metallb-system
```

<br>


## NGINX Ingress Controller
check version [github](https://github.com/kubernetes/ingress-NGINX)

Bare-metal install command
```
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.11.2/deploy/static/provider/baremetal/deploy.yaml
```

Cloud install command
```
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.11.2/deploy/static/provider/cloud/deploy.yaml
```

<br>

After installing MetalLB:
- Patch the ingress service to LoadBalancer:

```bash
kubectl patch svc ingress-nginx-controller -n ingress-nginx -p '{"spec": {"type": "LoadBalancer"}}'
```
MetalLB assigns an external IP behaves similar to cloud

<br>
