Skip to main content
projetos
/
Caixa
/
Pipelines
/
Releases
/
SIRTA-legado-esteira
/
SIRTA-legado-esteira-33
Search








SIRTA-legado-esteira

SIRTA-legado-esteira-33


EC DES

In progress


Pipeline

Tasks

Variables

Logs

Tests
Agent job
Started: 30/11/2026, 15:00:55
Pool:
Release-Linux
·
Agent: cadsvaprlx069.intra.caixa.gov.br
2m 40s

Initialize job
·
succeeded

1s

Pre-job: Download secure file
·
succeeded
1s

Pre-job: Download secure file
·
succeeded
<1s

Download Artifacts
·
succeeded
1 warning
2s

Exportando as variáveis do arquivo Trust Store
·
succeeded
<1s

Recupera VEC
·
succeeded
2s

VEC - Aferição
·
succeeded
1 warning
<1s

Exportar variáveis NFS
·
succeeded
<1s

Exportar variáveis Infrafácil
·
succeeded
1s

Alocando o IP (AlocaIP e Infradevops)
·
succeeded
24s

Exporta as variáveis para o Terraform
·
succeeded
<1s

Replace tokens in **/*.tfvars.json **/*.tf
·
succeeded
1s

Remove caracteres
·
succeeded
<1s

Install Terraform 1.3.5
·
succeeded
1s

Terraform init
·
succeeded
15s

Terraform validate
·
succeeded
1s

Terraform workspace
·
succeeded
1s

Terraform destroy
·
succeeded
<1s

Terraform apply
·
succeeded
19s

Definir size como executado
·
succeeded
23s

Cadastrar Servidor no Satellite
·
succeeded
10s

Valida Variáveis Obrigatórias
·
succeeded
<1s

Recuperando URL Pacote Nexus
·
succeeded
2s

Recupera Pacote
·
succeeded
1s

Recuperando nome do repositório
·
succeeded
2s

Convertendo Minúsculo e Definindo nome do Projeto/Repositório
·
succeeded
1s

Corrigindo Codificação Arquivos dos2unix
·
succeeded
<1s

Alterando Valores placeholders nos arquivos de config
·
succeeded
1s

Valida XML JBOSS
·
succeeded
<1s

Git clone https://devops.caixa/projetos/Infraestrutura/_git/esteira-logs
·
succeeded
1s

Cria Streams Graylog
·
succeeded
2s

Permissionamento LDAP
·
succeeded
18s

Configurando JBoss
·
succeeded
5s

Configurando Stack de Monitoração
7s
Starting: Configurando Stack de Monitoração
******************************************************************************
==============================================================================
Task         : Bash
Description  : Run a Bash script on macOS, Linux, or Windows
Version      : 3.227.0
Author       : Microsoft Corporation
Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/utility/bash
==============================================================================
Generating script.
========================== Starting Command Output ===========================
[command]/bin/bash /opt/ads-agent/_work/_temp/20d84336-65eb-485e-95bb-9a9e0af71dfe.sh
++ echo _SIRTA-legado-esteira
++ sed s/_//
+ REPO=SIRTA-legado-esteira
++ quantidade_vm
/opt/ads-agent/_work/_temp/20d84336-65eb-485e-95bb-9a9e0af71dfe.sh: line 3: quantidade_vm: comando não encontrado
+ ansible-playbook /opt/ads-agent/_work/r13920/a/esteira-jboss-vm-v2/site.yml --tags monitoracao --skip-tags jboss -e sistema_ambiente=des -e quantidade_vm= -e sistema_nome=sirta-legado-esteira -e default_working_directory_tfs=/opt/ads-agent/_work/r13920/a -e build_repository_name_tfs=SIRTA-legado-esteira -e centralizadora_desenvolvimento=7390 -e centralizadora_operacoes=7259 -e fields_site=BR -e site=ctc_nprd
PLAY [local] *******************************************************************
PLAY [Configurando o DNS] ******************************************************
PLAY [local] *******************************************************************
Monday 30 November 2026  15:03:32 -0300 (0:00:00.351)       0:00:00.351 ******* 

Configurando Logrotate
·
pending

Configurando o Apache
·
pending

Deploy Secure Files [JBOSS]
·
pending

Deploy Config no JBOSS
·
pending

Deploy Pacote no JBOSS
·
pending

Check Deployments [JBOSS]
·
pending

Atualizando versão no PortalIF
·
pending

Resumo da release
·
pending
Row 2

Expanded

Collapsed

2 pipelines found

Row 2

Row 3

20 pipelines found

Select a release pipeline to view its releases

14 pipelines found

Select a release pipeline to view its releases

1 pipelines found

Select a release pipeline to view its releases

1 pipelines found

Row 2

Row 2

Row 2

Row 2

Row 2




