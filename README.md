2026-12-21T13:53:54.6121466Z ##[debug]Evaluating condition for step: 'Criando nova APP'
2026-12-21T13:53:54.6122075Z ##[debug]Evaluating: succeeded()
2026-12-21T13:53:54.6122264Z ##[debug]Evaluating succeeded:
2026-12-21T13:53:54.6122574Z ##[debug]=> True
2026-12-21T13:53:54.6122778Z ##[debug]Result: True
2026-12-21T13:53:54.6123025Z ##[section]Starting: Criando nova APP
2026-12-21T13:53:54.6126299Z ==============================================================================
2026-12-21T13:53:54.6126384Z Task         : Bash
2026-12-21T13:53:54.6126446Z Description  : Run a Bash script on macOS, Linux, or Windows
2026-12-21T13:53:54.6126518Z Version      : 3.227.0
2026-12-21T13:53:54.6126681Z Author       : Microsoft Corporation
2026-12-21T13:53:54.6126746Z Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/utility/bash
2026-12-21T13:53:54.6126830Z ==============================================================================
2026-12-21T13:53:54.6745306Z ##[debug]Using node path: /opt/ads-agent/externals/node16/bin/node
2026-12-21T13:53:54.7431584Z ##[debug]agent.TempDirectory=/opt/ads-agent/_work/_temp
2026-12-21T13:53:54.7438704Z ##[debug]loading inputs and endpoints
2026-12-21T13:53:54.7447008Z ##[debug]loading INPUT_TARGETTYPE
2026-12-21T13:53:54.7454734Z ##[debug]loading INPUT_FILEPATH
2026-12-21T13:53:54.7455868Z ##[debug]loading INPUT_SCRIPT
2026-12-21T13:53:54.7456729Z ##[debug]loading INPUT_WORKINGDIRECTORY
2026-12-21T13:53:54.7457902Z ##[debug]loading INPUT_FAILONSTDERR
2026-12-21T13:53:54.7458535Z ##[debug]loading ENDPOINT_AUTH_SYSTEMVSSCONNECTION
2026-12-21T13:53:54.7458827Z ##[debug]loading ENDPOINT_AUTH_SCHEME_SYSTEMVSSCONNECTION
2026-12-21T13:53:54.7460902Z ##[debug]loading ENDPOINT_AUTH_PARAMETER_SYSTEMVSSCONNECTION_ACCESSTOKEN
2026-12-21T13:53:54.7466128Z ##[debug]loading SECRET_GRAYLOG_PASSWORD
2026-12-21T13:53:54.7467356Z ##[debug]loading SECRET_TKN_KEYSERVICO_KID
2026-12-21T13:53:54.7468702Z ##[debug]loading SECRET_PASSWORD_CGC
2026-12-21T13:53:54.7470710Z ##[debug]loading SECRET_TKN_KEYSERVICO_N
2026-12-21T13:53:54.7472122Z ##[debug]loading SECRET_FORTIFY_PASS
2026-12-21T13:53:54.7473387Z ##[debug]loading SECRET_TKN_KYSIPER_KID
2026-12-21T13:53:54.7473974Z ##[debug]loading SECRET_TKN_KEYCAIXATEM_N
2026-12-21T13:53:54.7474615Z ##[debug]loading SECRET_BT_SECRETS_PATH
2026-12-21T13:53:54.7475413Z ##[debug]loading SECRET_OKD_TOKEN_KAFKA
2026-12-21T13:53:54.7476028Z ##[debug]loading SECRET_TKN_KEYCAIXATEM_KID
2026-12-21T13:53:54.7476587Z ##[debug]loading SECRET_TKN_KEYSIPER_N
2026-12-21T13:53:54.7477131Z ##[debug]loading SECRET_AZPAT
2026-12-21T13:53:54.7478580Z ##[debug]loading SECRET_KEYSIPER_KID
2026-12-21T13:53:54.7479012Z ##[debug]loading SECRET_DATAGRID_PASSWORD
2026-12-21T13:53:54.7479657Z ##[debug]loading SECRET_TOKEN_CRQ
2026-12-21T13:53:54.7480219Z ##[debug]loading SECRET_OKD_4_TOKEN
2026-12-21T13:53:54.7481460Z ##[debug]loading SECRET_OKD_TOKEN_REGISTRY
2026-12-21T13:53:54.7481806Z ##[debug]loading SECRET_ALOCAIP_SENHA
2026-12-21T13:53:54.7482396Z ##[debug]loading SECRET_FORTIFY_APITOKEN
2026-12-21T13:53:54.7482872Z ##[debug]loading SECRET_SIICO_APIKEY
2026-12-21T13:53:54.7483404Z ##[debug]loading SECRET_JDBC_USER_SECRET
2026-12-21T13:53:54.7483942Z ##[debug]loading SECRET_SSO_CLIENT_SECRET_GDD2
2026-12-21T13:53:54.7484337Z ##[debug]loading SECRET_NORMAS_APIKEY
2026-12-21T13:53:54.7484867Z ##[debug]loaded 31
2026-12-21T13:53:54.7490067Z ##[debug]Agent.ProxyUrl=undefined
2026-12-21T13:53:54.7490349Z ##[debug]Agent.CAInfo=undefined
2026-12-21T13:53:54.7491237Z ##[debug]Agent.ClientCert=undefined
2026-12-21T13:53:54.7491499Z ##[debug]Agent.SkipCertValidation=True
2026-12-21T13:53:54.7505110Z ##[debug]check path : /opt/ads-agent/_work/_tasks/Bash_6c731c3c-3c68-459a-a5c9-bde6e6595b5b/3.227.0/task.json
2026-12-21T13:53:54.7507398Z ##[debug]adding resource file: /opt/ads-agent/_work/_tasks/Bash_6c731c3c-3c68-459a-a5c9-bde6e6595b5b/3.227.0/task.json
2026-12-21T13:53:54.7507708Z ##[debug]system.culture=en-US
2026-12-21T13:53:54.7518449Z ##[debug]failOnStderr=false
2026-12-21T13:53:54.7518952Z ##[debug]workingDirectory=/opt/ads-agent/_work/r210/a
2026-12-21T13:53:54.7519639Z ##[debug]check path : /opt/ads-agent/_work/r210/a
2026-12-21T13:53:54.7520201Z ##[debug]targetType=inline
2026-12-21T13:53:54.7520456Z ##[debug]bashEnvValue=undefined
2026-12-21T13:53:54.7523803Z ##[debug]script=#!/bin/bash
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
 _app="sigaq-api-gestao-documental-des"
 _application_domain="sigaq-api-gestao-documental-des.apps.nprd.caixa"
    ;;
  prd_okd4_prd)
    echo "OKD4 CTC_NPCN - prd"
 _app="sigaq-api-gestao-documental-des"
 _application_domain="sigaq-api-gestao-documental-des.$(OKD_URL_SUFFIX_APL)"
    ;; 
  # OPENSHIFT NPRD LOTERIAS
  +(des|tqs|hmp)_openshift_nprd_loterias)
    echo "OPENSHIFT NPRD LOTERIAS - des, tqs ou hmp"
 _app="sigaq-api-gestao-documental-des"
 _application_domain="sigaq-api-gestao-documental-des.$(OPENSHIFT_LOTERIAS_URL_SUFFIX_NPRD)"
    ;;
  prd_openshift_prd_loterias)
    echo "OPENSHIFT PRD LOTERIAS"
 _app="sigaq-api-gestao-documental-des"
 _application_domain="sigaq-api-gestao-documental-des.$(OPENSHIFT_LOTERIAS_URL_SUFFIX_PRD)"
    ;;
  # OCP
  +(des|tqs|hmp)_ocp_nprd)
    echo "OCP NPRD - des, tqs ou hmp"
 _app="sigaq-api-gestao-documental-des"
 _application_domain="sigaq-api-gestao-documental-des.$(OCP_URL_SUFFIX)"
    ;;
  prd_ocp_prd)
    echo "OCP PRD - prd"
 _app="sigaq-api-gestao-documental-des"
 _application_domain="sigaq-api-gestao-documental-des.$(OCP_URL_SUFFIX_PRD)"
    ;;
  prd_ocp_loterias)
    echo "OCP LOTERIAS PRD - prd"
 _app="sigaq-api-gestao-documental-des"
 _application_domain="sigaq-api-gestao-documental-des.$(OCP_LOTERIAS_URL_SUFFIX_PRD)"
    ;;
  prd_apl4_dtc)
    echo "APL4 DTC"
 _app="sigaq-api-gestao-documental-des"
 _application_domain="sigaq-api-gestao-documental-des.$(OKD_APL4_DTC_URL_SUFFIX)"
    ;;
  *_ibmcloud)
    echo "IBM CLOUD"
 _app="sigaq-api-gestao-documental-des-esteiras"
    ;;
  *)
 echo "Não encontrei o cluster"
    exit 1 ;;
esac
if [[ -n "$SITE" && "okd4_nprd" =~ "ocp" ]]
then
arquivo="/usr/local/bin/oc-v4.13"
  if [-e "$arquivo"]; then 
    alias oc="$arquivo"
  fi
fi
oc version
is_new_app=false
is_app_created=`oc get svc,deploymentconfig,is,route -l app="$_app" -o=jsonpath='{range .items[*]}{.metadata.name}{"\n"}' -n sigaq-des | wc -l`
if [ "$is_app_created" -ge "4" ]; then
   echo "Essa aplicação já está criada."
else
 echo "Iniciando criação da APP"
 is_new_app=true 
        TemplateRelease=openshift/dotnetcore-caixa-release
        TemplateRelease=`echo "$TemplateRelease" | sed 's,/,//,' ` 
        oc process "$TemplateRelease" --labels=app="$_app" -p NAME="$_app" -p APPLICATION_DOMAIN="$_application_domain" -p BUILD_NUMBER=0.0.0.71-SNAPSHOT -n openshift | oc create -f - -n sigaq-des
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
 if [[ deploymentconfig == deployment ]]
then 
  is_paused=`oc get deploymentconfig/"$_app" -o=jsonpath='{.spec.paused}' -n sigaq-des`
  if [[ $is_paused != "true" ]]
    then 
      oc rollout pause deploymentconfig/"$_app" -n sigaq-des
  fi
fi
oc patch  deploymentconfig "$_app" -p '{"metadata":{ "labels":{"CGC_DES":"7390","CGC_OPS":"7259"}},"spec": {"template": {"metadata": {"labels": {"CGC_DES":"7390","CGC_OPS":"7259"}}}}}' -n sigaq-des
oc adm policy add-scc-to-group anyuid system:serviceaccounts:sigaq-des
echo "##vso[task.setvariable variable=is_new_app;]$is_new_app"
echo "##vso[task.setvariable variable=resource_app;]$_app"
2026-12-21T13:53:54.7529736Z Generating script.
2026-12-21T13:53:54.7532516Z ##[debug]which 'bash'
2026-12-21T13:53:54.7537084Z ##[debug]found: '/usr/bin/bash'
2026-12-21T13:53:54.7537953Z ##[debug]Agent.Version=3.236.1
2026-12-21T13:53:54.7538266Z ##[debug]agent.tempDirectory=/opt/ads-agent/_work/_temp
2026-12-21T13:53:54.7538551Z ##[debug]check path : /opt/ads-agent/_work/_temp
2026-12-21T13:53:54.7540787Z ========================== Starting Command Output ===========================
2026-12-21T13:53:54.7541935Z ##[debug]which '/usr/bin/bash'
2026-12-21T13:53:54.7542858Z ##[debug]found: '/usr/bin/bash'
2026-12-21T13:53:54.7543480Z ##[debug]/usr/bin/bash arg: /opt/ads-agent/_work/_temp/b65725ee-7b00-4919-bd90-325f25f70357.sh
2026-12-21T13:53:54.7548533Z ##[debug]exec tool: /usr/bin/bash
2026-12-21T13:53:54.7548787Z ##[debug]arguments:
2026-12-21T13:53:54.7549061Z ##[debug]   /opt/ads-agent/_work/_temp/b65725ee-7b00-4919-bd90-325f25f70357.sh
2026-12-21T13:53:54.7550955Z [command]/usr/bin/bash /opt/ads-agent/_work/_temp/b65725ee-7b00-4919-bd90-325f25f70357.sh
2026-12-21T13:53:54.7727018Z OKD4 NPRD - des, tqs ou hmp
2026-12-21T13:53:54.8331251Z Client Version: v4.2.0-alpha.0-1394-g45460a5
2026-12-21T13:53:54.8331545Z Server Version: 4.12.0-0.okd-2023-04-16-041331
2026-12-21T13:53:54.8331759Z Kubernetes Version: v1.25.0-2824+27e744f55d2e99-dirty
2026-12-21T13:53:54.9632525Z Essa aplicação já está criada.
2026-12-21T13:53:55.0487445Z deploymentconfig.apps.openshift.io/sigaq-api-gestao-documental-des patched (no change)
2026-12-21T13:53:55.1410989Z clusterrole.rbac.authorization.k8s.io/system:openshift:scc:anyuid added: "system:serviceaccounts:sigaq-des"
2026-12-21T13:53:55.1440195Z ##[debug]Processed: ##vso[task.setvariable variable=is_new_app;]false
2026-12-21T13:53:55.1440625Z ##[debug]Processed: ##vso[task.setvariable variable=resource_app;]sigaq-api-gestao-documental-des
2026-12-21T13:53:55.1449905Z ##[debug]Exit code 0 received from tool '/usr/bin/bash'
2026-12-21T13:53:55.1453644Z ##[debug]STDIO streams have closed for tool '/usr/bin/bash'
2026-12-21T13:53:55.1458975Z ##[debug]task result: Succeeded
2026-12-21T13:53:55.1460267Z ##[debug]Processed: ##vso[task.complete result=Succeeded;done=true;]
2026-12-21T13:53:55.1495469Z ##[section]Finishing: Criando nova APP
