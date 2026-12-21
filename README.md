2026-12-21T14:57:49.3273915Z ##[debug]Evaluating condition for step: 'Verificando Status do Deployment'
2026-12-21T14:57:49.3274313Z ##[debug]Evaluating: succeeded()
2026-12-21T14:57:49.3274447Z ##[debug]Evaluating succeeded:
2026-12-21T14:57:49.3274683Z ##[debug]=> True
2026-12-21T14:57:49.3274823Z ##[debug]Result: True
2026-12-21T14:57:49.3274998Z ##[section]Starting: Verificando Status do Deployment
2026-12-21T14:57:49.3278055Z ==============================================================================
2026-12-21T14:57:49.3278161Z Task         : Bash
2026-12-21T14:57:49.3278203Z Description  : Run a Bash script on macOS, Linux, or Windows
2026-12-21T14:57:49.3278261Z Version      : 3.227.0
2026-12-21T14:57:49.3278307Z Author       : Microsoft Corporation
2026-12-21T14:57:49.3278442Z Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/utility/bash
2026-12-21T14:57:49.3278511Z ==============================================================================
2026-12-21T14:57:49.3858532Z ##[debug]Using node path: /opt/ads-agent/externals/node16/bin/node
2026-12-21T14:57:49.4544085Z ##[debug]agent.TempDirectory=/opt/ads-agent/_work/_temp
2026-12-21T14:57:49.4555039Z ##[debug]loading inputs and endpoints
2026-12-21T14:57:49.4566016Z ##[debug]loading INPUT_TARGETTYPE
2026-12-21T14:57:49.4576256Z ##[debug]loading INPUT_FILEPATH
2026-12-21T14:57:49.4577908Z ##[debug]loading INPUT_SCRIPT
2026-12-21T14:57:49.4578996Z ##[debug]loading INPUT_WORKINGDIRECTORY
2026-12-21T14:57:49.4579998Z ##[debug]loading INPUT_FAILONSTDERR
2026-12-21T14:57:49.4581001Z ##[debug]loading ENDPOINT_AUTH_SYSTEMVSSCONNECTION
2026-12-21T14:57:49.4582005Z ##[debug]loading ENDPOINT_AUTH_SCHEME_SYSTEMVSSCONNECTION
2026-12-21T14:57:49.4584507Z ##[debug]loading ENDPOINT_AUTH_PARAMETER_SYSTEMVSSCONNECTION_ACCESSTOKEN
2026-12-21T14:57:49.4592440Z ##[debug]loading SECRET_OKD_TOKEN_KAFKA
2026-12-21T14:57:49.4595490Z ##[debug]loading SECRET_OKD_4_TOKEN
2026-12-21T14:57:49.4597956Z ##[debug]loading SECRET_FORTIFY_APITOKEN
2026-12-21T14:57:49.4600616Z ##[debug]loading SECRET_AZPAT
2026-12-21T14:57:49.4602665Z ##[debug]loading SECRET_TOKEN_CRQ
2026-12-21T14:57:49.4604032Z ##[debug]loading SECRET_BT_SECRETS_PATH
2026-12-21T14:57:49.4604722Z ##[debug]loading SECRET_GRAYLOG_PASSWORD
2026-12-21T14:57:49.4605307Z ##[debug]loading SECRET_PASSWORD_CGC
2026-12-21T14:57:49.4605900Z ##[debug]loading SECRET_OKD_TOKEN_REGISTRY
2026-12-21T14:57:49.4606491Z ##[debug]loading SECRET_ALOCAIP_SENHA
2026-12-21T14:57:49.4607035Z ##[debug]loading SECRET_FORTIFY_PASS
2026-12-21T14:57:49.4607516Z ##[debug]loaded 19
2026-12-21T14:57:49.4612706Z ##[debug]Agent.ProxyUrl=undefined
2026-12-21T14:57:49.4613172Z ##[debug]Agent.CAInfo=undefined
2026-12-21T14:57:49.4613930Z ##[debug]Agent.ClientCert=undefined
2026-12-21T14:57:49.4614142Z ##[debug]Agent.SkipCertValidation=True
2026-12-21T14:57:49.4627385Z ##[debug]check path : /opt/ads-agent/_work/_tasks/Bash_6c731c3c-3c68-459a-a5c9-bde6e6595b5b/3.227.0/task.json
2026-12-21T14:57:49.4629605Z ##[debug]adding resource file: /opt/ads-agent/_work/_tasks/Bash_6c731c3c-3c68-459a-a5c9-bde6e6595b5b/3.227.0/task.json
2026-12-21T14:57:49.4629878Z ##[debug]system.culture=en-US
2026-12-21T14:57:49.4639745Z ##[debug]failOnStderr=false
2026-12-21T14:57:49.4640780Z ##[debug]workingDirectory=/opt/ads-agent/_work/r117/a
2026-12-21T14:57:49.4641077Z ##[debug]check path : /opt/ads-agent/_work/r117/a
2026-12-21T14:57:49.4641552Z ##[debug]targetType=inline
2026-12-21T14:57:49.4641759Z ##[debug]bashEnvValue=undefined
2026-12-21T14:57:49.4643122Z ##[debug]script=if [[ -n "$SITE" && "$SITE" =~ (okd4|ocp|openshift|apl4) ]];
then
  app="sipii-jboss-internet-novo-tqs"
else
  app="sipii-jboss-internet-novo-tqs-esteiras"
fi

oc rollout status deploymentconfig/"$app"  --request-timeout=600 -n sipii-tqs
if [ "$?" -ne "0" ]; then
  echo "A aplicação não foi iniciada com sucesso!"
  echo "Os logs da aplicação estão disponíveis na próxima task: Logs da Aplicação"
  exit 1
fi
2026-12-21T14:57:49.4651245Z Generating script.
2026-12-21T14:57:49.4653179Z ##[debug]which 'bash'
2026-12-21T14:57:49.4658721Z ##[debug]found: '/usr/bin/bash'
2026-12-21T14:57:49.4659276Z ##[debug]Agent.Version=3.236.1
2026-12-21T14:57:49.4659595Z ##[debug]agent.tempDirectory=/opt/ads-agent/_work/_temp
2026-12-21T14:57:49.4659825Z ##[debug]check path : /opt/ads-agent/_work/_temp
2026-12-21T14:57:49.4661786Z ========================== Starting Command Output ===========================
2026-12-21T14:57:49.4662839Z ##[debug]which '/usr/bin/bash'
2026-12-21T14:57:49.4663679Z ##[debug]found: '/usr/bin/bash'
2026-12-21T14:57:49.4664258Z ##[debug]/usr/bin/bash arg: /opt/ads-agent/_work/_temp/405f29a7-93d9-4bcc-90c0-7afca27e83d4.sh
2026-12-21T14:57:49.4666448Z ##[debug]exec tool: /usr/bin/bash
2026-12-21T14:57:49.4666658Z ##[debug]arguments:
2026-12-21T14:57:49.4666954Z ##[debug]   /opt/ads-agent/_work/_temp/405f29a7-93d9-4bcc-90c0-7afca27e83d4.sh
2026-12-21T14:57:49.4668665Z [command]/usr/bin/bash /opt/ads-agent/_work/_temp/405f29a7-93d9-4bcc-90c0-7afca27e83d4.sh
2026-12-21T14:57:49.5452601Z Waiting for rollout to finish: 0 out of 1 new replicas have been updated...
2026-12-21T14:57:50.3279363Z Waiting for rollout to finish: 0 out of 1 new replicas have been updated...
2026-12-21T14:57:50.4177124Z Waiting for rollout to finish: 0 of 1 updated replicas are available...
2026-12-21T14:57:52.6208346Z ##[debug]Agent environment resources - Disk: / Available 59570.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 16.67%
2026-12-21T14:57:57.6211456Z ##[debug]Agent environment resources - Disk: / Available 59570.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 14.87%
2026-12-21T14:58:02.6217554Z ##[debug]Agent environment resources - Disk: / Available 59570.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 13.41%
2026-12-21T14:58:07.6218936Z ##[debug]Agent environment resources - Disk: / Available 59570.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 12.26%
2026-12-21T14:58:12.6223879Z ##[debug]Agent environment resources - Disk: / Available 59538.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 11.27%
2026-12-21T14:58:17.6238870Z ##[debug]Agent environment resources - Disk: / Available 59538.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 10.43%
2026-12-21T14:58:22.6226323Z ##[debug]Agent environment resources - Disk: / Available 59538.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 9.70%
2026-12-21T14:58:27.6231247Z ##[debug]Agent environment resources - Disk: / Available 59538.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 9.08%
2026-12-21T14:58:32.6243203Z ##[debug]Agent environment resources - Disk: / Available 59538.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 8.54%
2026-12-21T14:58:37.6261152Z ##[debug]Agent environment resources - Disk: / Available 59538.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 8.05%
2026-12-21T14:58:42.6274261Z ##[debug]Agent environment resources - Disk: / Available 59538.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 7.63%
2026-12-21T14:58:47.6281522Z ##[debug]Agent environment resources - Disk: / Available 59538.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 7.25%
2026-12-21T14:58:52.6293535Z ##[debug]Agent environment resources - Disk: / Available 59538.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 6.90%
2026-12-21T14:58:57.6297641Z ##[debug]Agent environment resources - Disk: / Available 59538.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 6.59%
2026-12-21T14:59:02.6302363Z ##[debug]Agent environment resources - Disk: / Available 59538.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 6.30%
2026-12-21T14:59:07.6307445Z ##[debug]Agent environment resources - Disk: / Available 59530.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 6.04%
2026-12-21T14:59:12.6315759Z ##[debug]Agent environment resources - Disk: / Available 59530.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 5.80%
2026-12-21T14:59:17.6325913Z ##[debug]Agent environment resources - Disk: / Available 59530.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 5.58%
2026-12-21T14:59:22.6333604Z ##[debug]Agent environment resources - Disk: / Available 59530.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 5.38%
2026-12-21T14:59:27.6340971Z ##[debug]Agent environment resources - Disk: / Available 59530.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 5.19%
2026-12-21T14:59:32.6344116Z ##[debug]Agent environment resources - Disk: / Available 59530.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 5.01%
2026-12-21T14:59:37.6347538Z ##[debug]Agent environment resources - Disk: / Available 59530.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 4.84%
2026-12-21T14:59:42.6349182Z ##[debug]Agent environment resources - Disk: / Available 59530.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 4.69%
2026-12-21T14:59:47.6375290Z ##[debug]Agent environment resources - Disk: / Available 59530.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 4.55%
2026-12-21T14:59:52.6396776Z ##[debug]Agent environment resources - Disk: / Available 59530.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 4.42%
2026-12-21T14:59:57.6405648Z ##[debug]Agent environment resources - Disk: / Available 59530.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 4.29%
2026-12-21T15:00:02.6414272Z ##[debug]Agent environment resources - Disk: / Available 59530.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 4.17%
2026-12-21T15:00:07.6423817Z ##[debug]Agent environment resources - Disk: / Available 59522.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 4.06%
2026-12-21T15:00:12.6432502Z ##[debug]Agent environment resources - Disk: / Available 59522.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 3.95%
2026-12-21T15:00:17.6444190Z ##[debug]Agent environment resources - Disk: / Available 59520.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 3.85%
2026-12-21T15:00:22.6451139Z ##[debug]Agent environment resources - Disk: / Available 59520.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 3.76%
2026-12-21T15:00:27.6462134Z ##[debug]Agent environment resources - Disk: / Available 59520.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 3.67%
2026-12-21T15:00:32.6473715Z ##[debug]Agent environment resources - Disk: / Available 59520.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 3.58%
2026-12-21T15:00:37.6480775Z ##[debug]Agent environment resources - Disk: / Available 59520.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 3.49%
2026-12-21T15:00:42.6486724Z ##[debug]Agent environment resources - Disk: / Available 59520.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 3.42%
2026-12-21T15:00:47.6493422Z ##[debug]Agent environment resources - Disk: / Available 59520.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 3.34%
2026-12-21T15:00:52.6505388Z ##[debug]Agent environment resources - Disk: / Available 59520.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 3.27%
2026-12-21T15:00:57.6523667Z ##[debug]Agent environment resources - Disk: / Available 59520.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 3.21%
2026-12-21T15:01:02.6531522Z ##[debug]Agent environment resources - Disk: / Available 59520.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 3.14%
2026-12-21T15:01:07.6540529Z ##[debug]Agent environment resources - Disk: / Available 59653.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 3.07%
2026-12-21T15:01:12.6548144Z ##[debug]Agent environment resources - Disk: / Available 59653.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 3.02%
2026-12-21T15:01:17.6548835Z ##[debug]Agent environment resources - Disk: / Available 59653.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.96%
2026-12-21T15:01:22.6548209Z ##[debug]Agent environment resources - Disk: / Available 59653.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.91%
2026-12-21T15:01:27.6551439Z ##[debug]Agent environment resources - Disk: / Available 59653.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.85%
2026-12-21T15:01:32.6566147Z ##[debug]Agent environment resources - Disk: / Available 59645.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.80%
2026-12-21T15:01:37.6572683Z ##[debug]Agent environment resources - Disk: / Available 59645.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.75%
2026-12-21T15:01:42.6577057Z ##[debug]Agent environment resources - Disk: / Available 59645.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.70%
2026-12-21T15:01:47.6584926Z ##[debug]Agent environment resources - Disk: / Available 59645.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.66%
2026-12-21T15:01:52.6580258Z ##[debug]Agent environment resources - Disk: / Available 59645.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.61%
2026-12-21T15:01:57.6595133Z ##[debug]Agent environment resources - Disk: / Available 59645.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.57%
2026-12-21T15:02:02.6598426Z ##[debug]Agent environment resources - Disk: / Available 59637.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.53%
2026-12-21T15:02:07.6606833Z ##[debug]Agent environment resources - Disk: / Available 59637.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.49%
2026-12-21T15:02:12.6607219Z ##[debug]Agent environment resources - Disk: / Available 59637.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.45%
2026-12-21T15:02:17.6613077Z ##[debug]Agent environment resources - Disk: / Available 59637.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.42%
2026-12-21T15:02:22.6616862Z ##[debug]Agent environment resources - Disk: / Available 59637.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.38%
2026-12-21T15:02:27.6625217Z ##[debug]Agent environment resources - Disk: / Available 59637.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.35%
2026-12-21T15:02:32.6630893Z ##[debug]Agent environment resources - Disk: / Available 59637.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.31%
2026-12-21T15:02:37.6639641Z ##[debug]Agent environment resources - Disk: / Available 59637.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.28%
2026-12-21T15:02:42.6648399Z ##[debug]Agent environment resources - Disk: / Available 59637.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.25%
2026-12-21T15:02:47.6648763Z ##[debug]Agent environment resources - Disk: / Available 59653.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.22%
2026-12-21T15:02:52.6658957Z ##[debug]Agent environment resources - Disk: / Available 59653.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.19%
2026-12-21T15:02:57.6661564Z ##[debug]Agent environment resources - Disk: / Available 59653.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.16%
2026-12-21T15:03:02.6656946Z ##[debug]Agent environment resources - Disk: / Available 59645.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.13%
2026-12-21T15:03:07.6665617Z ##[debug]Agent environment resources - Disk: / Available 59645.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.10%
2026-12-21T15:03:12.6675617Z ##[debug]Agent environment resources - Disk: / Available 59645.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.08%
2026-12-21T15:03:17.6694179Z ##[debug]Agent environment resources - Disk: / Available 59645.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.05%
2026-12-21T15:03:22.6705696Z ##[debug]Agent environment resources - Disk: / Available 59645.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.03%
2026-12-21T15:03:27.6712081Z ##[debug]Agent environment resources - Disk: / Available 59645.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 2.00%
2026-12-21T15:03:32.6715953Z ##[debug]Agent environment resources - Disk: / Available 59645.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 1.97%
2026-12-21T15:03:37.6725002Z ##[debug]Agent environment resources - Disk: / Available 59637.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 1.95%
2026-12-21T15:03:42.6736136Z ##[debug]Agent environment resources - Disk: / Available 59637.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 1.93%
2026-12-21T15:03:47.6743924Z ##[debug]Agent environment resources - Disk: / Available 59637.00 MB out of 122356.00 MB, Unable to get memory info, exception: "free" utility is unavailable. Exception: An error occurred trying to start process 'free' with working directory '/opt/ads-agent/bin'. No such file or directory, CPU: Usage 1.91%
2026-12-21T15:03:49.3319257Z ##[debug]Started cancellation of executing script
2026-12-21T15:03:49.3327427Z ##[debug]Exit code null received from tool '/usr/bin/bash'
2026-12-21T15:03:56.8373622Z ##[error]The task has timed out.
2026-12-21T15:03:56.8375032Z ##[section]Finishing: Verificando Status do Deployment



}

ESTOU EM SALA COM EPSSOAL ESSE PROBLEMA ESTAVA DANDOP EM DES E O ROGHER SEREOVLE PREOM ELE NAO ESTA AQUI PARA SABER  OPQUE FOPI FEIToo


EM DES TA PASSADNO


2026-12-18T20:29:43.4688407Z ##[debug]Evaluating condition for step: 'Logs da Aplicação'
2026-12-18T20:29:43.4689205Z ##[debug]Evaluating: always()
2026-12-18T20:29:43.4689425Z ##[debug]Evaluating always:
2026-12-18T20:29:43.4691039Z ##[debug]=> True
2026-12-18T20:29:43.4691313Z ##[debug]Result: True
2026-12-18T20:29:43.4691510Z ##[section]Starting: Logs da Aplicação
2026-12-18T20:29:43.4694882Z ==============================================================================
2026-12-18T20:29:43.4695044Z Task         : Bash
2026-12-18T20:29:43.4695106Z Description  : Run a Bash script on macOS, Linux, or Windows
2026-12-18T20:29:43.4695200Z Version      : 3.227.0
2026-12-18T20:29:43.4695267Z Author       : Microsoft Corporation
2026-12-18T20:29:43.4695379Z Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/utility/bash
2026-12-18T20:29:43.4695499Z ==============================================================================
2026-12-18T20:29:43.5413273Z ##[debug]Using node path: /opt/ads-agent/externals/node16/bin/node
2026-12-18T20:29:43.6114711Z ##[debug]agent.TempDirectory=/opt/ads-agent/_work/_temp
2026-12-18T20:29:43.6122160Z ##[debug]loading inputs and endpoints
2026-12-18T20:29:43.6129763Z ##[debug]loading INPUT_TARGETTYPE
2026-12-18T20:29:43.6137270Z ##[debug]loading INPUT_FILEPATH
2026-12-18T20:29:43.6138114Z ##[debug]loading INPUT_SCRIPT
2026-12-18T20:29:43.6139001Z ##[debug]loading INPUT_WORKINGDIRECTORY
2026-12-18T20:29:43.6139591Z ##[debug]loading INPUT_FAILONSTDERR
2026-12-18T20:29:43.6140244Z ##[debug]loading ENDPOINT_AUTH_SYSTEMVSSCONNECTION
2026-12-18T20:29:43.6141125Z ##[debug]loading ENDPOINT_AUTH_SCHEME_SYSTEMVSSCONNECTION
2026-12-18T20:29:43.6143363Z ##[debug]loading ENDPOINT_AUTH_PARAMETER_SYSTEMVSSCONNECTION_ACCESSTOKEN
2026-12-18T20:29:43.6148951Z ##[debug]loading SECRET_PASSWORD_CGC
2026-12-18T20:29:43.6150445Z ##[debug]loading SECRET_BT_SECRETS_PATH
2026-12-18T20:29:43.6151980Z ##[debug]loading SECRET_ALOCAIP_SENHA
2026-12-18T20:29:43.6153868Z ##[debug]loading SECRET_TOKEN_CRQ
2026-12-18T20:29:43.6155374Z ##[debug]loading SECRET_OKD_4_TOKEN
2026-12-18T20:29:43.6156481Z ##[debug]loading SECRET_FORTIFY_APITOKEN
2026-12-18T20:29:43.6157231Z ##[debug]loading SECRET_OKD_TOKEN_KAFKA
2026-12-18T20:29:43.6157870Z ##[debug]loading SECRET_OKD_TOKEN_REGISTRY
2026-12-18T20:29:43.6158508Z ##[debug]loading SECRET_AZPAT
2026-12-18T20:29:43.6159068Z ##[debug]loading SECRET_FORTIFY_PASS
2026-12-18T20:29:43.6159778Z ##[debug]loading SECRET_GRAYLOG_PASSWORD
2026-12-18T20:29:43.6160182Z ##[debug]loaded 19
2026-12-18T20:29:43.6165192Z ##[debug]Agent.ProxyUrl=undefined
2026-12-18T20:29:43.6165604Z ##[debug]Agent.CAInfo=undefined
2026-12-18T20:29:43.6166525Z ##[debug]Agent.ClientCert=undefined
2026-12-18T20:29:43.6166957Z ##[debug]Agent.SkipCertValidation=True
2026-12-18T20:29:43.6185050Z ##[debug]check path : /opt/ads-agent/_work/_tasks/Bash_6c731c3c-3c68-459a-a5c9-bde6e6595b5b/3.227.0/task.json
2026-12-18T20:29:43.6187269Z ##[debug]adding resource file: /opt/ads-agent/_work/_tasks/Bash_6c731c3c-3c68-459a-a5c9-bde6e6595b5b/3.227.0/task.json
2026-12-18T20:29:43.6187754Z ##[debug]system.culture=en-US
2026-12-18T20:29:43.6199546Z ##[debug]failOnStderr=false
2026-12-18T20:29:43.6200371Z ##[debug]workingDirectory=/opt/ads-agent/_work/r72/a
2026-12-18T20:29:43.6200771Z ##[debug]check path : /opt/ads-agent/_work/r72/a
2026-12-18T20:29:43.6201753Z ##[debug]targetType=inline
2026-12-18T20:29:43.6202126Z ##[debug]bashEnvValue=undefined
2026-12-18T20:29:43.6204368Z ##[debug]script=#!/bin/bash
set -o errexit
set -o pipefail
set -x

shopt -s expand_aliases

if [[ -n "$SITE" && "okd4_nprd" =~ "ocp" ]]
then
  app="sipii-jboss-internet-novo-des"

  arquivo="/usr/local/bin/oc-v4.13"
  if [ -e "$arquivo" ]; then 
    alias oc="$arquivo"
  fi
elif [[ -n "$SITE" && "$SITE" =~ (okd4|openshift|apl4) ]];
then
app="sipii-jboss-internet-novo-des"
else
  app="sipii-jboss-internet-novo-des-esteiras"
fi

oc version

last_pod=$(oc get pod -l name="$app" -n sipii-des -o jsonpath='{range .items[*]}{.metadata.name}{"\n"}' --sort-by=.metadata.creationTimestamp  | tac | grep -v '^$' | head -n1)

echo "Logs do POD: $last_pod"
oc logs $last_pod -c "$app" -n sipii-des
2026-12-18T20:29:43.6215397Z Generating script.
2026-12-18T20:29:43.6217885Z ##[debug]which 'bash'
2026-12-18T20:29:43.6226230Z ##[debug]found: '/usr/bin/bash'
2026-12-18T20:29:43.6226719Z ##[debug]Agent.Version=3.236.1
2026-12-18T20:29:43.6227359Z ##[debug]agent.tempDirectory=/opt/ads-agent/_work/_temp
2026-12-18T20:29:43.6227736Z ##[debug]check path : /opt/ads-agent/_work/_temp
2026-12-18T20:29:43.6230235Z ========================== Starting Command Output ===========================
2026-12-18T20:29:43.6231641Z ##[debug]which '/usr/bin/bash'
2026-12-18T20:29:43.6232717Z ##[debug]found: '/usr/bin/bash'
2026-12-18T20:29:43.6233717Z ##[debug]/usr/bin/bash arg: /opt/ads-agent/_work/_temp/eee3ced0-5017-4441-98ca-f93c674a96e8.sh
2026-12-18T20:29:43.6235835Z ##[debug]exec tool: /usr/bin/bash
2026-12-18T20:29:43.6236124Z ##[debug]arguments:
2026-12-18T20:29:43.6236466Z ##[debug]   /opt/ads-agent/_work/_temp/eee3ced0-5017-4441-98ca-f93c674a96e8.sh
2026-12-18T20:29:43.6237876Z [command]/usr/bin/bash /opt/ads-agent/_work/_temp/eee3ced0-5017-4441-98ca-f93c674a96e8.sh
2026-12-18T20:29:43.6296614Z + shopt -s expand_aliases
2026-12-18T20:29:43.6296883Z + [[ -n okd4_nprd ]]
2026-12-18T20:29:43.6297008Z + [[ okd4_nprd =~ ocp ]]
2026-12-18T20:29:43.6297132Z + [[ -n okd4_nprd ]]
2026-12-18T20:29:43.6297274Z + [[ okd4_nprd =~ (okd4|openshift|apl4) ]]
2026-12-18T20:29:43.6297458Z + app=sipii-jboss-internet-novo-des
2026-12-18T20:29:43.6297553Z + oc version
2026-12-18T20:29:43.7036280Z Client Version: v4.2.0-alpha.0-1394-g45460a5
2026-12-18T20:29:43.7036911Z Server Version: 4.12.0-0.okd-2023-04-16-041331
2026-12-18T20:29:43.7074148Z Kubernetes Version: v1.25.0-2824+27e744f55d2e99-dirty
2026-12-18T20:29:43.7074491Z ++ oc get pod -l name=sipii-jboss-internet-novo-des -n sipii-des -o 'jsonpath={range .items[*]}{.metadata.name}{"\n"}' --sort-by=.metadata.creationTimestamp
2026-12-18T20:29:43.7076411Z ++ tac
2026-12-18T20:29:43.7076819Z ++ grep -v '^$'
2026-12-18T20:29:43.7076944Z ++ head -n1
2026-12-18T20:29:43.7872224Z + last_pod=sipii-jboss-internet-novo-des-11-9kfnf
2026-12-18T20:29:43.7872638Z + echo 'Logs do POD: sipii-jboss-internet-novo-des-11-9kfnf'
2026-12-18T20:29:43.7872893Z + oc logs sipii-jboss-internet-novo-des-11-9kfnf -c sipii-jboss-internet-novo-des -n sipii-des
2026-12-18T20:29:43.7873334Z Logs do POD: sipii-jboss-internet-novo-des-11-9kfnf
2026-12-18T20:29:43.8651384Z =========================================================================
2026-12-18T20:29:43.8651708Z 
2026-12-18T20:29:43.8651909Z   JBoss Bootstrap Environment
2026-12-18T20:29:43.8651964Z 
2026-12-18T20:29:43.8652090Z   JBOSS_HOME: /opt/jboss
2026-12-18T20:29:43.8652137Z 
2026-12-18T20:29:43.8652591Z   JAVA: /usr/lib/jvm/jre-17-openjdk-17.0.7.0.7-3.el8.x86_64/bin/java
2026-12-18T20:29:43.8652657Z 
2026-12-18T20:29:43.8654796Z   JAVA_OPTS:  -Xlog:gc*:file="/opt/jboss/standalone/log/gc.log":time,uptimemillis:filecount=5,filesize=3M -Djdk.serialFilter="maxbytes=10485760;maxdepth=128;maxarray=100000;maxrefs=300000" -Xms512m -Xmx4096m -XX:MetaspaceSize=256m -XX:MaxMetaspaceSize=1024m -Djava.net.preferIPv4Stack=true -Djboss.modules.system.pkgs= -Djava.awt.headless=true -Djavax.net.ssl.trustStore=/opt/jboss/standalone/configuration/caixa-truststore-acteste-nprd.jks -Djavax.net.ssl.trustStorePassword=changeit -Djboss.modules.policy-permissions=true -server -XX:+ExplicitGCInvokesConcurrent -XX:+UseG1GC -XX:MaxGCPauseMillis=500 -Xbootclasspath/a:/opt/jboss/modules/system/layers/base/org/jboss/logmanager/main/jboss-logmanager-2.1.18.Final-redhat-00001.jar:/opt/jboss/modules/system/layers/base/org/jboss/log4j/logmanager/main/log4j-jboss-logmanager-1.2.0.Final-redhat-00001.jar:/opt/jboss/modules/system/layers/base/org/wildfly/common/main/wildfly-common-1.5.4.Final-redhat-00001.jar -Djboss.modules.system.pkgs=org.jboss.byteman,org.jboss.logmanager -Djava.util.logging.manager=org.jboss.logmanager.LogManager -Dsun.util.logging.disableCallerCheck=true -Djava.net.useSystemProxies=false  --add-exports=java.base/sun.nio.ch=ALL-UNNAMED --add-exports=jdk.unsupported/sun.misc=ALL-UNNAMED --add-exports=jdk.unsupported/sun.reflect=ALL-UNNAMED --add-exports=java.desktop/sun.awt=ALL-UNNAMED --add-exports=java.naming/com.sun.jndi.ldap=ALL-UNNAMED --add-exports=java.naming/com.sun.jndi.url.ldap=ALL-UNNAMED --add-exports=java.naming/com.sun.jndi.url.ldaps=ALL-UNNAMED --add-opens=java.base/java.lang=ALL-UNNAMED --add-opens=java.base/java.lang.invoke=ALL-UNNAMED --add-opens=java.base/java.lang.reflect=ALL-UNNAMED --add-opens=java.base/java.io=ALL-UNNAMED --add-opens=java.base/java.security=ALL-UNNAMED --add-opens=java.base/java.util=ALL-UNNAMED --add-opens=java.base/java.util.concurrent=ALL-UNNAMED --add-opens=java.management/javax.management=ALL-UNNAMED --add-opens=java.naming/javax.naming=ALL-UNNAMED
2026-12-18T20:29:43.8656435Z 
2026-12-18T20:29:43.8656587Z =========================================================================
2026-12-18T20:29:43.8656652Z 
2026-12-18T20:29:43.8656894Z [0m17:28:32,868 INFO  [org.jboss.modules] (main) JBoss Modules version 1.12.2.Final-redhat-00001
2026-12-18T20:29:43.8657148Z [0mDec 18, 2026 5:28:33 PM java.lang.System$LoggerFinder lambda$accessProvider$0
2026-12-18T20:29:43.8657334Z WARNING: Failed to instantiate LoggerFinder provider; Using default.
2026-12-18T20:29:43.8658017Z [0m17:28:33,469 INFO  [org.jboss.msc] (main) JBoss MSC version 1.4.12.Final-redhat-00001
2026-12-18T20:29:43.8658416Z [0m[0m17:28:33,474 INFO  [org.jboss.threads] (main) JBoss Threads version 2.4.0.Final-redhat-00001
2026-12-18T20:29:43.8658802Z [0m[0m17:28:33,589 INFO  [org.jboss.as] (MSC service thread 1-2) WFLYSRV0049: JBoss EAP 7.4.14.GA (WildFly Core 15.0.32.Final-redhat-00001) starting
2026-12-18T20:29:43.8659251Z [0m[0m17:28:33,775 INFO  [org.jboss.vfs] (MSC service thread 1-2) VFS000002: Failed to clean existing content for temp file provider of type temp. Enable DEBUG level log to find what caused this
2026-12-18T20:29:43.8659974Z [0m[33m17:28:34,188 WARN  [org.jboss.as.controller] (Controller Boot Thread) WFLYCTL0456: System property "javax.net.ssl.trustStore" is already set in the <system-properties> section of the configuration file. The value set in the command line will be overridden by that value.
2026-12-18T20:29:43.8660357Z [0m[0m17:28:35,284 INFO  [org.wildfly.security] (ServerService Thread Pool -- 27) ELY00001: WildFly Elytron version 1.15.20.Final-redhat-00001
2026-12-18T20:29:43.8660853Z [0m[0m17:28:35,759 INFO  [org.jboss.as.controller.management-deprecated] (ServerService Thread Pool -- 4) WFLYCTL0033: Extension 'security' is deprecated and may not be supported in future versions
2026-12-18T20:29:43.8661278Z [0m[0m17:28:36,666 INFO  [org.jboss.as.repository] (ServerService Thread Pool -- 7) WFLYDR0001: Content added at location /opt/jboss/standalone/data/content/35/100a3f0899551e27af8fed4a3414619a4663b3/content
2026-12-18T20:29:43.8661679Z [0m[0m17:28:36,691 INFO  [org.jboss.as.repository] (ServerService Thread Pool -- 7) WFLYDR0001: Content added at location /opt/jboss/standalone/data/content/69/6238ad951116c324c52253465205d5d5e5a2bc/content
2026-12-18T20:29:43.8662062Z [0m[0m17:28:36,763 INFO  [org.jboss.as.server] (Controller Boot Thread) WFLYSRV0039: Creating http management service using socket-binding (management-http)
2026-12-18T20:29:43.8662361Z [0m[0m17:28:36,772 INFO  [org.xnio] (MSC service thread 1-1) XNIO version 3.8.11.SP1-redhat-00001
2026-12-18T20:29:43.8662654Z [0m[0m17:28:36,776 INFO  [org.xnio.nio] (MSC service thread 1-1) XNIO NIO Implementation Version 3.8.11.SP1-redhat-00001
2026-12-18T20:29:43.8663002Z [0m[0m17:28:36,869 INFO  [org.wildfly.extension.io] (ServerService Thread Pool -- 50) WFLYIO001: Worker 'default' has auto-configured to 2 IO threads with 16 max task threads based on your 1 available processors
2026-12-18T20:29:43.8663361Z [0m[0m17:28:36,869 INFO  [org.jboss.as.clustering.infinispan] (ServerService Thread Pool -- 49) WFLYCLINF0001: Activating Infinispan subsystem.
2026-12-18T20:29:43.8663691Z [0m[0m17:28:36,870 INFO  [org.jboss.as.jaxrs] (ServerService Thread Pool -- 51) WFLYRS0016: RESTEasy version 3.15.8.Final-redhat-00001
2026-12-18T20:29:43.8664068Z [0m[0m17:28:36,957 INFO  [org.wildfly.extension.health] (ServerService Thread Pool -- 48) WFLYHEALTH0001: Activating Base Health Subsystem
2026-12-18T20:29:43.8664377Z [0m[0m17:28:36,958 INFO  [org.jboss.as.naming] (ServerService Thread Pool -- 59) WFLYNAM0001: Activating Naming Subsystem
2026-12-18T20:29:43.8664677Z [0m[0m17:28:36,959 INFO  [org.jboss.as.jsf] (ServerService Thread Pool -- 56) WFLYJSF0007: Activated the following Jakarta Server Faces Implementations: [main]
2026-12-18T20:29:43.8665002Z [0m[0m17:28:36,962 INFO  [org.jboss.as.webservices] (ServerService Thread Pool -- 68) WFLYWS0002: Activating WebServices Extension
2026-12-18T20:29:43.8665319Z [0m[0m17:28:36,963 INFO  [org.wildfly.extension.metrics] (ServerService Thread Pool -- 58) WFLYMETRICS0001: Activating Base Metrics Subsystem
2026-12-18T20:29:43.8665674Z [0m[0m17:28:37,172 INFO  [org.jboss.as.connector] (MSC service thread 1-2) WFLYJCA0009: Starting Jakarta Connectors Subsystem (WildFly/IronJacamar 1.5.15.Final-redhat-00001)
2026-12-18T20:29:43.8666005Z [0m[0m17:28:37,271 INFO  [org.jboss.remoting] (MSC service thread 1-1) JBoss Remoting version 5.0.27.Final-redhat-00001
2026-12-18T20:29:43.8666425Z [0m[0m17:28:37,279 INFO  [org.jboss.as.connector.subsystems.datasources] (ServerService Thread Pool -- 40) WFLYJCA0005: Deploying non-JDBC-compliant driver class org.postgresql.Driver (version 42.2)
2026-12-18T20:29:43.8666796Z [0m[0m17:28:37,457 INFO  [org.wildfly.extension.undertow] (MSC service thread 1-1) WFLYUT0003: Undertow 2.2.28.SP1-redhat-00001 starting
2026-12-18T20:29:43.8667242Z [0m[0m17:28:37,461 INFO  [org.wildfly.extension.undertow] (ServerService Thread Pool -- 67) WFLYUT0014: Creating file handler for path '/opt/jboss/welcome-content' with options [directory-listing: 'false', follow-symlink: 'false', case-sensitive: 'true', safe-symlink-paths: '[]']
2026-12-18T20:29:43.8668163Z [0m[0m17:28:37,462 INFO  [org.jboss.as.connector.deployers.jdbc] (MSC service thread 1-2) WFLYJCA0018: Started Driver service with driver-name = postgresql
2026-12-18T20:29:43.8668564Z [0m[0m17:28:37,559 INFO  [org.jboss.as.ejb3] (MSC service thread 1-1) WFLYEJB0481: Strict pool slsb-strict-max-pool is using a max instance size of 16 (per class), which is derived from thread worker pool sizing.
2026-12-18T20:29:43.8669031Z [0m[0m17:28:37,559 INFO  [org.jboss.as.ejb3] (MSC service thread 1-2) WFLYEJB0482: Strict pool mdb-strict-max-pool is using a max instance size of 4 (per class), which is derived from the number of CPUs on this host.
2026-12-18T20:29:43.8669405Z [0m[0m17:28:37,559 INFO  [org.jboss.as.naming] (MSC service thread 1-1) WFLYNAM0003: Starting Naming Service
2026-12-18T20:29:43.8669839Z [0m[0m17:28:37,569 INFO  [org.jboss.as.mail.extension] (MSC service thread 1-1) WFLYMAIL0001: Bound mail session [java:jboss/mail/Default]
2026-12-18T20:29:43.8670448Z [0m[33m17:28:37,758 WARN  [org.wildfly.extension.elytron] (MSC service thread 1-2) WFLYELY00023: KeyStore file '/opt/jboss/standalone/configuration/application.keystore' does not exist. Used blank.
2026-12-18T20:29:43.8670920Z [0m[33m17:28:37,865 WARN  [org.wildfly.extension.elytron] (MSC service thread 1-1) WFLYELY01084: KeyStore /opt/jboss/standalone/configuration/application.keystore not found, it will be auto generated on first use with a self-signed certificate for host localhost
2026-12-18T20:29:43.8671291Z [0m[0m17:28:37,873 INFO  [org.wildfly.extension.undertow] (MSC service thread 1-2) WFLYUT0012: Started server default-server.
2026-12-18T20:29:43.8671577Z [0m[0m17:28:37,964 INFO  [org.wildfly.extension.undertow] (MSC service thread 1-2) Queuing requests.
2026-12-18T20:29:43.8671887Z [0m[0m17:28:37,966 INFO  [org.wildfly.extension.undertow] (MSC service thread 1-2) WFLYUT0018: Host default-host starting
2026-12-18T20:29:43.8672192Z [0m[0m17:28:38,066 INFO  [org.wildfly.extension.undertow] (MSC service thread 1-2) WFLYUT0006: Undertow HTTP listener default listening on 0.0.0.0:8080
2026-12-18T20:29:43.8672584Z [0m[0m17:28:38,070 INFO  [org.jboss.as.ejb3] (MSC service thread 1-2) WFLYEJB0493: Jakarta Enterprise Beans subsystem suspension complete
2026-12-18T20:29:43.8672918Z [0m[0m17:28:38,267 INFO  [org.wildfly.extension.undertow] (MSC service thread 1-2) WFLYUT0006: Undertow HTTPS listener https listening on 0.0.0.0:8443
2026-12-18T20:29:43.8673288Z [0m[0m17:28:38,274 INFO  [org.jboss.as.patching] (MSC service thread 1-2) WFLYPAT0050: JBoss EAP cumulative patch ID is: jboss-eap-7.4.14.CP, one-off patches include: none
2026-12-18T20:29:43.8673715Z [0m[0m17:28:38,480 INFO  [org.jboss.as.server.deployment] (MSC service thread 1-1) WFLYSRV0027: Starting deployment of "postgresql-42.7.10.jar" (runtime-name: "postgresql-42.7.10.jar")
2026-12-18T20:29:43.8674135Z [0m[0m17:28:38,480 INFO  [org.jboss.as.server.deployment] (MSC service thread 1-2) WFLYSRV0027: Starting deployment of "sipii-jboss-internet-novo.war" (runtime-name: "sipii-jboss-internet-novo.war")
2026-12-18T20:29:43.8674494Z [0m[0m17:28:38,482 INFO  [org.jboss.as.server.deployment.scanner] (MSC service thread 1-1) WFLYDS0013: Started FileSystemDeploymentService for directory /opt/jboss/standalone/deployments
2026-12-18T20:29:43.8674856Z [0m[33m17:28:38,482 WARN  [org.jboss.as.remoting] (MSC service thread 1-1) ****** All authentication is ANONYMOUS for org.jboss.as.remoting.RemotingHttpUpgradeService
2026-12-18T20:29:43.8675225Z [0m[0m17:28:38,661 INFO  [org.jboss.ws.common.management] (MSC service thread 1-2) JBWS022052: Starting JBossWS 5.4.9.Final-redhat-00001 (Apache CXF 3.4.10.redhat-00001) 
2026-12-18T20:29:43.8675583Z [0m[0m17:28:39,167 INFO  [org.jboss.as.connector.subsystems.datasources] (MSC service thread 1-1) WFLYJCA0001: Bound data source [java:jboss/postgres/icodb001]
2026-12-18T20:29:43.8676215Z [0m[0m17:28:39,167 INFO  [org.jboss.as.connector.subsystems.datasources] (MSC service thread 1-1) WFLYJCA0001: Bound data source [java:jboss/postgresql/SIPIIDB]
2026-12-18T20:29:43.8677103Z [0m[0m17:28:39,775 INFO  [org.jboss.as.connector.deployers.jdbc] (MSC service thread 1-1) WFLYJCA0005: Deploying non-JDBC-compliant driver class org.postgresql.Driver (version 42.7)
2026-12-18T20:29:43.8677438Z [0m[0m17:28:39,782 INFO  [org.jboss.as.connector.deployers.jdbc] (MSC service thread 1-1) WFLYJCA0018: Started Driver service with driver-name = postgresql-42.7.10.jar
2026-12-18T20:29:43.8677871Z [0m[0m17:28:40,581 INFO  [org.infinispan.CONTAINER] (ServerService Thread Pool -- 71) ISPN000128: Infinispan version: Infinispan 'Corona Extra' 11.0.18.Final-redhat-00001
2026-12-18T20:29:43.8678268Z [0m[0m17:28:40,679 INFO  [org.infinispan.CONFIG] (MSC service thread 1-2) ISPN000152: Passivation configured without an eviction policy being selected. Only manually evicted entities will be passivated.
2026-12-18T20:29:43.8678666Z [0m[0m17:28:40,680 INFO  [org.infinispan.CONFIG] (MSC service thread 1-2) ISPN000152: Passivation configured without an eviction policy being selected. Only manually evicted entities will be passivated.
2026-12-18T20:29:43.8679079Z [0m[0m17:28:40,872 INFO  [org.infinispan.PERSISTENCE] (ServerService Thread Pool -- 71) ISPN000556: Starting user marshaller 'org.wildfly.clustering.infinispan.spi.marshalling.InfinispanProtoStreamMarshaller'
2026-12-18T20:29:43.8679507Z [0m[0m17:28:41,279 INFO  [org.jboss.weld.deployer] (MSC service thread 1-2) WFLYWELD0003: Processing weld deployment sipii-jboss-internet-novo.war
2026-12-18T20:29:43.8680004Z [0m[0m17:28:41,281 INFO  [org.jboss.as.clustering.infinispan] (ServerService Thread Pool -- 71) WFLYCLINF0002: Started http-remoting-connector cache from ejb container
2026-12-18T20:29:43.8680511Z [0m[0m17:28:41,461 INFO  [org.hibernate.validator.internal.util.Version] (MSC service thread 1-2) HV000001: Hibernate Validator 6.0.23.Final-redhat-00001
2026-12-18T20:29:43.8680946Z [0m[0m17:28:41,603 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'AlteracaoEstrategiaServiceImpl' in deployment unit 'deployment "sipii-jboss-internet-novo.war"' are as follows:
2026-12-18T20:29:43.8681195Z 
2026-12-18T20:29:43.8681426Z 	java:global/sipii-jboss-internet-novo/AlteracaoEstrategiaServiceImpl!br.gov.caixa.sipii.model.service.AlteracaoEstrategiaService
2026-12-18T20:29:43.8681743Z 	java:app/sipii-jboss-internet-novo/AlteracaoEstrategiaServiceImpl!br.gov.caixa.sipii.model.service.AlteracaoEstrategiaService
2026-12-18T20:29:43.8682019Z 	java:module/AlteracaoEstrategiaServiceImpl!br.gov.caixa.sipii.model.service.AlteracaoEstrategiaService
2026-12-18T20:29:43.8682266Z 	java:global/sipii-jboss-internet-novo/AlteracaoEstrategiaServiceImpl
2026-12-18T20:29:43.8682499Z 	java:app/sipii-jboss-internet-novo/AlteracaoEstrategiaServiceImpl
2026-12-18T20:29:43.8682632Z 	java:module/AlteracaoEstrategiaServiceImpl
2026-12-18T20:29:43.8682716Z 
2026-12-18T20:29:43.8683034Z [0m[0m17:28:41,603 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'FundoRentabilidadeServiceImpl' in deployment unit 'deployment "sipii-jboss-internet-novo.war"' are as follows:
2026-12-18T20:29:43.8683209Z 
2026-12-18T20:29:43.8683431Z 	java:global/sipii-jboss-internet-novo/FundoRentabilidadeServiceImpl!br.gov.caixa.sipii.model.service.FundoRentabilidadeService
2026-12-18T20:29:43.8683742Z 	java:app/sipii-jboss-internet-novo/FundoRentabilidadeServiceImpl!br.gov.caixa.sipii.model.service.FundoRentabilidadeService
2026-12-18T20:29:43.8683968Z 	java:module/FundoRentabilidadeServiceImpl!br.gov.caixa.sipii.model.service.FundoRentabilidadeService
2026-12-18T20:29:43.8684263Z 	java:global/sipii-jboss-internet-novo/FundoRentabilidadeServiceImpl
2026-12-18T20:29:43.8684483Z 	java:app/sipii-jboss-internet-novo/FundoRentabilidadeServiceImpl
2026-12-18T20:29:43.8684614Z 	java:module/FundoRentabilidadeServiceImpl
2026-12-18T20:29:43.8684698Z 
2026-12-18T20:29:43.8685006Z [0m[0m17:28:41,604 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'SegmentoServiceImpl' in deployment unit 'deployment "sipii-jboss-internet-novo.war"' are as follows:
2026-12-18T20:29:43.8685177Z 
2026-12-18T20:29:43.8685381Z 	java:global/sipii-jboss-internet-novo/SegmentoServiceImpl!br.gov.caixa.sipii.model.service.SegmentoService
2026-12-18T20:29:43.8685759Z 	java:app/sipii-jboss-internet-novo/SegmentoServiceImpl!br.gov.caixa.sipii.model.service.SegmentoService
2026-12-18T20:29:43.8685961Z 	java:module/SegmentoServiceImpl!br.gov.caixa.sipii.model.service.SegmentoService
2026-12-18T20:29:43.8686189Z 	java:global/sipii-jboss-internet-novo/SegmentoServiceImpl
2026-12-18T20:29:43.8686517Z 	java:app/sipii-jboss-internet-novo/SegmentoServiceImpl
2026-12-18T20:29:43.8686915Z 	java:module/SegmentoServiceImpl
2026-12-18T20:29:43.8686994Z 
2026-12-18T20:29:43.8687481Z [0m[0m17:28:41,604 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'MensagemServiceImpl' in deployment unit 'deployment "sipii-jboss-internet-novo.war"' are as follows:
2026-12-18T20:29:43.8687803Z 
2026-12-18T20:29:43.8688035Z 	java:global/sipii-jboss-internet-novo/MensagemServiceImpl!br.gov.caixa.sipii.model.service.MensagemService
2026-12-18T20:29:43.8688325Z 	java:app/sipii-jboss-internet-novo/MensagemServiceImpl!br.gov.caixa.sipii.model.service.MensagemService
2026-12-18T20:29:43.8688529Z 	java:module/MensagemServiceImpl!br.gov.caixa.sipii.model.service.MensagemService
2026-12-18T20:29:43.8688732Z 	java:global/sipii-jboss-internet-novo/MensagemServiceImpl
2026-12-18T20:29:43.8688951Z 	java:app/sipii-jboss-internet-novo/MensagemServiceImpl
2026-12-18T20:29:43.8689120Z 	java:module/MensagemServiceImpl
2026-12-18T20:29:43.8689220Z 
2026-12-18T20:29:43.8689529Z [0m[0m17:28:41,604 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'FundoServiceImpl' in deployment unit 'deployment "sipii-jboss-internet-novo.war"' are as follows:
2026-12-18T20:29:43.8689772Z 
2026-12-18T20:29:43.8689971Z 	java:global/sipii-jboss-internet-novo/FundoServiceImpl!br.gov.caixa.sipii.model.service.FundoService
2026-12-18T20:29:43.8690246Z 	java:app/sipii-jboss-internet-novo/FundoServiceImpl!br.gov.caixa.sipii.model.service.FundoService
2026-12-18T20:29:43.8690439Z 	java:module/FundoServiceImpl!br.gov.caixa.sipii.model.service.FundoService
2026-12-18T20:29:43.8690663Z 	java:global/sipii-jboss-internet-novo/FundoServiceImpl
2026-12-18T20:29:43.8690839Z 	java:app/sipii-jboss-internet-novo/FundoServiceImpl
2026-12-18T20:29:43.8690988Z 	java:module/FundoServiceImpl
2026-12-18T20:29:43.8691035Z 
2026-12-18T20:29:43.8691262Z [0m[0m17:28:41,893 INFO  [org.jboss.weld.Version] (MSC service thread 1-2) WELD-000900: 3.1.10 (redhat)
2026-12-18T20:29:43.8691692Z [0m[33m17:28:42,369 WARN  [org.jboss.weld.Bootstrap] (MSC service thread 1-1) WELD-000146: BeforeBeanDiscovery.addAnnotatedType(AnnotatedType<?>) used for class com.sun.faces.flow.FlowDiscoveryCDIHelper is deprecated from CDI 1.1!
2026-12-18T20:29:43.8692087Z [0m[0m17:28:43,197 INFO  [br.gov.caixa.arquitetura.listener.SystemInitConfiguration] (ServerService Thread Pool -- 71) EL Parser configurado: COERCE_TO_ZERO = false
2026-12-18T20:29:43.8692460Z [0m[0m17:28:43,198 INFO  [br.gov.caixa.arquitetura.listener.services.PropertyFileLoader] (ServerService Thread Pool -- 71) Arquivo de propriedades carregado: 0 propriedades
2026-12-18T20:29:43.8692788Z [0m[0m17:28:43,199 INFO  [br.gov.caixa.arquitetura.listener.services.ApplicationPropertiesInitializer] (ServerService Thread Pool -- 71) Sistema configurado: sipii
2026-12-18T20:29:43.8693175Z [0m[0m17:28:43,199 INFO  [br.gov.caixa.arquitetura.listener.services.JBossResourceValidator] (ServerService Thread Pool -- 71) Recurso JBoss adicionado: sipii.jndi = java:jboss/postgresql/SIPIIDB
2026-12-18T20:29:43.8693632Z [0m[0m17:28:43,200 INFO  [br.gov.caixa.arquitetura.listener.services.ApplicationPropertiesInitializer] (ServerService Thread Pool -- 71) Properties publicadas em ApplicationContext.props
2026-12-18T20:29:43.8694044Z [0m[0m17:28:43,257 INFO  [br.gov.caixa.arquitetura.listener.services.ApplicationPropertiesInitializer] (ServerService Thread Pool -- 71) Application properties inicializadas com sucesso: 2 propriedades
2026-12-18T20:29:43.8694537Z [0m[0m17:28:43,257 INFO  [br.gov.caixa.arquitetura.listener.services.PropertyFileLoader] (ServerService Thread Pool -- 71) Arquivo de propriedades carregado: 24 propriedades
2026-12-18T20:29:43.8695092Z [0m[0m17:28:43,258 INFO  [br.gov.caixa.arquitetura.listener.services.SqlPropertiesInitializer] (ServerService Thread Pool -- 71) SQL Properties publicadas em ApplicationContext.sqlProps
2026-12-18T20:29:43.8695471Z [0m[0m17:28:43,258 INFO  [br.gov.caixa.arquitetura.listener.services.SqlPropertiesInitializer] (ServerService Thread Pool -- 71) SQL properties inicializadas com sucesso: 24 queries
2026-12-18T20:29:43.8695790Z [0m[0m17:28:43,258 INFO  [br.gov.caixa.arquitetura.listener.SystemInitConfiguration] (ServerService Thread Pool -- 71) Sistema inicializado com sucesso
2026-12-18T20:29:43.8696133Z [0m[0m17:28:43,287 INFO  [javax.enterprise.resource.webcontainer.jsf.config] (ServerService Thread Pool -- 71) Initializing Mojarra 2.3.14.SP06 for context '/sipii'
2026-12-18T20:29:43.8696583Z [0m[0m17:28:43,901 INFO  [org.wildfly.extension.undertow] (ServerService Thread Pool -- 71) WFLYUT0021: Registered web context: '/sipii' for server 'default-server'
2026-12-18T20:29:43.8696959Z [0m[0m17:28:43,987 INFO  [org.jboss.as.server] (ServerService Thread Pool -- 41) WFLYSRV0010: Deployed "sipii-jboss-internet-novo.war" (runtime-name : "sipii-jboss-internet-novo.war")
2026-12-18T20:29:43.8697320Z [0m[0m17:28:44,057 INFO  [org.jboss.as.server] (ServerService Thread Pool -- 41) WFLYSRV0010: Deployed "postgresql-42.7.10.jar" (runtime-name : "postgresql-42.7.10.jar")
2026-12-18T20:29:43.8697623Z [0m[0m17:28:44,167 INFO  [org.jboss.as.server] (Controller Boot Thread) WFLYSRV0212: Resuming server
2026-12-18T20:29:43.8698040Z [0m[0m17:28:44,169 INFO  [org.jboss.as] (Controller Boot Thread) WFLYSRV0025: JBoss EAP 7.4.14.GA (WildFly Core 15.0.32.Final-redhat-00001) started in 11804ms - Started 600 of 801 services (344 services are lazy, passive or on-demand)
2026-12-18T20:29:43.8698448Z [0m[0m17:28:44,170 INFO  [org.jboss.as] (Controller Boot Thread) WFLYSRV0060: Http management interface listening on http://127.0.0.1:9990/management
2026-12-18T20:29:43.8698791Z [0m[0m17:28:44,170 INFO  [org.jboss.as] (Controller Boot Thread) WFLYSRV0051: Admin console listening on http://127.0.0.1:9990
2026-12-18T20:29:43.8742526Z ##[debug]Exit code 0 received from tool '/usr/bin/bash'
2026-12-18T20:29:43.8742892Z ##[debug]STDIO streams have closed for tool '/usr/bin/bash'
2026-12-18T20:29:43.8749312Z ##[debug]task result: Succeeded
2026-12-18T20:29:43.8750965Z ##[debug]Processed: ##vso[task.complete result=Succeeded;done=true;]
2026-12-18T20:29:43.8787395Z ##[section]Finishing: Logs da Aplicação

