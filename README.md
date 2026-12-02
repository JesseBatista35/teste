
-sh-4.2$
-sh-4.2$
-sh-4.2$ POD=$(oc get pods -n sipgc-des --no-headers | grep informacoes | grep Running | awk '{print $1}' | head -1); date; oc exec -it $POD -n sipgc-des -- bash -c "timeout 5 bash -c '</dev/tcp/des.sigoc.caixa/443' && echo ABERTA || echo SEM CONEXAO"
Qua Dez  2 11:05:33 -03 2026
ABERTA
-sh-4.2$
-sh-4.2$
-sh-4.2$

