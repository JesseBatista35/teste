sh-4.2$ oc rollout latest dc/sitch-jsf-backend-des -n sitch-des
deploymentconfig.apps.openshift.io/sitch-jsf-backend-des rolled out
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc get pods -n sitch-des -w
NAME                               READY     STATUS      RESTARTS   AGE
sitch-jsf-backend-des-130-deploy   0/1       Completed   0          40d
sitch-jsf-backend-des-131-989nk    1/1       Running     1          40d
sitch-jsf-backend-des-131-deploy   0/1       Completed   0          40d
sitch-jsf-backend-des-133-9mhcr    0/1       Running     0          5s
sitch-jsf-backend-des-133-deploy   1/1       Running     0          8s
^C-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ POD=$(oc get pods -n sitch-des --no-headers | grep sitch-jsf-backend-des | grep -v deploy | grep Running | awk '{print $1}' | tail -1)
-sh-4.2$
-sh-4.2$
-sh-4.2$ echo $POD
sitch-jsf-backend-des-133-9mhcr
-sh-4.2$ oc rsh -n sitch-des $POD sh -c 'df -h /sitch /sistemas/SITCH; touch /sitch/teste_esteira && echo ESCRITA OK && rm -f /sitch/teste_esteira'
Filesystem                                                      Size  Used Avail Use% Mounted on
nprdnfs01.ad.caixa:/fs_sitch                                     50G     0   50G   0% /sitch
nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTISP/SIACB  1.0G     0  1.0G   0% /sistemas/SITCH
ESCRITA OK
-sh-4.2$
