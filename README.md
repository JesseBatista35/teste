Confirmar o motivo

bash
oc logs sitch-jsf-backend-des-134-deploy -n sitch-des | tail -15

O esperado é algo como timed out waiting for any update progress ou Pod took longer than 600 seconds to become ready.

Refazer
Rode a release de novo no Azure DevOps (EC DES). Se preferir, pode só fazer oc rollout retry dc/sitch-jsf-backend-des -n sitch-des, mas a release é melhor porque fecha como sucesso no histórico dela. Enquanto roda, acompanhe o nó:

bash
oc get pods -n sitch-des -o wide -w

Se o pod novo cair de novo no ceadecldlx082, apague na hora (oc delete pod <nome> -n sitch-des), assim sobra tempo dentro do timeout.

Quando o pod novo ficar 1/1, valide:

bash
POD=$(oc get pods -n sitch-des --no-headers | grep sitch-jsf-backend-des | grep -v deploy | grep "1/1" | awk '{print $1}' | tail -1)
oc rsh -n sitch-des $POD df -h /sitch /sistemas/SITCH

Esse risco de cair no 082 vai continuar para qualquer sistema até a equipe do cluster corrigir ou dar cordon no nó. Vale abrir aquele chamado ainda hoje.
