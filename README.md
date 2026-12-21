<img width="1656" height="503" alt="image" src="https://github.com/user-attachments/assets/0cb903d4-8612-448d-aad9-a3c64ecce78f" />



Skip to main content
projetos
/
Caixa
/
Pipelines
/
Releases
/
SIIFX-batch
Search








All pipelines

SIIFX

SIIFX-batch
Predefined variables
Usuario-Azure-DevOps (12)
Scopes: Release
OKD-PRODUTOS (8)
Credenciais para o Cluster OKD4 de PRODUTOS
Scopes: Release
SonarQube Variables (1)
Variáveis com dados do SonarQube
Scopes: Release
MONITORACAO_LOGS (4)
REQ000143540550 - Conforme autorizado na req por FLAVIO ALMEIDA GAGLIARDI, removido as variáveis JAVA_OPTS_MONITORING e URL_APM_SERVER, por entrar em conflitos com releases que utilizam o Application Insights
Scopes: Release
TERRAFORM-ESTEIRA-COMMON (8)
WO0000079295714 - add variável INFRAFACIL
Scopes: Release
ANSIBLE_JBOSS_VM_VERSION_3 (11)
WO0000072264656 - Config Portal Infrafácil NO_PROXY cadsvgerap027-1.intra.caixa.gov.br, 10.122.144.168
Scopes: Release
Compartilhamentos (4)
Scopes: Release
ID_ALOCAIP
C&t@d02
PW_ALOCAIP
********
PW_ISILON
********
USR_ISILON
s736651@corp.caixa.gov.br
TERRAFORM-ESTEIRA-NPRD (15)
Variáveis do terraform para automação de ambientes
Scopes: EC DES,EC TQS,EC TGE,EC TGS,EC HMP
sample-java-des (13)
WO0000081293906 - SISME
Scopes: EC DES,EC TQS,EC TGE,EC TGS
JVM_HEAP_MAX
4096m
JVM_HEAP_MIN
4096m
JVM_METASPACE_MAX
512m
JVM_METASPACE_MIN
512M
PASSWORD_TRUSTSTORE
changeit
PATH_DESTINO
/sample
PATH_NFS
/ifs/CADSVISISD4/SERVIDORES/CESTI/SAMPLE_DES
SERVER_NFS
nfsctcnprd.ctc.caixa
SIZE_VOLUME
50Gi
SSO_URL_INTERNET
https://login.des.caixa.gov.br
SSO_URL_INTRANET
https://login.des.caixa
TESTE_TRUST
caixa-truststore-acteste-nprd.jks
VERSAO
$(Build.BuildNumber)
SIIFX-batch-des (40)
Scopes: EC DES
DB_ALIAS
alias_sifxds01
DB_IDLE
3
DB_PASS
********
DB_POOL_MAX
32
DB_POOL_MIN
8
DB_URL
jdbc:oracle:thin:@(DESCRIPTION=(ADDRESS_LIST=(ADDRESS=(PROTOCOL=TCP)(HOST=cnpexdadvm01-scan8.extra.caixa.gov.br)(PORT=1521)))(CONNECT_DATA=(SERVICE_NAME=orad01bc)))
DB_USER
SIFXDS01
DEEP_LINK_SIGMS
/SIIBC/internamobile#!/rendaFixa_consulta_aplica_resgata.processa
JAVA_OPTIONS_APPEND
-Djavax.net.ssl.trustStore=/opt/batch/securefiles/caixa-truststore-acteste-nprd.jks -Djavax.net.ssl.trustStorePassword=changeit
JVM_HEAP_MAX
2048m
JVM_HEAP_MIN
1024m
JVM_METASPACE_MAX
512m
JVM_METASPACE_MIN
256m
KEYSTORE
/opt/jboss/standalone/configuration/dskeystore_des_siifx.jceks
LOG_LEVEL
ERROR
NFS_ENDPOINT_ISILON
nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH
NFS_ENDPOINT_ISILON_2
nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIRJ/NPRD/B2B/SIIFX
NFS_ENDPOINT_ISILON_3
nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTISP/SIISF
NFS_ENDPOINT_ISILON_4
nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CETAD/SIGMS_ESTEIRA
NFS_MOUNT_POINT_ISILON
/SIIFX
NFS_MOUNT_POINT_ISILON_2
/SIIFX_B2B
NFS_MOUNT_POINT_ISILON_3
/SIIFX_SIISF
NFS_MOUNT_POINT_ISILON_4
/SIIFX_SIGMS
NSGD_DESFAZ_CREDITO
https://api.des.caixa:8443/conta-deposito/lancamentos-financeiros/v1/desfazimento/credito
NSGD_DESFAZ_DEBITO
https://api.des.caixa:8443/conta-deposito/lancamentos-financeiros/v1/desfazimento/debito
NSGD_KEY
********
ORA_DRIVE
oracle.jdbc.driver.OracleDriver
PARALLEL
8
SERVER_LOG_LEVEL
INFO
SICLI_LISTA_SEGMENTO
https://api.des.caixa:8443/cadastro/dominios/v1/segmentos
SIIFX_DATAGRID_HOST
caddeapllx2221.agil.nprd.caixa.gov.br
SIIFX_DATAGRID_PASS
********
SIIFX_DATAGRID_PORT
11222
SIIFX_DATAGRID_USER
sifxds04
SIZE_GERA_RENDIMENTOS
1000
TASK_CORE_POOL_SIZE
16
TASK_MAX_POOL_SIZE
32
TASK_QUEUE_CAPACITY
32
TOKEN_HOST
https://login.des.caixa/auth/realms/intranet/protocol/openid-connect/token
TOKEN_KEY
********
SIIFX-batch-tqs (40)
Scopes: EC TQS
SIIFX-batch-tge (38)
Scopes: EC TGE
SIIFX-batch-tgs (40)
Scopes: EC TGS
sample-java-hmp (13)
WO0000081430821
Scopes: EC HMP
SIIFX-batch-hmp (14)
Scopes: EC HMP
TERRAFORM-ESTEIRA-PRD-DTC-PCN (13)
Variáveis do terraform para automação de ambientes
Scopes: EC PRD DTC
sample-java-prd (10)
Scopes: EC PRD CTC
SIIFX-batch-prd (51)
Scopes: EC PRD CTC
TERRAFORM-ESTEIRA-PRD-CTC-NPCN (17)
Variáveis do terraform para automação de ambientes TERRAFORM_VSPHERE_POOL - RP_ESTEIRAS_AGEIS_NPCN_CTC_V7 13/03/2025
Scopes: EC PRD CTC
|Manage variable groups
1 pipelines found

Showing filters 1 through 2

Showing filters 1 through 2

Showing filters 1 through 2

Expanded

Collapsed

No pipelines match your search

Select a release pipeline to view its releases

4 pipelines found

Row 2

Row 2

Row 9

Row 2

Row 3

Showing 26 deployments

Row 2

Row 8

Row 2

Showing filters 1 through 2

Showing filters 1 through 2

