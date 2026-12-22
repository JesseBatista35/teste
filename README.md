
-sh-4.2$
-sh-4.2$ oc logs sideo-backend-des4-des-6-deploy -n sideo-des
--> Scaling sideo-backend-des4-des-6 to 1
error: update acceptor rejected sideo-backend-des4-des-6: pods for rc 'sideo-des/sideo-backend-des4-des-6' took longer than 600 seconds to become available
-sh-4.2$ oc logs sideo-batch-des-9-deploy -n sideo-des
--> Scaling sideo-batch-des-9 to 1
error: update acceptor rejected sideo-batch-des-9: pods for rc 'sideo-des/sideo-batch-des-9' took longer than 600 seconds to become available
-sh-4.2$ oc logs sideo-tesouro-online-api-des-2-deploy -n sideo-des
--> Scaling sideo-tesouro-online-api-des-2 to 1
error: update acceptor rejected sideo-tesouro-online-api-des-2: pods for rc 'sideo-des/sideo-tesouro-online-api-des-2' took longer than 600 seconds to become available
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc get appliedclusterresourcequota -n sideo-des
No resources found.
-sh-4.2$ oc get namespace sideo-des -o yaml | grep -iE 'node-selector|quota'
-sh-4.2$ oc get events -n sideo-des | grep -iE 'quota|insufficient|FailedScheduling|FailedCreate|OOM'
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc get dc -n sideo-des -o custom-columns='NOME:.metadata.name,REPLICAS:.spec.replicas,REQ:.spec.template.spec.containers[*].resources.requests.memory,LIM:.spec.template.spec.containers[*].resources.limits.memory,NODESEL:.spec.template.spec.nodeSelector'
NOME                               REPLICAS   REQ       LIM       NODESEL
sideo-backend-des                  1          512Mi     4Gi       <none>
sideo-backend-des2-des             1          512Mi     4Gi       <none>
sideo-backend-des3-des             1          512Mi     4Gi       <none>
sideo-backend-des4-des             0          512Mi     4Gi       <none>
sideo-backend-des5-des             0          512Mi     4Gi       <none>
sideo-batch-des                    1          1Gi       1Gi       <none>
sideo-custodia-titulos-des         1          1Gi       2Gi       <none>
sideo-encerramento-de-contas-des   1          256Mi     1Gi       <none>
sideo-frontend-des                 1          512Mi     512Mi     <none>
sideo-frontend-des2-des            1          512Mi     512Mi     <none>
sideo-frontend-des3-des            1          512Mi     512Mi     <none>
sideo-frontend-des4-des            0          512Mi     512Mi     <none>
sideo-frontend-des5-des            0          512Mi     512Mi     <none>
sideo-tesouro-direto-des           1          1Gi       4Gi       <none>
sideo-tesouro-online-api-des       1          1Gi       1Gi       <none>
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc scale dc/sideo-backend-des4-des --replicas=1 -n sideo-des
deploymentconfig.apps.openshift.io/sideo-backend-des4-des scaled
-sh-4.2$ oc rollout latest dc/sideo-backend-des4-des -n sideo-des
deploymentconfig.apps.openshift.io/sideo-backend-des4-des rolled out
-sh-4.2$ oc get pods -n sideo-des -w | grep des4
sideo-backend-des4-des-6-deploy              0/1       Error               0          6d
sideo-backend-des4-des-7-deploy              0/1       ContainerCreating   0          0s
sideo-frontend-des4-des-2-deploy             0/1       Completed           0          12d
sideo-frontend-des4-des-3-deploy             0/1       Completed           0          5d
sideo-backend-des4-des-7-deploy   0/1       ContainerCreating   0         2s
sideo-backend-des4-des-7-deploy   1/1       Running   0         3s
sideo-backend-des4-des-7-p7c2p   0/1       Pending   0         0s
sideo-backend-des4-des-7-p7c2p   0/1       Pending   0         0s
sideo-backend-des4-des-7-p7c2p   0/1       ContainerCreating   0         0s
sideo-backend-des4-des-7-p7c2p   0/1       ContainerCreating   0         2s
sideo-backend-des4-des-7-p7c2p   0/1       Running   0         3s
^C
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
