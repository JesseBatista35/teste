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
SIACC-api-pix
/
SIACC-API-PIX-1.3.9.30(2)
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
SIACC-api-pix

SIACC-API-PIX-1.3.9.30(2)


EC DES

Failed


Pipeline

Tasks

Variables

Logs

Tests
Agent job
Started: 03/12/2026, 13:30:57
Pool:
Release-Linux
·
Agent: cadsvaprlx068.intra.caixa.gov.br

7s

Initialize job
·
succeeded
<1s

Pre-job: Download secure file
·
succeeded
<1s

Download Artifacts
·
succeeded
1 warning
<1s

Exportando as variáveis do arquivo Trust Store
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

Git clone https://devops.caixa/projetos/Infraestrutura/_git/esteira-logs
·
succeeded
<1s

Cria Streams Graylog
·
succeeded
2s

Recupera VEC
·
succeeded
<1s

VEC - Aferição
·
succeeded
<1s

Login OpenShift
·
1 error

<1s
Bash exited with code '1'.

Exportando Variáveis de Ambiente "_ENV."
·
skipped


Criando novo Projeto
·
skipped


Adicionando ISTIO_INJECTION
·
skipped


Criando nova APP
·
skipped


Atualizando Variáveis de Ambiente
·
skipped


Criando Rota Customizada
·
skipped


Aplicando Service Mesh
·
skipped


Exporta Variáveis de Ambiente "_SECRET."
·
skipped


Alterando valores placeholder no exec_secret.sh
·
skipped


Criando Secrets
·
skipped


Vinculando Secrets
·
skipped


Adicionando Multiplas Secrets
·
skipped


Executando Tag na Imagem do ambiente de build OKD3, OKD4 e OCP
·
skipped


Concedendo Acesso OKD
·
skipped


Verificando IP de Saída
·
skipped


Configurando IP de Saída - deployment
·
skipped


Configurando IP de Saída - deploymentconfig
·
skipped


Cadastrando no Portal IIF
·
skipped


Verificando Status do Deployment
·
skipped


Logs da Aplicação
·
1 error
<1s
Bash exited with code '1'.

Resumo da Release
·
skipped


Coletando dados da imagem
·
skipped


Atualizando versão no PortalIF
·
skipped


Realizando Logout OKD
·
1 error
<1s
Bash exited with code '1'.

Finalize Job
·
succeeded
<1s
Expanded

Collapsed

Row 2

Row 3

Row 2

Row 2

Select a release pipeline to view its releases

55 pipelines found

Select a release pipeline to view its releases

11 pipelines found

Select a release pipeline to view its releases

10 pipelines found

Select a release pipeline to view its releases

2 pipelines found

Select a release pipeline to view its releases

2 pipelines found

Row 3

Row 3

Row 2

Row 2




eu acho que esta no okd. me ajda a perguntar.

pois tem duaus release aqui



SIACC-api-pix

e 

SIACC-api-pix-okd4
