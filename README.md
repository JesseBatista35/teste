1. Conferir as senhas, só pelo tamanho

bash
for a in des des2-des des3-des des4-des des5-des; do
  echo -n "$a: "
  oc get secret sideo-backend-$a -n sideo-des -o jsonpath='{.data.QUARKUS_DATASOURCE_PASSWORD}' | base64 -d | wc -c
done

2. Confirmar que o des3 conecta no banco

bash
oc exec dc/sideo-backend-des3-des -n sideo-des -- curl -s http://localhost:8080/q/health/ready

Só siga se o banco estiver UP. Com senha errada, o probe tentaria a cada 10 s e poderia bloquear o SDEODB02, que outros ambientes também usam.

3. Corrigir na origem

Na Library do Azure DevOps, abra o grupo de variáveis do backend DES4 e compare a senha com a do DES3. Preencha e rode a release. Verifique também o DES5.

Se quiser testar antes direto no cluster:

bash
PW=$(oc get secret sideo-backend-des3-des -n sideo-des -o jsonpath='{.data.QUARKUS_DATASOURCE_PASSWORD}')
oc patch secret sideo-backend-des4-des -n sideo-des -p "{\"data\":{\"QUARKUS_DATASOURCE_PASSWORD\":\"$PW\"}}"
unset PW
oc rollout cancel dc/sideo-backend-des4-des -n sideo-des
oc rollout latest dc/sideo-backend-des4-des -n sideo-des

Se o latest reclamar de rollout em andamento, espere alguns segundos e repita. Esse ajuste é provisório: a próxima release pode sobrescrever o secret com o valor vazio.

4. Depois do backend

Suba o sideo-frontend-des4-des para 1 réplica e repita o processo no des5.
sideo-batch-des e sideo-tesouro-online-api-des precisam do próprio log para saber se é a mesma causa.

Atenção: o describe trouxe em texto aberto o QUARKUS_OIDC-CLIENT_CREDENTIALS_SECRET e a API_MANAGER_KEY. Não anexe essa saída na W.O. O ideal é o time levar os dois para secret e avaliar a troca.

Me mande o resultado dos passos 1 e 2.
