
sitch-jsf-backend-des-133-9mhcr
-sh-4.2$ oc rsh -n sitch-des $POD sh -c 'df -h /sitch /sistemas/SITCH; touch /sitch/teste_esteira && echo ESCRITA OK && rm -f /sitch/teste_esteira'
Filesystem                                                      Size  Used Avail Use% Mounted on
nprdnfs01.ad.caixa:/fs_sitch                                     50G     0   50G   0% /sitch
nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTISP/SIACB  1.0G     0  1.0G   0% /sistemas/SITCH
ESCRITA OK
-sh-4.2$ oc get pods -n sitch-des
NAME                               READY     STATUS        RESTARTS      AGE
sitch-jsf-backend-des-131-989nk    1/1       Terminating   1 (40d ago)   40d
sitch-jsf-backend-des-133-9mhcr    1/1       Running       0             95s
sitch-jsf-backend-des-133-deploy   0/1       Completed     0             98s
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$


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
SITCH-JSF-backend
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
SITCH

SITCH-JSF-backend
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
MUDANCA_GSC (3)
WO0000079495945
Scopes: Release
OKD-REGISTRY-CENTRALIZADO (7)
Credenciais para o Registry Centralizado - Produtos 4 (OKD)
Scopes: Release
OKD-4-NPRD (12)
Credenciais para o Cluster OKD4 de NPRD (DES/TQS/HMP)
Scopes: EC DES,EC TQS,EC HMP
SITCH-JSF-backend-des (52)
posdes151

Scopes: EC DES
AMBIENTE
des
CLIENT_ID
cli-ser-tch
CLIENT_SECRET
********
CONFIDENTIAL_PORT
443
CONNECTION_URL
jdbc:postgresql://10.116.92.41:5101/tchdb001
DB_URL_SIICO
jdbc:postgresql://10.116.93.93:5432/posdes151?autoReconnect=true
DB_USER
stchdb01
DB_USER_SIICO
postgres
DESATIVA_MENUS
true
DIR_ENTRADA
/ENTRADA
DIR_REJEITADOS
/ENTRADA/rejeitados
DIR_TRANSMITE
/TRANSMITE/
ENVIRONMENT
DES
FTP_PASS
sitch
FTP_PORT
21
FTP_SERVER
10.116.18.114
FTP_USER
sitch
JKS_FILE
caixa-truststore-acteste-nprd.jks
JNDI-NAME
java:jboss/datasources/sitch-ds
JNDI-NAME_SIICO
jndi-name="java:jboss/datasources/siico-tch-ds
JVM_HEAP_MAX
2048m
JVM_HEAP_MIN
1024m
JVM_METASPACE_MAX
512m
JVM_METASPACE_MIN
256m
JVM_PROXY_HOST
proxydes.caixa
JVM_PROXY_PORT
80
KEYCLOAKAPI_CLIENT_ID
cli-web-tch
KEYCLOAKAPI_SECRET
c3e7bd80-faa6-4d01-9662-3f8caf2db00e
LOG_LEVEL_APP
DEBUG
LOG_LEVEL_ROOT
DEBUG
PACKAGE_NAME
sitch-jsf-backend.war
PASS_DB
********
PASS_DB_SIICO
postgres
PATH_ARQUIVOS
/sistemas/arquivos/sitch/DES/
PATH_DESTINO
/sistemas/SITCH/
PATH_MANUAL_USUARIO
/sistemas/arquivos/sitch
PATH_NFS
/ifs/CADSVISISD4/SERVIDORES/CEPTISP/SIACB
POOL-NAME
sitch-ds
POOL-NAME-SIICO
siico-tch-ds
REPOSITORIO
sitch-jsf-backend
SERVER_NFS
nfsctcnprd.ctc.caixa
SICLI_BASE_URL
http://apicadastro.des.caixa/cadastro/ws/consultas/meioComunicacaoService
SICLI_BASE_URL_DADOS_BASICOS
http://apicadastro.des.caixa/cadastro/ws/consultas/dadosBasicos
SICLI_CLIENT_ID
cli-ser-top_con
SICLI_SECRET
SECRET_SICLI = 9d952852-f728-4149-ad98-83b38c629840
SITCH_URL
https://sitch-jsf-backend-des.apps.nprd.caixa/sitch
SIZE_VOLUME
5Gi
SSO_AUTH
https://login.des.caixa/auth
SSO_CLIENT_ID
cli-web-tch
SSO_CLIENT_SECRET
c3e7bd80-faa6-4d01-9662-3f8caf2db00e
STR_CRON_GERACAO_ARQUIVO
0 0 21 * * *
URL_FAQ
http://compensacao.caixa/Ajuda/material-de-apoio/
SITCH-JSF-backend-tqs (52)
Scopes: EC TQS
OKD-4-APL (12)
Scopes: EC PRD
|Manage variable groups
Row 2

3 pipelines found

Select a release pipeline to view its releases

2 pipelines found

Select a release pipeline to view its releases

1 pipelines found

Select a release pipeline to view its releases

1 pipelines found

Select a release pipeline to view its releases

1 pipelines found

Row 2

Showing filters 1 through 2



mais ano teria que con figura aqui nas variaves esse nnovo nfs ??
