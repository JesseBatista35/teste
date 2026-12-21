2026-12-21T15:53:55.9613346Z ##[debug]Evaluating condition for step: 'Logs da Aplicação'
2026-12-21T15:53:55.9614328Z ##[debug]Evaluating: always()
2026-12-21T15:53:55.9614489Z ##[debug]Evaluating always:
2026-12-21T15:53:55.9617926Z ##[debug]=> True
2026-12-21T15:53:55.9618284Z ##[debug]Result: True
2026-12-21T15:53:55.9618514Z ##[section]Starting: Logs da Aplicação
2026-12-21T15:53:55.9621778Z ==============================================================================
2026-12-21T15:53:55.9621864Z Task         : Bash
2026-12-21T15:53:55.9621913Z Description  : Run a Bash script on macOS, Linux, or Windows
2026-12-21T15:53:55.9621994Z Version      : 3.227.0
2026-12-21T15:53:55.9622042Z Author       : Microsoft Corporation
2026-12-21T15:53:55.9622109Z Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/utility/bash
2026-12-21T15:53:55.9622190Z ==============================================================================
2026-12-21T15:53:56.0054874Z ##[debug]Using node path: /opt/ads-agent/externals/node16/bin/node
2026-12-21T15:53:56.0789462Z ##[debug]agent.TempDirectory=/opt/ads-agent/_work/_temp
2026-12-21T15:53:56.0798119Z ##[debug]loading inputs and endpoints
2026-12-21T15:53:56.0801813Z ##[debug]loading INPUT_TARGETTYPE
2026-12-21T15:53:56.0810015Z ##[debug]loading INPUT_FILEPATH
2026-12-21T15:53:56.0810836Z ##[debug]loading INPUT_SCRIPT
2026-12-21T15:53:56.0811781Z ##[debug]loading INPUT_WORKINGDIRECTORY
2026-12-21T15:53:56.0812401Z ##[debug]loading INPUT_FAILONSTDERR
2026-12-21T15:53:56.0815004Z ##[debug]loading ENDPOINT_AUTH_SYSTEMVSSCONNECTION
2026-12-21T15:53:56.0816043Z ##[debug]loading ENDPOINT_AUTH_SCHEME_SYSTEMVSSCONNECTION
2026-12-21T15:53:56.0819291Z ##[debug]loading ENDPOINT_AUTH_PARAMETER_SYSTEMVSSCONNECTION_ACCESSTOKEN
2026-12-21T15:53:56.0825340Z ##[debug]loading SECRET_BT_SECRETS_PATH
2026-12-21T15:53:56.0828425Z ##[debug]loading SECRET_JDBC_USER_SECRET
2026-12-21T15:53:56.0831053Z ##[debug]loading SECRET_OKD_4_TOKEN
2026-12-21T15:53:56.0833526Z ##[debug]loading SECRET_TKN_KEYSERVICO_N
2026-12-21T15:53:56.0835861Z ##[debug]loading SECRET_FORTIFY_APITOKEN
2026-12-21T15:53:56.0838396Z ##[debug]loading SECRET_KEYSIPER_KID
2026-12-21T15:53:56.0839318Z ##[debug]loading SECRET_TKN_KEYSIPER_N
2026-12-21T15:53:56.0839942Z ##[debug]loading SECRET_TOKEN_CRQ
2026-12-21T15:53:56.0840732Z ##[debug]loading SECRET_TKN_KYSIPER_KID
2026-12-21T15:53:56.0841288Z ##[debug]loading SECRET_AZPAT
2026-12-21T15:53:56.0841892Z ##[debug]loading SECRET_TKN_KEYSERVICO_KID
2026-12-21T15:53:56.0843903Z ##[debug]loading SECRET_TKN_KEYCAIXATEM_KID
2026-12-21T15:53:56.0844782Z ##[debug]loading SECRET_SSO_CLIENT_SECRET_GDD2
2026-12-21T15:53:56.0845528Z ##[debug]loading SECRET_NORMAS_APIKEY
2026-12-21T15:53:56.0847743Z ##[debug]loading SECRET_FORTIFY_PASS
2026-12-21T15:53:56.0848286Z ##[debug]loading SECRET_ALOCAIP_SENHA
2026-12-21T15:53:56.0848974Z ##[debug]loading SECRET_TKN_KEYCAIXATEM_N
2026-12-21T15:53:56.0849513Z ##[debug]loading SECRET_GRAYLOG_PASSWORD
2026-12-21T15:53:56.0850129Z ##[debug]loading SECRET_OKD_TOKEN_REGISTRY
2026-12-21T15:53:56.0850671Z ##[debug]loading SECRET_SIICO_APIKEY
2026-12-21T15:53:56.0852583Z ##[debug]loading SECRET_PASSWORD_CGC
2026-12-21T15:53:56.0853371Z ##[debug]loading SECRET_DATAGRID_PASSWORD
2026-12-21T15:53:56.0853758Z ##[debug]loading SECRET_OKD_TOKEN_KAFKA
2026-12-21T15:53:56.0854575Z ##[debug]loaded 31
2026-12-21T15:53:56.0859871Z ##[debug]Agent.ProxyUrl=undefined
2026-12-21T15:53:56.0860571Z ##[debug]Agent.CAInfo=undefined
2026-12-21T15:53:56.0861054Z ##[debug]Agent.ClientCert=undefined
2026-12-21T15:53:56.0861481Z ##[debug]Agent.SkipCertValidation=True
2026-12-21T15:53:56.0874936Z ##[debug]check path : /opt/ads-agent/_work/_tasks/Bash_6c731c3c-3c68-459a-a5c9-bde6e6595b5b/3.227.0/task.json
2026-12-21T15:53:56.0877152Z ##[debug]adding resource file: /opt/ads-agent/_work/_tasks/Bash_6c731c3c-3c68-459a-a5c9-bde6e6595b5b/3.227.0/task.json
2026-12-21T15:53:56.0877627Z ##[debug]system.culture=en-US
2026-12-21T15:53:56.0888013Z ##[debug]failOnStderr=false
2026-12-21T15:53:56.0889074Z ##[debug]workingDirectory=/opt/ads-agent/_work/r18491/a
2026-12-21T15:53:56.0889935Z ##[debug]check path : /opt/ads-agent/_work/r18491/a
2026-12-21T15:53:56.0890336Z ##[debug]targetType=inline
2026-12-21T15:53:56.0890852Z ##[debug]bashEnvValue=undefined
2026-12-21T15:53:56.0891711Z ##[debug]script=#!/bin/bash
set -o errexit
set -o pipefail
set -x

shopt -s expand_aliases

if [[ -n "$SITE" && "okd4_nprd" =~ "ocp" ]]
then
  app="sigaq-api-gestao-documental-des"

  arquivo="/usr/local/bin/oc-v4.13"
  if [ -e "$arquivo" ]; then 
    alias oc="$arquivo"
  fi
elif [[ -n "$SITE" && "$SITE" =~ (okd4|openshift|apl4) ]];
then
app="sigaq-api-gestao-documental-des"
else
  app="sigaq-api-gestao-documental-des-esteiras"
fi

oc version

last_pod=$(oc get pod -l name="$app" -n sigaq-des -o jsonpath='{range .items[*]}{.metadata.name}{"\n"}' --sort-by=.metadata.creationTimestamp  | tac | grep -v '^$' | head -n1)

echo "Logs do POD: $last_pod"
oc logs $last_pod -c "$app" -n sigaq-des
2026-12-21T15:53:56.0900997Z Generating script.
2026-12-21T15:53:56.0902876Z ##[debug]which 'bash'
2026-12-21T15:53:56.0908400Z ##[debug]found: '/bin/bash'
2026-12-21T15:53:56.0908775Z ##[debug]Agent.Version=3.225.2
2026-12-21T15:53:56.0909248Z ##[debug]agent.tempDirectory=/opt/ads-agent/_work/_temp
2026-12-21T15:53:56.0909842Z ##[debug]check path : /opt/ads-agent/_work/_temp
2026-12-21T15:53:56.0913457Z ========================== Starting Command Output ===========================
2026-12-21T15:53:56.0914786Z ##[debug]which '/bin/bash'
2026-12-21T15:53:56.0916347Z ##[debug]found: '/bin/bash'
2026-12-21T15:53:56.0917126Z ##[debug]/bin/bash arg: /opt/ads-agent/_work/_temp/b8f27088-1b2f-4d97-af3f-bbdb48bc133b.sh
2026-12-21T15:53:56.0920304Z ##[debug]exec tool: /bin/bash
2026-12-21T15:53:56.0920781Z ##[debug]arguments:
2026-12-21T15:53:56.0921323Z ##[debug]   /opt/ads-agent/_work/_temp/b8f27088-1b2f-4d97-af3f-bbdb48bc133b.sh
2026-12-21T15:53:56.0922428Z [command]/bin/bash /opt/ads-agent/_work/_temp/b8f27088-1b2f-4d97-af3f-bbdb48bc133b.sh
2026-12-21T15:53:56.0990331Z + shopt -s expand_aliases
2026-12-21T15:53:56.0991949Z + [[ -n okd4_nprd ]]
2026-12-21T15:53:56.0992513Z + [[ okd4_nprd =~ ocp ]]
2026-12-21T15:53:56.0992801Z + [[ -n okd4_nprd ]]
2026-12-21T15:53:56.0992942Z + [[ okd4_nprd =~ (okd4|openshift|apl4) ]]
2026-12-21T15:53:56.0993126Z + app=sigaq-api-gestao-documental-des
2026-12-21T15:53:56.0993254Z + oc version
2026-12-21T15:53:56.2588030Z oc v3.11.0+0cbc58b
2026-12-21T15:53:56.2588260Z kubernetes v1.11.0+d4cacc0
2026-12-21T15:53:56.2588571Z features: Basic-Auth GSSAPI Kerberos SPNEGO
2026-12-21T15:53:56.2678390Z 
2026-12-21T15:53:56.2679154Z Server https://api.nprd.caixa:6443
2026-12-21T15:53:56.2679651Z kubernetes v1.25.0-2824+27e744f55d2e99-dirty
2026-12-21T15:53:56.2740546Z ++ oc get pod -l name=sigaq-api-gestao-documental-des -n sigaq-des -o 'jsonpath={range .items[*]}{.metadata.name}{"\n"}' --sort-by=.metadata.creationTimestamp
2026-12-21T15:53:56.2740863Z ++ tac
2026-12-21T15:53:56.2741018Z ++ grep -v '^$'
2026-12-21T15:53:56.2741132Z ++ head -n1
2026-12-21T15:53:56.5293091Z + last_pod=sigaq-api-gestao-documental-des-69-v2p8p
2026-12-21T15:53:56.5293452Z + echo 'Logs do POD: sigaq-api-gestao-documental-des-69-v2p8p'
2026-12-21T15:53:56.5293721Z + oc logs sigaq-api-gestao-documental-des-69-v2p8p -c sigaq-api-gestao-documental-des -n sigaq-des
2026-12-21T15:53:56.5293975Z Logs do POD: sigaq-api-gestao-documental-des-69-v2p8p
2026-12-21T15:53:56.9227620Z ---> Running application ...
2026-12-21T15:53:56.9228505Z [21/12/2026 12:51:59 WRN] Storing keys in a directory '/opt/app-root/.aspnet/DataProtection-Keys' that may not be persisted outside of the container. Protected data will be unavailable when container is destroyed. For more information go to https://aka.ms/aspnet/dataprotectionwarning
2026-12-21T15:53:56.9228965Z [21/12/2026 12:51:59 WRN] No XML encryptor configured. Key {c619b63c-710b-4b04-aec0-b3a386f24e16} may be persisted to storage in unencrypted form.
2026-12-21T15:53:56.9229290Z [21/12/2026 12:51:59 INF] Próxima atualização diária de unidades agendada para: 22/12/2026 00:00:00
2026-12-21T15:53:56.9230048Z [21/12/2026 12:51:59 INF] Próxima atualização diária de normas agendada para: 22/12/2026 00:00:00
2026-12-21T15:53:56.9230330Z [21/12/2026 12:51:59 INF] Próxima atualização diária de feriados agendada para: 22/12/2026 00:00:00
2026-12-21T15:53:56.9230728Z [21/12/2026 12:51:59 INF] Próxima limpeza de tipologias em rascunho agendada para: 22/12/2026 00:00:00
2026-12-21T15:53:56.9230934Z [21/12/2026 12:51:59 INF] Now listening on: http://[::]:8080
2026-12-21T15:53:56.9231107Z [21/12/2026 12:51:59 INF] Application started. Press Ctrl+C to shut down.
2026-12-21T15:53:56.9231269Z [21/12/2026 12:51:59 INF] Hosting environment: Production
2026-12-21T15:53:56.9231488Z [21/12/2026 12:51:59 INF] Content root path: /opt/app-root/app
2026-12-21T15:53:56.9231657Z [21/12/2026 12:53:50 INF] HTTP GET /healthz responded 200 in 212.2727 ms
2026-12-21T15:53:56.9231848Z [21/12/2026 12:53:50 INF] HTTP GET /livez responded 200 in 211.2676 ms
2026-12-21T15:53:56.9286597Z ##[debug]Exit code 0 received from tool '/bin/bash'
2026-12-21T15:53:56.9290400Z ##[debug]STDIO streams have closed for tool '/bin/bash'
2026-12-21T15:53:56.9296828Z ##[debug]task result: Succeeded
2026-12-21T15:53:56.9301485Z ##[debug]Processed: ##vso[task.complete result=Succeeded;done=true;]
2026-12-21T15:53:56.9335439Z ##[section]Finishing: Logs da Aplicação



passou me ajdua com texto para fechar a w.o
