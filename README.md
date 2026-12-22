
[p585600@cadsvaprlx067 ~]$ ^C
[p585600@cadsvaprlx067 ~]$ oc scale dc/sideo-backend-des5-des dc/sideo-frontend-des4-des dc/sideo-frontend-des5-des --replicas=1 -n sideo-des
deploymentconfig.apps.openshift.io/sideo-backend-des5-des scaled
deploymentconfig.apps.openshift.io/sideo-frontend-des4-des scaled
deploymentconfig.apps.openshift.io/sideo-frontend-des5-des scaled
[p585600@cadsvaprlx067 ~]$ sleep 90
[p585600@cadsvaprlx067 ~]$ oc get pods -n sideo-des | grep -E 'des4|des5' | grep -v deploy
sideo-backend-des4-des-8-pq6ph               1/1       Running     0          16m
sideo-backend-des5-des-5-7mdlm               1/1       Running     0          91s
sideo-frontend-des4-des-3-qlgz2              2/2       Running     0          91s
sideo-frontend-des5-des-2-qrm4s              2/2       Running     0          91s
[p585600@cadsvaprlx067 ~]$
