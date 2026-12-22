
    #1) Respeite a privacidade dos outros.
    #2) Pense antes de digitar.
    #3) Com grandes poderes vêm grandes responsabilidades.

[sudo] senha para p585600:
[root@caddeapllx2896 p585600]#
[root@caddeapllx2896 p585600]#
[root@caddeapllx2896 p585600]# hostname -f
caddeapllx2896.agil.nprd.caixa.gov.br
[root@caddeapllx2896 p585600]# ip -br a
lo               UNKNOWN        127.0.0.1/8 ::1/128
ens192           UP             10.116.202.82/19 fe80::250:56ff:fe82:3ff5/64
ens224           UP             10.188.8.233/16 fe80::250:56ff:fe82:b8b6/64
[root@caddeapllx2896 p585600]# ip route get $(getent hosts hypernprd12.ad.caixa | awk '{print $1; exit}')
timeout 5 bash -c '</dev/tcp/hypernprd12.ad.caixa/2049' && echo OK || echo FALHOU
showmount -e hypernprd12.ad.caixa | grep sigov
10.188.0.11 dev ens224 src 10.188.8.233 uid 0
    cache
OK
/fs_sigov                          10.188.8.245,10.188.8.233
[root@caddeapllx2896 p585600]#
[root@caddeapllx2896 p585600]#
[root@caddeapllx2896 p585600]# ls -la /sigov; grep sigov /etc/fstab
ls: não foi possível acessar '/sigov': Arquivo ou diretório inexistente
[root@caddeapllx2896 p585600]#
[root@caddeapllx2896 p585600]#
[root@caddeapllx2896 p585600]# mkdir -p /sigov
cp -p /etc/fstab /etc/fstab.bkp_$(date +%F)
echo 'hypernprd12.ad.caixa:/fs_sigov /sigov nfs defaults,_netdev 0 0' >> /etc/fstab
mount /sigov
mount: (hint) your fstab has been modified, but systemd still uses
       the old version; use 'systemctl daemon-reload' to reload.
[root@caddeapllx2896 p585600]#
[root@caddeapllx2896 p585600]#
[root@caddeapllx2896 p585600]# chown jboss:jboss /sigov && chmod 770 /sigov
df -hT /sigov
sudo -u jboss sh -c 'touch /sigov/teste && ls -l /sigov/teste && rm /sigov/teste'
Sist. Arq.                     Tipo  Tam. Usado Disp. Uso% Montado em
hypernprd12.ad.caixa:/fs_sigov nfs4   50G     0   50G   0% /sigov
-rw-r--r-- 1 jboss jboss 0 dez 22 16:52 /sigov/teste
[root@caddeapllx2896 p585600]#
[root@caddeapllx2896 p585600]#
[root@caddeapllx2896 p585600]#
[root@caddeapllx2896 p585600]#




Skip to main content
Azure DevOps
projetos
/
Caixa
/
Pipelines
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
SIGOV

SIGOV-batch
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
TERRAFORM-ESTEIRA-COMMON (11)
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
Scopes: EC DES,EC TQS,EC HMP
TERRAFORM_CLUSTER
CTC_NPRDXF2488HV7_NPRD
TERRAFORM_DATACENTER
NPRD
TERRAFORM_DATASTORE
CTCHWNPRDC011_0259
TERRAFORM_ESX_NETWORK
tn-NPRD+NPRD_AUTO_DES_BSB-ap+VL3676-ep+10.116.192.0
TERRAFORM_ESX_NETWORK_BCK
tn-NPRD|NPRD_BKP-ap|VL3697-ep
TERRAFORM_ESX_NETWORK_BCK_1
tn-BACKUP|BACKUP-NPRD-ap|BACKUP-NPRD-ep
TERRAFORM_ESX_VCENTER_SERVER
10.122.144.195
TERRAFORM_NET_ADAPTER_TYPE
vmxnet3
TERRAFORM_VM_DNS
["10.116.193.77", "10.116.193.78"]
TERRAFORM_VM_DOMAIN
agil.nprd.caixa.gov.br
TERRAFORM_VM_IPNETMASK
19
TERRAFORM_VM_IPNETMASK_BCK
19
TERRAFORM_VM_IPNETMASK_BCK_1
16
TERRAFORM_VSPHERE_FOLDER
/vm
TERRAFORM_VSPHERE_POOL
/Resources/RP_TERRAFORM_NPRD
sample-java-des (13)
WO0000081293906 - SISME
Scopes: EC DES,EC TQS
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
SIGOV-BATCH-DES (2)
Grupo de variáveis de SIGOV-BATCH-DES
Scopes: EC DES
NFS_ENDPOINT_VM
hypernprd12.ad.caixa/fs_sigov
NFS_MOUNT_POINT_VM
/sigov
SIGOV-BATCH-TQS (1)
Grupo de variáveis de SIGOV-BATCH-TQS
Scopes: EC TQS
INIT
Criado via api
sample-java-hmp (13)
WO0000081430821
Scopes: EC HMP
SIGOV-BATCH-HMP (1)
Grupo de variáveis de SIGOV-BATCH-HMP
Scopes: EC HMP
TERRAFORM-ESTEIRA-PRD-CTC-NPCN (15)
Variáveis do terraform para automação de ambientes TERRAFORM_VSPHERE_POOL - RP_ESTEIRAS_AGEIS_NPCN_CTC_V7 13/03/2025
Scopes: EC PRD CTC
sample-java-prd (10)
Scopes: EC PRD CTC,EC PRD DTC
SIGOV-BATCH-PRD (1)
Grupo de variáveis de SIGOV-BATCH-PRD
Scopes: EC PRD CTC,EC PRD DTC
TERRAFORM-ESTEIRA-PRD-DTC-PCN (13)
Variáveis do terraform para automação de ambientes
Scopes: EC PRD DTC
|Manage variable groups
Expanded

Collapsed

405 pipelines found

Select a release pipeline to view its releases

5 pipelines found

Select a release pipeline to view its releases

2 pipelines found

Select a release pipeline to view its releases

2 pipelines found

Row 3

Showing filters 1 through 2

