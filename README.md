2026-12-21T16:22:28.8953551Z ##[section]Starting: Criando nova APP
2026-12-21T16:22:28.8958154Z ==============================================================================
2026-12-21T16:22:28.8958246Z Task         : Bash
2026-12-21T16:22:28.8958293Z Description  : Run a Bash script on macOS, Linux, or Windows
2026-12-21T16:22:28.8958407Z Version      : 3.227.0
2026-12-21T16:22:28.8958476Z Author       : Microsoft Corporation
2026-12-21T16:22:28.8958554Z Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/utility/bash
2026-12-21T16:22:28.8958713Z ==============================================================================
2026-12-21T16:22:29.3819973Z Generating script.
2026-12-21T16:22:29.3833105Z ========================== Starting Command Output ===========================
2026-12-21T16:22:29.3841363Z [command]/usr/bin/bash /opt/ads-agent/_work/_temp/08dcb177-f080-4f2d-b1ac-04bae7583752.sh
2026-12-21T16:22:29.4056068Z OKD4 NPRD - des, tqs ou hmp
2026-12-21T16:22:29.4813232Z Client Version: v4.2.0-alpha.0-1394-g45460a5
2026-12-21T16:22:29.4813628Z Server Version: 4.12.0-0.okd-2023-04-16-041331
2026-12-21T16:22:29.4813826Z Kubernetes Version: v1.25.0-2824+27e744f55d2e99-dirty
2026-12-21T16:22:29.4861024Z /opt/ads-agent/_work/_temp/08dcb177-f080-4f2d-b1ac-04bae7583752.sh: line 74: KIND_DEPLOY: command not found
2026-12-21T16:22:29.6079480Z error: the server doesn't have a resource type ""
2026-12-21T16:22:29.6181568Z ##[error]Bash exited with code '1'.
2026-12-21T16:22:29.6206335Z ##[section]Finishing: Criando nova APP



deu esse erro

<img width="1611" height="881" alt="image" src="https://github.com/user-attachments/assets/d013ac57-1255-4bca-86ad-0ec64773aa0f" />


2026-12-21T16:47:52.9618194Z ##[section]Starting: Criando nova APP
2026-12-21T16:47:52.9622417Z ==============================================================================
2026-12-21T16:47:52.9622499Z Task         : Bash
2026-12-21T16:47:52.9622543Z Description  : Run a Bash script on macOS, Linux, or Windows
2026-12-21T16:47:52.9622725Z Version      : 3.227.0
2026-12-21T16:47:52.9622771Z Author       : Microsoft Corporation
2026-12-21T16:47:52.9622822Z Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/utility/bash
2026-12-21T16:47:52.9622914Z ==============================================================================
2026-12-21T16:47:53.4214482Z Generating script.
2026-12-21T16:47:53.4225359Z ========================== Starting Command Output ===========================
2026-12-21T16:47:53.4232324Z [command]/usr/bin/bash /opt/ads-agent/_work/_temp/33e2a818-1265-4bf7-824c-b5001079c945.sh
2026-12-21T16:47:53.4411732Z OKD4 NPRD - des, tqs ou hmp
2026-12-21T16:47:53.4963582Z Client Version: v4.2.0-alpha.0-1394-g45460a5
2026-12-21T16:47:53.4963904Z Server Version: 4.12.0-0.okd-2023-04-16-041331
2026-12-21T16:47:53.4964084Z Kubernetes Version: v1.25.0-2824+27e744f55d2e99-dirty
2026-12-21T16:47:53.5936088Z Essa aplicação já está criada.
2026-12-21T16:47:53.6741563Z deploymentconfig.apps.openshift.io/sineb-backend-des patched (no change)
2026-12-21T16:47:53.7583533Z clusterrole.rbac.authorization.k8s.io/system:openshift:scc:anyuid added: "system:serviceaccounts:sineb-des"
2026-12-21T16:47:53.7666487Z ##[section]Finishing: Criando nova APP


O MARIO MARINHHO RODOU SEM CRIAR A VARAIVEL. E PASSOU O QUE ELE FEZ PARA RESOLVER ESSE PROBLEMA?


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
SINEB-backend-okd4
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
SINEB

SINEB-backend-okd4
Predefined variables
Filter by keywords
Scope


_ENV.JAVA_OPTS_MONITORING
"-javaagent:/opt/apm_agent/elastic-apm-agent.jar -Delastic.apm.config_file=/opt/apm_agent/elasticapm.properties -Delastic.apm.service_name=$(REPOSITORIO) -Delastic.apm.environment=$(AMBIENTE) -Delastic.apm.application_packages=br.gov.caixa -Delastic.apm.server_urls=$(URL_APM_SERVER) -Delastic.apm.global_labels=deployment=$(REPOSITORIO)"
AMBIENTE
des
AMBIENTE
tqs
AMBIENTE
hmp

AMBIENTE
prd
AMBIENTE_BUILD
build-images-ads
CGC_UNIDADE_DES
7390
CGC_UNIDADE_OPS
7259
fortify_disable
false
PASSWORD_TRUSTSTORE
changeit
SISTEMAAMBIENTE
des
SISTEMAAMBIENTE
tqs
SISTEMAAMBIENTE
hml
SISTEMAAMBIENTE
prd
SISTEMANOME
sineb-backend
SITE
okd4_nprd
SITE
okd4_nprd
SITE
okd4_nprd
SITE
okd4_prd
TemplateRelease_OKD
openshift/springboot-caixa-release
UNIDADE
BR
URL_CUSTOMIZADA
www.negociar.caixa.gov.br.api
29 pipelines found

Select a release pipeline to view its releases

10 pipelines found

29 pipelines found

Showing filters 1 through 2

Showing filters 1 through 2

Row 3

Row 2

Row 3

Row 2

Showing filters 1 through 2

Row 2

Row 3

Row 3

Row 2

Row 2

Row 2

Showing filters 1 through 2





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
SINEB-backend-okd4
/
SINEB-backend-3.60.0.1(4)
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
SINEB-backend-okd4

SINEB-backend-3.60.0.1(4)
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
Predefined variables
Filter by keywords
Release (+1)


AMBIENTE
des
AMBIENTE_BUILD
build-images-ads
CGC_UNIDADE_DES
7390
CGC_UNIDADE_OPS
7259
PASSWORD_TRUSTSTORE
changeit
SISTEMAAMBIENTE
des
SISTEMANOME
sineb-backend
SITE
okd4_nprd
TemplateRelease_OKD
openshift/springboot-caixa-release
UNIDADE
BR
29 pipelines found

Select a release pipeline to view its releases

10 pipelines found

29 pipelines found

Showing filters 1 through 2

Showing filters 1 through 2

Row 2

Row 3

Row 2

Showing filters 1 through 2

Row 2

Row 3

Row 3

Row 2

Row 2

Row 2

Showing filters 1 through 2

Row 3

Showing filters 1 through 2





