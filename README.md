
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc get pods --all-namespaces -o wide --field-selector spec.nodeName=ceadecldlx082.nprd.caixa | grep -i -E "ContainerCreating|Init|Pending"
sicow-des                                sicow-seg-job-des-13-bspgt                                   0/1       ContainerCreating   0               5d5h      <none>           ceadecldlx082.nprd.caixa   <none>           <none>
siptn-tqs                                siptn-batch-tqs-10-qwbj2                                     0/1       ContainerCreating   0               419d      <none>           ceadecldlx082.nprd.caixa   <none>           <none>
sirft-tqs                                sirft-internet-tqs-4-qnx2z                                   0/1       ContainerCreating   0               251d      <none>           ceadecldlx082.nprd.caixa   <none>           <none>
sitch-des                                sitch-jsf-backend-des-134-6xl6q                              0/1       ContainerCreating   0               6m52s     <none>           ceadecldlx082.nprd.caixa   <none>           <none>
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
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
-sh-4.2$
