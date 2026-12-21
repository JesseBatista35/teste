Solicito por gentileza um auxílio para resolver um problema para implantar uma release em TQS.

Estamos com um problema na pipeline o comando de finalização do pod anterior aparentemente não está fazendo efeito e não sobe nova versao.

segue a pipeline de release https://devops.caixa/projetos/Caixa/_releaseProgress?_a=release-environment-logs&releaseId=574783&environmentId=2673168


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
SIGPD-frontend-okd4
/
SIGPD-frontend-3.8.0.13(5)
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
SIGPD-frontend-okd4

SIGPD-frontend-3.8.0.13(5)


EC TQS

In progress


Pipeline

Tasks

Variables

Logs

Tests
Agent job
Started: 21/12/2026, 17:51:11
Pool:
Release-Linux-OKD4
·
Agent: azp-ads-agent-release-5cd876f98-tn2w5
3m 35s

Initialize job
·
succeeded
<1s

Download Artifacts
·
succeeded
1 warning
<1s

Valida Variáveis Obrigatórias
·
succeeded
<1s

Recuperando URL Pacote Nexus
·
succeeded
1s

Recupera Pacote
·
succeeded
<1s

Recuperando nome do repositório
·
succeeded
1s

Convertendo Minúsculo e Definindo nome do Projeto/Repositório
·
succeeded
<1s

Corrigindo Codificação Arquivos dos2unix
·
succeeded
<1s

Alterando Valores placeholders nos arquivos de config
·
succeeded
<1s

Git clone https://devops.caixa/projetos/Infraestrutura/_git/esteira-logs
·
succeeded
<1s

Cria Streams Graylog
·
succeeded
3s

Recupera VEC
·
succeeded
1s

VEC - Aferição
·
succeeded
<1s

Login OpenShift
·
succeeded
<1s

Exportando Variáveis de Ambiente "_ENV."
·
succeeded
<1s

Criando novo Projeto
·
succeeded
<1s

Adicionando ISTIO_INJECTION
·
skipped


Criando nova APP
·
succeeded
<1s

Atualizando Variáveis de Ambiente
·
succeeded
<1s

Criando Rota Customizada
·
succeeded
<1s

Criando Rota Customizada apl4seguro.caixa
·
skipped


Aplicando Service Mesh
·
skipped


Excluindo ConfigMap nginx-conf.d
·
succeeded
<1s

Criando o ConfigMap nginx-conf.d
·
succeeded
<1s

Configurando o ConfigMap nginx-conf.d
·
succeeded
<1s

Excluindo ConfigMap nginx-conf.d
·
succeeded
<1s

Criando o ConfigMap nginx-conf.d
·
succeeded
<1s

Configurando o ConfigMap nginx-conf.d
·
succeeded
<1s

Executando Tag na Imagem do ambiente de build OKD3, OKD4 e OCP
·
succeeded
21s

Concedendo Acesso OKD
·
succeeded
<1s

Verificando IP de Saída
·
succeeded
<1s

Configurando IP de Saída - deployment
·
skipped


Configurando IP de Saída - deploymentconfig
·
succeeded
<1s

Cadastrando no Portal IIF
·
succeeded
<1s

Verificando Status do Deployment

2m 57s
Waiting for latest deployment config spec to be observed by the controller loop...
Waiting for rollout to finish: 0 out of 1 new replicas have been updated...
Waiting for rollout to finish: 0 out of 1 new replicas have been updated...
Waiting for rollout to finish: 0 out of 1 new replicas have been updated...
Waiting for rollout to finish: 0 out of 1 new replicas have been updated...

Logs da Aplicação
·
pending

Resumo da Release
·
pending

Coletando dados da imagem
·
pending

Atualizando versão no PortalIF
·
pending

Realizando Logout OKD
·
pending


<img width="1676" height="805" alt="image" src="https://github.com/user-attachments/assets/9fc1588a-834a-443e-8f38-0bbddde1cb45" />


<img width="1614" height="591" alt="image" src="https://github.com/user-attachments/assets/39b34f6b-0c60-4c9c-95e8-8eb3c455797e" />



ele nem cria um pód novo


