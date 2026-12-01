# Kubernetes: NFS Storage

NFS-backed persistent volumes: server, CSI driver, dynamic and static provisioning.

← [Kubernetes](README.md)

- [NFS CSI Driver](#nfs-csi-driver)
- [Dynamic provisioner nfs-csi](#dynamic-provisioner-nfs-csi)
- [Static Provisioning](#static-provisioning)



```bash
# only on k8s control plane
sudo apt install -y nfs-kernel-server nfs-common
# on all k8s nodes
sudo apt install -y nfs-common
```

```bash
sudo mkdir -p /srv/storage
sudo chown nobody:nogroup /srv/storage
sudo chmod 777 /srv/storage
```

```bash
nano /etc/exports


/srv/storage 192.168.8.0/24(rw,sync,no_subtree_check,no_root_squash)
# allows non-root ports to connect
/srv/storage 192.168.8.0/24(rw,sync,no_subtree_check,no_root_squash,insecure)
/srv/odoo/filestore    192.168.8.0/24(rw,sync,no_subtree_check,all_squash,anonuid=1001,anongid=1001)
/srv/postgres/backups  192.168.8.0/24(rw,sync,no_subtree_check,all_squash,anonuid=999,anongid=999)
/srv/shared/media      192.168.8.0/24(rw,sync,no_subtree_check,root_squash)
```

```bash
sudo exportfs -rav
# -ra re-export all, apply changes
# -v show what's actually exported + options

sudo systemctl restart nfs-kernel-server
sudo systemctl enable nfs-kernel-server
```

```bash
showmount -e nfs-server-ip # client view of exports
```


## NFS CSI Driver

```bash
#Verify installation
kubectl get pods -n kube-system | grep nfs
# get nfs-csi
kubectl get storageclass nfs-csi -o yaml

# replace or delete && apply
kubectl replace --force -f new-nfs-csi.yaml
kubectl delete storageclass nfs-csi && kubectl apply -f new-nfs-csi.yaml
```

install
```bash
curl -skSL https://raw.githubusercontent.com/kubernetes-csi/csi-driver-nfs/v4.11.0/deploy/install-driver.sh | bash -s v4.11.0 --

```

## Dynamic provisioner nfs-csi

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: nfs-csi
provisioner: nfs.csi.k8s.io
parameters:
  server: 192.168.8.100
  share: /srv/odoo/filestore
reclaimPolicy: Delete
volumeBindingMode: Immediate
mountOptions:
  - nfsvers=4.1
```


Verify
```bash
kubectl get storageclass
```


(Optional) Set as Default StorageClass

```bash
kubectl patch storageclass nfs-csi -p '{"metadata":{"annotations":{"storageclass.kubernetes.io/is-default-class":"true"}}}'
```


odoo example


docker-compose.yaml

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: odoo-filestore-pvc
spec:
  accessModes:
    - ReadWriteMany
  storageClassName: nfs-csi
  resources:
    requests:
      storage: 50Gi
---      
services:
  odoo:
    build:
      context: .
      dockerfile: Dockerfile
    container_name: odoo_app
    restart: unless-stopped
    ports:
      - "8069:8069"   # main web UI
      - "8071:8071"   # xmlrpc
      - "8072:8072"   # longpolling (live chat / bus)

    volumeMounts:
     - name: filestore
       mountPath: /var/lib/odoo

    volumes:
      - name: filestore
        persistentVolumeClaim:
         claimName: odoo-filestore-pvc  
```

<br>
<br>

## Static Provisioning

```bash
sudo mkdir -p /srv/odoo/filestore/odoo-19-data
sudo chown -R 1001:1001 /srv/odoo/filestore/odoo-19-data
```

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: odoo-filestore-static-pv
spec:
  capacity:
    storage: 40Gi
  accessModes:
    - ReadWriteMany
  persistentVolumeReclaimPolicy: Retain
  storageClassName: "" # Leave blank to prevent auto-provisioning triggers
  csi:
    driver: nfs.csi.k8s.io
    volumeHandle: odoo-filestore-static-unique-id
    volumeAttributes:
      server: 192.168.8.100 # Your kube1 IP
      share: /srv/odoo/filestore/odoo-19-data # Your custom path
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: odoo-filestore-pvc
spec:
  accessModes:
    - ReadWriteMany
  storageClassName: "" # Must match the blank string in the PV
  resources:
    requests:
      storage: 40Gi
  volumeName: odoo-filestore-static-pv # Forces binding to your specific PV above
```

<br>


PresistentVolume

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: odoo-filestore-pv
spec:
  capacity:
    storage: 50Gi
  accessModes:
    - ReadWriteMany        # important for multiple Odoo pods
  nfs:
    server: 192.168.8.10
    path: /srv/odoo/filestore
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: odoo-filestore-pvc
spec:
  accessModes:
    - ReadWriteMany
  resources:
    requests:
      storage: 50Gi
securityContext:
  runAsUser: 1001
  runAsGroup: 1001
  fsGroup: 1001      
```




<br>
