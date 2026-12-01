-sh-4.2$
-sh-4.2$
-sh-4.2$ oc get pods -n sitch-des -o wide
NAME                               READY     STATUS      RESTARTS   AGE       IP            NODE                       NOMINATED NODE   READINESS GATES
sitch-jsf-backend-des-133-9mhcr    1/1       Running     0          15m       25.1.26.254   ceadecldlx055.nprd.caixa   <none>           <none>
sitch-jsf-backend-des-133-deploy   0/1       Completed   0          15m       25.3.18.96    ceadecldlx043.nprd.caixa   <none>           <none>
sitch-jsf-backend-des-134-deploy   0/1       Error       0          11m       25.3.31.20    ceadecldlx064.nprd.caixa   <none>           <none>
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc get pods -n sitch-des -o wide
NAME                               READY     STATUS      RESTARTS   AGE       IP            NODE                       NOMINATED NODE   READINESS GATES
sitch-jsf-backend-des-133-9mhcr    1/1       Running     0          15m       25.1.26.254   ceadecldlx055.nprd.caixa   <none>           <none>
sitch-jsf-backend-des-133-deploy   0/1       Completed   0          15m       25.3.18.96    ceadecldlx043.nprd.caixa   <none>           <none>
sitch-jsf-backend-des-134-deploy   0/1       Error       0          11m       25.3.31.20    ceadecldlx064.nprd.caixa   <none>           <none>
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc rsh -n sitch-des sitch-jsf-backend-des-134-hhkxq df -h /sitch /sistemas/SITCH
Error from server (NotFound): pods "sitch-jsf-backend-des-134-hhkxq" not found
-sh-4.2$ oc get pod sitch-jsf-backend-des-134-hhkxq -n sitch-des
No resources found.
Error from server (NotFound): pods "sitch-jsf-backend-des-134-hhkxq" not found
-sh-4.2$ oc logs sitch-jsf-backend-des-134-hhkxq -n sitch-des --tail=30
Error from server (NotFound): pods "sitch-jsf-backend-des-134-hhkxq" not found
-sh-4.2$
