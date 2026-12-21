2026-12-21T13:44:43.0094963Z ##[debug]Evaluating condition for step: 'Criando nova APP'
2026-12-21T13:44:43.0095938Z ##[debug]Evaluating: succeeded()
2026-12-21T13:44:43.0096217Z ##[debug]Evaluating succeeded:
2026-12-21T13:44:43.0096771Z ##[debug]=> True
2026-12-21T13:44:43.0097187Z ##[debug]Result: True
2026-12-21T13:44:43.0097527Z ##[section]Starting: Criando nova APP
2026-12-21T13:44:43.0102540Z ==============================================================================
2026-12-21T13:44:43.0102633Z Task         : Bash
2026-12-21T13:44:43.0102701Z Description  : Run a Bash script on macOS, Linux, or Windows
2026-12-21T13:44:43.0102772Z Version      : 3.227.0
2026-12-21T13:44:43.0102820Z Author       : Microsoft Corporation
2026-12-21T13:44:43.0102895Z Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/utility/bash
2026-12-21T13:44:43.0102980Z ==============================================================================
2026-12-21T13:44:43.0696892Z ##[debug]Using node path: /opt/ads-agent/externals/node16/bin/node
2026-12-21T13:44:43.1555743Z ##[debug]agent.TempDirectory=/opt/ads-agent/_work/_temp
2026-12-21T13:44:43.1565820Z ##[debug]loading inputs and endpoints
2026-12-21T13:44:43.1570529Z ##[debug]loading INPUT_TARGETTYPE
2026-12-21T13:44:43.1579465Z ##[debug]loading INPUT_FILEPATH
2026-12-21T13:44:43.1580696Z ##[debug]loading INPUT_SCRIPT
2026-12-21T13:44:43.1581689Z ##[debug]loading INPUT_WORKINGDIRECTORY
2026-12-21T13:44:43.1582287Z ##[debug]loading INPUT_FAILONSTDERR
2026-12-21T13:44:43.1585840Z ##[debug]loading ENDPOINT_AUTH_SYSTEMVSSCONNECTION
2026-12-21T13:44:43.1586399Z ##[debug]loading ENDPOINT_AUTH_SCHEME_SYSTEMVSSCONNECTION
2026-12-21T13:44:43.1589156Z ##[debug]loading ENDPOINT_AUTH_PARAMETER_SYSTEMVSSCONNECTION_ACCESSTOKEN
2026-12-21T13:44:43.1595869Z ##[debug]loading SECRET_FORTIFY_APITOKEN
2026-12-21T13:44:43.1599130Z ##[debug]loading SECRET_AZPAT
2026-12-21T13:44:43.1602059Z ##[debug]loading SECRET_TKN_KEYCAIXATEM_N
2026-12-21T13:44:43.1604916Z ##[debug]loading SECRET_OKD_TOKEN_KAFKA
2026-12-21T13:44:43.1607501Z ##[debug]loading SECRET_NORMAS_APIKEY
2026-12-21T13:44:43.1610554Z ##[debug]loading SECRET_TKN_KEYSERVICO_KID
2026-12-21T13:44:43.1611940Z ##[debug]loading SECRET_OKD_TOKEN_REGISTRY
2026-12-21T13:44:43.1612537Z ##[debug]loading SECRET_KEYSIPER_KID
2026-12-21T13:44:43.1613369Z ##[debug]loading SECRET_PASSWORD_CGC
2026-12-21T13:44:43.1613895Z ##[debug]loading SECRET_JDBC_USER_SECRET
2026-12-21T13:44:43.1614836Z ##[debug]loading SECRET_OKD_4_TOKEN
2026-12-21T13:44:43.1617387Z ##[debug]loading SECRET_TKN_KEYSERVICO_N
2026-12-21T13:44:43.1618779Z ##[debug]loading SECRET_SIICO_APIKEY
2026-12-21T13:44:43.1619406Z ##[debug]loading SECRET_ALOCAIP_SENHA
2026-12-21T13:44:43.1621914Z ##[debug]loading SECRET_FORTIFY_PASS
2026-12-21T13:44:43.1622374Z ##[debug]loading SECRET_DATAGRID_PASSWORD
2026-12-21T13:44:43.1623062Z ##[debug]loading SECRET_TKN_KEYCAIXATEM_KID
2026-12-21T13:44:43.1623638Z ##[debug]loading SECRET_TOKEN_CRQ
2026-12-21T13:44:43.1624330Z ##[debug]loading SECRET_BT_SECRETS_PATH
2026-12-21T13:44:43.1624923Z ##[debug]loading SECRET_TKN_KYSIPER_KID
2026-12-21T13:44:43.1627118Z ##[debug]loading SECRET_TKN_KEYSIPER_N
2026-12-21T13:44:43.1628231Z ##[debug]loading SECRET_GRAYLOG_PASSWORD
2026-12-21T13:44:43.1628706Z ##[debug]loading SECRET_SSO_CLIENT_SECRET_GDD2
2026-12-21T13:44:43.1629399Z ##[debug]loaded 31
2026-12-21T13:44:43.1635508Z ##[debug]Agent.ProxyUrl=undefined
2026-12-21T13:44:43.1636160Z ##[debug]Agent.CAInfo=undefined
2026-12-21T13:44:43.1636516Z ##[debug]Agent.ClientCert=undefined
2026-12-21T13:44:43.1636785Z ##[debug]Agent.SkipCertValidation=True
2026-12-21T13:44:43.1655230Z ##[debug]check path : /opt/ads-agent/_work/_tasks/Bash_6c731c3c-3c68-459a-a5c9-bde6e6595b5b/3.227.0/task.json
2026-12-21T13:44:43.1657857Z ##[debug]adding resource file: /opt/ads-agent/_work/_tasks/Bash_6c731c3c-3c68-459a-a5c9-bde6e6595b5b/3.227.0/task.json
2026-12-21T13:44:43.1658159Z ##[debug]system.culture=en-US
2026-12-21T13:44:43.1671114Z ##[debug]failOnStderr=false
2026-12-21T13:44:43.1671464Z ##[debug]workingDirectory=/opt/ads-agent/_work/r12827/a
2026-12-21T13:44:43.1672418Z ##[debug]check path : /opt/ads-agent/_work/r12827/a
2026-12-21T13:44:43.1672716Z ##[debug]targetType=inline
2026-12-21T13:44:43.1672981Z ##[debug]bashEnvValue=undefined
2026-12-21T13:44:43.1676540Z ##[debug]script=#!/bin/bash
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
is_app_created=`oc get svc,$(KIND_DEPLOY),is,route -l app="$_app" -o=jsonpath='{range .items[*]}{.metadata.name}{"\n"}' -n sigaq-des | wc -l`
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
 if [[ $(KIND_DEPLOY) == deployment ]]
then 
  is_paused=`oc get $(KIND_DEPLOY)/"$_app" -o=jsonpath='{.spec.paused}' -n sigaq-des`
  if [[ $is_paused != "true" ]]
    then 
      oc rollout pause $(KIND_DEPLOY)/"$_app" -n sigaq-des
  fi
fi
oc patch  $(KIND_DEPLOY) "$_app" -p '{"metadata":{ "labels":{"CGC_DES":"7390","CGC_OPS":"7259"}},"spec": {"template": {"metadata": {"labels": {"CGC_DES":"7390","CGC_OPS":"7259"}}}}}' -n sigaq-des
oc adm policy add-scc-to-group anyuid system:serviceaccounts:sigaq-des
echo "##vso[task.setvariable variable=is_new_app;]$is_new_app"
echo "##vso[task.setvariable variable=resource_app;]$_app"
2026-12-21T13:44:43.1685087Z Generating script.
2026-12-21T13:44:43.1686765Z ##[debug]which 'bash'
2026-12-21T13:44:43.1693759Z ##[debug]found: '/bin/bash'
2026-12-21T13:44:43.1694086Z ##[debug]Agent.Version=3.225.2
2026-12-21T13:44:43.1694386Z ##[debug]agent.tempDirectory=/opt/ads-agent/_work/_temp
2026-12-21T13:44:43.1694668Z ##[debug]check path : /opt/ads-agent/_work/_temp
2026-12-21T13:44:43.1700035Z ========================== Starting Command Output ===========================
2026-12-21T13:44:43.1701075Z ##[debug]which '/bin/bash'
2026-12-21T13:44:43.1703600Z ##[debug]found: '/bin/bash'
2026-12-21T13:44:43.1704103Z ##[debug]/bin/bash arg: /opt/ads-agent/_work/_temp/4e6b516b-96ed-4e6f-a372-b2fdb4731b74.sh
2026-12-21T13:44:43.1706334Z ##[debug]exec tool: /bin/bash
2026-12-21T13:44:43.1706673Z ##[debug]arguments:
2026-12-21T13:44:43.1707196Z ##[debug]   /opt/ads-agent/_work/_temp/4e6b516b-96ed-4e6f-a372-b2fdb4731b74.sh
2026-12-21T13:44:43.1708732Z [command]/bin/bash /opt/ads-agent/_work/_temp/4e6b516b-96ed-4e6f-a372-b2fdb4731b74.sh
2026-12-21T13:44:43.1933758Z OKD4 NPRD - des, tqs ou hmp
2026-12-21T13:44:43.3782481Z oc v3.11.0+0cbc58b
2026-12-21T13:44:43.3782725Z kubernetes v1.11.0+d4cacc0
2026-12-21T13:44:43.3783149Z features: Basic-Auth GSSAPI Kerberos SPNEGO
2026-12-21T13:44:43.3893453Z 
2026-12-21T13:44:43.3894658Z Server https://api.nprd.caixa:6443
2026-12-21T13:44:43.3895194Z kubernetes v1.25.0-2824+27e744f55d2e99-dirty
2026-12-21T13:44:43.3955731Z /opt/ads-agent/_work/_temp/4e6b516b-96ed-4e6f-a372-b2fdb4731b74.sh: line 74: KIND_DEPLOY: comando não encontrado
2026-12-21T13:44:45.0396410Z error: the server doesn't have a resource type ""
2026-12-21T13:44:45.0453942Z ##[debug]Exit code 1 received from tool '/bin/bash'
2026-12-21T13:44:45.0456184Z ##[debug]STDIO streams have closed for tool '/bin/bash'
2026-12-21T13:44:45.0463822Z ##[error]Bash exited with code '1'.
2026-12-21T13:44:45.0464286Z ##[debug]Processed: ##vso[task.issue type=error;]Bash exited with code '1'.
2026-12-21T13:44:45.0464611Z ##[debug]task result: Failed
2026-12-21T13:44:45.0465941Z ##[debug]Processed: ##vso[task.complete result=Failed;done=true;]
2026-12-21T13:44:45.0498512Z ##[section]Finishing: Criando nova APP
