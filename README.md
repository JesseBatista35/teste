Para descobrir em qual objeto está:

bash
for o in $(oc get deploy,dc,cm,secret -n sigpf-des -o name); do
  oc get $o -n sigpf-des -o yaml | grep -qi "eh-credito\|servicebus" && echo "$o"
done

Para ver a linha com contexto:

bash
oc get deploy,dc,cm -n sigpf-des -o yaml | grep -i -B3 -A3 "eh-credito\|servicebus"

Se aparecer só um secret, o match veio de um valor em texto, como uma annotation ou o last-applied-configuration, já que o conteúdo do data vem em base64 e o grep não acharia. Daí você descobre qual deployment monta esse secret.

Com o objeto em mãos, você já sabe qual é o módulo e pode testar a porta 5671 de dentro do pod. Se preferir manter a pendência mesmo assim, ela continua válida. Só troque o pedido do módulo pelo de detalhes do erro, como data/hora e mudanças recentes.




-sh-4.2$
-sh-4.2$
-sh-4.2$ for o in $(oc get deploy,dc,cm,secret -n sigpf-des -o name); do
>   oc get $o -n sigpf-des -o yaml | grep -qi "eh-credito\|servicebus" && echo "$o"
> done
deploymentconfig.apps.openshift.io/sigpf-servicos-des
-sh-4.2$ oc get deploy,dc,cm -n sigpf-des -o yaml | grep -i -B3 -A3 "eh-credito\|servicebus"
          - name: QUARKUS_LOG_LEVEL
            value: INFO
          - name: RECEIVER_CVP
            value: Endpoint=sb://eh-compartilhado-des.servicebus.windows.net/;SharedAccessKeyName=Listen;SharedAccessKey=
          - name: RECEIVER_CVP_CONSUMER
            value: sigpf-consumer
          - name: RECEIVER_CVP_EVENT
--
          - name: RECEIVER_CVP_KEY
            value: ${sigpf_eventhub_cvp}
          - name: RECEIVER_NCR
            value: Endpoint=sb://eh-credito-des-001.servicebus.windows.net/;SharedAccessKeyName=Listen;SharedAccessKey=
          - name: RECEIVER_NCR_CONSUMER
            value: sigpf_consumer
          - name: RECEIVER_NCR_EVENT
--
          - name: RECEIVER_NCR_KEY
            value: ${sigpf_eventhub_ncr}
          - name: RECEIVER_SIGPF
            value: Endpoint=sb://eh-compartilhado-des.servicebus.windows.net/;SharedAccessKeyName=Listen;SharedAccessKey=
          - name: RECEIVER_SIGPF_CONSUMER
            value: $$Default
          - name: RECEIVER_SIGPF_EVENT
-sh-4.2$





2026-11-27T13:20:58.7382618Z ##[section]Starting: Logs da Aplicação
2026-11-27T13:20:58.7386304Z ==============================================================================
2026-11-27T13:20:58.7386387Z Task         : Bash
2026-11-27T13:20:58.7386433Z Description  : Run a Bash script on macOS, Linux, or Windows
2026-11-27T13:20:58.7386505Z Version      : 3.227.0
2026-11-27T13:20:58.7386731Z Author       : Microsoft Corporation
2026-11-27T13:20:58.7386794Z Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/utility/bash
2026-11-27T13:20:58.7386871Z ==============================================================================
2026-11-27T13:20:58.8733276Z Generating script.
2026-11-27T13:20:58.8745800Z ========================== Starting Command Output ===========================
2026-11-27T13:20:58.8753328Z [command]/usr/bin/bash /opt/ads-agent/_work/_temp/ec7f1638-a0fa-4441-9313-2e3989b4fd06.sh
2026-11-27T13:20:58.8820333Z + shopt -s expand_aliases
2026-11-27T13:20:58.8820499Z + [[ -n okd4_nprd ]]
2026-11-27T13:20:58.8820682Z + [[ okd4_nprd =~ ocp ]]
2026-11-27T13:20:58.8820822Z + [[ -n okd4_nprd ]]
2026-11-27T13:20:58.8820938Z + [[ okd4_nprd =~ (okd4|openshift|apl4) ]]
2026-11-27T13:20:58.8821094Z + app=sigpf-servicos-des
2026-11-27T13:20:58.8821204Z + oc version
2026-11-27T13:20:58.9466037Z Client Version: v4.2.0-alpha.0-1394-g45460a5
2026-11-27T13:20:58.9466319Z Server Version: 4.12.0-0.okd-2023-04-16-041331
2026-11-27T13:20:58.9466547Z Kubernetes Version: v1.25.0-2824+27e744f55d2e99-dirty
2026-11-27T13:20:58.9498127Z ++ oc get pod -l name=sigpf-servicos-des -n sigpf-des -o 'jsonpath={range .items[*]}{.metadata.name}{"\n"}' --sort-by=.metadata.creationTimestamp
2026-11-27T13:20:58.9498520Z ++ tac
2026-11-27T13:20:58.9500194Z ++ grep -v '^$'
2026-11-27T13:20:58.9500317Z ++ head -n1
2026-11-27T13:20:59.0360842Z + last_pod=sigpf-servicos-des-1023-bnxd2
2026-11-27T13:20:59.0361220Z + echo 'Logs do POD: sigpf-servicos-des-1023-bnxd2'
2026-11-27T13:20:59.0361442Z + oc logs sigpf-servicos-des-1023-bnxd2 -c sigpf-servicos-des -n sigpf-des
2026-11-27T13:20:59.0361660Z Logs do POD: sigpf-servicos-des-1023-bnxd2
2026-11-27T13:20:59.1163972Z exec java -Dquarkus.http.host=0.0.0.0 -Dquarkus.http.port=8080 -Djava.util.logging.manager=org.jboss.logmanager.LogManager -Xms1024m -Xmx2048m -javaagent:lib/main/com.microsoft.azure.applicationinsights-agent-3.6.2.jar -Djavax.net.ssl.trustStore=/deployments/caixa-truststore-acteste-nprd-sigpf-20260206.jks -Dhttps.proxyHost=proxydes.caixa -Dhttps.proxyPort=80 -Dhttp.proxyHost=proxydes.caixa -Dhttp.proxyPort=80 -Dhttp.nonProxyHosts=*.caixa|*.caixa.gov.br -XX:+ExitOnOutOfMemoryError -cp . -jar /deployments/quarkus-run.jar
2026-11-27T13:20:59.1165214Z OpenJDK 64-Bit Server VM warning: Sharing is only supported for boot loader classes because bootstrap classpath has been appended
2026-11-27T13:20:59.1165800Z 2026-11-27 10:20:17.665-03:00 INFO  c.m.applicationinsights.agent - Application Insights Java Agent 3.6.2 started successfully (PID 8, JVM running for 12.288 s)
2026-11-27T13:20:59.1166364Z 2026-11-27 10:20:17.668-03:00 INFO  c.m.applicationinsights.agent - Java version: 21.0.1, vendor: Oracle Corporation, home: /usr/java/jdk-21.0.1
2026-11-27T13:20:59.1166672Z __  ____  __  _____   ___  __ ____  ______ 
2026-11-27T13:20:59.1166914Z  --/ __ \/ / / / _ | / _ \/ //_/ / / / __/ 
2026-11-27T13:20:59.1167116Z  -/ /_/ / /_/ / __ |/ , _/ ,< / /_/ /\ \   
2026-11-27T13:20:59.1167338Z --\___\_\____/_/ |_/_/|_/_/|_|\____/___/   
2026-11-27T13:20:59.1167730Z 2026-11-27 10:20:26,272 WARN  [org.hibernate.orm.deprecation] (main) HHH90000026: DB2400Dialect has been deprecated; use org.hibernate.dialect.DB2Dialect instead
2026-11-27T13:20:59.1168358Z 2026-11-27 10:20:36,985 WARN  [io.quarkus.oidc.common.runtime.OidcCommonUtils] (vert.x-eventloop-thread-1) Discovery request https://login2des.caixa.gov.br/auth/realms/internet/.well-known/openid-configuration has failed, status code: 404
2026-11-27T13:20:59.1169042Z 2026-11-27 10:20:37,053 WARN  [io.quarkus.oidc.common.runtime.OidcCommonUtils] (vert.x-eventloop-thread-1) OIDC Server is not available:: io.quarkus.oidc.common.runtime.OidcEndpointAccessException
2026-11-27T13:20:59.1169920Z 	at io.quarkus.oidc.common.runtime.OidcCommonUtils.lambda$discoverMetadata$2(OidcCommonUtils.java:463)
2026-11-27T13:20:59.1170469Z 	at io.smallrye.context.impl.wrappers.SlowContextualFunction.apply(SlowContextualFunction.java:21)
2026-11-27T13:20:59.1170970Z 	at io.smallrye.mutiny.operators.uni.UniOnItemTransform$UniOnItemTransformProcessor.onItem(UniOnItemTransform.java:36)
2026-11-27T13:20:59.1171331Z 	at io.smallrye.mutiny.vertx.AsyncResultUni.lambda$subscribe$1(AsyncResultUni.java:35)
2026-11-27T13:20:59.1171638Z 	at io.smallrye.mutiny.vertx.DelegatingHandler.handle(DelegatingHandler.java:25)
2026-11-27T13:20:59.1171958Z 	at io.vertx.ext.web.client.impl.HttpContext.handleDispatchResponse(HttpContext.java:397)
2026-11-27T13:20:59.1172271Z 	at io.vertx.ext.web.client.impl.HttpContext.execute(HttpContext.java:384)
2026-11-27T13:20:59.1172563Z 	at io.vertx.ext.web.client.impl.HttpContext.next(HttpContext.java:362)
2026-11-27T13:20:59.1172853Z 	at io.vertx.ext.web.client.impl.HttpContext.fire(HttpContext.java:329)
2026-11-27T13:20:59.1173133Z 	at io.vertx.ext.web.client.impl.HttpContext.dispatchResponse(HttpContext.java:291)
2026-11-27T13:20:59.1173433Z 	at io.vertx.ext.web.client.impl.HttpContext.lambda$null$7(HttpContext.java:507)
2026-11-27T13:20:59.1173712Z 	at io.vertx.core.impl.ContextInternal.dispatch(ContextInternal.java:279)
2026-11-27T13:20:59.1173997Z 	at io.vertx.core.impl.ContextInternal.dispatch(ContextInternal.java:261)
2026-11-27T13:20:59.1174278Z 	at io.vertx.core.impl.ContextInternal.lambda$runOnContext$0(ContextInternal.java:59)
2026-11-27T13:20:59.1174490Z 	at io.netty.util.concurrent.AbstractEventExecutor.runTask(AbstractEventExecutor.java:173)
2026-11-27T13:20:59.1174701Z 	at io.netty.util.concurrent.AbstractEventExecutor.safeExecute(AbstractEventExecutor.java:166)
2026-11-27T13:20:59.1174916Z 	at io.netty.util.concurrent.SingleThreadEventExecutor.runAllTasks(SingleThreadEventExecutor.java:470)
2026-11-27T13:20:59.1175118Z 	at io.netty.channel.nio.NioEventLoop.run(NioEventLoop.java:566)
2026-11-27T13:20:59.1175313Z 	at io.netty.util.concurrent.SingleThreadEventExecutor$4.run(SingleThreadEventExecutor.java:997)
2026-11-27T13:20:59.1175515Z 	at io.netty.util.internal.ThreadExecutorMap$2.run(ThreadExecutorMap.java:74)
2026-11-27T13:20:59.1175724Z 	at io.netty.util.concurrent.FastThreadLocalRunnable.run(FastThreadLocalRunnable.java:30)
2026-11-27T13:20:59.1175909Z 	at java.base/java.lang.Thread.run(Thread.java:1583)
2026-11-27T13:20:59.1175982Z 
2026-11-27T13:20:59.1176563Z 2026-11-27 10:20:37,153 WARN  [io.quarkus.oidc.runtime.OidcRecorder] (vert.x-eventloop-thread-1) OIDC server is not available at the 'https://login2des.caixa.gov.br/auth/realms/internet' URL. Please make sure it is correct. Note it has to end with a realm value if you work with Keycloak, for example: 'https://localhost:8180/auth/realms/quarkus'
2026-11-27T13:20:59.1177185Z 2026-11-27 10:20:37,169 WARN  [io.quarkus.oidc.runtime.OidcRecorder] (vert.x-eventloop-thread-1) Tenant 'login2': 'OIDC Server is not available'. OIDC server is not available yet, an attempt to connect will be made during the first request. Access to resources protected by this tenant may fail if OIDC server will not become available
2026-11-27T13:20:59.1177672Z 2026-11-27 10:20:38,552 WARN  [io.quarkus.agroal.runtime.AgroalConnectionConfigurer] (JPA Startup Thread: oracledb) Agroal does not support detecting if a connection is still usable after an exception for database kind: oracle
2026-11-27T13:20:59.1178112Z 2026-11-27 10:20:38,654 WARN  [io.quarkus.agroal.runtime.AgroalConnectionConfigurer] (JPA Startup Thread: oracledb) Agroal does not support detecting if a connection is still usable after an exception for database kind: db2
2026-11-27T13:20:59.1178625Z 2026-11-27 10:20:41.261-03:00 WARN  c.a.m.o.e.i.p.TelemetryPipeline - Sending telemetry to the ingestion service: Received response code 206 (109: Field 'message' on type 'ExceptionDetails' is required but missing or empty. Expected: string) (future warnings will be aggregated and logged once every 5 minutes)
2026-11-27T13:20:59.1179221Z 2026-11-27 10:20:46,369 INFO  [io.quarkus] (main) sigpf-servicos 0.0.0.9 on JVM (powered by Quarkus 3.8.6.1) started in 28.610s. Listening on: http://0.0.0.0:8080
2026-11-27T13:20:59.1179494Z 2026-11-27 10:20:46,370 INFO  [io.quarkus] (main) Profile prod activated. 
2026-11-27T13:20:59.1180320Z 2026-11-27 10:20:46,370 INFO  [io.quarkus] (main) Installed features: [agroal, cdi, hibernate-orm, hibernate-orm-panache, hibernate-validator, narayana-jta, oidc, resteasy, resteasy-client, resteasy-client-jackson, resteasy-jackson, resteasy-multipart, security, smallrye-context-propagation, smallrye-health, smallrye-jwt, smallrye-openapi, swagger-ui, vertx]
2026-11-27T13:20:59.1255558Z ##[section]Finishing: Logs da Aplicação
