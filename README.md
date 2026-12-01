
-sh-4.2$
-sh-4.2$ oc get pods -n sitch-des -o wide
NAME                               READY     STATUS              RESTARTS   AGE       IP            NODE                       NOMINATED NODE   READINESS GATES
sitch-jsf-backend-des-133-9mhcr    1/1       Running             0          10m       25.1.26.254   ceadecldlx055.nprd.caixa   <none>           <none>
sitch-jsf-backend-des-133-deploy   0/1       Completed           0          11m       25.3.18.96    ceadecldlx043.nprd.caixa   <none>           <none>
sitch-jsf-backend-des-134-6xl6q    0/1       ContainerCreating   0          6m59s     <none>        ceadecldlx082.nprd.caixa   <none>           <none>
sitch-jsf-backend-des-134-deploy   1/1       Running             0          7m3s      25.3.31.20    ceadecldlx064.nprd.caixa   <none>           <none>
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ ^C
-sh-4.2$ oc delete pod sitch-jsf-backend-des-134-6xl6q -n sitch-des
pod "sitch-jsf-backend-des-134-6xl6q" deleted
-sh-4.2$ oc get pods -n sitch-des -o wide -w
NAME                               READY     STATUS      RESTARTS   AGE       IP            NODE                       NOMINATED NODE
sitch-jsf-backend-des-133-9mhcr    1/1       Running     0          13m       25.1.26.254   ceadecldlx055.nprd.caixa   <none>
sitch-jsf-backend-des-133-deploy   0/1       Completed   0          13m       25.3.18.96    ceadecldlx043.nprd.caixa   <none>
sitch-jsf-backend-des-134-deploy   1/1       Running     0          9m        25.3.31.20    ceadecldlx064.nprd.caixa   <none>
sitch-jsf-backend-des-134-hhkxq    0/1       Running     0          1m        25.1.14.231   ceadecldlx033.nprd.caixa   <none>
^C-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ ^C
-sh-4.2$ POD=$(oc get pods -n sitch-des --no-headers | grep sitch-jsf-backend-des-134 | grep -v deploy | grep Running | awk '{print $1}')
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc rsh -n sitch-des $POD df -h /sitch /sistemas/SITCH
error: Internal error occurred: error executing command in container: container is not created or running
-sh-4.2$
