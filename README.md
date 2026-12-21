A release https://devops.caixa/projetos/Caixa/_releaseProgress?_a=release-environment-logs&releaseId=575716&environmentId=2677677
está mostrando erro:

2026-12-21T12:21:10.
2890144Z ##[section]Starting: Criando nova APP
2026-12-21T12:21:10.2894541Z ==============================================================================
2026-12-21T12:21:10.2894624Z Task         : Bash
2026-12-21T12:21:10.2894682Z Description  : Run a Bash script on macOS, Linux, or Windows
2026-12-21T12:21:10.2894758Z Version      : 3.227.0
2026-12-21T12:21:10.2894801Z Author       : Microsoft Corporation
2026-12-21T12:21:10.2894850Z Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/utility/bash
2026-12-21T12:21:10.2894931Z ==============================================================================
2026-12-21T12:21:10.4395453Z Generating script.
2026-12-21T12:21:10.4410134Z ========================== Starting Command Output ===========================
2026-12-21T12:21:10.4419590Z [command]/bin/bash /opt/ads-agent/_work/_temp/380dc895-6ad0-4027-aad8-4a69fe834db6.sh
2026-12-21T12:21:10.4644475Z OKD4 NPRD - des, tqs ou hmp
2026-12-21T12:21:10.6331435Z oc v3.11.0+0cbc58b
2026-12-21T12:21:10.6331690Z kubernetes v1.11.0+d4cacc0
2026-12-21T12:21:10.6332010Z features: Basic-Auth GSSAPI Kerberos SPNEGO
2026-12-21T12:21:10.6459286Z 
2026-12-21T12:21:10.6459903Z Server https://api.nprd.caixa:6443
2026-12-21T12:21:10.6460242Z kubernetes v1.25.0-2824+27e744f55d2e99-dirty
2026-12-21T12:21:10.6525697Z /opt/ads-agent/_work/_temp/380dc895-6ad0-4027-aad8-4a69fe834db6.sh: line 74: KIND_DEPLOY: comando não encontrado
2026-12-21T12:21:11.7309347Z error: the server doesn't have a resource type ""
2026-12-21T12:21:11.7404500Z ##[error]Bash exited with code '1'.
2026-12-21T12:21:11.7468386Z ##[section]Finishing: Criando nova APP

semelhante ao erro na release de outro projeto:
https://devops.caixa/projetos/Caixa/_releaseProgress?_a=release-pipeline-progress&releaseId=575703

Como é mais de um projeto, possívelmente devem haver outros.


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
SIGSJ-alvara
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
SIGSJ

SIGSJ-alvara
Predefined variables
Filter by keywords
Scope


_ENV.JAVA_OPTIONS_APPEND
"-Djavax.net.ssl.trustStore=/deployments/caixa-truststore-acteste-nprd-sigsj-20260707.jks -Dotel.exporter.otlp.endpoint=https://otel-collector-nprd.cemot.cloud.caixa"
_ENV.JAVA_OPTIONS_APPEND
"-Djavax.net.ssl.trustStore=/deployments/caixa-truststore-acteste-nprd-sigsj-20260707.jks -javaagent:/deployments/lib/main/com.microsoft.azure.applicationinsights-agent-3.7.1.jar -Dotel.exporter.otlp.endpoint=https://otel-collector-nprd.cemot.cloud.caixa"
AMBIENTE
des
AMBIENTE
tqs
AMBIENTE
hmp
AMBIENTE
prd
AMBIENTE_BUILD
build-images-ads
CGC_UNIDADE_DES
7266

CGC_UNIDADE_OPS
7259
fortify_disable
false
KIND_DEPLOY
deploymentconfig
PASSWORD_TRUSTSTORE
changeit
SISTEMAAMBIENTE
des
SISTEMAAMBIENTE
tqs
SISTEMAAMBIENTE
hmp
SISTEMAAMBIENTE
prd
SISTEMANOME
sigsj-alvara
SITE
okd4_nprd
SITE
okd4_prd
TemplateRelease_OKD
openshift/quarkus-caixa-release
UNIDADE
BR
Showing filters 1 through 2

Row 2

Row 2

Showing filters 1 through 2



adicionei a varaivel

novo deploy rodando




2026-12-21T16:00:43.8399945Z ##[section]Starting: Logs da Aplicação
2026-12-21T16:00:43.8404246Z ==============================================================================
2026-12-21T16:00:43.8404337Z Task         : Bash
2026-12-21T16:00:43.8404385Z Description  : Run a Bash script on macOS, Linux, or Windows
2026-12-21T16:00:43.8404455Z Version      : 3.227.0
2026-12-21T16:00:43.8404503Z Author       : Microsoft Corporation
2026-12-21T16:00:43.8404558Z Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/utility/bash
2026-12-21T16:00:43.8404633Z ==============================================================================
2026-12-21T16:00:43.9746119Z Generating script.
2026-12-21T16:00:43.9762752Z ========================== Starting Command Output ===========================
2026-12-21T16:00:43.9768038Z [command]/bin/bash /opt/ads-agent/_work/_temp/db3b870b-1c00-4d37-a3b1-f658df482203.sh
2026-12-21T16:00:43.9849461Z + shopt -s expand_aliases
2026-12-21T16:00:43.9851427Z + [[ -n okd4_nprd ]]
2026-12-21T16:00:43.9851610Z + [[ okd4_nprd =~ ocp ]]
2026-12-21T16:00:43.9851744Z + [[ -n okd4_nprd ]]
2026-12-21T16:00:43.9851855Z + [[ okd4_nprd =~ (okd4|openshift|apl4) ]]
2026-12-21T16:00:43.9853909Z + app=sigsj-alvara-des
2026-12-21T16:00:43.9854065Z + oc version
2026-12-21T16:00:44.0875746Z Client Version: 4.20.0-202605260442.p2.g02b0b2d.assembly.stream.el9-02b0b2d
2026-12-21T16:00:44.0876647Z Kustomize Version: v5.6.0
2026-12-21T16:00:44.0876960Z Server Version: 4.12.0-0.okd-2023-04-16-041331
2026-12-21T16:00:44.0877165Z Kubernetes Version: v1.25.0-2824+27e744f55d2e99-dirty
2026-12-21T16:00:44.0932343Z ++ oc get pod -l name=sigsj-alvara-des -n sigsj-des -o 'jsonpath={range .items[*]}{.metadata.name}{"\n"}' --sort-by=.metadata.creationTimestamp
2026-12-21T16:00:44.0935676Z ++ tac
2026-12-21T16:00:44.0936003Z ++ grep -v '^$'
2026-12-21T16:00:44.0936143Z ++ head -n1
2026-12-21T16:00:44.2382508Z + last_pod=sigsj-alvara-des-797-8rps7
2026-12-21T16:00:44.2382825Z + echo 'Logs do POD: sigsj-alvara-des-797-8rps7'
2026-12-21T16:00:44.2383051Z + oc logs sigsj-alvara-des-797-8rps7 -c sigsj-alvara-des -n sigsj-des
2026-12-21T16:00:44.2383231Z Logs do POD: sigsj-alvara-des-797-8rps7
2026-12-21T16:00:44.3591542Z exec java -Dquarkus.http.host=0.0.0.0 -Dquarkus.http.port=8080 -Djava.util.logging.manager=org.jboss.logmanager.LogManager -Djavax.net.ssl.trustStore=/deployments/caixa-truststore-acteste-nprd-sigsj-20260707.jks -Dotel.exporter.otlp.endpoint=https://otel-collector-nprd.cemot.cloud.caixa -Dhttps.proxyHost=proxydes.caixa -Dhttps.proxyPort=80 -Dhttp.nonProxyHosts=*.caixa|*.caixa.gov.br|apim-parceiros-sandbox.azure-api.net -XX:+ExitOnOutOfMemoryError -cp . -jar /deployments/quarkus-run.jar
2026-12-21T16:00:44.3593708Z LogManager error of type GENERIC_FAILURE: Unable to find named filter 'controle-logging'
2026-12-21T16:00:44.3593960Z __  ____  __  _____   ___  __ ____  ______ 
2026-12-21T16:00:44.3594129Z  --/ __ \/ / / / _ | / _ \/ //_/ / / / __/ 
2026-12-21T16:00:44.3594265Z  -/ /_/ / /_/ / __ |/ , _/ ,< / /_/ /\ \   
2026-12-21T16:00:44.3594429Z --\___\_\____/_/ |_/_/|_/_/|_|\____/___/   
2026-12-21T16:00:44.3594630Z 13:00:04 WARN  [id=] HHH90000033: Encountered use of deprecated annotation [interface jakarta.persistence.Temporal] at br.gov.caixa.sigsj.alvara.model.tables.ChavePrimariaComum.dtLevantamento.
2026-12-21T16:00:44.3594902Z 13:00:04 WARN  [id=] HHH90000033: Encountered use of deprecated annotation [interface jakarta.persistence.Temporal] at br.gov.caixa.sigsj.alvara.model.tables.ChavePrimariaComum.dtLevantamento.
2026-12-21T16:00:44.3595154Z 13:00:04 WARN  [id=] HHH90000033: Encountered use of deprecated annotation [interface jakarta.persistence.Temporal] at br.gov.caixa.sigsj.alvara.model.tables.ChavePrimariaComum.dtLevantamento.
2026-12-21T16:00:44.3595545Z 13:00:04 WARN  [id=] HHH90000033: Encountered use of deprecated annotation [interface jakarta.persistence.Temporal] at br.gov.caixa.sigsj.alvara.model.tables.V01LevantamentoDepositoJudicial.dtInclusaoDossie.
2026-12-21T16:00:44.3595827Z 13:00:04 WARN  [id=] HHH90000033: Encountered use of deprecated annotation [interface jakarta.persistence.Temporal] at br.gov.caixa.sigsj.alvara.model.tables.V01LevantamentoDepositoJudicial.dtInclusaoLevantamento.
2026-12-21T16:00:44.3599287Z 13:00:04 WARN  [id=] HHH90000033: Encountered use of deprecated annotation [interface jakarta.persistence.Temporal] at br.gov.caixa.sigsj.alvara.model.tables.V01LevantamentoDepositoJudicial.dtUltimaPosicaoSaldo.
2026-12-21T16:00:44.3599871Z 13:00:04 WARN  [id=] HHH90000033: Encountered use of deprecated annotation [interface jakarta.persistence.Temporal] at br.gov.caixa.sigsj.alvara.model.tables.V01LevantamentoDepositoJudicial.tsRecepcaoLevantamento.
2026-12-21T16:00:44.3600394Z 13:00:04 WARN  [id=] HHH90000033: Encountered use of deprecated annotation [interface jakarta.persistence.Temporal] at br.gov.caixa.sigsj.alvara.model.tables.ChavePrimariaComum.dtLevantamento.
2026-12-21T16:00:44.3600847Z 13:00:05 WARN  [id=] HV000271: Using `@Valid` on a container (java.util.List) is deprecated. You should apply the annotation on the type argument(s). Affected element: listaCalculos
2026-12-21T16:00:44.3601428Z 13:00:06 WARN  [id=] TLS certificate validation disabled via trust-all configuration - name: <default>
2026-12-21T16:00:44.3601728Z 13:00:06 WARN  [id=] This configuration is INSECURE and must not be used in production
2026-12-21T16:00:44.3602021Z 13:00:07 FINE  [id=] Using HttpSender: io.opentelemetry.exporter.sender.okhttp.internal.OkHttpHttpSender
2026-12-21T16:00:44.3602396Z 13:00:07 FINE  [id=] Using HttpSender: io.opentelemetry.exporter.sender.okhttp.internal.OkHttpHttpSender
2026-12-21T16:00:44.3610758Z 13:00:07 FINE  [id=] Global OpenTelemetry set to ExtendedOpenTelemetrySdk{openTelemetrySdk=OpenTelemetrySdk{tracerProvider=SdkTracerProvider{clock=SystemClock{}, idGenerator=br.gov.caixa.sigsj.core.logging.infra.GerenteChaveLogging$1@6eeeb9da, resource=Resource{schemaUrl=null, attributes={host.name="sigsj-alvara-des-797-8rps7", k8s.namespace.name="sigsj-des", service.name="sigsj-alvara-des", service.version="3.0.9.101", telemetry.sdk.language="java", telemetry.sdk.name="opentelemetry", telemetry.sdk.version="1.62.0", webengine.name="Quarkus", webengine.version="3.40.2"}}, spanLimitsSupplier=SpanLimitsValue{maxNumberOfAttributes=128, maxNumberOfEvents=128, maxNumberOfLinks=128, maxNumberOfAttributesPerEvent=128, maxNumberOfAttributesPerLink=128, maxAttributeValueLength=2147483647}, sampler=io.quarkus.opentelemetry.runtime.tracing.DropTargetsSampler@17635531, spanProcessor=BatchSpanProcessor{spanExporter=OtlpHttpSpanExporter{endpoint=https://otel-collector-nprd.cemot.cloud.caixa/sistemas-judiciais/v1/traces, timeoutNanos=10000000000, proxyOptions=null, compressorEncoding=null, connectTimeoutNanos=10000000000, exportAsJson=false, headers=Headers{User-Agent=OBFUSCATED}, retryPolicy=RetryPolicy{maxAttempts=5, initialBackoff=PT1S, maxBackoff=PT5S, backoffMultiplier=1.5, retryExceptionPredicate=null}, componentLoader=ServiceLoaderComponentLoader{classLoader=io.quarkus.bootstrap.runner.RunnerClassLoader@1}, exporterType=OTLP_HTTP_SPAN_EXPORTER, internalTelemetrySchemaVersion=LATEST, memoryMode=REUSABLE_DATA}, exportUnsampledSpans=false, scheduleDelayNanos=5000000000, maxExportBatchSize=512, exporterTimeoutNanos=30000000000}, tracerConfigurator=ScopeConfiguratorImpl{conditions=[]}}, meterProvider=SdkMeterProvider{clock=SystemClock{}, resource=Resource{schemaUrl=null, attributes={host.name="sigsj-alvara-des-797-8rps7", k8s.namespace.name="sigsj-des", service.name="sigsj-alvara-des", service.version="3.0.9.101", telemetry.sdk.language="java", telemetry.sdk.name="opentelemetry", telemetry.sdk.version="1.62.0", webengine.name="Quarkus", webengine.version="3.40.2"}}, metricReaders=[PeriodicMetricReader{exporter=OtlpHttpMetricExporter{endpoint=https://otel-collector-nprd.cemot.cloud.caixa/sistemas-judiciais/v1/metrics, timeoutNanos=10000000000, proxyOptions=null, compressorEncoding=null, connectTimeoutNanos=10000000000, exportAsJson=false, headers=Headers{User-Agent=OBFUSCATED}, retryPolicy=RetryPolicy{maxAttempts=5, initialBackoff=PT1S, maxBackoff=PT5S, backoffMultiplier=1.5, retryExceptionPredicate=null}, componentLoader=ServiceLoaderComponentLoader{classLoader=io.quarkus.bootstrap.runner.RunnerClassLoader@1}, exporterType=OTLP_HTTP_METRIC_EXPORTER, internalTelemetrySchemaVersion=LATEST, aggregationTemporalitySelector=AggregationTemporalitySelector{COUNTER=CUMULATIVE, UP_DOWN_COUNTER=CUMULATIVE, HISTOGRAM=CUMULATIVE, OBSERVABLE_COUNTER=CUMULATIVE, OBSERVABLE_UP_DOWN_COUNTER=CUMULATIVE, OBSERVABLE_GAUGE=CUMULATIVE, GAUGE=CUMULATIVE}, defaultAggregationSelector=DefaultAggregationSelector{COUNTER=default, UP_DOWN_COUNTER=default, HISTOGRAM=default, OBSERVABLE_COUNTER=default, OBSERVABLE_UP_DOWN_COUNTER=default, OBSERVABLE_GAUGE=default, GAUGE=default}, memoryMode=REUSABLE_DATA}, intervalNanos=5000000000, maxExportBatchSize=0}], metricProducers=[], views=[], meterConfigurator=ScopeConfiguratorImpl{conditions=[]}}, loggerProvider=SdkLoggerProvider{clock=SystemClock{}, resource=Resource{schemaUrl=null, attributes={host.name="sigsj-alvara-des-797-8rps7", k8s.namespace.name="sigsj-des", service.name="sigsj-alvara-des", service.version="3.0.9.101", telemetry.sdk.language="java", telemetry.sdk.name="opentelemetry", telemetry.sdk.version="1.62.0", webengine.name="Quarkus", webengine.version="3.40.2"}}, logLimits=LogLimits{maxNumberOfAttributes=128, maxAttributeValueLength=2147483647}, logRecordProcessor=BatchLogRecordProcessor{logRecordExporter=io.quarkus.opentelemetry.runtime.exporter.otlp.logs.NoopLogRecordExporter@7ddcd3d, scheduleDelayNanos=1000000000, maxExportBatchSize=512, exporterTimeoutNanos=30000000000}, loggerConfigurator=ScopeConfiguratorImpl{conditions=[]}}, propagators=DefaultContextPropagators{textMapPropagator=MultiTextMapPropagator{textMapPropagators=[W3CTraceContextPropagator, W3CBaggagePropagator]}}}, configProvider=SdkConfigProvider{instrumentationConfig=io.opentelemetry.api.incubator.config.EmptyDeclarativeConfigProperties@447a557b}} by autoconfiguration
2026-12-21T16:00:44.3616638Z 13:00:07 WARN  [id=] Log level ALL for category 'io.opentelemetry.sdk' set below minimum logging level DEBUG, promoting it to DEBUG. Set the build time configuration property 'quarkus.log.category."io.opentelemetry.sdk".min-level' to 'ALL' to avoid this warning
2026-12-21T16:00:44.3617216Z 13:00:07 WARN  [id=] VertxTracer delegate not set. Will not submit this trace. SpanKind: RPC; Request: io.vertx.core.http.impl.HttpRequestHead@4dd55d79; Operation:GET.
2026-12-21T16:00:44.3617659Z 13:00:07 WARN  [id=] VertxTracer delegate not set. Will not submit this trace. Response: io.vertx.core.http.impl.HttpResponseHead@7ed315a; Failure: null.
2026-12-21T16:00:44.3618141Z 13:00:08 WARN  [id=] VertxTracer delegate not set. Will not submit this trace. SpanKind: RPC; Request: io.vertx.core.http.impl.HttpRequestHead@1716f727; Operation:GET.
2026-12-21T16:00:44.3618524Z 13:00:08 WARN  [id=] VertxTracer delegate not set. Will not submit this trace. Response: io.vertx.core.http.impl.HttpResponseHead@59d1842e; Failure: null.
2026-12-21T16:00:44.3618850Z 13:00:08 WARN  [id=] VertxTracer delegate not set. Will not submit this trace. SpanKind: RPC; Request: io.vertx.core.http.impl.HttpRequestHead@5e9953d2; Operation:GET.
2026-12-21T16:00:44.3619121Z 13:00:08 WARN  [id=] VertxTracer delegate not set. Will not submit this trace. Response: io.vertx.core.http.impl.HttpResponseHead@3fccc8ba; Failure: null.
2026-12-21T16:00:44.3619383Z 13:00:08 WARN  [id=] VertxTracer delegate not set. Will not submit this trace. SpanKind: RPC; Request: io.vertx.core.http.impl.HttpRequestHead@34f7998e; Operation:GET.
2026-12-21T16:00:44.3619630Z 13:00:08 WARN  [id=] VertxTracer delegate not set. Will not submit this trace. Response: io.vertx.core.http.impl.HttpResponseHead@2465a57b; Failure: null.
2026-12-21T16:00:44.3619893Z 13:00:08 WARN  [id=] VertxTracer delegate not set. Will not submit this trace. SpanKind: RPC; Request: io.vertx.core.http.impl.HttpRequestHead@4a3a3b4a; Operation:GET.
2026-12-21T16:00:44.3620149Z 13:00:08 WARN  [id=] VertxTracer delegate not set. Will not submit this trace. Response: io.vertx.core.http.impl.HttpResponseHead@3fddd23a; Failure: null.
2026-12-21T16:00:44.3620583Z 13:00:08 WARN  [id=] The "quarkus.hibernate-orm.database.generation" config property is deprecated and should not be used anymore.
2026-12-21T16:00:44.3620938Z 13:00:08 FINE  [id=] Did not find embedded instrumentation properties file META-INF/io/opentelemetry/instrumentation/io.quarkus.opentelemetry.properties
2026-12-21T16:00:44.3621295Z 13:00:08 FINE  [id=] Did not find embedded instrumentation properties file META-INF/io/opentelemetry/instrumentation/io.quarkus.opentelemetry.properties
2026-12-21T16:00:44.3621663Z 13:00:08 FINE  [id=] Did not find embedded instrumentation properties file META-INF/io/opentelemetry/instrumentation/io.quarkus.opentelemetry.properties
2026-12-21T16:00:44.3622013Z 13:00:08 FINE  [id=] Did not find embedded instrumentation properties file META-INF/io/opentelemetry/instrumentation/io.quarkus.opentelemetry.properties
2026-12-21T16:00:44.3622190Z 13:00:08 WARN  [id=] 
2026-12-21T16:00:44.3622409Z ================================================================================
2026-12-21T16:00:44.3622630Z CDI: programmatic lookup problem detected
2026-12-21T16:00:44.3622855Z -----------------------------------------
2026-12-21T16:00:44.3623023Z At least one bean matched the required type and qualifiers but was marked as unused and removed during build
2026-12-21T16:00:44.3623114Z 
2026-12-21T16:00:44.3623292Z Stack frame: io.quarkus.smallrye.openapi.runtime.OpenApiDocumentService.locateInstance(OpenApiDocumentService.java:170)
2026-12-21T16:00:44.3623506Z Required type: class br.gov.caixa.sigsj.alvara.OpenAPISchemaFilter
2026-12-21T16:00:44.3623665Z Required qualifiers: [@jakarta.enterprise.inject.Default()]
2026-12-21T16:00:44.3623783Z Removed beans:
2026-12-21T16:00:44.3624075Z 	- CLASS bean  [types=[interface org.eclipse.microprofile.openapi.OASFilter, class br.gov.caixa.sigsj.alvara.OpenAPISchemaFilter], qualifiers=null]
2026-12-21T16:00:44.3624243Z Solutions:
2026-12-21T16:00:44.3624467Z 	- Application developers can eliminate false positives via the @Unremovable annotation
2026-12-21T16:00:44.3624740Z 	- Extensions can eliminate false positives via build items, e.g. using the UnremovableBeanBuildItem
2026-12-21T16:00:44.3625096Z 	- See also https://quarkus.io/guides/cdi-reference#remove_unused_beans
2026-12-21T16:00:44.3625416Z 	- Enable the DEBUG log level to see the full stack trace
2026-12-21T16:00:44.3625593Z ================================================================================
2026-12-21T16:00:44.3625677Z 
2026-12-21T16:00:44.3626080Z 13:00:10 WARN  [id=] CORS is configured with a wildcard origin, which lets any website send cross-origin requests to this application. Configure the trusted origins explicitly.
2026-12-21T16:00:44.3626304Z 13:00:11 INFO  [id=] Consumo da fila de agendamento desativado
2026-12-21T16:00:44.3626649Z 13:00:11 INFO  [id=] SIGSJ-alvara 3.0.9.101 on JVM (powered by Quarkus 3.40.2) started in 10.186s. Listening on: http://0.0.0.0:8080
2026-12-21T16:00:44.3626850Z 13:00:11 INFO  [id=] Profile prod activated. 
2026-12-21T16:00:44.3627503Z 13:00:11 INFO  [id=] Installed features: [agroal, cache, cdi, config-yaml, cxf, hibernate-orm, hibernate-orm-panache, hibernate-validator, jdbc-db2, messaging, messaging-amqp, narayana-jta, oidc, oidc-client, opentelemetry, rest, rest-client, rest-client-jackson, rest-jackson, scheduler, security, smallrye-context-propagation, smallrye-fault-tolerance, smallrye-health, smallrye-jwt, smallrye-openapi, vertx]
2026-12-21T16:00:44.3627857Z 13:00:12 FINE  [id=] Using VarHandleStringEncoder for optimal Java 9+ performance
2026-12-21T16:00:44.3628218Z 13:00:12 INFO  [id=] Exportacao de eventos customizados habilitada pelo OpenTelemetry global; scope=sigsj-alvara
2026-12-21T16:00:44.3628525Z 13:00:12 INFO  [id=] Evento OTEL: Alvará em AC - Tribunal: TJCE, Tipo: desconhecido, Esfera: estadual
2026-12-21T16:00:44.3628792Z 13:00:12 INFO  [id=] Evento OTEL: Alvará em AC - Tribunal: TJCE, Tipo: desconhecido, Esfera: estadual
2026-12-21T16:00:44.3629208Z 13:00:12 INFO  [id=] Evento OTEL: Alvará em AC - Tribunal: TJCE, Tipo: desconhecido, Esfera: estadual
2026-12-21T16:00:44.3629479Z 13:00:12 INFO  [id=] Evento OTEL: Alvará em AC - Tribunal: TJCE, Tipo: desconhecido, Esfera: estadual
2026-12-21T16:00:44.3629758Z 13:00:12 INFO  [id=] Evento OTEL: Alvará em AC - Tribunal: TJTO, Tipo: desconhecido, Esfera: estadual
2026-12-21T16:00:44.3630030Z 13:00:12 INFO  [id=] Evento OTEL: Alvará em AC - Tribunal: TJTO, Tipo: desconhecido, Esfera: estadual
2026-12-21T16:00:44.3630300Z 13:00:12 INFO  [id=] Evento OTEL: Alvará em AC - Tribunal: TJTO, Tipo: desconhecido, Esfera: estadual
2026-12-21T16:00:44.3630565Z 13:00:12 INFO  [id=] Evento OTEL: Alvará em AC - Tribunal: TJCE, Tipo: desconhecido, Esfera: estadual
2026-12-21T16:00:44.3630832Z 13:00:12 INFO  [id=] Evento OTEL: Alvará em AC - Tribunal: TJBA, Tipo: desconhecido, Esfera: estadual
2026-12-21T16:00:44.3631105Z 13:00:12 INFO  [id=] Evento OTEL: Alvará em AC - Tribunal: TRT6, Tipo: desconhecido, Esfera: trabalhista
2026-12-21T16:00:44.3631300Z 13:00:12 INFO  [id=] Snapshot da metrica alvaras_ac atualizado: 10 alvaras em AC
2026-12-21T16:00:44.3631479Z 13:00:12 INFO  [id=] Monitoramento de alvaras AC concluido: 10/10 custom events emitidos
2026-12-21T16:00:44.3631717Z 13:00:38 WARNING [id=] OpenTelemetry API usage issue detected. To see more details, enable FINEST logging for io.opentelemetry.usage. Stacktraces are includes to identify the offending call site.
2026-12-21T16:00:44.3707550Z ##[section]Finishing: Logs da Aplicação



passou deu certo, me ajuda a fechar a demanda com  nota

