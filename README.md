
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc exec sigpf-servicos-des-1023-bnxd2 -n sigpf-des -- bash -c 'for h in eh-credito-des-001 eh-compartilhado-des; do for p in 5671 443; do timeout 5 bash -c "</dev/tcp/$h.servicebus.windows.net/$p" 2>/dev/null && echo "$h:$p OK" || echo "$h:$p FALHA"; done; done'
eh-credito-des-001:5671 FALHA
eh-credito-des-001:443 FALHA
eh-compartilhado-des:5671 OK
eh-compartilhado-des:443 FALHA
-sh-4.2$
-sh-4.2$ oc logs sigpf-servicos-des-1023-bnxd2 -n sigpf-des --previous | grep -i -B2 -A5 "amqp\|eh-credito\|OutOfMemory\|Exception" | tail -60
exec java -Dquarkus.http.host=0.0.0.0 -Dquarkus.http.port=8080 -Djava.util.logging.manager=org.jboss.logmanager.LogManager -Xms1024m -Xmx2048m -javaagent:lib/main/com.microsoft.azure.applicationinsights-agent-3.6.2.jar -Djavax.net.ssl.trustStore=/deployments/caixa-truststore-acteste-nprd-sigpf-20260206.jks -Dhttps.proxyHost=proxydes.caixa -Dhttps.proxyPort=80 -Dhttp.proxyHost=proxydes.caixa -Dhttp.proxyPort=80 -Dhttp.nonProxyHosts=*.caixa|*.caixa.gov.br -XX:+ExitOnOutOfMemoryError -cp . -jar /deployments/quarkus-run.jar
OpenJDK 64-Bit Server VM warning: Sharing is only supported for boot loader classes because bootstrap classpath has been appended
2026-11-29 09:29:15.156-03:00 INFO  c.m.applicationinsights.agent - Application Insights Java Agent 3.6.2 started successfully (PID 8, JVM running for 11.686 s)
2026-11-29 09:29:15.159-03:00 INFO  c.m.applicationinsights.agent - Java version: 21.0.1, vendor: Oracle Corporation, home: /usr/java/jdk-21.0.1
__  ____  __  _____   ___  __ ____  ______
 --/ __ \/ / / / _ | / _ \/ //_/ / / / __/
--
--\___\_\____/_/ |_/_/|_/_/|_|\____/___/
2026-11-29 09:29:23,563 WARN  [org.hibernate.orm.deprecation] (main) HHH90000026: DB2400Dialect has been deprecated; use org.hibernate.dialect.DB2Dialect instead
2026-11-29 09:29:35,461 WARN  [io.quarkus.agroal.runtime.AgroalConnectionConfigurer] (JPA Startup Thread: oracledb) Agroal does not support detecting if a connection is still usable after an exception for database kind: oracle
2026-11-29 09:29:35,563 WARN  [io.quarkus.agroal.runtime.AgroalConnectionConfigurer] (JPA Startup Thread: oracledb) Agroal does not support detecting if a connection is still usable after an exception for database kind: db2
2026-11-29 09:29:40,753 WARN  [io.agroal.pool] (agroal-11) Datasource 'oracledb': IO Error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-29 09:29:40,754 WARN  [org.hibernate.engine.jdbc.env.internal.JdbcEnvironmentInitiator] (JPA Startup Thread: oracledb) HHH000342: Could not obtain connection to query metadata: java.lang.NullPointerException: Cannot throw exception because the return value of "java.util.function.BiFunction.apply(Object, Object)" is null
        at org.hibernate.resource.transaction.backend.jta.internal.JtaIsolationDelegate.doTheWork(JtaIsolationDelegate.java:202)
        at org.hibernate.resource.transaction.backend.jta.internal.JtaIsolationDelegate.lambda$delegateWork$3(JtaIsolationDelegate.java:91)
        at org.hibernate.resource.transaction.backend.jta.internal.JtaIsolationDelegate.doInSuspendedTransaction(JtaIsolationDelegate.java:123)
        at org.hibernate.resource.transaction.backend.jta.internal.JtaIsolationDelegate.delegateWork(JtaIsolationDelegate.java:88)
        at org.hibernate.engine.jdbc.env.internal.JdbcEnvironmentInitiator.getJdbcEnvironmentUsingJdbcMetadata(JdbcEnvironmentInitiator.java:276)
-sh-4.2$
