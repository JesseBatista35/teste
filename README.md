Skip to main content
Azure DevOps
projetos
/
Caixa
/
Pipelines
/
Releases
/
SIGAQ-api-gestao-documental
Search


Caixa

Overview

Boards

Repos

Pipelines
Pipelines
Environments
Releases
Library
Task groups
Deployment groups
Portal Infra

Test Plans

Artifacts
Project settings
All pipelines

SIGAQ

SIGAQ-api-gestao-documental
Predefined variables
SonarQube Variables (1)
Variáveis com dados do SonarQube
Scopes: Release
Usuario-Azure-DevOps (12)
Scopes: Release
EGRESS_IP_OKD (88)
WO0000072264656 - Config Portal Infrafácil NO_PROXY
Scopes: Release
MONITORACAO_LOGS (4)
REQ000143540550 - Conforme autorizado na req por FLAVIO ALMEIDA GAGLIARDI, removido as variáveis JAVA_OPTS_MONITORING e URL_APM_SERVER, por entrar em conflitos com releases que utilizam o Application Insights
Scopes: Release
OKD-REGISTRY-CENTRALIZADO (6)
Credenciais para o Registry Centralizado - Produtos 4 (OKD)
Scopes: Release
SIGAQ-API-GESTAO-DOCUMENTAL-DES (99)
Grupo de variáveis de SIGAQ-API-GESTAO-DOCUMENTAL-DES

Scopes: EC DES
DATAGRID_PASSWORD
********
INIT
Criado via api
JDBC_USER_SECRET
********
KEYSIPER_KID
********
NORMAS_APIKEY
********
SIICO_APIKEY
********
SSO_CLIENT_SECRET_GDD2
********
TKN_KEYCAIXATEM_KID
********
TKN_KEYCAIXATEM_N
********
TKN_KEYSERVICO_KID
********
TKN_KEYSERVICO_N
********
TKN_KEYSIPER_N
********
TKN_KYSIPER_KID
********
_ENV.ALLOWED_HOSTS
*
_ENV.CODIGO_CONSELHO_ADMINISTRATIVO
5803
_ENV.CORS_0
http://localhost
_ENV.CORS_1
http://localhost:4200
_ENV.CORS_2
https://sigaq-front-end-des.apps.nprd.caixa/
_ENV.DATAGRID_ALLOW_UNTRUSTED_CERTIFICATES
true
_ENV.DATAGRID_CACHE_NAME
UNIDADES_DOCUMENTAIS
_ENV.DATAGRID_DEFAULT_EXPIRATION_MINUTES
1800
_ENV.DATAGRID_ENABLED
true
_ENV.DATAGRID_FERIADOS_CACHE_NAME
FERIADOS
_ENV.DATAGRID_HOST
rhdg-external-sigaq-datagrid-des.apps.nprd.caixa
_ENV.DATAGRID_NORMAS_CACHE_NAME
NORMAS_VIGENTES
_ENV.DATAGRID_PORT
443
_ENV.DATAGRID_SSL
true
_ENV.DATAGRID_USERNAME
developer
_ENV.HORA_EXECUCAO_DIARIA
00:00:00
_ENV.HTTPS_PROXY
http://proxydes.caixa:80
_ENV.HTTP_PROXY
http://proxydes.caixa:80
_ENV.JDBC_CONNECTION_PORT
22100
_ENV.JDBC_CONNECTION_URL
AGSQLDES100.extra.caixa.gov.br
_ENV.JDBC_DATABASE_NAME
GAQDB001
_ENV.JDBC_INTEGRATED_SECURITY
false
_ENV.JDBC_USER_NAME
SIGAQDB01
_ENV.NORMAS_JOB_DELAY_ENTRE_ERROS
00:00:30
_ENV.NORMAS_JOB_DELAY_FALHA_CACHE
00:05:00
_ENV.NORMAS_JOB_DELAY_FALHA_REQUISICAO
00:00:05
_ENV.NORMAS_JOB_EXPIRATION_CACHE_IN_MINUTES
10080
_ENV.NORMAS_JOB_HORARIO_EXECUCAO_DIARIA
00:00:00
_ENV.NORMAS_JOB_HORARIO_MAXIMO_ULTIMA_TENTATIVA
06:00:00
_ENV.NORMAS_JOB_MAX_TENTATIVAS_POR_PAGINA
3
_ENV.NORMAS_URL
https://api.des.caixa:8443/normas/api
_ENV.NO_PROXY
.caixa,.nprd.caixa,.des.caixa,.caixa.gov.br,.svc,.cluster.local,localhost,127.0.0.1
_ENV.SIECM_ENABLED
false
_ENV.SIECM_IBM_RECORDS
https://siecm-middleware-des.apps.nprd.caixa/file-plans
_ENV.SIECM_LOCAL_GRAVACAO
PADRAO
_ENV.SIECM_MAX_SIZE_BYTES
20971520
_ENV.SIECM_OS
OS_SIECMTESTE
_ENV.SIECM_URL
https://siecm-middleware-des.apps.nprd.caixa/
_ENV.SIECM__URL_METADADOS_DES
https://siecm-middleware-des.apps.nprd.caixa/v3/modelos/metadados
_ENV.SIECM__UrlArquivosPedidos
https://siecm-middleware-des.apps.nprd.caixa/pedidos/arquivos
_ENV.SIECM__UrlRecuperarDocumentosMultiplos
https://siecm-middleware-des.apps.nprd.caixa/documentos-multiplos/recuperar
_ENV.SIGDA_URL
https://sigda-api-quarkus-des.apps.nprd.caixa/imagens/v1/dossies/
_ENV.SIGDA__URL
https://sigda-api-quarkus-des.apps.nprd.caixa/imagens/v1/dossies/
_ENV.SIICO_PUB_URL
https://api.des.caixa:8443/informacoes-corporativas-publicas
_ENV.SIICO_URL
https://api.des.caixa:8443/informacoes-corporativas-privadas
_ENV.SSL_CERT_DIR
/opt/app-root/truststore:/opt/app-root/app/Certificados:/etc/pki/tls/certs
_ENV.SSO_CLIENTID
cli-ser-gdd2
_ENV.SSO_GRANT_TYPE
client_credentials
_ENV.SSO_TOKENURI
https://login.des.caixa/auth/realms/intranet/protocol/openid-connect/token
_ENV.SWAGGER_CONTACT_EMAIL
gelos08@caixa.gov.br
_ENV.SWAGGER_CONTACT_NAME
GELOS08
_ENV.SWAGGER_CONTACT_URL
https://devops.caixa/projetos/Caixa/_git/SIGAQ-api-gestao-documental
_ENV.SWAGGER_DESCRIPTION
"API de projeto da CD011- Gestão Documental"
_ENV.SWAGGER_ENABLED
true
_ENV.SWAGGER_TITLE
"API SIGAQ - DES"
_ENV.SWAGGER_VERSION
"v1"
_ENV.TIMEOUT_DOCUMENTOS
3000
_ENV.TIMEOUT_DOCUMENTOS_SIGDA
30000
_ENV.TKN_ALG
RS256
_ENV.TKN_AUDS_0
cli-mob-nbc
_ENV.TKN_AUDS_1
cli-mob-nbm
_ENV.TKN_AUDS_2
cli-ser-gdd2
_ENV.TKN_AUDS_3
cli-web-gaq
_ENV.TKN_AZP_0
cli-mob-nbc
_ENV.TKN_AZP_1
cli-mob-nbm
_ENV.TKN_AZP_2
cli-ser-gdd2
_ENV.TKN_AZP_3
cli-web-gaq
_ENV.TKN_E
AQAB
_ENV.TKN_ISSUERS_0
https://loginxdes.caixa.gov.br/auth/realms/r_inter_siper
_ENV.TKN_ISSUERS_1
https://logindes.caixa.gov.br/auth/realms/internet
_ENV.TKN_ISSUERS_2
https://login.des.caixa/auth/realms/intranet
_ENV.TKN_KTY
RSA
_ENV.TKN_USE
SIG
_ENV.TimeoutConfig__TimeoutDocumentoMilissegundos
30000
_SECRET.DATAGRID_PASSWORD
#{DATAGRID_PASSWORD}#
_SECRET.JDBC_USER_SECRET
#{JDBC_USER_SECRET}#
_SECRET.NORMAS_APIKEY
#{NORMAS_APIKEY}#
_SECRET.SIICO_APIKEY
#{SIICO_APIKEY}#
_SECRET.SIICO_PUB_APIKEY
#{SIICO_APIKEY}#
_SECRET.SSO__SECRET_GDD2
#{SSO_CLIENT_SECRET_GDD2}#
_SECRET.TKN_KEYCAIXATEM_KID
#{TKN_KEYCAIXATEM_KID}#
_SECRET.TKN_KEYCAIXATEM_N
#{TKN_KEYCAIXATEM_N}#
_SECRET.TKN_KEYSERVICO_KID
#{TKN_KEYSERVICO_KID}#
_SECRET.TKN_KEYSERVICO_N
#{TKN_KEYSERVICO_N}#
_SECRET.TKN_KEYSIPER_KID
#{KEYSIPER_KID}#
_SECRET.TKN_KEYSIPER_N
#{TKN_KEYSIPER_N}#
ADAPTER_VARIABLES (9)
Variáveis disponíveis para todas os projetos do tipo ADAPTER.

Scopes: EC DES,EC TQS,EC HMP
OKD-4-NPRD (11)
Credenciais para o Cluster OKD4 de NPRD (DES/TQS/HMP)
Scopes: EC DES,EC TQS,EC HMP
SIGAQ-API-GESTAO-DOCUMENTAL-TQS (90)
Grupo de variáveis de SIGAQ-API-GESTAO-DOCUMENTAL-TQS
Scopes: EC TQS
SIGAQ-API-GESTAO-DOCUMENTAL-HMP (1)
Grupo de variáveis de SIGAQ-API-GESTAO-DOCUMENTAL-HMP
Scopes: EC HMP
OKD-APL (7)
Credenciais para o Cluster OKD de Produção (PRD).
Scopes: EC PRD
SIGAQ-API-GESTAO-DOCUMENTAL-PRD (1)
Grupo de variáveis de SIGAQ-API-GESTAO-DOCUMENTAL-PRD
Scopes: EC PRD
|Manage variable groups
Row 4

Showing 26 deployments

Row 2

Showing 26 deployments

Showing 26 deployments

Showing 26 deployments

Showing 26 deployments

Showing filters 1 through 2






estou rodoando umnovo deploy pela esterias
