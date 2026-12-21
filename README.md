2026-12-21 19:38:14,579 INFO Getting secrets just once, POLLING_WAIT_BETWEEN_REQUESTS_MINUTES was not configured
2026-12-21 19:38:14,579 INFO (10401380-fd76-11f1-9047-0a581902117a) APP VERSION: 2.1.0
2026-12-21 19:38:14,580 INFO (10401380-fd76-11f1-9047-0a581902117a) Starting Execution...10401380-fd76-11f1-9047-0a581902117a
2026-12-21 19:38:14,580 INFO (10401380-fd76-11f1-9047-0a581902117a) You are using: <,> as List delimiter
2026-12-21 19:38:14,580 WARNING (10401380-fd76-11f1-9047-0a581902117a) InsecureRequestWarning: Unverified HTTPS request is being made to host https://sicsn.caixa/BeyondTrust/api/public/v3'. Adding certificate verification isstrongly advised. See: https://urllib3.readthedocs.io/en/1.26.x/advanced-usage.html#ssl-warnings
2026-12-21 19:38:14,580 INFO (10401380-fd76-11f1-9047-0a581902117a) Certificate was not configured
2026-12-21 19:38:14,583 DEBUG (10401380-fd76-11f1-9047-0a581902117a) How long to wait for the server to connect and send data before giving up: connection timeout: 30 seconds, request timeout 30 seconds
2026-12-21 19:38:14,583 WARNING (10401380-fd76-11f1-9047-0a581902117a) verify_ca=false is insecure, it instructs the caller to not verify the certificate authority when making API calls.
2026-12-21 19:38:14,632 INFO (10401380-fd76-11f1-9047-0a581902117a) Calling sign_app_in endpoint: https://sicsn.caixa/BeyondTrust/api/public/v3
2026-12-21 19:38:14,671 ERROR (10401380-fd76-11f1-9047-0a581902117a) Please check credentials (API key/client credentials), error "Failed to authenticate due to one or more authentication rules."


2026-12-21T19:38:07.8238430Z ##[debug]Evaluating condition for step: 'Configurando IP de Saída - deploymentconfig'
2026-12-21T19:38:07.8238986Z ##[debug]Evaluating: and(eq(variables['kind'], 'deploymentconfig'), succeeded())
2026-12-21T19:38:07.8239158Z ##[debug]Evaluating and:
2026-12-21T19:38:07.8239308Z ##[debug]..Evaluating eq:
2026-12-21T19:38:07.8239453Z ##[debug]....Evaluating indexer:
2026-12-21T19:38:07.8239606Z ##[debug]......Evaluating variables:
2026-12-21T19:38:07.8239784Z ##[debug]......=> Object
2026-12-21T19:38:07.8239942Z ##[debug]......Evaluating String:
2026-12-21T19:38:07.8240105Z ##[debug]......=> 'kind'
2026-12-21T19:38:07.8240376Z ##[debug]....=> 'deploymentconfig'
2026-12-21T19:38:07.8240541Z ##[debug]....Evaluating String:
2026-12-21T19:38:07.8240787Z ##[debug]....=> 'deploymentconfig'
2026-12-21T19:38:07.8240933Z ##[debug]..=> True
2026-12-21T19:38:07.8241074Z ##[debug]..Evaluating succeeded:
2026-12-21T19:38:07.8241302Z ##[debug]..=> True
2026-12-21T19:38:07.8241412Z ##[debug]=> True
2026-12-21T19:38:07.8241843Z ##[debug]Expanded: and(eq('deploymentconfig', 'deploymentconfig'), True)
2026-12-21T19:38:07.8242028Z ##[debug]Result: True
2026-12-21T19:38:07.8242226Z ##[section]Starting: Configurando IP de Saída - deploymentconfig
2026-12-21T19:38:07.8245288Z ==============================================================================
2026-12-21T19:38:07.8245366Z Task         : Bash
2026-12-21T19:38:07.8245411Z Description  : Run a Bash script on macOS, Linux, or Windows
2026-12-21T19:38:07.8245493Z Version      : 3.227.0
2026-12-21T19:38:07.8245537Z Author       : Microsoft Corporation
2026-12-21T19:38:07.8245589Z Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/utility/bash
2026-12-21T19:38:07.8245682Z ==============================================================================
2026-12-21T19:38:07.8826975Z ##[debug]Using node path: /opt/ads-agent/externals/node16/bin/node
2026-12-21T19:38:07.9535060Z ##[debug]agent.TempDirectory=/opt/ads-agent/_work/_temp
2026-12-21T19:38:07.9546388Z ##[debug]loading inputs and endpoints
2026-12-21T19:38:07.9556254Z ##[debug]loading INPUT_TARGETTYPE
2026-12-21T19:38:07.9563652Z ##[debug]loading INPUT_FILEPATH
2026-12-21T19:38:07.9565056Z ##[debug]loading INPUT_SCRIPT
2026-12-21T19:38:07.9565649Z ##[debug]loading INPUT_WORKINGDIRECTORY
2026-12-21T19:38:07.9566298Z ##[debug]loading INPUT_FAILONSTDERR
2026-12-21T19:38:07.9567027Z ##[debug]loading ENDPOINT_AUTH_SYSTEMVSSCONNECTION
2026-12-21T19:38:07.9567803Z ##[debug]loading ENDPOINT_AUTH_SCHEME_SYSTEMVSSCONNECTION
2026-12-21T19:38:07.9569844Z ##[debug]loading ENDPOINT_AUTH_PARAMETER_SYSTEMVSSCONNECTION_ACCESSTOKEN
2026-12-21T19:38:07.9575279Z ##[debug]loading SECRET_PW_ISILON
2026-12-21T19:38:07.9576674Z ##[debug]loading SECRET_BT_SECRETS_PATH
2026-12-21T19:38:07.9578341Z ##[debug]loading SECRET_PW_ALOCAIP
2026-12-21T19:38:07.9580641Z ##[debug]loading SECRET_OKD_4_TOKEN
2026-12-21T19:38:07.9582801Z ##[debug]loading SECRET_AZPAT
2026-12-21T19:38:07.9583527Z ##[debug]loading SECRET_PASS_ORACLE
2026-12-21T19:38:07.9583902Z ##[debug]loading SECRET__ENV_SMTP_USERNAME
2026-12-21T19:38:07.9584586Z ##[debug]loading SECRET_OKD_TOKEN_REGISTRY
2026-12-21T19:38:07.9585283Z ##[debug]loading SECRET_FORTIFY_PASS
2026-12-21T19:38:07.9585886Z ##[debug]loading SECRET_PASSWORD_CGC
2026-12-21T19:38:07.9586427Z ##[debug]loading SECRET_TOKEN_CRQ
2026-12-21T19:38:07.9586987Z ##[debug]loading SECRET_ALOCAIP_SENHA
2026-12-21T19:38:07.9589626Z ##[debug]loading SECRET_OKD_TOKEN_KAFKA
2026-12-21T19:38:07.9589878Z ##[debug]loading SECRET_GRAYLOG_PASSWORD
2026-12-21T19:38:07.9590137Z ##[debug]loading SECRET_BT_CLIENT_SECRET
2026-12-21T19:38:07.9590397Z ##[debug]loading SECRET_FORTIFY_APITOKEN
2026-12-21T19:38:07.9590902Z ##[debug]loading SECRET_CLI_SER_SCRT
2026-12-21T19:38:07.9591505Z ##[debug]loaded 25
2026-12-21T19:38:07.9596952Z ##[debug]Agent.ProxyUrl=undefined
2026-12-21T19:38:07.9597731Z ##[debug]Agent.CAInfo=undefined
2026-12-21T19:38:07.9598050Z ##[debug]Agent.ClientCert=undefined
2026-12-21T19:38:07.9598310Z ##[debug]Agent.SkipCertValidation=True
2026-12-21T19:38:07.9611660Z ##[debug]check path : /opt/ads-agent/_work/_tasks/Bash_6c731c3c-3c68-459a-a5c9-bde6e6595b5b/3.227.0/task.json
2026-12-21T19:38:07.9613575Z ##[debug]adding resource file: /opt/ads-agent/_work/_tasks/Bash_6c731c3c-3c68-459a-a5c9-bde6e6595b5b/3.227.0/task.json
2026-12-21T19:38:07.9613889Z ##[debug]system.culture=en-US
2026-12-21T19:38:07.9622408Z ##[debug]failOnStderr=false
2026-12-21T19:38:07.9623220Z ##[debug]workingDirectory=/opt/ads-agent/_work/r91/a
2026-12-21T19:38:07.9623496Z ##[debug]check path : /opt/ads-agent/_work/r91/a
2026-12-21T19:38:07.9623979Z ##[debug]targetType=inline
2026-12-21T19:38:07.9624233Z ##[debug]bashEnvValue=undefined
2026-12-21T19:38:07.9626696Z ##[debug]script=#!/bin/bash
# to do: refatorar para atender ambas necessidades deployment x deploymentconfig em uma task só
set -e

ALOCAIP_SITE=CTC
ALOCAIP_VERTICAL="Desenvolvimento"
ALOCAIP_AMBIENTE=Aplicacao
ALOCAIP_UNIDADE=CEPTI
ALOCAIP_RED_NUM=4995
ALOCAIP_INICIO_RANGE=10.116.209.0
ALOCAIP_FIM_RANGE=10.116.215.250

echo "ALOCAIP_SITE: $ALOCAIP_SITE"
echo "ALOCAIP_VERTICAL: $ALOCAIP_VERTICAL"
echo "ALOCAIP_AMBIENTE: $ALOCAIP_AMBIENTE"
echo "ALOCAIP_UNIDADE: $ALOCAIP_UNIDADE"
echo "ALOCAIP_RED_NUM: $ALOCAIP_RED_NUM"
echo "ALOCAIP_INICIO_RANGE: $ALOCAIP_INICIO_RANGE"
echo "ALOCAIP_FIM_RANGE: $ALOCAIP_FIM_RANGE"

is_set=`oc get netnamespaces -l projeto=siifx-des -o=jsonpath='{.items[0].egressIPs}' | tr -d []`

if [[ -n $is_set ]]
then
   echo "O IP de Saída do projeto: siifx-des já estava configurado com o IP: $is_set"
else
   echo "Iniciando Configuração do EgressIP no projeto siifx-des"
   echo "Alocando o IP na API https://api.alocaip.telecom.caixa"

  response_alocaip=`curl -kfSL -w "%{http_code}" --location --request POST ''https://api.alocaip.telecom.caixa'/ApiAlocaIP/Gerar' \
    --header 'Content-Type: application/json' \
    --header 'Content-Type: text/plain' \
    --data '{"id":"'"C&t@d02"'",
    "senha":"'***'",
    "site":"'$ALOCAIP_SITE'",
    "vertical":"'"$ALOCAIP_VERTICAL"'",
    "ambiente":"'$ALOCAIP_AMBIENTE'",
    "unidade":"'$ALOCAIP_UNIDADE'",
    "categoria":"'Linux'",
    "descricao":"[Esteira Agil] Projeto OKD - 'siifx-des'",
    "red_num":"'$ALOCAIP_RED_NUM'",
    "par":"S",
    "parCriado":"S",
    "inicioRange":"'$ALOCAIP_INICIO_RANGE'",
    "fimRange":"'$ALOCAIP_FIM_RANGE'"
  }'`

  status_code=`echo $response_alocaip | awk -F} '{print $NF}'`
  if [[ $status_code != 200 ]]
  then
    echo "[ERROR] Ocorreu um erro na geração do IP status_code $status_code"
    exit 1
  else
    ip_alocado=`echo "${response_alocaip::-3}" | jq -r '.Gerar[1]'`
    ## Verificando se o IP alocado via AlocaIP já está configurado em algum projeto
    for ips_saida in `oc get netnamespaces -o=jsonpath='{range .items[*]}{@.egressIPs}{"\n"}' | tr -sd [] '\n'`
    do
      if [[ $ips_saida == $ip_alocado ]]
      then
        projeto_ip=`oc get netnamespaces | grep $ip_alocado | awk '{print $1}'`
        echo "[ERROR] O IP adquirido via alocaIP: $ip_alocado já está configurado para o projeto $projeto_ip no OKD"
        exit 1
      fi
    done
    echo "Configurando o IP de Saída: $ip_alocado para o projeto: siifx-des"
    oc patch netnamespace siifx-des --type=merge -p '{"egressIPs": ["'$ip_alocado'"]}'
  fi
fi
2026-12-21T19:38:07.9633612Z Generating script.
2026-12-21T19:38:07.9635387Z ##[debug]which 'bash'
2026-12-21T19:38:07.9641576Z ##[debug]found: '/usr/bin/bash'
2026-12-21T19:38:07.9642014Z ##[debug]Agent.Version=3.236.1
2026-12-21T19:38:07.9642283Z ##[debug]agent.tempDirectory=/opt/ads-agent/_work/_temp
2026-12-21T19:38:07.9642558Z ##[debug]check path : /opt/ads-agent/_work/_temp
2026-12-21T19:38:07.9644495Z ========================== Starting Command Output ===========================
2026-12-21T19:38:07.9645553Z ##[debug]which '/usr/bin/bash'
2026-12-21T19:38:07.9646432Z ##[debug]found: '/usr/bin/bash'
2026-12-21T19:38:07.9647004Z ##[debug]/usr/bin/bash arg: /opt/ads-agent/_work/_temp/b0023ef7-665f-40da-b87d-87ab9bf64421.sh
2026-12-21T19:38:07.9649465Z ##[debug]exec tool: /usr/bin/bash
2026-12-21T19:38:07.9650202Z ##[debug]arguments:
2026-12-21T19:38:07.9650456Z ##[debug]   /opt/ads-agent/_work/_temp/b0023ef7-665f-40da-b87d-87ab9bf64421.sh
2026-12-21T19:38:07.9651706Z [command]/usr/bin/bash /opt/ads-agent/_work/_temp/b0023ef7-665f-40da-b87d-87ab9bf64421.sh
2026-12-21T19:38:07.9731113Z ALOCAIP_SITE: CTC
2026-12-21T19:38:07.9731315Z ALOCAIP_VERTICAL: Desenvolvimento
2026-12-21T19:38:07.9731435Z ALOCAIP_AMBIENTE: Aplicacao
2026-12-21T19:38:07.9731573Z ALOCAIP_UNIDADE: CEPTI
2026-12-21T19:38:07.9731697Z ALOCAIP_RED_NUM: 4995
2026-12-21T19:38:07.9731829Z ALOCAIP_INICIO_RANGE: 10.116.209.0
2026-12-21T19:38:07.9731965Z ALOCAIP_FIM_RANGE: 10.116.215.250
2026-12-21T19:38:08.2177633Z O IP de Saída do projeto: siifx-des já estava configurado com o IP: "10.116.220.69"
2026-12-21T19:38:08.2188908Z ##[debug]Exit code 0 received from tool '/usr/bin/bash'
2026-12-21T19:38:08.2193116Z ##[debug]STDIO streams have closed for tool '/usr/bin/bash'
2026-12-21T19:38:08.2198055Z ##[debug]task result: Succeeded
2026-12-21T19:38:08.2200623Z ##[debug]Processed: ##vso[task.complete result=Succeeded;done=true;]
2026-12-21T19:38:08.2233468Z ##[section]Finishing: Configurando IP de Saída - deploymentconfig




lucas falou que ta pegado oputro ip la

Geovane Alessandro dos Santos Freitas
16:38
Good job.
Jesse Mouta Pereira Batista
16:38
Ixi, eu nem estou carregando aqui agora, já terminou.
Chegou aí não, Lucas, também não, né?
Lucas Vinicius de Almeida Santos
16:38
Not the key, yes sir.
Jesse Mouta Pereira Batista
16:38
Mm.
Lucas Vinicius de Almeida Santos
16:38
Nessa última hora não tem hora nenhum.
Jesse Mouta Pereira Batista
16:38
Achei bem estranho aqui que ele já
Thirty-eight geral for out.
Lucas Vinicius de Almeida Santos
16:38
Take the egg GG.
Jesse Mouta Pereira Batista
16:38
Não, beleza. Ele deu o mesmo erro aqui. Oh, não foi encontrado. Você atualizou, não é?
Lucas Vinicius de Almeida Santos
16:39
Ó, tem um IP que bateu aqui, foi? Deixa eu ver, 438. Acho que ele tá pegando outro IP aí, velho.
Jesse Mouta Pereira Batista
16:39
I got it.
Mm.
Lucas Vinicius de Almeida Santos
16:39
ele pegou um IP 10 116 20857 pela hora que eu tô olhando entendeu ele pegou 438 ele bateu aqui faz o seguinte eu vou colocar esse cara lá na api só pra gente ver que eu acho que de alguma forma tá tendo aquele problema dele pegar o IP do node é certo
Jesse Mouta Pereira Batista
16:39
bora ver aqui
tá pegando
Lucas Vinicius de Almeida Santos
16:39
Se for isso, né?
Jesse Mouta Pereira Batista
16:39
É, a gente vai ter que dar uma olhada naquela, acho que naquela ocasião lá, Lucas, acho que tinha algum servidor que tava desligado.
Aí ele é isso.
Lucas Vinicius de Almeida Santos
16:39
É, não teve isso do também, só que eu lembro que teve um outro caso. Não sei se velho, estão me ligando aqui. Espera aí rapidão, mas.
Jesse Mouta Pereira Batista
16:39
Beleza.

