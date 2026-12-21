-sh-4.2$ oc logs sigaq-api-gestao-documental-des-66-deploy -n sigaq-des
--> Scaling up sigaq-api-gestao-documental-des-66 from 0 to 1, scaling down sigaq-api-gestao-documental-des-60 from 1 to 0 (keep 1 pods available, don't exceed 2 pods)
    Scaling sigaq-api-gestao-documental-des-66 up to 1
-->  FailedCreate: sigaq-api-gestao-documental-des-66 Error creating: pods "sigaq-api-gestao-documental-des-66-gh78l" is forbidden: [minimum cpu usage per Pod is 200m, but request is 30m, minimum cpu usage per Container is 200m, but request is 30m]
-->  FailedCreate: sigaq-api-gestao-documental-des-66 Error creating: pods "sigaq-api-gestao-documental-des-66-rhszj" is forbidden: [minimum cpu usage per Pod is 200m, but request is 30m, minimum cpu usage per Container is 200m, but request is 30m]
-->  FailedCreate: sigaq-api-gestao-documental-des-66 Error creating: pods "sigaq-api-gestao-documental-des-66-gqzcw" is forbidden: [minimum cpu usage per Pod is 200m, but request is 30m, minimum cpu usage per Container is 200m, but request is 30m]
-->  FailedCreate: sigaq-api-gestao-documental-des-66 Error creating: pods "sigaq-api-gestao-documental-des-66-vhzhn" is forbidden: [minimum cpu usage per Pod is 200m, but request is 30m, minimum cpu usage per Container is 200m, but request is 30m]
-->  FailedCreate: sigaq-api-gestao-documental-des-66 Error creating: pods "sigaq-api-gestao-documental-des-66-wmj6w" is forbidden: [minimum cpu usage per Pod is 200m, but request is 30m, minimum cpu usage per Container is 200m, but request is 30m]
-->  FailedCreate: sigaq-api-gestao-documental-des-66 Error creating: pods "sigaq-api-gestao-documental-des-66-dl94z" is forbidden: [minimum cpu usage per Pod is 200m, but request is 30m, minimum cpu usage per Container is 200m, but request is 30m]
-->  FailedCreate: sigaq-api-gestao-documental-des-66 Error creating: pods "sigaq-api-gestao-documental-des-66-m2ckn" is forbidden: [minimum cpu usage per Pod is 200m, but request is 30m, minimum cpu usage per Container is 200m, but request is 30m]
-->  FailedCreate: sigaq-api-gestao-documental-des-66 Error creating: pods "sigaq-api-gestao-documental-des-66-pdz9l" is forbidden: [minimum cpu usage per Pod is 200m, but request is 30m, minimum cpu usage per Container is 200m, but request is 30m]
-->  FailedCreate: sigaq-api-gestao-documental-des-66 Error creating: pods "sigaq-api-gestao-documental-des-66-5kx2b" is forbidden: [minimum cpu usage per Pod is 200m, but request is 30m, minimum cpu usage per Container is 200m, but request is 30m]
-->  FailedCreate: sigaq-api-gestao-documental-des-66 (combined from similar events): Error creating: pods "sigaq-api-gestao-documental-des-66-9ksq7" is forbidden: [minimum cpu usage per Pod is 200m, but request is 30m, minimum cpu usage per Container is 200m, but request is 30m]
error: timed out waiting for "sigaq-api-gestao-documental-des-66" to be synced
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc rollout history dc/sigaq-api-gestao-documental-des -n sigaq-des --revision=60
deploymentconfigs "sigaq-api-gestao-documental-des" with revision #60
Pod Template:
  Labels:       CGC_DES=7390
        CGC_OPS=7259
        app=sigaq-api-gestao-documental-des
        deployment=sigaq-api-gestao-documental-des-60
        deploymentconfig=sigaq-api-gestao-documental-des
        name=sigaq-api-gestao-documental-des
  Annotations:  openshift.io/deployment-config.latest-version=60
        openshift.io/deployment-config.name=sigaq-api-gestao-documental-des
        openshift.io/deployment.name=sigaq-api-gestao-documental-des-60
  Containers:
   sigaq-api-gestao-documental-des:
    Image:      default-route-openshift-image-registry.apps.produtos4.caixa/build-images-ads/sigaq-api-gestao-documental:0.0.0.66-SNAPSHOT
    Port:       8080/TCP
    Host Port:  0/TCP
    Limits:
      cpu:      500m
      memory:   256Mi
    Requests:
      cpu:      200m
      memory:   256Mi
    Liveness:   http-get http://:8080/livez delay=110s timeout=20s period=10s #success=1 #failure=3
    Readiness:  http-get http://:8080/healthz delay=110s timeout=20s period=10s #success=1 #failure=3
    Environment:
      TZ:       America/Sao_Paulo
      ALLOWED_HOSTS:    *
      CODIGO_CONSELHO_ADMINISTRATIVO:   5803
      CORS_0:   http://localhost
      CORS_1:   http://localhost:4200
      CORS_2:   https://sigaq-front-end-des.apps.nprd.caixa/
      DATAGRID_ALLOW_UNTRUSTED_CERTIFICATES:    true
      DATAGRID_CACHE_NAME:      UNIDADES_DOCUMENTAIS
      DATAGRID_DEFAULT_EXPIRATION_MINUTES:      1800
      DATAGRID_ENABLED: true
      DATAGRID_HOST:    rhdg-external-sigaq-datagrid-des.apps.nprd.caixa
      DATAGRID_NORMAS_CACHE_NAME:       NORMAS_VIGENTES
      DATAGRID_PORT:    443
      DATAGRID_SSL:     true
      DATAGRID_USERNAME:        developer
      HORA_EXECUCAO_DIARIA:     00:00:00
      HTTP_PROXY:       http://proxydes.caixa:80
      HTTPS_PROXY:      http://proxydes.caixa:80
      JDBC_CONNECTION_PORT:     22100
      JDBC_CONNECTION_URL:      AGSQLDES100.extra.caixa.gov.br
      JDBC_DATABASE_NAME:       GAQDB001
      JDBC_INTEGRATED_SECURITY: false
      JDBC_USER_NAME:   SIGAQDB01
      NO_PROXY: .caixa,.nprd.caixa,.des.caixa,.caixa.gov.br,.svc,.cluster.local,localhost,127.0.0.1
      NORMAS_URL:       https://api.des.caixa:8443/normas/api
      SIECM_ENABLED:    false
      SIECM_IBM_RECORDS:        https://siecm-middleware-des.apps.nprd.caixa/file-plans
      SIECM_LOCAL_GRAVACAO:     PADRAO
      SIECM_MAX_SIZE_BYTES:     20971520
      SIECM_OS: OS_SIECMTESTE
      SIECM__URLARQUIVOSPEDIDOS:        https://siecm-middleware-des.apps.nprd.caixa/pedidos/arquivos
      SIECM_URL:        https://siecm-middleware-des.apps.nprd.caixa/
      SIECM__URL_METADADOS_DES: https://siecm-middleware-des.apps.nprd.caixa/v3/modelos/metadados
      SIECM__URLRECUPERARDOCUMENTOSMULTIPLOS:   https://siecm-middleware-des.apps.nprd.caixa/documentos-multiplos/recuperar
      SIGDA__URL:       https://sigda-api-quarkus-des.apps.nprd.caixa/imagens/v1/dossies/
      SIGDA_URL:        https://sigda-api-quarkus-des.apps.nprd.caixa/imagens/v1/dossies/
      SIICO_PUB_URL:    https://api.des.caixa:8443/informacoes-corporativas-publicas
      SIICO_URL:        https://api.des.caixa:8443/informacoes-corporativas-privadas
      SSL_CERT_DIR:     /opt/app-root/truststore:/opt/app-root/app/Certificados:/etc/pki/tls/certs
      SSO_CLIENTID:     cli-ser-gdd2
      SSO_GRANT_TYPE:   client_credentials
      SSO_TOKENURI:     https://login.des.caixa/auth/realms/intranet/protocol/openid-connect/token
      SWAGGER_CONTACT_EMAIL:    gelos08@caixa.gov.br
      SWAGGER_CONTACT_NAME:     GELOS08
      SWAGGER_CONTACT_URL:      https://devops.caixa/projetos/Caixa/_git/SIGAQ-api-gestao-documental
      SWAGGER_DESCRIPTION:      API de projeto da CD011- Gestão Documental
      SWAGGER_ENABLED:  true
      SWAGGER_TITLE:    API SIGAQ - DES
      SWAGGER_VERSION:  v1
      TIMEOUTCONFIG__TIMEOUTDOCUMENTOMILISSEGUNDOS:     30000
      TIMEOUT_DOCUMENTOS:       3000
      TIMEOUT_DOCUMENTOS_SIGDA: 30000
      TKN_ALG:  RS256
      TKN_AUDS_0:       cli-mob-nbc
      TKN_AUDS_1:       cli-mob-nbm
      TKN_AUDS_2:       cli-ser-gdd2
      TKN_AUDS_3:       cli-web-gaq
      TKN_AZP_0:        cli-mob-nbc
      TKN_AZP_1:        cli-mob-nbm
      TKN_AZP_2:        cli-ser-gdd2
      TKN_AZP_3:        cli-web-gaq
      TKN_E:    AQAB
      TKN_ISSUERS_0:    https://loginxdes.caixa.gov.br/auth/realms/r_inter_siper
      TKN_ISSUERS_1:    https://logindes.caixa.gov.br/auth/realms/internet
      TKN_ISSUERS_2:    https://login.des.caixa/auth/realms/intranet
      TKN_KTY:  RSA
      TKN_USE:  SIG
      JDBC_USER_SECRET: <set to the key 'JDBC_USER_SECRET' in secret 'sigaq-api-gestao-documental-des'> Optional: false
      NORMAS_APIKEY:    <set to the key 'NORMAS_APIKEY' in secret 'sigaq-api-gestao-documental-des'>    Optional: false
      SIICO_APIKEY:     <set to the key 'SIICO_APIKEY' in secret 'sigaq-api-gestao-documental-des'>     Optional: false
      SSO__SECRET_GDD2: <set to the key 'SSO__SECRET_GDD2' in secret 'sigaq-api-gestao-documental-des'> Optional: false
      TKN_KEYSERVICO_KID:       <set to the key 'TKN_KEYSERVICO_KID' in secret 'sigaq-api-gestao-documental-des'>       Optional: false
      TKN_KEYSERVICO_N: <set to the key 'TKN_KEYSERVICO_N' in secret 'sigaq-api-gestao-documental-des'> Optional: false
      TKN_KEYSIPER_KID: <set to the key 'TKN_KEYSIPER_KID' in secret 'sigaq-api-gestao-documental-des'> Optional: false
      DATAGRID_PASSWORD:        <set to the key 'DATAGRID_PASSWORD' in secret 'sigaq-api-gestao-documental-des'>        Optional: false
      SIICO_PUB_APIKEY: <set to the key 'SIICO_PUB_APIKEY' in secret 'sigaq-api-gestao-documental-des'> Optional: false
      TKN_KEYCAIXATEM_KID:      <set to the key 'TKN_KEYCAIXATEM_KID' in secret 'sigaq-api-gestao-documental-des'>      Optional: false
      TKN_KEYCAIXATEM_N:        <set to the key 'TKN_KEYCAIXATEM_N' in secret 'sigaq-api-gestao-documental-des'>        Optional: false
      TKN_KEYSIPER_N:   <set to the key 'TKN_KEYSIPER_N' in secret 'sigaq-api-gestao-documental-des'>   Optional: false
    Mounts:     <none>
  Volumes:      <none>

-sh-4.2$ oc rollout history dc/sigaq-api-gestao-documental-des -n sigaq-des --revision=66
deploymentconfigs "sigaq-api-gestao-documental-des" with revision #66
Pod Template:
  Labels:       CGC_DES=7390
        CGC_OPS=7259
        app=sigaq-api-gestao-documental-des
        deployment=sigaq-api-gestao-documental-des-66
        deploymentconfig=sigaq-api-gestao-documental-des
        name=sigaq-api-gestao-documental-des
  Annotations:  openshift.io/deployment-config.latest-version=66
        openshift.io/deployment-config.name=sigaq-api-gestao-documental-des
        openshift.io/deployment.name=sigaq-api-gestao-documental-des-66
  Containers:
   sigaq-api-gestao-documental-des:
    Image:      default-route-openshift-image-registry.apps.produtos4.caixa/build-images-ads/sigaq-api-gestao-documental:0.0.0.71-SNAPSHOT
    Port:       8080/TCP
    Host Port:  0/TCP
    Limits:
      cpu:      500m
      memory:   256Mi
    Requests:
      cpu:      30m
      memory:   256Mi
    Liveness:   http-get http://:8080/livez delay=110s timeout=20s period=10s #success=1 #failure=3
    Readiness:  http-get http://:8080/healthz delay=110s timeout=20s period=10s #success=1 #failure=3
    Environment:
      TZ:       America/Sao_Paulo
      ALLOWED_HOSTS:    *
      CODIGO_CONSELHO_ADMINISTRATIVO:   5803
      CORS_0:   http://localhost
      CORS_1:   http://localhost:4200
      CORS_2:   https://sigaq-front-end-des.apps.nprd.caixa/
      DATAGRID_ALLOW_UNTRUSTED_CERTIFICATES:    true
      DATAGRID_CACHE_NAME:      UNIDADES_DOCUMENTAIS
      DATAGRID_DEFAULT_EXPIRATION_MINUTES:      1800
      DATAGRID_ENABLED: true
      DATAGRID_FERIADOS_CACHE_NAME:     FERIADOS
      DATAGRID_HOST:    rhdg-external-sigaq-datagrid-des.apps.nprd.caixa
      DATAGRID_NORMAS_CACHE_NAME:       NORMAS_VIGENTES
      DATAGRID_PORT:    443
      DATAGRID_SSL:     true
      DATAGRID_USERNAME:        developer
      HORA_EXECUCAO_DIARIA:     00:00:00
      HTTP_PROXY:       http://proxydes.caixa:80
      HTTPS_PROXY:      http://proxydes.caixa:80
      JDBC_CONNECTION_PORT:     22100
      JDBC_CONNECTION_URL:      AGSQLDES100.extra.caixa.gov.br
      JDBC_DATABASE_NAME:       GAQDB001
      JDBC_INTEGRATED_SECURITY: false
      JDBC_USER_NAME:   SIGAQDB01
      NO_PROXY: .caixa,.nprd.caixa,.des.caixa,.caixa.gov.br,.svc,.cluster.local,localhost,127.0.0.1
      NORMAS_JOB_DELAY_ENTRE_ERROS:     00:00:30
      NORMAS_JOB_DELAY_FALHA_CACHE:     00:05:00
      NORMAS_JOB_DELAY_FALHA_REQUISICAO:        00:00:05
      NORMAS_JOB_EXPIRATION_CACHE_IN_MINUTES:   10080
      NORMAS_JOB_HORARIO_EXECUCAO_DIARIA:       00:00:00
      NORMAS_JOB_HORARIO_MAXIMO_ULTIMA_TENTATIVA:       06:00:00
      NORMAS_JOB_MAX_TENTATIVAS_POR_PAGINA:     3
      NORMAS_URL:       https://api.des.caixa:8443/normas/api
      SIECM_ENABLED:    false
      SIECM_IBM_RECORDS:        https://siecm-middleware-des.apps.nprd.caixa/file-plans
      SIECM_LOCAL_GRAVACAO:     PADRAO
      SIECM_MAX_SIZE_BYTES:     20971520
      SIECM_OS: OS_SIECMTESTE
      SIECM__URLARQUIVOSPEDIDOS:        https://siecm-middleware-des.apps.nprd.caixa/pedidos/arquivos
      SIECM_URL:        https://siecm-middleware-des.apps.nprd.caixa/
      SIECM__URL_METADADOS_DES: https://siecm-middleware-des.apps.nprd.caixa/v3/modelos/metadados
      SIECM__URLRECUPERARDOCUMENTOSMULTIPLOS:   https://siecm-middleware-des.apps.nprd.caixa/documentos-multiplos/recuperar
      SIGDA__URL:       https://sigda-api-quarkus-des.apps.nprd.caixa/imagens/v1/dossies/
      SIGDA_URL:        https://sigda-api-quarkus-des.apps.nprd.caixa/imagens/v1/dossies/
      SIICO_PUB_URL:    https://api.des.caixa:8443/informacoes-corporativas-publicas
      SIICO_URL:        https://api.des.caixa:8443/informacoes-corporativas-privadas
      SSL_CERT_DIR:     /opt/app-root/truststore:/opt/app-root/app/Certificados:/etc/pki/tls/certs
      SSO_CLIENTID:     cli-ser-gdd2
      SSO_GRANT_TYPE:   client_credentials
      SSO_TOKENURI:     https://login.des.caixa/auth/realms/intranet/protocol/openid-connect/token
      SWAGGER_CONTACT_EMAIL:    gelos08@caixa.gov.br
      SWAGGER_CONTACT_NAME:     GELOS08
      SWAGGER_CONTACT_URL:      https://devops.caixa/projetos/Caixa/_git/SIGAQ-api-gestao-documental
      SWAGGER_DESCRIPTION:      API de projeto da CD011- Gestão Documental
      SWAGGER_ENABLED:  true
      SWAGGER_TITLE:    API SIGAQ - DES
      SWAGGER_VERSION:  v1
      TIMEOUTCONFIG__TIMEOUTDOCUMENTOMILISSEGUNDOS:     30000
      TIMEOUT_DOCUMENTOS:       3000
      TIMEOUT_DOCUMENTOS_SIGDA: 30000
      TKN_ALG:  RS256
      TKN_AUDS_0:       cli-mob-nbc
      TKN_AUDS_1:       cli-mob-nbm
      TKN_AUDS_2:       cli-ser-gdd2
      TKN_AUDS_3:       cli-web-gaq
      TKN_AZP_0:        cli-mob-nbc
      TKN_AZP_1:        cli-mob-nbm
      TKN_AZP_2:        cli-ser-gdd2
      TKN_AZP_3:        cli-web-gaq
      TKN_E:    AQAB
      TKN_ISSUERS_0:    https://loginxdes.caixa.gov.br/auth/realms/r_inter_siper
      TKN_ISSUERS_1:    https://logindes.caixa.gov.br/auth/realms/internet
      TKN_ISSUERS_2:    https://login.des.caixa/auth/realms/intranet
      TKN_KTY:  RSA
      TKN_USE:  SIG
      TKN_KEYSIPER_KID: <set to the key 'TKN_KEYSIPER_KID' in secret 'sigaq-api-gestao-documental-des'> Optional: false
      TKN_KEYSIPER_N:   <set to the key 'TKN_KEYSIPER_N' in secret 'sigaq-api-gestao-documental-des'>   Optional: false
      SIICO_PUB_APIKEY: <set to the key 'SIICO_PUB_APIKEY' in secret 'sigaq-api-gestao-documental-des'> Optional: false
      SSO__SECRET_GDD2: <set to the key 'SSO__SECRET_GDD2' in secret 'sigaq-api-gestao-documental-des'> Optional: false
      TKN_KEYCAIXATEM_KID:      <set to the key 'TKN_KEYCAIXATEM_KID' in secret 'sigaq-api-gestao-documental-des'>      Optional: false
      TKN_KEYSERVICO_KID:       <set to the key 'TKN_KEYSERVICO_KID' in secret 'sigaq-api-gestao-documental-des'>       Optional: false
      TKN_KEYSERVICO_N: <set to the key 'TKN_KEYSERVICO_N' in secret 'sigaq-api-gestao-documental-des'> Optional: false
      DATAGRID_PASSWORD:        <set to the key 'DATAGRID_PASSWORD' in secret 'sigaq-api-gestao-documental-des'>        Optional: false
      JDBC_USER_SECRET: <set to the key 'JDBC_USER_SECRET' in secret 'sigaq-api-gestao-documental-des'> Optional: false
      NORMAS_APIKEY:    <set to the key 'NORMAS_APIKEY' in secret 'sigaq-api-gestao-documental-des'>    Optional: false
      SIICO_APIKEY:     <set to the key 'SIICO_APIKEY' in secret 'sigaq-api-gestao-documental-des'>     Optional: false
      TKN_KEYCAIXATEM_N:        <set to the key 'TKN_KEYCAIXATEM_N' in secret 'sigaq-api-gestao-documental-des'>        Optional: false
    Mounts:     <none>
  Volumes:      <none>

-sh-4.2$ oc get events -n sigaq-des --sort-by=.metadata.creationTimestamp | grep -i gestao-documental | tail -30
1h          1h           1         sigaq-api-gestao-documental-des.18f349d86d7275a0             DeploymentConfig                                      Warning   FailedCreate                  sigaq-api-gestao-documental-des-65-deploy   Error creating: pods "sigaq-api-gestao-documental-des-65-hcqfr" is forbidden: [minimum cpu usage per Pod is 200m, but request is 30m, minimum cpu usage per Container is 200m, but request is 30m]
1h          1h           1         sigaq-api-gestao-documental-des.18f349d86cfac972             DeploymentConfig                                      Warning   FailedCreate                  sigaq-api-gestao-documental-des-65-deploy   Error creating: pods "sigaq-api-gestao-documental-des-65-n5n9q" is forbidden: [minimum cpu usage per Pod is 200m, but request is 30m, minimum cpu usage per Container is 200m, but request is 30m]
1h          1h           1         sigaq-api-gestao-documental-des.18f349d95073f9b3             DeploymentConfig                                      Normal    ReplicationControllerScaled   deploymentconfig-controller                 Scaled replication controller "sigaq-api-gestao-documental-des-65" from 1 to 0
<unknown>   <unknown>    0         sigaq-api-gestao-documental-des-66-deploy.18f34a3743092120   Pod                                                   Normal    Scheduled                                                                 Successfully assigned sigaq-des/sigaq-api-gestao-documental-des-66-deploy to ceadecldlx041.nprd.caixa
1h          1h           1         sigaq-api-gestao-documental-des.18f34a373bb68946             DeploymentConfig                                      Normal    DeploymentCreated             deploymentconfig-controller                 Created new replication controller "sigaq-api-gestao-documental-des-66" for version 66
1h          1h           1         sigaq-api-gestao-documental-des-66-deploy.18f34a37adff07fa   Pod                                                   Normal    AddedInterface                multus                                      Add eth0 [25.1.18.52/23] from openshift-sdn
1h          1h           1         sigaq-api-gestao-documental-des-66-deploy.18f34a37b047751b   Pod                     spec.containers{deployment}   Normal    Pulled                        kubelet, ceadecldlx041.nprd.caixa           Container image "quay.io/openshift/okd-content@sha256:0c49a1e144b537b9c69339d504287fe5c6974ffe69a3212345a5608c06db8a18" already present on machine
1h          1h           1         sigaq-api-gestao-documental-des-66-deploy.18f34a37c3bde4c3   Pod                     spec.containers{deployment}   Normal    Created                       kubelet, ceadecldlx041.nprd.caixa           Created container deployment
1h          1h           1         sigaq-api-gestao-documental-des-66-deploy.18f34a37c6c37016   Pod                     spec.containers{deployment}   Normal    Started                       kubelet, ceadecldlx041.nprd.caixa           Started container deployment
1h          1h           1         sigaq-api-gestao-documental-des-66.18f34a3823e440de          ReplicationController                                 Warning   FailedCreate                  replication-controller                      Error creating: pods "sigaq-api-gestao-documental-des-66-vhzhn" is forbidden: [minimum cpu usage per Pod is 200m, but request is 30m, minimum cpu usage per Container is 200m, but request is 30m]
1h          1h           1         sigaq-api-gestao-documental-des-66.18f34a3826d1e2f3          ReplicationController                                 Warning   FailedCreate                  replication-controller                      Error creating: pods "sigaq-api-gestao-documental-des-66-wmj6w" is forbidden: [minimum cpu usage per Pod is 200m, but request is 30m, minimum cpu usage per Container is 200m, but request is 30m]
1h          1h           1         sigaq-api-gestao-documental-des-66.18f34a382e841ea6          ReplicationController                                 Warning   FailedCreate                  replication-controller                      Error creating: pods "sigaq-api-gestao-documental-des-66-dl94z" is forbidden: [minimum cpu usage per Pod is 200m, but request is 30m, minimum cpu usage per Container is 200m, but request is 30m]
1h          1h           1         sigaq-api-gestao-documental-des-66.18f34a382309b273          ReplicationController                                 Warning   FailedCreate                  replication-controller                      Error creating: pods "sigaq-api-gestao-documental-des-66-gqzcw" is forbidden: [minimum cpu usage per Pod is 200m, but request is 30m, minimum cpu usage per Container is 200m, but request is 30m]
1h          1h           1         sigaq-api-gestao-documental-des-66.18f34a3816a84c46          ReplicationController                                 Warning   FailedCreate                  replication-controller                      Error creating: pods "sigaq-api-gestao-documental-des-66-gh78l" is forbidden: [minimum cpu usage per Pod is 200m, but request is 30m, minimum cpu usage per Container is 200m, but request is 30m]
1h          1h           1         sigaq-api-gestao-documental-des-66.18f34a384cc11862          ReplicationController                                 Warning   FailedCreate                  replication-controller                      Error creating: pods "sigaq-api-gestao-documental-des-66-pdz9l" is forbidden: [minimum cpu usage per Pod is 200m, but request is 30m, minimum cpu usage per Container is 200m, but request is 30m]
1h          1h           1         sigaq-api-gestao-documental-des-66.18f34a3838fd7564          ReplicationController                                 Warning   FailedCreate                  replication-controller                      Error creating: pods "sigaq-api-gestao-documental-des-66-m2ckn" is forbidden: [minimum cpu usage per Pod is 200m, but request is 30m, minimum cpu usage per Container is 200m, but request is 30m]
1h          1h           1         sigaq-api-gestao-documental-des-66.18f34a38208723a5          ReplicationController                                 Warning   FailedCreate                  replication-controller                      Error creating: pods "sigaq-api-gestao-documental-des-66-rhszj" is forbidden: [minimum cpu usage per Pod is 200m, but request is 30m, minimum cpu usage per Container is 200m, but request is 30m]
1h          1h           1         sigaq-api-gestao-documental-des-66.18f34a3873aae2bd          ReplicationController                                 Warning   FailedCreate                  replication-controller                      Error creating: pods "sigaq-api-gestao-documental-des-66-5kx2b" is forbidden: [minimum cpu usage per Pod is 200m, but request is 30m, minimum cpu usage per Container is 200m, but request is 30m]
58m         1h           9         sigaq-api-gestao-documental-des-66.18f34a38c0e1321a          ReplicationController                                 Warning   FailedCreate                  replication-controller                      (combined from similar events): Error creating: pods "sigaq-api-gestao-documental-des-66-hf46f" is forbidden: [minimum cpu usage per Pod is 200m, but request is 30m, minimum cpu usage per Container is 200m, but request is 30m]
58m         58m          1         sigaq-api-gestao-documental-des.18f34ac3ca21b86f             DeploymentConfig                                      Warning   FailedCreate                  sigaq-api-gestao-documental-des-66-deploy   Error creating: pods "sigaq-api-gestao-documental-des-66-rhszj" is forbidden: [minimum cpu usage per Pod is 200m, but request is 30m, minimum cpu usage per Container is 200m, but request is 30m]
58m         58m          1         sigaq-api-gestao-documental-des.18f34ac3ca91ed5b             DeploymentConfig                                      Warning   FailedCreate                  sigaq-api-gestao-documental-des-66-deploy   Error creating: pods "sigaq-api-gestao-documental-des-66-gqzcw" is forbidden: [minimum cpu usage per Pod is 200m, but request is 30m, minimum cpu usage per Container is 200m, but request is 30m]
58m         58m          1         sigaq-api-gestao-documental-des.18f34ac3cc1c59b7             DeploymentConfig                                      Warning   FailedCreate                  sigaq-api-gestao-documental-des-66-deploy   Error creating: pods "sigaq-api-gestao-documental-des-66-vhzhn" is forbidden: [minimum cpu usage per Pod is 200m, but request is 30m, minimum cpu usage per Container is 200m, but request is 30m]
58m         58m          1         sigaq-api-gestao-documental-des.18f34ac3cfe2bd08             DeploymentConfig                                      Warning   FailedCreate                  sigaq-api-gestao-documental-des-66-deploy   Error creating: pods "sigaq-api-gestao-documental-des-66-wmj6w" is forbidden: [minimum cpu usage per Pod is 200m, but request is 30m, minimum cpu usage per Container is 200m, but request is 30m]
58m         58m          1         sigaq-api-gestao-documental-des.18f34ac3c9b193dc             DeploymentConfig                                      Warning   FailedCreate                  sigaq-api-gestao-documental-des-66-deploy   Error creating: pods "sigaq-api-gestao-documental-des-66-gh78l" is forbidden: [minimum cpu usage per Pod is 200m, but request is 30m, minimum cpu usage per Container is 200m, but request is 30m]
58m         58m          1         sigaq-api-gestao-documental-des.18f34ac3d578518f             DeploymentConfig                                      Warning   FailedCreate                  sigaq-api-gestao-documental-des-66-deploy   Error creating: pods "sigaq-api-gestao-documental-des-66-m2ckn" is forbidden: [minimum cpu usage per Pod is 200m, but request is 30m, minimum cpu usage per Container is 200m, but request is 30m]
58m         58m          1         sigaq-api-gestao-documental-des.18f34ac3d6539513             DeploymentConfig                                      Warning   FailedCreate                  sigaq-api-gestao-documental-des-66-deploy   Error creating: pods "sigaq-api-gestao-documental-des-66-pdz9l" is forbidden: [minimum cpu usage per Pod is 200m, but request is 30m, minimum cpu usage per Container is 200m, but request is 30m]
58m         58m          1         sigaq-api-gestao-documental-des.18f34ac3d6b16d6e             DeploymentConfig                                      Warning   FailedCreate                  sigaq-api-gestao-documental-des-66-deploy   Error creating: pods "sigaq-api-gestao-documental-des-66-5kx2b" is forbidden: [minimum cpu usage per Pod is 200m, but request is 30m, minimum cpu usage per Container is 200m, but request is 30m]
58m         58m          1         sigaq-api-gestao-documental-des.18f34ac3e13b8523             DeploymentConfig                                      Warning   FailedCreate                  sigaq-api-gestao-documental-des-66-deploy   (combined from similar events): Error creating: pods "sigaq-api-gestao-documental-des-66-9ksq7" is forbidden: [minimum cpu usage per Pod is 200m, but request is 30m, minimum cpu usage per Container is 200m, but request is 30m]
58m         58m          1         sigaq-api-gestao-documental-des.18f34ac3d23294bc             DeploymentConfig                                      Warning   FailedCreate                  sigaq-api-gestao-documental-des-66-deploy   Error creating: pods "sigaq-api-gestao-documental-des-66-dl94z" is forbidden: [minimum cpu usage per Pod is 200m, but request is 30m, minimum cpu usage per Container is 200m, but request is 30m]
58m         58m          1         sigaq-api-gestao-documental-des.18f34ac48ef253c9             DeploymentConfig                                      Normal    ReplicationControllerScaled   deploymentconfig-controller                 Scaled replication controller "sigaq-api-gestao-documental-des-66" from 1 to 0
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc rollout latest dc/sigaq-api-gestao-documental-des -n sigaq-des
deploymentconfig.apps.openshift.io/sigaq-api-gestao-documental-des rolled out
-sh-4.2$ oc get pods -n sigaq-des -w | grep gestao-documental
sigaq-api-gestao-documental-des-59-deploy   0/1       Completed   0          10d
sigaq-api-gestao-documental-des-60-deploy   0/1       Completed   0          10d
sigaq-api-gestao-documental-des-60-tsrtl    1/1       Running     27         3d
sigaq-api-gestao-documental-des-61-deploy   0/1       Error       0          5d
sigaq-api-gestao-documental-des-62-deploy   0/1       Error       0          5d
sigaq-api-gestao-documental-des-63-deploy   0/1       Error       0          5d
sigaq-api-gestao-documental-des-64-deploy   0/1       Error       0          5d
sigaq-api-gestao-documental-des-65-deploy   0/1       Error       0          1h
sigaq-api-gestao-documental-des-66-deploy   0/1       Error       0          1h
sigaq-api-gestao-documental-des-67-deploy   1/1       Running     0          6s
^C
-sh-4.2$ oc get pods -n sigaq-des -w | grep gestao-documental
sigaq-api-gestao-documental-des-59-deploy   0/1       Completed   0          10d
sigaq-api-gestao-documental-des-60-deploy   0/1       Completed   0          10d
sigaq-api-gestao-documental-des-60-tsrtl    1/1       Running     27         3d
sigaq-api-gestao-documental-des-61-deploy   0/1       Error       0          5d
sigaq-api-gestao-documental-des-62-deploy   0/1       Error       0          5d
sigaq-api-gestao-documental-des-63-deploy   0/1       Error       0          5d
sigaq-api-gestao-documental-des-64-deploy   0/1       Error       0          5d
sigaq-api-gestao-documental-des-65-deploy   0/1       Error       0          1h
sigaq-api-gestao-documental-des-66-deploy   0/1       Error       0          1h
sigaq-api-gestao-documental-des-67-deploy   1/1       Running     0          17s
sigaq-api-gestao-documental-des-67-deploy   0/1       Error     0         10m
sigaq-api-gestao-documental-des-67-deploy   0/1       Error     0         10m
^C
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc get dc sipii-jboss-internet-novo-tqs -n sipii-tqs -o jsonpath='{.spec.template.spec.containers[0].readinessProbe}{"\n"}{.spec.template.spec.containers[0].livenessProbe}{"\n"}'
map[periodSeconds:10 successThreshold:1 failureThreshold:3 tcpSocket:map[port:8080] initialDelaySeconds:60 timeoutSeconds:1]
map[tcpSocket:map[port:8080] initialDelaySeconds:60 timeoutSeconds:1 periodSeconds:10 successThreshold:1 failureThreshold:3]
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc get pods -n sigaq-des -w | grep gestao-documental
sigaq-api-gestao-documental-des-59-deploy   0/1       Completed   0          11d
sigaq-api-gestao-documental-des-60-deploy   0/1       Completed   0          10d
sigaq-api-gestao-documental-des-60-tsrtl    1/1       Running     27         3d
sigaq-api-gestao-documental-des-61-deploy   0/1       Error       0          5d
sigaq-api-gestao-documental-des-62-deploy   0/1       Error       0          5d
sigaq-api-gestao-documental-des-63-deploy   0/1       Error       0          5d
sigaq-api-gestao-documental-des-64-deploy   0/1       Error       0          5d
sigaq-api-gestao-documental-des-65-deploy   0/1       Error       0          1h
sigaq-api-gestao-documental-des-66-deploy   0/1       Error       0          1h
sigaq-api-gestao-documental-des-67-deploy   0/1       Error       0          21m

