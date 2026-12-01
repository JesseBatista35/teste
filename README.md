2026-12-01T13:43:08.7338442Z ##[debug]Evaluating condition for step: 'Verificando Status do Deployment'
2026-12-01T13:43:08.7338938Z ##[debug]Evaluating: succeeded()
2026-12-01T13:43:08.7339091Z ##[debug]Evaluating succeeded:
2026-12-01T13:43:08.7339358Z ##[debug]=> True
2026-12-01T13:43:08.7339573Z ##[debug]Result: True
2026-12-01T13:43:08.7339809Z ##[section]Starting: Verificando Status do Deployment
2026-12-01T13:43:08.7343410Z ==============================================================================
2026-12-01T13:43:08.7343489Z Task         : Bash
2026-12-01T13:43:08.7343530Z Description  : Run a Bash script on macOS, Linux, or Windows
2026-12-01T13:43:08.7343603Z Version      : 3.227.0
2026-12-01T13:43:08.7343646Z Author       : Microsoft Corporation
2026-12-01T13:43:08.7343695Z Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/utility/bash
2026-12-01T13:43:08.7343773Z ==============================================================================
2026-12-01T13:43:09.3941085Z ##[debug]Using node path: /opt/ads-agent/externals/node16/bin/node
2026-12-01T13:43:09.4747488Z ##[debug]agent.TempDirectory=/opt/ads-agent/_work/_temp
2026-12-01T13:43:09.4755920Z ##[debug]loading inputs and endpoints
2026-12-01T13:43:09.4759663Z ##[debug]loading INPUT_TARGETTYPE
2026-12-01T13:43:09.4768775Z ##[debug]loading INPUT_FILEPATH
2026-12-01T13:43:09.4769693Z ##[debug]loading INPUT_SCRIPT
2026-12-01T13:43:09.4770640Z ##[debug]loading INPUT_WORKINGDIRECTORY
2026-12-01T13:43:09.4771376Z ##[debug]loading INPUT_FAILONSTDERR
2026-12-01T13:43:09.4774517Z ##[debug]loading ENDPOINT_AUTH_SYSTEMVSSCONNECTION
2026-12-01T13:43:09.4775570Z ##[debug]loading ENDPOINT_AUTH_SCHEME_SYSTEMVSSCONNECTION
2026-12-01T13:43:09.4778052Z ##[debug]loading ENDPOINT_AUTH_PARAMETER_SYSTEMVSSCONNECTION_ACCESSTOKEN
2026-12-01T13:43:09.4784423Z ##[debug]loading SECRET_FORTIFY_PASS
2026-12-01T13:43:09.4787177Z ##[debug]loading SECRET_BT_CLIENT_SECRET
2026-12-01T13:43:09.4789988Z ##[debug]loading SECRET_ALOCAIP_SENHA
2026-12-01T13:43:09.4792573Z ##[debug]loading SECRET_PASSWORD_CGC
2026-12-01T13:43:09.4794970Z ##[debug]loading SECRET_OKD_TOKEN_KAFKA
2026-12-01T13:43:09.4797387Z ##[debug]loading SECRET_GRAYLOG_PASSWORD
2026-12-01T13:43:09.4798248Z ##[debug]loading SECRET_OKD_4_TOKEN
2026-12-01T13:43:09.4799069Z ##[debug]loading SECRET_TOKEN_CRQ
2026-12-01T13:43:09.4799763Z ##[debug]loading SECRET_BT_SECRETS_PATH
2026-12-01T13:43:09.4800414Z ##[debug]loading SECRET_KEYSTORE_PASSWORD
2026-12-01T13:43:09.4801066Z ##[debug]loading SECRET_FORTIFY_APITOKEN
2026-12-01T13:43:09.4802972Z ##[debug]loading SECRET_AZPAT
2026-12-01T13:43:09.4804007Z ##[debug]loading SECRET_OKD_TOKEN_REGISTRY
2026-12-01T13:43:09.4804752Z ##[debug]loading SECRET_DATASOURCE_PASSWORD
2026-12-01T13:43:09.4806697Z ##[debug]loaded 22
2026-12-01T13:43:09.4811740Z ##[debug]Agent.ProxyUrl=undefined
2026-12-01T13:43:09.4812208Z ##[debug]Agent.CAInfo=undefined
2026-12-01T13:43:09.4812756Z ##[debug]Agent.ClientCert=undefined
2026-12-01T13:43:09.4813306Z ##[debug]Agent.SkipCertValidation=True
2026-12-01T13:43:09.4828504Z ##[debug]check path : /opt/ads-agent/_work/_tasks/Bash_6c731c3c-3c68-459a-a5c9-bde6e6595b5b/3.227.0/task.json
2026-12-01T13:43:09.4830551Z ##[debug]adding resource file: /opt/ads-agent/_work/_tasks/Bash_6c731c3c-3c68-459a-a5c9-bde6e6595b5b/3.227.0/task.json
2026-12-01T13:43:09.4830930Z ##[debug]system.culture=en-US
2026-12-01T13:43:09.4842274Z ##[debug]failOnStderr=false
2026-12-01T13:43:09.4844566Z ##[debug]workingDirectory=/opt/ads-agent/_work/r16499/a
2026-12-01T13:43:09.4844956Z ##[debug]check path : /opt/ads-agent/_work/r16499/a
2026-12-01T13:43:09.4845212Z ##[debug]targetType=inline
2026-12-01T13:43:09.4846119Z ##[debug]bashEnvValue=undefined
2026-12-01T13:43:09.4847270Z ##[debug]script=if [[ -n "$SITE" && "$SITE" =~ (okd4|ocp|openshift|apl4) ]];
then
  app="sidis-internet-backend-des"
else
  app="sidis-internet-backend-des-esteiras"
fi

oc rollout status deploymentconfig/"$app"  --request-timeout=600 -n sidis-des
if [ "$?" -ne "0" ]; then
  echo "A aplicação não foi iniciada com sucesso!"
  echo "Os logs da aplicação estão disponíveis na próxima task: Logs da Aplicação"
  exit 1
fi
2026-12-01T13:43:09.4857909Z Generating script.
2026-12-01T13:43:09.4859704Z ##[debug]which 'bash'
2026-12-01T13:43:09.4865563Z ##[debug]found: '/bin/bash'
2026-12-01T13:43:09.4866108Z ##[debug]Agent.Version=3.225.2
2026-12-01T13:43:09.4866408Z ##[debug]agent.tempDirectory=/opt/ads-agent/_work/_temp
2026-12-01T13:43:09.4866661Z ##[debug]check path : /opt/ads-agent/_work/_temp
2026-12-01T13:43:09.4870760Z ========================== Starting Command Output ===========================
2026-12-01T13:43:09.4871992Z ##[debug]which '/bin/bash'
2026-12-01T13:43:09.4873853Z ##[debug]found: '/bin/bash'
2026-12-01T13:43:09.4874666Z ##[debug]/bin/bash arg: /opt/ads-agent/_work/_temp/826edbbf-8804-4ba1-a005-d5d363f0423f.sh
2026-12-01T13:43:09.4883051Z ##[debug]exec tool: /bin/bash
2026-12-01T13:43:09.4883283Z ##[debug]arguments:
2026-12-01T13:43:09.4883561Z ##[debug]   /opt/ads-agent/_work/_temp/826edbbf-8804-4ba1-a005-d5d363f0423f.sh
2026-12-01T13:43:09.4883979Z [command]/bin/bash /opt/ads-agent/_work/_temp/826edbbf-8804-4ba1-a005-d5d363f0423f.sh
2026-12-01T13:43:09.7480368Z Waiting for rollout to finish: 1 old replicas are pending termination...
2026-12-01T13:49:08.7396607Z ##[debug]Started cancellation of executing script
2026-12-01T13:49:08.7403223Z ##[debug]Exit code null received from tool '/bin/bash'
2026-12-01T13:49:16.2440813Z ##[error]The task has timed out.
2026-12-01T13:49:16.2441928Z ##[section]Finishing: Verificando Status do Deployment



2026-12-01T13:49:16.2503598Z ##[debug]Evaluating condition for step: 'Logs da Aplicação'
2026-12-01T13:49:16.2504327Z ##[debug]Evaluating: always()
2026-12-01T13:49:16.2504503Z ##[debug]Evaluating always:
2026-12-01T13:49:16.2505581Z ##[debug]=> True
2026-12-01T13:49:16.2505856Z ##[debug]Result: True
2026-12-01T13:49:16.2506094Z ##[section]Starting: Logs da Aplicação
2026-12-01T13:49:16.2509940Z ==============================================================================
2026-12-01T13:49:16.2510037Z Task         : Bash
2026-12-01T13:49:16.2510079Z Description  : Run a Bash script on macOS, Linux, or Windows
2026-12-01T13:49:16.2510149Z Version      : 3.227.0
2026-12-01T13:49:16.2510192Z Author       : Microsoft Corporation
2026-12-01T13:49:16.2510242Z Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/utility/bash
2026-12-01T13:49:16.2510322Z ==============================================================================
2026-12-01T13:49:17.1953560Z ##[debug]Using node path: /opt/ads-agent/externals/node16/bin/node
2026-12-01T13:49:17.2812878Z ##[debug]agent.TempDirectory=/opt/ads-agent/_work/_temp
2026-12-01T13:49:17.2821829Z ##[debug]loading inputs and endpoints
2026-12-01T13:49:17.2825102Z ##[debug]loading INPUT_TARGETTYPE
2026-12-01T13:49:17.2833709Z ##[debug]loading INPUT_FILEPATH
2026-12-01T13:49:17.2834859Z ##[debug]loading INPUT_SCRIPT
2026-12-01T13:49:17.2835871Z ##[debug]loading INPUT_WORKINGDIRECTORY
2026-12-01T13:49:17.2837262Z ##[debug]loading INPUT_FAILONSTDERR
2026-12-01T13:49:17.2839352Z ##[debug]loading ENDPOINT_AUTH_SYSTEMVSSCONNECTION
2026-12-01T13:49:17.2840324Z ##[debug]loading ENDPOINT_AUTH_SCHEME_SYSTEMVSSCONNECTION
2026-12-01T13:49:17.2842733Z ##[debug]loading ENDPOINT_AUTH_PARAMETER_SYSTEMVSSCONNECTION_ACCESSTOKEN
2026-12-01T13:49:17.2850037Z ##[debug]loading SECRET_FORTIFY_PASS
2026-12-01T13:49:17.2851707Z ##[debug]loading SECRET_BT_CLIENT_SECRET
2026-12-01T13:49:17.2854385Z ##[debug]loading SECRET_ALOCAIP_SENHA
2026-12-01T13:49:17.2856774Z ##[debug]loading SECRET_PASSWORD_CGC
2026-12-01T13:49:17.2859163Z ##[debug]loading SECRET_OKD_TOKEN_KAFKA
2026-12-01T13:49:17.2861506Z ##[debug]loading SECRET_GRAYLOG_PASSWORD
2026-12-01T13:49:17.2862401Z ##[debug]loading SECRET_OKD_4_TOKEN
2026-12-01T13:49:17.2863414Z ##[debug]loading SECRET_TOKEN_CRQ
2026-12-01T13:49:17.2864103Z ##[debug]loading SECRET_BT_SECRETS_PATH
2026-12-01T13:49:17.2864674Z ##[debug]loading SECRET_KEYSTORE_PASSWORD
2026-12-01T13:49:17.2865366Z ##[debug]loading SECRET_FORTIFY_APITOKEN
2026-12-01T13:49:17.2867438Z ##[debug]loading SECRET_AZPAT
2026-12-01T13:49:17.2868295Z ##[debug]loading SECRET_OKD_TOKEN_REGISTRY
2026-12-01T13:49:17.2868976Z ##[debug]loading SECRET_DATASOURCE_PASSWORD
2026-12-01T13:49:17.2871063Z ##[debug]loaded 22
2026-12-01T13:49:17.2876098Z ##[debug]Agent.ProxyUrl=undefined
2026-12-01T13:49:17.2876477Z ##[debug]Agent.CAInfo=undefined
2026-12-01T13:49:17.2876722Z ##[debug]Agent.ClientCert=undefined
2026-12-01T13:49:17.2876952Z ##[debug]Agent.SkipCertValidation=True
2026-12-01T13:49:17.2893470Z ##[debug]check path : /opt/ads-agent/_work/_tasks/Bash_6c731c3c-3c68-459a-a5c9-bde6e6595b5b/3.227.0/task.json
2026-12-01T13:49:17.2895781Z ##[debug]adding resource file: /opt/ads-agent/_work/_tasks/Bash_6c731c3c-3c68-459a-a5c9-bde6e6595b5b/3.227.0/task.json
2026-12-01T13:49:17.2896272Z ##[debug]system.culture=en-US
2026-12-01T13:49:17.2907109Z ##[debug]failOnStderr=false
2026-12-01T13:49:17.2908059Z ##[debug]workingDirectory=/opt/ads-agent/_work/r16499/a
2026-12-01T13:49:17.2909077Z ##[debug]check path : /opt/ads-agent/_work/r16499/a
2026-12-01T13:49:17.2909382Z ##[debug]targetType=inline
2026-12-01T13:49:17.2910502Z ##[debug]bashEnvValue=undefined
2026-12-01T13:49:17.2911757Z ##[debug]script=#!/bin/bash
set -o errexit
set -o pipefail
set -x

shopt -s expand_aliases

if [[ -n "$SITE" && "okd4_nprd" =~ "ocp" ]]
then
  app="sidis-internet-backend-des"

  arquivo="/usr/local/bin/oc-v4.13"
  if [ -e "$arquivo" ]; then 
    alias oc="$arquivo"
  fi
elif [[ -n "$SITE" && "$SITE" =~ (okd4|openshift|apl4) ]];
then
app="sidis-internet-backend-des"
else
  app="sidis-internet-backend-des-esteiras"
fi

oc version

last_pod=$(oc get pod -l name="$app" -n sidis-des -o jsonpath='{range .items[*]}{.metadata.name}{"\n"}' --sort-by=.metadata.creationTimestamp  | tac | grep -v '^$' | head -n1)

echo "Logs do POD: $last_pod"
oc logs $last_pod -c "$app" -n sidis-des
2026-12-01T13:49:17.2922448Z Generating script.
2026-12-01T13:49:17.2924480Z ##[debug]which 'bash'
2026-12-01T13:49:17.2930140Z ##[debug]found: '/bin/bash'
2026-12-01T13:49:17.2930926Z ##[debug]Agent.Version=3.225.2
2026-12-01T13:49:17.2931205Z ##[debug]agent.tempDirectory=/opt/ads-agent/_work/_temp
2026-12-01T13:49:17.2931457Z ##[debug]check path : /opt/ads-agent/_work/_temp
2026-12-01T13:49:17.2935809Z ========================== Starting Command Output ===========================
2026-12-01T13:49:17.2937112Z ##[debug]which '/bin/bash'
2026-12-01T13:49:17.2938766Z ##[debug]found: '/bin/bash'
2026-12-01T13:49:17.2939664Z ##[debug]/bin/bash arg: /opt/ads-agent/_work/_temp/c4ad43f0-d922-4de2-8b34-31754320d2be.sh
2026-12-01T13:49:17.2942078Z ##[debug]exec tool: /bin/bash
2026-12-01T13:49:17.2942321Z ##[debug]arguments:
2026-12-01T13:49:17.2942679Z ##[debug]   /opt/ads-agent/_work/_temp/c4ad43f0-d922-4de2-8b34-31754320d2be.sh
2026-12-01T13:49:17.2944706Z [command]/bin/bash /opt/ads-agent/_work/_temp/c4ad43f0-d922-4de2-8b34-31754320d2be.sh
2026-12-01T13:49:17.3017220Z + shopt -s expand_aliases
2026-12-01T13:49:17.3017753Z + [[ -n okd4_nprd ]]
2026-12-01T13:49:17.3017873Z + [[ okd4_nprd =~ ocp ]]
2026-12-01T13:49:17.3018689Z + [[ -n okd4_nprd ]]
2026-12-01T13:49:17.3018864Z + [[ okd4_nprd =~ (okd4|openshift|apl4) ]]
2026-12-01T13:49:17.3019067Z + app=sidis-internet-backend-des
2026-12-01T13:49:17.3019185Z + oc version
2026-12-01T13:49:17.4571490Z oc v3.11.0+0cbc58b
2026-12-01T13:49:17.4571677Z kubernetes v1.11.0+d4cacc0
2026-12-01T13:49:17.4571975Z features: Basic-Auth GSSAPI Kerberos SPNEGO
2026-12-01T13:49:17.4667606Z 
2026-12-01T13:49:17.4668177Z Server https://api.nprd.caixa:6443
2026-12-01T13:49:17.4668673Z kubernetes v1.25.0-2824+27e744f55d2e99-dirty
2026-12-01T13:49:17.4708899Z ++ oc get pod -l name=sidis-internet-backend-des -n sidis-des -o 'jsonpath={range .items[*]}{.metadata.name}{"\n"}' --sort-by=.metadata.creationTimestamp
2026-12-01T13:49:17.4709122Z ++ tac
2026-12-01T13:49:17.4710634Z ++ grep -v '^$'
2026-12-01T13:49:17.4710738Z ++ head -n1
2026-12-01T13:49:17.7534070Z + last_pod=sidis-internet-backend-des-337-65qgr
2026-12-01T13:49:17.7534380Z + echo 'Logs do POD: sidis-internet-backend-des-337-65qgr'
2026-12-01T13:49:17.7534613Z + oc logs sidis-internet-backend-des-337-65qgr -c sidis-internet-backend-des -n sidis-des
2026-12-01T13:49:17.7534824Z Logs do POD: sidis-internet-backend-des-337-65qgr
2026-12-01T13:49:18.1070260Z Error from server (BadRequest): container "sidis-internet-backend-des" in pod "sidis-internet-backend-des-337-65qgr" is waiting to start: PodInitializing
2026-12-01T13:49:18.1125568Z ##[debug]Exit code 1 received from tool '/bin/bash'
2026-12-01T13:49:18.1129465Z ##[debug]STDIO streams have closed for tool '/bin/bash'
2026-12-01T13:49:18.1138344Z ##[error]Bash exited with code '1'.
2026-12-01T13:49:18.1138708Z ##[debug]Processed: ##vso[task.issue type=error;]Bash exited with code '1'.
2026-12-01T13:49:18.1138995Z ##[debug]task result: Failed
2026-12-01T13:49:18.1140133Z ##[debug]Processed: ##vso[task.complete result=Failed;done=true;]
2026-12-01T13:49:18.1176607Z ##[section]Finishing: Logs da Aplicação

