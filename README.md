-sh-4.2$
-sh-4.2$ bash
[p585600@cadsvaprlx067 ~]$ for H in sipar-inter-des.apps.nprd.caixa sipar-inter-frontend-des.apps.nprd.caixa; do
>   echo "== $H"
>   timeout 15 openssl s_client -connect $H:443 -servername $H </dev/null 2>&1 | grep -iE "client certificate|^CONNECTED|errno|verify return code"
> done
== sipar-inter-des.apps.nprd.caixa
CONNECTED(00000003)
No client certificate CA names sent
    Verify return code: 21 (unable to verify the first certificate)
== sipar-inter-frontend-des.apps.nprd.caixa
CONNECTED(00000003)
No client certificate CA names sent
    Verify return code: 21 (unable to verify the first certificate)
[p585600@cadsvaprlx067 ~]$ oc get svc -n sipar-des
NAME                       TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)                               AGE
sipar-inter-des            ClusterIP   25.128.121.68   <none>        8080/TCP,8778/TCP,8009/TCP            714d
sipar-inter-frontend-des   ClusterIP   25.128.199.96   <none>        8080/TCP,8778/TCP,8009/TCP,8443/TCP   714d
[p585600@cadsvaprlx067 ~]$ oc get route sipar-inter-frontend-des -n sipar-des -o yaml
apiVersion: route.openshift.io/v1
kind: Route
metadata:
  annotations:
    description: Route for application http service
    openshift.io/generated-by: OpenShiftNewApp
  creationTimestamp: 2025-01-09T13:48:21Z
  labels:
    app: sipar-inter-frontend-des
    application: sipar-inter-frontend-des
    template: jboss-caixa-release
  managedFields:
  - apiVersion: route.openshift.io/v1
    fieldsType: FieldsV1
    fieldsV1:
      f:status:
        f:ingress: {}
    manager: openshift-router
    operation: Update
    subresource: status
    time: 2025-01-09T13:48:21Z
  - apiVersion: route.openshift.io/v1
    fieldsType: FieldsV1
    fieldsV1:
      f:metadata:
        f:annotations:
          .: {}
          f:description: {}
          f:openshift.io/generated-by: {}
        f:labels:
          .: {}
          f:app: {}
          f:application: {}
          f:template: {}
      f:spec:
        f:host: {}
        f:port: {}
        f:tls:
          .: {}
          f:insecureEdgeTerminationPolicy: {}
        f:to:
          f:kind: {}
          f:weight: {}
        f:wildcardPolicy: {}
    manager: oc
    operation: Update
    time: 2026-09-29T20:00:58Z
  - apiVersion: route.openshift.io/v1
    fieldsType: FieldsV1
    fieldsV1:
      f:spec:
        f:tls:
          f:termination: {}
    manager: kubectl-edit
    operation: Update
    time: 2026-12-12T00:56:10Z
  - apiVersion: route.openshift.io/v1
    fieldsType: FieldsV1
    fieldsV1:
      f:spec:
        f:port:
          f:targetPort: {}
        f:to:
          f:name: {}
    manager: kubectl-patch
    operation: Update
    time: 2026-12-18T18:49:53Z
  name: sipar-inter-frontend-des
  namespace: sipar-des
  resourceVersion: "2393744960"
  uid: d98cb682-8f75-4c8c-a45f-469becd3cf28
spec:
  host: sipar-inter-frontend-des.apps.nprd.caixa
  port:
    targetPort: https
  tls:
    insecureEdgeTerminationPolicy: Redirect
    termination: edge
  to:
    kind: Service
    name: sipar-inter-frontend-des
    weight: 100
  wildcardPolicy: None
status:
  ingress:
  - conditions:
    - lastTransitionTime: 2025-01-09T13:48:21Z
      status: "True"
      type: Admitted
    host: sipar-inter-frontend-des.apps.nprd.caixa
    routerCanonicalHostname: router-default.apps.nprd.caixa
    routerName: default
    wildcardPolicy: None
[p585600@cadsvaprlx067 ~]$
[p585600@cadsvaprlx067 ~]$ 2. Rode no srjdeaprlx0010, o Apache que o Roger alterou, para ver se já existe algo do SIPAR na frente:
bash: 2.: comando não encontrado
[p585600@cadsvaprlx067 ~]$
[p585600@cadsvaprlx067 ~]$ bash
[p585600@cadsvaprlx067 ~]$ grep -rniE "sipar|parcelamento" /opt/open/apache/2.4.46/*/conf/ 2>/dev/null | grep -v backup
[p585600@cadsvaprlx067 ~]$ grep -rnE "SSLVerifyClient|SSLCACertificateFile" /opt/open/apache/2.4.46/*/conf/ 2>/dev/null
[p585600@cadsvaprlx067 ~]$
