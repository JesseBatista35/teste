Problema: as releases do SIDIS-internet-backend em DES (OKD4 NPRD, namespace sidis-des) falhavam na task "Verificando Status do Deployment" por timeout. Os novos pods (RC 334 a 338) ficavam presos em Init:Error / PodInitializing e não substituíam o pod em execução (RC 333).

Causa raiz: o init container secrets-agent-sidecar não conseguia autenticar no cofre BeyondTrust (sicsn.caixa). O endpoint de token retornava HTTP 400 com a mensagem "Users client secret is expired": o client secret do API Registration da aplicação (Client ID e566e421-eba4-4ab5-a075-7b9658b051ed) estava expirado. Sem token, os segredos não eram baixados e o init container secrets-check falhava.

Solução:
1. Client secret renovado no BeyondTrust.
2. Grupos de variáveis da release ajustados para o novo padrão (SIDIS-BT-VAULT-SECRET-DES com BT_CLIENT_ID/BT_CLIENT_SECRET e SIDIS-INTERNET-BACKEND-BT-VAULT-DES com BT_SECRETS_LIST).
3. Release SIDIS-internet-backend-1.0.0.57-SNAPSHOT(5) executada com sucesso no stage EC DES em 01/12/2026.

Validação: o pod sidis-internet-backend-des-339 subiu em Running, os init containers carregaram os segredos do cofre ("Arquivo secrets.properties encontrado, carregando propriedades") e o JBoss EAP 7.4.14 iniciou normalmente.

Observação: o client secret do BeyondTrust tem validade. Recomenda-se acompanhar a próxima expiração e verificar também a credencial de TQS (SIDIS-internet-backend-BT-VAULT-TQS), que pode ter sido criada na mesma época.
