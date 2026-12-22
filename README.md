4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc get pods -n sideo-des | grep des4
sideo-backend-des4-des-6-deploy              0/1       Error       0          6d1h
sideo-backend-des4-des-7-deploy              1/1       Running     0          108s
sideo-backend-des4-des-7-p7c2p               0/1       Running     0          105s
sideo-frontend-des4-des-2-deploy             0/1       Completed   0          12d
sideo-frontend-des4-des-3-deploy             0/1       Completed   0          5d20h
-sh-4.2$ oc describe pod sideo-backend-des4-des-7-p7c2p -n sideo-des
E1222 13:11:45.821750  121098 describe.go:612] Unable to construct reference to '&core.Pod{TypeMeta:v1.TypeMeta{Kind:"", APIVersion:""}, ObjectMeta:v1.ObjectMeta{Name:"sideo-backend-des4-des-7-p7c2p", GenerateName:"sideo-backend-des4-des-7-", Namespace:"sideo-des", SelfLink:"", UID:"c56f8297-c39a-4992-98c3-2d6d4211a526", ResourceVersion:"2401754914", Generation:0, CreationTimestamp:v1.Time{Time:time.Time{wall:0x0, ext:63933552600, loc:(*time.Location)(0x49403c0)}}, DeletionTimestamp:(*v1.Time)(nil), DeletionGracePeriodSeconds:(*int64)(nil), Labels:map[string]string{"deploymentconfig":"sideo-backend-des4-des", "name":"sideo-backend-des4-des", "CGC_DES":"7390", "CGC_OPS":"7259", "app":"sideo-backend-des4-des", "deployment":"sideo-backend-des4-des-7"}, Annotations:map[string]string{"openshift.io/deployment.name":"sideo-backend-des4-des-7", "openshift.io/scc":"anyuid", "k8s.v1.cni.cncf.io/network-status":"[{\n    \"name\": \"openshift-sdn\",\n    \"interface\": \"eth0\",\n    \"ips\": [\n        \"25.0.16.29\"\n    ],\n    \"default\": true,\n    \"dns\": {}\n}]", "k8s.v1.cni.cncf.io/networks-status":"[{\n    \"name\": \"openshift-sdn\",\n    \"interface\": \"eth0\",\n    \"ips\": [\n        \"25.0.16.29\"\n    ],\n    \"default\": true,\n    \"dns\": {}\n}]", "openshift.io/deployment-config.latest-version":"7", "openshift.io/deployment-config.name":"sideo-backend-des4-des"}, OwnerReferences:[]v1.OwnerReference{v1.OwnerReference{APIVersion:"v1", Kind:"ReplicationController", Name:"sideo-backend-des4-des-7", UID:"5f88adba-466e-42ee-b972-7049a8352394", Controller:(*bool)(0xc42052641a), BlockOwnerDeletion:(*bool)(0xc42052641b)}}, Initializers:(*v1.Initializers)(nil), Finalizers:[]string(nil), ClusterName:""}, Spec:core.PodSpec{Volumes:[]core.Volume{core.Volume{Name:"sideo-backend-des4-data-des", VolumeSource:core.VolumeSource{HostPath:(*core.HostPathVolumeSource)(nil), EmptyDir:(*core.EmptyDirVolumeSource)(nil), GCEPersistentDisk:(*core.GCEPersistentDiskVolumeSource)(nil), AWSElasticBlockStore:(*core.AWSElasticBlockStoreVolumeSource)(nil), GitRepo:(*core.GitRepoVolumeSource)(nil), Secret:(*core.SecretVolumeSource)(nil), NFS:(*core.NFSVolumeSource)(nil), ISCSI:(*core.ISCSIVolumeSource)(nil), Glusterfs:(*core.GlusterfsVolumeSource)(nil), PersistentVolumeClaim:(*core.PersistentVolumeClaimVolumeSource)(0xc4212a8360), RBD:(*core.RBDVolumeSource)(nil), Quobyte:(*core.QuobyteVolumeSource)(nil), FlexVolume:(*core.FlexVolumeSource)(nil), Cinder:(*core.CinderVolumeSource)(nil), CephFS:(*core.CephFSVolumeSource)(nil), Flocker:(*core.FlockerVolumeSource)(nil), DownwardAPI:(*core.DownwardAPIVolumeSource)(nil), FC:(*core.FCVolumeSource)(nil), AzureFile:(*core.AzureFileVolumeSource)(nil), ConfigMap:(*core.ConfigMapVolumeSource)(nil), VsphereVolume:(*core.VsphereVirtualDiskVolumeSource)(nil), AzureDisk:(*core.AzureDiskVolumeSource)(nil), PhotonPersistentDisk:(*core.PhotonPersistentDiskVolumeSource)(nil), Projected:(*core.ProjectedVolumeSource)(nil), PortworxVolume:(*core.PortworxVolumeSource)(nil), ScaleIO:(*core.ScaleIOVolumeSource)(nil), StorageOS:(*core.StorageOSVolumeSource)(nil)}}, core.Volume{Name:"caixa-truststore-acteste-nprd", VolumeSource:core.VolumeSource{HostPath:(*core.HostPathVolumeSource)(nil), EmptyDir:(*core.EmptyDirVolumeSource)(nil), GCEPersistentDisk:(*core.GCEPersistentDiskVolumeSource)(nil), AWSElasticBlockStore:(*core.AWSElasticBlockStoreVolumeSource)(nil), GitRepo:(*core.GitRepoVolumeSource)(nil), Secret:(*core.SecretVolumeSource)(0xc420c11f00), NFS:(*core.NFSVolumeSource)(nil), ISCSI:(*core.ISCSIVolumeSource)(nil), Glusterfs:(*core.GlusterfsVolumeSource)(nil), PersistentVolumeClaim:(*core.PersistentVolumeClaimVolumeSource)(nil), RBD:(*core.RBDVolumeSource)(nil), Quobyte:(*core.QuobyteVolumeSource)(nil), FlexVolume:(*core.FlexVolumeSource)(nil), Cinder:(*core.CinderVolumeSource)(nil), CephFS:(*core.CephFSVolumeSource)(nil), Flocker:(*core.FlockerVolumeSource)(nil), DownwardAPI:(*core.DownwardAPIVolumeSource)(nil), FC:(*core.FCVolumeSource)(nil), AzureFile:(*core.AzureFileVolumeSource)(nil), ConfigMap:(*core.ConfigMapVolumeSource)(nil), VsphereVolume:(*core.VsphereVirtualDiskVolumeSource)(nil), AzureDisk:(*core.AzureDiskVolumeSource)(nil), PhotonPersistentDisk:(*core.PhotonPersistentDiskVolumeSource)(nil), Projected:(*core.ProjectedVolumeSource)(nil), PortworxVolume:(*core.PortworxVolumeSource)(nil), ScaleIO:(*core.ScaleIOVolumeSource)(nil), StorageOS:(*core.StorageOSVolumeSource)(nil)}}, core.Volume{Name:"sideo-b3", VolumeSource:core.VolumeSource{HostPath:(*core.HostPathVolumeSource)(nil), EmptyDir:(*core.EmptyDirVolumeSource)(nil), GCEPersistentDisk:(*core.GCEPersistentDiskVolumeSource)(nil), AWSElasticBlockStore:(*core.AWSElasticBlockStoreVolumeSource)(nil), GitRepo:(*core.GitRepoVolumeSource)(nil), Secret:(*core.SecretVolumeSource)(0xc420c11f40), NFS:(*core.NFSVolumeSource)(nil), ISCSI:(*core.ISCSIVolumeSource)(nil), Glusterfs:(*core.GlusterfsVolumeSource)(nil), PersistentVolumeClaim:(*core.PersistentVolumeClaimVolumeSource)(nil), RBD:(*core.RBDVolumeSource)(nil), Quobyte:(*core.QuobyteVolumeSource)(nil), FlexVolume:(*core.FlexVolumeSource)(nil), Cinder:(*core.CinderVolumeSource)(nil), CephFS:(*core.CephFSVolumeSource)(nil), Flocker:(*core.FlockerVolumeSource)(nil), DownwardAPI:(*core.DownwardAPIVolumeSource)(nil), FC:(*core.FCVolumeSource)(nil), AzureFile:(*core.AzureFileVolumeSource)(nil), ConfigMap:(*core.ConfigMapVolumeSource)(nil), VsphereVolume:(*core.VsphereVirtualDiskVolumeSource)(nil), AzureDisk:(*core.AzureDiskVolumeSource)(nil), PhotonPersistentDisk:(*core.PhotonPersistentDiskVolumeSource)(nil), Projected:(*core.ProjectedVolumeSource)(nil), PortworxVolume:(*core.PortworxVolumeSource)(nil), ScaleIO:(*core.ScaleIOVolumeSource)(nil), StorageOS:(*core.StorageOSVolumeSource)(nil)}}, core.Volume{Name:"sideo27-caixa-truststore-acteste-nprd", VolumeSource:core.VolumeSource{HostPath:(*core.HostPathVolumeSource)(nil), EmptyDir:(*core.EmptyDirVolumeSource)(nil), GCEPersistentDisk:(*core.GCEPersistentDiskVolumeSource)(nil), AWSElasticBlockStore:(*core.AWSElasticBlockStoreVolumeSource)(nil), GitRepo:(*core.GitRepoVolumeSource)(nil), Secret:(*core.SecretVolumeSource)(0xc420c11f80), NFS:(*core.NFSVolumeSource)(nil), ISCSI:(*core.ISCSIVolumeSource)(nil), Glusterfs:(*core.GlusterfsVolumeSource)(nil), PersistentVolumeClaim:(*core.PersistentVolumeClaimVolumeSource)(nil), RBD:(*core.RBDVolumeSource)(nil), Quobyte:(*core.QuobyteVolumeSource)(nil), FlexVolume:(*core.FlexVolumeSource)(nil), Cinder:(*core.CinderVolumeSource)(nil), CephFS:(*core.CephFSVolumeSource)(nil), Flocker:(*core.FlockerVolumeSource)(nil), DownwardAPI:(*core.DownwardAPIVolumeSource)(nil), FC:(*core.FCVolumeSource)(nil), AzureFile:(*core.AzureFileVolumeSource)(nil), ConfigMap:(*core.ConfigMapVolumeSource)(nil), VsphereVolume:(*core.VsphereVirtualDiskVolumeSource)(nil), AzureDisk:(*core.AzureDiskVolumeSource)(nil), PhotonPersistentDisk:(*core.PhotonPersistentDiskVolumeSource)(nil), Projected:(*core.ProjectedVolumeSource)(nil), PortworxVolume:(*core.PortworxVolumeSource)(nil), ScaleIO:(*core.ScaleIOVolumeSource)(nil), StorageOS:(*core.StorageOSVolumeSource)(nil)}}, core.Volume{Name:"kube-api-access-xzp6f", VolumeSource:core.VolumeSource{HostPath:(*core.HostPathVolumeSource)(nil), EmptyDir:(*core.EmptyDirVolumeSource)(nil), GCEPersistentDisk:(*core.GCEPersistentDiskVolumeSource)(nil), AWSElasticBlockStore:(*core.AWSElasticBlockStoreVolumeSource)(nil), GitRepo:(*core.GitRepoVolumeSource)(nil), Secret:(*core.SecretVolumeSource)(nil), NFS:(*core.NFSVolumeSource)(nil), ISCSI:(*core.ISCSIVolumeSource)(nil), Glusterfs:(*core.GlusterfsVolumeSource)(nil), PersistentVolumeClaim:(*core.PersistentVolumeClaimVolumeSource)(nil), RBD:(*core.RBDVolumeSource)(nil), Quobyte:(*core.QuobyteVolumeSource)(nil), FlexVolume:(*core.FlexVolumeSource)(nil), Cinder:(*core.CinderVolumeSource)(nil), CephFS:(*core.CephFSVolumeSource)(nil), Flocker:(*core.FlockerVolumeSource)(nil), DownwardAPI:(*core.DownwardAPIVolumeSource)(nil), FC:(*core.FCVolumeSource)(nil), AzureFile:(*core.AzureFileVolumeSource)(nil), ConfigMap:(*core.ConfigMapVolumeSource)(nil), VsphereVolume:(*core.VsphereVirtualDiskVolumeSource)(nil), AzureDisk:(*core.AzureDiskVolumeSource)(nil), PhotonPersistentDisk:(*core.PhotonPersistentDiskVolumeSource)(nil), Projected:(*core.ProjectedVolumeSource)(0xc4212a8880), PortworxVolume:(*core.PortworxVolumeSource)(nil), ScaleIO:(*core.ScaleIOVolumeSource)(nil), StorageOS:(*core.StorageOSVolumeSource)(nil)}}}, InitContainers:[]core.Container(nil), Containers:[]core.Container{core.Container{Name:"sideo-backend-des4-des", Image:"default-route-openshift-image-registry.apps.produtos4.caixa/build-images-ads/sideo-backend:1.0.33.10", Command:[]string(nil), Args:[]string(nil), WorkingDir:"", Ports:[]core.ContainerPort{core.ContainerPort{Name:"", HostPort:0, ContainerPort:8080, Protocol:"TCP", HostIP:""}}, EnvFrom:[]core.EnvFromSource(nil), Env:[]core.EnvVar{core.EnvVar{Name:"TZ", Value:"America/Sao_Paulo", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"ADMINISTRADOR", Value:"DEO_MASTER", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"API_MANAGER", Value:"https://api.des.caixa:8443", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"API_MANAGER_KEY", Value:"l7ab50a99eb17043d6837cee5cd9149127", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"APPLICATIONINSIGHTS_CONNECTION_STRING", Value:"InstrumentationKey=af499966-a437-4fed-9f90-b415f82a8004;IngestionEndpoint=https://brazilsouth-1.in.applicationinsights.azure.com/;LiveEndpoint=https://brazilsouth.livediagnostics.monitor.azure.com/;ApplicationId=a01e21cf-4bd6-4cc1-a2ae-ee472b949e35", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"APPLICATIONINSIGHTS_INSTRUMENTATION_LOGGING_LEVEL", Value:"DEBUG", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"APPLICATIONINSIGHTS_PROXY", Value:"http://proxydes.caixa:80", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"APPLICATIONINSIGHTS_ROLE_NAME", Value:"SIDEO-BACKEND-DES4", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"APPLICATIONINSIGHTS_SAMPLING_PERCENTAGE", Value:"100", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"APPLICATIONINSIGHTS_SELF_DIAGNOSTICS_LEVEL", Value:"INFO", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"CORS_ORIGINS", Value:"https://sideo-frontend-des4-des.apps.nprd.caixa", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"HTTPS_PROXY", Value:"http://proxydes.caixa:80", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"HTTP_PROXY", Value:"http://proxydes.caixa:80", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"JAVA_OPTIONS_APPEND", Value:"-Xms2048m -Xmx2048m -Djavax.net.ssl.trustStore=/deployments/sideo27-caixa-truststore-acteste-nprd.jks -Djavax.net.ssl.trustStorePassword=changeit -Djavax.net.ssl.trustStoreType=jks", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"LOGS_LEVEL", Value:"DEBUG", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"NO_PROXY", Value:"*.caixa", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"QUARKUS_DATASOURCE_DB-KIND", Value:"db2", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"QUARKUS_DATASOURCE_DEVSERVICES_ENABLED", Value:"false", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"QUARKUS_DATASOURCE_JDBC_DRIVER", Value:"com.ibm.db2.jcc.DB2Driver", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"QUARKUS_DATASOURCE_JDBC_URL", Value:"jdbc:db2://10.192.224.76:5021/CSD1", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"QUARKUS_DATASOURCE_USERNAME", Value:"SDEODB02", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"QUARKUS_HIBERNATE-ORM_DATABASE_DEFAULT-SCHEMA", Value:"DEC", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"QUARKUS_HIBERNATE-ORM_DIALECT", Value:"org.hibernate.dialect.DB2zDialect", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"QUARKUS_HIBERNATE-ORM_VALIDATE-IN-DEV-MODE", Value:"true", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"QUARKUS_HTTP_ACCESS-LOG_ENABLED", Value:"true", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"QUARKUS_HTTP_AUTH_PERMISSION_PERMIT-OPENAPI_PATHS", Value:"/q/openapi/*", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"QUARKUS_HTTP_AUTH_PERMISSION_PERMIT-OPENAPI_POLICY", Value:"permit", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"QUARKUS_HTTP_AUTH_PERMISSION_PERMIT-SWAGGER_PATHS", Value:"/q/swagger-ui/*", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"QUARKUS_HTTP_AUTH_PERMISSION_PERMIT-SWAGGER_POLICY", Value:"permit", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"QUARKUS_HTTP_CORS", Value:"true", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"QUARKUS_HTTP_CORS_ACCESS-CONTROL-ALLOW-CREDENTIALS", Value:"true", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"QUARKUS_HTTP_CORS_HEADERS", Value:"Authorization,Content-Type,tipo", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"QUARKUS_HTTP_CORS_METHODS", Value:"GET,POST,PUT,DELETE,OPTIONS", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"QUARKUS_HTTP_CORS_ORIGINS", Value:"https://sideo-frontend-des4-des.apps.nprd.caixa", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"QUARKUS_HTTP_PORT", Value:"8881", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"QUARKUS_OIDC-CLIENT_AUTH-SERVER-URL", Value:"https://login.des.caixa/auth/realms/intranet", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"QUARKUS_OIDC-CLIENT_CLIENT-ID", Value:"cli-ser-deo", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"QUARKUS_OIDC-CLIENT_CREDENTIALS_SECRET", Value:"92b47e66-2de3-4909-bed1-6c780b2fc5fb", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"QUARKUS_OIDC_AUTH-SERVER-URL", Value:"https://login.des.caixa/auth/realms/intranet", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"QUARKUS_OIDC_CLIENT_AUTH_SERVER_URL", Value:"https://login.des.caixa/auth/realms/intranet", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"QUARKUS_OIDC_INTERNET_AUTH-SERVER-URL", Value:"https://logindes.caixa.gov.br/auth/realms/internet", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"QUARKUS_OIDC_INTERNET_AUTH_SERVER_URL", Value:"https://login.des.caixa/auth/realms/intranet", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"QUARKUS_REST-CLIENT_APIMANAGER_CONNECT-TIMEOUT", Value:"10000", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"QUARKUS_REST-CLIENT_APIMANAGER_CONNECTION-POOL-SIZE", Value:"32", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"QUARKUS_REST-CLIENT_APIMANAGER_READ-TIMEOUT", Value:"10000", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"QUARKUS_REST-CLIENT_APIMANAGER_URL", Value:"https://api.des.caixa:8443", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"QUARKUS_REST-CLIENT_ENCERRAMENTOCONTAS_URL", Value:"https://sideo-encerramento-de-contas-des.apps.nprd.caixa", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"QUARKUS_REST-CLIENT_SSO_URL", Value:"https://login.des.caixa/auth/realms/intranet/protocol/openid-connect/token", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"QUARKUS_REST_CLIENT_APIMANAGER_CONNECTION_POOL_SIZE", Value:"32", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"QUARKUS_REST_CLIENT_APIMANAGER_CONNECT_TIMEOUT", Value:"10000", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"QUARKUS_REST_CLIENT_APIMANAGER_URL", Value:"https://api.des.caixa:8443", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"QUARKUS_SMALLRYE-HEALTH_ROOT-PATH", Value:"health", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"QUARKUS_SMALLRYE_HEALTH_ROOT_PATH", Value:"/health", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"QUARKUS_SWAGGER-UI_ALWAYS-INCLUDE", Value:"false", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"QUARKUS_SWAGGER-UI_ENABLE", Value:"true", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"QUARKUS_SWAGGER_UI_ALWAYS_INCLUDE", Value:"false", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"QUARKUS_SWAGGER_UI_ENABLE", Value:"true", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"QUARKUS_VAULT_DEVSERVICES_ENABLED", Value:"false", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"SIDEO_AMBIENTE", Value:"des", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"QUARKUS_DATASOURCE_PASSWORD", Value:"", ValueFrom:(*core.EnvVarSource)(0xc4212a8640)}, core.EnvVar{Name:"SIDEO_CLIENT_SECRET", Value:"", ValueFrom:(*core.EnvVarSource)(0xc4212a8660)}}, Resources:core.ResourceRequirements{Limits:core.ResourceList{"cpu":resource.Quantity{i:resource.int64Amount{value:1, scale:0}, d:resource.infDecAmount{Dec:(*inf.Dec)(nil)}, s:"1", Format:"DecimalSI"}, "memory":resource.Quantity{i:resource.int64Amount{value:4294967296, scale:0}, d:resource.infDecAmount{Dec:(*inf.Dec)(nil)}, s:"4Gi", Format:"BinarySI"}}, Requests:core.ResourceList{"cpu":resource.Quantity{i:resource.int64Amount{value:30, scale:-3}, d:resource.infDecAmount{Dec:(*inf.Dec)(nil)}, s:"30m", Format:"DecimalSI"}, "memory":resource.Quantity{i:resource.int64Amount{value:536870912, scale:0}, d:resource.infDecAmount{Dec:(*inf.Dec)(nil)}, s:"", Format:"BinarySI"}}}, VolumeMounts:[]core.VolumeMount{core.VolumeMount{Name:"sideo-backend-des4-data-des", ReadOnly:false, MountPath:"/sideo", SubPath:"", MountPropagation:(*core.MountPropagationMode)(nil)}, core.VolumeMount{Name:"caixa-truststore-acteste-nprd", ReadOnly:false, MountPath:"/deployments/caixa-truststore-acteste-nprd.jks", SubPath:"caixa-truststore-acteste-nprd.jks", MountPropagation:(*core.MountPropagationMode)(nil)}, core.VolumeMount{Name:"sideo-b3", ReadOnly:false, MountPath:"/deployments/sideo_b3.p12", SubPath:"sideo_b3.p12", MountPropagation:(*core.MountPropagationMode)(nil)}, core.VolumeMount{Name:"sideo27-caixa-truststore-acteste-nprd", ReadOnly:false, MountPath:"/deployments/sideo27-caixa-truststore-acteste-nprd.jks", SubPath:"sideo27-caixa-truststore-acteste-nprd.jks", MountPropagation:(*core.MountPropagationMode)(nil)}, core.VolumeMount{Name:"kube-api-access-xzp6f", ReadOnly:true, MountPath:"/var/run/secrets/kubernetes.io/serviceaccount", SubPath:"", MountPropagation:(*core.MountPropagationMode)(nil)}}, VolumeDevices:[]core.VolumeDevice(nil), LivenessProbe:(*core.Probe)(0xc4212d4180), ReadinessProbe:(*core.Probe)(0xc4212d41b0), Lifecycle:(*core.Lifecycle)(nil), TerminationMessagePath:"/dev/termination-log", TerminationMessagePolicy:"File", ImagePullPolicy:"Always", SecurityContext:(*core.SecurityContext)(0xc420b46340), Stdin:false, StdinOnce:false, TTY:false}}, RestartPolicy:"Always", TerminationGracePeriodSeconds:(*int64)(0xc420527fd8), ActiveDeadlineSeconds:(*int64)(nil), DNSPolicy:"ClusterFirst", NodeSelector:map[string]string(nil), ServiceAccountName:"default", AutomountServiceAccountToken:(*bool)(nil), NodeName:"ceadecldlx036.nprd.caixa", SecurityContext:(*core.PodSecurityContext)(0xc420ae0af0), ImagePullSecrets:[]core.LocalObjectReference{core.LocalObjectReference{Name:"registry-secret"}}, Hostname:"", Subdomain:"", Affinity:(*core.Affinity)(nil), SchedulerName:"default-scheduler", Tolerations:[]core.Toleration{core.Toleration{Key:"node.kubernetes.io/not-ready", Operator:"Exists", Value:"", Effect:"NoExecute", TolerationSeconds:(*int64)(0xc420540100)}, core.Toleration{Key:"node.kubernetes.io/unreachable", Operator:"Exists", Value:"", Effect:"NoExecute", TolerationSeconds:(*int64)(0xc420540120)}, core.Toleration{Key:"node.kubernetes.io/memory-pressure", Operator:"Exists", Value:"", Effect:"NoSchedule", TolerationSeconds:(*int64)(nil)}}, HostAliases:[]core.HostAlias(nil), PriorityClassName:"", Priority:(*int32)(0xc420540298), DNSConfig:(*core.PodDNSConfig)(nil), ReadinessGates:[]core.PodReadinessGate(nil)}, Status:core.PodStatus{Phase:"Running", Conditions:[]core.PodCondition{core.PodCondition{Type:"Initialized", Status:"True", LastProbeTime:v1.Time{Time:time.Time{wall:0x0, ext:0, loc:(*time.Location)(nil)}}, LastTransitionTime:v1.Time{Time:time.Time{wall:0x0, ext:63933552600, loc:(*time.Location)(0x49403c0)}}, Reason:"", Message:""}, core.PodCondition{Type:"Ready", Status:"False", LastProbeTime:v1.Time{Time:time.Time{wall:0x0, ext:0, loc:(*time.Location)(nil)}}, LastTransitionTime:v1.Time{Time:time.Time{wall:0x0, ext:63933552600, loc:(*time.Location)(0x49403c0)}}, Reason:"ContainersNotReady", Message:"containers with unready status: [sideo-backend-des4-des]"}, core.PodCondition{Type:"ContainersReady", Status:"False", LastProbeTime:v1.Time{Time:time.Time{wall:0x0, ext:0, loc:(*time.Location)(nil)}}, LastTransitionTime:v1.Time{Time:time.Time{wall:0x0, ext:63933552600, loc:(*time.Location)(0x49403c0)}}, Reason:"ContainersNotReady", Message:"containers with unready status: [sideo-backend-des4-des]"}, core.PodCondition{Type:"PodScheduled", Status:"True", LastProbeTime:v1.Time{Time:time.Time{wall:0x0, ext:0, loc:(*time.Location)(nil)}}, LastTransitionTime:v1.Time{Time:time.Time{wall:0x0, ext:63933552600, loc:(*time.Location)(0x49403c0)}}, Reason:"", Message:""}}, Message:"", Reason:"", NominatedNodeName:"", HostIP:"10.116.208.56", PodIP:"25.0.16.29", StartTime:(*v1.Time)(0xc4212a8800), QOSClass:"Burstable", InitContainerStatuses:[]core.ContainerStatus(nil), ContainerStatuses:[]core.ContainerStatus{core.ContainerStatus{Name:"sideo-backend-des4-des", State:core.ContainerState{Waiting:(*core.ContainerStateWaiting)(nil), Running:(*core.ContainerStateRunning)(0xc4212a8840), Terminated:(*core.ContainerStateTerminated)(nil)}, LastTerminationState:core.ContainerState{Waiting:(*core.ContainerStateWaiting)(nil), Running:(*core.ContainerStateRunning)(nil), Terminated:(*core.ContainerStateTerminated)(nil)}, Ready:false, RestartCount:0, Image:"default-route-openshift-image-registry.apps.produtos4.caixa/build-images-ads/sideo-backend:1.0.33.10", ImageID:"default-route-openshift-image-registry.apps.produtos4.caixa/build-images-ads/sideo-backend@sha256:9c1faf24a1a9632112c35def44a1159e5e460933bae041a56ebec1891b5e79b7", ContainerID:"cri-o://3c845f428ca09ab6c0da12c02bed4f2cfd3b3deccd1258324fd03aafc7863cf0"}}}}': selfLink was empty, can't make reference
Name:               sideo-backend-des4-des-7-p7c2p
Namespace:          sideo-des
Priority:           0
PriorityClassName:  <none>
Node:               ceadecldlx036.nprd.caixa/10.116.208.56
Start Time:         Tue, 22 Dec 2026 13:10:00 -0300
Labels:             CGC_DES=7390
                    CGC_OPS=7259
                    app=sideo-backend-des4-des
                    deployment=sideo-backend-des4-des-7
                    deploymentconfig=sideo-backend-des4-des
                    name=sideo-backend-des4-des
Annotations:        k8s.v1.cni.cncf.io/network-status=[{
    "name": "openshift-sdn",
    "interface": "eth0",
    "ips": [
        "25.0.16.29"
    ],
    "default": true,
    "dns": {}
}]
  k8s.v1.cni.cncf.io/networks-status=[{
    "name": "openshift-sdn",
    "interface": "eth0",
    "ips": [
        "25.0.16.29"
    ],
    "default": true,
    "dns": {}
}]
                openshift.io/deployment-config.latest-version=7
                openshift.io/deployment-config.name=sideo-backend-des4-des
                openshift.io/deployment.name=sideo-backend-des4-des-7
                openshift.io/scc=anyuid
Status:         Running
IP:             25.0.16.29
Controlled By:  ReplicationController/sideo-backend-des4-des-7
Containers:
  sideo-backend-des4-des:
    Container ID:   cri-o://3c845f428ca09ab6c0da12c02bed4f2cfd3b3deccd1258324fd03aafc7863cf0
    Image:          default-route-openshift-image-registry.apps.produtos4.caixa/build-images-ads/sideo-backend:1.0.33.10
    Image ID:       default-route-openshift-image-registry.apps.produtos4.caixa/build-images-ads/sideo-backend@sha256:9c1faf24a1a9632112c35def44a1159e5e460933bae041a56ebec1891b5e79b7
    Port:           8080/TCP
    Host Port:      0/TCP
    State:          Running
      Started:      Tue, 22 Dec 2026 13:10:02 -0300
    Ready:          False
    Restart Count:  0
    Limits:
      cpu:     1
      memory:  4Gi
    Requests:
      cpu:      30m
      memory:   512Mi
    Liveness:   http-get http://:8080/q/health/live delay=15s timeout=3s period=10s #success=1 #failure=3
    Readiness:  http-get http://:8080/q/health/ready delay=25s timeout=5s period=10s #success=1 #failure=3
    Environment:
      TZ:                                                   America/Sao_Paulo
      ADMINISTRADOR:                                        DEO_MASTER
      API_MANAGER:                                          https://api.des.caixa:8443
      API_MANAGER_KEY:                                      l7ab50a99eb17043d6837cee5cd9149127
      APPLICATIONINSIGHTS_CONNECTION_STRING:                InstrumentationKey=af499966-a437-4fed-9f90-b415f82a8004;IngestionEndpoint=https://brazilsouth-1.in.applicationinsights.azure.com/;LiveEndpoint=https://brazilsouth.livediagnostics.monitor.azure.com/;ApplicationId=a01e21cf-4bd6-4cc1-a2ae-ee472b949e35
      APPLICATIONINSIGHTS_INSTRUMENTATION_LOGGING_LEVEL:    DEBUG
      APPLICATIONINSIGHTS_PROXY:                            http://proxydes.caixa:80
      APPLICATIONINSIGHTS_ROLE_NAME:                        SIDEO-BACKEND-DES4
      APPLICATIONINSIGHTS_SAMPLING_PERCENTAGE:              100
      APPLICATIONINSIGHTS_SELF_DIAGNOSTICS_LEVEL:           INFO
      CORS_ORIGINS:                                         https://sideo-frontend-des4-des.apps.nprd.caixa
      HTTPS_PROXY:                                          http://proxydes.caixa:80
      HTTP_PROXY:                                           http://proxydes.caixa:80
      JAVA_OPTIONS_APPEND:                                  -Xms2048m -Xmx2048m -Djavax.net.ssl.trustStore=/deployments/sideo27-caixa-truststore-acteste-nprd.jks -Djavax.net.ssl.trustStorePassword=changeit -Djavax.net.ssl.trustStoreType=jks
      LOGS_LEVEL:                                           DEBUG
      NO_PROXY:                                             *.caixa
      QUARKUS_DATASOURCE_DB-KIND:                           db2
      QUARKUS_DATASOURCE_DEVSERVICES_ENABLED:               false
      QUARKUS_DATASOURCE_JDBC_DRIVER:                       com.ibm.db2.jcc.DB2Driver
      QUARKUS_DATASOURCE_JDBC_URL:                          jdbc:db2://10.192.224.76:5021/CSD1
      QUARKUS_DATASOURCE_USERNAME:                          SDEODB02
      QUARKUS_HIBERNATE-ORM_DATABASE_DEFAULT-SCHEMA:        DEC
      QUARKUS_HIBERNATE-ORM_DIALECT:                        org.hibernate.dialect.DB2zDialect
      QUARKUS_HIBERNATE-ORM_VALIDATE-IN-DEV-MODE:           true
      QUARKUS_HTTP_ACCESS-LOG_ENABLED:                      true
      QUARKUS_HTTP_AUTH_PERMISSION_PERMIT-OPENAPI_PATHS:    /q/openapi/*
      QUARKUS_HTTP_AUTH_PERMISSION_PERMIT-OPENAPI_POLICY:   permit
      QUARKUS_HTTP_AUTH_PERMISSION_PERMIT-SWAGGER_PATHS:    /q/swagger-ui/*
      QUARKUS_HTTP_AUTH_PERMISSION_PERMIT-SWAGGER_POLICY:   permit
      QUARKUS_HTTP_CORS:                                    true
      QUARKUS_HTTP_CORS_ACCESS-CONTROL-ALLOW-CREDENTIALS:   true
      QUARKUS_HTTP_CORS_HEADERS:                            Authorization,Content-Type,tipo
      QUARKUS_HTTP_CORS_METHODS:                            GET,POST,PUT,DELETE,OPTIONS
      QUARKUS_HTTP_CORS_ORIGINS:                            https://sideo-frontend-des4-des.apps.nprd.caixa
      QUARKUS_HTTP_PORT:                                    8881
      QUARKUS_OIDC-CLIENT_AUTH-SERVER-URL:                  https://login.des.caixa/auth/realms/intranet
      QUARKUS_OIDC-CLIENT_CLIENT-ID:                        cli-ser-deo
      QUARKUS_OIDC-CLIENT_CREDENTIALS_SECRET:               92b47e66-2de3-4909-bed1-6c780b2fc5fb
      QUARKUS_OIDC_AUTH-SERVER-URL:                         https://login.des.caixa/auth/realms/intranet
      QUARKUS_OIDC_CLIENT_AUTH_SERVER_URL:                  https://login.des.caixa/auth/realms/intranet
      QUARKUS_OIDC_INTERNET_AUTH-SERVER-URL:                https://logindes.caixa.gov.br/auth/realms/internet
      QUARKUS_OIDC_INTERNET_AUTH_SERVER_URL:                https://login.des.caixa/auth/realms/intranet
      QUARKUS_REST-CLIENT_APIMANAGER_CONNECT-TIMEOUT:       10000
      QUARKUS_REST-CLIENT_APIMANAGER_CONNECTION-POOL-SIZE:  32
      QUARKUS_REST-CLIENT_APIMANAGER_READ-TIMEOUT:          10000
      QUARKUS_REST-CLIENT_APIMANAGER_URL:                   https://api.des.caixa:8443
      QUARKUS_REST-CLIENT_ENCERRAMENTOCONTAS_URL:           https://sideo-encerramento-de-contas-des.apps.nprd.caixa
      QUARKUS_REST-CLIENT_SSO_URL:                          https://login.des.caixa/auth/realms/intranet/protocol/openid-connect/token
      QUARKUS_REST_CLIENT_APIMANAGER_CONNECTION_POOL_SIZE:  32
      QUARKUS_REST_CLIENT_APIMANAGER_CONNECT_TIMEOUT:       10000
      QUARKUS_REST_CLIENT_APIMANAGER_URL:                   https://api.des.caixa:8443
      QUARKUS_SMALLRYE-HEALTH_ROOT-PATH:                    health
      QUARKUS_SMALLRYE_HEALTH_ROOT_PATH:                    /health
      QUARKUS_SWAGGER-UI_ALWAYS-INCLUDE:                    false
      QUARKUS_SWAGGER-UI_ENABLE:                            true
      QUARKUS_SWAGGER_UI_ALWAYS_INCLUDE:                    false
      QUARKUS_SWAGGER_UI_ENABLE:                            true
      QUARKUS_VAULT_DEVSERVICES_ENABLED:                    false
      SIDEO_AMBIENTE:                                       des
      QUARKUS_DATASOURCE_PASSWORD:                          <set to the key 'QUARKUS_DATASOURCE_PASSWORD' in secret 'sideo-backend-des4-des'>  Optional: false
      SIDEO_CLIENT_SECRET:                                  <set to the key 'SIDEO_CLIENT_SECRET' in secret 'sideo-backend-des4-des'>          Optional: false
    Mounts:
      /deployments/caixa-truststore-acteste-nprd.jks from caixa-truststore-acteste-nprd (rw)
      /deployments/sideo27-caixa-truststore-acteste-nprd.jks from sideo27-caixa-truststore-acteste-nprd (rw)
      /deployments/sideo_b3.p12 from sideo-b3 (rw)
      /sideo from sideo-backend-des4-data-des (rw)
      /var/run/secrets/kubernetes.io/serviceaccount from kube-api-access-xzp6f (ro)
Conditions:
  Type              Status
  Initialized       True
  Ready             False
  ContainersReady   False
  PodScheduled      True
Volumes:
  sideo-backend-des4-data-des:
    Type:       PersistentVolumeClaim (a reference to a PersistentVolumeClaim in the same namespace)
    ClaimName:  sideo-backend-des4-data-des
    ReadOnly:   false
  caixa-truststore-acteste-nprd:
    Type:        Secret (a volume populated by a Secret)
    SecretName:  caixa-truststore-acteste-nprd
    Optional:    false
  sideo-b3:
    Type:        Secret (a volume populated by a Secret)
    SecretName:  sideo-b3
    Optional:    false
  sideo27-caixa-truststore-acteste-nprd:
    Type:        Secret (a volume populated by a Secret)
    SecretName:  sideo27-caixa-truststore-acteste-nprd
    Optional:    false
  kube-api-access-xzp6f:
  <unknown>
QoS Class:       Burstable
Node-Selectors:  <none>
Tolerations:     node.kubernetes.io/memory-pressure:NoSchedule
                 node.kubernetes.io/not-ready:NoExecute for 300s
                 node.kubernetes.io/unreachable:NoExecute for 300s
-sh-4.2$ oc logs sideo-backend-des4-des-7-p7c2p -n sideo-des --tail=300
exec java -Dquarkus.http.host=0.0.0.0 -Dquarkus.http.port=8080 -Djava.util.logging.manager=org.jboss.logmanager.LogManager -Xms2048m -Xmx2048m -Djavax.net.ssl.trustStore=/deployments/sideo27-caixa-truststore-acteste-nprd.jks -Djavax.net.ssl.trustStorePassword=changeit -Djavax.net.ssl.trustStoreType=jks -Dhttps.proxyHost=proxydes.caixa -Dhttps.proxyPort=80 -Dhttp.proxyHost=proxydes.caixa -Dhttp.proxyPort=80 -Dhttp.nonProxyHosts=*.caixa -XX:+ExitOnOutOfMemoryError -cp . -jar /deployments/quarkus-run.jar
__  ____  __  _____   ___  __ ____  ______
 --/ __ \/ / / / _ | / _ \/ //_/ / / / __/
 -/ /_/ / /_/ / __ |/ , _/ ,< / /_/ /\ \
--\___\_\____/_/ |_/_/|_/_/|_|\____/___/
2026-12-22 13:10:07,706 WARN  [io.qua.run.con.ConfigRecorder] (main) Build time property cannot be changed at runtime:
 - quarkus.smallrye-health.root-path is set to '/health' but it is build time fixed to 'health'. Did you change the property quarkus.smallrye-health.root-path after building the application?
2026-12-22 13:10:09,672 WARN  [io.agr.pool] (agroal-11) Datasource '<default>': [jcc][t4][10205][11235][4.32.28] Null password is not supported. ERRORCODE=-4461, SQLSTATE=42815
2026-12-22 13:10:09,674 WARN  [org.hib.eng.jdb.env.int.JdbcEnvironmentInitiator] (JPA Startup Thread) HHH000342: Could not obtain connection to query metadata: org.hibernate.exception.SQLGrammarException: unable to obtain isolated JDBC connection
        at org.hibernate.exception.internal.SQLStateConversionDelegate.convert(SQLStateConversionDelegate.java:91)
        at org.hibernate.resource.transaction.backend.jta.internal.JtaIsolationDelegate.lambda$new$1(JtaIsolationDelegate.java:74)
        at org.hibernate.resource.transaction.backend.jta.internal.JtaIsolationDelegate.doTheWork(JtaIsolationDelegate.java:202)
        at org.hibernate.resource.transaction.backend.jta.internal.JtaIsolationDelegate.lambda$delegateWork$3(JtaIsolationDelegate.java:91)
        at org.hibernate.resource.transaction.backend.jta.internal.JtaIsolationDelegate.doInSuspendedTransaction(JtaIsolationDelegate.java:123)
        at org.hibernate.resource.transaction.backend.jta.internal.JtaIsolationDelegate.delegateWork(JtaIsolationDelegate.java:88)
        at org.hibernate.engine.jdbc.env.internal.JdbcEnvironmentInitiator.getJdbcEnvironmentUsingJdbcMetadata(JdbcEnvironmentInitiator.java:290)
        at org.hibernate.engine.jdbc.env.internal.JdbcEnvironmentInitiator.initiateService(JdbcEnvironmentInitiator.java:123)
        at org.hibernate.engine.jdbc.env.internal.JdbcEnvironmentInitiator.initiateService(JdbcEnvironmentInitiator.java:77)
        at org.hibernate.boot.registry.internal.StandardServiceRegistryImpl.initiateService(StandardServiceRegistryImpl.java:130)
        at org.hibernate.service.internal.AbstractServiceRegistryImpl.createService(AbstractServiceRegistryImpl.java:263)
        at org.hibernate.service.internal.AbstractServiceRegistryImpl.initializeService(AbstractServiceRegistryImpl.java:238)
        at org.hibernate.service.internal.AbstractServiceRegistryImpl.getService(AbstractServiceRegistryImpl.java:215)
        at org.hibernate.service.ServiceRegistry.requireService(ServiceRegistry.java:68)
        at org.hibernate.engine.jdbc.internal.JdbcServicesImpl.configure(JdbcServicesImpl.java:52)
        at org.hibernate.boot.registry.internal.StandardServiceRegistryImpl.configureService(StandardServiceRegistryImpl.java:136)
        at org.hibernate.service.internal.AbstractServiceRegistryImpl.initializeService(AbstractServiceRegistryImpl.java:247)
        at org.hibernate.service.internal.AbstractServiceRegistryImpl.getService(AbstractServiceRegistryImpl.java:215)
        at org.hibernate.service.ServiceRegistry.requireService(ServiceRegistry.java:68)
        at org.hibernate.boot.internal.SessionFactoryOptionsBuilder.<init>(SessionFactoryOptionsBuilder.java:287)
        at io.quarkus.hibernate.orm.runtime.recording.PrevalidatedQuarkusMetadata.buildSessionFactoryOptionsBuilder(PrevalidatedQuarkusMetadata.java:70)
        at io.quarkus.hibernate.orm.runtime.boot.FastBootEntityManagerFactoryBuilder.build(FastBootEntityManagerFactoryBuilder.java:84)
        at io.quarkus.hibernate.orm.runtime.FastBootHibernatePersistenceProvider.createEntityManagerFactory(FastBootHibernatePersistenceProvider.java:72)
        at jakarta.persistence.Persistence.createEntityManagerFactory(Persistence.java:80)
        at jakarta.persistence.Persistence.createEntityManagerFactory(Persistence.java:55)
        at io.quarkus.hibernate.orm.runtime.JPAConfig$LazyPersistenceUnit.get(JPAConfig.java:154)
        at io.quarkus.hibernate.orm.runtime.JPAConfig$1.run(JPAConfig.java:61)
        at java.base/java.lang.Thread.run(Thread.java:833)
Caused by: com.ibm.db2.jcc.am.SqlSyntaxErrorException: [jcc][t4][10205][11235][4.32.28] Null password is not supported. ERRORCODE=-4461, SQLSTATE=42815
        at com.ibm.db2.jcc.am.b7.a(b7.java:810)
        at com.ibm.db2.jcc.am.b7.a(b7.java:66)
        at com.ibm.db2.jcc.am.b7.a(b7.java:116)
        at com.ibm.db2.jcc.t4.b.a(b.java:2578)
        at com.ibm.db2.jcc.t4.b.b(b.java:890)
        at com.ibm.db2.jcc.t4.b.a(b.java:862)
        at com.ibm.db2.jcc.t4.b.a(b.java:457)
        at com.ibm.db2.jcc.t4.b.a(b.java:430)
        at com.ibm.db2.jcc.t4.b.<init>(b.java:368)
        at com.ibm.db2.jcc.DB2SimpleDataSource.getConnection(DB2SimpleDataSource.java:243)
        at com.ibm.db2.jcc.DB2SimpleDataSource.getConnection(DB2SimpleDataSource.java:200)
        at com.ibm.db2.jcc.DB2Driver.connect(DB2Driver.java:491)
        at com.ibm.db2.jcc.DB2Driver.connect(DB2Driver.java:117)
        at io.agroal.pool.ConnectionFactory.createConnection(ConnectionFactory.java:225)
        at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:580)
        at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:561)
        at java.base/java.util.concurrent.FutureTask.run(FutureTask.java:264)
        at io.agroal.pool.util.PriorityScheduledExecutor.beforeExecute(PriorityScheduledExecutor.java:75)
        at java.base/java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1134)
        at java.base/java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:635)
        ... 1 more

2026-12-22 13:10:10,502 WARN  [io.qua.hib.orm.run.ser.QuarkusRuntimeInitDialectFactory] (JPA Startup Thread) Persistence unit <default>: Could not retrieve the database version to check it is at least 10.5.0
2026-12-22 13:10:10,646 INFO  [io.quarkus] (main) sideo-backend 1.0.33.10 on JVM (powered by Quarkus 3.13.3) started in 7.554s. Listening on: http://0.0.0.0:8080
2026-12-22 13:10:10,647 INFO  [io.quarkus] (main) Profile prod activated.
2026-12-22 13:10:10,647 INFO  [io.quarkus] (main) Installed features: [agroal, cdi, hibernate-orm, hibernate-orm-panache, hibernate-validator, jdbc-db2, narayana-jta, oidc, oidc-client, qute, rest, rest-client, rest-client-jackson, rest-client-oidc-filter, rest-jackson, security, smallrye-context-propagation, smallrye-health, smallrye-openapi, vertx]
2026-12-22 13:10:20,892 INFO  [io.qua.htt.access-log] (vert.x-eventloop-thread-0) 25.0.16.1 - - [22/Dec/2026:13:10:20 -0300] "GET /q/health/live HTTP/1.1" 200 136
2026-12-22 13:10:30,783 INFO  [io.qua.htt.access-log] (vert.x-eventloop-thread-1) 25.0.16.1 - - [22/Dec/2026:13:10:30 -0300] "GET /q/health/live HTTP/1.1" 200 136
2026-12-22 13:10:30,787 WARN  [io.agr.pool] (agroal-11) Datasource '<default>': [jcc][t4][10205][11235][4.32.28] Null password is not supported. ERRORCODE=-4461, SQLSTATE=42815
2026-12-22 13:10:30,793 INFO  [io.sma.health] (vert.x-eventloop-thread-0) SRHCK01001: Reporting health down status: {"status":"DOWN","checks":[{"name":"Microsserviço pronto","status":"UP"},{"name":"Database connections health check","status":"DOWN","data":{"<default>":"Unable to execute the validation check for the default DataSource: [jcc][t4][10205][11235][4.32.28] Null password is not supported. ERRORCODE=-4461, SQLSTATE=42815"}}]}
2026-12-22 13:10:30,794 INFO  [io.qua.htt.access-log] (vert.x-eventloop-thread-0) 25.0.16.1 - - [22/Dec/2026:13:10:30 -0300] "GET /q/health/ready HTTP/1.1" 503 478
2026-12-22 13:10:40,785 INFO  [io.qua.htt.access-log] (vert.x-eventloop-thread-0) 25.0.16.1 - - [22/Dec/2026:13:10:40 -0300] "GET /q/health/live HTTP/1.1" 200 136
2026-12-22 13:10:40,789 WARN  [io.agr.pool] (agroal-11) Datasource '<default>': [jcc][t4][10205][11235][4.32.28] Null password is not supported. ERRORCODE=-4461, SQLSTATE=42815
2026-12-22 13:10:40,790 INFO  [io.sma.health] (vert.x-eventloop-thread-1) SRHCK01001: Reporting health down status: {"status":"DOWN","checks":[{"name":"Microsserviço pronto","status":"UP"},{"name":"Database connections health check","status":"DOWN","data":{"<default>":"Unable to execute the validation check for the default DataSource: [jcc][t4][10205][11235][4.32.28] Null password is not supported. ERRORCODE=-4461, SQLSTATE=42815"}}]}
2026-12-22 13:10:40,791 INFO  [io.qua.htt.access-log] (vert.x-eventloop-thread-1) 25.0.16.1 - - [22/Dec/2026:13:10:40 -0300] "GET /q/health/ready HTTP/1.1" 503 478
2026-12-22 13:10:50,783 INFO  [io.qua.htt.access-log] (vert.x-eventloop-thread-1) 25.0.16.1 - - [22/Dec/2026:13:10:50 -0300] "GET /q/health/live HTTP/1.1" 200 136
2026-12-22 13:10:50,784 WARN  [io.agr.pool] (agroal-11) Datasource '<default>': [jcc][t4][10205][11235][4.32.28] Null password is not supported. ERRORCODE=-4461, SQLSTATE=42815
2026-12-22 13:10:50,785 INFO  [io.sma.health] (vert.x-eventloop-thread-0) SRHCK01001: Reporting health down status: {"status":"DOWN","checks":[{"name":"Microsserviço pronto","status":"UP"},{"name":"Database connections health check","status":"DOWN","data":{"<default>":"Unable to execute the validation check for the default DataSource: [jcc][t4][10205][11235][4.32.28] Null password is not supported. ERRORCODE=-4461, SQLSTATE=42815"}}]}
2026-12-22 13:10:50,786 INFO  [io.qua.htt.access-log] (vert.x-eventloop-thread-0) 25.0.16.1 - - [22/Dec/2026:13:10:50 -0300] "GET /q/health/ready HTTP/1.1" 503 478
2026-12-22 13:11:00,783 INFO  [io.qua.htt.access-log] (vert.x-eventloop-thread-1) 25.0.16.1 - - [22/Dec/2026:13:11:00 -0300] "GET /q/health/live HTTP/1.1" 200 136
2026-12-22 13:11:00,785 WARN  [io.agr.pool] (agroal-11) Datasource '<default>': [jcc][t4][10205][11235][4.32.28] Null password is not supported. ERRORCODE=-4461, SQLSTATE=42815
2026-12-22 13:11:00,785 INFO  [io.sma.health] (vert.x-eventloop-thread-0) SRHCK01001: Reporting health down status: {"status":"DOWN","checks":[{"name":"Microsserviço pronto","status":"UP"},{"name":"Database connections health check","status":"DOWN","data":{"<default>":"Unable to execute the validation check for the default DataSource: [jcc][t4][10205][11235][4.32.28] Null password is not supported. ERRORCODE=-4461, SQLSTATE=42815"}}]}
2026-12-22 13:11:00,787 INFO  [io.qua.htt.access-log] (vert.x-eventloop-thread-0) 25.0.16.1 - - [22/Dec/2026:13:11:00 -0300] "GET /q/health/ready HTTP/1.1" 503 478
2026-12-22 13:11:10,782 INFO  [io.qua.htt.access-log] (vert.x-eventloop-thread-0) 25.0.16.1 - - [22/Dec/2026:13:11:10 -0300] "GET /q/health/live HTTP/1.1" 200 136
2026-12-22 13:11:10,784 WARN  [io.agr.pool] (agroal-11) Datasource '<default>': [jcc][t4][10205][11235][4.32.28] Null password is not supported. ERRORCODE=-4461, SQLSTATE=42815
2026-12-22 13:11:10,785 INFO  [io.sma.health] (vert.x-eventloop-thread-1) SRHCK01001: Reporting health down status: {"status":"DOWN","checks":[{"name":"Microsserviço pronto","status":"UP"},{"name":"Database connections health check","status":"DOWN","data":{"<default>":"Unable to execute the validation check for the default DataSource: [jcc][t4][10205][11235][4.32.28] Null password is not supported. ERRORCODE=-4461, SQLSTATE=42815"}}]}
2026-12-22 13:11:10,786 INFO  [io.qua.htt.access-log] (vert.x-eventloop-thread-1) 25.0.16.1 - - [22/Dec/2026:13:11:10 -0300] "GET /q/health/ready HTTP/1.1" 503 478
2026-12-22 13:11:20,783 INFO  [io.qua.htt.access-log] (vert.x-eventloop-thread-1) 25.0.16.1 - - [22/Dec/2026:13:11:20 -0300] "GET /q/health/live HTTP/1.1" 200 136
2026-12-22 13:11:20,784 WARN  [io.agr.pool] (agroal-11) Datasource '<default>': [jcc][t4][10205][11235][4.32.28] Null password is not supported. ERRORCODE=-4461, SQLSTATE=42815
2026-12-22 13:11:20,785 INFO  [io.sma.health] (vert.x-eventloop-thread-0) SRHCK01001: Reporting health down status: {"status":"DOWN","checks":[{"name":"Microsserviço pronto","status":"UP"},{"name":"Database connections health check","status":"DOWN","data":{"<default>":"Unable to execute the validation check for the default DataSource: [jcc][t4][10205][11235][4.32.28] Null password is not supported. ERRORCODE=-4461, SQLSTATE=42815"}}]}
2026-12-22 13:11:20,786 INFO  [io.qua.htt.access-log] (vert.x-eventloop-thread-0) 25.0.16.1 - - [22/Dec/2026:13:11:20 -0300] "GET /q/health/ready HTTP/1.1" 503 478
2026-12-22 13:11:30,784 INFO  [io.qua.htt.access-log] (vert.x-eventloop-thread-0) 25.0.16.1 - - [22/Dec/2026:13:11:30 -0300] "GET /q/health/live HTTP/1.1" 200 136
2026-12-22 13:11:30,785 WARN  [io.agr.pool] (agroal-11) Datasource '<default>': [jcc][t4][10205][11235][4.32.28] Null password is not supported. ERRORCODE=-4461, SQLSTATE=42815
2026-12-22 13:11:30,786 INFO  [io.sma.health] (vert.x-eventloop-thread-1) SRHCK01001: Reporting health down status: {"status":"DOWN","checks":[{"name":"Microsserviço pronto","status":"UP"},{"name":"Database connections health check","status":"DOWN","data":{"<default>":"Unable to execute the validation check for the default DataSource: [jcc][t4][10205][11235][4.32.28] Null password is not supported. ERRORCODE=-4461, SQLSTATE=42815"}}]}
2026-12-22 13:11:30,787 INFO  [io.qua.htt.access-log] (vert.x-eventloop-thread-1) 25.0.16.1 - - [22/Dec/2026:13:11:30 -0300] "GET /q/health/ready HTTP/1.1" 503 478
2026-12-22 13:11:33,649 WARN  [io.agr.pool] (agroal-11) Datasource '<default>': [jcc][t4][10205][11235][4.32.28] Null password is not supported. ERRORCODE=-4461, SQLSTATE=42815
2026-12-22 13:11:33,650 INFO  [io.sma.health] (vert.x-eventloop-thread-1) SRHCK01001: Reporting health down status: {"status":"DOWN","checks":[{"name":"Microsserviço pronto","status":"UP"},{"name":"Database connections health check","status":"DOWN","data":{"<default>":"Unable to execute the validation check for the default DataSource: [jcc][t4][10205][11235][4.32.28] Null password is not supported. ERRORCODE=-4461, SQLSTATE=42815"}}]}
2026-12-22 13:11:33,652 INFO  [io.qua.htt.access-log] (vert.x-eventloop-thread-1) 25.0.16.1 - - [22/Dec/2026:13:11:33 -0300] "GET /q/health/ready HTTP/1.1" 503 478
2026-12-22 13:11:40,783 INFO  [io.qua.htt.access-log] (vert.x-eventloop-thread-0) 25.0.16.1 - - [22/Dec/2026:13:11:40 -0300] "GET /q/health/live HTTP/1.1" 200 136
2026-12-22 13:11:40,785 WARN  [io.agr.pool] (agroal-11) Datasource '<default>': [jcc][t4][10205][11235][4.32.28] Null password is not supported. ERRORCODE=-4461, SQLSTATE=42815
2026-12-22 13:11:40,785 INFO  [io.sma.health] (vert.x-eventloop-thread-1) SRHCK01001: Reporting health down status: {"status":"DOWN","checks":[{"name":"Microsserviço pronto","status":"UP"},{"name":"Database connections health check","status":"DOWN","data":{"<default>":"Unable to execute the validation check for the default DataSource: [jcc][t4][10205][11235][4.32.28] Null password is not supported. ERRORCODE=-4461, SQLSTATE=42815"}}]}
2026-12-22 13:11:40,787 INFO  [io.qua.htt.access-log] (vert.x-eventloop-thread-1) 25.0.16.1 - - [22/Dec/2026:13:11:40 -0300] "GET /q/health/ready HTTP/1.1" 503 478
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc get dc sideo-backend-des3-des -n sideo-des -o yaml > /tmp/des3.yaml
-sh-4.2$ oc get dc sideo-backend-des4-des -n sideo-des -o yaml > /tmp/des4.yaml
-sh-4.2$ diff /tmp/des3.yaml /tmp/des4.yaml
6,7c6,7
<   creationTimestamp: 2026-09-02T23:10:30Z
<   generation: 1868
---
>   creationTimestamp: 2026-12-09T12:46:10Z
>   generation: 291
11,12c11,12
<     app: sideo-backend-des3-des
<     application: sideo-backend-des3-des
---
>     app: sideo-backend-des4-des
>     application: sideo-backend-des4-des
57c57
<               k:{"name":"sideo-backend-des3-des"}:
---
>               k:{"name":"sideo-backend-des4-des"}:
65a66,77
>                 f:livenessProbe:
>                   .: {}
>                   f:failureThreshold: {}
>                   f:httpGet:
>                     .: {}
>                     f:path: {}
>                     f:port: {}
>                     f:scheme: {}
>                   f:initialDelaySeconds: {}
>                   f:periodSeconds: {}
>                   f:successThreshold: {}
>                   f:timeoutSeconds: {}
72a85,96
>                 f:readinessProbe:
>                   .: {}
>                   f:failureThreshold: {}
>                   f:httpGet:
>                     .: {}
>                     f:path: {}
>                     f:port: {}
>                     f:scheme: {}
>                   f:initialDelaySeconds: {}
>                   f:periodSeconds: {}
>                   f:successThreshold: {}
>                   f:timeoutSeconds: {}
89c113
<     time: 2026-09-02T23:10:30Z
---
>     time: 2026-12-09T12:46:10Z
97c121
<               k:{"name":"sideo-backend-des3-des"}:
---
>               k:{"name":"sideo-backend-des4-des"}:
105,130c129
<     time: 2026-12-09T18:00:17Z
<   - apiVersion: apps.openshift.io/v1
<     fieldsType: FieldsV1
<     fieldsV1:
<       f:metadata:
<         f:labels:
<           f:CGC_DES: {}
<           f:CGC_OPS: {}
<       f:spec:
<         f:template:
<           f:metadata:
<             f:labels:
<               f:CGC_DES: {}
<               f:CGC_OPS: {}
<           f:spec:
<             f:containers:
<               k:{"name":"sideo-backend-des3-des"}:
<                 f:resources:
<                   f:requests:
<                     f:cpu: {}
<             f:imagePullSecrets:
<               .: {}
<               k:{"name":"registry-secret"}: {}
<     manager: kubectl-patch
<     operation: Update
<     time: 2026-12-16T15:47:21Z
---
>     time: 2026-12-09T18:01:29Z
138c137
<               k:{"name":"sideo-backend-des3-des"}:
---
>               k:{"name":"sideo-backend-des4-des"}:
401a401,404
>                   k:{"mountPath":"/sideo"}:
>                     .: {}
>                     f:mountPath: {}
>                     f:name: {}
417a421,426
>               k:{"name":"sideo-backend-des4-data-des"}:
>                 .: {}
>                 f:name: {}
>                 f:persistentVolumeClaim:
>                   .: {}
>                   f:claimName: {}
427c436,461
<     time: 2026-12-22T14:32:52Z
---
>     time: 2026-12-16T14:16:29Z
>   - apiVersion: apps.openshift.io/v1
>     fieldsType: FieldsV1
>     fieldsV1:
>       f:metadata:
>         f:labels:
>           f:CGC_DES: {}
>           f:CGC_OPS: {}
>       f:spec:
>         f:template:
>           f:metadata:
>             f:labels:
>               f:CGC_DES: {}
>               f:CGC_OPS: {}
>           f:spec:
>             f:containers:
>               k:{"name":"sideo-backend-des4-des"}:
>                 f:resources:
>                   f:requests:
>                     f:cpu: {}
>             f:imagePullSecrets:
>               .: {}
>               k:{"name":"registry-secret"}: {}
>     manager: kubectl-patch
>     operation: Update
>     time: 2026-12-16T15:47:21Z
432d465
<         f:availableReplicas: {}
451d483
<         f:readyReplicas: {}
458,459c490,491
<     time: 2026-12-22T14:33:28Z
<   name: sideo-backend-des3-des
---
>     time: 2026-12-22T16:10:00Z
>   name: sideo-backend-des4-des
461,462c493,494
<   resourceVersion: "2401605713"
<   uid: f8287e64-2dd9-4523-8636-dd52599f0296
---
>   resourceVersion: "2401754792"
>   uid: 6e4fabf4-1fa4-4cb9-bd13-9b173c501c85
467c499
<     name: sideo-backend-des3-des
---
>     name: sideo-backend-des4-des
484,486c516,518
<         app: sideo-backend-des3-des
<         name: sideo-backend-des3-des
<       name: sideo-backend-des3-des
---
>         app: sideo-backend-des4-des
>         name: sideo-backend-des4-des
>       name: sideo-backend-des4-des
505c537
<           value: SIDEO-BACKEND-DES3
---
>           value: SIDEO-BACKEND-DES4
511c543
<           value: https://sideo-frontend-des3-des.apps.nprd.caixa
---
>           value: https://sideo-frontend-des4-des.apps.nprd.caixa
558c590
<           value: https://sideo-frontend-des3-des.apps.nprd.caixa
---
>           value: https://sideo-frontend-des4-des.apps.nprd.caixa
609,613d640
<         - name: SIDEO_CLIENT_SECRET
<           valueFrom:
<             secretKeyRef:
<               key: SIDEO_CLIENT_SECRET
<               name: sideo-backend-des3-des
618,619c645,651
<               name: sideo-backend-des3-des
<         image: default-route-openshift-image-registry.apps.produtos4.caixa/build-images-ads/sideo-backend:20261222.1124-1.0.33.10-SNAPSHOT
---
>               name: sideo-backend-des4-des
>         - name: SIDEO_CLIENT_SECRET
>           valueFrom:
>             secretKeyRef:
>               key: SIDEO_CLIENT_SECRET
>               name: sideo-backend-des4-des
>         image: default-route-openshift-image-registry.apps.produtos4.caixa/build-images-ads/sideo-backend:1.0.33.10
621c653,663
<         name: sideo-backend-des3-des
---
>         livenessProbe:
>           failureThreshold: 3
>           httpGet:
>             path: /q/health/live
>             port: 8080
>             scheme: HTTP
>           initialDelaySeconds: 15
>           periodSeconds: 10
>           successThreshold: 1
>           timeoutSeconds: 3
>         name: sideo-backend-des4-des
624a667,676
>         readinessProbe:
>           failureThreshold: 3
>           httpGet:
>             path: /q/health/ready
>             port: 8080
>             scheme: HTTP
>           initialDelaySeconds: 25
>           periodSeconds: 10
>           successThreshold: 1
>           timeoutSeconds: 5
634a687,688
>         - mountPath: /sideo
>           name: sideo-backend-des4-data-des
651a706,708
>       - name: sideo-backend-des4-data-des
>         persistentVolumeClaim:
>           claimName: sideo-backend-des4-data-des
667c724
<   availableReplicas: 1
---
>   availableReplicas: 0
669,672c726,729
<   - lastTransitionTime: 2026-11-11T17:29:46Z
<     lastUpdateTime: 2026-11-11T17:29:46Z
<     message: Deployment config has minimum availability.
<     status: "True"
---
>   - lastTransitionTime: 2026-12-09T12:46:10Z
>     lastUpdateTime: 2026-12-09T12:46:10Z
>     message: Deployment config does not have minimum availability.
>     status: "False"
674,678c731,734
<   - lastTransitionTime: 2026-12-22T14:33:24Z
<     lastUpdateTime: 2026-12-22T14:33:28Z
<     message: replication controller "sideo-backend-des3-des-33" successfully rolled
<       out
<     reason: NewReplicationControllerAvailable
---
>   - lastTransitionTime: 2026-12-22T16:10:00Z
>     lastUpdateTime: 2026-12-22T16:10:00Z
>     message: replication controller "sideo-backend-des4-des-7" is progressing
>     reason: ReplicationControllerUpdated
685,687c741,742
<   latestVersion: 33
<   observedGeneration: 1868
<   readyReplicas: 1
---
>   latestVersion: 7
>   observedGeneration: 291
689c744
<   unavailableReplicas: 0
---
>   unavailableReplicas: 1
-sh-4.2$
