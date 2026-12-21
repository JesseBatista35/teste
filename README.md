Corrigir no DC e subir

bash
oc rollout cancel dc/sigpd-frontend-tqs -n sigpd-tqs

oc set resources dc/sigpd-frontend-tqs -n sigpd-tqs -c sigpd-frontend-tqs \
  --requests=cpu=200m,memory=512Mi --limits=cpu=500m,memory=1Gi

oc get rc -n sigpd-tqs | grep sigpd-frontend-tqs

Se não surgir uma RC nova:

bash
oc rollout latest dc/sigpd-frontend-tqs -n sigpd-tqs

Acompanhe até concluir:

bash
oc rollout status dc/sigpd-frontend-tqs -n sigpd-tqs

2. Reexecutar o stage EC TQS e conferir se o valor se mantém

bash
oc get dc sigpd-frontend-tqs -n sigpd-tqs -o jsonpath='{.spec.template.spec.containers[*].resources}{"\n"}'
Continuou 200m: o valor antigo estava só no DC, e está resolvido.
Voltou para 30m: a release está regravando. Aí a correção é na origem, no passo 3.

3. Só se voltar para 30m: achar a origem

bash
oc get templates --all-namespaces | grep angular-caixa-release
oc get template angular-caixa-release -n <namespace> -o yaml | grep -n -iE -B3 -A3 "cpu|30m"

Se não achar o template no cluster, ele deve estar em arquivo: veja o log da task "Criando nova APP". Se for um template compartilhado, não altere o padrão direto, porque isso afeta outros sistemas. Prefira passar 200m por parâmetro só nesta release, se o template permitir.

Keycloak: abra o grupo SIGPD-FRONTEND-TQS e confira _ENV.KEYCLOAK_SSO_API. A RC-86 subiu com https://login.des.caixa/auth, igual ao grupo de DES. Confirme com o dev se TQS deveria usar https://login.tqs.caixa/auth. Se for trocar, faça antes de reexecutar o stage e aproveite a mesma execução.

Me manda o resultado do passo 2.
