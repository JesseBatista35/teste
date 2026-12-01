[root@cadnpcldlx157 p585600]# oc describe pod image-registry-b65fc846d-zz6rl -n openshift-image-registry | tail -25
  kube-api-access-mmmf4:
    Type:                    Projected (a volume that contains injected data from multiple sources)
    TokenExpirationSeconds:  3607
    ConfigMapName:           kube-root-ca.crt
    ConfigMapOptional:       <nil>
    DownwardAPI:             true
    ConfigMapName:           openshift-service-ca.crt
    ConfigMapOptional:       <nil>
QoS Class:                   Burstable
Node-Selectors:              kubernetes.io/os=linux
                             node-role.kubernetes.io/worker=
Tolerations:                 node-role.kubernetes.io/worker=reserved:NoSchedule
                             node-role.kubernetes.io/worker=reserved:NoExecute
                             node.kubernetes.io/memory-pressure:NoSchedule op=Exists
                             node.kubernetes.io/not-ready:NoExecute op=Exists for 300s
                             node.kubernetes.io/unreachable:NoExecute op=Exists for 300s
Events:
  Type     Reason       Age                  From               Message
  ----     ------       ----                 ----               -------
  Normal   Scheduled    11m                  default-scheduler  Successfully assigned openshift-image-registry/image-registry-b65fc846d-zz6rl to cadnpcldlx1180
  Warning  FailedMount  7m27s (x9 over 11m)  kubelet            MountVolume.SetUp failed for volume "pv-registrycentralizado" : mount failed: exit status 32
Mounting command: mount
Mounting arguments: -t nfs h6005v020.ad.caixa:/FS_REGISTRYCENTRALIZADO /var/lib/kubelet/pods/5919c66c-e6dc-4934-b4fc-722a716a7d30/volumes/kubernetes.io~nfs/pv-registrycentralizado
Output: mount.nfs: Failed to resolve server h6005v020.ad.caixa: Name or service not known
  Warning  FailedMount  7m14s (x2 over 9m31s)  kubelet  Unable to attach or mount volumes: unmounted volumes=[registry-storage], unattached volumes=[bound-sa-token kube-api-access-mmmf4 registry-storage registry-tls ca-trust-extracted registry-certificates trusted-ca installation-pull-secrets]: timed out waiting for the condition
[root@cadnpcldlx157 p585600]#
[root@cadnpcldlx157 p585600]#
[root@cadnpcldlx157 p585600]#
[root@cadnpcldlx157 p585600]# oc get events -n openshift-image-registry --sort-by=.lastTimestamp | tail -20
17m         Warning   FailedMount            pod/image-registry-b65fc846d-w74v9    MountVolume.SetUp failed for volume "pv-registrycentralizado" : mount failed: exit status 32...
16m         Warning   FailedMount            pod/image-registry-b65fc846d-w74v9    Unable to attach or mount volumes: unmounted volumes=[registry-storage], unattached volumes=[bound-sa-token kube-api-access-xvhcw registry-storage registry-tls ca-trust-extracted registry-certificates trusted-ca installation-pull-secrets]: timed out waiting for the condition
15m         Warning   FailedMount            pod/image-registry-b65fc846d-86wdv    Unable to attach or mount volumes: unmounted volumes=[registry-storage], unattached volumes=[bound-sa-token kube-api-access-dgx5s registry-storage registry-tls ca-trust-extracted registry-certificates trusted-ca installation-pull-secrets]: timed out waiting for the condition
15m         Warning   FailedMount            pod/image-registry-b65fc846d-86wdv    MountVolume.SetUp failed for volume "pv-registrycentralizado" : mount failed: exit status 32...
14m         Normal    SuccessfulCreate       replicaset/image-registry-b65fc846d   Created pod: image-registry-b65fc846d-w6pl4
13m         Warning   FailedMount            pod/image-registry-b65fc846d-86wdv    Unable to attach or mount volumes: unmounted volumes=[registry-storage], unattached volumes=[ca-trust-extracted registry-certificates trusted-ca installation-pull-secrets bound-sa-token kube-api-access-dgx5s registry-storage registry-tls]: timed out waiting for the condition
12m         Warning   FailedMount            pod/image-registry-b65fc846d-w6pl4    Unable to attach or mount volumes: unmounted volumes=[registry-storage], unattached volumes=[ca-trust-extracted registry-certificates trusted-ca installation-pull-secrets bound-sa-token kube-api-access-sn49j registry-storage registry-tls]: timed out waiting for the condition
11m         Warning   FailedMount            pod/image-registry-b65fc846d-86wdv    MountVolume.SetUp failed for volume "pv-registrycentralizado" : mount failed: exit status 32...
9m45s       Warning   FailedMount            pod/image-registry-b65fc846d-w6pl4    Unable to attach or mount volumes: unmounted volumes=[registry-storage], unattached volumes=[bound-sa-token kube-api-access-sn49j registry-storage registry-tls ca-trust-extracted registry-certificates trusted-ca installation-pull-secrets]: timed out waiting for the condition
7m29s       Warning   FailedMount            pod/image-registry-b65fc846d-w6pl4    Unable to attach or mount volumes: unmounted volumes=[registry-storage], unattached volumes=[trusted-ca installation-pull-secrets bound-sa-token kube-api-access-sn49j registry-storage registry-tls ca-trust-extracted registry-certificates]: timed out waiting for the condition
6m27s       Normal    SuccessfulCreate       replicaset/image-registry-b65fc846d   Created pod: image-registry-b65fc846d-zz6rl
5m56s       Normal    Killing                pod/node-ca-tvmkd                     Stopping container node-ca
5m15s       Warning   FailedMount            pod/image-registry-b65fc846d-w6pl4    Unable to attach or mount volumes: unmounted volumes=[registry-storage], unattached volumes=[registry-certificates trusted-ca installation-pull-secrets bound-sa-token kube-api-access-sn49j registry-storage registry-tls ca-trust-extracted]: timed out waiting for the condition
4m55s       Warning   FailedMount            pod/image-registry-b65fc846d-w6pl4    MountVolume.SetUp failed for volume "pv-registrycentralizado" : mount failed: exit status 32...
2m20s       Warning   FailedMount            pod/image-registry-b65fc846d-zz6rl    MountVolume.SetUp failed for volume "pv-registrycentralizado" : mount failed: exit status 32...
2m7s        Warning   FailedMount            pod/image-registry-b65fc846d-zz6rl    Unable to attach or mount volumes: unmounted volumes=[registry-storage], unattached volumes=[bound-sa-token kube-api-access-mmmf4 registry-storage registry-tls ca-trust-extracted registry-certificates trusted-ca installation-pull-secrets]: timed out waiting for the condition
20s         Normal    SuccessfulCreate       daemonset/node-ca                     Created pod: node-ca-br49q
2s          Normal    Started                pod/node-ca-br49q                     Started container node-ca
2s          Normal    Created                pod/node-ca-br49q                     Created container node-ca
2s          Normal    Pulled                 pod/node-ca-br49q                     Container image "quay.io/openshift/okd-content@sha256:2d42a78e7e274e1d1e5a85fc314c42818203772687ed62e66e2cf7ae19d991ed" already present on machine
[root@cadnpcldlx157 p585600]# oc get deploy image-registry -n openshift-image-registry -o jsonpath='{.spec.template.spec.volumes}' ; echo
[{"name":"registry-storage","persistentVolumeClaim":{"claimName":"pvc-registrycentralizado"}},{"name":"registry-tls","projected":{"defaultMode":420,"sources":[{"secret":{"name":"image-registry-tls"}}]}},{"emptyDir":{},"name":"ca-trust-extracted"},{"configMap":{"defaultMode":420,"name":"image-registry-certificates"},"name":"registry-certificates"},{"configMap":{"defaultMode":420,"items":[{"key":"ca-bundle.crt","path":"anchors/ca-bundle.crt"}],"name":"trusted-ca","optional":true},"name":"trusted-ca"},{"name":"installation-pull-secrets","secret":{"defaultMode":420,"items":[{"key":".dockerconfigjson","path":"config.json"}],"optional":true,"secretName":"installation-pull-secrets"}},{"name":"bound-sa-token","projected":{"defaultMode":420,"sources":[{"serviceAccountToken":{"audience":"openshift","expirationSeconds":3600,"path":"token"}}]}}]
[root@cadnpcldlx157 p585600]# oc get pvc -n openshift-image-registry
NAME                       STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   AGE
pvc-registrycentralizado   Bound    pv-registrycentralizado                    10000Gi    RWX            nfs-client     2y113d
registry                   Bound    pvc-86f79f1f-eace-4b5f-90e7-3d01ad8161f2   8Ti        RWO            nfs-client     2y81d
[root@cadnpcldlx157 p585600]# oc get pv $(oc get pvc -n openshift-image-registry -o jsonpath='{.items[0].spec.volumeName}') -o yaml | grep -A4 -E 'nfs:|server|path'
  nfs:
    path: /FS_REGISTRYCENTRALIZADO
    server: h6005v020.ad.caixa
  persistentVolumeReclaimPolicy: Retain
  storageClassName: nfs-client
  volumeMode: Filesystem
status:
[root@cadnpcldlx157 p585600]# oc get node cadnpcldlx1180
NAME             STATUS   ROLES    AGE    VERSION
cadnpcldlx1180   Ready    worker   491d   v1.23.5+3afdacb
[root@cadnpcldlx157 p585600]# oc describe node cadnpcldlx1180 | grep -A8 Conditions
Conditions:
  Type             Status  LastHeartbeatTime                 LastTransitionTime                Reason                       Message
  ----             ------  -----------------                 ------------------                ------                       -------
  MemoryPressure   False   Tue, 01 Dec 2026 15:45:42 -0300   Tue, 27 Oct 2026 15:41:52 -0300   KubeletHasSufficientMemory   kubelet has sufficient memory available
  DiskPressure     False   Tue, 01 Dec 2026 15:45:42 -0300   Tue, 01 Dec 2026 15:34:10 -0300   KubeletHasNoDiskPressure     kubelet has no disk pressure
  PIDPressure      False   Tue, 01 Dec 2026 15:45:42 -0300   Tue, 27 Oct 2026 15:41:52 -0300   KubeletHasSufficientPID      kubelet has sufficient PID available
  Ready            True    Tue, 01 Dec 2026 15:45:42 -0300   Tue, 27 Oct 2026 15:42:12 -0300   KubeletReady                 kubelet is posting ready status
Addresses:
  InternalIP:  10.121.105.95
[root@cadnpcldlx157 p585600]#
