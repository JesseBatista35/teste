Antes de encaminhar, confirme em 2 minutos:

Veja se o secret do cluster bate com a Library (BT_CLIENT_ID = e566e421-...):
bash
oc get secret bt-client-secret-sidis-internet-backend-des -n sidis-des -o jsonpath='{.data.BT_CLIENT_ID}' | base64 -d; echo
oc get secret bt-client-secret-sidis-internet-backend-des -n sidis-des -o jsonpath='{.metadata.creationTimestamp}{"\n"}'
Teste o token direto para ver a mensagem de erro do cofre:
bash
ID=$(oc get secret bt-client-secret-sidis-internet-backend-des -n sidis-des -o jsonpath='{.data.BT_CLIENT_ID}' | base64 -d)
SEC=$(oc get secret bt-client-secret-sidis-internet-backend-des -n sidis-des -o jsonpath='{.data.BT_CLIENT_SECRET}' | base64 -d)
curl -sk -X POST https://sicsn.caixa/BeyondTrust/api/public/v3/Auth/connect/token \
  -d "grant_type=client_credentials" --data-urlencode "client_id=$ID" --data-urlencode "client_secret=$SEC"; echo

Se a máquina onde você está não alcançar o sicsn.caixa, rode o teste de dentro do pod 333 com oc rsh.

Como ler o resultado:

ID ou secret diferentes da Library: a release gravou valor errado no secret. Corrija a Library ou a task que cria o secret e refaça o deploy.
Valores iguais e o curl retornando invalid_client: a credencial não vale mais no cofre. Encaminhe à Segurança ou ao time do cofre para validar ou regenerar o client e566e421-eba4-4ab5-a075-7b9658b051ed. Depois atualize BT_CLIENT_SECRET no grupo SIDIS-internet-backend-BT-VAULT-DES.
Retornou token: o problema está nas permissões dos segredos da lista (SIDIS_DES/...), e o 400 viria em outra chamada. Me mande a saída nesse caso.

A aplicação continua no ar pelo pod 333, então DES não está indisponível. Só as versões novas não sobem.

Um aviso à parte: no grupo DES ficaram em texto aberto SIDIS-SECRET, KEYCLOAK_CREDENTIAL e SIDIS-INT_API_KEY, e no grupo TQS também SIDIS-SERVICE_CERTIFICATE_PASSWORD. Valeria marcar essas variáveis como secretas ou levá-las para o cofre.
