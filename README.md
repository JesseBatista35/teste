Para achar a causa, rode no sidis-des:

bash
oc get pod sidis-internet-backend-des-337-65qgr -n sidis-des -o jsonpath='{range .status.initContainerStatuses[*]}{.name}{"\t"}{.ready}{"\t"}{.state}{"\n"}{end}'
oc describe pod sidis-internet-backend-des-337-65qgr -n sidis-des   # ver Events no final
oc logs sidis-internet-backend-des-337-65qgr -c <init-container> -n sidis-des
oc get events -n sidis-des --sort-by=.lastTimestamp | tail -30

Os suspeitos de sempre nesse cenário:

Init do BeyondTrust sem resposta do sicsn.caixa, por timeout ou firewall. É o padrão mais comum em OKD4 NPRD.
Mount de NFS/PV pendurado. Nesse caso o describe mostra FailedMount nos Events.
Pull de imagem lento ou travado.

Dois problemas na esteira, independentes desta falha:

Condição do alias oc-v4.13 nunca é verdadeira. Na task de logs está escrito "okd4_nprd" =~ "ocp", que é uma string literal. Por isso o script sempre usa o oc v3.11 contra um servidor Kubernetes 1.25. Provavelmente a intenção era "$SITE" =~ "ocp".
A task de logs não mostra o init container. Vale fazer ela listar os init containers e o describe quando o principal não sobe, para a próxima falha já trazer o motivo. Sugestão:
bash
oc get pod "$last_pod" -n sidis-des -o jsonpath='{.spec.initContainers[*].name}' | tr ' ' '\n' | while read c; do
  [ -n "$c" ] && { echo "=== init: $c ==="; oc logs "$last_pod" -c "$c" -n sidis-des || true; }
done
oc logs "$last_pod" -c "$app" -n sidis-des || oc describe pod "$last_pod" -n sidis-des

Se você me mandar a saída do describe ou dos logs do init container, eu fecho o diagnóstico.
