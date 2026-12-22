1. Ver o estado atual

bash
oc get resourcequota,limitrange -n sideo-des
oc describe resourcequota -n sideo-des
oc get dc,deploy,pods -n sideo-des
oc get events -n sideo-des --sort-by=.lastTimestamp | grep -i quota

Confira no describe:

Nome da quota: no SINEB era quota-resources.
Chaves usadas: pods, limits.memory, requests.memory e limits.cpu. Altere só as que já existem.
Used x Hard: mostra qual recurso está travando.

2. Dimensionar

Memória: some o limits.memory dos pods de um ambiente e multiplique por 5. Se passar de 8Gi, o valor pedido não comporta os 5 ambientes.
Pods: 5 ambientes × pods por ambiente, com folga para o rollout, que sobe o pod novo e o -deploy antes de derrubar o antigo.
CPU: se houver limite, precisa acompanhar. No SIDSC você usou 8Gi com 8 de CPU.

3. Aplicar

Guarde o backup antes:

bash
oc get resourcequota quota-resources -n sideo-des -o yaml > sideo-des-quota-bkp.yaml

Exemplo com 16 pods e 8 de CPU. Ajuste os valores e as chaves conforme os passos 1 e 2:

bash
oc patch resourcequota quota-resources -n sideo-des --type=merge \
  -p '{"spec":{"hard":{"pods":"16","limits.memory":"8Gi","limits.cpu":"8"}}}'

4. Validar

bash
oc describe resourcequota quota-resources -n sideo-des

Se algum deploy estava travado por cota, redispare com oc rollout latest dc/<nome> -n sideo-des. Se for Deployment, use oc rollout restart deploy/<nome>.

Vale também olhar a REQ000147398607, porque a resolução dela pode já trazer os valores recomendados. Se não trouxer, confirme com o C158822 quantos pods cada ambiente usa.

Me mande a saída do passo 1 que eu fecho os números com você.
