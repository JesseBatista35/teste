-sh-4.2$ oc project sitch-des
Now using project "sitch-des" on server "https://api.nprd.caixa:6443".
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ cat <<EOF | oc apply -f -
> apiVersion: v1
> kind: PersistentVolume
> metadata:
>   name: sitch-jsf-backend-siccp-des
> spec:
>   capacity: {storage: 50Gi}
>   accessModes: [ReadWriteMany]
>   persistentVolumeReclaimPolicy: Retain
>   mountOptions: [nfsvers=3, hard]
>   nfs: {server: nprdnfs01.ad.caixa, path: /fs_sitch}
>   claimRef: {namespace: sitch-des, name: sitch-jsf-backend-siccp-des}
> ---
> apiVersion: v1
> kind: PersistentVolumeClaim
> metadata: {name: sitch-jsf-backend-siccp-des, namespace: sitch-des}
> spec:
>   accessModes: [ReadWriteMany]
>   resources: {requests: {storage: 50Gi}}
>   volumeName: sitch-jsf-backend-siccp-des
>   storageClassName: ""
> EOF
persistentvolume/sitch-jsf-backend-siccp-des created
persistentvolumeclaim/sitch-jsf-backend-siccp-des created
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc get pvc sitch-jsf-backend-siccp-des -n sitch-des
NAME                          STATUS    VOLUME                        CAPACITY   ACCESS MODES   STORAGECLASS   AGE
sitch-jsf-backend-siccp-des   Bound     sitch-jsf-backend-siccp-des   50Gi       RWX                           9s
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc get dc sitch-jsf-backend-des -n sitch-des -o yaml > dc-sitch-jsf-backend-des-bkp.yaml
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc set volume dc/sitch-jsf-backend-des -n sitch-des --add \
>   --name=sitch-jsf-backend-siccp-des \
>   --type=persistentVolumeClaim \
>   --claim-name=sitch-jsf-backend-siccp-des \
>   --mount-path=/sitch
deploymentconfig.apps.openshift.io/sitch-jsf-backend-des volume updated
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc get pods -n sitch-des -w
NAME                               READY     STATUS      RESTARTS   AGE
sitch-jsf-backend-des-130-deploy   0/1       Completed   0          39d
sitch-jsf-backend-des-131-989nk    1/1       Running     1          39d
sitch-jsf-backend-des-131-deploy   0/1       Completed   0          39d



^C-sh-4.2$ oc get pods -n sitch-des -w
NAME                               READY     STATUS      RESTARTS   AGE
sitch-jsf-backend-des-130-deploy   0/1       Completed   0          39d
sitch-jsf-backend-des-131-989nk    1/1       Running     1          39d
sitch-jsf-backend-des-131-deploy   0/1       Completed   0          39d

