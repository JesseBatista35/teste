-sh-4.2$
-sh-4.2$
-sh-4.2$ oc rollout cancel dc/sigpd-frontend-tqs -n sigpd-tqs
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc set resources dc/sigpd-frontend-tqs -n sigpd-tqs -c sigpd-frontend-tqs \
>   --requests=cpu=200m,memory=512Mi --limits=cpu=500m,memory=1Gi
deploymentconfig.apps.openshift.io/sigpd-frontend-tqs resource requirements updated
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ -sh-4.2$
-sh: -sh-4.2$: comando não encontrado
-sh-4.2$ -sh-4.2$
-sh: -sh-4.2$: comando não encontrado
-sh-4.2$ -sh-4.2$ oc get rc sigpd-frontend-tqs-86 -n sigpd-tqs -o jsonpath='{.status.conditions[*].message}{"\n"}'
-sh: -sh-4.2$: comando não encontrado
-sh-4.2$ pods "sigpd-frontend-tqs-86-9rrsr" is forbidden: minimum cpu usage per Container is 200m, but request is 30m
-sh: pods: comando não encontrado
-sh-4.2$ -sh-4.2$
-sh: -sh-4.2$: comando não encontrado
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc get rc -n sigpd-tqs | grep sigpd-frontend-tqs
sigpd-frontend-tqs-77             0         0         0         27d
sigpd-frontend-tqs-78             1         1         1         7d4h
sigpd-frontend-tqs-86             0         0         0         9m26s
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc get rc -n sigpd-tqs | grep sigpd-frontend-tqs
sigpd-frontend-tqs-77             0         0         0         27d
sigpd-frontend-tqs-78             1         1         1         7d4h
sigpd-frontend-tqs-86             0         0         0         9m29s
-sh-4.2$ oc rollout latest dc/sigpd-frontend-tqs -n sigpd-tqs
deploymentconfig.apps.openshift.io/sigpd-frontend-tqs rolled out
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc get rc -n sigpd-tqs | grep sigpd-frontend-tqs
sigpd-frontend-tqs-77             0         0         0         27d
sigpd-frontend-tqs-78             1         1         1         7d4h
sigpd-frontend-tqs-86             0         0         0         9m43s
sigpd-frontend-tqs-87             0         0         0         3s
-sh-4.2$ oc get rc -n sigpd-tqs | grep sigpd-frontend-tqs
sigpd-frontend-tqs-77             0         0         0         27d
sigpd-frontend-tqs-78             1         1         1         7d4h
sigpd-frontend-tqs-86             0         0         0         9m51s
sigpd-frontend-tqs-87             1         1         0         11s
-sh-4.2$



OKD


Jesse Mouta Pereira Batista

Administrator
Home
Operators
Workloads
Pods
Deployments
DeploymentConfigs
StatefulSets
Secrets
ConfigMaps
CronJobs
Jobs
DaemonSets
ReplicaSets
ReplicationControllers
HorizontalPodAutoscalers
PodDisruptionBudgets
Networking
Storage
Builds
Observe
Compute
User Management
Administration

Project: sigpd-tqs
DeploymentConfigs
DeploymentConfig details
DeploymentConfig
DC
sigpd-frontend-tqs

Actions
Details
YAML
ReplicationControllers
Pods
Environment
Events

Filter

Name
Search by name...
/

Name

Status

Ready

Restarts

Owner

Memory

CPU

Created
Pod
P
sigpd-frontend-tqs-88-dn42z
Running
2/2	0	
ReplicationController
RC
sigpd-frontend-tqs-88
30,6 MiB	-	
21 de dez. de 2026, 18:05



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
SIGPD-frontend-3.8.0.13(6)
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
SIGPD-frontend-3.8.0.13(6)


EC TQS

Succeeded


Pipeline

Tasks

Variables

Logs

Tests
Agent job
Started: 21/12/2026, 18:04:52
Pool:
Release-Linux-OKD4
·
Agent: azp-ads-agent-release-5cd876f98-6b57q

1m 30s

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
2s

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
22s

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
·
succeeded
47s

Logs da Aplicação
·
succeeded
<1s

Resumo da Release
·
succeeded
<1s

Coletando dados da imagem
·
succeeded
4s

Atualizando versão no PortalIF
·
succeeded
<1s

Realizando Logout OKD
·
succeeded
<1s

Finalize Job
·
succeeded
<1s
View detailed logs
Row 3

Showing filters 1 through 2

Showing 26 deployments

Row 2

EC TQSDeploy release

Row 2

Row 2



passou me ajdua com a n ota pra fechar ad emanda

