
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
^C
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc get dc sigaq-api-gestao-documental-des -n sigaq-des -o jsonpath='{.spec.template.spec.containers[0].resources}{"\n"}'
map[limits:map[cpu:500m memory:256Mi] requests:map[memory:256Mi cpu:200m]]
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc get dc sigaq-api-gestao-documental-des -n sigaq-des -o jsonpath='{.spec.paused}{"\n"}'

-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc rollout latest dc/sigaq-api-gestao-documental-des -n sigaq-des
deploymentconfig.apps.openshift.io/sigaq-api-gestao-documental-des rolled out
-sh-4.2$ ^C
-sh-4.2$ oc rollout latest dc/sigaq-api-gestao-documental-des -n sigaq-des
error: #68 is already in progress (Running).
-sh-4.2$ c get pods -n sigaq-des -w | grep gestao-documental
-sh: c: comando não encontrado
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
sigaq-api-gestao-documental-des-67-deploy   0/1       Error       0          24m
sigaq-api-gestao-documental-des-68-56zp7    0/1       Running     0          32s
sigaq-api-gestao-documental-des-68-deploy   1/1       Running     0          36s

