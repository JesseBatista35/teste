
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc get dc sitch-jsf-backend-des -n sitch-des -o jsonpath='{.spec.paused}{"\n"}{.spec.triggers}{"\n"}'

[]
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc set volume dc/sitch-jsf-backend-des -n sitch-des
deploymentconfigs/sitch-jsf-backend-des
  secret/accaixa-v4 as accaixa-v4
    mounted at /opt/jboss/standalone/configuration/caixa-truststore-acteste-nprd.jks
  pvc/sitch-jsf-backend-data-des (allocated 5GiB) as sitch-jsf-backend-data-des
    mounted at /sistemas/SITCH
  configMap/jboss-config-sitch-jsf-backend as jboss-config-sitch-jsf-backend
    mounted at /tmp/standalone-okd.xml
  configMap/java-config-sitch-jsf-backend as java-config-sitch-jsf-backend
    mounted at /opt/jboss/bin/standalone.conf
  pvc/sitch-jsf-backend-siccp-des (allocated 50GiB) as sitch-jsf-backend-siccp-des
    mounted at /sitch
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc rollout latest dc/sitch-jsf-backend-des -n sitch-des
deploymentconfig.apps.openshift.io/sitch-jsf-backend-des rolled out
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc get pods -n sitch-des -w
NAME                               READY     STATUS             RESTARTS   AGE
sitch-jsf-backend-des-130-deploy   0/1       Completed          0          39d
sitch-jsf-backend-des-131-989nk    1/1       Running            1          39d
sitch-jsf-backend-des-131-deploy   0/1       Completed          0          39d
sitch-jsf-backend-des-132-deploy   1/1       Running            0          15s
sitch-jsf-backend-des-132-tqtj6    0/1       ImagePullBackOff   0          12s



^[[A^[[A^[[A^C-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc get pods -n sitch-des -w
NAME                               READY     STATUS             RESTARTS   AGE
sitch-jsf-backend-des-130-deploy   0/1       Completed          0          39d
sitch-jsf-backend-des-131-989nk    1/1       Running            1          39d
sitch-jsf-backend-des-131-deploy   0/1       Completed          0          39d
sitch-jsf-backend-des-132-deploy   1/1       Running            0          32s
sitch-jsf-backend-des-132-tqtj6    0/1       ImagePullBackOff   0          29s
sitch-jsf-backend-des-132-tqtj6   0/1       ErrImagePull   0         32s



deu merda
