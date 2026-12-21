
-sh-4.2$ oc describe rc sigpd-frontend-tqs-86 -n sigpd-tqs
Name:         sigpd-frontend-tqs-86
Namespace:    sigpd-tqs
Selector:     deployment=sigpd-frontend-tqs-86,deploymentconfig=sigpd-frontend-tqs,name=sigpd-frontend-tqs
Labels:       CGC_DES=7390
              CGC_OPS=7259
              UNIDADE=BR
              app=sigpd-frontend-tqs
              application=sigpd-frontend-tqs
              openshift.io/deployment-config.name=sigpd-frontend-tqs
              template=angular-caixa-release
Annotations:  kubectl.kubernetes.io/desired-replicas=1
              kubectl.kubernetes.io/update-source-id=sigpd-frontend-tqs-78:366bf5c1-e50f-4354-bed3-561b21e6f697
              openshift.io/deployer-pod.created-at=2026-12-21 20:53:53 +0000 UTC
              openshift.io/deployer-pod.name=sigpd-frontend-tqs-86-deploy
              openshift.io/deployment-config.latest-version=86
              openshift.io/deployment-config.name=sigpd-frontend-tqs
              openshift.io/deployment.phase=Running
              openshift.io/deployment.replicas=0
              openshift.io/deployment.status-reason=manual change
              openshift.io/encoded-deployment-config={"kind":"DeploymentConfig","apiVersion":"apps.openshift.io/v1","metadata":{"name":"sigpd-frontend-tqs","namespace":"sigpd-tqs","uid":"7590536e-ab3a-4a16-8f19-278...
Replicas:     0 current / 1 desired
Pods Status:  0 Running / 0 Waiting / 0 Succeeded / 0 Failed
Pod Template:
  Labels:       CGC_DES=7390
                CGC_OPS=7259
                UNIDADE=BR
                app=sigpd-frontend-tqs
                deployment=sigpd-frontend-tqs-86
                deploymentconfig=sigpd-frontend-tqs
                name=sigpd-frontend-tqs
  Annotations:  openshift.io/deployment-config.latest-version=86
                openshift.io/deployment-config.name=sigpd-frontend-tqs
                openshift.io/deployment.name=sigpd-frontend-tqs-86
                openshift.io/generated-by=OpenShiftNewApp
  Containers:
   sigpd-frontend-tqs:
    Image:      default-route-openshift-image-registry.apps.produtos4.caixa/build-images-ads/sigpd-frontend:3.8.0.13
    Port:       8080/TCP
    Host Port:  0/TCP
    Limits:
      cpu:     500m
      memory:  1Gi
    Requests:
      cpu:      30m
      memory:   512Mi
    Liveness:   http-get http://:8080/ delay=35s timeout=3s period=10s #success=1 #failure=3
    Readiness:  http-get http://:8080/ delay=35s timeout=15s period=10s #success=1 #failure=3
    Environment:
      TZ:                America/Sao_Paulo
      CLI-WEB-GPD:       cli-web-gpd
      KEYCLOAK_SSO_API:  https://login.des.caixa/auth
      SIGPD_WEB_API:     https://sigpd-backend.esteiras.tqs.caixa/sigpd-api/
    Mounts:
      /etc/nginx/nginx.conf from nginx-server-sigpd-frontend (rw)
      /opt/app-root/etc/nginx.default.d/sigpd-nginx.conf from nginx-conf-d-sigpd-frontend (rw)
   sigpd-frontend-tqs-exporter:
    Image:      default-route-openshift-image-registry.apps.produtos4.caixa/openshift/nginx-prometheus-exporter
    Port:       9113/TCP
    Host Port:  0/TCP
    Environment:
      CLI-WEB-GPD:       cli-web-gpd
      KEYCLOAK_SSO_API:  https://login.des.caixa/auth
      SIGPD_WEB_API:     https://sigpd-backend.esteiras.tqs.caixa/sigpd-api/
    Mounts:
      /etc/nginx/nginx.conf from nginx-server-sigpd-frontend (rw)
      /opt/app-root/etc/nginx.default.d/sigpd-nginx.conf from nginx-conf-d-sigpd-frontend (rw)
  Volumes:
   nginx-server-sigpd-frontend:
    Type:      ConfigMap (a volume populated by a ConfigMap)
    Name:      nginx-server-sigpd-frontend
    Optional:  false
   nginx-conf-d-sigpd-frontend:
    Type:      ConfigMap (a volume populated by a ConfigMap)
    Name:      nginx-conf-d-sigpd-frontend
    Optional:  false
Conditions:
  Type             Status  Reason
  ----             ------  ------
  ReplicaFailure   True    FailedCreate
-sh-4.2$ oc get events -n sigpd-tqs --sort-by=.lastTimestamp | grep -iE "FailedCreate|quota|forbidden"
F1221 17:58:22.914148   58328 sorter.go:306] Field {.lastTimestamp} in *unstructured.Unstructured is an unsortable type: interface, err: unsortable type: <nil>
-sh-4.2$ oc describe quota -n sigpd-tqs
Name:       quota-resources
Namespace:  sigpd-tqs
Scopes:     NotBestEffort
 * Matches all pods that have at least one resource requirement set. These pods have a burstable or guaranteed quality of service.
Resource       Used    Hard
--------       ----    ----
limits.cpu     3500m   6
limits.memory  6656Mi  10Gi
pods           4       6


Name:                   storage-resources
Namespace:              sigpd-tqs
Resource                Used  Hard
--------                ----  ----
persistentvolumeclaims  0     0
requests.storage        0     0
-sh-4.2$ oc describe limitrange -n sigpd-tqs
Name:       limits-resource
Namespace:  sigpd-tqs
Type        Resource  Min    Max  Default Request  Default Limit  Max Limit/Request Ratio
----        --------  ---    ---  ---------------  -------------  -----------------------
Pod         memory    256Mi  4Gi  -                -              -
Pod         cpu       200m   2    -                -              -
Container   cpu       200m   2    500m             500m           -
Container   memory    256Mi  4Gi  512Mi            512Mi          -
-sh-4.2$ oc get pods -n sigpd-tqs
NAME                                    READY     STATUS    RESTARTS       AGE
sigpd-frontend-internet-tqs-72-9jss8    2/2       Running   0              26d
sigpd-frontend-tqs-78-b56n7             2/2       Running   0              3d
sigpd-frontend-tqs-86-deploy            1/1       Running   0              4m30s
sigpd-portal-privacidade-tqs-20-sq7tb   2/2       Running   2 (6d3h ago)   6d3h
-sh-4.2$
