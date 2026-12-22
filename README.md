. Ver se o SIDEO_CLIENT_SECRET também está vazio

bash
for a in des3-des des4-des des5-des; do
  echo -n "$a: "
  oc get secret sideo-backend-$a -n sideo-des -o jsonpath='{.data.SIDEO_CLIENT_SECRET}' | base64 -d | wc -c
done

2. Validar o banco no des3

O seu oc é antigo e não aceita dc/ no exec, então use o nome do pod:

bash
POD=$(oc get pods -n sideo-des -l deploymentconfig=sideo-backend-des3-des -o jsonpath='{.items[0].metadata.name}')
oc exec $POD -n sideo-des -- curl -s http://localhost:8080/q/health/ready

O Database connections health check precisa estar UP.

3. Preencher a Library

Nos grupos SIDEO-BACKEND-DES4 e SIDEO-BACKEND-DES5:

Variável	De onde tirar
SECRET_DB2	secret do des3
SIDEO_CLIENT_SECRET	secret do des3, se estiver vazio no passo 1
B3_AUTH_CLIENT_SECRET, B3_AUTH_PASSWORD, _ENV.SIDEO_API_KEY	time do SIDEO, pois podem ter se perdido no mesmo clone

Para ler a senha do des3 (não cole a saída aqui nem na W.O.):

bash
oc get secret sideo-backend-des3-des -n sideo-des -o jsonpath='{.data.QUARKUS_DATASOURCE_PASSWORD}' | base64 -d; echo

No DES5, confira também se _ENV.QUARKUS_DATASOURCE_USERNAME é SDEODB02 e se a URL é a mesma, porque esse grupo veio recolhido no que você colou.

4. Publicar

Salve os grupos e crie uma release nova para os stages EC DES4 e EC DES5. Um redeploy da antiga pode usar os valores anteriores. Depois:

bash
oc scale dc/sideo-backend-des5-des dc/sideo-frontend-des4-des dc/sideo-frontend-des5-des --replicas=1 -n sideo-des
oc get pods -n sideo-des | grep -E 'des4|des5' | grep -v deploy
