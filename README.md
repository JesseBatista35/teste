
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc get limitrange -n sigaq-des -o yaml

apiVersion: v1
items:
- apiVersion: v1
  kind: LimitRange
  metadata:
    creationTimestamp: 2026-10-23T14:50:11Z
    managedFields:
    - apiVersion: v1
      fieldsType: FieldsV1
      fieldsV1:
        f:spec:
          f:limits: {}
      manager: openshift-apiserver
      operation: Update
      time: 2026-10-23T14:50:11Z
    name: limits-resource
    namespace: sigaq-des
    resourceVersion: "2278645019"
    uid: c511d573-da60-4a8d-b0e6-1b41bfb14294
  spec:
    limits:
    - max:
        cpu: "2"
        memory: 4Gi
      min:
        cpu: 200m
        memory: 256Mi
      type: Pod
    - default:
        cpu: 500m
        memory: 512Mi
      defaultRequest:
        cpu: 500m
        memory: 512Mi
      max:
        cpu: "2"
        memory: 4Gi
      min:
        cpu: 200m
        memory: 256Mi
      type: Container
kind: List
metadata:
  resourceVersion: ""
  selfLink: ""
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc set resources dc/sigaq-api-gestao-documental-des -n sigaq-des --requests=cpu=200m
deploymentconfig.apps.openshift.io/sigaq-api-gestao-documental-des resource requirements updated
-sh-4.2$
-sh-4.2$ oc rollout status dc/sigaq-api-gestao-documental-des -n sigaq-des

error: replication controller "sigaq-api-gestao-documental-des-67" has failed progressing
-sh-4.2$
-sh-4.2$ oc rollout status dc/sigaq-api-gestao-documental-des -n sigaq-des
error: replication controller "sigaq-api-gestao-documental-des-67" has failed progressing
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc get pods -n sigaq-des -w | grep gestao-documental
sigaq-api-gestao-documental-des-59-deploy   0/1       Completed   0          11d
sigaq-api-gestao-documental-des-60-deploy   0/1       Completed   0          10d
sigaq-api-gestao-documental-des-60-tsrtl    1/1       Running     27         3d
sigaq-api-gestao-documental-des-61-deploy   0/1       Error       0          5d
sigaq-api-gestao-documental-des-62-deploy   0/1       Error       0          5d
sigaq-api-gestao-documental-des-63-deploy   0/1       Error       0          5d
sigaq-api-gestao-documental-des-64-deploy   0/1       Error       0          5d
sigaq-api-gestao-documental-des-65-deploy   0/1       Error       0          1h
sigaq-api-gestao-documental-des-66-deploy   0/1       Error       0          1h
sigaq-api-gestao-documental-des-67-deploy   0/1       Error       0          23m

