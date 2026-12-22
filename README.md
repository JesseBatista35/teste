PROJETO: SISAG-provisionamento-saque-backend

Link: https://devops.caixa/projetos/Caixa/_releaseDefinition?definitionId=5864&_a=definition-variables

A Library OKD-4-NPRD em VARIABLES GROUPS não tem a variável KIND_DEPLOY com o valor deploymentconfig necessária para a task "Criando nova APP"

dando o erro a baixo:

#!/bin/bash
set -o errexit
set -o pipefail
shopt -s extglob
shopt -s expand_aliases
CLUSTER="${AMBIENTE}_${SITE}"
epoch_now=`date +%s`
start_date=`date -d "@$epoch_now" +"%Y-%m-%dT%H:%M:%S-03:00"`
end_epoch=$((epoch_now + 300))
end_date=`date -d "@$end_epoch" +"%Y-%m-%dT%H:%M:%S-03:00"`
cmdb_sistema=`echo $REPOSITORIO | tr '[:lower:]' '[:upper:]'`
cmdb_ambiente=`echo $AMBIENTE | tr '[:lower:]' '[:upper:]'`
case "${CLUSTER,,}" in
  # OKD4
  +(des|tqs|hmp)_okd4_nprd)
    echo "OKD4 NPRD - des, tqs ou hmp"
 _app="$(REPOSITORIO)-$(AMBIENTE)"
 _application_domain="$(REPOSITORIO)-$(AMBIENTE).$(OKD_URL_SUFFIX)"
    ;;
  prd_okd4_prd)
    echo "OKD4 CTC_NPCN - prd"
 _app="$(REPOSITORIO)-$(AMBIENTE)"
 _application_domain="$(REPOSITORIO)-$(AMBIENTE).$(OKD_URL_SUFFIX_APL)"
    ;; 
  # OPENSHIFT NPRD LOTERIAS
  +(des|tqs|hmp)_openshift_nprd_loterias)
    echo "OPENSHIFT NPRD LOTERIAS - des, tqs ou hmp"
 _app="$(REPOSITORIO)-$(AMBIENTE)"
 _application_domain="$(REPOSITORIO)-$(AMBIENTE).$(OPENSHIFT_LOTERIAS_URL_SUFFIX_NPRD)"
    ;;
  prd_openshift_prd_loterias)
    echo "OPENSHIFT PRD LOTERIAS"
 _app="$(REPOSITORIO)-$(AMBIENTE)"
 _application_domain="$(REPOSITORIO)-$(AMBIENTE).$(OPENSHIFT_LOTERIAS_URL_SUFFIX_PRD)"
    ;;
  # OCP
  +(des|tqs|hmp)_ocp_nprd)
    echo "OCP NPRD - des, tqs ou hmp"
 _app="$(REPOSITORIO)-$(AMBIENTE)"
 _application_domain="$(REPOSITORIO)-$(AMBIENTE).$(OCP_URL_SUFFIX)"
    ;;
  prd_ocp_prd)
    echo "OCP PRD - prd"
 _app="$(REPOSITORIO)-$(AMBIENTE)"
 _application_domain="$(REPOSITORIO)-$(AMBIENTE).$(OCP_URL_SUFFIX_PRD)"
    ;;
  prd_ocp_loterias)
    echo "OCP LOTERIAS PRD - prd"
 _app="$(REPOSITORIO)-$(AMBIENTE)"
 _application_domain="$(REPOSITORIO)-$(AMBIENTE).$(OCP_LOTERIAS_URL_SUFFIX_PRD)"
    ;;
  prd_apl4_dtc)
    echo "APL4 DTC"
 _app="$(REPOSITORIO)-$(AMBIENTE)"
 _application_domain="$(REPOSITORIO)-$(AMBIENTE).$(OKD_APL4_DTC_URL_SUFFIX)"
    ;;
  *_ibmcloud)
    echo "IBM CLOUD"
 _app="$(REPOSITORIO)-$(AMBIENTE)-esteiras"
    ;;
  *)
 echo "Não encontrei o cluster"
    exit 1 ;;
esac
if [[ -n "$SITE" && "$(SITE)" =~ "ocp" ]]
then
arquivo="/usr/local/bin/oc-v4.13"
  if [-e "$arquivo"]; then 
    alias oc="$arquivo"
  fi
fi
oc version
is_new_app=false
is_app_created=`oc get svc,$(KIND_DEPLOY),is,route -l app="$_app" -o=jsonpath='{range .items[*]}{.metadata.name}{"\n"}' -n $(PROJETO)-$(AMBIENTE) | wc -l`
if [ "$is_app_created" -ge "4" ]; then
   echo "Essa aplicação já está criada."
else
 echo "Iniciando criação da APP"
 is_new_app=true 
        TemplateRelease=$(TemplateRelease_OKD)
        TemplateRelease=`echo "$TemplateRelease" | sed 's,/,//,' ` 
        oc process "$TemplateRelease" --labels=app="$_app" -p NAME="$_app" -p APPLICATION_DOMAIN="$_application_domain" -p BUILD_NUMBER=$(Build.BuildNumber) -n openshift | oc create -f - -n $(PROJETO)-$(AMBIENTE)
        json_data=`cat <<EOF
          {
          "Description": "Padrão DevOps Criação de Aplicação - Sistema: $cmdb_ambiente $cmdb_sistema Ambiente: $cmdb_ambiente",
          "Detailed Description": "Padrão DevOps Criação de Aplicação - Sistema: $cmdb_ambiente $cmdb_sistema Ambiente: $cmdb_ambiente",
          "Change Target Date": "$end_date",
          "Environment": "Production",
          "CI Name": "$CI_NAME",
          "Scheduled Start Date": "$start_date",
          "Scheduled End Date": "$end_date",
          "Actual Start Date": "$start_date",
          "Actual End Date": "$end_date",         
          "ambiente": "$cmdb_ambiente",
          "lista_hostnames": [ "$cmdb_sistema-$cmdb_ambiente" ],
          "Reason For Change": "New Functionality"
          }
EOF
` 
      curl  -X POST $URL_CRQ \
            -H "Authorization: $TOKEN_CRQ" \
            -H "Content-Type: application/json" \
            -d "$json_data"
fi
 if [[ $(KIND_DEPLOY) == deployment ]]
then 
  is_paused=`oc get $(KIND_DEPLOY)/"$_app" -o=jsonpath='{.spec.paused}' -n $(PROJETO)-$(AMBIENTE)`
  if [[ $is_paused != "true" ]]
    then 
      oc rollout pause $(KIND_DEPLOY)/"$_app" -n $(PROJETO)-$(AMBIENTE)
  fi
fi
oc patch  $(KIND_DEPLOY) "$_app" -p '{"metadata":{ "labels":{"CGC_DES":"$(CGC_UNIDADE_DES)","CGC_OPS":"$(CGC_UNIDADE_OPS)"}},"spec": {"template": {"metadata": {"labels": {"CGC_DES":"$(CGC_UNIDADE_DES)","CGC_OPS":"$(CGC_UNIDADE_OPS)"}}}}}' -n $(PROJETO)-$(AMBIENTE)
oc adm policy add-scc-to-group anyuid system:serviceaccounts:$(PROJETO)-$(AMBIENTE)
echo "##vso[task.setvariable variable=is_new_app;]$is_new_app"
echo "##vso[task.setvariable variable=resource_app;]$_app"

OBS.:
Para fazer funcionar a pipeline adicionei temporariamente na library do projeto a variável KIND_DEPLOY com o valor deploymentconfig


Skip to main content
projetos
/
Caixa
/
Pipelines
/
Releases
/
SISAG-provisionamento-saque-backend
/
SISAG-provisionamento-saque-backend-20261221.1042-1.3.0.1-SNAPSHOT(2)
Search








SISAG-provisionamento-saque-backend

SISAG-provisionamento-saque-backend-20261221.1042-1.3.0.1-SNAPSHOT(2)


EC DES

Succeeded


Pipeline

Tasks

Variables

Logs

Tests
Agent job
Started: 21/12/2026, 11:01:33
Pool:
Release-Linux
·
Agent: cadsvaprlx068.intra.caixa.gov.br

2m 5s

Initialize job
·
succeeded
<1s

Download Artifacts
·
succeeded
1 warning
<1s

Inclui agente do Application Insights definido na variável VERSAO_INSIGHTS
·
skipped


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
6s

Recupera VEC
·
succeeded
<1s

VEC - Aferição
·
succeeded
1 warning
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
2s

Adicionando ISTIO_INJECTION
·
skipped


Criando nova APP
·
succeeded
1s

Atualizando Variáveis de Ambiente
·
succeeded
21s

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


Git clone https://devops.caixa/projetos/Infraestrutura/_git/esteira-beyondtrust-check
·
succeeded
<1s

Create BT Secret
·
succeeded
<1s

Create BT Shared Volume
·
succeeded
<1s

Create BT Sidecar
·
succeeded
<1s

Create Secret Check Script
·
succeeded
1s

Create Secret Check
·
succeeded
<1s

Create BT App Mount Volume
·
succeeded
1s

Exporta Variáveis de Ambiente "_SECRET."
·
succeeded
<1s

Alterando valores placeholder no exec_secret.sh
·
succeeded
<1s

Criando Secrets
·
succeeded
<1s

Vinculando Secrets
·
succeeded
1s

Adicionando Multiplas Secrets
·
succeeded
<1s

Executando Tag na Imagem do ambiente de build OKD3, OKD4 e OCP
·
succeeded
23s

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
27s

Logs da Aplicação
·
succeeded
1s

Resumo da Release
·
succeeded
<1s

Coletando dados da imagem
·
succeeded
25s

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
Evaluating: ne(variables['VERSAO_INSIGHTS'], '') Expanded: ne(Null, '') Result: False
Showing filters 1 through 2

Row 11

Row 2



ja foi resolvido foi uma library que foi excluida, masi ja foi relaizdo o ajuste, me ajuda a fechar mais nao precisa falar que foi excluido pois ja tem uma release execultada em DES COM sucesso
