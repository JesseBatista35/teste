1. Resposta externa dos dois módulos

bash
for h in sispi-med-gestao-des sispi-batch-resolve-pendencia-des; do
  echo "== $h"
  curl -ks -o /dev/null -D - https://$h.apps.pixnprd4.caixa/q/health/ready | egrep -i '^HTTP|server|x-envoy'
done

Se o med-gestao mostrar x-envoy-upstream-service-time, fica provado que o Gateway compartilhado funciona e só falta rota para o nosso host.

2. Qual Gateway gerou cada Route (labels do IOR)

bash
oc get route -n istio-system -o custom-columns=NAME:.metadata.name,HOST:.spec.host,GW:.metadata.labels.maistra\\.io/gateway-name,GWNS:.metadata.labels.maistra\\.io/gateway-namespace \
  | egrep 'NAME|med-gestao|resolve-pendencia'

Isso mostra o nome e o namespace do Gateway dos dois hosts, sem precisar listar Gateway. Se os dois apontarem para o mesmo Gateway, o problema está só no VirtualService.

3. Permissões que você tem

bash
for r in virtualservices gateways destinationrules; do echo -n "$r: "; oc auth can-i get $r -n sispi-des; done
oc get smmr -n istio-system -o jsonpath='{.items[*].status.configuredMembers}' 2>&1 | tr ' ' '\n' | grep sispi

4. Service e pod: portas, nomes e sidecar

bash
for s in sispi-med-gestao-des sispi-batch-resolve-pendencia-des; do
  echo "== svc $s"; oc get svc $s -n sispi-des -o jsonpath='{range .spec.ports[*]}{.name}{" "}{.port}{"->"}{.targetPort}{"\n"}{end}{.spec.selector}{"\n"}'
done
oc get pods -n sispi-des -o custom-columns=POD:.metadata.name,CONTAINERS:.spec.containers[*].name | egrep 'POD|med-gestao|resolve-pendencia'

Confira se os dois têm o istio-proxy e se o nome da porta segue o mesmo padrão (http, http-8080...).

5. O que a release aplicou (está no seu escopo)
No Azure DevOps, abra o log da última release DES de cada um. Procure por virtualservice e gateway. A pergunta é se o med-gestao mostra algo como virtualservice.networking.istio.io/... created/configured e o resolve-pendencia não, ou mostra outro host. Se a release do batch não cria o VirtualService (por ser batch, ou por variável/template diferente), a correção é na própria release. Nesse caso nem precisa do time de mesh.

Mande as saídas de 1 a 4 e, se der, o trecho do log de release do passo 5.
