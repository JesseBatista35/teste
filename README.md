
-sh-4.2$ oc get rc -n sidis-des | grep sidis-internet-backend-des
sidis-internet-backend-des-332   0         0         0         123d
sidis-internet-backend-des-333   1         1         1         74d
sidis-internet-backend-des-334   0         0         0         5h4m
sidis-internet-backend-des-335   0         0         0         4h55m
sidis-internet-backend-des-336   0         0         0         4h46m
sidis-internet-backend-des-337   0         0         0         3h36m
-sh-4.2$ oc get pods -n sidis-des | grep 337
sidis-internet-backend-des-337-deploy   0/1       Error       0          3h36m
-sh-4.2$ oc logs sidis-internet-backend-des-337-deploy -n sidis-des   # se o pod deployer ainda existir
--> Scaling up sidis-internet-backend-des-337 from 0 to 1, scaling down sidis-internet-backend-des-333 from 1 to 0 (keep 1 pods available, don't exceed 2 pods)
    Scaling sidis-internet-backend-des-337 up to 1
error: timed out waiting for any update progress to be made
-sh-4.2$ oc describe rc sidis-internet-backend-des-337 -n sidis-des
Name:         sidis-internet-backend-des-337
Namespace:    sidis-des
Selector:     deployment=sidis-internet-backend-des-337,deploymentconfig=sidis-internet-backend-des,name=sidis-internet-backend-des
Labels:       CGC_DES=7390
              CGC_OPS=7259
              UNIDADE=BR
              app=sidis-internet-backend-des
              application=sidis-internet-backend-des
              openshift.io/deployment-config.name=sidis-internet-backend-des
              template=jboss-caixa-release
Annotations:  kubectl.kubernetes.io/desired-replicas=1
              kubectl.kubernetes.io/update-source-id=sidis-internet-backend-des-333:d2bd58d3-c210-4e6f-a580-d31cbe25119e
              openshift.io/deployer-pod.completed-at=2026-12-01 13:53:09 +0000 UTC
              openshift.io/deployer-pod.created-at=2026-12-01 13:43:03 +0000 UTC
              openshift.io/deployer-pod.name=sidis-internet-backend-des-337-deploy
              openshift.io/deployment-config.latest-version=337
              openshift.io/deployment-config.name=sidis-internet-backend-des
              openshift.io/deployment.phase=Failed
              openshift.io/deployment.replicas=0
              openshift.io/deployment.status-reason=manual change
              openshift.io/encoded-deployment-config={"kind":"DeploymentConfig","apiVersion":"apps.openshift.io/v1","metadata":{"name":"sidis-internet-backend-des","namespace":"sidis-des","uid":"4a24736e-40f4-491d-...
Replicas:     0 current / 0 desired
Pods Status:  0 Running / 0 Waiting / 0 Succeeded / 0 Failed
Pod Template:
  Labels:       CGC_DES=7390
                CGC_OPS=7259
                app=sidis-internet-backend-des
                deployment=sidis-internet-backend-des-337
                deploymentconfig=sidis-internet-backend-des
                name=sidis-internet-backend-des
  Annotations:  openshift.io/deployment-config.latest-version=337
                openshift.io/deployment-config.name=sidis-internet-backend-des
                openshift.io/deployment.name=sidis-internet-backend-des-337
                openshift.io/generated-by=OpenShiftNewApp
  Init Containers:
   secrets-agent-sidecar:
    Image:      default-route-openshift-image-registry.apps.produtos4.caixa/openshift/secrets-agent:v23.3.2
    Port:       <none>
    Host Port:  <none>
    Limits:
      memory:  400Mi
    Environment:
      SECRETS_PATH:    /usr/src/app/secrets_files
      BT_API_URL:      https://sicsn.caixa/BeyondTrust/api/public/v3
      CLIENT_ID:       <set to the key 'BT_CLIENT_ID' in secret 'bt-client-secret-sidis-internet-backend-des'>      Optional: false
      CLIENT_SECRET:   <set to the key 'BT_CLIENT_SECRET' in secret 'bt-client-secret-sidis-internet-backend-des'>  Optional: false
      BT_API_VERSION:  3.1
      SECRETS_LIST:    SIDIS_DES/SIDIS_BT_APIKEY,SIDIS_DES/SDISDB02_ORACLE,SIDIS_DES/CLISERDIS_SSO_INTRA
      BT_VERIFY_CA:    False
    Mounts:
      /usr/src/app/secrets_files from secrets (rw)
   secrets-check:
    Image:      default-route-openshift-image-registry.apps.produtos4.caixa/openshift/ubi:9.3-1552
    Port:       <none>
    Host Port:  <none>
    Command:
      /bin/bash
      /script/bt-check.sh
    Environment:
      SECRETS_PATH:  /usr/src/app/secrets_files
      SECRETS_LIST:  SIDIS_DES/SIDIS_BT_APIKEY,SIDIS_DES/SDISDB02_ORACLE,SIDIS_DES/CLISERDIS_SSO_INTRA
    Mounts:
      /script from script-bt-volume (rw)
      /usr/src/app/secrets_files from secrets (rw)
  Containers:
   sidis-internet-backend-des:
    Image:       default-route-openshift-image-registry.apps.produtos4.caixa/build-images-ads/sidis-internet-backend:1.0.0.57-SNAPSHOT
    Ports:       8778/TCP, 8080/TCP
    Host Ports:  0/TCP, 0/TCP
    Limits:
      cpu:     1
      memory:  2Gi
    Requests:
      cpu:     256m
      memory:  512Mi
    Environment:
      TZ:               America/Sao_Paulo
      INSTANCE_IP:       (v1:status.podIP)
      BT_SECRETS_PATH:  /usr/src/app/secrets_files
      JBOSS_VERSION:    7
    Mounts:
      /opt/jboss/bin/standalone.conf from java-config-sidis-internet-backend (rw)
      /opt/jboss/standalone/configuration/VAULT.dat from vault-sidis-internet-backend (rw)
      /opt/jboss/standalone/configuration/caixa-truststore-acteste-nprd-sidis.jks from caixa-truststore-acteste-nprd-sidis-jks (rw)
      /opt/jboss/standalone/configuration/caixa-truststore-acteste-nprd.jks from caixa-truststore-acteste-nprd-jks (rw)
      /opt/jboss/standalone/configuration/vaultcaixa-sicpc.keystore from vaultcaixa-sicpc-keystore (rw)
      /opt/jboss/standalone/configuration/vaultcaixa-sidis.keystore from vaultcaixa-sidis-keystore (rw)
      /tmp/standalone-okd.xml from jboss-config-sidis-internet-backend (rw)
      /usr/local/s2i/run from jboss-config-sidis-internet-backend-run (rw)
      /usr/src/app/secrets_files from secrets (rw)
  Volumes:
   secrets:
    Type:    EmptyDir (a temporary directory that shares a pod's lifetime)
    Medium:  Memory
   script-bt-volume:
    Type:      ConfigMap (a volume populated by a ConfigMap)
    Name:      sidis-internet-backend-des-script-bt-check
    Optional:  false
   jboss-config-sidis-internet-backend-run:
    Type:      ConfigMap (a volume populated by a ConfigMap)
    Name:      jboss-config-sidis-internet-backend-run
    Optional:  false
   vaultcaixa-sicpc-keystore:
    Type:        Secret (a volume populated by a Secret)
    SecretName:  vaultcaixa-sicpc-keystore
    Optional:    false
   caixa-truststore-acteste-nprd-sidis-jks:
    Type:        Secret (a volume populated by a Secret)
    SecretName:  caixa-truststore-acteste-nprd-sidis-jks
    Optional:    false
   vaultcaixa-sidis-keystore:
    Type:        Secret (a volume populated by a Secret)
    SecretName:  vaultcaixa-sidis-keystore
    Optional:    false
   caixa-truststore-acteste-nprd-jks:
    Type:        Secret (a volume populated by a Secret)
    SecretName:  caixa-truststore-acteste-nprd-jks
    Optional:    false
   vault-sidis-internet-backend:
    Type:      ConfigMap (a volume populated by a ConfigMap)
    Name:      vault-sidis-internet-backend
    Optional:  false
   jboss-config-sidis-internet-backend:
    Type:      ConfigMap (a volume populated by a ConfigMap)
    Name:      jboss-config-sidis-internet-backend
    Optional:  false
   java-config-sidis-internet-backend:
    Type:      ConfigMap (a volume populated by a ConfigMap)
    Name:      java-config-sidis-internet-backend
    Optional:  false
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc get dc sidis-internet-backend-des -n sidis-des -o jsonpath='{range .spec.template.spec.initContainers[*]}{.name}{"\t"}{.image}{"\n"}{end}'
secrets-agent-sidecar   default-route-openshift-image-registry.apps.produtos4.caixa/openshift/secrets-agent:v23.3.2
secrets-check   default-route-openshift-image-registry.apps.produtos4.caixa/openshift/ubi:9.3-1552
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc get rc sidis-internet-backend-des-333 -n sidis-des -o jsonpath='{.spec.template.spec.initContainers[*].name}'
secrets-agent-sidecar secrets-check-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc get rc sidis-internet-backend-des-333 -n sidis-des -o jsonpath='{.spec.template.spec.initContainers[*].name}'
secrets-agent-sidecar secrets-check-sh-4.2$ oc get pods -n sidis-des -w
NAME                                    READY     STATUS      RESTARTS   AGE
sidis-internet-backend-des-332-deploy   0/1       Completed   0          123d
sidis-internet-backend-des-333-deploy   0/1       Completed   0          74d
sidis-internet-backend-des-333-r4l2z    1/1       Running     0          74d
sidis-internet-backend-des-336-deploy   0/1       Error       0          4h
sidis-internet-backend-des-337-deploy   0/1       Error       0          3h
sidis-internet-frontend-des-88-deploy   0/1       Completed   0          210d
sidis-internet-frontend-des-89-deploy   0/1       Completed   0          5h
sidis-internet-frontend-des-89-xbscv    2/2       Running     0          5h



OKD


Jesse Mouta Pereira Batista

Administrator
Home
Overview
Projects
Search
API Explorer
Events
Operators
Workloads
Pods
Deployments
DeploymentConfigs
StatefulSets
Secrets
ConfigMaps
CronJobs
Jobs
DaemonSets
ReplicaSets
ReplicationControllers
HorizontalPodAutoscalers
PodDisruptionBudgets
Networking
Services
Routes
Ingresses
NetworkPolicies
Storage
Builds
Observe
Compute
User Management
Administration

Project: sidis-des
Pods
Pod details
Pod
P
sidis-internet-backend-des-338-5jqfc
Init:Error

Actions
Details
Metrics
YAML
Environment
Logs
Events
Terminal
Streaming events...
Showing 9 events
Older events are not stored.
PodPsidis-internet-backend-des-338-5jqfc
NamespaceNSsidis-des
1 de dez. de 2026, 14:22
Generated from kubelet on ceadecldlx044.nprd.caixa
Back-off restarting failed container
PodPsidis-internet-backend-des-338-5jqfc
NamespaceNSsidis-des
1 de dez. de 2026, 14:22
Generated from kubelet on ceadecldlx044.nprd.caixa
2 times in the last 0 minutes
Container image "default-route-openshift-image-registry.apps.produtos4.caixa/openshift/ubi:9.3-1552" already present on machine
PodPsidis-internet-backend-des-338-5jqfc
NamespaceNSsidis-des
1 de dez. de 2026, 14:22
Generated from kubelet on ceadecldlx044.nprd.caixa
2 times in the last 0 minutes
Created container secrets-check
PodPsidis-internet-backend-des-338-5jqfc
NamespaceNSsidis-des
1 de dez. de 2026, 14:22
Generated from kubelet on ceadecldlx044.nprd.caixa
2 times in the last 0 minutes
Started container secrets-check
PodPsidis-internet-backend-des-338-5jqfc
NamespaceNSsidis-des
1 de dez. de 2026, 14:22
Generated from kubelet on ceadecldlx044.nprd.caixa
Created container secrets-agent-sidecar
PodPsidis-internet-backend-des-338-5jqfc
NamespaceNSsidis-des
1 de dez. de 2026, 14:22
Generated from kubelet on ceadecldlx044.nprd.caixa
Started container secrets-agent-sidecar
PodPsidis-internet-backend-des-338-5jqfc
NamespaceNSsidis-des
1 de dez. de 2026, 14:22
Generated from multus
Add eth0 [25.0.20.56/23] from openshift-sdn
PodPsidis-internet-backend-des-338-5jqfc
NamespaceNSsidis-des
1 de dez. de 2026, 14:22
Generated from kubelet on ceadecldlx044.nprd.caixa
Container image "default-route-openshift-image-registry.apps.produtos4.caixa/openshift/secrets-agent:v23.3.2" already present on machine
PodPsidis-internet-backend-des-338-5jqfc
NamespaceNSsidis-des
1 de dez. de 2026, 14:22
Generated from default-scheduler
Successfully assigned sidis-des/sidis-internet-backend-des-338-5jqfc to ceadecldlx044.nprd.caixa





ERRO: Nao foram encontrados arquivos com segredos no diretorio '/usr/src/app/secrets_files'.



OKD


Jesse Mouta Pereira Batista

Administrator
Home
Overview
Projects
Search
API Explorer
Events
Operators
Workloads
Pods
Deployments
DeploymentConfigs
StatefulSets
Secrets
ConfigMaps
CronJobs
Jobs
DaemonSets
ReplicaSets
ReplicationControllers
HorizontalPodAutoscalers
PodDisruptionBudgets
Networking
Services
Routes
Ingresses
NetworkPolicies
Storage
Builds
Observe
Compute
User Management
Administration

Project: sidis-des
Pods
Pod details
Pod
P
sidis-internet-backend-des-338-5jqfc
Init:Error

Actions
Details
Metrics
YAML
Environment
Logs
Events
Terminal
Log stream ended.

Container
C
secrets-agent-sidecar

Current log
Search

Wrap lines
|
Raw
|
Download
|
80 lines
^^^^^^^^^^^^^^
)
^
File "/usr/local/lib/python3.13/site-packages/urllib3/connectionpool.py", line 932, in urlopen
retries = retries.increment(method, url, response=response, _pool=self)
File "/usr/local/lib/python3.13/site-packages/urllib3/util/retry.py", line 519, in increment
raise MaxRetryError(_pool, url, reason) from reason # type: ignore[arg-type]
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
urllib3.exceptions.MaxRetryError: HTTPSConnectionPool(host='sicsn.caixa', port=443): Max retries exceeded with url: /BeyondTrust/api/public/v3/Auth/connect/token (Caused by ResponseError('too many 400 error responses'))
During handling of the above exception, another exception occurred:
Traceback (most recent call last):
File "/usr/src/app/get_secrets_from_secret_safe.py", line 78, in main
get_api_access_response = authentication_obj.get_api_access()
File "/usr/local/lib/python3.13/site-packages/secrets_safe_library/authentication.py", line 159, in get_api_access
oauth_response = self.oauth()
File "/usr/local/lib/python3.13/site-packages/secrets_safe_library/authentication.py", line 125, in oauth
response = self._req.post(
endpoint_url,
...<3 lines>...
timeout=(self._timeout_connection_seconds, self._timeout_request_seconds),
)
File "/usr/local/lib/python3.13/site-packages/requests/sessions.py", line 637, in post
return self.request("POST", url, data=data, json=json, **kwargs)
~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
File "/usr/local/lib/python3.13/site-packages/requests/sessions.py", line 589, in request
resp = self.send(prep, **send_kwargs)
File "/usr/local/lib/python3.13/site-packages/requests/sessions.py", line 703, in send
r = adapter.send(request, **kwargs)
File "/usr/local/lib/python3.13/site-packages/requests/adapters.py", line 691, in send
raise RetryError(e, request=request)
requests.exceptions.RetryError: HTTPSConnectionPool(host='sicsn.caixa', port=443): Max retries exceeded with url: /BeyondTrust/api/public/v3/Auth/connect/token (Caused by ResponseError('too many 400 error responses'))
2026-12-01 17:22:19,221 ERROR (c23c540c-edab-11f1-a4e4-0a5819001438) There was an error in the execution: HTTPSConnectionPool(host='sicsn.caixa', port=443): Max retries exceeded with url: /BeyondTrust/api/public/v3/Auth/connect/token (Caused by ResponseError('too many 400 error responses'))


nao ta achadno os segredos do cofre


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
All pipelines

SIDIS

SIDIS-internet-backend
Predefined variables
SonarQube Variables (1)
Variáveis com dados do SonarQube
Scopes: Release
Usuario-Azure-DevOps (12)
Scopes: Release
EGRESS_IP_OKD (88)
WO0000072264656 - Config Portal Infrafácil NO_PROXY
Scopes: Release
MONITORACAO_LOGS (4)
REQ000143540550 - Conforme autorizado na req por FLAVIO ALMEIDA GAGLIARDI, removido as variáveis JAVA_OPTS_MONITORING e URL_APM_SERVER, por entrar em conflitos com releases que utilizam o Application Insights
Scopes: Release
MUDANCA_GSC (3)
WO0000079495945
Scopes: Release
ADAPTER_VARIABLES (9)
Variáveis disponíveis para todas os projetos do tipo ADAPTER.
Scopes: Release
OKD-REGISTRY-CENTRALIZADO (7)
Credenciais para o Registry Centralizado - Produtos 4 (OKD)
Scopes: Release
OKD-4-NPRD (12)
Credenciais para o Cluster OKD4 de NPRD (DES/TQS/HMP)
Scopes: EC DES,EC TQS,EC HMP
SIDIS-INTERNET-BACKEND-DES (52)
Grupo de variáveis de SIDIS-INTERNET-BACKEND-DES
Scopes: EC DES
DATASOURCE_CONNECTION_URL
jdbc:oracle:thin:@oracle-nprd-1000.caixa:1521/prim_D01NGSRV
DATASOURCE_JNDI_NAME
java:/jdbc/SidisDS
DATASOURCE_MAX_POOL_SIZE
5
DATASOURCE_MIN_POOL_SIZE
1
DATASOURCE_PASSWORD
********
DATASOURCE_POOL_NAME
jdbc/SidisDS
DATASOURCE_USER_NAME
SDISDB02
INIT
Criado via api
ITERATION_COUNT
44
JVM_HEAP_MAX
4096m
JVM_HEAP_MIN
2048m
JVM_METASPACE_MAX
1024m
JVM_METASPACE_MIN
512m
JVM_NO_PROXY_HOST_PWK
logindes.caixa.gov.br
JVM_PASSWORD_TRUSTSTORE
changeit
JVM_PROXY_HOST
proxydes.caixa
JVM_PROXY_PORT
80
KEYCLOAK_AUTH_SERVER_URL
https://logindes.caixa.gov.br/auth
KEYCLOAK_CREDENTIAL
9b74cbf7-338e-4d2b-8096-383e14e8bc17
KEYCLOAK_PUBLIC_CLIENT
true
KEYCLOAK_REALM
internet
KEYCLOAK_RESOURCE
cli-ser-dis
KEYCLOAK_SECURE_DEPLOYMENT
sidis-api.war
KEYCLOAK_SSL_REQUIRED
NONE
KEYSTORE_ALIAS
jboss
KEYSTORE_PASSWORD
********
LIGA-ASSINATURA
false
MODCLUSTER-PROXY1
10.116.223.231
MODCLUSTER-PROXY2
10.116.223.232
SALT
F3d3r4d0
SIDIS-AUTH-SERVER-URL
https://logindes.caixa.gov.br/auth/
SIDIS-DB_INTERNO
false
SIDIS-DIR_CER_ASSINAT_DIG
/opt/jboss/standalone/configuration/
SIDIS-INT_API_KEY
l7f05e56c25c2a4bc988cd083122ac8ff4
SIDIS-INT_URL_API_MANAGER
https://api.des.caixa:8443/
SIDIS-INT_URL_GED
http://siecm.des.caixa/siecm-web/ECM
SIDIS-IP_USR_FINAL
10.116.221.135
SIDIS-IS_PADES_ETSI
false
SIDIS-PUBLIC-CLIENT
true
SIDIS-REALM
internet
SIDIS-REMETENTE
cored04@caixa.gov.br
SIDIS-RESOURCE
cli-ser-dis
SIDIS-SECRET
9b74cbf7-338e-4d2b-8096-383e14e8bc17
SIDIS-SEC_TEMPO_MAX_IDLE
60
SIDIS-SEC_TEMPO_VIDA_TOKEN
15
SIDIS-SEC_URL_TOKEN_SERVICO
https://login.des.caixa/auth
SIDIS-SERVICE_CERTIFICATE_TRUSTSTORE_TYPE
JKS
SIDIS-SERVICE_TRUST_STORE_PASSWORD
changeit
SIDIS-SERVICE_TRUST_STORE_PATH
/opt/jboss/standalone/configuration/caixa-truststore-acteste-nprd.jks
SIDIS-SSL-REQUIRED
EXTERNAL
SIDIS-TIMEOUT
600
SIDIS-VAULT-ENV
vault-des
SIDIS-internet-backend-BT-VAULT-DES (3)
SIDIS-internet-backend-BT-VAULT-DES
Scopes: EC DES
BT_CLIENT_ID
e566e421-eba4-4ab5-a075-7b9658b051ed
BT_CLIENT_SECRET
********
BT_SECRETS_LIST
SIDIS_DES/SIDIS_BT_APIKEY,SIDIS_DES/SDISDB02_ORACLE,SIDIS_DES/CLISERDIS_SSO_INTRA
SIDIS-INTERNET-BACKEND-TQS (54)
Grupo de variáveis de SIDIS-INTERNET-BACKEND-TQS

Scopes: EC TQS
DATASOURCE_CONNECTION_URL
jdbc:oracle:thin:@cnpexdadvm01-scan5.extra.caixa.gov.br:1521/ORAT01NG
DATASOURCE_JNDI_NAME
java:/jdbc/SidisDS
DATASOURCE_MAX_POOL_SIZE
5
DATASOURCE_MIN_POOL_SIZE
1
DATASOURCE_PASSWORD
********
DATASOURCE_POOL_NAME
jdbc/SidisDS
DATASOURCE_USER_NAME
SDISTB02
INIT
Criado via api
JVM_HEAP_MAX
4096m
JVM_HEAP_MIN
2048m
JVM_METASPACE_MAX
1024m
JVM_METASPACE_MIN
512m
JVM_NO_PROXY_HOST_PWK
logindes.caixa.gov.br
JVM_PASSWORD_TRUSTSTORE
changeit
JVM_PROXY_HOST
proxydes.caixa
JVM_PROXY_PORT
80
KEYCLOAK_AUTH_SERVER_URL
https://logindes.caixa.gov.br/auth
KEYCLOAK_CREDENTIAL
9b74cbf7-338e-4d2b-8096-383e14e8bc17
KEYCLOAK_PUBLIC_CLIENT
true
KEYCLOAK_REALM
internet
KEYCLOAK_RESOURCE
cli-ser-dis
KEYCLOAK_SECURE_DEPLOYMENT
sidis-api.war
KEYCLOAK_SSL_REQUIRED
NONE
LIGA-ASSINATURA
false
MODCLUSTER-PROXY1
10.116.223.231
MODCLUSTER-PROXY2
10.116.223.232
SIDIS-AUTH-SERVER-URL
https://logindes.caixa.gov.br/auth/
SIDIS-DB_INTERNO
false
SIDIS-DIR_CER_ASSINAT_DIG
/upload/des/sidis/certificados/
SIDIS-INT_API_KEY
l7f05e56c25c2a4bc988cd083122ac8ff4
SIDIS-INT_URL_API_MANAGER
https://api.des.caixa:8443/
SIDIS-INT_URL_APUR
http://www.gestao.cored.mz.caixa/dev
SIDIS-INT_URL_DIJUR
http://cctdcaplnt0304.corp.caixa.gov.br:8881
SIDIS-INT_URL_GED
http://siecm.des.caixa/siecm-web/ECM
SIDIS-IP_USR_FINAL
${env.HOSTIP:127.0.0.1}
SIDIS-IS_PADES_ETSI
false
SIDIS-REMETENTE
cored04@caixa.gov.br
SIDIS-SECRET
9b74cbf7-338e-4d2b-8096-383e14e8bc17
SIDIS-SEC_TEMPO_MAX_IDLE
60
SIDIS-SEC_TEMPO_VIDA_TOKEN
15
SIDIS-SEC_URL_TOKEN_SERVICO
https://login.des.caixa/auth
SIDIS-SERVICE_BASE_URL
https://sifwc.des.coredf.caixa
SIDIS-SERVICE_CERTIFICATE_KEYSTORE_TYPE
PKCS12
SIDIS-SERVICE_CERTIFICATE_PASSWORD
Caixa123
SIDIS-SERVICE_CERTIFICATE_PATH
/upload/des/sidis/certificados/sidis-certifpalp12.p12
SIDIS-SERVICE_CERTIFICATE_TRUSTSTORE_TYPE
JKS
SIDIS-SERVICE_TRUST_STORE_PASSWORD
jbosseap
SIDIS-SERVICE_TRUST_STORE_PATH
/upload/des/sidis/certificados/sidis-cacerts.jks
SIDIS-SSL-REQUIRED
EXTERNAL
SIDIS-TIMEOUT
600
SIPGE_DATASOURCE_CONNECTION_URL
jdbc:oracle:thin:@//10.223.4.116:1521/ORATQS98
SIPGE_DATASOURCE_JNDI_NAME
java:/jdbc/sipgeDS
SIPGE_DATASOURCE_POOL_NAME
sipgeDS
SIPGE_DATASOURCE_USER_NAME
SPGEBT06
SIDIS-internet-backend-BT-VAULT-TQS (3)
SIDIS-internet-backend-BT-VAULT-TQS
Scopes: EC TQS
SIDIS-INTERNET-BACKEND-HMP (1)
Grupo de variáveis de SIDIS-INTERNET-BACKEND-HMP
Scopes: EC HMP
OKD-4-APL (12)
Scopes: EC PRD
ADAPTER_VARIABLES - SIACM Cartões (7)
Variáveis disponíveis para todas os projetos do tipo ADAPTER.
Scopes: EC PRD
SIDIS-INTERNET-BACKEND-PRD (47)
Grupo de variáveis de SIDIS-INTERNET-BACKEND-PRD
Scopes: EC PRD
|Manage variable groups
Row 2. Clickable

Row 2. Clickable

Row 2. Clickable

Collapsed

Expanded

Row 3

Row 2

Select a release pipeline to view its releases

14 pipelines found

4.479 pipelines found

Select a release pipeline to view its releases

Select a release pipeline to view its releases

8 pipelines found

Select a release pipeline to view its releases

5 pipelines found

Row 3

Row 2

Showing 15 deployments

Row 2

Showing filters 1 through 2


<img width="1859" height="880" alt="image" src="https://github.com/user-attachments/assets/d6425422-fcdd-4765-9294-951c4e9cef11" />


