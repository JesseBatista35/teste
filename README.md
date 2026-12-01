
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc get pod sitch-jsf-backend-des-132-tqtj6 -n sitch-des -o wide
NAME                              READY     STATUS             RESTARTS   AGE       IP           NODE                       NOMINATED NODE   READINESS GATES
sitch-jsf-backend-des-132-tqtj6   0/1       ImagePullBackOff   0          93s       25.3.7.195   ceadecldlx019.nprd.caixa   <none>           <none>
-sh-4.2$ oc get events -n sitch-des --sort-by=.lastTimestamp | grep -i -E "pull|image" | tail -10
F1201 15:26:58.010497   88621 sorter.go:306] Field {.lastTimestamp} in *unstructured.Unstructured is an unsortable type: interface, err: unsortable type: <nil>
-sh-4.2$ oc get dc sitch-jsf-backend-des -n sitch-des -o jsonpath='{.spec.template.spec.containers[0].image}{"\n"}'
default-route-openshift-image-registry.apps.produtos4.caixa/build-images-ads/sitch-jsf-backend:1.0.0.0
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc rollout cancel dc/sitch-jsf-backend-des -n sitch-des
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc get pods -n sitch-des -w
NAME                               READY     STATUS      RESTARTS   AGE
sitch-jsf-backend-des-130-deploy   0/1       Completed   0          39d
sitch-jsf-backend-des-131-989nk    1/1       Running     1          39d
sitch-jsf-backend-des-131-deploy   0/1       Completed   0          39d

