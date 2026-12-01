h-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc version
oc v3.11.0+0cbc58b
kubernetes v1.11.0+d4cacc0
features: Basic-Auth GSSAPI Kerberos SPNEGO

Server https://api.nprd.caixa:6443
kubernetes v1.25.0-2824+27e744f55d2e99-dirty
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc get nodes -o wide | awk '{print $1, $6}'
NAME INTERNAL-IP
ceadecldlx001.nprd.caixa 10.116.208.19
ceadecldlx003.nprd.caixa 10.116.208.21
ceadecldlx004.nprd.caixa 10.116.208.23
ceadecldlx005.nprd.caixa 10.116.208.24
ceadecldlx006.nprd.caixa 10.116.208.25
ceadecldlx007.nprd.caixa 10.116.208.26
ceadecldlx008.nprd.caixa 10.116.208.27
ceadecldlx009.nprd.caixa 10.116.208.28
ceadecldlx010.nprd.caixa 10.116.208.29
ceadecldlx011.nprd.caixa 10.116.208.30
ceadecldlx012.nprd.caixa 10.116.208.31
ceadecldlx013.nprd.caixa 10.116.208.32
ceadecldlx014.nprd.caixa 10.116.208.33
ceadecldlx015.nprd.caixa 10.116.208.34
ceadecldlx016.nprd.caixa 10.116.208.35
ceadecldlx017.nprd.caixa 10.116.208.36
ceadecldlx019.nprd.caixa 10.116.208.39
ceadecldlx020.nprd.caixa 10.116.208.40
ceadecldlx021.nprd.caixa 10.116.208.41
ceadecldlx022.nprd.caixa 10.116.208.42
ceadecldlx023.nprd.caixa 10.116.208.43
ceadecldlx024.nprd.caixa 10.116.208.44
ceadecldlx025.nprd.caixa 10.116.208.45
ceadecldlx026.nprd.caixa 10.116.208.46
ceadecldlx027.nprd.caixa 10.116.208.47
ceadecldlx028.nprd.caixa 10.116.208.48
ceadecldlx029.nprd.caixa 10.116.208.49
ceadecldlx030.nprd.caixa 10.116.208.50
ceadecldlx031.nprd.caixa 10.116.208.51
ceadecldlx032.nprd.caixa 10.116.208.52
ceadecldlx033.nprd.caixa 10.116.208.53
ceadecldlx034.nprd.caixa 10.116.208.54
ceadecldlx035.nprd.caixa 10.116.208.55
ceadecldlx036.nprd.caixa 10.116.208.56
ceadecldlx037.nprd.caixa 10.116.208.57
ceadecldlx038.nprd.caixa 10.116.208.58
ceadecldlx039.nprd.caixa 10.116.208.59
ceadecldlx040.nprd.caixa 10.116.208.60
ceadecldlx041.nprd.caixa 10.116.208.61
ceadecldlx042.nprd.caixa 10.116.208.62
ceadecldlx043.nprd.caixa 10.116.208.63
ceadecldlx044.nprd.caixa 10.116.208.64
ceadecldlx045.nprd.caixa 10.116.208.65
ceadecldlx046.nprd.caixa 10.116.208.66
ceadecldlx047.nprd.caixa 10.116.208.67
ceadecldlx048.nprd.caixa 10.116.208.68
ceadecldlx049.nprd.caixa 10.116.208.69
ceadecldlx050.nprd.caixa 10.116.208.70
ceadecldlx051.nprd.caixa 10.116.208.71
ceadecldlx052.nprd.caixa 10.116.208.72
ceadecldlx053.nprd.caixa 10.116.208.73
ceadecldlx054.nprd.caixa 10.116.208.74
ceadecldlx055.nprd.caixa 10.116.208.75
ceadecldlx056.nprd.caixa 10.116.208.76
ceadecldlx057.nprd.caixa 10.116.208.77
ceadecldlx058.nprd.caixa 10.116.208.78
ceadecldlx059.nprd.caixa 10.116.208.79
ceadecldlx060.nprd.caixa 10.116.208.80
ceadecldlx061.nprd.caixa 10.116.208.81
ceadecldlx062.nprd.caixa 10.116.208.82
ceadecldlx063.nprd.caixa 10.116.208.83
ceadecldlx064.nprd.caixa 10.116.208.84
ceadecldlx065.nprd.caixa 10.116.208.85
ceadecldlx066.nprd.caixa 10.116.208.86
ceadecldlx067.nprd.caixa 10.116.208.87
ceadecldlx068.nprd.caixa 10.116.208.88
ceadecldlx069.nprd.caixa 10.116.208.89
ceadecldlx070.nprd.caixa 10.116.208.90
ceadecldlx071.nprd.caixa 10.116.208.91
ceadecldlx072.nprd.caixa 10.116.208.92
ceadecldlx073.nprd.caixa 10.116.208.93
ceadecldlx074.nprd.caixa 10.116.208.94
ceadecldlx075.nprd.caixa 10.116.208.95
ceadecldlx076.nprd.caixa 10.116.208.96
ceadecldlx077.nprd.caixa 10.116.208.97
ceadecldlx078.nprd.caixa 10.116.208.98
ceadecldlx079.nprd.caixa 10.116.208.99
ceadecldlx080.nprd.caixa 10.116.208.100
ceadecldlx081.nprd.caixa 10.116.208.101
ceadecldlx082.nprd.caixa 10.116.208.102
ceadecldlx083.nprd.caixa 10.116.208.103
ceadecldlx084.nprd.caixa 10.116.208.104
ceadecldlx085.nprd.caixa 10.116.208.105
ceadecldlx086.nprd.caixa 10.116.208.106
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ bash
[p585600@cadsvaprlx067 ~]$ IMG=$(oc get dc sitch-jsf-backend-des -n sitch-des -o jsonpath='{.spec.template.spec.containers[0].image}')
[p585600@cadsvaprlx067 ~]$
[p585600@cadsvaprlx067 ~]$ cat <<EOF | oc apply -f -
> apiVersion: v1
> kind: PersistentVolume
> metadata:
>   name: teste-sitch-fs-des
> spec:
>   capacity: {storage: 1Gi}
>   accessModes: [ReadWriteMany]
>   persistentVolumeReclaimPolicy: Retain
>   mountOptions: [nfsvers=3, hard]
>   nfs: {server: nprdnfs01.ad.caixa, path: /fs_sitch}
>   claimRef: {namespace: sitch-des, name: teste-sitch-fs-des}
> ---
> apiVersion: v1
> kind: PersistentVolumeClaim
> metadata: {name: teste-sitch-fs-des, namespace: sitch-des}
> spec:
>   accessModes: [ReadWriteMany]
>   resources: {requests: {storage: 1Gi}}
>   volumeName: teste-sitch-fs-des
>   storageClassName: ""
> ---
> apiVersion: v1
> kind: Pod
> metadata: {name: teste-sitch-fs, namespace: sitch-des}
> spec:
>   nodeName: ceadecldlx021.nprd.caixa
>   restartPolicy: Never
>   containers:
>   - name: t
>     image: $IMG
>     command: [sh, -c, 'id; df -h /mnt/t; ls -lan /mnt/t; touch /mnt/t/teste_esteira && echo ESCRITA OK && rm -f /mnt/t/teste_esteira; sleep 600']
>     volumeMounts: [{name: v, mountPath: /mnt/t}]
>   volumes: [{name: v, persistentVolumeClaim: {claimName: teste-sitch-fs-des}}]
> EOF
persistentvolume/teste-sitch-fs-des created
persistentvolumeclaim/teste-sitch-fs-des created
pod/teste-sitch-fs created
[p585600@cadsvaprlx067 ~]$
[p585600@cadsvaprlx067 ~]$
[p585600@cadsvaprlx067 ~]$
[p585600@cadsvaprlx067 ~]$
[p585600@cadsvaprlx067 ~]$ oc get pod teste-sitch-fs -n sitch-des
NAME             READY     STATUS    RESTARTS   AGE
teste-sitch-fs   1/1       Running   0          10s
[p585600@cadsvaprlx067 ~]$ oc logs teste-sitch-fs -n sitch-des
uid=185 gid=0(root) groups=0(root)
Filesystem                    Size  Used Avail Use% Mounted on
nprdnfs01.ad.caixa:/fs_sitch   50G     0   50G   0% /mnt/t
total 32
drwxrwxrwx. 2 1000446 1000516  0 Nov 27 19:18 .
drwxr-xr-x. 1       0       0 15 Dec  1 12:07 ..
ESCRITA OK
[p585600@cadsvaprlx067 ~]$ oc describe pod teste-sitch-fs -n sitch-des | sed -n '/Events/,$p'
E1201 12:07:47.133376   40457 describe.go:612] Unable to construct reference to '&core.Pod{TypeMeta:v1.TypeMeta{Kind:"", APIVersion:""}, ObjectMeta:v1.ObjectMeta{Name:"teste-sitch-fs", GenerateName:"", Namespace:"sitch-des", SelfLink:"", UID:"57655a59-2671-43f3-8f00-d30d6c14a14a", ResourceVersion:"2357491463", Generation:0, CreationTimestamp:v1.Time{Time:time.Time{wall:0x0, ext:63931734455, loc:(*time.Location)(0x49403c0)}}, DeletionTimestamp:(*v1.Time)(nil), DeletionGracePeriodSeconds:(*int64)(nil), Labels:map[string]string(nil), Annotations:map[string]string{"k8s.v1.cni.cncf.io/network-status":"[{\n    \"name\": \"openshift-sdn\",\n    \"interface\": \"eth0\",\n    \"ips\": [\n        \"25.3.9.233\"\n    ],\n    \"default\": true,\n    \"dns\": {}\n}]", "k8s.v1.cni.cncf.io/networks-status":"[{\n    \"name\": \"openshift-sdn\",\n    \"interface\": \"eth0\",\n    \"ips\": [\n        \"25.3.9.233\"\n    ],\n    \"default\": true,\n    \"dns\": {}\n}]", "kubectl.kubernetes.io/last-applied-configuration":"{\"apiVersion\":\"v1\",\"kind\":\"Pod\",\"metadata\":{\"annotations\":{},\"name\":\"teste-sitch-fs\",\"namespace\":\"sitch-des\"},\"spec\":{\"containers\":[{\"command\":[\"sh\",\"-c\",\"id; df -h /mnt/t; ls -lan /mnt/t; touch /mnt/t/teste_esteira \\u0026\\u0026 echo ESCRITA OK \\u0026\\u0026 rm -f /mnt/t/teste_esteira; sleep 600\"],\"image\":\"default-route-openshift-image-registry.apps.produtos4.caixa/build-images-ads/sitch-jsf-backend:1.0.0.0\",\"name\":\"t\",\"volumeMounts\":[{\"mountPath\":\"/mnt/t\",\"name\":\"v\"}]}],\"nodeName\":\"ceadecldlx021.nprd.caixa\",\"restartPolicy\":\"Never\",\"volumes\":[{\"name\":\"v\",\"persistentVolumeClaim\":{\"claimName\":\"teste-sitch-fs-des\"}}]}}\n", "openshift.io/scc":"anyuid"}, OwnerReferences:[]v1.OwnerReference(nil), Initializers:(*v1.Initializers)(nil), Finalizers:[]string(nil), ClusterName:""}, Spec:core.PodSpec{Volumes:[]core.Volume{core.Volume{Name:"v", VolumeSource:core.VolumeSource{HostPath:(*core.HostPathVolumeSource)(nil), EmptyDir:(*core.EmptyDirVolumeSource)(nil), GCEPersistentDisk:(*core.GCEPersistentDiskVolumeSource)(nil), AWSElasticBlockStore:(*core.AWSElasticBlockStoreVolumeSource)(nil), GitRepo:(*core.GitRepoVolumeSource)(nil), Secret:(*core.SecretVolumeSource)(nil), NFS:(*core.NFSVolumeSource)(nil), ISCSI:(*core.ISCSIVolumeSource)(nil), Glusterfs:(*core.GlusterfsVolumeSource)(nil), PersistentVolumeClaim:(*core.PersistentVolumeClaimVolumeSource)(0xc4219bf3c0), RBD:(*core.RBDVolumeSource)(nil), Quobyte:(*core.QuobyteVolumeSource)(nil), FlexVolume:(*core.FlexVolumeSource)(nil), Cinder:(*core.CinderVolumeSource)(nil), CephFS:(*core.CephFSVolumeSource)(nil), Flocker:(*core.FlockerVolumeSource)(nil), DownwardAPI:(*core.DownwardAPIVolumeSource)(nil), FC:(*core.FCVolumeSource)(nil), AzureFile:(*core.AzureFileVolumeSource)(nil), ConfigMap:(*core.ConfigMapVolumeSource)(nil), VsphereVolume:(*core.VsphereVirtualDiskVolumeSource)(nil), AzureDisk:(*core.AzureDiskVolumeSource)(nil), PhotonPersistentDisk:(*core.PhotonPersistentDiskVolumeSource)(nil), Projected:(*core.ProjectedVolumeSource)(nil), PortworxVolume:(*core.PortworxVolumeSource)(nil), ScaleIO:(*core.ScaleIOVolumeSource)(nil), StorageOS:(*core.StorageOSVolumeSource)(nil)}}, core.Volume{Name:"kube-api-access-l8s7s", VolumeSource:core.VolumeSource{HostPath:(*core.HostPathVolumeSource)(nil), EmptyDir:(*core.EmptyDirVolumeSource)(nil), GCEPersistentDisk:(*core.GCEPersistentDiskVolumeSource)(nil), AWSElasticBlockStore:(*core.AWSElasticBlockStoreVolumeSource)(nil), GitRepo:(*core.GitRepoVolumeSource)(nil), Secret:(*core.SecretVolumeSource)(nil), NFS:(*core.NFSVolumeSource)(nil), ISCSI:(*core.ISCSIVolumeSource)(nil), Glusterfs:(*core.GlusterfsVolumeSource)(nil), PersistentVolumeClaim:(*core.PersistentVolumeClaimVolumeSource)(nil), RBD:(*core.RBDVolumeSource)(nil), Quobyte:(*core.QuobyteVolumeSource)(nil), FlexVolume:(*core.FlexVolumeSource)(nil), Cinder:(*core.CinderVolumeSource)(nil), CephFS:(*core.CephFSVolumeSource)(nil), Flocker:(*core.FlockerVolumeSource)(nil), DownwardAPI:(*core.DownwardAPIVolumeSource)(nil), FC:(*core.FCVolumeSource)(nil), AzureFile:(*core.AzureFileVolumeSource)(nil), ConfigMap:(*core.ConfigMapVolumeSource)(nil), VsphereVolume:(*core.VsphereVirtualDiskVolumeSource)(nil), AzureDisk:(*core.AzureDiskVolumeSource)(nil), PhotonPersistentDisk:(*core.PhotonPersistentDiskVolumeSource)(nil), Projected:(*core.ProjectedVolumeSource)(0xc4219bf780), PortworxVolume:(*core.PortworxVolumeSource)(nil), ScaleIO:(*core.ScaleIOVolumeSource)(nil), StorageOS:(*core.StorageOSVolumeSource)(nil)}}}, InitContainers:[]core.Container(nil), Containers:[]core.Container{core.Container{Name:"t", Image:"default-route-openshift-image-registry.apps.produtos4.caixa/build-images-ads/sitch-jsf-backend:1.0.0.0", Command:[]string{"sh", "-c", "id; df -h /mnt/t; ls -lan /mnt/t; touch /mnt/t/teste_esteira && echo ESCRITA OK && rm -f /mnt/t/teste_esteira; sleep 600"}, Args:[]string(nil), WorkingDir:"", Ports:[]core.ContainerPort(nil), EnvFrom:[]core.EnvFromSource(nil), Env:[]core.EnvVar(nil), Resources:core.ResourceRequirements{Limits:core.ResourceList(nil), Requests:core.ResourceList(nil)}, VolumeMounts:[]core.VolumeMount{core.VolumeMount{Name:"v", ReadOnly:false, MountPath:"/mnt/t", SubPath:"", MountPropagation:(*core.MountPropagationMode)(nil)}, core.VolumeMount{Name:"kube-api-access-l8s7s", ReadOnly:true, MountPath:"/var/run/secrets/kubernetes.io/serviceaccount", SubPath:"", MountPropagation:(*core.MountPropagationMode)(nil)}}, VolumeDevices:[]core.VolumeDevice(nil), LivenessProbe:(*core.Probe)(nil), ReadinessProbe:(*core.Probe)(nil), Lifecycle:(*core.Lifecycle)(nil), TerminationMessagePath:"/dev/termination-log", TerminationMessagePolicy:"File", ImagePullPolicy:"IfNotPresent", SecurityContext:(*core.SecurityContext)(0xc4219bc4c0), Stdin:false, StdinOnce:false, TTY:false}}, RestartPolicy:"Never", TerminationGracePeriodSeconds:(*int64)(0xc4219c46d0), ActiveDeadlineSeconds:(*int64)(nil), DNSPolicy:"ClusterFirst", NodeSelector:map[string]string(nil), ServiceAccountName:"default", AutomountServiceAccountToken:(*bool)(nil), NodeName:"ceadecldlx021.nprd.caixa", SecurityContext:(*core.PodSecurityContext)(0xc420a0e7e0), ImagePullSecrets:[]core.LocalObjectReference{core.LocalObjectReference{Name:"default-dockercfg-hqq8n"}}, Hostname:"", Subdomain:"", Affinity:(*core.Affinity)(nil), SchedulerName:"default-scheduler", Tolerations:[]core.Toleration{core.Toleration{Key:"node.kubernetes.io/not-ready", Operator:"Exists", Value:"", Effect:"NoExecute", TolerationSeconds:(*int64)(0xc4219c4780)}, core.Toleration{Key:"node.kubernetes.io/unreachable", Operator:"Exists", Value:"", Effect:"NoExecute", TolerationSeconds:(*int64)(0xc4219c47a0)}}, HostAliases:[]core.HostAlias(nil), PriorityClassName:"", Priority:(*int32)(0xc4219c47b0), DNSConfig:(*core.PodDNSConfig)(nil), ReadinessGates:[]core.PodReadinessGate(nil)}, Status:core.PodStatus{Phase:"Running", Conditions:[]core.PodCondition{core.PodCondition{Type:"Initialized", Status:"True", LastProbeTime:v1.Time{Time:time.Time{wall:0x0, ext:0, loc:(*time.Location)(nil)}}, LastTransitionTime:v1.Time{Time:time.Time{wall:0x0, ext:63931734455, loc:(*time.Location)(0x49403c0)}}, Reason:"", Message:""}, core.PodCondition{Type:"Ready", Status:"True", LastProbeTime:v1.Time{Time:time.Time{wall:0x0, ext:0, loc:(*time.Location)(nil)}}, LastTransitionTime:v1.Time{Time:time.Time{wall:0x0, ext:63931734458, loc:(*time.Location)(0x49403c0)}}, Reason:"", Message:""}, core.PodCondition{Type:"ContainersReady", Status:"True", LastProbeTime:v1.Time{Time:time.Time{wall:0x0, ext:0, loc:(*time.Location)(nil)}}, LastTransitionTime:v1.Time{Time:time.Time{wall:0x0, ext:63931734458, loc:(*time.Location)(0x49403c0)}}, Reason:"", Message:""}, core.PodCondition{Type:"PodScheduled", Status:"True", LastProbeTime:v1.Time{Time:time.Time{wall:0x0, ext:0, loc:(*time.Location)(nil)}}, LastTransitionTime:v1.Time{Time:time.Time{wall:0x0, ext:63931734455, loc:(*time.Location)(0x49403c0)}}, Reason:"", Message:""}}, Message:"", Reason:"", NominatedNodeName:"", HostIP:"10.116.208.41", PodIP:"25.3.9.233", StartTime:(*v1.Time)(0xc4219bf700), QOSClass:"BestEffort", InitContainerStatuses:[]core.ContainerStatus(nil), ContainerStatuses:[]core.ContainerStatus{core.ContainerStatus{Name:"t", State:core.ContainerState{Waiting:(*core.ContainerStateWaiting)(nil), Running:(*core.ContainerStateRunning)(0xc4219bf740), Terminated:(*core.ContainerStateTerminated)(nil)}, LastTerminationState:core.ContainerState{Waiting:(*core.ContainerStateWaiting)(nil), Running:(*core.ContainerStateRunning)(nil), Terminated:(*core.ContainerStateTerminated)(nil)}, Ready:true, RestartCount:0, Image:"default-route-openshift-image-registry.apps.produtos4.caixa/build-images-ads/sitch-jsf-backend:1.0.0.0", ImageID:"default-route-openshift-image-registry.apps.produtos4.caixa/build-images-ads/sitch-jsf-backend@sha256:14b9d09a92bb58a6216d3fc10bee7c7cc9b4ce62b090245fdbf2c1852579b35d", ContainerID:"cri-o://a16ffcd75529d5aff321099157104f3c53311cabfc5e0d329f669846c67d474d"}}}}': selfLink was empty, can't make reference
[p585600@cadsvaprlx067 ~]$
[p585600@cadsvaprlx067 ~]$
[p585600@cadsvaprlx067 ~]$
[p585600@cadsvaprlx067 ~]$
[p585600@cadsvaprlx067 ~]$ oc delete pod teste-sitch-fs -n sitch-des
pod "teste-sitch-fs" deleted
[p585600@cadsvaprlx067 ~]$ oc delete pvc teste-sitch-fs-des -n sitch-des
persistentvolumeclaim "teste-sitch-fs-des" deleted
[p585600@cadsvaprlx067 ~]$ oc delete pv teste-sitch-fs-des
persistentvolume "teste-sitch-fs-des" deleted
[p585600@cadsvaprlx067 ~]$
