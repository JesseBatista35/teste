sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc set env dc --all -n sidcx-des --list | grep -iE "jdbc|datasource|url"
QUARKUS_DATASOURCE_DIALECT=org.hibernate.dialect.OracleDialect
QUARKUS_DATASOURCE_DRIVER=oracle.jdbc.driver.OracleDriver
QUARKUS_DATASOURCE_JDBC_URL=jdbc:oracle:thin:@cnpexdadvm01-scan8.extra.caixa.gov.br:1521/ORAD01BC
QUARKUS_DATASOURCE_KIND=oracle
QUARKUS_DATASOURCE_USERNAME=SDCXDS01
QUARKUS_OIDC_AUTH_SERVER_URL=https://login.des.caixa/auth/realms/intranet
SIDCX_MENU_MANUAL_CIF_BASE_URL=https://caixa.sharepoint.com/:b:/s/DOC_SIDCX/IQBDBCUq7imGT6OJqGEgRrqkAd_r2XYtNptzlBaItbtsZh4?e=AhyvCx
SPA_TGOV_URL=https://sidcx-transferegov-microfront-des.apps.nprd.caixa/
# QUARKUS_DATASOURCE_PASSWORD from secret sidcx-backend-quarkus-des, key QUARKUS_DATASOURCE_PASSWORD
QUARKUS_OIDC_AUTH_SERVER_URL=https://login.des.caixa/auth/realms/intranet
APIM_PARCEIROS_CONSULTA_SELIC_URL=/bacen_indices/dados/serie/bcdata.sgs.432/dados
APIM_PARCEIROS_CONSULTA_TR_URL=/bacen_indices/dados/serie/bcdata.sgs.226/dados
CAW_API_EXCLUIR_FE_URL=https://ibmspad2.caixa:5001/sidcx-zcee-api/v1/contas/exclusao-fe
CAW_API_FEPORPRODUTO_URL=https://ibmspad2.caixa:5001/sidcx-zcee-api/v1/fe-por-produto
CAW_API_HISTORICO_FE_URL=https://ibmspad2.caixa:5001/sidcx-zcee-api/v1/historico-fe
CAW_API_INCLUIR_PRODUTOPROPRIEDADE_URL=https://ibmspad2.caixa:5001/sidcx-zcee-api/v1/contas/inclusao-fe
SID52_API_INCLUIR_SELIC_URL=/sid52/v1/taxas/taxa-selic
SID52_API_INCLUIR_TR_URL=/sid52/v1/taxas/taxa-referencial
APIM_PARCEIROS_CONSULTA_SELIC_URL=/bacen_indices/dados/serie/bcdata.sgs.432/dados
APIM_PARCEIROS_CONSULTA_TR_URL=/bacen_indices/dados/serie/bcdata.sgs.226/dados
CAW_API_EXCLUIR_FE_URL=https://ibmspad2.caixa:5001/sidcx-zcee-api/v1/contas/exclusao-fe
CAW_API_FEPORPRODUTO_URL=https://ibmspad2.caixa:5001/sidcx-zcee-api/v1/fe-por-produto
CAW_API_HISTORICO_FE_URL=https://ibmspad2.caixa:5001/sidcx-zcee-api/v1/historico-fe
CAW_API_INCLUIR_PRODUTOPROPRIEDADE_URL=https://ibmspad2.caixa:5001/sidcx-zcee-api/v1/contas/inclusao-fe
SID52_API_INCLUIR_SELIC_URL=/sid52/v1/taxas/taxa-selic
SID52_API_INCLUIR_TR_URL=/sid52/v1/taxas/taxa-referencial
FEATURE_ENTRY_URL_1=https://sidcx-transferegov-microfront-des.apps.nprd.caixa/
FEATURE_ENTRY_URL_2=https://sidcx-mf-remanejamento-des.apps.nprd.caixa
SHELL_URL=https://sidcx-frontend-des.apps.nprd.caixa/
SIDCX_BACKEND_URL=https://sidcx-backend-quarkus-des.apps.nprd.caixa
QUARKUS_DATASOURCE_DB_KIND=oracle
QUARKUS_DATASOURCE_DIALECT=org.hibernate.dialect.OracleDialect
QUARKUS_DATASOURCE_DRIVER=oracle.jdbc.driver.OracleDriver
QUARKUS_DATASOURCE_JDBC_URL=jdbc:oracle:thin:@cnpexdadvm01-scan8.extra.caixa.gov.br:1521/ORAD01BC
QUARKUS_DATASOURCE_USERNAME=SDCXDS01
QUARKUS_OIDC_AUTH-SERVER-URL=https://login.des.caixa/auth/realms/intranet
QUARKUS_OIDC_INTERNET2_AUTH-SERVER-URL=https://logindes.caixa.gov.br/auth/realms/internet
QUARKUS_OIDC_INTERNET_AUTH-SERVER-URL=https://logindes.caixa.gov.br/auth/realms/internet
# QUARKUS_DATASOURCE_PASSWORD from secret sidcx-transferegov-api-des, key QUARKUS_DATASOURCE_PASSWORD
QUARKUS_DATASOURCE_DIALECT=org.hibernate.dialect.OracleDialect
QUARKUS_DATASOURCE_DRIVER=oracle.jdbc.driver.OracleDriver
QUARKUS_DATASOURCE_JDBC_URL=jdbc:oracle:thin:@cnpexdadvm01-scan8.extra.caixa.gov.br:1521/ORAD01BC
QUARKUS_DATASOURCE_KIND=oracle
QUARKUS_DATASOURCE_USERNAME=SDCXDS01
QUARKUS_OIDC_AUTH_SERVER-URL=https://login.des.caixa/auth/realms/intranet
QUARKUS_OIDC_CLIENT_AUTH_SERVER-URL=https://login.des.caixa/auth/realms/intranet
QUARKUS_OIDC_INTERNET2_AUTH-SERVER-URL=https://logindes.caixa.gov.br/auth/realms/internet
QUARKUS_OIDC_INTERNET_AUTH-SERVER-URL=https://logindes.caixa.gov.br/auth/realms/internet
# QUARKUS_DATASOURCE_PASSWORD from secret sidcx-transferegov-backend-des, key QUARKUS_DATASOURCE_PASSWORD
JAVA_OPTS_MONITORING=-javaagent:/opt/apm_agent/elastic-apm-agent.jar -Delastic.apm.config_file=/opt/apm_agent/elasticapm.properties -Delastic.apm.service_name=sidcx-transferegov-batch -Delastic.apm.environment=des -Delastic.apm.application_packages=br.gov.caixa -Delastic.apm.server_urls=http://apm-server-devops.produtos.caixa -Delastic.apm.global_labels=deployment=sidcx-transferegov-batch
SIDCX_BACKEND_URL=https://sidcx-backend-quarkus-des.apps.nprd.caixa
SIDCX_TGOV_BACKEND_URL=https://sidcx-transferegov-backend-des.apps.nprd.caixa
SIDCX_BACKEND_URL=https://sidcx-backend-quarkus-des.apps.nprd.caixa
SIDCX_TGOV_BACKEND_URL=https://sidcx-transferegov-backend-des.apps.nprd.caixa
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc set env dc/sidcx-backend-quarkus-des -n sidcx-des --list | grep -iE "jdbc|datasource|timeout"
QUARKUS_DATASOURCE_DIALECT=org.hibernate.dialect.OracleDialect
QUARKUS_DATASOURCE_DRIVER=oracle.jdbc.driver.OracleDriver
QUARKUS_DATASOURCE_JDBC_URL=jdbc:oracle:thin:@cnpexdadvm01-scan8.extra.caixa.gov.br:1521/ORAD01BC
QUARKUS_DATASOURCE_KIND=oracle
QUARKUS_DATASOURCE_USERNAME=SDCXDS01
# QUARKUS_DATASOURCE_PASSWORD from secret sidcx-backend-quarkus-des, key QUARKUS_DATASOURCE_PASSWORD
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$


Skip to main content
projetos
/
Caixa
/
Pipelines
/
Releases
/
SIDCX-backend
Search








All pipelines

SIDCX

SIDCX-backend
Predefined variables
SonarQube Variables (1)
Variáveis com dados do SonarQube
Scopes: Release
Usuario-Azure-DevOps (12)
Scopes: Release
MONITORACAO_LOGS (4)
REQ000143540550 - Conforme autorizado na req por FLAVIO ALMEIDA GAGLIARDI, removido as variáveis JAVA_OPTS_MONITORING e URL_APM_SERVER, por entrar em conflitos com releases que utilizam o Application Insights
Scopes: Release
EGRESS_IP_OKD (88)
WO0000072264656 - Config Portal Infrafácil NO_PROXY
Scopes: Release
OKD-REGISTRY-CENTRALIZADO (7)
Credenciais para o Registry Centralizado - Produtos 4 (OKD)
Scopes: Release
Compartilhamentos (4)

Scopes: Release
OKD-4-NPRD (12)
Credenciais para o Cluster OKD4 de NPRD (DES/TQS/HMP)
Scopes: EC DES,EC TQS,EC HMP
SIDCX-backend-des (32)
Scopes: EC DES
PATH_DESTINO
/SIDCX
PATH_NFS
/ifs/CADSVISISD4/SERVIDORES/CETAD
SERVER_NFS
nfsctcnprd.ctc.caixa
SIZE_VOLUME
50Gi
VAULT_LOCATION
********
_ENV.APPLICATIONINSIGHTS_CONNECTION_STRING
"InstrumentationKey=af499966-a437-4fed-9f90-b415f82a8004;IngestionEndpoint=https://brazilsouth-1.in.applicationinsights.azure.com/;LiveEndpoint=https://brazilsouth.livediagnostics.monitor.azure.com/"
_ENV.APPLICATIONINSIGHTS_INSTRUMENTATION_LOGGING_LEVEL
INFO
_ENV.APPLICATIONINSIGHTS_ROLE_NAME
SIDCX-backend-des
_ENV.APPLICATIONINSIGHTS_SAMPLING_PERCENTAGE
100
_ENV.APPLICATIONINSIGHTS_SELF_DIAGNOSTICS_LEVEL
INFO
_ENV.CICSWEB_ROOT_ENDPOINT_HTTP
http://cicsweb.des.caixa:2584
_ENV.CICSWEB_ROOT_ENDPOINT_HTTPS
https://cicsweb.des.caixa:32587
_ENV.ENVIRIOMENT
DES
_ENV.HTTPS_PROXY
http://proxydes.caixa:80
_ENV.JAVA_OPTIONS_APPEND
"-Djavax.net.ssl.trustStore=/deployments/caixa-truststore-acteste-nprd.jks -javaagent:/deployments/lib/main/com.microsoft.azure.applicationinsights-agent-3.5.2.jar"
_ENV.MP_JWT_VERIFY_ISSUER
https://login.des.caixa/auth/realms/intranet
_ENV.MP_JWT_VERIFY_SECRET
informar
_ENV.MP_JWT_VERIFY_SSOINTRA_PUBLICKEY
MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAzcYY/UbvrEldbQRd4TgLeP9bS8YnaL67MZUsfozWRyocBF3S0L7UEbkPaPoCoBnhoRv8VJHp0grqe3mqEmkMuDlt20Vx6q04ADDyS0c8xaU+Ot+g1Pgwjze944ATUjZogEMko6jvqqUGTt/Nt64yCCIaMaTB119vOBExQim7vPHNe/o7hLxh6VBYINxFA/esxjz8j28/uJWIiK0Gvt07Yx7ycn2DJlQHjnH2GzCSUL87AAYmjyYxW2JZaPLLvRlpcHIWrlr9GNtLiq0++xfJ0jFYxQWs1jxhlfXdqr8NE5vfA/RRRjRFnWzFOhIsOnIHPO9eEwwYzCZSoW2zXkFDYwIDAQAB
_ENV.NO_PROXY
".caixa,.caixa.gov.br,10.0.0.0/8"
_ENV.QUARKUS_DATASOURCE_DIALECT
org.hibernate.dialect.OracleDialect
_ENV.QUARKUS_DATASOURCE_DRIVER
oracle.jdbc.driver.OracleDriver
_ENV.QUARKUS_DATASOURCE_JDBC_URL
jdbc:oracle:thin:@cnpexdadvm01-scan8.extra.caixa.gov.br:1521/ORAD01BC
_ENV.QUARKUS_DATASOURCE_KIND
oracle
_ENV.QUARKUS_DATASOURCE_USERNAME
SDCXDS01
_ENV.QUARKUS_HTTP_CORS_ORIGINS
http://localhost,https://login.des.caixa,https://sidcx.des.caixa,https://sidcx-frontend-des.apps.nprd.caixa,https://sidcx-transferegov-microfront-des.apps.nprd.caixa,https://sidcx-host-des.apps.nprd.caixa
_ENV.QUARKUS_OIDC.AUTH.SERVER.URL
https://login.des.caixa/auth/realms/intranet
_ENV.SIDCX_MENU_MANUAL_CIF_BASE_URL
https://caixa.sharepoint.com/:b:/s/DOC_SIDCX/IQBDBCUq7imGT6OJqGEgRrqkAd_r2XYtNptzlBaItbtsZh4?e=AhyvCx
_ENV.SPA_TGOV_URL
https://sidcx-transferegov-microfront-des.apps.nprd.caixa/
_ENV.USER_BASIC_AUTH
SDCXCWD1
_SECRET.PASS_BASIC_AUTH
'${SDCXCWD1_CICSWEB}'
_SECRET.QUARKUS_DATASOURCE_PASSWORD
'${SDCXDS01_ORACLE}'
_SECRET.SMALLRYE.CONFIG.SOURCE.FILE.LOCATIONS
#{VAULT_LOCATION}#
SIDCX-BT-VAULT-DES (3)
WO0000080095522
Scopes: EC DES
BT_CLIENT_ID
e0bae844-ecc8-42c4-86bf-cabedc11c0c9
BT_CLIENT_SECRET
********
BT_SECRETS_LIST
SIDCX_DES/CLISERDCX_SSO_INTRA,SIDCX_DES/SDCXCWD1_CICSWEB,SIDCX_DES/SDCXDS01_ORACLE,SIDCX_DES/SIDCX_BT_APIKEY,SIDCX_DES/TGOV_BT_APIKEY,SIDCX_DES/TGOV_TOKEN
SIDCX-backend-tqs (38)
Scopes: EC TQS
PATH_DESTINO
/SIDCX
PATH_NFS
/ifs/CADSVISISD4/SERVIDORES/CETAD
SERVER_NFS
nfsctcnprd.ctc.caixa
SIZE_VOLUME
50Gi
VAULT_LOCATION
********
_ENV.APPLICATIONINSIGHTS_CONNECTION_STRING
"InstrumentationKey=af499966-a437-4fed-9f90-b415f82a8004;IngestionEndpoint=https://brazilsouth-1.in.applicationinsights.azure.com/;LiveEndpoint=https://brazilsouth.livediagnostics.monitor.azure.com/"
_ENV.APPLICATIONINSIGHTS_INSTRUMENTATION_LOGGING_LEVEL
INFO
_ENV.APPLICATIONINSIGHTS_ROLE_NAME
SIDCX-backend-tqs
_ENV.APPLICATIONINSIGHTS_SAMPLING_PERCENTAGE
100
_ENV.APPLICATIONINSIGHTS_SELF_DIAGNOSTICS_LEVEL
INFO
_ENV.CICSWEB_ROOT_ENDPOINT_HTTP
http://cicsweb.tqs.caixa:2584
_ENV.CICSWEB_ROOT_ENDPOINT_HTTPS
https://cicsweb.tqs.caixa:2587
_ENV.ENVIRIOMENT
TQS
_ENV.HTTPS_PROXY
http://proxytqs.caixa:80
_ENV.JAVA_OPTIONS_APPEND
"-Djavax.net.ssl.trustStore=/deployments/caixa-truststore-acteste-nprd.jks -javaagent:/deployments/lib/main/com.microsoft.azure.applicationinsights-agent-3.5.2.jar"
_ENV.MP_JWT_VERIFY_ISSUER
https://login.tqs.caixa/auth/realms/intranet
_ENV.MP_JWT_VERIFY_SECRET
informar
_ENV.MP_JWT_VERIFY_SSOINTRA_PUBLICKEY
MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAzcYY/UbvrEldbQRd4TgLeP9bS8YnaL67MZUsfozWRyocBF3S0L7UEbkPaPoCoBnhoRv8VJHp0grqe3mqEmkMuDlt20Vx6q04ADDyS0c8xaU+Ot+g1Pgwjze944ATUjZogEMko6jvqqUGTt/Nt64yCCIaMaTB119vOBExQim7vPHNe/o7hLxh6VBYINxFA/esxjz8j28/uJWIiK0Gvt07Yx7ycn2DJlQHjnH2GzCSUL87AAYmjyYxW2JZaPLLvRlpcHIWrlr9GNtLiq0++xfJ0jFYxQWs1jxhlfXdqr8NE5vfA/RRRjRFnWzFOhIsOnIHPO9eEwwYzCZSoW2zXkFDYwIDAQAB
_ENV.NO_PROXY
".caixa,.caixa.gov.br,10.0.0.0/8"
_ENV.QUARKUS_DATASOURCE_DIALECT
org.hibernate.dialect.OracleDialect
_ENV.QUARKUS_DATASOURCE_DRIVER
oracle.jdbc.driver.OracleDriver
_ENV.QUARKUS_DATASOURCE_JDBC_URL
jdbc:oracle:thin:@cnpexdadvm01-scan8.extra.caixa.gov.br:1521/ORAD01BC
_ENV.QUARKUS_DATASOURCE_KIND
oracle
_ENV.QUARKUS_DATASOURCE_PASSWORD
********
_ENV.QUARKUS_DATASOURCE_USERNAME
SDCXTS01
_ENV.QUARKUS_HTTP_CORS_ORIGINS
https://login.tqs.caixa,https://sidcx-frontend-tqs.apps.nprd.caixa,https://sidcx-backend-quarkus-tqs.apps.nprd.caixa,https://sidcx-transferegov-microfront-tqs.apps.nprd.caixa,https://sidcx-host-tqs.apps.nprd.caixa
_ENV.QUARKUS_LOG_CATEGORY__IO_QUARKUS_ARC__LEVEL
DEBUG
_ENV.QUARKUS_OIDC.AUTH.SERVER.URL
https://login.tqs.caixa/auth/realms/intranet
_ENV.SIDCX_MENU_MANUAL_CIF_BASE_URL
https://caixa.sharepoint.com/:b:/s/DOC_SIDCX/IQBDBCUq7imGT6OJqGEgRrqkAd_r2XYtNptzlBaItbtsZh4?e=AhyvCx
_ENV.SIDCX_NFS_PATH
/SIDCX/SIDCX/D52_REMANEJ
_ENV.SIDCX_PENDENTE_NFS_PATH
/SIDCX/SIDCX/D52_REMANEJ/PENDENTE
_ENV.SIDCX_PROCESSADO_NFS_PATH
/SIDCX/SIDCX/D52_REMANEJ/PROCESSADO
_ENV.SIDCX_REJEITADO_NFS_PATH
/SIDCX/SIDCX/D52_REMANEJ/REJEITADO
_ENV.SPA_TGOV_URL
https://sidcx-transferegov-microfront-tqs.apps.nprd.caixa
_ENV.USER_BASIC_AUTH
SDCXCWQ1
_SECRET.PASS_BASIC_AUTH
'${SDCXCWQ1_CICSWEB}'
_SECRET.QUARKUS_DATASOURCE_PASSWORD
'${SDCXDS01_ORACLE}'
_SECRET.SMALLRYE.CONFIG.SOURCE.FILE.LOCATIONS
#{VAULT_LOCATION}#
OKD-4-APL (12)

Scopes: EC PRD
CI_NAME
7366CLU-OKD-APL
CLIENT_ID
cli-web-ceh-sdceh
KIND_DEPLOY
deploymentconfig
OKD_4_API_APL
https://api.apl4.caixa:6443
OKD_4_TOKEN_APL
********
OKD_4_URL_SUFFIX_APL
apps.apl4.caixa
OKD_4_USER_SERVICE_APL
ads-sa
OKD_URL_SUFFIX_APL
apps.apl4.caixa
OKD_USER_SERVICE
ads-sa
TIMEOUT_DEPLOY
900
TOKEN_CRQ
********
URL_CRQ
https://infradevops-novoportal-backend-prd.apps.produtos4.caixa/api.php?acao=devopsCaixacriarMudancaPadrao
SIDCX-backend-prd (26)
Scopes: EC PRD
SIDCX-BT-VAULT-PRD (3)
Grupo de variáveis do SIDCX-BT-VAULT-PRD
Scopes: EC PRD
|Manage variable groups
Row 2

Row 3

No pipelines match your search

Select a release pipeline to view its releases

14 pipelines found

Select a release pipeline to view its releases

3 pipelines found

Select a release pipeline to view its releases

3 pipelines found

Row 3

Row 4

Row 2

Showing filters 1 through 2

Row 2

Row 2

Row 7

Row 7

Row 4

EC DES

Showing filters 1 through 2

<img width="1822" height="653" alt="image" src="https://github.com/user-attachments/assets/2869541e-a983-44f7-a5ed-c3c398205f48" />

