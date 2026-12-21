2026-12-21T13:54:28.1360464Z ##[debug]Evaluating condition for step: 'Verificando Status do Deployment'
2026-12-21T13:54:28.1361020Z ##[debug]Evaluating: succeeded()
2026-12-21T13:54:28.1361222Z ##[debug]Evaluating succeeded:
2026-12-21T13:54:28.1361555Z ##[debug]=> True
2026-12-21T13:54:28.1361751Z ##[debug]Result: True
2026-12-21T13:54:28.1361945Z ##[section]Starting: Verificando Status do Deployment
2026-12-21T13:54:28.1365503Z ==============================================================================
2026-12-21T13:54:28.1365587Z Task         : Bash
2026-12-21T13:54:28.1365643Z Description  : Run a Bash script on macOS, Linux, or Windows
2026-12-21T13:54:28.1365715Z Version      : 3.227.0
2026-12-21T13:54:28.1365766Z Author       : Microsoft Corporation
2026-12-21T13:54:28.1365834Z Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/utility/bash
2026-12-21T13:54:28.1365919Z ==============================================================================
2026-12-21T13:54:28.1953876Z ##[debug]Using node path: /opt/ads-agent/externals/node16/bin/node
2026-12-21T13:54:28.2662943Z ##[debug]agent.TempDirectory=/opt/ads-agent/_work/_temp
2026-12-21T13:54:28.2670901Z ##[debug]loading inputs and endpoints
2026-12-21T13:54:28.2678431Z ##[debug]loading INPUT_TARGETTYPE
2026-12-21T13:54:28.2686065Z ##[debug]loading INPUT_FILEPATH
2026-12-21T13:54:28.2686741Z ##[debug]loading INPUT_SCRIPT
2026-12-21T13:54:28.2687893Z ##[debug]loading INPUT_WORKINGDIRECTORY
2026-12-21T13:54:28.2691346Z ##[debug]loading INPUT_FAILONSTDERR
2026-12-21T13:54:28.2691693Z ##[debug]loading ENDPOINT_AUTH_SYSTEMVSSCONNECTION
2026-12-21T13:54:28.2691998Z ##[debug]loading ENDPOINT_AUTH_SCHEME_SYSTEMVSSCONNECTION
2026-12-21T13:54:28.2692320Z ##[debug]loading ENDPOINT_AUTH_PARAMETER_SYSTEMVSSCONNECTION_ACCESSTOKEN
2026-12-21T13:54:28.2696989Z ##[debug]loading SECRET_GRAYLOG_PASSWORD
2026-12-21T13:54:28.2698405Z ##[debug]loading SECRET_TKN_KEYSERVICO_KID
2026-12-21T13:54:28.2700068Z ##[debug]loading SECRET_PASSWORD_CGC
2026-12-21T13:54:28.2701916Z ##[debug]loading SECRET_TKN_KEYSERVICO_N
2026-12-21T13:54:28.2703308Z ##[debug]loading SECRET_FORTIFY_PASS
2026-12-21T13:54:28.2704510Z ##[debug]loading SECRET_TKN_KYSIPER_KID
2026-12-21T13:54:28.2710393Z ##[debug]loading SECRET_TKN_KEYCAIXATEM_N
2026-12-21T13:54:28.2710737Z ##[debug]loading SECRET_BT_SECRETS_PATH
2026-12-21T13:54:28.2711020Z ##[debug]loading SECRET_OKD_TOKEN_KAFKA
2026-12-21T13:54:28.2711293Z ##[debug]loading SECRET_TKN_KEYCAIXATEM_KID
2026-12-21T13:54:28.2711564Z ##[debug]loading SECRET_TKN_KEYSIPER_N
2026-12-21T13:54:28.2711829Z ##[debug]loading SECRET_AZPAT
2026-12-21T13:54:28.2712091Z ##[debug]loading SECRET_KEYSIPER_KID
2026-12-21T13:54:28.2712355Z ##[debug]loading SECRET_DATAGRID_PASSWORD
2026-12-21T13:54:28.2712615Z ##[debug]loading SECRET_TOKEN_CRQ
2026-12-21T13:54:28.2712869Z ##[debug]loading SECRET_OKD_4_TOKEN
2026-12-21T13:54:28.2713141Z ##[debug]loading SECRET_OKD_TOKEN_REGISTRY
2026-12-21T13:54:28.2713412Z ##[debug]loading SECRET_ALOCAIP_SENHA
2026-12-21T13:54:28.2713674Z ##[debug]loading SECRET_FORTIFY_APITOKEN
2026-12-21T13:54:28.2713925Z ##[debug]loading SECRET_SIICO_APIKEY
2026-12-21T13:54:28.2714186Z ##[debug]loading SECRET_JDBC_USER_SECRET
2026-12-21T13:54:28.2714461Z ##[debug]loading SECRET_SSO_CLIENT_SECRET_GDD2
2026-12-21T13:54:28.2714734Z ##[debug]loading SECRET_NORMAS_APIKEY
2026-12-21T13:54:28.2715249Z ##[debug]loaded 31
2026-12-21T13:54:28.2719707Z ##[debug]Agent.ProxyUrl=undefined
2026-12-21T13:54:28.2720247Z ##[debug]Agent.CAInfo=undefined
2026-12-21T13:54:28.2725941Z ##[debug]Agent.ClientCert=undefined
2026-12-21T13:54:28.2726315Z ##[debug]Agent.SkipCertValidation=True
2026-12-21T13:54:28.2735093Z ##[debug]check path : /opt/ads-agent/_work/_tasks/Bash_6c731c3c-3c68-459a-a5c9-bde6e6595b5b/3.227.0/task.json
2026-12-21T13:54:28.2736755Z ##[debug]adding resource file: /opt/ads-agent/_work/_tasks/Bash_6c731c3c-3c68-459a-a5c9-bde6e6595b5b/3.227.0/task.json
2026-12-21T13:54:28.2737085Z ##[debug]system.culture=en-US
2026-12-21T13:54:28.2745302Z ##[debug]failOnStderr=false
2026-12-21T13:54:28.2745989Z ##[debug]workingDirectory=/opt/ads-agent/_work/r210/a
2026-12-21T13:54:28.2746293Z ##[debug]check path : /opt/ads-agent/_work/r210/a
2026-12-21T13:54:28.2746568Z ##[debug]targetType=inline
2026-12-21T13:54:28.2746829Z ##[debug]bashEnvValue=undefined
2026-12-21T13:54:28.2747447Z ##[debug]script=if [[ -n "$SITE" && "$SITE" =~ (okd4|ocp|openshift|apl4) ]];
then
  app="sigaq-api-gestao-documental-des"
else
  app="sigaq-api-gestao-documental-des-esteiras"
fi

oc rollout status deploymentconfig/"$app"  --request-timeout=600 -n sigaq-des
if [ "$?" -ne "0" ]; then
  echo "A aplicação não foi iniciada com sucesso!"
  echo "Os logs da aplicação estão disponíveis na próxima task: Logs da Aplicação"
  exit 1
fi
2026-12-21T13:54:28.2755916Z Generating script.
2026-12-21T13:54:28.2757836Z ##[debug]which 'bash'
2026-12-21T13:54:28.2763410Z ##[debug]found: '/usr/bin/bash'
2026-12-21T13:54:28.2767105Z ##[debug]Agent.Version=3.236.1
2026-12-21T13:54:28.2767395Z ##[debug]agent.tempDirectory=/opt/ads-agent/_work/_temp
2026-12-21T13:54:28.2767712Z ##[debug]check path : /opt/ads-agent/_work/_temp
2026-12-21T13:54:28.2770843Z ========================== Starting Command Output ===========================
2026-12-21T13:54:28.2771490Z ##[debug]which '/usr/bin/bash'
2026-12-21T13:54:28.2772501Z ##[debug]found: '/usr/bin/bash'
2026-12-21T13:54:28.2773082Z ##[debug]/usr/bin/bash arg: /opt/ads-agent/_work/_temp/7c12387c-70f1-4af5-b161-2a8ea10e0540.sh
2026-12-21T13:54:28.2775325Z ##[debug]exec tool: /usr/bin/bash
2026-12-21T13:54:28.2775590Z ##[debug]arguments:
2026-12-21T13:54:28.2775868Z ##[debug]   /opt/ads-agent/_work/_temp/7c12387c-70f1-4af5-b161-2a8ea10e0540.sh
2026-12-21T13:54:28.2777478Z [command]/usr/bin/bash /opt/ads-agent/_work/_temp/7c12387c-70f1-4af5-b161-2a8ea10e0540.sh
2026-12-21T13:54:28.3735809Z Waiting for rollout to finish: 0 out of 1 new replicas have been updated...
2026-12-21T13:54:30.1462969Z Waiting for rollout to finish: 0 out of 1 new replicas have been updated...
2026-12-21T13:54:30.9163783Z ##[debug]Agent environment resources - Disk: / Available 59664.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 15.26%
2026-12-21T13:54:35.9178704Z ##[debug]Agent environment resources - Disk: / Available 59661.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 13.80%
2026-12-21T13:54:40.9193716Z ##[debug]Agent environment resources - Disk: / Available 59661.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 12.58%
2026-12-21T13:54:45.9198376Z ##[debug]Agent environment resources - Disk: / Available 59661.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 11.58%
2026-12-21T13:54:50.9207430Z ##[debug]Agent environment resources - Disk: / Available 59661.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 10.73%
2026-12-21T13:54:55.9210580Z ##[debug]Agent environment resources - Disk: / Available 59661.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 9.99%
2026-12-21T13:55:00.9221937Z ##[debug]Agent environment resources - Disk: / Available 59645.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 9.36%
2026-12-21T13:55:05.9230946Z ##[debug]Agent environment resources - Disk: / Available 59629.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 8.80%
2026-12-21T13:55:10.9243552Z ##[debug]Agent environment resources - Disk: / Available 59629.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 8.32%
2026-12-21T13:55:15.9259164Z ##[debug]Agent environment resources - Disk: / Available 59629.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 7.87%
2026-12-21T13:55:20.9274353Z ##[debug]Agent environment resources - Disk: / Available 59629.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 7.49%
2026-12-21T13:55:25.9280377Z ##[debug]Agent environment resources - Disk: / Available 59628.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 7.12%
2026-12-21T13:55:30.9317293Z ##[debug]Agent environment resources - Disk: / Available 59628.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 6.80%
2026-12-21T13:55:35.9313535Z ##[debug]Agent environment resources - Disk: / Available 59629.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 6.49%
2026-12-21T13:55:40.9320291Z ##[debug]Agent environment resources - Disk: / Available 59621.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 6.23%
2026-12-21T13:55:45.9327672Z ##[debug]Agent environment resources - Disk: / Available 59621.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 6.00%
2026-12-21T13:55:50.9396531Z ##[debug]Agent environment resources - Disk: / Available 59621.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 5.77%
2026-12-21T13:55:55.9402518Z ##[debug]Agent environment resources - Disk: / Available 59621.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 5.56%
2026-12-21T13:56:00.9550454Z ##[debug]Agent environment resources - Disk: / Available 59621.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 5.36%
2026-12-21T13:56:05.9564535Z ##[debug]Agent environment resources - Disk: / Available 59621.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 5.18%
2026-12-21T13:56:10.9575639Z ##[debug]Agent environment resources - Disk: / Available 59621.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 5.01%
2026-12-21T13:56:15.9583933Z ##[debug]Agent environment resources - Disk: / Available 59621.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 4.86%
2026-12-21T13:56:20.9595711Z ##[debug]Agent environment resources - Disk: / Available 59621.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 4.71%
2026-12-21T13:56:25.9606006Z ##[debug]Agent environment resources - Disk: / Available 59621.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 4.57%
2026-12-21T13:56:30.9610580Z ##[debug]Agent environment resources - Disk: / Available 59621.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 4.44%
2026-12-21T13:56:35.9624131Z ##[debug]Agent environment resources - Disk: / Available 59621.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 4.32%
2026-12-21T13:56:40.9617136Z ##[debug]Agent environment resources - Disk: / Available 59613.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 4.20%
2026-12-21T13:56:45.9623143Z ##[debug]Agent environment resources - Disk: / Available 59613.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 4.09%
2026-12-21T13:56:50.9627214Z ##[debug]Agent environment resources - Disk: / Available 59613.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 3.98%
2026-12-21T13:56:55.9631713Z ##[debug]Agent environment resources - Disk: / Available 59613.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 3.88%
2026-12-21T13:57:00.9647832Z ##[debug]Agent environment resources - Disk: / Available 59613.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 3.79%
2026-12-21T13:57:05.9646249Z ##[debug]Agent environment resources - Disk: / Available 59613.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 3.70%
2026-12-21T13:57:10.9653690Z ##[debug]Agent environment resources - Disk: / Available 59613.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 3.61%
2026-12-21T13:57:15.9657954Z ##[debug]Agent environment resources - Disk: / Available 59613.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 3.53%
2026-12-21T13:57:20.9662923Z ##[debug]Agent environment resources - Disk: / Available 59613.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 3.46%
2026-12-21T13:57:25.9674652Z ##[debug]Agent environment resources - Disk: / Available 59613.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 3.38%
2026-12-21T13:57:30.9678622Z ##[debug]Agent environment resources - Disk: / Available 59613.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 3.31%
2026-12-21T13:57:35.9677672Z ##[debug]Agent environment resources - Disk: / Available 59613.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 3.24%
2026-12-21T13:57:40.9682730Z ##[debug]Agent environment resources - Disk: / Available 59733.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 3.18%
2026-12-21T13:57:45.9689036Z ##[debug]Agent environment resources - Disk: / Available 59733.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 3.12%
2026-12-21T13:57:50.9682377Z ##[debug]Agent environment resources - Disk: / Available 59733.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 3.06%
2026-12-21T13:57:55.9687388Z ##[debug]Agent environment resources - Disk: / Available 59733.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 3.01%
2026-12-21T13:58:00.9693316Z ##[debug]Agent environment resources - Disk: / Available 59733.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.95%
2026-12-21T13:58:05.9706822Z ##[debug]Agent environment resources - Disk: / Available 59725.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.90%
2026-12-21T13:58:10.9723037Z ##[debug]Agent environment resources - Disk: / Available 59725.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.85%
2026-12-21T13:58:15.9730361Z ##[debug]Agent environment resources - Disk: / Available 59725.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.79%
2026-12-21T13:58:20.9737355Z ##[debug]Agent environment resources - Disk: / Available 59725.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.75%
2026-12-21T13:58:25.9795708Z ##[debug]Agent environment resources - Disk: / Available 59725.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.70%
2026-12-21T13:58:30.9815809Z ##[debug]Agent environment resources - Disk: / Available 59725.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.66%
2026-12-21T13:58:35.9821223Z ##[debug]Agent environment resources - Disk: / Available 59725.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.62%
2026-12-21T13:58:40.9827567Z ##[debug]Agent environment resources - Disk: / Available 59717.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.58%
2026-12-21T13:58:45.9835441Z ##[debug]Agent environment resources - Disk: / Available 59729.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.54%
2026-12-21T13:58:50.9840968Z ##[debug]Agent environment resources - Disk: / Available 59729.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.50%
2026-12-21T13:58:55.9849952Z ##[debug]Agent environment resources - Disk: / Available 59728.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.46%
2026-12-21T13:59:00.9853069Z ##[debug]Agent environment resources - Disk: / Available 59729.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.42%
2026-12-21T13:59:05.9856800Z ##[debug]Agent environment resources - Disk: / Available 59728.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.39%
2026-12-21T13:59:10.9865076Z ##[debug]Agent environment resources - Disk: / Available 59729.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.36%
2026-12-21T13:59:15.9866945Z ##[debug]Agent environment resources - Disk: / Available 59729.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.32%
2026-12-21T13:59:20.9884120Z ##[debug]Agent environment resources - Disk: / Available 59728.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.29%
2026-12-21T13:59:25.9891601Z ##[debug]Agent environment resources - Disk: / Available 59728.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.26%
2026-12-21T13:59:30.9900214Z ##[debug]Agent environment resources - Disk: / Available 59728.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.23%
2026-12-21T13:59:35.9911579Z ##[debug]Agent environment resources - Disk: / Available 59728.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.20%
2026-12-21T13:59:40.9918452Z ##[debug]Agent environment resources - Disk: / Available 59720.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.17%
2026-12-21T13:59:45.9917094Z ##[debug]Agent environment resources - Disk: / Available 59720.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.14%
2026-12-21T13:59:50.9916666Z ##[debug]Agent environment resources - Disk: / Available 59720.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.12%
2026-12-21T13:59:55.9925593Z ##[debug]Agent environment resources - Disk: / Available 59720.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.09%
2026-12-21T14:00:00.9936844Z ##[debug]Agent environment resources - Disk: / Available 59720.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.07%
2026-12-21T14:00:05.9945440Z ##[debug]Agent environment resources - Disk: / Available 59720.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.04%
2026-12-21T14:00:10.9945972Z ##[debug]Agent environment resources - Disk: / Available 59720.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.02%
2026-12-21T14:00:15.9953698Z ##[debug]Agent environment resources - Disk: / Available 59720.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.00%
2026-12-21T14:00:20.9957315Z ##[debug]Agent environment resources - Disk: / Available 59711.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 1.97%
2026-12-21T14:00:25.9964856Z ##[debug]Agent environment resources - Disk: / Available 59711.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 1.95%
2026-12-21T14:00:28.1430426Z ##[debug]Started cancellation of executing script
2026-12-21T14:00:28.1439701Z ##[debug]Exit code null received from tool '/usr/bin/bash'
2026-12-21T14:00:35.6518775Z ##[error]The task has timed out.
2026-12-21T14:00:35.6519952Z ##[section]Finishing: Verificando Status do Deployment




quebrou aqui agora
