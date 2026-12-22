
-sh-4.2$
-sh-4.2$
-sh-4.2$ NS=siacc-des
-sh-4.2$ APP=dc/siacc-api-pix-des
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc get $APP -n $NS -o jsonpath='{.spec.template.spec.containers[*].image}{"\n"}'
default-route-openshift-image-registry.apps.produtos4.caixa/build-images-ads/siacc-api-pix:1.3.9.37
-sh-4.2$ oc set volume $APP -n $NS
deploymentconfigs/siacc-api-pix-des
  empty directory as secrets
    mounted at /usr/src/app/secrets_files
  configMap/siacc-api-pix-des-script-bt-check as script-bt-volume
  secret/caixa-truststore-acteste-nprd as caixa-truststore-acteste-nprd
    mounted at /deployments/caixa-truststore-acteste-nprd.jks
-sh-4.2$ oc set env $APP -n $NS --list | grep -iE 'mq|key|trust|ssl|cert|java_' \
>   | sed -E '/pass|senha|pwd|secret/I s/=.*/=***/'
APPLICATIONINSIGHTS_CONFIGURATION_CONTENT={"sampling":{"overrides":[{"telemetryType":"request","attributes":[{"key":"url.path","value":"^(\/q)?\/healthx\/.*","matchType":"regexp"}],"percentage":0}]}}
APPLICATIONINSIGHTS_CONNECTION_STRING=InstrumentationKey=35972efa-bef2-4613-8a3d-a577f9465fb3;IngestionEndpoint=https://brazilsoutheast-0.in.applicationinsights.azure.com/;LiveEndpoint=https://brazilsoutheast.livediagnostics.monitor.azure.com/
JAVA_OPTIONS_APPEND=-javaagent:/deployments/lib/main/com.microsoft.azure.applicationinsights-agent-3.7.3.jar -Djavax.net.ssl.trustStore=/deployments/caixa-truststore-acteste-nprd.jks -Dcom.ibm.msg.client.commonservices.log.outputName=System.out
MQ_CHANNEL=SIACC.SVRCONN
MQ_CONSULTA_REQUEST_QUEUE=SIACC.REQ.CONSULTA_CHAVE_PIX
MQ_CONSULTA_REQUEST_QUEUE_TICKETSPERMINUTE=50
MQ_CONSULTA_RESPONSE_QUEUE=SIACC.RSP.CONSULTA_CHAVE_PIX
MQ_HOST=IBMSPDES.CAIXA
MQ_PAGAMENTO_REQUEST_QUEUE=SIACC.REQ.SOLICITACAO_PAGAMENTO_PIX
MQ_PAGAMENTO_REQUEST_QUEUE_TICKETSPERMINUTE=50
MQ_PAGAMENTO_RESPONSE_QUEUE=SIACC.REQ.BATIMENTO_LIQUIDACAO_PIX
MQ_PASSWORD=***
MQ_PORT=1420
MQ_QUEUE_MANAGER=QSDA
MQ_TIMEOUT=180
MQ_USER=SACCSD05
SIACC_HSM_PRIVATE_KEY_NAME=ass_siaccApiPix_jwt_2026
SIACC_HSM_PUBLIC_CERTIFICATE_NAME=ass_siaccApiPix_jwt_2026x509
SISPI_PIX_CHAVE_APIKEY=${siacc_apikey}
# SIACC_DB2_PASSWORD from secret siacc-api-pix-des, key SIACC_DB2_PASSWORD
-sh-4.2$ oc rsh -n $NS $APP sh -c \
>   'find / \( -name "*.p12" -o -name "*.jks" -o -name "*.pfx" -o -name "*.jceks" \) 2>/dev/null'
/deployments/caixa-truststore-acteste-nprd.jks
command terminated with exit code 1
-sh-4.2$ oc describe secret -n $NS siacc-api-pix-des siacc-pixaut-api-webhook \
>   siacc-caixa-truststore-acteste-nprd dskeystore-okd-acc-des-jceks
Name:         siacc-api-pix-des
Namespace:    siacc-des
Labels:       <none>
Annotations:  <none>

Type:  Opaque

Data
====
SIACC_DB2_PASSWORD:  8 bytes


Name:         siacc-pixaut-api-webhook
Namespace:    siacc-des
Labels:       <none>
Annotations:  <none>

Type:  Opaque

Data
====
siacc-pixaut-api-webhook.p12:  3362 bytes


Name:         siacc-caixa-truststore-acteste-nprd
Namespace:    siacc-des
Labels:       <none>
Annotations:  <none>

Type:  Opaque

Data
====
siacc_caixa-truststore-acteste-nprd.jks:  76197 bytes


Name:         dskeystore-okd-acc-des-jceks
Namespace:    siacc-des
Labels:       <none>
Annotations:  <none>

Type:  Opaque

Data
====
dskeystore_okd_acc_des.jceks:  551 bytes
-sh-4.2$ oc set volume dc/siacc-pixautomatico-api-webhook-des -n $NS
deploymentconfigs/siacc-pixautomatico-api-webhook-des
  secret/siacc-pixautomatico-api-webhook-des as siacc-pixautomatico-api-webhook-des
    mounted at /deployments/siacc-pixautomatico-api-webhook-des.apps.nprd.caixa_ACInternaIcptestes.p12
  empty directory as secrets
    mounted at /usr/src/app/secrets_files
  configMap/siacc-pixautomatico-api-webhook-des-script-bt-check as script-bt-volume
  secret/caixa-truststore-acteste-nprd as caixa-truststore-acteste-nprd
    mounted at /deployments/caixa-truststore-acteste-nprd.jks
  secret/siacc-pixaut-api-webhook as siacc-pixaut-api-webhook
    mounted at /deployments/siacc-pixaut-api-webhook.p12
  secret/hubservicos as hubservicos
    mounted at /deployments/hubservicos.des.caixa.gov.br_wo81920479.pfx
  secret/siacc-caixa-truststore-acteste-nprd as siacc-caixa-truststore-acteste-nprd
    mounted at /deployments/siacc_caixa-truststore-acteste-nprd.jks
-sh-4.2$
