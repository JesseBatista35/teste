-sh-4.2$ oc get resourcequota,limitrange -n sideo-des
No resources found.
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc describe resourcequota -n sideo-des
-sh-4.2$ oc get dc,deploy,pods -n sideo-des
NAME                                                                  REVISION   DESIRED   CURRENT   TRIGGERED BY
deploymentconfig.apps.openshift.io/sideo-backend-des                  372        1         1
deploymentconfig.apps.openshift.io/sideo-backend-des2-des             58         1         1
deploymentconfig.apps.openshift.io/sideo-backend-des3-des             33         1         1
deploymentconfig.apps.openshift.io/sideo-backend-des4-des             6          0         0
deploymentconfig.apps.openshift.io/sideo-backend-des5-des             4          0         0
deploymentconfig.apps.openshift.io/sideo-batch-des                    9          1         0
deploymentconfig.apps.openshift.io/sideo-custodia-titulos-des         66         1         1
deploymentconfig.apps.openshift.io/sideo-encerramento-de-contas-des   78         1         1
deploymentconfig.apps.openshift.io/sideo-frontend-des                 173        1         1
deploymentconfig.apps.openshift.io/sideo-frontend-des2-des            29         1         1
deploymentconfig.apps.openshift.io/sideo-frontend-des3-des            21         1         1
deploymentconfig.apps.openshift.io/sideo-frontend-des4-des            3          0         0
deploymentconfig.apps.openshift.io/sideo-frontend-des5-des            2          0         0
deploymentconfig.apps.openshift.io/sideo-tesouro-direto-des           88         1         1
deploymentconfig.apps.openshift.io/sideo-tesouro-online-api-des       2          1         0

NAME                                             READY     STATUS      RESTARTS   AGE
pod/sideo-backend-des-371-deploy                 0/1       Completed   0          5d2h
pod/sideo-backend-des-372-deploy                 0/1       Completed   0          134m
pod/sideo-backend-des-372-msvjc                  1/1       Running     0          134m
pod/sideo-backend-des2-des-57-deploy             0/1       Completed   0          6d4h
pod/sideo-backend-des2-des-58-deploy             0/1       Completed   0          5d3h
pod/sideo-backend-des2-des-58-kblwq              1/1       Running     0          5d3h
pod/sideo-backend-des3-des-32-deploy             0/1       Completed   0          6d4h
pod/sideo-backend-des3-des-33-deploy             0/1       Completed   0          92m
pod/sideo-backend-des3-des-33-s5stm              1/1       Running     0          92m
pod/sideo-backend-des4-des-5-deploy              0/1       Error       0          6d21h
pod/sideo-backend-des4-des-6-deploy              0/1       Error       0          6d1h
pod/sideo-batch-des-9-deploy                     0/1       Error       0          5d20h
pod/sideo-custodia-titulos-des-66-deploy         0/1       Completed   0          230d
pod/sideo-custodia-titulos-des-66-ffzlx          1/1       Running     0          230d
pod/sideo-encerramento-de-contas-des-77-deploy   0/1       Completed   0          273d
pod/sideo-encerramento-de-contas-des-78-deploy   0/1       Completed   0          273d
pod/sideo-encerramento-de-contas-des-78-tvhcf    1/1       Running     0          273d
pod/sideo-frontend-des-172-deploy                0/1       Completed   0          6d4h
pod/sideo-frontend-des-173-deploy                0/1       Completed   0          5d2h
pod/sideo-frontend-des-173-j95zd                 2/2       Running     0          5d2h
pod/sideo-frontend-des2-des-28-deploy            0/1       Completed   0          5d20h
pod/sideo-frontend-des2-des-29-7q4gz             2/2       Running     0          5d3h
pod/sideo-frontend-des2-des-29-deploy            0/1       Completed   0          5d3h
pod/sideo-frontend-des3-des-20-deploy            0/1       Completed   0          5d20h
pod/sideo-frontend-des3-des-21-622qg             2/2       Running     0          92m
pod/sideo-frontend-des3-des-21-deploy            0/1       Completed   0          92m
pod/sideo-frontend-des4-des-2-deploy             0/1       Completed   0          12d
pod/sideo-frontend-des4-des-3-deploy             0/1       Completed   0          5d20h
pod/sideo-frontend-des5-des-1-deploy             0/1       Completed   0          12d
pod/sideo-frontend-des5-des-2-deploy             0/1       Completed   0          5d20h
pod/sideo-tesouro-direto-des-87-deploy           0/1       Completed   0          47d
pod/sideo-tesouro-direto-des-88-deploy           0/1       Completed   0          5d20h
pod/sideo-tesouro-direto-des-88-qwjbn            1/1       Running     0          5d20h
pod/sideo-tesouro-online-api-des-2-deploy        0/1       Error       0          5d20h
-sh-4.2$ oc get events -n sideo-des --sort-by=.lastTimestamp | grep -i quota
F1222 13:06:14.134692  120333 sorter.go:306] Field {.lastTimestamp} in *unstructured.Unstructured is an unsortable type: interface, err: unsortable interface: interface
-sh-4.2$
-sh-4.2$
-sh-4.2$
