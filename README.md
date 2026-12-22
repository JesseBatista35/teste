
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ bash
[p585600@cadsvaprlx067 ~]$ for a in des des2-des des3-des des4-des des5-des; do
>   echo -n "$a: "
>   oc get secret sideo-backend-$a -n sideo-des -o jsonpath='{.data.QUARKUS_DATASOURCE_PASSWORD}' | base64 -d | wc -c
> done
des: 8
des2-des: 8
des3-des: 8
des4-des: 0
des5-des: 0
[p585600@cadsvaprlx067 ~]$ oc exec dc/sideo-backend-des3-des -n sideo-des -- curl -s http://localhost:8080/q/health/ready
error: invalid resource name "dc/sideo-backend-des3-des": [may not contain '/']
[p585600@cadsvaprlx067 ~]$


Skip to main content
projetos
/
Caixa
/
Pipelines
Search








All pipelines

SIDEO

SIDEO-backend
Predefined variables
SonarQube Variables (1)
Variáveis com dados do SonarQube
Scopes: Release
Usuario-Azure-DevOps (12)
Scopes: Release
MONITORACAO_LOGS (4)
REQ000143540550 - Conforme autorizado na req por FLAVIO ALMEIDA GAGLIARDI, removido as variáveis JAVA_OPTS_MONITORING e URL_APM_SERVER, por entrar em conflitos com releases que utilizam o Application Insights
Scopes: Release
EGRESS_IP_OKD (88)
WO0000072264656 - Config Portal Infrafácil NO_PROXY
Scopes: Release
OKD-REGISTRY-CENTRALIZADO (6)
Credenciais para o Registry Centralizado - Produtos 4 (OKD)
Scopes: Release
Compartilhamentos (4)
Scopes: Release
OKD-4-NPRD (12)
Credenciais para o Cluster OKD4 de NPRD (DES/TQS/HMP)
Scopes: EC DES,EC TQS,EC DES2,EC DES3,EC DES4 +2
SIDEO-BACKEND-DES (81)
Grupo de variáveis de SIDEO-BACKEND-DES

Scopes: EC DES
B3_AUTH_CLIENT_SECRET
********
B3_AUTH_PASSWORD
********
PATH_DESTINO
/sideo
PATH_NFS
/ifs/CADSVISISD4/SERVIDORES/CETAD/SIDEO
SECRET_DB2
********
SERVER_NFS
nfsctcnprd.ctc.caixa
SIDEO_CLIENT_SECRET
********
SIZE_VOLUME
20Gi
_ENV.API_MANAGER
https://api.des.caixa:8443
_ENV.API_MANAGER_KEY
l7ab50a99eb17043d6837cee5cd9149127
_ENV.APPLICATIONINSIGHTS_CONNECTION_STRING
"InstrumentationKey=af499966-a437-4fed-9f90-b415f82a8004;IngestionEndpoint=https://brazilsouth-1.in.applicationinsights.azure.com/;LiveEndpoint=https://brazilsouth.livediagnostics.monitor.azure.com/;ApplicationId=a01e21cf-4bd6-4cc1-a2ae-ee472b949e35"
_ENV.APPLICATIONINSIGHTS_INSTRUMENTATION_LOGGING_LEVEL
DEBUG
_ENV.APPLICATIONINSIGHTS_PROXY
http://proxydes.caixa:80
_ENV.APPLICATIONINSIGHTS_ROLE_NAME
SIDEO-BACKEND-DES
_ENV.APPLICATIONINSIGHTS_SAMPLING_PERCENTAGE
100
_ENV.APPLICATIONINSIGHTS_SELF_DIAGNOSTICS_LEVEL
INFO
_ENV.CORS_ORIGINS
https://sideo-frontend-des.apps.nprd.caixa
_ENV.HTTPS_PROXY
http://proxydes.caixa:80
_ENV.HTTP_PROXY
http://proxydes.caixa:80
_ENV.JAVA_OPTIONS_APPEND
"-Xms2048m -Xmx2048m -Djavax.net.ssl.trustStore=/deployments/sideo27-caixa-truststore-acteste-nprd.jks -Djavax.net.ssl.trustStorePassword=changeit -Djavax.net.ssl.trustStoreType=jks"
_ENV.LOGS_LEVEL
DEBUG
_ENV.NO_PROXY
*.caixa
_ENV.QUARKUS.DATASOURCE.DB-KIND
db2
_ENV.QUARKUS.HIBERNATE-ORM.DIALECT
org.hibernate.dialect.DB2zDialect
_ENV.QUARKUS.REST-CLIENT.ENCERRAMENTOCONTAS.URL
https://sideo-encerramento-de-contas-des.apps.nprd.caixa
_ENV.QUARKUS.REST-CLIENT.SSO.URL
https://login.des.caixa/auth/realms/intranet/protocol/openid-connect/token
_ENV.QUARKUS_DATASOURCE_DB-KIND
db2
_ENV.QUARKUS_DATASOURCE_DEVSERVICES_ENABLED
false
_ENV.QUARKUS_DATASOURCE_JDBC_DRIVER
com.ibm.db2.jcc.DB2Driver
_ENV.QUARKUS_DATASOURCE_JDBC_URL
jdbc:db2://10.192.224.76:5021/CSD1
_ENV.QUARKUS_DATASOURCE_USERNAME
SDEODB02
_ENV.QUARKUS_HIBERNATE-ORM_DATABASE_DEFAULT-SCHEMA
DEC
_ENV.QUARKUS_HIBERNATE-ORM_VALIDATE-IN-DEV-MODE
true
_ENV.QUARKUS_HTTP_ACCESS-LOG_ENABLED
true
_ENV.QUARKUS_HTTP_AUTH_PERMISSION_PERMIT-OPENAPI_PATHS
/q/openapi/*
_ENV.QUARKUS_HTTP_AUTH_PERMISSION_PERMIT-OPENAPI_POLICY
permit
_ENV.QUARKUS_HTTP_AUTH_PERMISSION_PERMIT-SWAGGER_PATHS
/q/swagger-ui/*
_ENV.QUARKUS_HTTP_AUTH_PERMISSION_PERMIT-SWAGGER_POLICY
permit
_ENV.QUARKUS_HTTP_CORS
true
_ENV.QUARKUS_HTTP_CORS_ACCESS-CONTROL-ALLOW-CREDENTIALS
true
_ENV.QUARKUS_HTTP_CORS_HEADERS
Authorization,Content-Type,tipo
_ENV.QUARKUS_HTTP_CORS_METHODS
GET,POST,PUT,DELETE,OPTIONS
_ENV.QUARKUS_HTTP_CORS_ORIGINS
https://sideo-frontend-des.apps.nprd.caixa
_ENV.QUARKUS_HTTP_PORT
8881
_ENV.QUARKUS_OIDC-CLIENT_AUTH-SERVER-URL
https://login.des.caixa/auth/realms/intranet
_ENV.QUARKUS_OIDC-CLIENT_CLIENT-ID
cli-ser-deo
_ENV.QUARKUS_OIDC-CLIENT_CREDENTIALS_SECRET
92b47e66-2de3-4909-bed1-6c780b2fc5fb
_ENV.QUARKUS_OIDC_AUTH-SERVER-URL
https://login.des.caixa/auth/realms/intranet
_ENV.QUARKUS_OIDC_CLIENT_AUTH_SERVER_URL
https://login.des.caixa/auth/realms/intranet
_ENV.QUARKUS_OIDC_INTERNET_AUTH-SERVER-URL
https://logindes.caixa.gov.br/auth/realms/internet
_ENV.QUARKUS_OIDC_INTERNET_AUTH_SERVER_URL
https://login.des.caixa/auth/realms/intranet
_ENV.QUARKUS_REST-CLIENT_APIMANAGER_CONNECT-TIMEOUT
10000
_ENV.QUARKUS_REST-CLIENT_APIMANAGER_CONNECTION-POOL-SIZE
32
_ENV.QUARKUS_REST-CLIENT_APIMANAGER_READ-TIMEOUT
10000
_ENV.QUARKUS_REST-CLIENT_APIMANAGER_URL
https://api.des.caixa:8443
_ENV.QUARKUS_REST_CLIENT_APIMANAGER_CONNECTION_POOL_SIZE
32
_ENV.QUARKUS_REST_CLIENT_APIMANAGER_CONNECT_TIMEOUT
10000
_ENV.QUARKUS_REST_CLIENT_APIMANAGER_URL
https://api.des.caixa:8443
_ENV.QUARKUS_SMALLRYE-HEALTH_ROOT-PATH
health
_ENV.QUARKUS_SMALLRYE_HEALTH_ROOT_PATH
/health
_ENV.QUARKUS_SWAGGER-UI_ALWAYS-INCLUDE
false
_ENV.QUARKUS_SWAGGER-UI_ENABLE
true
_ENV.QUARKUS_SWAGGER_UI_ALWAYS_INCLUDE
false
_ENV.QUARKUS_SWAGGER_UI_ENABLE
true
_ENV.QUARKUS_VAULT_DEVSERVICES_ENABLED
false
_ENV.SIDEO_AMBIENTE
des
_ENV.SIDEO_API_KEY
********
_ENV.administrador
DEO_MASTER
_SECRET.QUARKUS_DATASOURCE_PASSWORD
#{SECRET_DB2}#
_SECRET.SIDEO_CLIENT_SECRET
#{SIDEO_CLIENT_SECRET}#
quarkus.datasource.jdbc.detect-statement-leaks
false
quarkus.hibernate-orm.statistics
true
quarkus.log.category."io.agroal".level
TRACE
quarkus.log.category."io.agroal.pool".level
TRACE
quarkus.log.category."io.quarkus.oidc".level
DEBUG
quarkus.log.category."io.quarkus.oidc.client".level
TRACE
quarkus.log.category."io.smallrye.config".level
DEBUG
quarkus.log.category."org.hibernate.stat".level
DEBUG
quarkus.log.category."org.jboss.resteasy.reactive.client.logging".level
DEBUG
quarkus.rest-client.logging.body-limit
4096
quarkus.rest-client.logging.scope
request-response
SIDEO-BACKEND-TQS (81)
Grupo de variáveis de SIDEO-BACKEND-TQS
Scopes: EC TQS
B3_AUTH_CLIENT_SECRET
********
B3_AUTH_PASSWORD
********
PATH_DESTINO
/sideo
PATH_NFS
/ifs/CADSVISISD4/SERVIDORES/CETAD/SIDEO
SECRET_DB2
********
SERVER_NFS
nfsctcnprd.ctc.caixa
SIDEO_CLIENT_SECRET
********
SIZE_VOLUME
20Gi
_ENV.API_MANAGER
https://api.des.caixa:8443
_ENV.API_MANAGER_KEY
l7ab50a99eb17043d6837cee5cd9149127
_ENV.APPLICATIONINSIGHTS_CONNECTION_STRING
"InstrumentationKey=af499966-a437-4fed-9f90-b415f82a8004;IngestionEndpoint=https://brazilsouth-1.in.applicationinsights.azure.com/;LiveEndpoint=https://brazilsouth.livediagnostics.monitor.azure.com/;ApplicationId=a01e21cf-4bd6-4cc1-a2ae-ee472b949e35"
_ENV.APPLICATIONINSIGHTS_INSTRUMENTATION_LOGGING_LEVEL
INFO
_ENV.APPLICATIONINSIGHTS_PROXY
http://proxytqs.caixa:80
_ENV.APPLICATIONINSIGHTS_ROLE_NAME
SIDEO-BACKEND-TQS
_ENV.APPLICATIONINSIGHTS_SAMPLING_PERCENTAGE
100
_ENV.APPLICATIONINSIGHTS_SELF_DIAGNOSTICS_LEVEL
INFO
_ENV.CORS_ORIGINS
https://sideo-frontend-tqs.apps.nprd.caixa
_ENV.HTTPS_PROXY
http://proxytqs.caixa:80
_ENV.HTTP_PROXY
http://proxytqs.caixa:80
_ENV.JAVA_OPTIONS_APPEND
"-Xms2048m -Xmx2048m -Djavax.net.ssl.trustStore=/deployments/sideo27-caixa-truststore-acteste-nprd.jks -Djavax.net.ssl.trustStorePassword=changeit -Djavax.net.ssl.trustStoreType=jks"
_ENV.LOGS_LEVEL
DEBUG
_ENV.NO_PROXY
*.caixa
_ENV.QUARKUS.DATASOURCE.DB-KIND
db2
_ENV.QUARKUS.HIBERNATE-ORM.DIALECT
org.hibernate.dialect.DB2zDialect
_ENV.QUARKUS.REST-CLIENT.ENCERRAMENTOCONTAS.URL
https://sideo-encerramento-de-contas-tqs.apps.nprd.caixa
_ENV.QUARKUS.REST-CLIENT.SSO.URL
https://login.tqs.caixa/auth/realms/intranet/protocol/openid-connect/token
_ENV.QUARKUS_DATASOURCE_DB-KIND
db2
_ENV.QUARKUS_DATASOURCE_DEVSERVICES_ENABLED
false
_ENV.QUARKUS_DATASOURCE_JDBC_DRIVER
com.ibm.db2.jcc.DB2Driver
_ENV.QUARKUS_DATASOURCE_JDBC_URL
jdbc:db2://10.192.224.76:5023/CSD2
_ENV.QUARKUS_DATASOURCE_USERNAME
SDEOTB02
_ENV.QUARKUS_HIBERNATE-ORM_DATABASE_DEFAULT-SCHEMA
DEC
_ENV.QUARKUS_HIBERNATE-ORM_VALIDATE-IN-DEV-MODE
true
_ENV.QUARKUS_HTTP_ACCESS-LOG_ENABLED
true
_ENV.QUARKUS_HTTP_AUTH_PERMISSION_PERMIT-OPENAPI_PATHS
/q/openapi/*
_ENV.QUARKUS_HTTP_AUTH_PERMISSION_PERMIT-OPENAPI_POLICY
permit
_ENV.QUARKUS_HTTP_AUTH_PERMISSION_PERMIT-SWAGGER_PATHS
/q/swagger-ui/*
_ENV.QUARKUS_HTTP_AUTH_PERMISSION_PERMIT-SWAGGER_POLICY
permit
_ENV.QUARKUS_HTTP_CORS
true
_ENV.QUARKUS_HTTP_CORS_ACCESS-CONTROL-ALLOW-CREDENTIALS
true
_ENV.QUARKUS_HTTP_CORS_HEADERS
Authorization,Content-Type,tipo
_ENV.QUARKUS_HTTP_CORS_METHODS
GET,POST,PUT,DELETE,OPTIONS
_ENV.QUARKUS_HTTP_CORS_ORIGINS
https://sideo-frontend-tqs.apps.nprd.caixa
_ENV.QUARKUS_HTTP_PORT
8080
_ENV.QUARKUS_OIDC-CLIENT_AUTH-SERVER-URL
https://login.tqs.caixa/auth/realms/intranet
_ENV.QUARKUS_OIDC-CLIENT_CLIENT-ID
cli-ser-deo
_ENV.QUARKUS_OIDC-CLIENT_CREDENTIALS_SECRET
********
_ENV.QUARKUS_OIDC_AUTH-SERVER-URL
https://login.tqs.caixa/auth/realms/intranet
_ENV.QUARKUS_OIDC_INTERNET_AUTH-SERVER-URL
https://logintqs.caixa.gov.br/auth/realms/internet
_ENV.QUARKUS_REST-CLIENT_APIMANAGER_CONNECT-TIMEOUT
10000
_ENV.QUARKUS_REST-CLIENT_APIMANAGER_CONNECTION-POOL-SIZE
32
_ENV.QUARKUS_REST-CLIENT_APIMANAGER_READ-TIMEOUT
10000
_ENV.QUARKUS_REST-CLIENT_APIMANAGER_URL
https://api.des.caixa:8443
_ENV.QUARKUS_SMALLRYE-HEALTH_ROOT-PATH
health
_ENV.QUARKUS_SWAGGER-UI_ALWAYS-INCLUDE
false
_ENV.QUARKUS_SWAGGER-UI_ENABLE
true
_ENV.QUARKUS_VAULT_DEVSERVICES_ENABLED
false
_ENV.SIDEO_AMBIENTE
tqs
_ENV.SIDEO_API_KEY
********
_ENV.administrador
DEO_MASTER
_SECRET.QUARKUS_DATASOURCE_PASSWORD
#{SECRET_DB2}#
_SECRET.SIDEO_CLIENT_SECRET
#{SIDEO_CLIENT_SECRET}#
quarkus.datasource.jdbc.detect-statement-leaks
false
quarkus.hibernate-orm.log.sql
true
quarkus.hibernate-orm.statistics
true
quarkus.log.category."br.gov.caixa".level
DEBUG
quarkus.log.category."io.agroal".level
TRACE
quarkus.log.category."io.agroal.pool".level
TRACE
quarkus.log.category."io.quarkus.oidc".level
DEBUG
quarkus.log.category."io.quarkus.oidc.client".level
TRACE
quarkus.log.category."io.quarkus.oidc.runtime".level
DEBUG
quarkus.log.category."io.quarkus.security".level
DEBUG
quarkus.log.category."io.quarkus.vertx.http.runtime.security".level
DEBUG
quarkus.log.category."io.smallrye.config".level
DEBUG
quarkus.log.category."org.hibernate.SQL".level
DEBUG
quarkus.log.category."org.hibernate.engine.jdbc.spi.SqlExceptionHelper".level
DEBUG
quarkus.log.category."org.hibernate.orm.jdbc.bind".level
TRACE
quarkus.log.category."org.hibernate.stat".level
DEBUG
quarkus.log.category."org.jboss.resteasy.reactive.client.logging".level
DEBUG
quarkus.rest-client.logging.body-limit
4096
quarkus.rest-client.logging.scope
request-response
SIDEO-BACKEND-DES2 (81)
Grupo de variáveis de SIDEO-BACKEND-DES2
Scopes: EC DES2
B3_AUTH_CLIENT_SECRET
********
B3_AUTH_PASSWORD
********
PATH_DESTINO
/sideo
PATH_NFS
/ifs/CADSVISISD4/SERVIDORES/CETAD/SIDEO
SECRET_DB2
********
SERVER_NFS
nfsctcnprd.ctc.caixa
SIDEO_CLIENT_SECRET
********
SIZE_VOLUME
20Gi
_ENV.API_MANAGER
https://api.des.caixa:8443
_ENV.API_MANAGER_KEY
l7ab50a99eb17043d6837cee5cd9149127
_ENV.APPLICATIONINSIGHTS_CONNECTION_STRING
"InstrumentationKey=af499966-a437-4fed-9f90-b415f82a8004;IngestionEndpoint=https://brazilsouth-1.in.applicationinsights.azure.com/;LiveEndpoint=https://brazilsouth.livediagnostics.monitor.azure.com/;ApplicationId=a01e21cf-4bd6-4cc1-a2ae-ee472b949e35"
_ENV.APPLICATIONINSIGHTS_INSTRUMENTATION_LOGGING_LEVEL
DEBUG
_ENV.APPLICATIONINSIGHTS_PROXY
http://proxydes.caixa:80
_ENV.APPLICATIONINSIGHTS_ROLE_NAME
SIDEO-BACKEND-DES2
_ENV.APPLICATIONINSIGHTS_SAMPLING_PERCENTAGE
100
_ENV.APPLICATIONINSIGHTS_SELF_DIAGNOSTICS_LEVEL
INFO
_ENV.CORS_ORIGINS
https://sideo-frontend-des2-des.apps.nprd.caixa
_ENV.HTTPS_PROXY
http://proxydes.caixa:80
_ENV.HTTP_PROXY
http://proxydes.caixa:80
_ENV.JAVA_OPTIONS_APPEND
"-Xms2048m -Xmx2048m -Djavax.net.ssl.trustStore=/deployments/sideo27-caixa-truststore-acteste-nprd.jks -Djavax.net.ssl.trustStorePassword=changeit -Djavax.net.ssl.trustStoreType=jks"
_ENV.LOGS_LEVEL
DEBUG
_ENV.NO_PROXY
*.caixa
_ENV.QUARKUS.DATASOURCE.DB-KIND
db2
_ENV.QUARKUS.HIBERNATE-ORM.DIALECT
org.hibernate.dialect.DB2zDialect
_ENV.QUARKUS.REST-CLIENT.ENCERRAMENTOCONTAS.URL
https://sideo-encerramento-de-contas-des.apps.nprd.caixa
_ENV.QUARKUS.REST-CLIENT.SSO.URL
https://login.des.caixa/auth/realms/intranet/protocol/openid-connect/token
_ENV.QUARKUS_DATASOURCE_DB-KIND
db2
_ENV.QUARKUS_DATASOURCE_DEVSERVICES_ENABLED
false
_ENV.QUARKUS_DATASOURCE_JDBC_DRIVER
com.ibm.db2.jcc.DB2Driver
_ENV.QUARKUS_DATASOURCE_JDBC_URL
jdbc:db2://10.192.224.76:5021/CSD1
_ENV.QUARKUS_DATASOURCE_USERNAME
SDEODB02
_ENV.QUARKUS_HIBERNATE-ORM_DATABASE_DEFAULT-SCHEMA
DEC
_ENV.QUARKUS_HIBERNATE-ORM_VALIDATE-IN-DEV-MODE
true
_ENV.QUARKUS_HTTP_ACCESS-LOG_ENABLED
true
_ENV.QUARKUS_HTTP_AUTH_PERMISSION_PERMIT-OPENAPI_PATHS
/q/openapi/*
_ENV.QUARKUS_HTTP_AUTH_PERMISSION_PERMIT-OPENAPI_POLICY
permit
_ENV.QUARKUS_HTTP_AUTH_PERMISSION_PERMIT-SWAGGER_PATHS
/q/swagger-ui/*
_ENV.QUARKUS_HTTP_AUTH_PERMISSION_PERMIT-SWAGGER_POLICY
permit
_ENV.QUARKUS_HTTP_CORS
true
_ENV.QUARKUS_HTTP_CORS_ACCESS-CONTROL-ALLOW-CREDENTIALS
true
_ENV.QUARKUS_HTTP_CORS_HEADERS
Authorization,Content-Type,tipo
_ENV.QUARKUS_HTTP_CORS_METHODS
GET,POST,PUT,DELETE,OPTIONS
_ENV.QUARKUS_HTTP_CORS_ORIGINS
https://sideo-frontend-des2-des.apps.nprd.caixa
_ENV.QUARKUS_HTTP_PORT
8881
_ENV.QUARKUS_OIDC-CLIENT_AUTH-SERVER-URL
https://login.des.caixa/auth/realms/intranet
_ENV.QUARKUS_OIDC-CLIENT_CLIENT-ID
cli-ser-deo
_ENV.QUARKUS_OIDC-CLIENT_CREDENTIALS_SECRET
92b47e66-2de3-4909-bed1-6c780b2fc5fb
_ENV.QUARKUS_OIDC_AUTH-SERVER-URL
https://login.des.caixa/auth/realms/intranet
_ENV.QUARKUS_OIDC_CLIENT_AUTH_SERVER_URL
https://login.des.caixa/auth/realms/intranet
_ENV.QUARKUS_OIDC_INTERNET_AUTH-SERVER-URL
https://logindes.caixa.gov.br/auth/realms/internet
_ENV.QUARKUS_OIDC_INTERNET_AUTH_SERVER_URL
https://login.des.caixa/auth/realms/intranet
_ENV.QUARKUS_REST-CLIENT_APIMANAGER_CONNECT-TIMEOUT
10000
_ENV.QUARKUS_REST-CLIENT_APIMANAGER_CONNECTION-POOL-SIZE
32
_ENV.QUARKUS_REST-CLIENT_APIMANAGER_READ-TIMEOUT
10000
_ENV.QUARKUS_REST-CLIENT_APIMANAGER_URL
https://api.des.caixa:8443
_ENV.QUARKUS_REST_CLIENT_APIMANAGER_CONNECTION_POOL_SIZE
32
_ENV.QUARKUS_REST_CLIENT_APIMANAGER_CONNECT_TIMEOUT
10000
_ENV.QUARKUS_REST_CLIENT_APIMANAGER_URL
https://api.des.caixa:8443
_ENV.QUARKUS_SMALLRYE-HEALTH_ROOT-PATH
health
_ENV.QUARKUS_SMALLRYE_HEALTH_ROOT_PATH
/health
_ENV.QUARKUS_SWAGGER-UI_ALWAYS-INCLUDE
false
_ENV.QUARKUS_SWAGGER-UI_ENABLE
true
_ENV.QUARKUS_SWAGGER_UI_ALWAYS_INCLUDE
false
_ENV.QUARKUS_SWAGGER_UI_ENABLE
true
_ENV.QUARKUS_VAULT_DEVSERVICES_ENABLED
false
_ENV.SIDEO_AMBIENTE
des
_ENV.SIDEO_API_KEY
********
_ENV.administrador
DEO_MASTER
_SECRET.QUARKUS_DATASOURCE_PASSWORD
#{SECRET_DB2}#
_SECRET.SIDEO_CLIENT_SECRET
#{SIDEO_CLIENT_SECRET}#
quarkus.datasource.jdbc.detect-statement-leaks
false
quarkus.hibernate-orm.statistics
true
quarkus.log.category."io.agroal".level
TRACE
quarkus.log.category."io.agroal.pool".level
TRACE
quarkus.log.category."io.quarkus.oidc".level
DEBUG
quarkus.log.category."io.quarkus.oidc.client".level
TRACE
quarkus.log.category."io.smallrye.config".level
DEBUG
quarkus.log.category."org.hibernate.stat".level
DEBUG
quarkus.log.category."org.jboss.resteasy.reactive.client.logging".level
DEBUG
quarkus.rest-client.logging.body-limit
4096
quarkus.rest-client.logging.scope
request-response
SIDEO-BACKEND-DES3 (81)
Grupo de variáveis de SIDEO-BACKEND-DES
Scopes: EC DES3
B3_AUTH_CLIENT_SECRET
********
B3_AUTH_PASSWORD
********
PATH_DESTINO
/sideo
PATH_NFS
/ifs/CADSVISISD4/SERVIDORES/CETAD/SIDEO
SECRET_DB2
********
SERVER_NFS
nfsctcnprd.ctc.caixa
SIDEO_CLIENT_SECRET
********
SIZE_VOLUME
20Gi
_ENV.API_MANAGER
https://api.des.caixa:8443
_ENV.API_MANAGER_KEY
l7ab50a99eb17043d6837cee5cd9149127
_ENV.APPLICATIONINSIGHTS_CONNECTION_STRING
"InstrumentationKey=af499966-a437-4fed-9f90-b415f82a8004;IngestionEndpoint=https://brazilsouth-1.in.applicationinsights.azure.com/;LiveEndpoint=https://brazilsouth.livediagnostics.monitor.azure.com/;ApplicationId=a01e21cf-4bd6-4cc1-a2ae-ee472b949e35"
_ENV.APPLICATIONINSIGHTS_INSTRUMENTATION_LOGGING_LEVEL
DEBUG
_ENV.APPLICATIONINSIGHTS_PROXY
http://proxydes.caixa:80
_ENV.APPLICATIONINSIGHTS_ROLE_NAME
SIDEO-BACKEND-DES3
_ENV.APPLICATIONINSIGHTS_SAMPLING_PERCENTAGE
100
_ENV.APPLICATIONINSIGHTS_SELF_DIAGNOSTICS_LEVEL
INFO
_ENV.CORS_ORIGINS
https://sideo-frontend-des3-des.apps.nprd.caixa
_ENV.HTTPS_PROXY
http://proxydes.caixa:80
_ENV.HTTP_PROXY
http://proxydes.caixa:80
_ENV.JAVA_OPTIONS_APPEND
"-Xms2048m -Xmx2048m -Djavax.net.ssl.trustStore=/deployments/sideo27-caixa-truststore-acteste-nprd.jks -Djavax.net.ssl.trustStorePassword=changeit -Djavax.net.ssl.trustStoreType=jks"
_ENV.LOGS_LEVEL
DEBUG
_ENV.NO_PROXY
*.caixa
_ENV.QUARKUS.DATASOURCE.DB-KIND
db2
_ENV.QUARKUS.HIBERNATE-ORM.DIALECT
org.hibernate.dialect.DB2zDialect
_ENV.QUARKUS.REST-CLIENT.ENCERRAMENTOCONTAS.URL
https://sideo-encerramento-de-contas-des.apps.nprd.caixa
_ENV.QUARKUS.REST-CLIENT.SSO.URL
https://login.des.caixa/auth/realms/intranet/protocol/openid-connect/token
_ENV.QUARKUS_DATASOURCE_DB-KIND
db2
_ENV.QUARKUS_DATASOURCE_DEVSERVICES_ENABLED
false
_ENV.QUARKUS_DATASOURCE_JDBC_DRIVER
com.ibm.db2.jcc.DB2Driver
_ENV.QUARKUS_DATASOURCE_JDBC_URL
jdbc:db2://10.192.224.76:5021/CSD1
_ENV.QUARKUS_DATASOURCE_USERNAME
SDEODB02
_ENV.QUARKUS_HIBERNATE-ORM_DATABASE_DEFAULT-SCHEMA
DEC
_ENV.QUARKUS_HIBERNATE-ORM_VALIDATE-IN-DEV-MODE
true
_ENV.QUARKUS_HTTP_ACCESS-LOG_ENABLED
true
_ENV.QUARKUS_HTTP_AUTH_PERMISSION_PERMIT-OPENAPI_PATHS
/q/openapi/*
_ENV.QUARKUS_HTTP_AUTH_PERMISSION_PERMIT-OPENAPI_POLICY
permit
_ENV.QUARKUS_HTTP_AUTH_PERMISSION_PERMIT-SWAGGER_PATHS
/q/swagger-ui/*
_ENV.QUARKUS_HTTP_AUTH_PERMISSION_PERMIT-SWAGGER_POLICY
permit
_ENV.QUARKUS_HTTP_CORS
true
_ENV.QUARKUS_HTTP_CORS_ACCESS-CONTROL-ALLOW-CREDENTIALS
true
_ENV.QUARKUS_HTTP_CORS_HEADERS
Authorization,Content-Type,tipo
_ENV.QUARKUS_HTTP_CORS_METHODS
GET,POST,PUT,DELETE,OPTIONS
_ENV.QUARKUS_HTTP_CORS_ORIGINS
https://sideo-frontend-des3-des.apps.nprd.caixa
_ENV.QUARKUS_HTTP_PORT
8881
_ENV.QUARKUS_OIDC-CLIENT_AUTH-SERVER-URL
https://login.des.caixa/auth/realms/intranet
_ENV.QUARKUS_OIDC-CLIENT_CLIENT-ID
cli-ser-deo
_ENV.QUARKUS_OIDC-CLIENT_CREDENTIALS_SECRET
92b47e66-2de3-4909-bed1-6c780b2fc5fb
_ENV.QUARKUS_OIDC_AUTH-SERVER-URL
https://login.des.caixa/auth/realms/intranet
_ENV.QUARKUS_OIDC_CLIENT_AUTH_SERVER_URL
https://login.des.caixa/auth/realms/intranet
_ENV.QUARKUS_OIDC_INTERNET_AUTH-SERVER-URL
https://logindes.caixa.gov.br/auth/realms/internet
_ENV.QUARKUS_OIDC_INTERNET_AUTH_SERVER_URL
https://login.des.caixa/auth/realms/intranet
_ENV.QUARKUS_REST-CLIENT_APIMANAGER_CONNECT-TIMEOUT
10000
_ENV.QUARKUS_REST-CLIENT_APIMANAGER_CONNECTION-POOL-SIZE
32
_ENV.QUARKUS_REST-CLIENT_APIMANAGER_READ-TIMEOUT
10000
_ENV.QUARKUS_REST-CLIENT_APIMANAGER_URL
https://api.des.caixa:8443
_ENV.QUARKUS_REST_CLIENT_APIMANAGER_CONNECTION_POOL_SIZE
32
_ENV.QUARKUS_REST_CLIENT_APIMANAGER_CONNECT_TIMEOUT
10000
_ENV.QUARKUS_REST_CLIENT_APIMANAGER_URL
https://api.des.caixa:8443
_ENV.QUARKUS_SMALLRYE-HEALTH_ROOT-PATH
health
_ENV.QUARKUS_SMALLRYE_HEALTH_ROOT_PATH
/health
_ENV.QUARKUS_SWAGGER-UI_ALWAYS-INCLUDE
false
_ENV.QUARKUS_SWAGGER-UI_ENABLE
true
_ENV.QUARKUS_SWAGGER_UI_ALWAYS_INCLUDE
false
_ENV.QUARKUS_SWAGGER_UI_ENABLE
true
_ENV.QUARKUS_VAULT_DEVSERVICES_ENABLED
false
_ENV.SIDEO_AMBIENTE
des
_ENV.SIDEO_API_KEY
********
_ENV.administrador
DEO_MASTER
_SECRET.QUARKUS_DATASOURCE_PASSWORD
#{SECRET_DB2}#
_SECRET.SIDEO_CLIENT_SECRET
#{SIDEO_CLIENT_SECRET}#
quarkus.datasource.jdbc.detect-statement-leaks
false
quarkus.hibernate-orm.statistics
true
quarkus.log.category."io.agroal".level
TRACE
quarkus.log.category."io.agroal.pool".level
TRACE
quarkus.log.category."io.quarkus.oidc".level
DEBUG
quarkus.log.category."io.quarkus.oidc.client".level
TRACE
quarkus.log.category."io.smallrye.config".level
DEBUG
quarkus.log.category."org.hibernate.stat".level
DEBUG
quarkus.log.category."org.jboss.resteasy.reactive.client.logging".level
DEBUG
quarkus.rest-client.logging.body-limit
4096
quarkus.rest-client.logging.scope
request-response
SIDEO-BACKEND-DES4 (81)
Grupo de variáveis de SIDEO-BACKEND-DES4
Scopes: EC DES4
B3_AUTH_CLIENT_SECRET
********
B3_AUTH_PASSWORD
********
PATH_DESTINO
/sideo
PATH_NFS
/ifs/CADSVISISD4/SERVIDORES/CETAD/SIDEO
SECRET_DB2
********
SERVER_NFS
nfsctcnprd.ctc.caixa
SIDEO_CLIENT_SECRET
********
SIZE_VOLUME
20Gi
_ENV.API_MANAGER
https://api.des.caixa:8443
_ENV.API_MANAGER_KEY
l7ab50a99eb17043d6837cee5cd9149127
_ENV.APPLICATIONINSIGHTS_CONNECTION_STRING
"InstrumentationKey=af499966-a437-4fed-9f90-b415f82a8004;IngestionEndpoint=https://brazilsouth-1.in.applicationinsights.azure.com/;LiveEndpoint=https://brazilsouth.livediagnostics.monitor.azure.com/;ApplicationId=a01e21cf-4bd6-4cc1-a2ae-ee472b949e35"
_ENV.APPLICATIONINSIGHTS_INSTRUMENTATION_LOGGING_LEVEL
DEBUG
_ENV.APPLICATIONINSIGHTS_PROXY
http://proxydes.caixa:80
_ENV.APPLICATIONINSIGHTS_ROLE_NAME
SIDEO-BACKEND-DES4
_ENV.APPLICATIONINSIGHTS_SAMPLING_PERCENTAGE
100
_ENV.APPLICATIONINSIGHTS_SELF_DIAGNOSTICS_LEVEL
INFO
_ENV.CORS_ORIGINS
https://sideo-frontend-des4-des.apps.nprd.caixa
_ENV.HTTPS_PROXY
http://proxydes.caixa:80
_ENV.HTTP_PROXY
http://proxydes.caixa:80
_ENV.JAVA_OPTIONS_APPEND
"-Xms2048m -Xmx2048m -Djavax.net.ssl.trustStore=/deployments/sideo27-caixa-truststore-acteste-nprd.jks -Djavax.net.ssl.trustStorePassword=changeit -Djavax.net.ssl.trustStoreType=jks"
_ENV.LOGS_LEVEL
DEBUG
_ENV.NO_PROXY
*.caixa
_ENV.QUARKUS.DATASOURCE.DB-KIND
db2
_ENV.QUARKUS.HIBERNATE-ORM.DIALECT
org.hibernate.dialect.DB2zDialect
_ENV.QUARKUS.REST-CLIENT.ENCERRAMENTOCONTAS.URL
https://sideo-encerramento-de-contas-des.apps.nprd.caixa
_ENV.QUARKUS.REST-CLIENT.SSO.URL
https://login.des.caixa/auth/realms/intranet/protocol/openid-connect/token
_ENV.QUARKUS_DATASOURCE_DB-KIND
db2
_ENV.QUARKUS_DATASOURCE_DEVSERVICES_ENABLED
false
_ENV.QUARKUS_DATASOURCE_JDBC_DRIVER
com.ibm.db2.jcc.DB2Driver
_ENV.QUARKUS_DATASOURCE_JDBC_URL
jdbc:db2://10.192.224.76:5021/CSD1
_ENV.QUARKUS_DATASOURCE_USERNAME
SDEODB02
_ENV.QUARKUS_HIBERNATE-ORM_DATABASE_DEFAULT-SCHEMA
DEC
_ENV.QUARKUS_HIBERNATE-ORM_VALIDATE-IN-DEV-MODE
true
_ENV.QUARKUS_HTTP_ACCESS-LOG_ENABLED
true
_ENV.QUARKUS_HTTP_AUTH_PERMISSION_PERMIT-OPENAPI_PATHS
/q/openapi/*
_ENV.QUARKUS_HTTP_AUTH_PERMISSION_PERMIT-OPENAPI_POLICY
permit
_ENV.QUARKUS_HTTP_AUTH_PERMISSION_PERMIT-SWAGGER_PATHS
/q/swagger-ui/*
_ENV.QUARKUS_HTTP_AUTH_PERMISSION_PERMIT-SWAGGER_POLICY
permit
_ENV.QUARKUS_HTTP_CORS
true
_ENV.QUARKUS_HTTP_CORS_ACCESS-CONTROL-ALLOW-CREDENTIALS
true
_ENV.QUARKUS_HTTP_CORS_HEADERS
Authorization,Content-Type,tipo
_ENV.QUARKUS_HTTP_CORS_METHODS
GET,POST,PUT,DELETE,OPTIONS
_ENV.QUARKUS_HTTP_CORS_ORIGINS
https://sideo-frontend-des4-des.apps.nprd.caixa
_ENV.QUARKUS_HTTP_PORT
8881
_ENV.QUARKUS_OIDC-CLIENT_AUTH-SERVER-URL
https://login.des.caixa/auth/realms/intranet
_ENV.QUARKUS_OIDC-CLIENT_CLIENT-ID
cli-ser-deo
_ENV.QUARKUS_OIDC-CLIENT_CREDENTIALS_SECRET
92b47e66-2de3-4909-bed1-6c780b2fc5fb
_ENV.QUARKUS_OIDC_AUTH-SERVER-URL
https://login.des.caixa/auth/realms/intranet
_ENV.QUARKUS_OIDC_CLIENT_AUTH_SERVER_URL
https://login.des.caixa/auth/realms/intranet
_ENV.QUARKUS_OIDC_INTERNET_AUTH-SERVER-URL
https://logindes.caixa.gov.br/auth/realms/internet
_ENV.QUARKUS_OIDC_INTERNET_AUTH_SERVER_URL
https://login.des.caixa/auth/realms/intranet
_ENV.QUARKUS_REST-CLIENT_APIMANAGER_CONNECT-TIMEOUT
10000
_ENV.QUARKUS_REST-CLIENT_APIMANAGER_CONNECTION-POOL-SIZE
32
_ENV.QUARKUS_REST-CLIENT_APIMANAGER_READ-TIMEOUT
10000
_ENV.QUARKUS_REST-CLIENT_APIMANAGER_URL
https://api.des.caixa:8443
_ENV.QUARKUS_REST_CLIENT_APIMANAGER_CONNECTION_POOL_SIZE
32
_ENV.QUARKUS_REST_CLIENT_APIMANAGER_CONNECT_TIMEOUT
10000
_ENV.QUARKUS_REST_CLIENT_APIMANAGER_URL
https://api.des.caixa:8443
_ENV.QUARKUS_SMALLRYE-HEALTH_ROOT-PATH
health
_ENV.QUARKUS_SMALLRYE_HEALTH_ROOT_PATH
/health
_ENV.QUARKUS_SWAGGER-UI_ALWAYS-INCLUDE
false
_ENV.QUARKUS_SWAGGER-UI_ENABLE
true
_ENV.QUARKUS_SWAGGER_UI_ALWAYS_INCLUDE
false
_ENV.QUARKUS_SWAGGER_UI_ENABLE
true
_ENV.QUARKUS_VAULT_DEVSERVICES_ENABLED
false
_ENV.SIDEO_AMBIENTE
des
_ENV.SIDEO_API_KEY
********
_ENV.administrador
DEO_MASTER
_SECRET.QUARKUS_DATASOURCE_PASSWORD
#{SECRET_DB2}#
_SECRET.SIDEO_CLIENT_SECRET
#{SIDEO_CLIENT_SECRET}#
quarkus.datasource.jdbc.detect-statement-leaks
false
quarkus.hibernate-orm.statistics
true
quarkus.log.category."io.agroal".level
TRACE
quarkus.log.category."io.agroal.pool".level
TRACE
quarkus.log.category."io.quarkus.oidc".level
DEBUG
quarkus.log.category."io.quarkus.oidc.client".level
TRACE
quarkus.log.category."io.smallrye.config".level
DEBUG
quarkus.log.category."org.hibernate.stat".level
DEBUG
quarkus.log.category."org.jboss.resteasy.reactive.client.logging".level
DEBUG
quarkus.rest-client.logging.body-limit
4096
quarkus.rest-client.logging.scope
request-response
SIDEO-BACKEND-DES5 (81)
Grupo de variáveis de SIDEO-BACKEND-DES5
Scopes: EC DES5
SIDEO-BACKEND-HMP (57)
Grupo de variáveis de SIDEO-BACKEND-HMP
Scopes: EC HMP
OKD-4-APL (12)
Scopes: EC PRD
SIDEO-BACKEND-PRD (64)
Grupo de variáveis de SIDEO-BACKEND-PRD
Scopes: EC PRD
|Manage variable groups
12 pipelines found

Select a release pipeline to view its releases

10 pipelines found

Select a release pipeline to view its releases

2 pipelines found

New size value 876

New size value 877

New size value 878

New size value 879

New size value 880

New size value 856

New size value 874

New size value 871

New size value 880

New size value 876

Showing filters 1 through 2

