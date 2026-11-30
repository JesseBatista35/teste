
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ POD=$(oc get pod -l name=sigpf-servicos-des -n sigpf-des -o name | tail -1)
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc exec $POD -n sigpf-des -- bash -c 'for h in eh-credito-des-001 eh-compartilhado-des; do for p in 5671 443; do timeout 5 bash -c "</dev/tcp/$h.servicebus.windows.net/$p" 2>/dev/null && echo "$h:$p OK" || echo "$h:$p FALHA"; done; done'
error: invalid resource name "pod/sigpf-servicos-des-1023-bnxd2": [may not contain '/']
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc get pods
NAME                                       READY     STATUS      RESTARTS       AGE
sigpf-autosservico-frontend-des-14-wb5t2   2/2       Running     0              341d
sigpf-canais-des-13-hlptq                  1/1       Running     0              164d
sigpf-cca-frontend-des-84-npqjr            2/2       Running     0              249d
sigpf-host-des-42-qzflt                    2/2       Running     0              153d
sigpf-internet-frontend-des-133-8kchs      2/2       Running     0              185d
sigpf-portal-des-2-f75br                   2/2       Running     0              367d
sigpf-servicos-des-1022-deploy             0/1       Completed   0              3d19h
sigpf-servicos-des-1023-bnxd2              1/1       Running     13 (24h ago)   3d
sigpf-servicos-des-1023-deploy             0/1       Completed   0              3d
sigpf-tdv-web-des-6-6fm6m                  2/2       Running     0              110d
sigpf-vendas-web-des-3-xn4tf               2/2       Running     0              90d
sigpf-xs-des-141-deploy                    0/1       Completed   0              31d
sigpf-xs-des-142-deploy                    0/1       Completed   0              3d
sigpf-xs-des-142-fmhtx                     2/2       Running     0              3d
-sh-4.2$
