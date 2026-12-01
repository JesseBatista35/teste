
* trivy-system
* tstscritps
* xxxxx-prd
To see projects on another server, pass '--server=<server>'.
-sh-4.2$ oc project sitch-des
Now using project "sitch-des" on server "https://api.nprd.caixa:6443".
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc get deploy,dc -n sitch-des | grep -i jsf
deploymentconfig.apps.openshift.io/sitch-jsf-backend-des   131        1         1
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc get pvc -n sitch-des
NAME                         STATUS    VOLUME                       CAPACITY   ACCESS MODES   STORAGECLASS   AGE
sitch-jsf-backend-data-des   Bound     sitch-jsf-backend-data-des   5Gi        RWX                           2y347d
-sh-4.2$ oc get pv | grep -i sitch
sitch-jsf-backend-data-des                              5Gi        RWX            Retain           Bound         sitch-des/sitch-jsf-backend-data-des                                                                                    2y347d
sitch-jsf-backend-data-tqs                              5Gi        RWX            Retain           Bound         sitch-tqs/sitch-jsf-backend-data-tqs                                                                                    39d
-sh-4.2$ oc get dc sitch-jsf-backend -n sitch-des -o jsonpath='{.spec.template.spec.volumes}{"\n"}{.spec.template.spec.containers[*].volumeMounts}{"\n"}'
Error from server (NotFound): deploymentconfigs.apps.openshift.io "sitch-jsf-backend" not found
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
