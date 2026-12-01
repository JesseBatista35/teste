
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc logs sitch-jsf-backend-des-134-deploy -n sitch-des | tail -15
--> Scaling up sitch-jsf-backend-des-134 from 0 to 1, scaling down sitch-jsf-backend-des-133 from 1 to 0 (keep 1 pods available, don't exceed 2 pods)
    Scaling sitch-jsf-backend-des-134 up to 1
error: timed out waiting for any update progress to be made
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc get pods -n sitch-des -o wide -w
NAME                               READY     STATUS      RESTARTS   AGE       IP            NODE                       NOMINATED NODE
sitch-jsf-backend-des-133-9mhcr    1/1       Running     0          18m       25.1.26.254   ceadecldlx055.nprd.caixa   <none>
sitch-jsf-backend-des-133-deploy   0/1       Completed   0          18m       25.3.18.96    ceadecldlx043.nprd.caixa   <none>
sitch-jsf-backend-des-134-deploy   0/1       Error       0          14m       25.3.31.20    ceadecldlx064.nprd.caixa   <none>
^C-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ POD=$(oc get pods -n sitch-des --no-headers | grep sitch-jsf-backend-des | grep -v deploy | grep "1/1" | awk '{print $1}' | tail -1)
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc rsh -n sitch-des $POD df -h /sitch /sistemas/SITCH
Filesystem                                                      Size  Used Avail Use% Mounted on
nprdnfs01.ad.caixa:/fs_sitch                                     50G     0   50G   0% /sitch
nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTISP/SIACB  1.0G     0  1.0G   0% /sistemas/SITCH
-sh-4.2$
-sh-4.2$
-sh-4.2$
