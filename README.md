passou 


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
SIDIS-internet-backend
/
SIDIS-internet-backend-1.0.0.57-SNAPSHOT(5)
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
SIDIS-internet-backend

SIDIS-internet-backend-1.0.0.57-SNAPSHOT(5)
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
Started: 01/12/2026, 21:14:57
Pool:
Release-Linux
·
Agent: cadsvaprlx068.intra.caixa.gov.br

1m 41s

Initialize job
·
succeeded
<1s

Pre-job: Download secure file
·
succeeded
<1s

Pre-job: Download secure file
·
succeeded
<1s

Pre-job: Download secure file
·
succeeded
<1s

Pre-job: Download secure file
·
succeeded
<1s

Download Artifacts
·
succeeded
1 warning
<1s

Exportando as variáveis do arquivo Trust Store
·
succeeded
<1s

Valida Variáveis Obrigatórias
·
succeeded
<1s

Recuperando URL Pacote Nexus
·
succeeded
1s

Recupera Pacote
·
succeeded
<1s

Recuperando nome do repositório
·
succeeded
1s

Convertendo Minúsculo e Definindo nome do Projeto/Repositório
·
succeeded
<1s

Corrigindo Codificação Arquivos dos2unix
·
succeeded
<1s

Alterando Valores placeholders nos arquivos de config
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
1s

Recupera VEC
·
succeeded
1s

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
1s

Criando Rota Customizada
·
succeeded
<1s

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

Excluindo Secret ACcaixav4
·
succeeded
<1s

Criando o Secret ACcaixav4
·
succeeded
<1s

Adicionando Multiplas Secrets
·
succeeded
6s

VAULT_OKD
·
succeeded
1s

Excluindo ConfigMap jboss-config
·
succeeded
<1s

Excluindo ConfigMap java-config
·
succeeded
<1s

Criando o ConfigMap jboss-config
·
succeeded
<1s

Criando o ConfigMap java-config
·
succeeded
<1s

Configurando o ConfigMap jboss-config
·
succeeded
<1s

Configurando o ConfigMap java-config
·
succeeded

<1s

Executando Tag na Imagem do ambiente de build OKD3, OKD4 e OCP
·
succeeded
21s

Concedendo Acesso OKD
·
succeeded
1s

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
14s

Logs da Aplicação
·
succeeded
<1s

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
Row 2

164 pipelines found

Select a release pipeline to view its releases

8 pipelines found

Select a release pipeline to view its releases

5 pipelines found

Row 3

Row 2

Showing 16 deployments

Row 2

Expanded

Row 3

Collapsed

Row 2



2026-12-02T00:16:10.4880397Z ##[debug]Evaluating condition for step: 'Logs da Aplicação'
2026-12-02T00:16:10.4881139Z ##[debug]Evaluating: always()
2026-12-02T00:16:10.4881314Z ##[debug]Evaluating always:
2026-12-02T00:16:10.4884536Z ##[debug]=> True
2026-12-02T00:16:10.4884857Z ##[debug]Result: True
2026-12-02T00:16:10.4885093Z ##[section]Starting: Logs da Aplicação
2026-12-02T00:16:10.4888627Z ==============================================================================
2026-12-02T00:16:10.4888707Z Task         : Bash
2026-12-02T00:16:10.4888761Z Description  : Run a Bash script on macOS, Linux, or Windows
2026-12-02T00:16:10.4888825Z Version      : 3.227.0
2026-12-02T00:16:10.4888870Z Author       : Microsoft Corporation
2026-12-02T00:16:10.4888931Z Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/utility/bash
2026-12-02T00:16:10.4889004Z ==============================================================================
2026-12-02T00:16:10.5258390Z ##[debug]Using node path: /opt/ads-agent/externals/node16/bin/node
2026-12-02T00:16:10.6030668Z ##[debug]agent.TempDirectory=/opt/ads-agent/_work/_temp
2026-12-02T00:16:10.6037867Z ##[debug]loading inputs and endpoints
2026-12-02T00:16:10.6041637Z ##[debug]loading INPUT_TARGETTYPE
2026-12-02T00:16:10.6049688Z ##[debug]loading INPUT_FILEPATH
2026-12-02T00:16:10.6050957Z ##[debug]loading INPUT_SCRIPT
2026-12-02T00:16:10.6051772Z ##[debug]loading INPUT_WORKINGDIRECTORY
2026-12-02T00:16:10.6052475Z ##[debug]loading INPUT_FAILONSTDERR
2026-12-02T00:16:10.6055677Z ##[debug]loading ENDPOINT_AUTH_SYSTEMVSSCONNECTION
2026-12-02T00:16:10.6056955Z ##[debug]loading ENDPOINT_AUTH_SCHEME_SYSTEMVSSCONNECTION
2026-12-02T00:16:10.6059184Z ##[debug]loading ENDPOINT_AUTH_PARAMETER_SYSTEMVSSCONNECTION_ACCESSTOKEN
2026-12-02T00:16:10.6066136Z ##[debug]loading SECRET_BT_CLIENT_SECRET
2026-12-02T00:16:10.6069056Z ##[debug]loading SECRET_OKD_TOKEN_REGISTRY
2026-12-02T00:16:10.6071576Z ##[debug]loading SECRET_OKD_TOKEN_KAFKA
2026-12-02T00:16:10.6074145Z ##[debug]loading SECRET_KEYSTORE_PASSWORD
2026-12-02T00:16:10.6076493Z ##[debug]loading SECRET_OKD_4_TOKEN
2026-12-02T00:16:10.6078912Z ##[debug]loading SECRET_ALOCAIP_SENHA
2026-12-02T00:16:10.6079666Z ##[debug]loading SECRET_AZPAT
2026-12-02T00:16:10.6080536Z ##[debug]loading SECRET_BT_SECRETS_PATH
2026-12-02T00:16:10.6081671Z ##[debug]loading SECRET_FORTIFY_PASS
2026-12-02T00:16:10.6081979Z ##[debug]loading SECRET_TOKEN_CRQ
2026-12-02T00:16:10.6082471Z ##[debug]loading SECRET_PASSWORD_CGC
2026-12-02T00:16:10.6085053Z ##[debug]loading SECRET_FORTIFY_APITOKEN
2026-12-02T00:16:10.6086062Z ##[debug]loading SECRET_GRAYLOG_PASSWORD
2026-12-02T00:16:10.6086819Z ##[debug]loading SECRET_DATASOURCE_PASSWORD
2026-12-02T00:16:10.6089036Z ##[debug]loaded 22
2026-12-02T00:16:10.6093847Z ##[debug]Agent.ProxyUrl=undefined
2026-12-02T00:16:10.6094218Z ##[debug]Agent.CAInfo=undefined
2026-12-02T00:16:10.6094563Z ##[debug]Agent.ClientCert=undefined
2026-12-02T00:16:10.6094817Z ##[debug]Agent.SkipCertValidation=True
2026-12-02T00:16:10.6110335Z ##[debug]check path : /opt/ads-agent/_work/_tasks/Bash_6c731c3c-3c68-459a-a5c9-bde6e6595b5b/3.227.0/task.json
2026-12-02T00:16:10.6112533Z ##[debug]adding resource file: /opt/ads-agent/_work/_tasks/Bash_6c731c3c-3c68-459a-a5c9-bde6e6595b5b/3.227.0/task.json
2026-12-02T00:16:10.6112824Z ##[debug]system.culture=en-US
2026-12-02T00:16:10.6123962Z ##[debug]failOnStderr=false
2026-12-02T00:16:10.6124939Z ##[debug]workingDirectory=/opt/ads-agent/_work/r19902/a
2026-12-02T00:16:10.6125208Z ##[debug]check path : /opt/ads-agent/_work/r19902/a
2026-12-02T00:16:10.6126303Z ##[debug]targetType=inline
2026-12-02T00:16:10.6127772Z ##[debug]bashEnvValue=undefined
2026-12-02T00:16:10.6128950Z ##[debug]script=#!/bin/bash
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
2026-12-02T00:16:10.6138985Z Generating script.
2026-12-02T00:16:10.6141001Z ##[debug]which 'bash'
2026-12-02T00:16:10.6146415Z ##[debug]found: '/bin/bash'
2026-12-02T00:16:10.6146882Z ##[debug]Agent.Version=3.225.2
2026-12-02T00:16:10.6147223Z ##[debug]agent.tempDirectory=/opt/ads-agent/_work/_temp
2026-12-02T00:16:10.6147489Z ##[debug]check path : /opt/ads-agent/_work/_temp
2026-12-02T00:16:10.6151658Z ========================== Starting Command Output ===========================
2026-12-02T00:16:10.6153162Z ##[debug]which '/bin/bash'
2026-12-02T00:16:10.6154904Z ##[debug]found: '/bin/bash'
2026-12-02T00:16:10.6155552Z ##[debug]/bin/bash arg: /opt/ads-agent/_work/_temp/82d41e28-8ee1-4c6e-957e-9e5db80416da.sh
2026-12-02T00:16:10.6158172Z ##[debug]exec tool: /bin/bash
2026-12-02T00:16:10.6158416Z ##[debug]arguments:
2026-12-02T00:16:10.6158819Z ##[debug]   /opt/ads-agent/_work/_temp/82d41e28-8ee1-4c6e-957e-9e5db80416da.sh
2026-12-02T00:16:10.6160979Z [command]/bin/bash /opt/ads-agent/_work/_temp/82d41e28-8ee1-4c6e-957e-9e5db80416da.sh
2026-12-02T00:16:10.6231321Z + shopt -s expand_aliases
2026-12-02T00:16:10.6231560Z + [[ -n okd4_nprd ]]
2026-12-02T00:16:10.6231749Z + [[ okd4_nprd =~ ocp ]]
2026-12-02T00:16:10.6233870Z + [[ -n okd4_nprd ]]
2026-12-02T00:16:10.6234040Z + [[ okd4_nprd =~ (okd4|openshift|apl4) ]]
2026-12-02T00:16:10.6234218Z + app=sidis-internet-backend-des
2026-12-02T00:16:10.6234345Z + oc version
2026-12-02T00:16:10.7793588Z oc v3.11.0+0cbc58b
2026-12-02T00:16:10.7793746Z kubernetes v1.11.0+d4cacc0
2026-12-02T00:16:10.7794063Z features: Basic-Auth GSSAPI Kerberos SPNEGO
2026-12-02T00:16:10.7890414Z 
2026-12-02T00:16:10.7890653Z Server https://api.nprd.caixa:6443
2026-12-02T00:16:10.7891329Z kubernetes v1.25.0-2824+27e744f55d2e99-dirty
2026-12-02T00:16:10.7934462Z ++ oc get pod -l name=sidis-internet-backend-des -n sidis-des -o 'jsonpath={range .items[*]}{.metadata.name}{"\n"}' --sort-by=.metadata.creationTimestamp
2026-12-02T00:16:10.7938258Z ++ tac
2026-12-02T00:16:10.7952125Z ++ grep -v '^$'
2026-12-02T00:16:10.7952596Z ++ head -n1
2026-12-02T00:16:11.0835211Z + last_pod=sidis-internet-backend-des-339-9vpvd
2026-12-02T00:16:11.0835553Z + echo 'Logs do POD: sidis-internet-backend-des-339-9vpvd'
2026-12-02T00:16:11.0835806Z + oc logs sidis-internet-backend-des-339-9vpvd -c sidis-internet-backend-des -n sidis-des
2026-12-02T00:16:11.0836019Z Logs do POD: sidis-internet-backend-des-339-9vpvd
2026-12-02T00:16:11.4468310Z Criando diretorio '/opt/jboss/standalone/configuration/.secrets'...
2026-12-02T00:16:11.4468548Z Configuracao do vault realizada
2026-12-02T00:16:11.4468700Z Arquivo secrets.properties encontrado, carregando propriedades...
2026-12-02T00:16:11.4468892Z =========================================================================
2026-12-02T00:16:11.4468987Z 
2026-12-02T00:16:11.4469102Z   JBoss Bootstrap Environment
2026-12-02T00:16:11.4469171Z 
2026-12-02T00:16:11.4469269Z   JBOSS_HOME: /opt/jboss
2026-12-02T00:16:11.4469340Z 
2026-12-02T00:16:11.4469554Z   JAVA: /usr/lib/jvm/jre-17-openjdk-17.0.7.0.7-3.el8.x86_64/bin/java
2026-12-02T00:16:11.4469620Z 
2026-12-02T00:16:11.4475679Z   JAVA_OPTS:  -Xlog:gc*:file="/opt/jboss/standalone/log/gc.log":time,uptimemillis:filecount=5,filesize=3M -Djdk.serialFilter="maxbytes=10485760;maxdepth=128;maxarray=100000;maxrefs=300000" -Xms2048m -Xmx4096m -XX:MetaspaceSize=512m -XX:MaxMetaspaceSize=1024m -Djava.net.preferIPv4Stack=true -Djboss.modules.system.pkgs=org.jboss.byteman -Djava.awt.headless=true -Djavax.net.ssl.trustStore=/opt/jboss/standalone/configuration/caixa-truststore-acteste-nprd.jks -Djavax.net.ssl.trustStorePassword=changeit -Dhttps.proxyHost=proxydes.caixa -Dhttps.proxyPort=80 -Dhttp.proxyHost=proxydes.caixa -Dhttp.proxyPort=80 -Dhttp.nonProxyHosts=*.caixa -Djboss.modules.policy-permissions=true -Xbootclasspath/a:/opt/jboss/modules/system/layers/base/org/jboss/logmanager/main/jboss-logmanager-2.1.18.Final-redhat-00001.jar:/opt/jboss/modules/system/layers/base/org/jboss/log4j/logmanager/main/log4j-jboss-logmanager-1.2.0.Final-redhat-00001.jar:/opt/jboss/modules/system/layers/base/org/wildfly/common/main/wildfly-common-1.5.4.Final-redhat-00001.jar -Djboss.modules.system.pkgs=org.jboss.byteman,org.jboss.logmanager -Djava.util.logging.manager=org.jboss.logmanager.LogManager -Dsun.util.logging.disableCallerCheck=true -server -XX:+ExplicitGCInvokesConcurrent -XX:+UseG1GC -XX:MaxGCPauseMillis=500 -javaagent:/opt/jmx_exporter/jmx_prometheus.jar=8778:/opt/jmx_exporter/jmx_prometheus.yaml -Djava.net.useSystemProxies=false -Dhttp.proxyHost=proxydes.caixa -Dhttp.proxyPort=80 -Dhttps.proxyHost=proxydes.caixa -Dhttps.proxyPort=80 -Dhttp.nonProxyHosts=localhost\|127.0.0.1\|*.caixa\|logindes.caixa.gov.br  --add-exports=java.base/sun.nio.ch=ALL-UNNAMED --add-exports=jdk.unsupported/sun.misc=ALL-UNNAMED --add-exports=jdk.unsupported/sun.reflect=ALL-UNNAMED --add-exports=java.desktop/sun.awt=ALL-UNNAMED --add-exports=java.naming/com.sun.jndi.ldap=ALL-UNNAMED --add-exports=java.naming/com.sun.jndi.url.ldap=ALL-UNNAMED --add-exports=java.naming/com.sun.jndi.url.ldaps=ALL-UNNAMED --add-opens=java.base/java.lang=ALL-UNNAMED --add-opens=java.base/java.lang.invoke=ALL-UNNAMED --add-opens=java.base/java.lang.reflect=ALL-UNNAMED --add-opens=java.base/java.io=ALL-UNNAMED --add-opens=java.base/java.security=ALL-UNNAMED --add-opens=java.base/java.util=ALL-UNNAMED --add-opens=java.base/java.util.concurrent=ALL-UNNAMED --add-opens=java.management/javax.management=ALL-UNNAMED --add-opens=java.naming/javax.naming=ALL-UNNAMED
2026-12-02T00:16:11.4477669Z 
2026-12-02T00:16:11.4477863Z =========================================================================
2026-12-02T00:16:11.4477935Z 
2026-12-02T00:16:11.4478080Z Dec 01, 2026 9:16:05 PM java.lang.System$LoggerFinder lambda$accessProvider$0
2026-12-02T00:16:11.4478255Z WARNING: Failed to instantiate LoggerFinder provider; Using default.
2026-12-02T00:16:11.4478524Z [0m21:16:05,726 INFO  [org.jboss.modules] (main) JBoss Modules version 1.12.2.Final-redhat-00001
2026-12-02T00:16:11.4478779Z [0m[0m21:16:06,579 INFO  [org.jboss.msc] (main) JBoss MSC version 1.4.12.Final-redhat-00001
2026-12-02T00:16:11.4479042Z [0m[0m21:16:06,612 INFO  [org.jboss.threads] (main) JBoss Threads version 2.4.0.Final-redhat-00001
2026-12-02T00:16:11.4479354Z [0m[0m21:16:06,849 INFO  [org.jboss.as] (MSC service thread 1-2) WFLYSRV0049: JBoss EAP 7.4.14.GA (WildFly Core 15.0.32.Final-redhat-00001) starting
2026-12-02T00:16:11.4479726Z [0m[0m21:16:07,016 INFO  [org.jboss.vfs] (MSC service thread 1-1) VFS000002: Failed to clean existing content for temp file provider of type temp. Enable DEBUG level log to find what caused this
2026-12-02T00:16:11.4480065Z [0m[0m21:16:08,834 INFO  [org.wildfly.security] (ServerService Thread Pool -- 29) ELY00001: WildFly Elytron version 1.15.20.Final-redhat-00001
2026-12-02T00:16:11.4480457Z [0m[0m21:16:10,438 INFO  [org.jboss.as.repository] (ServerService Thread Pool -- 7) WFLYDR0001: Content added at location /opt/jboss/standalone/data/content/96/7c0b1a2d5b1435324de34a9b8018d294f8f47b/content
2026-12-02T00:16:11.4480882Z [0m[0m21:16:10,655 INFO  [org.jboss.as.repository] (ServerService Thread Pool -- 7) WFLYDR0001: Content added at location /opt/jboss/standalone/data/content/73/0f15dcad258a63bc0122ba6a0d3936b02aba5d/content
2026-12-02T00:16:11.4481239Z [0m[0m21:16:10,714 INFO  [org.jboss.as.server] (Controller Boot Thread) WFLYSRV0039: Creating http management service using socket-binding (management-http)
2026-12-02T00:16:11.4481527Z [0m[0m21:16:10,730 INFO  [org.xnio] (MSC service thread 1-2) XNIO version 3.8.11.SP1-redhat-00001
2026-12-02T00:16:11.4481803Z [0m[0m21:16:10,742 INFO  [org.xnio.nio] (MSC service thread 1-2) XNIO NIO Implementation Version 3.8.11.SP1-redhat-00001
2026-12-02T00:16:11.4482180Z [0m[0m21:16:10,822 INFO  [org.wildfly.extension.io] (ServerService Thread Pool -- 55) WFLYIO001: Worker 'default' has auto-configured to 2 IO threads with 16 max task threads based on your 1 available processors
2026-12-02T00:16:11.4482620Z [0m[0m21:16:10,822 INFO  [org.jboss.as.clustering.infinispan] (ServerService Thread Pool -- 54) WFLYCLINF0001: Activating Infinispan subsystem.
2026-12-02T00:16:11.4483092Z [0m[33m21:16:10,824 WARN  [org.jboss.as.txn] (ServerService Thread Pool -- 74) WFLYTX0013: The node-identifier attribute on the /subsystem=transactions is set to the default value. This is a danger for environments running multiple servers. Please make sure the attribute value is unique.
2026-12-02T00:16:11.4483572Z [0m[0m21:16:10,825 INFO  [org.jboss.as.clustering.jgroups] (ServerService Thread Pool -- 59) WFLYCLJG0001: Activating JGroups subsystem. JGroups version 4.2.23
2026-12-02T00:16:11.4483879Z [0m[0m21:16:10,826 INFO  [org.jboss.as.naming] (ServerService Thread Pool -- 67) WFLYNAM0001: Activating Naming Subsystem
2026-12-02T00:16:11.4484189Z [0m[0m21:16:10,912 INFO  [org.wildfly.extension.health] (ServerService Thread Pool -- 52) WFLYHEALTH0001: Activating Base Health Subsystem
2026-12-02T00:16:11.4484576Z [0m[0m21:16:10,913 INFO  [org.jboss.as.webservices] (ServerService Thread Pool -- 76) WFLYWS0002: Activating WebServices Extension
2026-12-02T00:16:11.4484965Z [0m[0m21:16:10,916 INFO  [org.wildfly.extension.metrics] (ServerService Thread Pool -- 66) WFLYMETRICS0001: Activating Base Metrics Subsystem
2026-12-02T00:16:11.4485281Z [0m[0m21:16:10,917 INFO  [org.jboss.remoting] (MSC service thread 1-2) JBoss Remoting version 5.0.27.Final-redhat-00001
2026-12-02T00:16:11.4485571Z [0m[0m21:16:11,028 INFO  [org.jboss.as.naming] (MSC service thread 1-2) WFLYNAM0003: Starting Naming Service
2026-12-02T00:16:11.4485890Z [0m[0m21:16:11,055 INFO  [org.jboss.as.jsf] (ServerService Thread Pool -- 62) WFLYJSF0007: Activated the following Jakarta Server Faces Implementations: [main]
2026-12-02T00:16:11.4486215Z [0m[0m21:16:11,121 INFO  [org.jboss.as.mail.extension] (MSC service thread 1-2) WFLYMAIL0001: Bound mail session [java:jboss/mail/Default]
2026-12-02T00:16:11.4486573Z [0m[0m21:16:11,209 INFO  [org.jboss.as.connector] (MSC service thread 1-2) WFLYJCA0009: Starting Jakarta Connectors Subsystem (WildFly/IronJacamar 1.5.15.Final-redhat-00001)
2026-12-02T00:16:11.4486889Z [0m[0m21:16:11,210 INFO  [org.wildfly.iiop.openjdk] (ServerService Thread Pool -- 53) WFLYIIOP0001: Activating IIOP Subsystem
2026-12-02T00:16:11.4487189Z [0m[0m21:16:11,223 INFO  [org.jboss.as.jaxrs] (ServerService Thread Pool -- 56) WFLYRS0016: RESTEasy version 3.15.8.Final-redhat-00001
2026-12-02T00:16:11.4518337Z ##[debug]Exit code 0 received from tool '/bin/bash'
2026-12-02T00:16:11.4521956Z ##[debug]STDIO streams have closed for tool '/bin/bash'
2026-12-02T00:16:11.4527528Z ##[debug]task result: Succeeded
2026-12-02T00:16:11.4528592Z ##[debug]Processed: ##vso[task.complete result=Succeeded;done=true;]
2026-12-02T00:16:11.4562054Z ##[section]Finishing: Logs da Aplicação



P
sidis-internet-backend-des-339-9vpvd
Running

Criando diretorio '/opt/jboss/standalone/configuration/.secrets'...
Configuracao do vault realizada
Arquivo secrets.properties encontrado, carregando propriedades...
=========================================================================

  JBoss Bootstrap Environment

  JBOSS_HOME: /opt/jboss

  JAVA: /usr/lib/jvm/jre-17-openjdk-17.0.7.0.7-3.el8.x86_64/bin/java

  JAVA_OPTS:  -Xlog:gc*:file="/opt/jboss/standalone/log/gc.log":time,uptimemillis:filecount=5,filesize=3M -Djdk.serialFilter="maxbytes=10485760;maxdepth=128;maxarray=100000;maxrefs=300000" -Xms2048m -Xmx4096m -XX:MetaspaceSize=512m -XX:MaxMetaspaceSize=1024m -Djava.net.preferIPv4Stack=true -Djboss.modules.system.pkgs=org.jboss.byteman -Djava.awt.headless=true -Djavax.net.ssl.trustStore=/opt/jboss/standalone/configuration/caixa-truststore-acteste-nprd.jks -Djavax.net.ssl.trustStorePassword=changeit -Dhttps.proxyHost=proxydes.caixa -Dhttps.proxyPort=80 -Dhttp.proxyHost=proxydes.caixa -Dhttp.proxyPort=80 -Dhttp.nonProxyHosts=*.caixa -Djboss.modules.policy-permissions=true -Xbootclasspath/a:/opt/jboss/modules/system/layers/base/org/jboss/logmanager/main/jboss-logmanager-2.1.18.Final-redhat-00001.jar:/opt/jboss/modules/system/layers/base/org/jboss/log4j/logmanager/main/log4j-jboss-logmanager-1.2.0.Final-redhat-00001.jar:/opt/jboss/modules/system/layers/base/org/wildfly/common/main/wildfly-common-1.5.4.Final-redhat-00001.jar -Djboss.modules.system.pkgs=org.jboss.byteman,org.jboss.logmanager -Djava.util.logging.manager=org.jboss.logmanager.LogManager -Dsun.util.logging.disableCallerCheck=true -server -XX:+ExplicitGCInvokesConcurrent -XX:+UseG1GC -XX:MaxGCPauseMillis=500 -javaagent:/opt/jmx_exporter/jmx_prometheus.jar=8778:/opt/jmx_exporter/jmx_prometheus.yaml -Djava.net.useSystemProxies=false -Dhttp.proxyHost=proxydes.caixa -Dhttp.proxyPort=80 -Dhttps.proxyHost=proxydes.caixa -Dhttps.proxyPort=80 -Dhttp.nonProxyHosts=localhost\|127.0.0.1\|*.caixa\|logindes.caixa.gov.br  --add-exports=java.base/sun.nio.ch=ALL-UNNAMED --add-exports=jdk.unsupported/sun.misc=ALL-UNNAMED --add-exports=jdk.unsupported/sun.reflect=ALL-UNNAMED --add-exports=java.desktop/sun.awt=ALL-UNNAMED --add-exports=java.naming/com.sun.jndi.ldap=ALL-UNNAMED --add-exports=java.naming/com.sun.jndi.url.ldap=ALL-UNNAMED --add-exports=java.naming/com.sun.jndi.url.ldaps=ALL-UNNAMED --add-opens=java.base/java.lang=ALL-UNNAMED --add-opens=java.base/java.lang.invoke=ALL-UNNAMED --add-opens=java.base/java.lang.reflect=ALL-UNNAMED --add-opens=java.base/java.io=ALL-UNNAMED --add-opens=java.base/java.security=ALL-UNNAMED --add-opens=java.base/java.util=ALL-UNNAMED --add-opens=java.base/java.util.concurrent=ALL-UNNAMED --add-opens=java.management/javax.management=ALL-UNNAMED --add-opens=java.naming/javax.naming=ALL-UNNAMED

=========================================================================

Dec 01, 2026 9:16:05 PM java.lang.System$LoggerFinder lambda$accessProvider$0
WARNING: Failed to instantiate LoggerFinder provider; Using default.
[0m21:16:05,726 INFO  [org.jboss.modules] (main) JBoss Modules version 1.12.2.Final-redhat-00001
[0m[0m21:16:06,579 INFO  [org.jboss.msc] (main) JBoss MSC version 1.4.12.Final-redhat-00001
[0m[0m21:16:06,612 INFO  [org.jboss.threads] (main) JBoss Threads version 2.4.0.Final-redhat-00001
[0m[0m21:16:06,849 INFO  [org.jboss.as] (MSC service thread 1-2) WFLYSRV0049: JBoss EAP 7.4.14.GA (WildFly Core 15.0.32.Final-redhat-00001) starting
[0m[0m21:16:07,016 INFO  [org.jboss.vfs] (MSC service thread 1-1) VFS000002: Failed to clean existing content for temp file provider of type temp. Enable DEBUG level log to find what caused this
[0m[0m21:16:08,834 INFO  [org.wildfly.security] (ServerService Thread Pool -- 29) ELY00001: WildFly Elytron version 1.15.20.Final-redhat-00001
[0m[0m21:16:10,438 INFO  [org.jboss.as.repository] (ServerService Thread Pool -- 7) WFLYDR0001: Content added at location /opt/jboss/standalone/data/content/96/7c0b1a2d5b1435324de34a9b8018d294f8f47b/content
[0m[0m21:16:10,655 INFO  [org.jboss.as.repository] (ServerService Thread Pool -- 7) WFLYDR0001: Content added at location /opt/jboss/standalone/data/content/73/0f15dcad258a63bc0122ba6a0d3936b02aba5d/content
[0m[0m21:16:10,714 INFO  [org.jboss.as.server] (Controller Boot Thread) WFLYSRV0039: Creating http management service using socket-binding (management-http)
[0m[0m21:16:10,730 INFO  [org.xnio] (MSC service thread 1-2) XNIO version 3.8.11.SP1-redhat-00001
[0m[0m21:16:10,742 INFO  [org.xnio.nio] (MSC service thread 1-2) XNIO NIO Implementation Version 3.8.11.SP1-redhat-00001
[0m[0m21:16:10,822 INFO  [org.wildfly.extension.io] (ServerService Thread Pool -- 55) WFLYIO001: Worker 'default' has auto-configured to 2 IO threads with 16 max task threads based on your 1 available processors
[0m[0m21:16:10,822 INFO  [org.jboss.as.clustering.infinispan] (ServerService Thread Pool -- 54) WFLYCLINF0001: Activating Infinispan subsystem.
[0m[33m21:16:10,824 WARN  [org.jboss.as.txn] (ServerService Thread Pool -- 74) WFLYTX0013: The node-identifier attribute on the /subsystem=transactions is set to the default value. This is a danger for environments running multiple servers. Please make sure the attribute value is unique.
[0m[0m21:16:10,825 INFO  [org.jboss.as.clustering.jgroups] (ServerService Thread Pool -- 59) WFLYCLJG0001: Activating JGroups subsystem. JGroups version 4.2.23
[0m[0m21:16:10,826 INFO  [org.jboss.as.naming] (ServerService Thread Pool -- 67) WFLYNAM0001: Activating Naming Subsystem
[0m[0m21:16:10,912 INFO  [org.wildfly.extension.health] (ServerService Thread Pool -- 52) WFLYHEALTH0001: Activating Base Health Subsystem
[0m[0m21:16:10,913 INFO  [org.jboss.as.webservices] (ServerService Thread Pool -- 76) WFLYWS0002: Activating WebServices Extension
[0m[0m21:16:10,916 INFO  [org.wildfly.extension.metrics] (ServerService Thread Pool -- 66) WFLYMETRICS0001: Activating Base Metrics Subsystem
[0m[0m21:16:10,917 INFO  [org.jboss.remoting] (MSC service thread 1-2) JBoss Remoting version 5.0.27.Final-redhat-00001
[0m[0m21:16:11,028 INFO  [org.jboss.as.naming] (MSC service thread 1-2) WFLYNAM0003: Starting Naming Service
[0m[0m21:16:11,055 INFO  [org.jboss.as.jsf] (ServerService Thread Pool -- 62) WFLYJSF0007: Activated the following Jakarta Server Faces Implementations: [main]
[0m[0m21:16:11,121 INFO  [org.jboss.as.mail.extension] (MSC service thread 1-2) WFLYMAIL0001: Bound mail session [java:jboss/mail/Default]
[0m[0m21:16:11,209 INFO  [org.jboss.as.connector] (MSC service thread 1-2) WFLYJCA0009: Starting Jakarta Connectors Subsystem (WildFly/IronJacamar 1.5.15.Final-redhat-00001)
[0m[0m21:16:11,210 INFO  [org.wildfly.iiop.openjdk] (ServerService Thread Pool -- 53) WFLYIIOP0001: Activating IIOP Subsystem
[0m[0m21:16:11,223 INFO  [org.jboss.as.jaxrs] (ServerService Thread Pool -- 56) WFLYRS0016: RESTEasy version 3.15.8.Final-redhat-00001
[0m[0m21:16:11,610 INFO  [org.wildfly.extension.undertow] (ServerService Thread Pool -- 75) WFLYUT0014: Creating file handler for path '/opt/jboss/welcome-content' with options [directory-listing: 'false', follow-symlink: 'false', case-sensitive: 'true', safe-symlink-paths: '[]']
[0m[0m21:16:11,659 INFO  [org.wildfly.extension.undertow] (MSC service thread 1-2) WFLYUT0003: Undertow 2.2.28.SP1-redhat-00001 starting
[0m[0m21:16:11,725 INFO  [org.jboss.as.connector.subsystems.datasources] (ServerService Thread Pool -- 44) WFLYJCA0004: Deploying JDBC-compliant driver class oracle.jdbc.OracleDriver (version 12.1)
[0m[0m21:16:11,922 INFO  [org.jboss.as.ejb3] (MSC service thread 1-2) WFLYEJB0482: Strict pool mdb-strict-max-pool is using a max instance size of 4 (per class), which is derived from the number of CPUs on this host.
[0m[0m21:16:11,922 INFO  [org.jboss.as.ejb3] (MSC service thread 1-2) WFLYEJB0481: Strict pool slsb-strict-max-pool is using a max instance size of 16 (per class), which is derived from thread worker pool sizing.
[0m[0m21:16:12,257 INFO  [org.jboss.as.connector.deployers.jdbc] (MSC service thread 1-2) WFLYJCA0018: Started Driver service with driver-name = oracle
[0m
