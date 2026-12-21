-sh-4.2$ oc get virtualservice -n sispi-des -o custom-columns=NAME:.metadata.name,HOSTS:.spec.hosts,GATEWAYS:.spec.gateways \
>   | egrep 'NAME|med-gestao|resolve-pendencia'
NAME                                                  HOSTS                                                GATEWAYS
vs-sispi-batch-resolve-pendencia-custom               [sispi-batch-resolve-pendencia.gestaospides.caixa]   [gt-sispi-batch-resolve-pendencia-custom]
vs-sispi-med-gestao-des                               [*]                                                  [gt-sispi-med-gestao-des]
vs-sispi-processar-resolve-pendencia-des              [*]                                                  [gt-sispi-processar-resolve-pendencia-des]
vs-sispi-resolve-pendencia-notif-intra-bacen-des      [*]                                                  [gt-sispi-resolve-pendencia-notif-intra-bacen-des]
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc get gateway -n sispi-des -o custom-columns=NAME:.metadata.name,HOSTS:.spec.servers[*].hosts,SELECTOR:.spec.selector \
>   | egrep 'NAME|med-gestao|resolve-pendencia'
NAME                                                  HOSTS                                                                                                   SELECTOR
gt-sispi-batch-resolve-pendencia-custom               [sispi-batch-resolve-pendencia.gestaospides.caixa],[sispi-batch-resolve-pendencia.gestaospides.caixa]   map[istio:ingressgateway]
gt-sispi-batch-resolve-pendencia-des                  [sispi-batch-resolve-pendencia-des.apps.pixnprd4.caixa]                                                 map[istio:ingressgateway]
gt-sispi-med-gestao-des                               [sispi-med-gestao-des.apps.pixnprd4.caixa]                                                              map[istio:ingressgateway]
gt-sispi-processar-resolve-pendencia-des              [sispi-processar-resolve-pendencia-des.apps.pixnprd4.caixa]                                             map[istio:ingressgateway]
gt-sispi-resolve-pendencia-notif-intra-bacen-des      [sispi-resolve-pendencia-notif-intra-bacen-des.apps.pixnprd4.caixa]                                     map[istio:ingressgateway]
vs-sispi-processar-resolve-pendencia-des              [sispi-processar-resolve-pendencia-des.apps.pixnprd4.caixa]                                             map[istio:ingressgateway]
-sh-4.2$
-sh-4.2$ oc get virtualservice -n sispi-des -o name | grep med-gestao | xargs -I{} oc get {} -n sispi-des -o yaml
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  annotations:
    kubectl.kubernetes.io/last-applied-configuration: |
      {"apiVersion":"networking.istio.io/v1alpha3","kind":"VirtualService","metadata":{"annotations":{},"labels":{"app":"sispi-med-gestao-des","application":"sispi-med-gestao-des","template":"service-mesh-vs-release"},"name":"vs-sispi-med-gestao-des","namespace":"sispi-des"},"spec":{"gateways":["gt-sispi-med-gestao-des"],"hosts":["*"],"http":[{"route":[{"destination":{"host":"sispi-med-gestao-des.sispi-des.svc.cluster.local","port":{"number":8080}}}]}]}}
  creationTimestamp: 2026-10-22T19:23:19Z
  generation: 1
  labels:
    app: sispi-med-gestao-des
    application: sispi-med-gestao-des
    template: service-mesh-vs-release
  managedFields:
  - apiVersion: networking.istio.io/v1alpha3
    fieldsType: FieldsV1
    fieldsV1:
      f:metadata:
        f:annotations:
          .: {}
          f:kubectl.kubernetes.io/last-applied-configuration: {}
        f:labels:
          .: {}
          f:app: {}
          f:application: {}
          f:template: {}
      f:spec:
        .: {}
        f:gateways: {}
        f:hosts: {}
        f:http: {}
    manager: kubectl-client-side-apply
    operation: Update
    time: 2026-10-22T19:23:19Z
  name: vs-sispi-med-gestao-des
  namespace: sispi-des
  resourceVersion: "1652657887"
  uid: 8d2f616e-bae1-4c11-9c42-25cca2dad311
spec:
  gateways:
  - gt-sispi-med-gestao-des
  hosts:
  - '*'
  http:
  - route:
    - destination:
        host: sispi-med-gestao-des.sispi-des.svc.cluster.local
        port:
          number: 8080
-sh-4.2$ oc get virtualservice,gateway -n sispi-des -o name | grep batch-resolve | xargs -r -I{} oc get {} -n sispi-des -o yaml
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  creationTimestamp: 2026-02-10T04:01:37Z
  generation: 3
  labels:
    app: sispi-batch-resolve-pendencia-des
    application: sispi-batch-resolve-pendencia-des
    template: service-mesh-vs-release
  managedFields:
  - apiVersion: networking.istio.io/v1beta1
    fieldsType: FieldsV1
    fieldsV1:
      f:metadata:
        f:labels:
          .: {}
          f:app: {}
          f:application: {}
          f:template: {}
      f:spec:
        .: {}
        f:gateways: {}
    manager: Mozilla
    operation: Update
    time: 2026-02-10T04:01:37Z
  - apiVersion: networking.istio.io/v1beta1
    fieldsType: FieldsV1
    fieldsV1:
      f:spec:
        f:hosts: {}
        f:http: {}
    manager: oc
    operation: Update
    time: 2026-02-27T12:11:54Z
  name: vs-sispi-batch-resolve-pendencia-custom
  namespace: sispi-des
  resourceVersion: "1184446322"
  uid: e56b469e-10ff-4947-9908-fe22d990fda5
spec:
  gateways:
  - gt-sispi-batch-resolve-pendencia-custom
  hosts:
  - sispi-batch-resolve-pendencia.gestaospides.caixa
  http:
  - match:
    - uri:
        prefix: /q/health
    route:
    - destination:
        host: sispi-batch-resolve-pendencia-des.sispi-des.svc.cluster.local
        port:
          number: 8080
apiVersion: networking.istio.io/v1beta1
kind: Gateway
metadata:
  creationTimestamp: 2026-02-10T04:03:04Z
  generation: 2
  labels:
    app: sispi-batch-resolve-pendencia-des
    application: sispi-batch-resolve-pendencia-des
    template: service-mesh-gt-release
  managedFields:
  - apiVersion: networking.istio.io/v1beta1
    fieldsType: FieldsV1
    fieldsV1:
      f:metadata:
        f:labels:
          .: {}
          f:app: {}
          f:application: {}
          f:template: {}
      f:spec:
        .: {}
        f:selector:
          .: {}
          f:istio: {}
    manager: Mozilla
    operation: Update
    time: 2026-02-10T04:03:04Z
  - apiVersion: networking.istio.io/v1beta1
    fieldsType: FieldsV1
    fieldsV1:
      f:spec:
        f:servers: {}
    manager: oc
    operation: Update
    time: 2026-02-27T12:54:37Z
  name: gt-sispi-batch-resolve-pendencia-custom
  namespace: sispi-des
  resourceVersion: "1184498800"
  uid: c928761f-b2b1-46dd-a9bf-301de9dc2cde
spec:
  selector:
    istio: ingressgateway
  servers:
  - hosts:
    - sispi-batch-resolve-pendencia.gestaospides.caixa
    port:
      name: https
      number: 443
      protocol: HTTPS
    tls:
      credentialName: pix-nprd-certs
      mode: SIMPLE
  - hosts:
    - sispi-batch-resolve-pendencia.gestaospides.caixa
    port:
      name: http
      number: 80
      protocol: HTTP
apiVersion: networking.istio.io/v1beta1
kind: Gateway
metadata:
  annotations:
    kubectl.kubernetes.io/last-applied-configuration: |
      {"apiVersion":"networking.istio.io/v1alpha3","kind":"Gateway","metadata":{"annotations":{},"labels":{"app":"sispi-batch-resolve-pendencia-des","application":"sispi-batch-resolve-pendencia-des","template":"service-mesh-gt-release"},"name":"gt-sispi-batch-resolve-pendencia-des","namespace":"sispi-des"},"spec":{"selector":{"istio":"ingressgateway"},"servers":[{"hosts":["sispi-batch-resolve-pendencia-des.apps.pixnprd4.caixa"],"port":{"name":"http","number":80,"protocol":"HTTP"}}]}}
  creationTimestamp: 2025-12-19T13:54:03Z
  generation: 1
  labels:
    app: sispi-batch-resolve-pendencia-des
    application: sispi-batch-resolve-pendencia-des
    template: service-mesh-gt-release
  managedFields:
  - apiVersion: networking.istio.io/v1alpha3
    fieldsType: FieldsV1
    fieldsV1:
      f:metadata:
        f:annotations:
          .: {}
          f:kubectl.kubernetes.io/last-applied-configuration: {}
        f:labels:
          .: {}
          f:app: {}
          f:application: {}
          f:template: {}
      f:spec:
        .: {}
        f:selector:
          .: {}
          f:istio: {}
        f:servers: {}
    manager: kubectl-client-side-apply
    operation: Update
    time: 2025-12-19T13:54:03Z
  name: gt-sispi-batch-resolve-pendencia-des
  namespace: sispi-des
  resourceVersion: "1063498004"
  uid: aef78ac6-c3a5-4752-8d2c-aa5038e5c6a6
spec:
  selector:
    istio: ingressgateway
  servers:
  - hosts:
    - sispi-batch-resolve-pendencia-des.apps.pixnprd4.caixa
    port:
      name: http
      number: 80
      protocol: HTTP
-sh-4.2$
