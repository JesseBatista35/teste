1. Ver por que os deploys falharam

bash
oc logs sideo-backend-des4-des-6-deploy -n sideo-des
oc logs sideo-batch-des-9-deploy -n sideo-des
oc logs sideo-tesouro-online-api-des-2-deploy -n sideo-des

2. Descartar cota em nível de cluster e restrição de node

bash
oc get appliedclusterresourcequota -n sideo-des
oc get namespace sideo-des -o yaml | grep -iE 'node-selector|quota'
oc get events -n sideo-des | grep -iE 'quota|insufficient|FailedScheduling|FailedCreate|OOM'

O erro no seu comando de eventos veio do --sort-by, por isso tirei. Os eventos expiram rápido, então pode vir vazio.

3. Ver a memória configurada em cada DC

bash
oc get dc -n sideo-des -o custom-columns='NOME:.metadata.name,REPLICAS:.spec.replicas,REQ:.spec.template.spec.containers[*].resources.requests.memory,LIM:.spec.template.spec.containers[*].resources.limits.memory,NODESEL:.spec.template.spec.nodeSelector'

4. Se os logs não explicarem, reproduzir no des4

bash
oc scale dc/sideo-backend-des4-des --replicas=1 -n sideo-des
oc rollout latest dc/sideo-backend-des4-des -n sideo-des
oc get pods -n sideo-des -w | grep des4

Em outro terminal, rode oc describe pod <pod-do-des4> -n sideo-des:

Pending com Insufficient memory/cpu: falta capacidade nos nodes, e aí o pedido de nodes faz sentido.
exceeded quota: há cota em nível de cluster.
OOMKilled: o limite de memória do container está baixo e se ajusta no DC/release.
CrashLoopBackOff ou probe falhando sem OOM: provavelmente é aplicação ou configuração, e aumentar recurso não resolve.

Me mande as saídas dos passos 1 a 3. O log do sideo-backend-des4-des-6-deploy é o mais importante.
