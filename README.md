SIIFX_DES/apikey_siifx_intranet,SIIFX_DES/sifxds01_oracle,SIIFX_DES/cli-ser-ifx_sso_intra,SIIFX_DES/siifx_api,SIIFX_DES/SIFXDS04_DATAGRID,SIIFX_DES/sifxdb02_hsm


SIIFX_DES/apikey_siifx_intranet,SIIFX_DES/sifxds01_oracle,SIIFX_DES/cli-ser-ifx_sso_intra,SIIFX_DES/siifx_api,SIIFX_DES/SIFXDS04_DATAGRID,SIIFX_DES/sifxdb02_hsm



<img width="1465" height="782" alt="image" src="https://github.com/user-attachments/assets/17a03938-d814-49e2-827d-96dbd7bc3085" />


estamos com lucas na sala e la nao ta chegando


2026-12-21T17:25:19.8752988Z ##[debug]Evaluating condition for step: 'Verificando Status do Deployment'
2026-12-21T17:25:19.8753503Z ##[debug]Evaluating: succeeded()
2026-12-21T17:25:19.8753686Z ##[debug]Evaluating succeeded:
2026-12-21T17:25:19.8754007Z ##[debug]=> True
2026-12-21T17:25:19.8754196Z ##[debug]Result: True
2026-12-21T17:25:19.8754392Z ##[section]Starting: Verificando Status do Deployment
2026-12-21T17:25:19.8757746Z ==============================================================================
2026-12-21T17:25:19.8757859Z Task         : Bash
2026-12-21T17:25:19.8757904Z Description  : Run a Bash script on macOS, Linux, or Windows
2026-12-21T17:25:19.8757971Z Version      : 3.227.0
2026-12-21T17:25:19.8758047Z Author       : Microsoft Corporation
2026-12-21T17:25:19.8758103Z Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/utility/bash
2026-12-21T17:25:19.8758179Z ==============================================================================
2026-12-21T17:25:19.9426468Z ##[debug]Using node path: /opt/ads-agent/externals/node16/bin/node
2026-12-21T17:25:20.0116031Z ##[debug]agent.TempDirectory=/opt/ads-agent/_work/_temp
2026-12-21T17:25:20.0123139Z ##[debug]loading inputs and endpoints
2026-12-21T17:25:20.0130778Z ##[debug]loading INPUT_TARGETTYPE
2026-12-21T17:25:20.0138321Z ##[debug]loading INPUT_FILEPATH
2026-12-21T17:25:20.0139410Z ##[debug]loading INPUT_SCRIPT
2026-12-21T17:25:20.0140262Z ##[debug]loading INPUT_WORKINGDIRECTORY
2026-12-21T17:25:20.0140844Z ##[debug]loading INPUT_FAILONSTDERR
2026-12-21T17:25:20.0141714Z ##[debug]loading ENDPOINT_AUTH_SYSTEMVSSCONNECTION
2026-12-21T17:25:20.0142300Z ##[debug]loading ENDPOINT_AUTH_SCHEME_SYSTEMVSSCONNECTION
2026-12-21T17:25:20.0144284Z ##[debug]loading ENDPOINT_AUTH_PARAMETER_SYSTEMVSSCONNECTION_ACCESSTOKEN
2026-12-21T17:25:20.0150079Z ##[debug]loading SECRET_PASSWORD_CGC
2026-12-21T17:25:20.0151929Z ##[debug]loading SECRET_FORTIFY_PASS
2026-12-21T17:25:20.0153518Z ##[debug]loading SECRET__ENV_SMTP_USERNAME
2026-12-21T17:25:20.0155400Z ##[debug]loading SECRET_OKD_TOKEN_REGISTRY
2026-12-21T17:25:20.0157374Z ##[debug]loading SECRET_TOKEN_CRQ
2026-12-21T17:25:20.0158785Z ##[debug]loading SECRET_BT_CLIENT_SECRET
2026-12-21T17:25:20.0159605Z ##[debug]loading SECRET_PASS_ORACLE
2026-12-21T17:25:20.0160238Z ##[debug]loading SECRET_PW_ALOCAIP
2026-12-21T17:25:20.0160869Z ##[debug]loading SECRET_FORTIFY_APITOKEN
2026-12-21T17:25:20.0161454Z ##[debug]loading SECRET_AZPAT
2026-12-21T17:25:20.0162055Z ##[debug]loading SECRET_OKD_4_TOKEN
2026-12-21T17:25:20.0162631Z ##[debug]loading SECRET_BT_SECRETS_PATH
2026-12-21T17:25:20.0164079Z ##[debug]loading SECRET_OKD_TOKEN_KAFKA
2026-12-21T17:25:20.0164657Z ##[debug]loading SECRET_PW_ISILON
2026-12-21T17:25:20.0165659Z ##[debug]loading SECRET_CLI_SER_SCRT
2026-12-21T17:25:20.0165926Z ##[debug]loading SECRET_GRAYLOG_PASSWORD
2026-12-21T17:25:20.0167004Z ##[debug]loading SECRET_ALOCAIP_SENHA
2026-12-21T17:25:20.0167680Z ##[debug]loaded 25
2026-12-21T17:25:20.0172625Z ##[debug]Agent.ProxyUrl=undefined
2026-12-21T17:25:20.0172916Z ##[debug]Agent.CAInfo=undefined
2026-12-21T17:25:20.0173181Z ##[debug]Agent.ClientCert=undefined
2026-12-21T17:25:20.0173471Z ##[debug]Agent.SkipCertValidation=True
2026-12-21T17:25:20.0187364Z ##[debug]check path : /opt/ads-agent/_work/_tasks/Bash_6c731c3c-3c68-459a-a5c9-bde6e6595b5b/3.227.0/task.json
2026-12-21T17:25:20.0189350Z ##[debug]adding resource file: /opt/ads-agent/_work/_tasks/Bash_6c731c3c-3c68-459a-a5c9-bde6e6595b5b/3.227.0/task.json
2026-12-21T17:25:20.0189685Z ##[debug]system.culture=en-US
2026-12-21T17:25:20.0199089Z ##[debug]failOnStderr=false
2026-12-21T17:25:20.0199818Z ##[debug]workingDirectory=/opt/ads-agent/_work/r96/a
2026-12-21T17:25:20.0200097Z ##[debug]check path : /opt/ads-agent/_work/r96/a
2026-12-21T17:25:20.0200699Z ##[debug]targetType=inline
2026-12-21T17:25:20.0200983Z ##[debug]bashEnvValue=undefined
2026-12-21T17:25:20.0201490Z ##[debug]script=if [[ -n "$SITE" && "$SITE" =~ (okd4|ocp|openshift|apl4) ]];
then
  app="siifx-api-aplicacao-des"
else
  app="siifx-api-aplicacao-des-esteiras"
fi

oc rollout status deploymentconfig/"$app"  --request-timeout=600 -n siifx-des
if [ "$?" -ne "0" ]; then
  echo "A aplicação não foi iniciada com sucesso!"
  echo "Os logs da aplicação estão disponíveis na próxima task: Logs da Aplicação"
  exit 1
fi
2026-12-21T17:25:20.0209756Z Generating script.
2026-12-21T17:25:20.0211704Z ##[debug]which 'bash'
2026-12-21T17:25:20.0218432Z ##[debug]found: '/usr/bin/bash'
2026-12-21T17:25:20.0219107Z ##[debug]Agent.Version=3.236.1
2026-12-21T17:25:20.0219403Z ##[debug]agent.tempDirectory=/opt/ads-agent/_work/_temp
2026-12-21T17:25:20.0219682Z ##[debug]check path : /opt/ads-agent/_work/_temp
2026-12-21T17:25:20.0221842Z ========================== Starting Command Output ===========================
2026-12-21T17:25:20.0222975Z ##[debug]which '/usr/bin/bash'
2026-12-21T17:25:20.0223956Z ##[debug]found: '/usr/bin/bash'
2026-12-21T17:25:20.0224604Z ##[debug]/usr/bin/bash arg: /opt/ads-agent/_work/_temp/bf51e953-b3a1-4751-bab1-b006beeb9215.sh
2026-12-21T17:25:20.0227151Z ##[debug]exec tool: /usr/bin/bash
2026-12-21T17:25:20.0227411Z ##[debug]arguments:
2026-12-21T17:25:20.0227718Z ##[debug]   /opt/ads-agent/_work/_temp/bf51e953-b3a1-4751-bab1-b006beeb9215.sh
2026-12-21T17:25:20.0229346Z [command]/usr/bin/bash /opt/ads-agent/_work/_temp/bf51e953-b3a1-4751-bab1-b006beeb9215.sh
2026-12-21T17:25:20.1066052Z Waiting for rollout to finish: 0 out of 2 new replicas have been updated...
2026-12-21T17:25:20.7635308Z Waiting for rollout to finish: 0 out of 2 new replicas have been updated...
2026-12-21T17:25:20.8334248Z Waiting for rollout to finish: 0 out of 2 new replicas have been updated...
2026-12-21T17:25:22.8011102Z Waiting for rollout to finish: 0 out of 2 new replicas have been updated...
2026-12-21T17:25:22.9187015Z Waiting for rollout to finish: 1 out of 2 new replicas have been updated...
2026-12-21T17:25:24.1968419Z ##[debug]Agent environment resources - Disk: / Available 70581.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 14.32%
2026-12-21T17:25:29.1981148Z ##[debug]Agent environment resources - Disk: / Available 70582.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 13.07%
2026-12-21T17:25:34.1991156Z ##[debug]Agent environment resources - Disk: / Available 70577.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 12.01%
2026-12-21T17:25:39.1989460Z ##[debug]Agent environment resources - Disk: / Available 70577.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 11.13%
2026-12-21T17:25:44.2000113Z ##[debug]Agent environment resources - Disk: / Available 70577.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 10.36%
2026-12-21T17:25:49.2009025Z ##[debug]Agent environment resources - Disk: / Available 70577.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 9.69%
2026-12-21T17:25:54.2022701Z ##[debug]Agent environment resources - Disk: / Available 70577.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 9.11%
2026-12-21T17:25:59.2025672Z ##[debug]Agent environment resources - Disk: / Available 70561.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 8.60%
2026-12-21T17:26:04.2032358Z ##[debug]Agent environment resources - Disk: / Available 70561.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 8.14%
2026-12-21T17:26:09.2038406Z ##[debug]Agent environment resources - Disk: / Available 70561.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 7.74%
2026-12-21T17:26:14.2050062Z ##[debug]Agent environment resources - Disk: / Available 70561.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 7.36%
2026-12-21T17:26:14.3358763Z Waiting for rollout to finish: 0 out of 2 new replicas have been updated...
2026-12-21T17:26:14.4044669Z Waiting for rollout to finish: 1 out of 2 new replicas have been updated...
2026-12-21T17:26:19.2070152Z ##[debug]Agent environment resources - Disk: / Available 70561.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 7.03%
2026-12-21T17:26:24.2082242Z ##[debug]Agent environment resources - Disk: / Available 70561.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 6.73%
2026-12-21T17:26:27.6785471Z Waiting for rollout to finish: 0 out of 2 new replicas have been updated...
2026-12-21T17:26:27.6943224Z Waiting for rollout to finish: 1 out of 2 new replicas have been updated...
2026-12-21T17:26:29.2092406Z ##[debug]Agent environment resources - Disk: / Available 70553.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 6.45%
2026-12-21T17:26:34.2094847Z ##[debug]Agent environment resources - Disk: / Available 70553.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 6.19%
2026-12-21T17:26:39.2102786Z ##[debug]Agent environment resources - Disk: / Available 70553.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 5.96%
2026-12-21T17:26:44.2112549Z ##[debug]Agent environment resources - Disk: / Available 70553.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 5.74%
2026-12-21T17:26:49.2121364Z ##[debug]Agent environment resources - Disk: / Available 70553.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 5.53%
2026-12-21T17:26:54.2132856Z ##[debug]Agent environment resources - Disk: / Available 70553.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 5.35%
2026-12-21T17:26:59.2128408Z ##[debug]Agent environment resources - Disk: / Available 70513.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 5.17%
2026-12-21T17:27:04.2134673Z ##[debug]Agent environment resources - Disk: / Available 70513.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 5.01%
2026-12-21T17:27:09.2143323Z ##[debug]Agent environment resources - Disk: / Available 70513.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 4.85%
2026-12-21T17:27:14.2143323Z ##[debug]Agent environment resources - Disk: / Available 70513.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 4.71%
2026-12-21T17:27:19.2143761Z ##[debug]Agent environment resources - Disk: / Available 70513.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 4.57%
2026-12-21T17:27:24.2144977Z ##[debug]Agent environment resources - Disk: / Available 70513.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 4.44%
2026-12-21T17:27:29.2144429Z ##[debug]Agent environment resources - Disk: / Available 70505.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 4.32%
2026-12-21T17:27:34.2145894Z ##[debug]Agent environment resources - Disk: / Available 70505.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 4.21%
2026-12-21T17:27:39.2161297Z ##[debug]Agent environment resources - Disk: / Available 70505.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 4.10%
2026-12-21T17:27:44.2163039Z ##[debug]Agent environment resources - Disk: / Available 70497.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 4.00%
2026-12-21T17:27:49.2171304Z ##[debug]Agent environment resources - Disk: / Available 70497.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 3.90%
2026-12-21T17:27:54.2174583Z ##[debug]Agent environment resources - Disk: / Available 70497.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 3.81%
2026-12-21T17:27:59.2175090Z ##[debug]Agent environment resources - Disk: / Available 70609.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 3.72%
2026-12-21T17:28:04.2176588Z ##[debug]Agent environment resources - Disk: / Available 70601.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 3.63%
2026-12-21T17:28:09.2186167Z ##[debug]Agent environment resources - Disk: / Available 70601.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 3.55%
2026-12-21T17:28:14.2195169Z ##[debug]Agent environment resources - Disk: / Available 70601.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 3.48%
2026-12-21T17:28:19.2185677Z ##[debug]Agent environment resources - Disk: / Available 70601.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 3.40%
2026-12-21T17:28:24.2184677Z ##[debug]Agent environment resources - Disk: / Available 70601.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 3.33%
2026-12-21T17:28:29.2189343Z ##[debug]Agent environment resources - Disk: / Available 70601.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 3.27%
2026-12-21T17:28:34.2201370Z ##[debug]Agent environment resources - Disk: / Available 70601.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 3.20%
2026-12-21T17:28:39.2218290Z ##[debug]Agent environment resources - Disk: / Available 70601.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 3.14%
2026-12-21T17:28:44.2232007Z ##[debug]Agent environment resources - Disk: / Available 70603.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 3.08%
2026-12-21T17:28:49.2238094Z ##[debug]Agent environment resources - Disk: / Available 70603.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 3.02%
2026-12-21T17:28:54.2243232Z ##[debug]Agent environment resources - Disk: / Available 70595.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.97%
2026-12-21T17:28:59.2262666Z ##[debug]Agent environment resources - Disk: / Available 70579.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.92%
2026-12-21T17:29:04.2269347Z ##[debug]Agent environment resources - Disk: / Available 70578.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.86%
2026-12-21T17:29:09.2277432Z ##[debug]Agent environment resources - Disk: / Available 70594.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.81%
2026-12-21T17:29:14.2284003Z ##[debug]Agent environment resources - Disk: / Available 70593.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.77%
2026-12-21T17:29:19.2282858Z ##[debug]Agent environment resources - Disk: / Available 70594.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.72%
2026-12-21T17:29:24.2291851Z ##[debug]Agent environment resources - Disk: / Available 70586.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.68%
2026-12-21T17:29:29.2299130Z ##[debug]Agent environment resources - Disk: / Available 70586.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.64%
2026-12-21T17:29:34.2305517Z ##[debug]Agent environment resources - Disk: / Available 70586.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.60%
2026-12-21T17:29:39.2294868Z ##[debug]Agent environment resources - Disk: / Available 70586.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.56%
2026-12-21T17:29:44.2300185Z ##[debug]Agent environment resources - Disk: / Available 70585.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.52%
2026-12-21T17:29:49.2312970Z ##[debug]Agent environment resources - Disk: / Available 70586.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.48%
2026-12-21T17:29:54.2322012Z ##[debug]Agent environment resources - Disk: / Available 70586.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.44%
2026-12-21T17:29:59.2326696Z ##[debug]Agent environment resources - Disk: / Available 70578.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.41%
2026-12-21T17:30:04.2339507Z ##[debug]Agent environment resources - Disk: / Available 70570.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.38%
2026-12-21T17:30:09.2346271Z ##[debug]Agent environment resources - Disk: / Available 70568.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.34%
2026-12-21T17:30:14.2359131Z ##[debug]Agent environment resources - Disk: / Available 70568.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.31%
2026-12-21T17:30:19.2377955Z ##[debug]Agent environment resources - Disk: / Available 70568.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.28%
2026-12-21T17:30:24.2388187Z ##[debug]Agent environment resources - Disk: / Available 70568.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.25%
2026-12-21T17:30:29.2399264Z ##[debug]Agent environment resources - Disk: / Available 70568.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.22%
2026-12-21T17:30:34.2410063Z ##[debug]Agent environment resources - Disk: / Available 70567.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.19%
2026-12-21T17:30:39.2414119Z ##[debug]Agent environment resources - Disk: / Available 70567.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.17%
2026-12-21T17:30:44.2414432Z ##[debug]Agent environment resources - Disk: / Available 70559.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.14%
2026-12-21T17:30:49.2413601Z ##[debug]Agent environment resources - Disk: / Available 70559.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.11%
2026-12-21T17:30:54.2407568Z ##[debug]Agent environment resources - Disk: / Available 70559.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.09%
2026-12-21T17:30:59.2413186Z ##[debug]Agent environment resources - Disk: / Available 70528.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.07%
2026-12-21T17:31:04.2419913Z ##[debug]Agent environment resources - Disk: / Available 70520.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.04%
2026-12-21T17:31:09.2429934Z ##[debug]Agent environment resources - Disk: / Available 70518.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.02%
2026-12-21T17:31:14.2435762Z ##[debug]Agent environment resources - Disk: / Available 70517.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 1.99%
2026-12-21T17:31:19.2440142Z ##[debug]Agent environment resources - Disk: / Available 70517.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 1.97%
2026-12-21T17:31:19.8787025Z ##[debug]Started cancellation of executing script
2026-12-21T17:31:19.8793386Z ##[debug]Exit code null received from tool '/usr/bin/bash'
2026-12-21T17:31:27.3842134Z ##[error]The task has timed out.
2026-12-21T17:31:27.3843204Z ##[section]Finishing: Verificando Status do Deployment



2026-12-21T17:24:55.9100053Z ##[debug]Evaluating condition for step: 'Criando Secrets'
2026-12-21T17:24:55.9100532Z ##[debug]Evaluating: succeeded()
2026-12-21T17:24:55.9100776Z ##[debug]Evaluating succeeded:
2026-12-21T17:24:55.9101099Z ##[debug]=> True
2026-12-21T17:24:55.9101292Z ##[debug]Result: True
2026-12-21T17:24:55.9101502Z ##[section]Starting: Criando Secrets
2026-12-21T17:24:55.9105246Z ==============================================================================
2026-12-21T17:24:55.9105342Z Task         : Bash
2026-12-21T17:24:55.9105511Z Description  : Run a Bash script on macOS, Linux, or Windows
2026-12-21T17:24:55.9105580Z Version      : 3.227.0
2026-12-21T17:24:55.9105626Z Author       : Microsoft Corporation
2026-12-21T17:24:55.9105714Z Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/utility/bash
2026-12-21T17:24:55.9105790Z ==============================================================================
2026-12-21T17:24:55.9802945Z ##[debug]Using node path: /opt/ads-agent/externals/node16/bin/node
2026-12-21T17:24:56.0490660Z ##[debug]agent.TempDirectory=/opt/ads-agent/_work/_temp
2026-12-21T17:24:56.0499127Z ##[debug]loading inputs and endpoints
2026-12-21T17:24:56.0505788Z ##[debug]loading INPUT_TARGETTYPE
2026-12-21T17:24:56.0513177Z ##[debug]loading INPUT_FILEPATH
2026-12-21T17:24:56.0514668Z ##[debug]loading INPUT_WORKINGDIRECTORY
2026-12-21T17:24:56.0515481Z ##[debug]loading INPUT_FAILONSTDERR
2026-12-21T17:24:56.0516195Z ##[debug]loading ENDPOINT_AUTH_SYSTEMVSSCONNECTION
2026-12-21T17:24:56.0517023Z ##[debug]loading ENDPOINT_AUTH_SCHEME_SYSTEMVSSCONNECTION
2026-12-21T17:24:56.0517749Z ##[debug]loading ENDPOINT_AUTH_PARAMETER_SYSTEMVSSCONNECTION_ACCESSTOKEN
2026-12-21T17:24:56.0524029Z ##[debug]loading SECRET_PASSWORD_CGC
2026-12-21T17:24:56.0524909Z ##[debug]loading SECRET_FORTIFY_PASS
2026-12-21T17:24:56.0526503Z ##[debug]loading SECRET__ENV_SMTP_USERNAME
2026-12-21T17:24:56.0528088Z ##[debug]loading SECRET_OKD_TOKEN_REGISTRY
2026-12-21T17:24:56.0530037Z ##[debug]loading SECRET_TOKEN_CRQ
2026-12-21T17:24:56.0531560Z ##[debug]loading SECRET_BT_CLIENT_SECRET
2026-12-21T17:24:56.0532848Z ##[debug]loading SECRET_PASS_ORACLE
2026-12-21T17:24:56.0533465Z ##[debug]loading SECRET_PW_ALOCAIP
2026-12-21T17:24:56.0534059Z ##[debug]loading SECRET_FORTIFY_APITOKEN
2026-12-21T17:24:56.0534538Z ##[debug]loading SECRET_AZPAT
2026-12-21T17:24:56.0535248Z ##[debug]loading SECRET_OKD_4_TOKEN
2026-12-21T17:24:56.0535923Z ##[debug]loading SECRET_BT_SECRETS_PATH
2026-12-21T17:24:56.0536242Z ##[debug]loading SECRET_OKD_TOKEN_KAFKA
2026-12-21T17:24:56.0537746Z ##[debug]loading SECRET_PW_ISILON
2026-12-21T17:24:56.0538104Z ##[debug]loading SECRET_CLI_SER_SCRT
2026-12-21T17:24:56.0538709Z ##[debug]loading SECRET_GRAYLOG_PASSWORD
2026-12-21T17:24:56.0539048Z ##[debug]loading SECRET_ALOCAIP_SENHA
2026-12-21T17:24:56.0540276Z ##[debug]loaded 24
2026-12-21T17:24:56.0544890Z ##[debug]Agent.ProxyUrl=undefined
2026-12-21T17:24:56.0545273Z ##[debug]Agent.CAInfo=undefined
2026-12-21T17:24:56.0545851Z ##[debug]Agent.ClientCert=undefined
2026-12-21T17:24:56.0546245Z ##[debug]Agent.SkipCertValidation=True
2026-12-21T17:24:56.0559134Z ##[debug]check path : /opt/ads-agent/_work/_tasks/Bash_6c731c3c-3c68-459a-a5c9-bde6e6595b5b/3.227.0/task.json
2026-12-21T17:24:56.0561163Z ##[debug]adding resource file: /opt/ads-agent/_work/_tasks/Bash_6c731c3c-3c68-459a-a5c9-bde6e6595b5b/3.227.0/task.json
2026-12-21T17:24:56.0561558Z ##[debug]system.culture=en-US
2026-12-21T17:24:56.0569978Z ##[debug]failOnStderr=false
2026-12-21T17:24:56.0570743Z ##[debug]workingDirectory=/opt/ads-agent/_work/r96/a
2026-12-21T17:24:56.0571065Z ##[debug]check path : /opt/ads-agent/_work/r96/a
2026-12-21T17:24:56.0571648Z ##[debug]targetType=filePath
2026-12-21T17:24:56.0571988Z ##[debug]bashEnvValue=undefined
2026-12-21T17:24:56.0572667Z ##[debug]filePath=/opt/ads-agent/_work/r96/a/exec_secret.sh
2026-12-21T17:24:56.0573033Z ##[debug]arguments=undefined
2026-12-21T17:24:56.0581970Z Generating script.
2026-12-21T17:24:56.0583990Z ##[debug]which 'bash'
2026-12-21T17:24:56.0588952Z ##[debug]found: '/usr/bin/bash'
2026-12-21T17:24:56.0590188Z ##[debug]Feature flag AZP_75787_ENABLE_NEW_LOGIC_LOG not found. Returning false as default.
2026-12-21T17:24:56.0590609Z ##[debug]Feature flag AZP_75787_ENABLE_NEW_LOGIC not found. Returning false as default.
2026-12-21T17:24:56.0591007Z ##[debug]Feature flag AZP_75787_ENABLE_COLLECT not found. Returning false as default.
2026-12-21T17:24:56.0591523Z Formatted command: exec bash '/opt/ads-agent/_work/r96/a/exec_secret.sh'
2026-12-21T17:24:56.0591814Z ##[debug]Agent.Version=3.236.1
2026-12-21T17:24:56.0592138Z ##[debug]agent.tempDirectory=/opt/ads-agent/_work/_temp
2026-12-21T17:24:56.0592426Z ##[debug]check path : /opt/ads-agent/_work/_temp
2026-12-21T17:24:56.0593555Z ========================== Starting Command Output ===========================
2026-12-21T17:24:56.0594521Z ##[debug]which '/usr/bin/bash'
2026-12-21T17:24:56.0595404Z ##[debug]found: '/usr/bin/bash'
2026-12-21T17:24:56.0596024Z ##[debug]/usr/bin/bash arg: /opt/ads-agent/_work/_temp/771eefa0-2bdc-4c87-b3c9-5be477aedcbb.sh
2026-12-21T17:24:56.0598634Z ##[debug]exec tool: /usr/bin/bash
2026-12-21T17:24:56.0598923Z ##[debug]arguments:
2026-12-21T17:24:56.0599241Z ##[debug]   /opt/ads-agent/_work/_temp/771eefa0-2bdc-4c87-b3c9-5be477aedcbb.sh
2026-12-21T17:24:56.0600488Z [command]/usr/bin/bash /opt/ads-agent/_work/_temp/771eefa0-2bdc-4c87-b3c9-5be477aedcbb.sh
2026-12-21T17:24:56.1383710Z secret "siifx-api-aplicacao-des" deleted
2026-12-21T17:24:56.2025729Z secret/siifx-api-aplicacao-des created
2026-12-21T17:24:56.2066196Z ##[debug]Exit code 0 received from tool '/usr/bin/bash'
2026-12-21T17:24:56.2068798Z ##[debug]STDIO streams have closed for tool '/usr/bin/bash'
2026-12-21T17:24:56.2073808Z ##[debug]task result: Succeeded
2026-12-21T17:24:56.2074967Z ##[debug]Processed: ##vso[task.complete result=Succeeded;done=true;]
2026-12-21T17:24:56.2110323Z ##[section]Finishing: Criando Secrets

