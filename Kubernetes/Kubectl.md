# kubectl

Day-to-day kubectl: apply, get, describe, label, delete, rollout.

← [Kubernetes](README.md)

- [Apply](#apply)
- [Get](#get)
- [Describe](#describe)
- [Label](#label)
- [Delete](#delete)
- [Rollout](#rollout)


Exec into the pod
```bash
kubectl exec -it <your-odoo-pod-name> -- /bin/bash
```

## Apply

```bash
#Apply all manifests in folder
kubectl apply -f k8s/
# Apply all in subfolders
kubectl apply -f k8s/ -R
# Single apply
kubectl apply -f k8s/frontend-deployment.yaml
# Dry Run Check for syntax errors
kubectl apply -f . --dry-run=client 
# difference: use before apply
kubectl diff -f . 
```

## Get

```bash
kubectl get sc
kubectl get svc
kubectl get all
kubectl get pods
kubectl get pods --show-labels
# detailed Listing (IPs and Nodes)
kubectl get pods -o wide
# in YAML format
kubectl get pods -o yaml
# in JSON format
kubectl get pods -o json
```

```bash
kubectl get pods -A               # scans every single namespace in the cluster
kubectl get pods -w               # Keeps the session open and waits for changes
kubectl get pods -l app=backend   # Filters the list based on labels.
kubectl get pods -L app,env       # Label Columns. -L
```
```bash
kubectl get pvc odoo-filestore-pvc -o jsonpath='{.spec.volumeName}'
```

```bash
kubectl get pods -A -l app=my-web-app -o wide -w
#  Look in all namespaces (-A) 
#  With the label app=my-web-app (-l)
#  Show IPs and Nodes (-o wide)
#  Keep the screen updated as things change (-w)
```

## Describe
```bash
# check if Pod is failing, crashing, or won't start
kubectl describe pod <pod-name>
kubectl describe pod <pod-name> | grep -i Events -A 10
```

## Label
```bash
# Add label with role worker
kubectl label node kube-2 node-role.kubernetes.io/worker=worker
# Change label name
kubectl label pods -l app=old-name app=my-project --overwrite
```

## Delete


```bash
# force Kubernetes to recreate the Pods.
kubectl delete pods --all
kubectl delete pods --all --force --grace-period=0
# keep ConfigMaps, Secrets, Ingresses, (PVCs)
kubectl delete all --all
# stop and remove ALL (nuke’em)
kubectl delete deployments --all

kubectl delete deployments --all -n deployment-namespace
kubectl delete all --all -n deployment-namespace

# Find & delete with label app=my-project
kubectl delete -l app=my-project.
# Wipe Entire Namespace
kubectl delete ns <namespace_name>

# forve remove a pvc
kubectl delete pvc odoo-filestore-pvc --grace-period=0 --force
# remove all Presestance Volume Claims
kubectl delete pvc --all

# remove all storageclasses
kubectl delete sc --all
```
## Rollout

```bash
kubectl rollout restart deploy/odoo
kubectl rollout history deploy/odoo     # list revisions
kubectl rollout undo deploy/odoo        # roll back to 6f9dc7474 if a deploy breaks
```
