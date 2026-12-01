-sh-4.2$
-sh-4.2$ oc get pods -n sitch-des -o wide
NAME                               READY     STATUS      RESTARTS   AGE       IP            NODE                       NOMINATED NODE   READINESS GATES
sitch-jsf-backend-des-134-deploy   0/1       Error       0          26m       25.3.31.20    ceadecldlx064.nprd.caixa   <none>           <none>
sitch-jsf-backend-des-135-deploy   0/1       Completed   0          9m20s     25.1.10.122   ceadecldlx028.nprd.caixa   <none>           <none>
sitch-jsf-backend-des-135-nxpqc    1/1       Running     0          9m16s     25.1.14.232   ceadecldlx033.nprd.caixa   <none>           <none>
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc rsh -n sitch-des sitch-jsf-backend-des-135-nxpqc df -h /sitch /sistemas/SITCH
Filesystem                                                      Size  Used Avail Use% Mounted on
nprdnfs01.ad.caixa:/fs_sitch                                     50G     0   50G   0% /sitch
nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTISP/SIACB  1.0G     0  1.0G   0% /sistemas/SITCH
-sh-4.2$
