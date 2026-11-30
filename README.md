Informamos que esta dando erro no deploy da versão tag <1.9.3.000>.
Ocorre erro na etapa Verificando Status do Deployment. E no OKD <sidcx-backend-quarkus-des> fica no status Scaling to 1, e não finaliza. 


2026-11-30T12:52:51.6481967Z ##[section]Starting: Verificando Status do Deployment
2026-11-30T12:52:51.6487004Z ==============================================================================
2026-11-30T12:52:51.6487119Z Task         : Bash
2026-11-30T12:52:51.6487164Z Description  : Run a Bash script on macOS, Linux, or Windows
2026-11-30T12:52:51.6487230Z Version      : 3.227.0
2026-11-30T12:52:51.6487309Z Author       : Microsoft Corporation
2026-11-30T12:52:51.6487392Z Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/utility/bash
2026-11-30T12:52:51.6487474Z ==============================================================================
2026-11-30T12:52:51.7847558Z Generating script.
2026-11-30T12:52:51.7860336Z ========================== Starting Command Output ===========================
2026-11-30T12:52:51.7874906Z [command]/bin/bash /opt/ads-agent/_work/_temp/d33d55cc-9eec-4d30-a07e-2583e483a229.sh
2026-11-30T12:52:52.0347614Z Waiting for rollout to finish: 0 out of 1 new replicas have been updated...
2026-11-30T12:52:52.8756229Z Waiting for rollout to finish: 0 out of 1 new replicas have been updated...
2026-11-30T12:52:52.9300746Z Waiting for rollout to finish: 1 old replicas are pending termination...
2026-11-30T12:58:59.1563026Z ##[error]The task has timed out.
2026-11-30T12:58:59.1564598Z ##[section]Finishing: Verificando Status do Deployment


2026-11-30T12:58:59.1601077Z ##[section]Starting: Logs da Aplicação
2026-11-30T12:58:59.1606471Z ==============================================================================
2026-11-30T12:58:59.1606605Z Task         : Bash
2026-11-30T12:58:59.1606671Z Description  : Run a Bash script on macOS, Linux, or Windows
2026-11-30T12:58:59.1606787Z Version      : 3.227.0
2026-11-30T12:58:59.1606854Z Author       : Microsoft Corporation
2026-11-30T12:58:59.1606936Z Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/utility/bash
2026-11-30T12:58:59.1607065Z ==============================================================================
2026-11-30T12:58:59.2974029Z Generating script.
2026-11-30T12:58:59.2986836Z ========================== Starting Command Output ===========================
2026-11-30T12:58:59.2994999Z [command]/bin/bash /opt/ads-agent/_work/_temp/5f402bcd-8e7f-4b5d-a99e-6da32d41722d.sh
2026-11-30T12:58:59.3064426Z + shopt -s expand_aliases
2026-11-30T12:58:59.3064704Z + [[ -n okd4_nprd ]]
2026-11-30T12:58:59.3064919Z + [[ okd4_nprd =~ ocp ]]
2026-11-30T12:58:59.3065134Z + [[ -n okd4_nprd ]]
2026-11-30T12:58:59.3065296Z + [[ okd4_nprd =~ (okd4|openshift|apl4) ]]
2026-11-30T12:58:59.3066310Z + app=sidcx-backend-quarkus-des
2026-11-30T12:58:59.3066445Z + oc version
2026-11-30T12:58:59.4748100Z oc v3.11.0+0cbc58b
2026-11-30T12:58:59.4748328Z kubernetes v1.11.0+d4cacc0
2026-11-30T12:58:59.4748630Z features: Basic-Auth GSSAPI Kerberos SPNEGO
2026-11-30T12:58:59.4886971Z 
2026-11-30T12:58:59.4887844Z Server https://api.nprd.caixa:6443
2026-11-30T12:58:59.4888201Z kubernetes v1.25.0-2824+27e744f55d2e99-dirty
2026-11-30T12:58:59.4925826Z ++ oc get pod -l name=sidcx-backend-quarkus-des -n sidcx-des -o 'jsonpath={range .items[*]}{.metadata.name}{"\n"}' --sort-by=.metadata.creationTimestamp
2026-11-30T12:58:59.4926019Z ++ tac
2026-11-30T12:58:59.4929026Z ++ grep -v '^$'
2026-11-30T12:58:59.4929186Z ++ head -n1
2026-11-30T12:59:00.3341777Z + last_pod=sidcx-backend-quarkus-des-458-xsqxh
2026-11-30T12:59:00.3342052Z + echo 'Logs do POD: sidcx-backend-quarkus-des-458-xsqxh'
2026-11-30T12:59:00.3342294Z + oc logs sidcx-backend-quarkus-des-458-xsqxh -c sidcx-backend-quarkus-des -n sidcx-des
2026-11-30T12:59:00.3342500Z Logs do POD: sidcx-backend-quarkus-des-458-xsqxh
2026-11-30T12:59:00.7281197Z exec java -Dquarkus.http.host=0.0.0.0 -Dquarkus.http.port=8080 -Djava.util.logging.manager=org.jboss.logmanager.LogManager -Djavax.net.ssl.trustStore=/deployments/caixa-truststore-acteste-nprd.jks -javaagent:/deployments/lib/main/com.microsoft.azure.applicationinsights-agent-3.5.2.jar -Dhttps.proxyHost=proxydes.caixa -Dhttps.proxyPort=80 -Dhttp.nonProxyHosts=*.caixa|*.caixa.gov.br|10.0.0.0/8 -XX:+ExitOnOutOfMemoryError -cp . -jar /deployments/quarkus-run.jar
2026-11-30T12:59:00.7281741Z OpenJDK 64-Bit Server VM warning: Sharing is only supported for boot loader classes because bootstrap classpath has been appended
2026-11-30T12:59:00.7282853Z 2026-11-30 09:53:00.294-03:00 WARN  c.a.c.h.netty.implementation.Utility - The following Netty dependencies have versions that do not match the versions specified in the azure-core-http-netty pom.xml file. This may result in unexpected behavior. If your application runs without issue this message can be ignored, otherwise please update the Netty dependencies to match the versions specified in the pom.xml file. Versions found in runtime: 'io.netty:netty-common' version not found (expected: 4.1.101.Final),'io.netty:netty-handler' version not found (expected: 4.1.101.Final),'io.netty:netty-handler-proxy' version not found (expected: 4.1.101.Final),'io.netty:netty-buffer' version not found (expected: 4.1.101.Final),'io.netty:netty-codec' version not found (expected: 4.1.101.Final),'io.netty:netty-codec-http' version not found (expected: 4.1.101.Final),'io.netty:netty-codec-http2' version not found (expected: 4.1.101.Final)
2026-11-30T12:59:00.7283675Z 2026-11-30 09:53:03.444-03:00 INFO  c.m.applicationinsights.agent - Application Insights Java Agent 3.5.2 started successfully (PID 8, JVM running for 5.031 s)
2026-11-30T12:59:00.7284577Z 2026-11-30 09:53:03.446-03:00 INFO  c.m.applicationinsights.agent - Java version: 17.0.7, vendor: Red Hat, Inc., home: /usr/lib/jvm/java-17-openjdk-17.0.7.0.7-3.el8.x86_64
2026-11-30T12:59:00.7284767Z __  ____  __  _____   ___  __ ____  ______ 
2026-11-30T12:59:00.7284931Z  --/ __ \/ / / / _ | / _ \/ //_/ / / / __/ 
2026-11-30T12:59:00.7285074Z  -/ /_/ / /_/ / __ |/ , _/ ,< / /_/ /\ \   
2026-11-30T12:59:00.7285235Z --\___\_\____/_/ |_/_/|_/_/|_|\____/___/   
2026-11-30T12:59:00.7285653Z 2026-11-30 09:53:04,951 WARN  [io.qua.config] (main) Unrecognized configuration key "quarkus.cxf.client.alteraCif.properties."org.apache.cxf.message.Message.CHUNKED"" was provided; it will be ignored; verify that the dependency extension for this configuration is set or that you did not make a typo
2026-11-30T12:59:00.7286299Z 2026-11-30 09:53:04,952 WARN  [io.qua.config] (main) Unrecognized configuration key "quarkus.cxf.client.alteraCif.properties."javax.xml.ws.client.connectionTimeout"" was provided; it will be ignored; verify that the dependency extension for this configuration is set or that you did not make a typo
2026-11-30T12:59:00.7286836Z 2026-11-30 09:53:04,952 WARN  [io.qua.config] (main) Unrecognized configuration key "quarkus.cxf.client.alteraCif.properties."org.apache.cxf.transport.http.async.usePolicy"" was provided; it will be ignored; verify that the dependency extension for this configuration is set or that you did not make a typo
2026-11-30T12:59:00.7287352Z 2026-11-30 09:53:04,952 WARN  [io.qua.config] (main) Unrecognized configuration key "quarkus.cxf.client.alteraCif.properties."javax.xml.ws.client.receiveTimeout"" was provided; it will be ignored; verify that the dependency extension for this configuration is set or that you did not make a typo
2026-11-30T12:59:00.7287719Z 2026-11-30 09:53:19,925 WARN  [org.hib.eng.jdb.spi.SqlExceptionHelper] (JPA Startup Thread) SQL Error: 0, SQLState: null
2026-11-30T12:59:00.7288019Z 2026-11-30 09:53:19,925 ERROR [org.hib.eng.jdb.spi.SqlExceptionHelper] (JPA Startup Thread) Acquisition timeout while waiting for new connection
2026-11-30T12:59:00.7288323Z 2026-11-30 09:53:15,271 INFO  [ora.jdbc] (agroal-11) entering args (oracle.jdbc.internal.AbstractConnectionBuilder$1@22683e72)
2026-11-30T12:59:00.7288587Z 2026-11-30 09:53:15,272 INFO  [ora.jdbc] (agroal-11) traceId=20955146. 
2026-11-30T12:59:00.7289032Z 2026-11-30 09:53:19,928 WARN  [org.hib.eng.jdb.env.int.JdbcEnvironmentInitiator] (JPA Startup Thread) HHH000342: Could not obtain connection to query metadata: org.hibernate.exception.GenericJDBCException: unable to obtain isolated JDBC connection [Acquisition timeout while waiting for new connection] [n/a]
2026-11-30T12:59:00.7289339Z 	at org.hibernate.exception.internal.StandardSQLExceptionConverter.convert(StandardSQLExceptionConverter.java:63)
2026-11-30T12:59:00.7289552Z 	at org.hibernate.engine.jdbc.spi.SqlExceptionHelper.convert(SqlExceptionHelper.java:108)
2026-11-30T12:59:00.7289748Z 	at org.hibernate.engine.jdbc.spi.SqlExceptionHelper.convert(SqlExceptionHelper.java:94)
2026-11-30T12:59:00.7289970Z 	at org.hibernate.resource.transaction.backend.jta.internal.JtaIsolationDelegate.doTheWork(JtaIsolationDelegate.java:202)
2026-11-30T12:59:00.7290213Z 	at org.hibernate.resource.transaction.backend.jta.internal.JtaIsolationDelegate.lambda$delegateWork$3(JtaIsolationDelegate.java:91)
2026-11-30T12:59:00.7290472Z 	at org.hibernate.resource.transaction.backend.jta.internal.JtaIsolationDelegate.doInSuspendedTransaction(JtaIsolationDelegate.java:123)
2026-11-30T12:59:00.7290712Z 	at org.hibernate.resource.transaction.backend.jta.internal.JtaIsolationDelegate.delegateWork(JtaIsolationDelegate.java:88)
2026-11-30T12:59:00.7290953Z 	at org.hibernate.engine.jdbc.env.internal.JdbcEnvironmentInitiator.getJdbcEnvironmentUsingJdbcMetadata(JdbcEnvironmentInitiator.java:321)
2026-11-30T12:59:00.7291194Z 	at org.hibernate.engine.jdbc.env.internal.JdbcEnvironmentInitiator.initiateService(JdbcEnvironmentInitiator.java:130)
2026-11-30T12:59:00.7291415Z 	at org.hibernate.engine.jdbc.env.internal.JdbcEnvironmentInitiator.initiateService(JdbcEnvironmentInitiator.java:82)
2026-11-30T12:59:00.7291721Z 	at org.hibernate.boot.registry.internal.StandardServiceRegistryImpl.initiateService(StandardServiceRegistryImpl.java:130)
2026-11-30T12:59:00.7291948Z 	at org.hibernate.service.internal.AbstractServiceRegistryImpl.createService(AbstractServiceRegistryImpl.java:263)
2026-11-30T12:59:00.7292171Z 	at org.hibernate.service.internal.AbstractServiceRegistryImpl.initializeService(AbstractServiceRegistryImpl.java:238)
2026-11-30T12:59:00.7292395Z 	at org.hibernate.service.internal.AbstractServiceRegistryImpl.getService(AbstractServiceRegistryImpl.java:215)
2026-11-30T12:59:00.7292595Z 	at org.hibernate.service.ServiceRegistry.requireService(ServiceRegistry.java:68)
2026-11-30T12:59:00.7292776Z 	at org.hibernate.engine.jdbc.internal.JdbcServicesImpl.configure(JdbcServicesImpl.java:52)
2026-11-30T12:59:00.7293070Z 	at org.hibernate.boot.registry.internal.StandardServiceRegistryImpl.configureService(StandardServiceRegistryImpl.java:136)
2026-11-30T12:59:00.7293381Z 	at org.hibernate.service.internal.AbstractServiceRegistryImpl.initializeService(AbstractServiceRegistryImpl.java:247)
2026-11-30T12:59:00.7293600Z 	at org.hibernate.service.internal.AbstractServiceRegistryImpl.getService(AbstractServiceRegistryImpl.java:215)
2026-11-30T12:59:00.7293789Z 	at org.hibernate.service.ServiceRegistry.requireService(ServiceRegistry.java:68)
2026-11-30T12:59:00.7293986Z 	at org.hibernate.boot.internal.SessionFactoryOptionsBuilder.<init>(SessionFactoryOptionsBuilder.java:290)
2026-11-30T12:59:00.7294226Z 	at io.quarkus.hibernate.orm.runtime.recording.PrevalidatedQuarkusMetadata.buildSessionFactoryOptionsBuilder(PrevalidatedQuarkusMetadata.java:72)
2026-11-30T12:59:00.7294482Z 	at io.quarkus.hibernate.orm.runtime.boot.FastBootEntityManagerFactoryBuilder.build(FastBootEntityManagerFactoryBuilder.java:84)
2026-11-30T12:59:00.7294811Z 	at io.quarkus.hibernate.orm.runtime.FastBootHibernatePersistenceProvider.createEntityManagerFactory(FastBootHibernatePersistenceProvider.java:72)
2026-11-30T12:59:00.7295156Z 	at jakarta.persistence.Persistence.createEntityManagerFactory(Persistence.java:80)
2026-11-30T12:59:00.7295425Z 	at jakarta.persistence.Persistence.createEntityManagerFactory(Persistence.java:55)
2026-11-30T12:59:00.7295694Z 	at io.quarkus.hibernate.orm.runtime.JPAConfig$LazyPersistenceUnit.get(JPAConfig.java:154)
2026-11-30T12:59:00.7295895Z 	at io.quarkus.hibernate.orm.runtime.JPAConfig$1.run(JPAConfig.java:61)
2026-11-30T12:59:00.7296060Z 	at java.base/java.lang.Thread.run(Thread.java:833)
2026-11-30T12:59:00.7296213Z Caused by: java.sql.SQLException: Acquisition timeout while waiting for new connection
2026-11-30T12:59:00.7296422Z 	at io.agroal.pool.ConnectionPool.handlerFromSharedCache(ConnectionPool.java:362)
2026-11-30T12:59:00.7296666Z 	at io.agroal.pool.ConnectionPool.getConnection(ConnectionPool.java:288)
2026-11-30T12:59:00.7296897Z 	at io.agroal.pool.DataSource.getConnection(DataSource.java:86)
2026-11-30T12:59:00.7297184Z 	at io.quarkus.hibernate.orm.runtime.customized.QuarkusConnectionProvider.getConnection(QuarkusConnectionProvider.java:23)
2026-11-30T12:59:00.7297551Z 	at org.hibernate.engine.jdbc.env.internal.JdbcEnvironmentInitiator$ConnectionProviderJdbcConnectionAccess.obtainConnection(JdbcEnvironmentInitiator.java:468)
2026-11-30T12:59:00.7297923Z 	at org.hibernate.resource.transaction.backend.jta.internal.JtaIsolationDelegate.doTheWork(JtaIsolationDelegate.java:180)
2026-11-30T12:59:00.7298172Z 	... 25 more
2026-11-30T12:59:00.7298342Z Caused by: java.util.concurrent.TimeoutException
2026-11-30T12:59:00.7298571Z 	at java.base/java.util.concurrent.FutureTask.get(FutureTask.java:204)
2026-11-30T12:59:00.7298846Z 	at io.agroal.pool.ConnectionPool.handlerFromSharedCache(ConnectionPool.java:339)
2026-11-30T12:59:00.7299045Z 	... 30 more
2026-11-30T12:59:00.7299110Z 
2026-11-30T12:59:00.7299397Z 2026-11-30 09:53:15,273 INFO  [ora.jdbc] (agroal-11) Session Attributes: 
2026-11-30T12:59:00.7299576Z sdu=8192, tdu=2097152
2026-11-30T12:59:00.7300181Z nt: host=cnpexdadvm01-scan8.extra.caixa.gov.br, port=1521, socketOptions={0=YES, 1=NO, 2=0, 38=TLS, 40=false, 11=/deployments/caixa-truststore-acteste-nprd.jks, 17=0, 18=false, 20=true, 23=40, 24=50, 25=0}
2026-11-30T12:59:00.7300397Z     socket=Socket[unconnected]
2026-11-30T12:59:00.7300693Z client profile={oracle.net.encryption_types_client=(), oracle.net.crypto_seed=, oracle.net.authentication_services=(), oracle.net.setFIPSMode=false, oracle.net.kerberos5_mutual_authentication=false, oracle.net.encryption_client=ACCEPTED, oracle.net.crypto_checksum_client=ACCEPTED, oracle.net.crypto_checksum_types_client=()}
2026-11-30T12:59:00.7301660Z connection options=[host=cnpexdadvm01-scan8.extra.caixa.gov.br port=1521 protocol=TCP service_name=ORAD01BC addr=(ADDRESS=(PROTOCOL=TCP)(HOST=cnpexdadvm01-scan8.extra.caixa.gov.br)(PORT=1521)) conn_data=(DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(PORT=1521)(HOST=10.116.101.25)(HOSTNAME=cnpexdadvm01-scan8.extra.caixa.gov.br))(CONNECT_DATA=(CID=(PROGRAM=QuarkusEntryPoint)(HOST=sidcx-backend-quarkus-des-458-xsqxh)(USER=1001))(SERVICE_NAME=ORAD01BC))) done=true]
2026-11-30T12:59:00.7302239Z onBreakReset=false, dataEOF=false, negotiatedOptions=0x0, connected=false
2026-11-30T12:59:00.7302444Z TTIINIT enabled=false, TTC cookie enabled=false
2026-11-30T12:59:00.7302505Z 
2026-11-30T12:59:00.7302717Z 2026-11-30 09:53:15,274 INFO  [ora.jdbc] (agroal-11) traceId=20955146, anoEnabled=true. 
2026-11-30T12:59:00.7302959Z 2026-11-30 09:53:15,275 FINEST [ora.jdbc] (agroal-11) 365 bytes written to the Socket.
2026-11-30T12:59:00.7303340Z 2026-11-30 09:53:19,271 INFO  [ora.jdbc] (agroal-11) Connection establishment interrupted externally, exiting.
2026-11-30T12:59:00.7303675Z 2026-11-30 09:53:19,272 INFO  [ora.jdbc] (agroal-11) throwing: java.sql.SQLRecoverableException: ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7303981Z https://docs.oracle.com/error-help/db/ora-17002/
2026-11-30T12:59:00.7304279Z 	at oracle.jdbc.driver.T4CConnection.handleLogonIOException(T4CConnection.java:1660)
2026-11-30T12:59:00.7304482Z 	at oracle.jdbc.driver.T4CConnection.handleLogonInterruptedIOException(T4CConnection.java:1521)
2026-11-30T12:59:00.7304659Z 	at oracle.jdbc.driver.T4CConnection.logon(T4CConnection.java:1134)
2026-11-30T12:59:00.7304839Z 	at oracle.jdbc.driver.PhysicalConnection.connect(PhysicalConnection.java:1206)
2026-11-30T12:59:00.7305117Z 	at oracle.jdbc.driver.T4CDriverExtension.getConnection(T4CDriverExtension.java:105)
2026-11-30T12:59:00.7305526Z 	at oracle.jdbc.driver.OracleDriver.connect(OracleDriver.java:886)
2026-11-30T12:59:00.7305801Z 	at oracle.jdbc.driver.OracleDriver.connect(OracleDriver.java:693)
2026-11-30T12:59:00.7306072Z 	at io.agroal.pool.ConnectionFactory.createConnection(ConnectionFactory.java:225)
2026-11-30T12:59:00.7306368Z 	at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:580)
2026-11-30T12:59:00.7306647Z 	at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:561)
2026-11-30T12:59:00.7306909Z 	at java.base/java.util.concurrent.FutureTask.run(FutureTask.java:264)
2026-11-30T12:59:00.7307187Z 	at io.agroal.pool.util.PriorityScheduledExecutor.beforeExecute(PriorityScheduledExecutor.java:75)
2026-11-30T12:59:00.7307479Z 	at java.base/java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1134)
2026-11-30T12:59:00.7307754Z 	at java.base/java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:635)
2026-11-30T12:59:00.7307997Z 	at java.base/java.lang.Thread.run(Thread.java:833)
2026-11-30T12:59:00.7308224Z Caused by: java.io.IOException: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7308481Z 	at oracle.jdbc.driver.T4CConnection.handleLogonIOException(T4CConnection.java:1655)
2026-11-30T12:59:00.7308687Z 	... 14 more
2026-11-30T12:59:00.7308865Z Caused by: java.io.InterruptedIOException: Socket read interrupted
2026-11-30T12:59:00.7309115Z 	at oracle.net.nt.TimeoutSocketChannel.doBlockedRead(TimeoutSocketChannel.java:612)
2026-11-30T12:59:00.7309472Z 	at oracle.net.nt.TimeoutSocketChannel.read(TimeoutSocketChannel.java:536)
2026-11-30T12:59:00.7309654Z 	at oracle.net.ns.NSProtocolNIO.doSocketRead(NSProtocolNIO.java:1224)
2026-11-30T12:59:00.7309810Z 	at oracle.net.ns.NIOPacket.readNIOPacket(NIOPacket.java:436)
2026-11-30T12:59:00.7309982Z 	at oracle.net.ns.NSProtocolNIO.negotiateConnection(NSProtocolNIO.java:216)
2026-11-30T12:59:00.7310150Z 	at oracle.net.ns.NSProtocol.connect(NSProtocol.java:352)
2026-11-30T12:59:00.7310327Z 	at oracle.jdbc.driver.T4CConnection.connectNetworkSessionProtocol(T4CConnection.java:3419)
2026-11-30T12:59:00.7310510Z 	at oracle.jdbc.driver.T4CConnection.logon(T4CConnection.java:1018)
2026-11-30T12:59:00.7310640Z 	... 12 more
2026-11-30T12:59:00.7310678Z 
2026-11-30T12:59:00.7311142Z 2026-11-30 09:53:19,273 INFO  [ora.jdbc] (agroal-11) properties={LOCALE=en_US, DriverVersion=23.5.0.24.07, java.library.path: =/usr/java/packages/lib:/usr/lib64:/lib64:/lib:/usr/lib, java.class.path: =/deployments/quarkus-run.jar, java.version: =17.0.7}. 
2026-11-30T12:59:00.7311527Z 2026-11-30 09:53:19,932 WARN  [io.agr.pool] (agroal-11) Datasource '<default>': ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7311754Z https://docs.oracle.com/error-help/db/ora-17002/
2026-11-30T12:59:00.7312088Z 2026-11-30 09:53:22,580 WARN  [io.qua.hib.orm.run.ser.QuarkusRuntimeInitDialectFactory] (JPA Startup Thread) Persistence unit <default>: Could not retrieve the database version to check it is at least 19.0.0
2026-11-30T12:59:00.7312497Z 2026-11-30 09:53:22,777 INFO  [io.quarkus] (main) sidcx-backend 1.9.3.000 on JVM (powered by Quarkus 3.14.1) started in 19.311s. Listening on: http://0.0.0.0:8080
2026-11-30T12:59:00.7312759Z 2026-11-30 09:53:22,777 INFO  [io.quarkus] (main) Profile prod activated. 
2026-11-30T12:59:00.7313464Z 2026-11-30 09:53:22,778 INFO  [io.quarkus] (main) Installed features: [agroal, cdi, cxf, cxf-rt-features-metrics, cxf-rt-transports-http-hc5, hibernate-orm, hibernate-orm-panache, hibernate-validator, jdbc-oracle, logging-gelf, narayana-jta, oidc, resteasy, resteasy-jackson, resteasy-jsonb, resteasy-multipart, security, smallrye-context-propagation, smallrye-fault-tolerance, smallrye-health, smallrye-metrics, smallrye-openapi, swagger-ui, vertx]
2026-11-30T12:59:00.7313931Z 2026-11-30 09:53:33,274 INFO  [ora.jdbc] (agroal-11) entering args (oracle.jdbc.internal.AbstractConnectionBuilder$1@7b0cc675)
2026-11-30T12:59:00.7314171Z 2026-11-30 09:53:33,275 INFO  [ora.jdbc] (agroal-11) traceId=24FADB77. 
2026-11-30T12:59:00.7314394Z 2026-11-30 09:53:33,276 INFO  [ora.jdbc] (agroal-11) Session Attributes: 
2026-11-30T12:59:00.7314526Z sdu=8192, tdu=2097152
2026-11-30T12:59:00.7314857Z nt: host=cnpexdadvm01-scan8.extra.caixa.gov.br, port=1521, socketOptions={0=YES, 1=NO, 2=0, 38=TLS, 40=false, 11=/deployments/caixa-truststore-acteste-nprd.jks, 17=0, 18=false, 20=true, 23=40, 24=50, 25=0}
2026-11-30T12:59:00.7315046Z     socket=Socket[unconnected]
2026-11-30T12:59:00.7315311Z client profile={oracle.net.encryption_types_client=(), oracle.net.crypto_seed=, oracle.net.authentication_services=(), oracle.net.setFIPSMode=false, oracle.net.kerberos5_mutual_authentication=false, oracle.net.encryption_client=ACCEPTED, oracle.net.crypto_checksum_client=ACCEPTED, oracle.net.crypto_checksum_types_client=()}
2026-11-30T12:59:00.7316261Z connection options=[host=cnpexdadvm01-scan8.extra.caixa.gov.br port=1521 protocol=TCP service_name=ORAD01BC addr=(ADDRESS=(PROTOCOL=TCP)(HOST=cnpexdadvm01-scan8.extra.caixa.gov.br)(PORT=1521)) conn_data=(DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(PORT=1521)(HOST=10.116.101.25)(HOSTNAME=cnpexdadvm01-scan8.extra.caixa.gov.br))(CONNECT_DATA=(CID=(PROGRAM=QuarkusEntryPoint)(HOST=sidcx-backend-quarkus-des-458-xsqxh)(USER=1001))(SERVICE_NAME=ORAD01BC))) done=true]
2026-11-30T12:59:00.7316775Z onBreakReset=false, dataEOF=false, negotiatedOptions=0x0, connected=false
2026-11-30T12:59:00.7316997Z TTIINIT enabled=false, TTC cookie enabled=false
2026-11-30T12:59:00.7317176Z 
2026-11-30T12:59:00.7317462Z 2026-11-30 09:53:33,277 INFO  [ora.jdbc] (agroal-11) traceId=24FADB77, anoEnabled=true. 
2026-11-30T12:59:00.7317790Z 2026-11-30 09:53:33,278 FINEST [ora.jdbc] (agroal-11) 365 bytes written to the Socket.
2026-11-30T12:59:00.7318144Z 2026-11-30 09:53:38,271 INFO  [ora.jdbc] (agroal-11) Connection establishment interrupted externally, exiting.
2026-11-30T12:59:00.7318594Z 2026-11-30 09:53:38,272 INFO  [ora.jdbc] (agroal-11) throwing: java.sql.SQLRecoverableException: ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7318924Z https://docs.oracle.com/error-help/db/ora-17002/
2026-11-30T12:59:00.7319158Z 	at oracle.jdbc.driver.T4CConnection.handleLogonIOException(T4CConnection.java:1660)
2026-11-30T12:59:00.7319523Z 	at oracle.jdbc.driver.T4CConnection.handleLogonInterruptedIOException(T4CConnection.java:1521)
2026-11-30T12:59:00.7319798Z 	at oracle.jdbc.driver.T4CConnection.logon(T4CConnection.java:1134)
2026-11-30T12:59:00.7320062Z 	at oracle.jdbc.driver.PhysicalConnection.connect(PhysicalConnection.java:1206)
2026-11-30T12:59:00.7320268Z 	at oracle.jdbc.driver.T4CDriverExtension.getConnection(T4CDriverExtension.java:105)
2026-11-30T12:59:00.7320444Z 	at oracle.jdbc.driver.OracleDriver.connect(OracleDriver.java:886)
2026-11-30T12:59:00.7320607Z 	at oracle.jdbc.driver.OracleDriver.connect(OracleDriver.java:693)
2026-11-30T12:59:00.7320777Z 	at io.agroal.pool.ConnectionFactory.createConnection(ConnectionFactory.java:225)
2026-11-30T12:59:00.7320961Z 	at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:580)
2026-11-30T12:59:00.7321146Z 	at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:561)
2026-11-30T12:59:00.7321321Z 	at java.base/java.util.concurrent.FutureTask.run(FutureTask.java:264)
2026-11-30T12:59:00.7321500Z 	at io.agroal.pool.util.PriorityScheduledExecutor.beforeExecute(PriorityScheduledExecutor.java:75)
2026-11-30T12:59:00.7321702Z 	at java.base/java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1134)
2026-11-30T12:59:00.7321896Z 	at java.base/java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:635)
2026-11-30T12:59:00.7322061Z 	at java.base/java.lang.Thread.run(Thread.java:833)
2026-11-30T12:59:00.7322213Z Caused by: java.io.IOException: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7322385Z 	at oracle.jdbc.driver.T4CConnection.handleLogonIOException(T4CConnection.java:1655)
2026-11-30T12:59:00.7322520Z 	... 14 more
2026-11-30T12:59:00.7322644Z Caused by: java.io.InterruptedIOException: Socket read interrupted
2026-11-30T12:59:00.7322812Z 	at oracle.net.nt.TimeoutSocketChannel.doBlockedRead(TimeoutSocketChannel.java:612)
2026-11-30T12:59:00.7322994Z 	at oracle.net.nt.TimeoutSocketChannel.read(TimeoutSocketChannel.java:536)
2026-11-30T12:59:00.7323280Z 	at oracle.net.ns.NSProtocolNIO.doSocketRead(NSProtocolNIO.java:1224)
2026-11-30T12:59:00.7323455Z 	at oracle.net.ns.NIOPacket.readNIOPacket(NIOPacket.java:436)
2026-11-30T12:59:00.7323627Z 	at oracle.net.ns.NSProtocolNIO.negotiateConnection(NSProtocolNIO.java:216)
2026-11-30T12:59:00.7323790Z 	at oracle.net.ns.NSProtocol.connect(NSProtocol.java:352)
2026-11-30T12:59:00.7323965Z 	at oracle.jdbc.driver.T4CConnection.connectNetworkSessionProtocol(T4CConnection.java:3419)
2026-11-30T12:59:00.7324149Z 	at oracle.jdbc.driver.T4CConnection.logon(T4CConnection.java:1018)
2026-11-30T12:59:00.7324278Z 	... 12 more
2026-11-30T12:59:00.7324315Z 
2026-11-30T12:59:00.7324697Z 2026-11-30 09:53:38,273 INFO  [ora.jdbc] (agroal-11) properties={LOCALE=en_US, DriverVersion=23.5.0.24.07, java.library.path: =/usr/java/packages/lib:/usr/lib64:/lib64:/lib:/usr/lib, java.class.path: =/deployments/quarkus-run.jar, java.version: =17.0.7}. 
2026-11-30T12:59:00.7325082Z 2026-11-30 09:53:38,567 WARN  [io.agr.pool] (agroal-11) Datasource '<default>': ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7325311Z https://docs.oracle.com/error-help/db/ora-17002/
2026-11-30T12:59:00.7326005Z 2026-11-30 09:53:38,570 INFO  [io.sma.health] (vert.x-eventloop-thread-0) SRHCK01001: Reporting health down status: {"status":"DOWN","checks":[{"name":"Database connections health check","status":"DOWN","data":{"<default>":"Unable to execute the validation check for the default DataSource: Acquisition timeout while waiting for new connection"}}]}
2026-11-30T12:59:00.7326561Z 2026-11-30 09:53:42,272 INFO  [ora.jdbc] (agroal-11) entering args (oracle.jdbc.internal.AbstractConnectionBuilder$1@20226612)
2026-11-30T12:59:00.7326894Z 2026-11-30 09:53:42,273 INFO  [ora.jdbc] (agroal-11) traceId=5D76277. 
2026-11-30T12:59:00.7327527Z 2026-11-30 09:53:48,223 INFO  [io.sma.health] (vert.x-eventloop-thread-1) SRHCK01001: Reporting health down status: {"status":"DOWN","checks":[{"name":"Database connections health check","status":"DOWN","data":{"<default>":"Unable to execute the validation check for the default DataSource: Acquisition timeout while waiting for new connection"}}]}
2026-11-30T12:59:00.7328083Z 2026-11-30 09:53:42,274 INFO  [ora.jdbc] (agroal-11) Session Attributes: 
2026-11-30T12:59:00.7328287Z sdu=8192, tdu=2097152
2026-11-30T12:59:00.7328736Z nt: host=cnpexdadvm01-scan8.extra.caixa.gov.br, port=1521, socketOptions={0=YES, 1=NO, 2=0, 38=TLS, 40=false, 11=/deployments/caixa-truststore-acteste-nprd.jks, 17=0, 18=false, 20=true, 23=40, 24=50, 25=0}
2026-11-30T12:59:00.7328968Z     socket=Socket[unconnected]
2026-11-30T12:59:00.7329226Z client profile={oracle.net.encryption_types_client=(), oracle.net.crypto_seed=, oracle.net.authentication_services=(), oracle.net.setFIPSMode=false, oracle.net.kerberos5_mutual_authentication=false, oracle.net.encryption_client=ACCEPTED, oracle.net.crypto_checksum_client=ACCEPTED, oracle.net.crypto_checksum_types_client=()}
2026-11-30T12:59:00.7330031Z connection options=[host=cnpexdadvm01-scan8.extra.caixa.gov.br port=1521 protocol=TCP service_name=ORAD01BC addr=(ADDRESS=(PROTOCOL=TCP)(HOST=cnpexdadvm01-scan8.extra.caixa.gov.br)(PORT=1521)) conn_data=(DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(PORT=1521)(HOST=10.116.101.25)(HOSTNAME=cnpexdadvm01-scan8.extra.caixa.gov.br))(CONNECT_DATA=(CID=(PROGRAM=QuarkusEntryPoint)(HOST=sidcx-backend-quarkus-des-458-xsqxh)(USER=1001))(SERVICE_NAME=ORAD01BC))) done=true]
2026-11-30T12:59:00.7330514Z onBreakReset=false, dataEOF=false, negotiatedOptions=0x0, connected=false
2026-11-30T12:59:00.7330722Z TTIINIT enabled=false, TTC cookie enabled=false
2026-11-30T12:59:00.7330805Z 
2026-11-30T12:59:00.7331079Z 2026-11-30 09:53:42,275 INFO  [ora.jdbc] (agroal-11) traceId=5D76277, anoEnabled=true. 
2026-11-30T12:59:00.7331403Z 2026-11-30 09:53:42,276 FINEST [ora.jdbc] (agroal-11) 365 bytes written to the Socket.
2026-11-30T12:59:00.7331753Z 2026-11-30 09:53:47,271 INFO  [ora.jdbc] (agroal-11) Connection establishment interrupted externally, exiting.
2026-11-30T12:59:00.7332205Z 2026-11-30 09:53:47,272 INFO  [ora.jdbc] (agroal-11) throwing: java.sql.SQLRecoverableException: ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7332702Z https://docs.oracle.com/error-help/db/ora-17002/
2026-11-30T12:59:00.7332946Z 	at oracle.jdbc.driver.T4CConnection.handleLogonIOException(T4CConnection.java:1660)
2026-11-30T12:59:00.7333315Z 	at oracle.jdbc.driver.T4CConnection.handleLogonInterruptedIOException(T4CConnection.java:1521)
2026-11-30T12:59:00.7333590Z 	at oracle.jdbc.driver.T4CConnection.logon(T4CConnection.java:1134)
2026-11-30T12:59:00.7333850Z 	at oracle.jdbc.driver.PhysicalConnection.connect(PhysicalConnection.java:1206)
2026-11-30T12:59:00.7334122Z 	at oracle.jdbc.driver.T4CDriverExtension.getConnection(T4CDriverExtension.java:105)
2026-11-30T12:59:00.7334385Z 	at oracle.jdbc.driver.OracleDriver.connect(OracleDriver.java:886)
2026-11-30T12:59:00.7334626Z 	at oracle.jdbc.driver.OracleDriver.connect(OracleDriver.java:693)
2026-11-30T12:59:00.7334869Z 	at io.agroal.pool.ConnectionFactory.createConnection(ConnectionFactory.java:225)
2026-11-30T12:59:00.7335139Z 	at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:580)
2026-11-30T12:59:00.7335533Z 	at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:561)
2026-11-30T12:59:00.7335795Z 	at java.base/java.util.concurrent.FutureTask.run(FutureTask.java:264)
2026-11-30T12:59:00.7336066Z 	at io.agroal.pool.util.PriorityScheduledExecutor.beforeExecute(PriorityScheduledExecutor.java:75)
2026-11-30T12:59:00.7336363Z 	at java.base/java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1134)
2026-11-30T12:59:00.7336598Z 	at java.base/java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:635)
2026-11-30T12:59:00.7336768Z 	at java.base/java.lang.Thread.run(Thread.java:833)
2026-11-30T12:59:00.7336926Z Caused by: java.io.IOException: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7337168Z 	at oracle.jdbc.driver.T4CConnection.handleLogonIOException(T4CConnection.java:1655)
2026-11-30T12:59:00.7337307Z 	... 14 more
2026-11-30T12:59:00.7337423Z Caused by: java.io.InterruptedIOException: Socket read interrupted
2026-11-30T12:59:00.7337595Z 	at oracle.net.nt.TimeoutSocketChannel.doBlockedRead(TimeoutSocketChannel.java:612)
2026-11-30T12:59:00.7337777Z 	at oracle.net.nt.TimeoutSocketChannel.read(TimeoutSocketChannel.java:536)
2026-11-30T12:59:00.7337949Z 	at oracle.net.ns.NSProtocolNIO.doSocketRead(NSProtocolNIO.java:1224)
2026-11-30T12:59:00.7338112Z 	at oracle.net.ns.NIOPacket.readNIOPacket(NIOPacket.java:436)
2026-11-30T12:59:00.7338279Z 	at oracle.net.ns.NSProtocolNIO.negotiateConnection(NSProtocolNIO.java:216)
2026-11-30T12:59:00.7338440Z 	at oracle.net.ns.NSProtocol.connect(NSProtocol.java:352)
2026-11-30T12:59:00.7338615Z 	at oracle.jdbc.driver.T4CConnection.connectNetworkSessionProtocol(T4CConnection.java:3419)
2026-11-30T12:59:00.7338796Z 	at oracle.jdbc.driver.T4CConnection.logon(T4CConnection.java:1018)
2026-11-30T12:59:00.7338915Z 	... 12 more
2026-11-30T12:59:00.7338963Z 
2026-11-30T12:59:00.7339331Z 2026-11-30 09:53:47,273 INFO  [ora.jdbc] (agroal-11) properties={LOCALE=en_US, DriverVersion=23.5.0.24.07, java.library.path: =/usr/java/packages/lib:/usr/lib64:/lib64:/lib:/usr/lib, java.class.path: =/deployments/quarkus-run.jar, java.version: =17.0.7}. 
2026-11-30T12:59:00.7339701Z 2026-11-30 09:53:48,224 WARN  [io.agr.pool] (agroal-11) Datasource '<default>': ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7339927Z https://docs.oracle.com/error-help/db/ora-17002/
2026-11-30T12:59:00.7340183Z 2026-11-30 09:53:52,271 INFO  [ora.jdbc] (agroal-11) entering args (oracle.jdbc.internal.AbstractConnectionBuilder$1@2893bb35)
2026-11-30T12:59:00.7340413Z 2026-11-30 09:53:52,272 INFO  [ora.jdbc] (agroal-11) traceId=3E2CA23A. 
2026-11-30T12:59:00.7340889Z 2026-11-30 09:53:58,224 INFO  [io.sma.health] (vert.x-eventloop-thread-0) SRHCK01001: Reporting health down status: {"status":"DOWN","checks":[{"name":"Database connections health check","status":"DOWN","data":{"<default>":"Unable to execute the validation check for the default DataSource: Acquisition timeout while waiting for new connection"}}]}
2026-11-30T12:59:00.7341227Z 2026-11-30 09:53:52,273 INFO  [ora.jdbc] (agroal-11) Session Attributes: 
2026-11-30T12:59:00.7341356Z sdu=8192, tdu=2097152
2026-11-30T12:59:00.7341687Z nt: host=cnpexdadvm01-scan8.extra.caixa.gov.br, port=1521, socketOptions={0=YES, 1=NO, 2=0, 38=TLS, 40=false, 11=/deployments/caixa-truststore-acteste-nprd.jks, 17=0, 18=false, 20=true, 23=40, 24=50, 25=0}
2026-11-30T12:59:00.7341878Z     socket=Socket[unconnected]
2026-11-30T12:59:00.7342136Z client profile={oracle.net.encryption_types_client=(), oracle.net.crypto_seed=, oracle.net.authentication_services=(), oracle.net.setFIPSMode=false, oracle.net.kerberos5_mutual_authentication=false, oracle.net.encryption_client=ACCEPTED, oracle.net.crypto_checksum_client=ACCEPTED, oracle.net.crypto_checksum_types_client=()}
2026-11-30T12:59:00.7342864Z connection options=[host=cnpexdadvm01-scan8.extra.caixa.gov.br port=1521 protocol=TCP service_name=ORAD01BC addr=(ADDRESS=(PROTOCOL=TCP)(HOST=cnpexdadvm01-scan8.extra.caixa.gov.br)(PORT=1521)) conn_data=(DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(PORT=1521)(HOST=10.116.101.25)(HOSTNAME=cnpexdadvm01-scan8.extra.caixa.gov.br))(CONNECT_DATA=(CID=(PROGRAM=QuarkusEntryPoint)(HOST=sidcx-backend-quarkus-des-458-xsqxh)(USER=1001))(SERVICE_NAME=ORAD01BC))) done=true]
2026-11-30T12:59:00.7343427Z onBreakReset=false, dataEOF=false, negotiatedOptions=0x0, connected=false
2026-11-30T12:59:00.7343642Z TTIINIT enabled=false, TTC cookie enabled=false
2026-11-30T12:59:00.7343739Z 
2026-11-30T12:59:00.7344003Z 2026-11-30 09:53:52,274 INFO  [ora.jdbc] (agroal-11) traceId=3E2CA23A, anoEnabled=true. 
2026-11-30T12:59:00.7344342Z 2026-11-30 09:53:52,275 FINEST [ora.jdbc] (agroal-11) 365 bytes written to the Socket.
2026-11-30T12:59:00.7344785Z 2026-11-30 09:53:57,271 INFO  [ora.jdbc] (agroal-11) Connection establishment interrupted externally, exiting.
2026-11-30T12:59:00.7345240Z 2026-11-30 09:53:57,272 INFO  [ora.jdbc] (agroal-11) throwing: java.sql.SQLRecoverableException: ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7345577Z https://docs.oracle.com/error-help/db/ora-17002/
2026-11-30T12:59:00.7345814Z 	at oracle.jdbc.driver.T4CConnection.handleLogonIOException(T4CConnection.java:1660)
2026-11-30T12:59:00.7346104Z 	at oracle.jdbc.driver.T4CConnection.handleLogonInterruptedIOException(T4CConnection.java:1521)
2026-11-30T12:59:00.7346371Z 	at oracle.jdbc.driver.T4CConnection.logon(T4CConnection.java:1134)
2026-11-30T12:59:00.7346630Z 	at oracle.jdbc.driver.PhysicalConnection.connect(PhysicalConnection.java:1206)
2026-11-30T12:59:00.7346900Z 	at oracle.jdbc.driver.T4CDriverExtension.getConnection(T4CDriverExtension.java:105)
2026-11-30T12:59:00.7347136Z 	at oracle.jdbc.driver.OracleDriver.connect(OracleDriver.java:886)
2026-11-30T12:59:00.7347295Z 	at oracle.jdbc.driver.OracleDriver.connect(OracleDriver.java:693)
2026-11-30T12:59:00.7347466Z 	at io.agroal.pool.ConnectionFactory.createConnection(ConnectionFactory.java:225)
2026-11-30T12:59:00.7347652Z 	at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:580)
2026-11-30T12:59:00.7347838Z 	at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:561)
2026-11-30T12:59:00.7348010Z 	at java.base/java.util.concurrent.FutureTask.run(FutureTask.java:264)
2026-11-30T12:59:00.7348193Z 	at io.agroal.pool.util.PriorityScheduledExecutor.beforeExecute(PriorityScheduledExecutor.java:75)
2026-11-30T12:59:00.7348391Z 	at java.base/java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1134)
2026-11-30T12:59:00.7348583Z 	at java.base/java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:635)
2026-11-30T12:59:00.7348747Z 	at java.base/java.lang.Thread.run(Thread.java:833)
2026-11-30T12:59:00.7348902Z Caused by: java.io.IOException: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7349072Z 	at oracle.jdbc.driver.T4CConnection.handleLogonIOException(T4CConnection.java:1655)
2026-11-30T12:59:00.7349203Z 	... 14 more
2026-11-30T12:59:00.7349330Z Caused by: java.io.InterruptedIOException: Socket read interrupted
2026-11-30T12:59:00.7349494Z 	at oracle.net.nt.TimeoutSocketChannel.doBlockedRead(TimeoutSocketChannel.java:612)
2026-11-30T12:59:00.7349677Z 	at oracle.net.nt.TimeoutSocketChannel.read(TimeoutSocketChannel.java:536)
2026-11-30T12:59:00.7349849Z 	at oracle.net.ns.NSProtocolNIO.doSocketRead(NSProtocolNIO.java:1224)
2026-11-30T12:59:00.7350010Z 	at oracle.net.ns.NIOPacket.readNIOPacket(NIOPacket.java:436)
2026-11-30T12:59:00.7350179Z 	at oracle.net.ns.NSProtocolNIO.negotiateConnection(NSProtocolNIO.java:216)
2026-11-30T12:59:00.7350340Z 	at oracle.net.ns.NSProtocol.connect(NSProtocol.java:352)
2026-11-30T12:59:00.7350512Z 	at oracle.jdbc.driver.T4CConnection.connectNetworkSessionProtocol(T4CConnection.java:3419)
2026-11-30T12:59:00.7350684Z 	at oracle.jdbc.driver.T4CConnection.logon(T4CConnection.java:1018)
2026-11-30T12:59:00.7350812Z 	... 12 more
2026-11-30T12:59:00.7350930Z 
2026-11-30T12:59:00.7351374Z 2026-11-30 09:53:57,273 INFO  [ora.jdbc] (agroal-11) properties={LOCALE=en_US, DriverVersion=23.5.0.24.07, java.library.path: =/usr/java/packages/lib:/usr/lib64:/lib64:/lib:/usr/lib, java.class.path: =/deployments/quarkus-run.jar, java.version: =17.0.7}. 
2026-11-30T12:59:00.7351892Z 2026-11-30 09:53:58,225 WARN  [io.agr.pool] (agroal-11) Datasource '<default>': ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7352205Z https://docs.oracle.com/error-help/db/ora-17002/
2026-11-30T12:59:00.7352664Z 2026-11-30 09:54:02,271 INFO  [ora.jdbc] (agroal-11) entering args (oracle.jdbc.internal.AbstractConnectionBuilder$1@5b59ea3)
2026-11-30T12:59:00.7353002Z 2026-11-30 09:54:02,272 INFO  [ora.jdbc] (agroal-11) traceId=34129413. 
2026-11-30T12:59:00.7353801Z 2026-11-30 09:54:08,223 INFO  [io.sma.health] (vert.x-eventloop-thread-0) SRHCK01001: Reporting health down status: {"status":"DOWN","checks":[{"name":"Database connections health check","status":"DOWN","data":{"<default>":"Unable to execute the validation check for the default DataSource: Acquisition timeout while waiting for new connection"}}]}
2026-11-30T12:59:00.7354265Z 2026-11-30 09:54:02,273 INFO  [ora.jdbc] (agroal-11) Session Attributes: 
2026-11-30T12:59:00.7354452Z sdu=8192, tdu=2097152
2026-11-30T12:59:00.7354848Z nt: host=cnpexdadvm01-scan8.extra.caixa.gov.br, port=1521, socketOptions={0=YES, 1=NO, 2=0, 38=TLS, 40=false, 11=/deployments/caixa-truststore-acteste-nprd.jks, 17=0, 18=false, 20=true, 23=40, 24=50, 25=0}
2026-11-30T12:59:00.7355047Z     socket=Socket[unconnected]
2026-11-30T12:59:00.7355304Z client profile={oracle.net.encryption_types_client=(), oracle.net.crypto_seed=, oracle.net.authentication_services=(), oracle.net.setFIPSMode=false, oracle.net.kerberos5_mutual_authentication=false, oracle.net.encryption_client=ACCEPTED, oracle.net.crypto_checksum_client=ACCEPTED, oracle.net.crypto_checksum_types_client=()}
2026-11-30T12:59:00.7356022Z connection options=[host=cnpexdadvm01-scan8.extra.caixa.gov.br port=1521 protocol=TCP service_name=ORAD01BC addr=(ADDRESS=(PROTOCOL=TCP)(HOST=cnpexdadvm01-scan8.extra.caixa.gov.br)(PORT=1521)) conn_data=(DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(PORT=1521)(HOST=10.116.101.25)(HOSTNAME=cnpexdadvm01-scan8.extra.caixa.gov.br))(CONNECT_DATA=(CID=(PROGRAM=QuarkusEntryPoint)(HOST=sidcx-backend-quarkus-des-458-xsqxh)(USER=1001))(SERVICE_NAME=ORAD01BC))) done=true]
2026-11-30T12:59:00.7356337Z onBreakReset=false, dataEOF=false, negotiatedOptions=0x0, connected=false
2026-11-30T12:59:00.7356483Z TTIINIT enabled=false, TTC cookie enabled=false
2026-11-30T12:59:00.7356538Z 
2026-11-30T12:59:00.7356736Z 2026-11-30 09:54:02,274 INFO  [ora.jdbc] (agroal-11) traceId=34129413, anoEnabled=true. 
2026-11-30T12:59:00.7356973Z 2026-11-30 09:54:02,275 FINEST [ora.jdbc] (agroal-11) 365 bytes written to the Socket.
2026-11-30T12:59:00.7357233Z 2026-11-30 09:54:07,271 INFO  [ora.jdbc] (agroal-11) Connection establishment interrupted externally, exiting.
2026-11-30T12:59:00.7357562Z 2026-11-30 09:54:07,272 INFO  [ora.jdbc] (agroal-11) throwing: java.sql.SQLRecoverableException: ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7357790Z https://docs.oracle.com/error-help/db/ora-17002/
2026-11-30T12:59:00.7357951Z 	at oracle.jdbc.driver.T4CConnection.handleLogonIOException(T4CConnection.java:1660)
2026-11-30T12:59:00.7358188Z 	at oracle.jdbc.driver.T4CConnection.handleLogonInterruptedIOException(T4CConnection.java:1521)
2026-11-30T12:59:00.7358463Z 	at oracle.jdbc.driver.T4CConnection.logon(T4CConnection.java:1134)
2026-11-30T12:59:00.7358715Z 	at oracle.jdbc.driver.PhysicalConnection.connect(PhysicalConnection.java:1206)
2026-11-30T12:59:00.7358990Z 	at oracle.jdbc.driver.T4CDriverExtension.getConnection(T4CDriverExtension.java:105)
2026-11-30T12:59:00.7359247Z 	at oracle.jdbc.driver.OracleDriver.connect(OracleDriver.java:886)
2026-11-30T12:59:00.7359489Z 	at oracle.jdbc.driver.OracleDriver.connect(OracleDriver.java:693)
2026-11-30T12:59:00.7359825Z 	at io.agroal.pool.ConnectionFactory.createConnection(ConnectionFactory.java:225)
2026-11-30T12:59:00.7360098Z 	at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:580)
2026-11-30T12:59:00.7360375Z 	at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:561)
2026-11-30T12:59:00.7360630Z 	at java.base/java.util.concurrent.FutureTask.run(FutureTask.java:264)
2026-11-30T12:59:00.7360892Z 	at io.agroal.pool.util.PriorityScheduledExecutor.beforeExecute(PriorityScheduledExecutor.java:75)
2026-11-30T12:59:00.7361184Z 	at java.base/java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1134)
2026-11-30T12:59:00.7361479Z 	at java.base/java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:635)
2026-11-30T12:59:00.7361728Z 	at java.base/java.lang.Thread.run(Thread.java:833)
2026-11-30T12:59:00.7361887Z Caused by: java.io.IOException: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7362063Z 	at oracle.jdbc.driver.T4CConnection.handleLogonIOException(T4CConnection.java:1655)
2026-11-30T12:59:00.7362200Z 	... 14 more
2026-11-30T12:59:00.7362324Z Caused by: java.io.InterruptedIOException: Socket read interrupted
2026-11-30T12:59:00.7362548Z 	at oracle.net.nt.TimeoutSocketChannel.doBlockedRead(TimeoutSocketChannel.java:612)
2026-11-30T12:59:00.7362733Z 	at oracle.net.nt.TimeoutSocketChannel.read(TimeoutSocketChannel.java:536)
2026-11-30T12:59:00.7362964Z 	at oracle.net.ns.NSProtocolNIO.doSocketRead(NSProtocolNIO.java:1224)
2026-11-30T12:59:00.7363283Z 	at oracle.net.ns.NIOPacket.readNIOPacket(NIOPacket.java:436)
2026-11-30T12:59:00.7363539Z 	at oracle.net.ns.NSProtocolNIO.negotiateConnection(NSProtocolNIO.java:216)
2026-11-30T12:59:00.7363779Z 	at oracle.net.ns.NSProtocol.connect(NSProtocol.java:352)
2026-11-30T12:59:00.7364037Z 	at oracle.jdbc.driver.T4CConnection.connectNetworkSessionProtocol(T4CConnection.java:3419)
2026-11-30T12:59:00.7364297Z 	at oracle.jdbc.driver.T4CConnection.logon(T4CConnection.java:1018)
2026-11-30T12:59:00.7364486Z 	... 12 more
2026-11-30T12:59:00.7364542Z 
2026-11-30T12:59:00.7365041Z 2026-11-30 09:54:07,273 INFO  [ora.jdbc] (agroal-11) properties={LOCALE=en_US, DriverVersion=23.5.0.24.07, java.library.path: =/usr/java/packages/lib:/usr/lib64:/lib64:/lib:/usr/lib, java.class.path: =/deployments/quarkus-run.jar, java.version: =17.0.7}. 
2026-11-30T12:59:00.7365567Z 2026-11-30 09:54:08,224 WARN  [io.agr.pool] (agroal-11) Datasource '<default>': ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7365882Z https://docs.oracle.com/error-help/db/ora-17002/
2026-11-30T12:59:00.7366207Z 2026-11-30 09:54:07,274 INFO  [ora.jdbc] (agroal-11) entering args (oracle.jdbc.internal.AbstractConnectionBuilder$1@52cbcf73)
2026-11-30T12:59:00.7366449Z 2026-11-30 09:54:07,275 INFO  [ora.jdbc] (agroal-11) traceId=62D33B7F. 
2026-11-30T12:59:00.7366725Z 2026-11-30 09:54:07,276 INFO  [ora.jdbc] (agroal-11) throwing: java.sql.SQLRecoverableException: ORA-17002: I/O error: , Authentication lapse 0 ms.
2026-11-30T12:59:00.7366946Z https://docs.oracle.com/error-help/db/ora-17002/
2026-11-30T12:59:00.7367107Z 	at oracle.jdbc.driver.T4CConnection.handleLogonIOException(T4CConnection.java:1660)
2026-11-30T12:59:00.7367291Z 	at oracle.jdbc.driver.T4CConnection.handleLogonInterruptedIOException(T4CConnection.java:1521)
2026-11-30T12:59:00.7367472Z 	at oracle.jdbc.driver.T4CConnection.logon(T4CConnection.java:1134)
2026-11-30T12:59:00.7367643Z 	at oracle.jdbc.driver.PhysicalConnection.connect(PhysicalConnection.java:1206)
2026-11-30T12:59:00.7367826Z 	at oracle.jdbc.driver.T4CDriverExtension.getConnection(T4CDriverExtension.java:105)
2026-11-30T12:59:00.7368001Z 	at oracle.jdbc.driver.OracleDriver.connect(OracleDriver.java:886)
2026-11-30T12:59:00.7368174Z 	at oracle.jdbc.driver.OracleDriver.connect(OracleDriver.java:693)
2026-11-30T12:59:00.7368345Z 	at io.agroal.pool.ConnectionFactory.createConnection(ConnectionFactory.java:225)
2026-11-30T12:59:00.7368607Z 	at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:580)
2026-11-30T12:59:00.7368795Z 	at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:561)
2026-11-30T12:59:00.7368971Z 	at java.base/java.util.concurrent.FutureTask.run(FutureTask.java:264)
2026-11-30T12:59:00.7369149Z 	at io.agroal.pool.util.PriorityScheduledExecutor.beforeExecute(PriorityScheduledExecutor.java:75)
2026-11-30T12:59:00.7369348Z 	at java.base/java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1134)
2026-11-30T12:59:00.7369545Z 	at java.base/java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:635)
2026-11-30T12:59:00.7369713Z 	at java.base/java.lang.Thread.run(Thread.java:833)
2026-11-30T12:59:00.7369855Z Caused by: java.io.IOException: , Authentication lapse 0 ms.
2026-11-30T12:59:00.7370086Z 	at oracle.jdbc.driver.T4CConnection.handleLogonIOException(T4CConnection.java:1655)
2026-11-30T12:59:00.7370225Z 	... 14 more
2026-11-30T12:59:00.7370339Z Caused by: java.io.InterruptedIOException: 
2026-11-30T12:59:00.7370499Z 	at oracle.net.nt.TcpNTAdapter.handleEstablishSocketException(TcpNTAdapter.java:401)
2026-11-30T12:59:00.7370680Z 	at oracle.net.nt.TcpNTAdapter.establishSocket(TcpNTAdapter.java:346)
2026-11-30T12:59:00.7370838Z 	at oracle.net.nt.TcpNTAdapter.connect(TcpNTAdapter.java:224)
2026-11-30T12:59:00.7370993Z 	at oracle.net.nt.ConnOption.connect(ConnOption.java:332)
2026-11-30T12:59:00.7371158Z 	at oracle.net.nt.ConnStrategy.executeConnOption(ConnStrategy.java:1222)
2026-11-30T12:59:00.7371321Z 	at oracle.net.nt.ConnStrategy.execute(ConnStrategy.java:761)
2026-11-30T12:59:00.7371491Z 	at oracle.net.resolver.AddrResolution.resolveAndExecute(AddrResolution.java:711)
2026-11-30T12:59:00.7371666Z 	at oracle.net.ns.NSProtocol.establishConnection(NSProtocol.java:959)
2026-11-30T12:59:00.7371831Z 	at oracle.net.ns.NSProtocol.connect(NSProtocol.java:328)
2026-11-30T12:59:00.7372006Z 	at oracle.jdbc.driver.T4CConnection.connectNetworkSessionProtocol(T4CConnection.java:3419)
2026-11-30T12:59:00.7372190Z 	at oracle.jdbc.driver.T4CConnection.logon(T4CConnection.java:1018)
2026-11-30T12:59:00.7372308Z 	... 12 more
2026-11-30T12:59:00.7372433Z Caused by: java.io.InterruptedIOException: Socket read interrupted
2026-11-30T12:59:00.7372609Z 	at oracle.net.nt.TimeoutSocketChannel.initializeSocketChannel(TimeoutSocketChannel.java:278)
2026-11-30T12:59:00.7372800Z 	at oracle.net.nt.TimeoutSocketChannel.connect(TimeoutSocketChannel.java:235)
2026-11-30T12:59:00.7372979Z 	at oracle.net.nt.TimeoutSocketChannel.<init>(TimeoutSocketChannel.java:202)
2026-11-30T12:59:00.7373290Z 	at oracle.net.nt.TcpNTAdapter.establishSocket(TcpNTAdapter.java:335)
2026-11-30T12:59:00.7373482Z 	... 21 more
2026-11-30T12:59:00.7373536Z 
2026-11-30T12:59:00.7374023Z 2026-11-30 09:54:07,277 INFO  [ora.jdbc] (agroal-11) properties={LOCALE=en_US, DriverVersion=23.5.0.24.07, java.library.path: =/usr/java/packages/lib:/usr/lib64:/lib64:/lib:/usr/lib, java.class.path: =/deployments/quarkus-run.jar, java.version: =17.0.7}. 
2026-11-30T12:59:00.7374530Z 2026-11-30 09:54:08,231 WARN  [io.agr.pool] (agroal-11) Datasource '<default>': ORA-17002: I/O error: , Authentication lapse 0 ms.
2026-11-30T12:59:00.7374829Z https://docs.oracle.com/error-help/db/ora-17002/
2026-11-30T12:59:00.7375511Z 2026-11-30 09:54:08,232 INFO  [io.sma.health] (vert.x-eventloop-thread-1) SRHCK01001: Reporting health down status: {"status":"DOWN","checks":[{"name":"Database connections health check","status":"DOWN","data":{"<default>":"Unable to execute the validation check for the default DataSource: ORA-17002: I/O error: , Authentication lapse 0 ms.\nhttps://docs.oracle.com/error-help/db/ora-17002/"}}]}
2026-11-30T12:59:00.7376082Z 2026-11-30 09:54:12,271 INFO  [ora.jdbc] (agroal-11) entering args (oracle.jdbc.internal.AbstractConnectionBuilder$1@7d19b661)
2026-11-30T12:59:00.7376418Z 2026-11-30 09:54:12,272 INFO  [ora.jdbc] (agroal-11) traceId=FD82197. 
2026-11-30T12:59:00.7377041Z 2026-11-30 09:54:18,223 INFO  [io.sma.health] (vert.x-eventloop-thread-0) SRHCK01001: Reporting health down status: {"status":"DOWN","checks":[{"name":"Database connections health check","status":"DOWN","data":{"<default>":"Unable to execute the validation check for the default DataSource: Acquisition timeout while waiting for new connection"}}]}
2026-11-30T12:59:00.7377601Z 2026-11-30 09:54:12,273 INFO  [ora.jdbc] (agroal-11) Session Attributes: 
2026-11-30T12:59:00.7377740Z sdu=8192, tdu=2097152
2026-11-30T12:59:00.7378077Z nt: host=cnpexdadvm01-scan8.extra.caixa.gov.br, port=1521, socketOptions={0=YES, 1=NO, 2=0, 38=TLS, 40=false, 11=/deployments/caixa-truststore-acteste-nprd.jks, 17=0, 18=false, 20=true, 23=40, 24=50, 25=0}
2026-11-30T12:59:00.7378268Z     socket=Socket[unconnected]
2026-11-30T12:59:00.7378530Z client profile={oracle.net.encryption_types_client=(), oracle.net.crypto_seed=, oracle.net.authentication_services=(), oracle.net.setFIPSMode=false, oracle.net.kerberos5_mutual_authentication=false, oracle.net.encryption_client=ACCEPTED, oracle.net.crypto_checksum_client=ACCEPTED, oracle.net.crypto_checksum_types_client=()}
2026-11-30T12:59:00.7379345Z connection options=[host=cnpexdadvm01-scan8.extra.caixa.gov.br port=1521 protocol=TCP service_name=ORAD01BC addr=(ADDRESS=(PROTOCOL=TCP)(HOST=cnpexdadvm01-scan8.extra.caixa.gov.br)(PORT=1521)) conn_data=(DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(PORT=1521)(HOST=10.116.101.27)(HOSTNAME=cnpexdadvm01-scan8.extra.caixa.gov.br))(CONNECT_DATA=(CID=(PROGRAM=QuarkusEntryPoint)(HOST=sidcx-backend-quarkus-des-458-xsqxh)(USER=1001))(SERVICE_NAME=ORAD01BC))) done=true]
2026-11-30T12:59:00.7379693Z onBreakReset=false, dataEOF=false, negotiatedOptions=0x0, connected=false
2026-11-30T12:59:00.7379843Z TTIINIT enabled=false, TTC cookie enabled=false
2026-11-30T12:59:00.7379901Z 
2026-11-30T12:59:00.7380187Z 2026-11-30 09:54:12,274 INFO  [ora.jdbc] (agroal-11) traceId=FD82197, anoEnabled=true. 
2026-11-30T12:59:00.7380518Z 2026-11-30 09:54:12,275 FINEST [ora.jdbc] (agroal-11) 365 bytes written to the Socket.
2026-11-30T12:59:00.7380869Z 2026-11-30 09:54:17,271 INFO  [ora.jdbc] (agroal-11) Connection establishment interrupted externally, exiting.
2026-11-30T12:59:00.7381311Z 2026-11-30 09:54:17,272 INFO  [ora.jdbc] (agroal-11) throwing: java.sql.SQLRecoverableException: ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7381553Z https://docs.oracle.com/error-help/db/ora-17002/
2026-11-30T12:59:00.7381714Z 	at oracle.jdbc.driver.T4CConnection.handleLogonIOException(T4CConnection.java:1660)
2026-11-30T12:59:00.7381900Z 	at oracle.jdbc.driver.T4CConnection.handleLogonInterruptedIOException(T4CConnection.java:1521)
2026-11-30T12:59:00.7382095Z 	at oracle.jdbc.driver.T4CConnection.logon(T4CConnection.java:1134)
2026-11-30T12:59:00.7382349Z 	at oracle.jdbc.driver.PhysicalConnection.connect(PhysicalConnection.java:1206)
2026-11-30T12:59:00.7382620Z 	at oracle.jdbc.driver.T4CDriverExtension.getConnection(T4CDriverExtension.java:105)
2026-11-30T12:59:00.7382914Z 	at oracle.jdbc.driver.OracleDriver.connect(OracleDriver.java:886)
2026-11-30T12:59:00.7383426Z 	at oracle.jdbc.driver.OracleDriver.connect(OracleDriver.java:693)
2026-11-30T12:59:00.7383686Z 	at io.agroal.pool.ConnectionFactory.createConnection(ConnectionFactory.java:225)
2026-11-30T12:59:00.7383959Z 	at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:580)
2026-11-30T12:59:00.7384235Z 	at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:561)
2026-11-30T12:59:00.7384498Z 	at java.base/java.util.concurrent.FutureTask.run(FutureTask.java:264)
2026-11-30T12:59:00.7384764Z 	at io.agroal.pool.util.PriorityScheduledExecutor.beforeExecute(PriorityScheduledExecutor.java:75)
2026-11-30T12:59:00.7385051Z 	at java.base/java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1134)
2026-11-30T12:59:00.7385339Z 	at java.base/java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:635)
2026-11-30T12:59:00.7385586Z 	at java.base/java.lang.Thread.run(Thread.java:833)
2026-11-30T12:59:00.7385903Z Caused by: java.io.IOException: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7386154Z 	at oracle.jdbc.driver.T4CConnection.handleLogonIOException(T4CConnection.java:1655)
2026-11-30T12:59:00.7386354Z 	... 14 more
2026-11-30T12:59:00.7386533Z Caused by: java.io.InterruptedIOException: Socket read interrupted
2026-11-30T12:59:00.7386777Z 	at oracle.net.nt.TimeoutSocketChannel.doBlockedRead(TimeoutSocketChannel.java:612)
2026-11-30T12:59:00.7387036Z 	at oracle.net.nt.TimeoutSocketChannel.read(TimeoutSocketChannel.java:536)
2026-11-30T12:59:00.7387212Z 	at oracle.net.ns.NSProtocolNIO.doSocketRead(NSProtocolNIO.java:1224)
2026-11-30T12:59:00.7387365Z 	at oracle.net.ns.NIOPacket.readNIOPacket(NIOPacket.java:436)
2026-11-30T12:59:00.7387602Z 	at oracle.net.ns.NSProtocolNIO.negotiateConnection(NSProtocolNIO.java:216)
2026-11-30T12:59:00.7387766Z 	at oracle.net.ns.NSProtocol.connect(NSProtocol.java:352)
2026-11-30T12:59:00.7387943Z 	at oracle.jdbc.driver.T4CConnection.connectNetworkSessionProtocol(T4CConnection.java:3419)
2026-11-30T12:59:00.7388123Z 	at oracle.jdbc.driver.T4CConnection.logon(T4CConnection.java:1018)
2026-11-30T12:59:00.7388250Z 	... 12 more
2026-11-30T12:59:00.7388289Z 
2026-11-30T12:59:00.7388669Z 2026-11-30 09:54:17,273 INFO  [ora.jdbc] (agroal-11) properties={LOCALE=en_US, DriverVersion=23.5.0.24.07, java.library.path: =/usr/java/packages/lib:/usr/lib64:/lib64:/lib:/usr/lib, java.class.path: =/deployments/quarkus-run.jar, java.version: =17.0.7}. 
2026-11-30T12:59:00.7389125Z 2026-11-30 09:54:18,224 WARN  [io.agr.pool] (agroal-11) Datasource '<default>': ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7389434Z https://docs.oracle.com/error-help/db/ora-17002/
2026-11-30T12:59:00.7389689Z 2026-11-30 09:54:22,271 INFO  [ora.jdbc] (agroal-11) entering args (oracle.jdbc.internal.AbstractConnectionBuilder$1@44329b2f)
2026-11-30T12:59:00.7389928Z 2026-11-30 09:54:22,272 INFO  [ora.jdbc] (agroal-11) traceId=9BCD5A8. 
2026-11-30T12:59:00.7390409Z 2026-11-30 09:54:28,223 INFO  [io.sma.health] (vert.x-eventloop-thread-0) SRHCK01001: Reporting health down status: {"status":"DOWN","checks":[{"name":"Database connections health check","status":"DOWN","data":{"<default>":"Unable to execute the validation check for the default DataSource: Acquisition timeout while waiting for new connection"}}]}
2026-11-30T12:59:00.7390742Z 2026-11-30 09:54:22,273 INFO  [ora.jdbc] (agroal-11) Session Attributes: 
2026-11-30T12:59:00.7390870Z sdu=8192, tdu=2097152
2026-11-30T12:59:00.7391190Z nt: host=cnpexdadvm01-scan8.extra.caixa.gov.br, port=1521, socketOptions={0=YES, 1=NO, 2=0, 38=TLS, 40=false, 11=/deployments/caixa-truststore-acteste-nprd.jks, 17=0, 18=false, 20=true, 23=40, 24=50, 25=0}
2026-11-30T12:59:00.7391379Z     socket=Socket[unconnected]
2026-11-30T12:59:00.7391641Z client profile={oracle.net.encryption_types_client=(), oracle.net.crypto_seed=, oracle.net.authentication_services=(), oracle.net.setFIPSMode=false, oracle.net.kerberos5_mutual_authentication=false, oracle.net.encryption_client=ACCEPTED, oracle.net.crypto_checksum_client=ACCEPTED, oracle.net.crypto_checksum_types_client=()}
2026-11-30T12:59:00.7392415Z connection options=[host=cnpexdadvm01-scan8.extra.caixa.gov.br port=1521 protocol=TCP service_name=ORAD01BC addr=(ADDRESS=(PROTOCOL=TCP)(HOST=cnpexdadvm01-scan8.extra.caixa.gov.br)(PORT=1521)) conn_data=(DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(PORT=1521)(HOST=10.116.101.27)(HOSTNAME=cnpexdadvm01-scan8.extra.caixa.gov.br))(CONNECT_DATA=(CID=(PROGRAM=QuarkusEntryPoint)(HOST=sidcx-backend-quarkus-des-458-xsqxh)(USER=1001))(SERVICE_NAME=ORAD01BC))) done=true]
2026-11-30T12:59:00.7392769Z onBreakReset=false, dataEOF=false, negotiatedOptions=0x0, connected=false
2026-11-30T12:59:00.7392914Z TTIINIT enabled=false, TTC cookie enabled=false
2026-11-30T12:59:00.7392975Z 
2026-11-30T12:59:00.7393290Z 2026-11-30 09:54:22,274 INFO  [ora.jdbc] (agroal-11) traceId=9BCD5A8, anoEnabled=true. 
2026-11-30T12:59:00.7393640Z 2026-11-30 09:54:22,275 FINEST [ora.jdbc] (agroal-11) 365 bytes written to the Socket.
2026-11-30T12:59:00.7393901Z 2026-11-30 09:54:27,271 INFO  [ora.jdbc] (agroal-11) Connection establishment interrupted externally, exiting.
2026-11-30T12:59:00.7394232Z 2026-11-30 09:54:27,272 INFO  [ora.jdbc] (agroal-11) throwing: java.sql.SQLRecoverableException: ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7394463Z https://docs.oracle.com/error-help/db/ora-17002/
2026-11-30T12:59:00.7394617Z 	at oracle.jdbc.driver.T4CConnection.handleLogonIOException(T4CConnection.java:1660)
2026-11-30T12:59:00.7394812Z 	at oracle.jdbc.driver.T4CConnection.handleLogonInterruptedIOException(T4CConnection.java:1521)
2026-11-30T12:59:00.7394997Z 	at oracle.jdbc.driver.T4CConnection.logon(T4CConnection.java:1134)
2026-11-30T12:59:00.7395239Z 	at oracle.jdbc.driver.PhysicalConnection.connect(PhysicalConnection.java:1206)
2026-11-30T12:59:00.7395426Z 	at oracle.jdbc.driver.T4CDriverExtension.getConnection(T4CDriverExtension.java:105)
2026-11-30T12:59:00.7395609Z 	at oracle.jdbc.driver.OracleDriver.connect(OracleDriver.java:886)
2026-11-30T12:59:00.7395778Z 	at oracle.jdbc.driver.OracleDriver.connect(OracleDriver.java:693)
2026-11-30T12:59:00.7395956Z 	at io.agroal.pool.ConnectionFactory.createConnection(ConnectionFactory.java:225)
2026-11-30T12:59:00.7396155Z 	at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:580)
2026-11-30T12:59:00.7396433Z 	at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:561)
2026-11-30T12:59:00.7396677Z 	at java.base/java.util.concurrent.FutureTask.run(FutureTask.java:264)
2026-11-30T12:59:00.7396954Z 	at io.agroal.pool.util.PriorityScheduledExecutor.beforeExecute(PriorityScheduledExecutor.java:75)
2026-11-30T12:59:00.7397254Z 	at java.base/java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1134)
2026-11-30T12:59:00.7397543Z 	at java.base/java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:635)
2026-11-30T12:59:00.7397798Z 	at java.base/java.lang.Thread.run(Thread.java:833)
2026-11-30T12:59:00.7398026Z Caused by: java.io.IOException: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7398287Z 	at oracle.jdbc.driver.T4CConnection.handleLogonIOException(T4CConnection.java:1655)
2026-11-30T12:59:00.7398489Z 	... 14 more
2026-11-30T12:59:00.7398683Z Caused by: java.io.InterruptedIOException: Socket read interrupted
2026-11-30T12:59:00.7398933Z 	at oracle.net.nt.TimeoutSocketChannel.doBlockedRead(TimeoutSocketChannel.java:612)
2026-11-30T12:59:00.7399214Z 	at oracle.net.nt.TimeoutSocketChannel.read(TimeoutSocketChannel.java:536)
2026-11-30T12:59:00.7399475Z 	at oracle.net.ns.NSProtocolNIO.doSocketRead(NSProtocolNIO.java:1224)
2026-11-30T12:59:00.7399709Z 	at oracle.net.ns.NIOPacket.readNIOPacket(NIOPacket.java:436)
2026-11-30T12:59:00.7399949Z 	at oracle.net.ns.NSProtocolNIO.negotiateConnection(NSProtocolNIO.java:216)
2026-11-30T12:59:00.7400189Z 	at oracle.net.ns.NSProtocol.connect(NSProtocol.java:352)
2026-11-30T12:59:00.7400448Z 	at oracle.jdbc.driver.T4CConnection.connectNetworkSessionProtocol(T4CConnection.java:3419)
2026-11-30T12:59:00.7400716Z 	at oracle.jdbc.driver.T4CConnection.logon(T4CConnection.java:1018)
2026-11-30T12:59:00.7400907Z 	... 12 more
2026-11-30T12:59:00.7400963Z 
2026-11-30T12:59:00.7401460Z 2026-11-30 09:54:27,273 INFO  [ora.jdbc] (agroal-11) properties={LOCALE=en_US, DriverVersion=23.5.0.24.07, java.library.path: =/usr/java/packages/lib:/usr/lib64:/lib64:/lib:/usr/lib, java.class.path: =/deployments/quarkus-run.jar, java.version: =17.0.7}. 
2026-11-30T12:59:00.7401973Z 2026-11-30 09:54:28,224 WARN  [io.agr.pool] (agroal-11) Datasource '<default>': ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7402300Z https://docs.oracle.com/error-help/db/ora-17002/
2026-11-30T12:59:00.7402563Z 2026-11-30 09:54:32,271 INFO  [ora.jdbc] (agroal-11) entering args (oracle.jdbc.internal.AbstractConnectionBuilder$1@17d4e70f)
2026-11-30T12:59:00.7403341Z 2026-11-30 09:54:38,223 INFO  [io.sma.health] (vert.x-eventloop-thread-1) SRHCK01001: Reporting health down status: {"status":"DOWN","checks":[{"name":"Database connections health check","status":"DOWN","data":{"<default>":"Unable to execute the validation check for the default DataSource: Acquisition timeout while waiting for new connection"}}]}
2026-11-30T12:59:00.7403688Z 2026-11-30 09:54:32,272 INFO  [ora.jdbc] (agroal-11) traceId=1B108D79. 
2026-11-30T12:59:00.7403906Z 2026-11-30 09:54:32,273 INFO  [ora.jdbc] (agroal-11) Session Attributes: 
2026-11-30T12:59:00.7404032Z sdu=8192, tdu=2097152
2026-11-30T12:59:00.7404357Z nt: host=cnpexdadvm01-scan8.extra.caixa.gov.br, port=1521, socketOptions={0=YES, 1=NO, 2=0, 38=TLS, 40=false, 11=/deployments/caixa-truststore-acteste-nprd.jks, 17=0, 18=false, 20=true, 23=40, 24=50, 25=0}
2026-11-30T12:59:00.7404616Z     socket=Socket[unconnected]
2026-11-30T12:59:00.7404873Z client profile={oracle.net.encryption_types_client=(), oracle.net.crypto_seed=, oracle.net.authentication_services=(), oracle.net.setFIPSMode=false, oracle.net.kerberos5_mutual_authentication=false, oracle.net.encryption_client=ACCEPTED, oracle.net.crypto_checksum_client=ACCEPTED, oracle.net.crypto_checksum_types_client=()}
2026-11-30T12:59:00.7405670Z connection options=[host=cnpexdadvm01-scan8.extra.caixa.gov.br port=1521 protocol=TCP service_name=ORAD01BC addr=(ADDRESS=(PROTOCOL=TCP)(HOST=cnpexdadvm01-scan8.extra.caixa.gov.br)(PORT=1521)) conn_data=(DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(PORT=1521)(HOST=10.116.101.27)(HOSTNAME=cnpexdadvm01-scan8.extra.caixa.gov.br))(CONNECT_DATA=(CID=(PROGRAM=QuarkusEntryPoint)(HOST=sidcx-backend-quarkus-des-458-xsqxh)(USER=1001))(SERVICE_NAME=ORAD01BC))) done=true]
2026-11-30T12:59:00.7406027Z onBreakReset=false, dataEOF=false, negotiatedOptions=0x0, connected=false
2026-11-30T12:59:00.7406173Z TTIINIT enabled=false, TTC cookie enabled=false
2026-11-30T12:59:00.7406230Z 
2026-11-30T12:59:00.7406431Z 2026-11-30 09:54:32,274 INFO  [ora.jdbc] (agroal-11) traceId=1B108D79, anoEnabled=true. 
2026-11-30T12:59:00.7406668Z 2026-11-30 09:54:32,275 FINEST [ora.jdbc] (agroal-11) 365 bytes written to the Socket.
2026-11-30T12:59:00.7406924Z 2026-11-30 09:54:37,272 INFO  [ora.jdbc] (agroal-11) Connection establishment interrupted externally, exiting.
2026-11-30T12:59:00.7407251Z 2026-11-30 09:54:37,273 INFO  [ora.jdbc] (agroal-11) throwing: java.sql.SQLRecoverableException: ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7407473Z https://docs.oracle.com/error-help/db/ora-17002/
2026-11-30T12:59:00.7407633Z 	at oracle.jdbc.driver.T4CConnection.handleLogonIOException(T4CConnection.java:1660)
2026-11-30T12:59:00.7407844Z 	at oracle.jdbc.driver.T4CConnection.handleLogonInterruptedIOException(T4CConnection.java:1521)
2026-11-30T12:59:00.7408026Z 	at oracle.jdbc.driver.T4CConnection.logon(T4CConnection.java:1134)
2026-11-30T12:59:00.7408199Z 	at oracle.jdbc.driver.PhysicalConnection.connect(PhysicalConnection.java:1206)
2026-11-30T12:59:00.7408380Z 	at oracle.jdbc.driver.T4CDriverExtension.getConnection(T4CDriverExtension.java:105)
2026-11-30T12:59:00.7408555Z 	at oracle.jdbc.driver.OracleDriver.connect(OracleDriver.java:886)
2026-11-30T12:59:00.7408720Z 	at oracle.jdbc.driver.OracleDriver.connect(OracleDriver.java:693)
2026-11-30T12:59:00.7408888Z 	at io.agroal.pool.ConnectionFactory.createConnection(ConnectionFactory.java:225)
2026-11-30T12:59:00.7409071Z 	at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:580)
2026-11-30T12:59:00.7409303Z 	at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:561)
2026-11-30T12:59:00.7409565Z 	at java.base/java.util.concurrent.FutureTask.run(FutureTask.java:264)
2026-11-30T12:59:00.7409837Z 	at io.agroal.pool.util.PriorityScheduledExecutor.beforeExecute(PriorityScheduledExecutor.java:75)
2026-11-30T12:59:00.7410133Z 	at java.base/java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1134)
2026-11-30T12:59:00.7410509Z 	at java.base/java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:635)
2026-11-30T12:59:00.7410762Z 	at java.base/java.lang.Thread.run(Thread.java:833)
2026-11-30T12:59:00.7410991Z Caused by: java.io.IOException: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7411246Z 	at oracle.jdbc.driver.T4CConnection.handleLogonIOException(T4CConnection.java:1655)
2026-11-30T12:59:00.7411445Z 	... 14 more
2026-11-30T12:59:00.7411629Z Caused by: java.io.InterruptedIOException: Socket read interrupted
2026-11-30T12:59:00.7411882Z 	at oracle.net.nt.TimeoutSocketChannel.doBlockedRead(TimeoutSocketChannel.java:612)
2026-11-30T12:59:00.7412155Z 	at oracle.net.nt.TimeoutSocketChannel.read(TimeoutSocketChannel.java:536)
2026-11-30T12:59:00.7412418Z 	at oracle.net.ns.NSProtocolNIO.doSocketRead(NSProtocolNIO.java:1224)
2026-11-30T12:59:00.7412740Z 	at oracle.net.ns.NIOPacket.readNIOPacket(NIOPacket.java:436)
2026-11-30T12:59:00.7412984Z 	at oracle.net.ns.NSProtocolNIO.negotiateConnection(NSProtocolNIO.java:216)
2026-11-30T12:59:00.7413318Z 	at oracle.net.ns.NSProtocol.connect(NSProtocol.java:352)
2026-11-30T12:59:00.7413579Z 	at oracle.jdbc.driver.T4CConnection.connectNetworkSessionProtocol(T4CConnection.java:3419)
2026-11-30T12:59:00.7413845Z 	at oracle.jdbc.driver.T4CConnection.logon(T4CConnection.java:1018)
2026-11-30T12:59:00.7414039Z 	... 12 more
2026-11-30T12:59:00.7414095Z 
2026-11-30T12:59:00.7414601Z 2026-11-30 09:54:37,274 INFO  [ora.jdbc] (agroal-11) properties={LOCALE=en_US, DriverVersion=23.5.0.24.07, java.library.path: =/usr/java/packages/lib:/usr/lib64:/lib64:/lib:/usr/lib, java.class.path: =/deployments/quarkus-run.jar, java.version: =17.0.7}. 
2026-11-30T12:59:00.7414987Z 2026-11-30 09:54:38,225 WARN  [io.agr.pool] (agroal-11) Datasource '<default>': ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7415216Z https://docs.oracle.com/error-help/db/ora-17002/
2026-11-30T12:59:00.7415474Z 2026-11-30 09:54:42,271 INFO  [ora.jdbc] (agroal-11) entering args (oracle.jdbc.internal.AbstractConnectionBuilder$1@7379edc9)
2026-11-30T12:59:00.7415721Z 2026-11-30 09:54:42,272 INFO  [ora.jdbc] (agroal-11) traceId=38734017. 
2026-11-30T12:59:00.7415971Z 2026-11-30 09:54:42,273 INFO  [ora.jdbc] (agroal-11) Session Attributes: 
2026-11-30T12:59:00.7416149Z sdu=8192, tdu=2097152
2026-11-30T12:59:00.7416596Z nt: host=cnpexdadvm01-scan8.extra.caixa.gov.br, port=1521, socketOptions={0=YES, 1=NO, 2=0, 38=TLS, 40=false, 11=/deployments/caixa-truststore-acteste-nprd.jks, 17=0, 18=false, 20=true, 23=40, 24=50, 25=0}
2026-11-30T12:59:00.7416876Z     socket=Socket[unconnected]
2026-11-30T12:59:00.7417260Z client profile={oracle.net.encryption_types_client=(), oracle.net.crypto_seed=, oracle.net.authentication_services=(), oracle.net.setFIPSMode=false, oracle.net.kerberos5_mutual_authentication=false, oracle.net.encryption_client=ACCEPTED, oracle.net.crypto_checksum_client=ACCEPTED, oracle.net.crypto_checksum_types_client=()}
2026-11-30T12:59:00.7418239Z connection options=[host=cnpexdadvm01-scan8.extra.caixa.gov.br port=1521 protocol=TCP service_name=ORAD01BC addr=(ADDRESS=(PROTOCOL=TCP)(HOST=cnpexdadvm01-scan8.extra.caixa.gov.br)(PORT=1521)) conn_data=(DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(PORT=1521)(HOST=10.116.101.27)(HOSTNAME=cnpexdadvm01-scan8.extra.caixa.gov.br))(CONNECT_DATA=(CID=(PROGRAM=QuarkusEntryPoint)(HOST=sidcx-backend-quarkus-des-458-xsqxh)(USER=1001))(SERVICE_NAME=ORAD01BC))) done=true]
2026-11-30T12:59:00.7418733Z onBreakReset=false, dataEOF=false, negotiatedOptions=0x0, connected=false
2026-11-30T12:59:00.7418949Z TTIINIT enabled=false, TTC cookie enabled=false
2026-11-30T12:59:00.7419045Z 
2026-11-30T12:59:00.7419504Z 2026-11-30 09:54:48,223 INFO  [io.sma.health] (vert.x-eventloop-thread-0) SRHCK01001: Reporting health down status: {"status":"DOWN","checks":[{"name":"Database connections health check","status":"DOWN","data":{"<default>":"Unable to execute the validation check for the default DataSource: Acquisition timeout while waiting for new connection"}}]}
2026-11-30T12:59:00.7419972Z 2026-11-30 09:54:42,274 INFO  [ora.jdbc] (agroal-11) traceId=38734017, anoEnabled=true. 
2026-11-30T12:59:00.7420209Z 2026-11-30 09:54:42,275 FINEST [ora.jdbc] (agroal-11) 365 bytes written to the Socket.
2026-11-30T12:59:00.7420504Z 2026-11-30 09:54:47,271 INFO  [ora.jdbc] (agroal-11) Connection establishment interrupted externally, exiting.
2026-11-30T12:59:00.7420950Z 2026-11-30 09:54:47,272 INFO  [ora.jdbc] (agroal-11) throwing: java.sql.SQLRecoverableException: ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7421286Z https://docs.oracle.com/error-help/db/ora-17002/
2026-11-30T12:59:00.7421524Z 	at oracle.jdbc.driver.T4CConnection.handleLogonIOException(T4CConnection.java:1660)
2026-11-30T12:59:00.7421886Z 	at oracle.jdbc.driver.T4CConnection.handleLogonInterruptedIOException(T4CConnection.java:1521)
2026-11-30T12:59:00.7422156Z 	at oracle.jdbc.driver.T4CConnection.logon(T4CConnection.java:1134)
2026-11-30T12:59:00.7422416Z 	at oracle.jdbc.driver.PhysicalConnection.connect(PhysicalConnection.java:1206)
2026-11-30T12:59:00.7422685Z 	at oracle.jdbc.driver.T4CDriverExtension.getConnection(T4CDriverExtension.java:105)
2026-11-30T12:59:00.7422947Z 	at oracle.jdbc.driver.OracleDriver.connect(OracleDriver.java:886)
2026-11-30T12:59:00.7423267Z 	at oracle.jdbc.driver.OracleDriver.connect(OracleDriver.java:693)
2026-11-30T12:59:00.7423524Z 	at io.agroal.pool.ConnectionFactory.createConnection(ConnectionFactory.java:225)
2026-11-30T12:59:00.7423793Z 	at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:580)
2026-11-30T12:59:00.7424001Z 	at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:561)
2026-11-30T12:59:00.7424177Z 	at java.base/java.util.concurrent.FutureTask.run(FutureTask.java:264)
2026-11-30T12:59:00.7424396Z 	at io.agroal.pool.util.PriorityScheduledExecutor.beforeExecute(PriorityScheduledExecutor.java:75)
2026-11-30T12:59:00.7424686Z 	at java.base/java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1134)
2026-11-30T12:59:00.7424981Z 	at java.base/java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:635)
2026-11-30T12:59:00.7425236Z 	at java.base/java.lang.Thread.run(Thread.java:833)
2026-11-30T12:59:00.7425465Z Caused by: java.io.IOException: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7425727Z 	at oracle.jdbc.driver.T4CConnection.handleLogonIOException(T4CConnection.java:1655)
2026-11-30T12:59:00.7425932Z 	... 14 more
2026-11-30T12:59:00.7426112Z Caused by: java.io.InterruptedIOException: Socket read interrupted
2026-11-30T12:59:00.7426347Z 	at oracle.net.nt.TimeoutSocketChannel.doBlockedRead(TimeoutSocketChannel.java:612)
2026-11-30T12:59:00.7426612Z 	at oracle.net.nt.TimeoutSocketChannel.read(TimeoutSocketChannel.java:536)
2026-11-30T12:59:00.7426871Z 	at oracle.net.ns.NSProtocolNIO.doSocketRead(NSProtocolNIO.java:1224)
2026-11-30T12:59:00.7427108Z 	at oracle.net.ns.NIOPacket.readNIOPacket(NIOPacket.java:436)
2026-11-30T12:59:00.7427358Z 	at oracle.net.ns.NSProtocolNIO.negotiateConnection(NSProtocolNIO.java:216)
2026-11-30T12:59:00.7427597Z 	at oracle.net.ns.NSProtocol.connect(NSProtocol.java:352)
2026-11-30T12:59:00.7427864Z 	at oracle.jdbc.driver.T4CConnection.connectNetworkSessionProtocol(T4CConnection.java:3419)
2026-11-30T12:59:00.7428053Z 	at oracle.jdbc.driver.T4CConnection.logon(T4CConnection.java:1018)
2026-11-30T12:59:00.7428181Z 	... 12 more
2026-11-30T12:59:00.7428220Z 
2026-11-30T12:59:00.7428595Z 2026-11-30 09:54:47,273 INFO  [ora.jdbc] (agroal-11) properties={LOCALE=en_US, DriverVersion=23.5.0.24.07, java.library.path: =/usr/java/packages/lib:/usr/lib64:/lib64:/lib:/usr/lib, java.class.path: =/deployments/quarkus-run.jar, java.version: =17.0.7}. 
2026-11-30T12:59:00.7428978Z 2026-11-30 09:54:48,224 WARN  [io.agr.pool] (agroal-11) Datasource '<default>': ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7429204Z https://docs.oracle.com/error-help/db/ora-17002/
2026-11-30T12:59:00.7429595Z 2026-11-30 09:54:52,271 INFO  [ora.jdbc] (agroal-11) entering args (oracle.jdbc.internal.AbstractConnectionBuilder$1@795da3e4)
2026-11-30T12:59:00.7429925Z 2026-11-30 09:54:52,272 INFO  [ora.jdbc] (agroal-11) traceId=5A294272. 
2026-11-30T12:59:00.7430553Z 2026-11-30 09:54:58,223 INFO  [io.sma.health] (vert.x-eventloop-thread-0) SRHCK01001: Reporting health down status: {"status":"DOWN","checks":[{"name":"Database connections health check","status":"DOWN","data":{"<default>":"Unable to execute the validation check for the default DataSource: Acquisition timeout while waiting for new connection"}}]}
2026-11-30T12:59:00.7431032Z 2026-11-30 09:54:52,273 INFO  [ora.jdbc] (agroal-11) Session Attributes: 
2026-11-30T12:59:00.7431212Z sdu=8192, tdu=2097152
2026-11-30T12:59:00.7431735Z nt: host=cnpexdadvm01-scan8.extra.caixa.gov.br, port=1521, socketOptions={0=YES, 1=NO, 2=0, 38=TLS, 40=false, 11=/deployments/caixa-truststore-acteste-nprd.jks, 17=0, 18=false, 20=true, 23=40, 24=50, 25=0}
2026-11-30T12:59:00.7432018Z     socket=Socket[unconnected]
2026-11-30T12:59:00.7432462Z client profile={oracle.net.encryption_types_client=(), oracle.net.crypto_seed=, oracle.net.authentication_services=(), oracle.net.setFIPSMode=false, oracle.net.kerberos5_mutual_authentication=false, oracle.net.encryption_client=ACCEPTED, oracle.net.crypto_checksum_client=ACCEPTED, oracle.net.crypto_checksum_types_client=()}
2026-11-30T12:59:00.7433354Z connection options=[host=cnpexdadvm01-scan8.extra.caixa.gov.br port=1521 protocol=TCP service_name=ORAD01BC addr=(ADDRESS=(PROTOCOL=TCP)(HOST=cnpexdadvm01-scan8.extra.caixa.gov.br)(PORT=1521)) conn_data=(DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(PORT=1521)(HOST=10.116.101.27)(HOSTNAME=cnpexdadvm01-scan8.extra.caixa.gov.br))(CONNECT_DATA=(CID=(PROGRAM=QuarkusEntryPoint)(HOST=sidcx-backend-quarkus-des-458-xsqxh)(USER=1001))(SERVICE_NAME=ORAD01BC))) done=true]
2026-11-30T12:59:00.7433713Z onBreakReset=false, dataEOF=false, negotiatedOptions=0x0, connected=false
2026-11-30T12:59:00.7433862Z TTIINIT enabled=false, TTC cookie enabled=false
2026-11-30T12:59:00.7433928Z 
2026-11-30T12:59:00.7434128Z 2026-11-30 09:54:52,274 INFO  [ora.jdbc] (agroal-11) traceId=5A294272, anoEnabled=true. 
2026-11-30T12:59:00.7434354Z 2026-11-30 09:54:52,275 FINEST [ora.jdbc] (agroal-11) 365 bytes written to the Socket.
2026-11-30T12:59:00.7434613Z 2026-11-30 09:54:57,271 INFO  [ora.jdbc] (agroal-11) Connection establishment interrupted externally, exiting.
2026-11-30T12:59:00.7434939Z 2026-11-30 09:54:57,272 INFO  [ora.jdbc] (agroal-11) throwing: java.sql.SQLRecoverableException: ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7435167Z https://docs.oracle.com/error-help/db/ora-17002/
2026-11-30T12:59:00.7435326Z 	at oracle.jdbc.driver.T4CConnection.handleLogonIOException(T4CConnection.java:1660)
2026-11-30T12:59:00.7435523Z 	at oracle.jdbc.driver.T4CConnection.handleLogonInterruptedIOException(T4CConnection.java:1521)
2026-11-30T12:59:00.7435708Z 	at oracle.jdbc.driver.T4CConnection.logon(T4CConnection.java:1134)
2026-11-30T12:59:00.7435882Z 	at oracle.jdbc.driver.PhysicalConnection.connect(PhysicalConnection.java:1206)
2026-11-30T12:59:00.7436063Z 	at oracle.jdbc.driver.T4CDriverExtension.getConnection(T4CDriverExtension.java:105)
2026-11-30T12:59:00.7436238Z 	at oracle.jdbc.driver.OracleDriver.connect(OracleDriver.java:886)
2026-11-30T12:59:00.7436399Z 	at oracle.jdbc.driver.OracleDriver.connect(OracleDriver.java:693)
2026-11-30T12:59:00.7436561Z 	at io.agroal.pool.ConnectionFactory.createConnection(ConnectionFactory.java:225)
2026-11-30T12:59:00.7436744Z 	at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:580)
2026-11-30T12:59:00.7436929Z 	at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:561)
2026-11-30T12:59:00.7437163Z 	at java.base/java.util.concurrent.FutureTask.run(FutureTask.java:264)
2026-11-30T12:59:00.7437429Z 	at io.agroal.pool.util.PriorityScheduledExecutor.beforeExecute(PriorityScheduledExecutor.java:75)
2026-11-30T12:59:00.7437801Z 	at java.base/java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1134)
2026-11-30T12:59:00.7438091Z 	at java.base/java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:635)
2026-11-30T12:59:00.7438341Z 	at java.base/java.lang.Thread.run(Thread.java:833)
2026-11-30T12:59:00.7438569Z Caused by: java.io.IOException: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7438825Z 	at oracle.jdbc.driver.T4CConnection.handleLogonIOException(T4CConnection.java:1655)
2026-11-30T12:59:00.7439024Z 	... 14 more
2026-11-30T12:59:00.7439195Z Caused by: java.io.InterruptedIOException: Socket read interrupted
2026-11-30T12:59:00.7439440Z 	at oracle.net.nt.TimeoutSocketChannel.doBlockedRead(TimeoutSocketChannel.java:612)
2026-11-30T12:59:00.7439785Z 	at oracle.net.nt.TimeoutSocketChannel.read(TimeoutSocketChannel.java:536)
2026-11-30T12:59:00.7440039Z 	at oracle.net.ns.NSProtocolNIO.doSocketRead(NSProtocolNIO.java:1224)
2026-11-30T12:59:00.7440288Z 	at oracle.net.ns.NIOPacket.readNIOPacket(NIOPacket.java:436)
2026-11-30T12:59:00.7440539Z 	at oracle.net.ns.NSProtocolNIO.negotiateConnection(NSProtocolNIO.java:216)
2026-11-30T12:59:00.7440784Z 	at oracle.net.ns.NSProtocol.connect(NSProtocol.java:352)
2026-11-30T12:59:00.7441043Z 	at oracle.jdbc.driver.T4CConnection.connectNetworkSessionProtocol(T4CConnection.java:3419)
2026-11-30T12:59:00.7441306Z 	at oracle.jdbc.driver.T4CConnection.logon(T4CConnection.java:1018)
2026-11-30T12:59:00.7441488Z 	... 12 more
2026-11-30T12:59:00.7441554Z 
2026-11-30T12:59:00.7442047Z 2026-11-30 09:54:57,273 INFO  [ora.jdbc] (agroal-11) properties={LOCALE=en_US, DriverVersion=23.5.0.24.07, java.library.path: =/usr/java/packages/lib:/usr/lib64:/lib64:/lib:/usr/lib, java.class.path: =/deployments/quarkus-run.jar, java.version: =17.0.7}. 
2026-11-30T12:59:00.7442568Z 2026-11-30 09:54:58,224 WARN  [io.agr.pool] (agroal-11) Datasource '<default>': ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7442881Z https://docs.oracle.com/error-help/db/ora-17002/
2026-11-30T12:59:00.7443232Z 2026-11-30 09:55:02,271 INFO  [ora.jdbc] (agroal-11) entering args (oracle.jdbc.internal.AbstractConnectionBuilder$1@35a9d1a2)
2026-11-30T12:59:00.7443486Z 2026-11-30 09:55:02,272 INFO  [ora.jdbc] (agroal-11) traceId=119907F1. 
2026-11-30T12:59:00.7443701Z 2026-11-30 09:55:02,273 INFO  [ora.jdbc] (agroal-11) Session Attributes: 
2026-11-30T12:59:00.7443829Z sdu=8192, tdu=2097152
2026-11-30T12:59:00.7444155Z nt: host=cnpexdadvm01-scan8.extra.caixa.gov.br, port=1521, socketOptions={0=YES, 1=NO, 2=0, 38=TLS, 40=false, 11=/deployments/caixa-truststore-acteste-nprd.jks, 17=0, 18=false, 20=true, 23=40, 24=50, 25=0}
2026-11-30T12:59:00.7444347Z     socket=Socket[unconnected]
2026-11-30T12:59:00.7444607Z client profile={oracle.net.encryption_types_client=(), oracle.net.crypto_seed=, oracle.net.authentication_services=(), oracle.net.setFIPSMode=false, oracle.net.kerberos5_mutual_authentication=false, oracle.net.encryption_client=ACCEPTED, oracle.net.crypto_checksum_client=ACCEPTED, oracle.net.crypto_checksum_types_client=()}
2026-11-30T12:59:00.7445351Z connection options=[host=cnpexdadvm01-scan8.extra.caixa.gov.br port=1521 protocol=TCP service_name=ORAD01BC addr=(ADDRESS=(PROTOCOL=TCP)(HOST=cnpexdadvm01-scan8.extra.caixa.gov.br)(PORT=1521)) conn_data=(DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(PORT=1521)(HOST=10.116.101.27)(HOSTNAME=cnpexdadvm01-scan8.extra.caixa.gov.br))(CONNECT_DATA=(CID=(PROGRAM=QuarkusEntryPoint)(HOST=sidcx-backend-quarkus-des-458-xsqxh)(USER=1001))(SERVICE_NAME=ORAD01BC))) done=true]
2026-11-30T12:59:00.7445836Z onBreakReset=false, dataEOF=false, negotiatedOptions=0x0, connected=false
2026-11-30T12:59:00.7446052Z TTIINIT enabled=false, TTC cookie enabled=false
2026-11-30T12:59:00.7446136Z 
2026-11-30T12:59:00.7446721Z 2026-11-30 09:55:08,223 INFO  [io.sma.health] (vert.x-eventloop-thread-1) SRHCK01001: Reporting health down status: {"status":"DOWN","checks":[{"name":"Database connections health check","status":"DOWN","data":{"<default>":"Unable to execute the validation check for the default DataSource: Acquisition timeout while waiting for new connection"}}]}
2026-11-30T12:59:00.7447298Z 2026-11-30 09:55:02,274 INFO  [ora.jdbc] (agroal-11) traceId=119907F1, anoEnabled=true. 
2026-11-30T12:59:00.7447630Z 2026-11-30 09:55:02,275 FINEST [ora.jdbc] (agroal-11) 365 bytes written to the Socket.
2026-11-30T12:59:00.7448003Z 2026-11-30 09:55:07,271 INFO  [ora.jdbc] (agroal-11) Connection establishment interrupted externally, exiting.
2026-11-30T12:59:00.7448446Z 2026-11-30 09:55:07,272 INFO  [ora.jdbc] (agroal-11) throwing: java.sql.SQLRecoverableException: ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7448777Z https://docs.oracle.com/error-help/db/ora-17002/
2026-11-30T12:59:00.7449108Z 	at oracle.jdbc.driver.T4CConnection.handleLogonIOException(T4CConnection.java:1660)
2026-11-30T12:59:00.7449403Z 	at oracle.jdbc.driver.T4CConnection.handleLogonInterruptedIOException(T4CConnection.java:1521)
2026-11-30T12:59:00.7449678Z 	at oracle.jdbc.driver.T4CConnection.logon(T4CConnection.java:1134)
2026-11-30T12:59:00.7449934Z 	at oracle.jdbc.driver.PhysicalConnection.connect(PhysicalConnection.java:1206)
2026-11-30T12:59:00.7450205Z 	at oracle.jdbc.driver.T4CDriverExtension.getConnection(T4CDriverExtension.java:105)
2026-11-30T12:59:00.7450469Z 	at oracle.jdbc.driver.OracleDriver.connect(OracleDriver.java:886)
2026-11-30T12:59:00.7450710Z 	at oracle.jdbc.driver.OracleDriver.connect(OracleDriver.java:693)
2026-11-30T12:59:00.7450954Z 	at io.agroal.pool.ConnectionFactory.createConnection(ConnectionFactory.java:225)
2026-11-30T12:59:00.7451229Z 	at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:580)
2026-11-30T12:59:00.7451503Z 	at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:561)
2026-11-30T12:59:00.7451767Z 	at java.base/java.util.concurrent.FutureTask.run(FutureTask.java:264)
2026-11-30T12:59:00.7452025Z 	at io.agroal.pool.util.PriorityScheduledExecutor.beforeExecute(PriorityScheduledExecutor.java:75)
2026-11-30T12:59:00.7452231Z 	at java.base/java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1134)
2026-11-30T12:59:00.7452428Z 	at java.base/java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:635)
2026-11-30T12:59:00.7452592Z 	at java.base/java.lang.Thread.run(Thread.java:833)
2026-11-30T12:59:00.7452745Z Caused by: java.io.IOException: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7452916Z 	at oracle.jdbc.driver.T4CConnection.handleLogonIOException(T4CConnection.java:1655)
2026-11-30T12:59:00.7453043Z 	... 14 more
2026-11-30T12:59:00.7453233Z Caused by: java.io.InterruptedIOException: Socket read interrupted
2026-11-30T12:59:00.7453408Z 	at oracle.net.nt.TimeoutSocketChannel.doBlockedRead(TimeoutSocketChannel.java:612)
2026-11-30T12:59:00.7453587Z 	at oracle.net.nt.TimeoutSocketChannel.read(TimeoutSocketChannel.java:536)
2026-11-30T12:59:00.7453763Z 	at oracle.net.ns.NSProtocolNIO.doSocketRead(NSProtocolNIO.java:1224)
2026-11-30T12:59:00.7453925Z 	at oracle.net.ns.NIOPacket.readNIOPacket(NIOPacket.java:436)
2026-11-30T12:59:00.7454136Z 	at oracle.net.ns.NSProtocolNIO.negotiateConnection(NSProtocolNIO.java:216)
2026-11-30T12:59:00.7454377Z 	at oracle.net.ns.NSProtocol.connect(NSProtocol.java:352)
2026-11-30T12:59:00.7454635Z 	at oracle.jdbc.driver.T4CConnection.connectNetworkSessionProtocol(T4CConnection.java:3419)
2026-11-30T12:59:00.7454892Z 	at oracle.jdbc.driver.T4CConnection.logon(T4CConnection.java:1018)
2026-11-30T12:59:00.7455080Z 	... 12 more
2026-11-30T12:59:00.7455150Z 
2026-11-30T12:59:00.7455637Z 2026-11-30 09:55:07,273 INFO  [ora.jdbc] (agroal-11) properties={LOCALE=en_US, DriverVersion=23.5.0.24.07, java.library.path: =/usr/java/packages/lib:/usr/lib64:/lib64:/lib:/usr/lib, java.class.path: =/deployments/quarkus-run.jar, java.version: =17.0.7}. 
2026-11-30T12:59:00.7456160Z 2026-11-30 09:55:08,224 WARN  [io.agr.pool] (agroal-11) Datasource '<default>': ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7456601Z https://docs.oracle.com/error-help/db/ora-17002/
2026-11-30T12:59:00.7456943Z 2026-11-30 09:55:08,274 INFO  [ora.jdbc] (agroal-11) entering args (oracle.jdbc.internal.AbstractConnectionBuilder$1@7ea5031c)
2026-11-30T12:59:00.7457618Z 2026-11-30 09:55:13,581 INFO  [io.sma.health] (vert.x-eventloop-thread-0) SRHCK01001: Reporting health down status: {"status":"DOWN","checks":[{"name":"Database connections health check","status":"DOWN","data":{"<default>":"Unable to execute the validation check for the default DataSource: Acquisition timeout while waiting for new connection"}}]}
2026-11-30T12:59:00.7458011Z 2026-11-30 09:55:08,275 INFO  [ora.jdbc] (agroal-11) traceId=BE332D0. 
2026-11-30T12:59:00.7458400Z 2026-11-30 09:55:08,276 INFO  [ora.jdbc] (agroal-11) Session Attributes: 
2026-11-30T12:59:00.7458590Z sdu=8192, tdu=2097152
2026-11-30T12:59:00.7459039Z nt: host=cnpexdadvm01-scan8.extra.caixa.gov.br, port=1521, socketOptions={0=YES, 1=NO, 2=0, 38=TLS, 40=false, 11=/deployments/caixa-truststore-acteste-nprd.jks, 17=0, 18=false, 20=true, 23=40, 24=50, 25=0}
2026-11-30T12:59:00.7459318Z     socket=Socket[unconnected]
2026-11-30T12:59:00.7459699Z client profile={oracle.net.encryption_types_client=(), oracle.net.crypto_seed=, oracle.net.authentication_services=(), oracle.net.setFIPSMode=false, oracle.net.kerberos5_mutual_authentication=false, oracle.net.encryption_client=ACCEPTED, oracle.net.crypto_checksum_client=ACCEPTED, oracle.net.crypto_checksum_types_client=()}
2026-11-30T12:59:00.7460689Z connection options=[host=cnpexdadvm01-scan8.extra.caixa.gov.br port=1521 protocol=TCP service_name=ORAD01BC addr=(ADDRESS=(PROTOCOL=TCP)(HOST=cnpexdadvm01-scan8.extra.caixa.gov.br)(PORT=1521)) conn_data=(DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(PORT=1521)(HOST=10.116.101.26)(HOSTNAME=cnpexdadvm01-scan8.extra.caixa.gov.br))(CONNECT_DATA=(CID=(PROGRAM=QuarkusEntryPoint)(HOST=sidcx-backend-quarkus-des-458-xsqxh)(USER=1001))(SERVICE_NAME=ORAD01BC))) done=true]
2026-11-30T12:59:00.7461179Z onBreakReset=false, dataEOF=false, negotiatedOptions=0x0, connected=false
2026-11-30T12:59:00.7461391Z TTIINIT enabled=false, TTC cookie enabled=false
2026-11-30T12:59:00.7461483Z 
2026-11-30T12:59:00.7461747Z 2026-11-30 09:55:08,277 INFO  [ora.jdbc] (agroal-11) traceId=BE332D0, anoEnabled=true. 
2026-11-30T12:59:00.7462041Z 2026-11-30 09:55:08,278 FINEST [ora.jdbc] (agroal-11) 365 bytes written to the Socket.
2026-11-30T12:59:00.7462297Z 2026-11-30 09:55:13,271 INFO  [ora.jdbc] (agroal-11) Connection establishment interrupted externally, exiting.
2026-11-30T12:59:00.7462675Z 2026-11-30 09:55:13,272 INFO  [ora.jdbc] (agroal-11) throwing: java.sql.SQLRecoverableException: ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7462908Z https://docs.oracle.com/error-help/db/ora-17002/
2026-11-30T12:59:00.7463073Z 	at oracle.jdbc.driver.T4CConnection.handleLogonIOException(T4CConnection.java:1660)
2026-11-30T12:59:00.7463420Z 	at oracle.jdbc.driver.T4CConnection.handleLogonInterruptedIOException(T4CConnection.java:1521)
2026-11-30T12:59:00.7463610Z 	at oracle.jdbc.driver.T4CConnection.logon(T4CConnection.java:1134)
2026-11-30T12:59:00.7463788Z 	at oracle.jdbc.driver.PhysicalConnection.connect(PhysicalConnection.java:1206)
2026-11-30T12:59:00.7464005Z 	at oracle.jdbc.driver.T4CDriverExtension.getConnection(T4CDriverExtension.java:105)
2026-11-30T12:59:00.7464253Z 	at oracle.jdbc.driver.OracleDriver.connect(OracleDriver.java:886)
2026-11-30T12:59:00.7464497Z 	at oracle.jdbc.driver.OracleDriver.connect(OracleDriver.java:693)
2026-11-30T12:59:00.7464754Z 	at io.agroal.pool.ConnectionFactory.createConnection(ConnectionFactory.java:225)
2026-11-30T12:59:00.7465035Z 	at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:580)
2026-11-30T12:59:00.7465318Z 	at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:561)
2026-11-30T12:59:00.7465678Z 	at java.base/java.util.concurrent.FutureTask.run(FutureTask.java:264)
2026-11-30T12:59:00.7465954Z 	at io.agroal.pool.util.PriorityScheduledExecutor.beforeExecute(PriorityScheduledExecutor.java:75)
2026-11-30T12:59:00.7466246Z 	at java.base/java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1134)
2026-11-30T12:59:00.7466537Z 	at java.base/java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:635)
2026-11-30T12:59:00.7466787Z 	at java.base/java.lang.Thread.run(Thread.java:833)
2026-11-30T12:59:00.7467012Z Caused by: java.io.IOException: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7467259Z 	at oracle.jdbc.driver.T4CConnection.handleLogonIOException(T4CConnection.java:1655)
2026-11-30T12:59:00.7467452Z 	... 14 more
2026-11-30T12:59:00.7467652Z Caused by: java.io.InterruptedIOException: Socket read interrupted
2026-11-30T12:59:00.7467821Z 	at oracle.net.nt.TimeoutSocketChannel.doBlockedRead(TimeoutSocketChannel.java:612)
2026-11-30T12:59:00.7468011Z 	at oracle.net.nt.TimeoutSocketChannel.read(TimeoutSocketChannel.java:536)
2026-11-30T12:59:00.7468187Z 	at oracle.net.ns.NSProtocolNIO.doSocketRead(NSProtocolNIO.java:1224)
2026-11-30T12:59:00.7468353Z 	at oracle.net.ns.NIOPacket.readNIOPacket(NIOPacket.java:436)
2026-11-30T12:59:00.7468609Z 	at oracle.net.ns.NSProtocolNIO.negotiateConnection(NSProtocolNIO.java:216)
2026-11-30T12:59:00.7468856Z 	at oracle.net.ns.NSProtocol.connect(NSProtocol.java:352)
2026-11-30T12:59:00.7469107Z 	at oracle.jdbc.driver.T4CConnection.connectNetworkSessionProtocol(T4CConnection.java:3419)
2026-11-30T12:59:00.7469371Z 	at oracle.jdbc.driver.T4CConnection.logon(T4CConnection.java:1018)
2026-11-30T12:59:00.7469562Z 	... 12 more
2026-11-30T12:59:00.7469628Z 
2026-11-30T12:59:00.7470116Z 2026-11-30 09:55:13,273 INFO  [ora.jdbc] (agroal-11) properties={LOCALE=en_US, DriverVersion=23.5.0.24.07, java.library.path: =/usr/java/packages/lib:/usr/lib64:/lib64:/lib:/usr/lib, java.class.path: =/deployments/quarkus-run.jar, java.version: =17.0.7}. 
2026-11-30T12:59:00.7470639Z 2026-11-30 09:55:13,582 WARN  [io.agr.pool] (agroal-11) Datasource '<default>': ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7470959Z https://docs.oracle.com/error-help/db/ora-17002/
2026-11-30T12:59:00.7471308Z 2026-11-30 09:55:13,274 INFO  [ora.jdbc] (agroal-11) entering args (oracle.jdbc.internal.AbstractConnectionBuilder$1@bc1220f)
2026-11-30T12:59:00.7471641Z 2026-11-30 09:55:13,275 INFO  [ora.jdbc] (agroal-11) traceId=5E960287. 
2026-11-30T12:59:00.7472038Z 2026-11-30 09:55:13,276 INFO  [ora.jdbc] (agroal-11) throwing: java.sql.SQLRecoverableException: ORA-17002: I/O error: , Authentication lapse 0 ms.
2026-11-30T12:59:00.7472287Z https://docs.oracle.com/error-help/db/ora-17002/
2026-11-30T12:59:00.7472449Z 	at oracle.jdbc.driver.T4CConnection.handleLogonIOException(T4CConnection.java:1660)
2026-11-30T12:59:00.7472641Z 	at oracle.jdbc.driver.T4CConnection.handleLogonInterruptedIOException(T4CConnection.java:1521)
2026-11-30T12:59:00.7472821Z 	at oracle.jdbc.driver.T4CConnection.logon(T4CConnection.java:1134)
2026-11-30T12:59:00.7472992Z 	at oracle.jdbc.driver.PhysicalConnection.connect(PhysicalConnection.java:1206)
2026-11-30T12:59:00.7473241Z 	at oracle.jdbc.driver.T4CDriverExtension.getConnection(T4CDriverExtension.java:105)
2026-11-30T12:59:00.7473418Z 	at oracle.jdbc.driver.OracleDriver.connect(OracleDriver.java:886)
2026-11-30T12:59:00.7473582Z 	at oracle.jdbc.driver.OracleDriver.connect(OracleDriver.java:693)
2026-11-30T12:59:00.7473758Z 	at io.agroal.pool.ConnectionFactory.createConnection(ConnectionFactory.java:225)
2026-11-30T12:59:00.7473941Z 	at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:580)
2026-11-30T12:59:00.7474128Z 	at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:561)
2026-11-30T12:59:00.7474307Z 	at java.base/java.util.concurrent.FutureTask.run(FutureTask.java:264)
2026-11-30T12:59:00.7474490Z 	at io.agroal.pool.util.PriorityScheduledExecutor.beforeExecute(PriorityScheduledExecutor.java:75)
2026-11-30T12:59:00.7474768Z 	at java.base/java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1134)
2026-11-30T12:59:00.7474965Z 	at java.base/java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:635)
2026-11-30T12:59:00.7475133Z 	at java.base/java.lang.Thread.run(Thread.java:833)
2026-11-30T12:59:00.7475280Z Caused by: java.io.IOException: , Authentication lapse 0 ms.
2026-11-30T12:59:00.7475435Z 	at oracle.jdbc.driver.T4CConnection.handleLogonIOException(T4CConnection.java:1655)
2026-11-30T12:59:00.7475632Z 	... 14 more
2026-11-30T12:59:00.7475794Z Caused by: java.io.InterruptedIOException: 
2026-11-30T12:59:00.7476030Z 	at oracle.net.nt.TcpNTAdapter.handleEstablishSocketException(TcpNTAdapter.java:401)
2026-11-30T12:59:00.7476375Z 	at oracle.net.nt.TcpNTAdapter.establishSocket(TcpNTAdapter.java:346)
2026-11-30T12:59:00.7477111Z 	at oracle.net.nt.TcpNTAdapter.connect(TcpNTAdapter.java:224)
2026-11-30T12:59:00.7477347Z 	at oracle.net.nt.ConnOption.connect(ConnOption.java:332)
2026-11-30T12:59:00.7477594Z 	at oracle.net.nt.ConnStrategy.executeConnOption(ConnStrategy.java:1222)
2026-11-30T12:59:00.7477843Z 	at oracle.net.nt.ConnStrategy.execute(ConnStrategy.java:761)
2026-11-30T12:59:00.7478093Z 	at oracle.net.resolver.AddrResolution.resolveAndExecute(AddrResolution.java:711)
2026-11-30T12:59:00.7478345Z 	at oracle.net.ns.NSProtocol.establishConnection(NSProtocol.java:959)
2026-11-30T12:59:00.7478574Z 	at oracle.net.ns.NSProtocol.connect(NSProtocol.java:328)
2026-11-30T12:59:00.7478834Z 	at oracle.jdbc.driver.T4CConnection.connectNetworkSessionProtocol(T4CConnection.java:3419)
2026-11-30T12:59:00.7479103Z 	at oracle.jdbc.driver.T4CConnection.logon(T4CConnection.java:1018)
2026-11-30T12:59:00.7479273Z 	... 12 more
2026-11-30T12:59:00.7479395Z Caused by: java.io.InterruptedIOException: Socket read interrupted
2026-11-30T12:59:00.7479571Z 	at oracle.net.nt.TimeoutSocketChannel.initializeSocketChannel(TimeoutSocketChannel.java:278)
2026-11-30T12:59:00.7479767Z 	at oracle.net.nt.TimeoutSocketChannel.connect(TimeoutSocketChannel.java:235)
2026-11-30T12:59:00.7479944Z 	at oracle.net.nt.TimeoutSocketChannel.<init>(TimeoutSocketChannel.java:202)
2026-11-30T12:59:00.7480115Z 	at oracle.net.nt.TcpNTAdapter.establishSocket(TcpNTAdapter.java:335)
2026-11-30T12:59:00.7480234Z 	... 21 more
2026-11-30T12:59:00.7480280Z 
2026-11-30T12:59:00.7480751Z 2026-11-30 09:55:13,277 INFO  [ora.jdbc] (agroal-11) properties={LOCALE=en_US, DriverVersion=23.5.0.24.07, java.library.path: =/usr/java/packages/lib:/usr/lib64:/lib64:/lib:/usr/lib, java.class.path: =/deployments/quarkus-run.jar, java.version: =17.0.7}. 
2026-11-30T12:59:00.7481244Z 2026-11-30 09:55:13,585 WARN  [io.agr.pool] (agroal-11) Datasource '<default>': ORA-17002: I/O error: , Authentication lapse 0 ms.
2026-11-30T12:59:00.7481546Z https://docs.oracle.com/error-help/db/ora-17002/
2026-11-30T12:59:00.7482226Z 2026-11-30 09:55:13,586 INFO  [io.sma.health] (vert.x-eventloop-thread-1) SRHCK01001: Reporting health down status: {"status":"DOWN","checks":[{"name":"Database connections health check","status":"DOWN","data":{"<default>":"Unable to execute the validation check for the default DataSource: ORA-17002: I/O error: , Authentication lapse 0 ms.\nhttps://docs.oracle.com/error-help/db/ora-17002/"}}]}
2026-11-30T12:59:00.7482818Z 2026-11-30 09:55:22,271 INFO  [ora.jdbc] (agroal-11) entering args (oracle.jdbc.internal.AbstractConnectionBuilder$1@3341a642)
2026-11-30T12:59:00.7483567Z 2026-11-30 09:55:28,223 INFO  [io.sma.health] (vert.x-eventloop-thread-0) SRHCK01001: Reporting health down status: {"status":"DOWN","checks":[{"name":"Database connections health check","status":"DOWN","data":{"<default>":"Unable to execute the validation check for the default DataSource: Acquisition timeout while waiting for new connection"}}]}
2026-11-30T12:59:00.7483995Z 2026-11-30 09:55:22,272 INFO  [ora.jdbc] (agroal-11) traceId=43D6B1B9. 
2026-11-30T12:59:00.7484217Z 2026-11-30 09:55:22,273 INFO  [ora.jdbc] (agroal-11) Session Attributes: 
2026-11-30T12:59:00.7484492Z sdu=8192, tdu=2097152
2026-11-30T12:59:00.7484937Z nt: host=cnpexdadvm01-scan8.extra.caixa.gov.br, port=1521, socketOptions={0=YES, 1=NO, 2=0, 38=TLS, 40=false, 11=/deployments/caixa-truststore-acteste-nprd.jks, 17=0, 18=false, 20=true, 23=40, 24=50, 25=0}
2026-11-30T12:59:00.7485217Z     socket=Socket[unconnected]
2026-11-30T12:59:00.7485597Z client profile={oracle.net.encryption_types_client=(), oracle.net.crypto_seed=, oracle.net.authentication_services=(), oracle.net.setFIPSMode=false, oracle.net.kerberos5_mutual_authentication=false, oracle.net.encryption_client=ACCEPTED, oracle.net.crypto_checksum_client=ACCEPTED, oracle.net.crypto_checksum_types_client=()}
2026-11-30T12:59:00.7486581Z connection options=[host=cnpexdadvm01-scan8.extra.caixa.gov.br port=1521 protocol=TCP service_name=ORAD01BC addr=(ADDRESS=(PROTOCOL=TCP)(HOST=cnpexdadvm01-scan8.extra.caixa.gov.br)(PORT=1521)) conn_data=(DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(PORT=1521)(HOST=10.116.101.27)(HOSTNAME=cnpexdadvm01-scan8.extra.caixa.gov.br))(CONNECT_DATA=(CID=(PROGRAM=QuarkusEntryPoint)(HOST=sidcx-backend-quarkus-des-458-xsqxh)(USER=1001))(SERVICE_NAME=ORAD01BC))) done=true]
2026-11-30T12:59:00.7487127Z onBreakReset=false, dataEOF=false, negotiatedOptions=0x0, connected=false
2026-11-30T12:59:00.7487352Z TTIINIT enabled=false, TTC cookie enabled=false
2026-11-30T12:59:00.7487453Z 
2026-11-30T12:59:00.7487666Z 2026-11-30 09:55:22,274 INFO  [ora.jdbc] (agroal-11) traceId=43D6B1B9, anoEnabled=true. 
2026-11-30T12:59:00.7487894Z 2026-11-30 09:55:22,275 FINEST [ora.jdbc] (agroal-11) 365 bytes written to the Socket.
2026-11-30T12:59:00.7488149Z 2026-11-30 09:55:27,271 INFO  [ora.jdbc] (agroal-11) Connection establishment interrupted externally, exiting.
2026-11-30T12:59:00.7488481Z 2026-11-30 09:55:27,272 INFO  [ora.jdbc] (agroal-11) throwing: java.sql.SQLRecoverableException: ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7488716Z https://docs.oracle.com/error-help/db/ora-17002/
2026-11-30T12:59:00.7488879Z 	at oracle.jdbc.driver.T4CConnection.handleLogonIOException(T4CConnection.java:1660)
2026-11-30T12:59:00.7489071Z 	at oracle.jdbc.driver.T4CConnection.handleLogonInterruptedIOException(T4CConnection.java:1521)
2026-11-30T12:59:00.7489252Z 	at oracle.jdbc.driver.T4CConnection.logon(T4CConnection.java:1134)
2026-11-30T12:59:00.7489423Z 	at oracle.jdbc.driver.PhysicalConnection.connect(PhysicalConnection.java:1206)
2026-11-30T12:59:00.7489604Z 	at oracle.jdbc.driver.T4CDriverExtension.getConnection(T4CDriverExtension.java:105)
2026-11-30T12:59:00.7489818Z 	at oracle.jdbc.driver.OracleDriver.connect(OracleDriver.java:886)
2026-11-30T12:59:00.7490055Z 	at oracle.jdbc.driver.OracleDriver.connect(OracleDriver.java:693)
2026-11-30T12:59:00.7490296Z 	at io.agroal.pool.ConnectionFactory.createConnection(ConnectionFactory.java:225)
2026-11-30T12:59:00.7490575Z 	at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:580)
2026-11-30T12:59:00.7490854Z 	at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:561)
2026-11-30T12:59:00.7491118Z 	at java.base/java.util.concurrent.FutureTask.run(FutureTask.java:264)
2026-11-30T12:59:00.7491436Z 	at io.agroal.pool.util.PriorityScheduledExecutor.beforeExecute(PriorityScheduledExecutor.java:75)
2026-11-30T12:59:00.7491731Z 	at java.base/java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1134)
2026-11-30T12:59:00.7492015Z 	at java.base/java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:635)
2026-11-30T12:59:00.7492260Z 	at java.base/java.lang.Thread.run(Thread.java:833)
2026-11-30T12:59:00.7492540Z Caused by: java.io.IOException: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7492799Z 	at oracle.jdbc.driver.T4CConnection.handleLogonIOException(T4CConnection.java:1655)
2026-11-30T12:59:00.7493007Z 	... 14 more
2026-11-30T12:59:00.7493223Z Caused by: java.io.InterruptedIOException: Socket read interrupted
2026-11-30T12:59:00.7493474Z 	at oracle.net.nt.TimeoutSocketChannel.doBlockedRead(TimeoutSocketChannel.java:612)
2026-11-30T12:59:00.7493656Z 	at oracle.net.nt.TimeoutSocketChannel.read(TimeoutSocketChannel.java:536)
2026-11-30T12:59:00.7493828Z 	at oracle.net.ns.NSProtocolNIO.doSocketRead(NSProtocolNIO.java:1224)
2026-11-30T12:59:00.7493988Z 	at oracle.net.ns.NIOPacket.readNIOPacket(NIOPacket.java:436)
2026-11-30T12:59:00.7494157Z 	at oracle.net.ns.NSProtocolNIO.negotiateConnection(NSProtocolNIO.java:216)
2026-11-30T12:59:00.7494320Z 	at oracle.net.ns.NSProtocol.connect(NSProtocol.java:352)
2026-11-30T12:59:00.7494493Z 	at oracle.jdbc.driver.T4CConnection.connectNetworkSessionProtocol(T4CConnection.java:3419)
2026-11-30T12:59:00.7494761Z 	at oracle.jdbc.driver.T4CConnection.logon(T4CConnection.java:1018)
2026-11-30T12:59:00.7495023Z 	... 12 more
2026-11-30T12:59:00.7495080Z 
2026-11-30T12:59:00.7495588Z 2026-11-30 09:55:27,273 INFO  [ora.jdbc] (agroal-11) properties={LOCALE=en_US, DriverVersion=23.5.0.24.07, java.library.path: =/usr/java/packages/lib:/usr/lib64:/lib64:/lib:/usr/lib, java.class.path: =/deployments/quarkus-run.jar, java.version: =17.0.7}. 
2026-11-30T12:59:00.7496116Z 2026-11-30 09:55:28,224 WARN  [io.agr.pool] (agroal-11) Datasource '<default>': ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7496430Z https://docs.oracle.com/error-help/db/ora-17002/
2026-11-30T12:59:00.7496783Z 2026-11-30 09:55:32,271 INFO  [ora.jdbc] (agroal-11) entering args (oracle.jdbc.internal.AbstractConnectionBuilder$1@71a729fa)
2026-11-30T12:59:00.7497124Z 2026-11-30 09:55:32,272 INFO  [ora.jdbc] (agroal-11) traceId=7D8A3620. 
2026-11-30T12:59:00.7497412Z 2026-11-30 09:55:32,273 INFO  [ora.jdbc] (agroal-11) Session Attributes: 
2026-11-30T12:59:00.7497604Z sdu=8192, tdu=2097152
2026-11-30T12:59:00.7497991Z nt: host=cnpexdadvm01-scan8.extra.caixa.gov.br, port=1521, socketOptions={0=YES, 1=NO, 2=0, 38=TLS, 40=false, 11=/deployments/caixa-truststore-acteste-nprd.jks, 17=0, 18=false, 20=true, 23=40, 24=50, 25=0}
2026-11-30T12:59:00.7498183Z     socket=Socket[unconnected]
2026-11-30T12:59:00.7498442Z client profile={oracle.net.encryption_types_client=(), oracle.net.crypto_seed=, oracle.net.authentication_services=(), oracle.net.setFIPSMode=false, oracle.net.kerberos5_mutual_authentication=false, oracle.net.encryption_client=ACCEPTED, oracle.net.crypto_checksum_client=ACCEPTED, oracle.net.crypto_checksum_types_client=()}
2026-11-30T12:59:00.7499160Z connection options=[host=cnpexdadvm01-scan8.extra.caixa.gov.br port=1521 protocol=TCP service_name=ORAD01BC addr=(ADDRESS=(PROTOCOL=TCP)(HOST=cnpexdadvm01-scan8.extra.caixa.gov.br)(PORT=1521)) conn_data=(DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(PORT=1521)(HOST=10.116.101.27)(HOSTNAME=cnpexdadvm01-scan8.extra.caixa.gov.br))(CONNECT_DATA=(CID=(PROGRAM=QuarkusEntryPoint)(HOST=sidcx-backend-quarkus-des-458-xsqxh)(USER=1001))(SERVICE_NAME=ORAD01BC))) done=true]
2026-11-30T12:59:00.7499502Z onBreakReset=false, dataEOF=false, negotiatedOptions=0x0, connected=false
2026-11-30T12:59:00.7499651Z TTIINIT enabled=false, TTC cookie enabled=false
2026-11-30T12:59:00.7499717Z 
2026-11-30T12:59:00.7500158Z 2026-11-30 09:55:38,223 INFO  [io.sma.health] (vert.x-eventloop-thread-1) SRHCK01001: Reporting health down status: {"status":"DOWN","checks":[{"name":"Database connections health check","status":"DOWN","data":{"<default>":"Unable to execute the validation check for the default DataSource: Acquisition timeout while waiting for new connection"}}]}
2026-11-30T12:59:00.7500503Z 2026-11-30 09:55:32,274 INFO  [ora.jdbc] (agroal-11) traceId=7D8A3620, anoEnabled=true. 
2026-11-30T12:59:00.7500742Z 2026-11-30 09:55:32,275 FINEST [ora.jdbc] (agroal-11) 365 bytes written to the Socket.
2026-11-30T12:59:00.7500996Z 2026-11-30 09:55:37,271 INFO  [ora.jdbc] (agroal-11) Connection establishment interrupted externally, exiting.
2026-11-30T12:59:00.7501324Z 2026-11-30 09:55:37,272 INFO  [ora.jdbc] (agroal-11) throwing: java.sql.SQLRecoverableException: ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7501640Z https://docs.oracle.com/error-help/db/ora-17002/
2026-11-30T12:59:00.7501800Z 	at oracle.jdbc.driver.T4CConnection.handleLogonIOException(T4CConnection.java:1660)
2026-11-30T12:59:00.7501994Z 	at oracle.jdbc.driver.T4CConnection.handleLogonInterruptedIOException(T4CConnection.java:1521)
2026-11-30T12:59:00.7502179Z 	at oracle.jdbc.driver.T4CConnection.logon(T4CConnection.java:1134)
2026-11-30T12:59:00.7502355Z 	at oracle.jdbc.driver.PhysicalConnection.connect(PhysicalConnection.java:1206)
2026-11-30T12:59:00.7502539Z 	at oracle.jdbc.driver.T4CDriverExtension.getConnection(T4CDriverExtension.java:105)
2026-11-30T12:59:00.7502717Z 	at oracle.jdbc.driver.OracleDriver.connect(OracleDriver.java:886)
2026-11-30T12:59:00.7502945Z 	at oracle.jdbc.driver.OracleDriver.connect(OracleDriver.java:693)
2026-11-30T12:59:00.7503164Z 	at io.agroal.pool.ConnectionFactory.createConnection(ConnectionFactory.java:225)
2026-11-30T12:59:00.7503362Z 	at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:580)
2026-11-30T12:59:00.7503550Z 	at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:561)
2026-11-30T12:59:00.7503725Z 	at java.base/java.util.concurrent.FutureTask.run(FutureTask.java:264)
2026-11-30T12:59:00.7503906Z 	at io.agroal.pool.util.PriorityScheduledExecutor.beforeExecute(PriorityScheduledExecutor.java:75)
2026-11-30T12:59:00.7504106Z 	at java.base/java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1134)
2026-11-30T12:59:00.7504298Z 	at java.base/java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:635)
2026-11-30T12:59:00.7504466Z 	at java.base/java.lang.Thread.run(Thread.java:833)
2026-11-30T12:59:00.7504619Z Caused by: java.io.IOException: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7504793Z 	at oracle.jdbc.driver.T4CConnection.handleLogonIOException(T4CConnection.java:1655)
2026-11-30T12:59:00.7504923Z 	... 14 more
2026-11-30T12:59:00.7505048Z Caused by: java.io.InterruptedIOException: Socket read interrupted
2026-11-30T12:59:00.7505217Z 	at oracle.net.nt.TimeoutSocketChannel.doBlockedRead(TimeoutSocketChannel.java:612)
2026-11-30T12:59:00.7505567Z 	at oracle.net.nt.TimeoutSocketChannel.read(TimeoutSocketChannel.java:536)
2026-11-30T12:59:00.7505749Z 	at oracle.net.ns.NSProtocolNIO.doSocketRead(NSProtocolNIO.java:1224)
2026-11-30T12:59:00.7505914Z 	at oracle.net.ns.NIOPacket.readNIOPacket(NIOPacket.java:436)
2026-11-30T12:59:00.7506085Z 	at oracle.net.ns.NSProtocolNIO.negotiateConnection(NSProtocolNIO.java:216)
2026-11-30T12:59:00.7506250Z 	at oracle.net.ns.NSProtocol.connect(NSProtocol.java:352)
2026-11-30T12:59:00.7506425Z 	at oracle.jdbc.driver.T4CConnection.connectNetworkSessionProtocol(T4CConnection.java:3419)
2026-11-30T12:59:00.7506598Z 	at oracle.jdbc.driver.T4CConnection.logon(T4CConnection.java:1018)
2026-11-30T12:59:00.7506726Z 	... 12 more
2026-11-30T12:59:00.7506773Z 
2026-11-30T12:59:00.7507157Z 2026-11-30 09:55:37,273 INFO  [ora.jdbc] (agroal-11) properties={LOCALE=en_US, DriverVersion=23.5.0.24.07, java.library.path: =/usr/java/packages/lib:/usr/lib64:/lib64:/lib:/usr/lib, java.class.path: =/deployments/quarkus-run.jar, java.version: =17.0.7}. 
2026-11-30T12:59:00.7507533Z 2026-11-30 09:55:38,224 WARN  [io.agr.pool] (agroal-11) Datasource '<default>': ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7507767Z https://docs.oracle.com/error-help/db/ora-17002/
2026-11-30T12:59:00.7508021Z 2026-11-30 09:55:42,271 INFO  [ora.jdbc] (agroal-11) entering args (oracle.jdbc.internal.AbstractConnectionBuilder$1@64154d97)
2026-11-30T12:59:00.7508538Z 2026-11-30 09:55:48,223 INFO  [io.sma.health] (vert.x-eventloop-thread-0) SRHCK01001: Reporting health down status: {"status":"DOWN","checks":[{"name":"Database connections health check","status":"DOWN","data":{"<default>":"Unable to execute the validation check for the default DataSource: Acquisition timeout while waiting for new connection"}}]}
2026-11-30T12:59:00.7508947Z 2026-11-30 09:55:42,272 INFO  [ora.jdbc] (agroal-11) traceId=20630196. 
2026-11-30T12:59:00.7509168Z 2026-11-30 09:55:42,273 INFO  [ora.jdbc] (agroal-11) Session Attributes: 
2026-11-30T12:59:00.7509301Z sdu=8192, tdu=2097152
2026-11-30T12:59:00.7509636Z nt: host=cnpexdadvm01-scan8.extra.caixa.gov.br, port=1521, socketOptions={0=YES, 1=NO, 2=0, 38=TLS, 40=false, 11=/deployments/caixa-truststore-acteste-nprd.jks, 17=0, 18=false, 20=true, 23=40, 24=50, 25=0}
2026-11-30T12:59:00.7509826Z     socket=Socket[unconnected]
2026-11-30T12:59:00.7510089Z client profile={oracle.net.encryption_types_client=(), oracle.net.crypto_seed=, oracle.net.authentication_services=(), oracle.net.setFIPSMode=false, oracle.net.kerberos5_mutual_authentication=false, oracle.net.encryption_client=ACCEPTED, oracle.net.crypto_checksum_client=ACCEPTED, oracle.net.crypto_checksum_types_client=()}
2026-11-30T12:59:00.7510874Z connection options=[host=cnpexdadvm01-scan8.extra.caixa.gov.br port=1521 protocol=TCP service_name=ORAD01BC addr=(ADDRESS=(PROTOCOL=TCP)(HOST=cnpexdadvm01-scan8.extra.caixa.gov.br)(PORT=1521)) conn_data=(DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(PORT=1521)(HOST=10.116.101.27)(HOSTNAME=cnpexdadvm01-scan8.extra.caixa.gov.br))(CONNECT_DATA=(CID=(PROGRAM=QuarkusEntryPoint)(HOST=sidcx-backend-quarkus-des-458-xsqxh)(USER=1001))(SERVICE_NAME=ORAD01BC))) done=true]
2026-11-30T12:59:00.7511214Z onBreakReset=false, dataEOF=false, negotiatedOptions=0x0, connected=false
2026-11-30T12:59:00.7511359Z TTIINIT enabled=false, TTC cookie enabled=false
2026-11-30T12:59:00.7511425Z 
2026-11-30T12:59:00.7511619Z 2026-11-30 09:55:42,274 INFO  [ora.jdbc] (agroal-11) traceId=20630196, anoEnabled=true. 
2026-11-30T12:59:00.7511860Z 2026-11-30 09:55:42,275 FINEST [ora.jdbc] (agroal-11) 365 bytes written to the Socket.
2026-11-30T12:59:00.7512114Z 2026-11-30 09:55:47,271 INFO  [ora.jdbc] (agroal-11) Connection establishment interrupted externally, exiting.
2026-11-30T12:59:00.7512437Z 2026-11-30 09:55:47,272 INFO  [ora.jdbc] (agroal-11) throwing: java.sql.SQLRecoverableException: ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7512668Z https://docs.oracle.com/error-help/db/ora-17002/
2026-11-30T12:59:00.7512832Z 	at oracle.jdbc.driver.T4CConnection.handleLogonIOException(T4CConnection.java:1660)
2026-11-30T12:59:00.7513026Z 	at oracle.jdbc.driver.T4CConnection.handleLogonInterruptedIOException(T4CConnection.java:1521)
2026-11-30T12:59:00.7513283Z 	at oracle.jdbc.driver.T4CConnection.logon(T4CConnection.java:1134)
2026-11-30T12:59:00.7513526Z 	at oracle.jdbc.driver.PhysicalConnection.connect(PhysicalConnection.java:1206)
2026-11-30T12:59:00.7513797Z 	at oracle.jdbc.driver.T4CDriverExtension.getConnection(T4CDriverExtension.java:105)
2026-11-30T12:59:00.7514045Z 	at oracle.jdbc.driver.OracleDriver.connect(OracleDriver.java:886)
2026-11-30T12:59:00.7514295Z 	at oracle.jdbc.driver.OracleDriver.connect(OracleDriver.java:693)
2026-11-30T12:59:00.7514552Z 	at io.agroal.pool.ConnectionFactory.createConnection(ConnectionFactory.java:225)
2026-11-30T12:59:00.7514829Z 	at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:580)
2026-11-30T12:59:00.7515109Z 	at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:561)
2026-11-30T12:59:00.7515365Z 	at java.base/java.util.concurrent.FutureTask.run(FutureTask.java:264)
2026-11-30T12:59:00.7515638Z 	at io.agroal.pool.util.PriorityScheduledExecutor.beforeExecute(PriorityScheduledExecutor.java:75)
2026-11-30T12:59:00.7515935Z 	at java.base/java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1134)
2026-11-30T12:59:00.7516230Z 	at java.base/java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:635)
2026-11-30T12:59:00.7516480Z 	at java.base/java.lang.Thread.run(Thread.java:833)
2026-11-30T12:59:00.7516702Z Caused by: java.io.IOException: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7516903Z 	at oracle.jdbc.driver.T4CConnection.handleLogonIOException(T4CConnection.java:1655)
2026-11-30T12:59:00.7517139Z 	... 14 more
2026-11-30T12:59:00.7517263Z Caused by: java.io.InterruptedIOException: Socket read interrupted
2026-11-30T12:59:00.7517434Z 	at oracle.net.nt.TimeoutSocketChannel.doBlockedRead(TimeoutSocketChannel.java:612)
2026-11-30T12:59:00.7517621Z 	at oracle.net.nt.TimeoutSocketChannel.read(TimeoutSocketChannel.java:536)
2026-11-30T12:59:00.7517793Z 	at oracle.net.ns.NSProtocolNIO.doSocketRead(NSProtocolNIO.java:1224)
2026-11-30T12:59:00.7517955Z 	at oracle.net.ns.NIOPacket.readNIOPacket(NIOPacket.java:436)
2026-11-30T12:59:00.7518124Z 	at oracle.net.ns.NSProtocolNIO.negotiateConnection(NSProtocolNIO.java:216)
2026-11-30T12:59:00.7518290Z 	at oracle.net.ns.NSProtocol.connect(NSProtocol.java:352)
2026-11-30T12:59:00.7518457Z 	at oracle.jdbc.driver.T4CConnection.connectNetworkSessionProtocol(T4CConnection.java:3419)
2026-11-30T12:59:00.7518709Z 	at oracle.jdbc.driver.T4CConnection.logon(T4CConnection.java:1018)
2026-11-30T12:59:00.7518842Z 	... 12 more
2026-11-30T12:59:00.7518889Z 
2026-11-30T12:59:00.7519267Z 2026-11-30 09:55:47,273 INFO  [ora.jdbc] (agroal-11) properties={LOCALE=en_US, DriverVersion=23.5.0.24.07, java.library.path: =/usr/java/packages/lib:/usr/lib64:/lib64:/lib:/usr/lib, java.class.path: =/deployments/quarkus-run.jar, java.version: =17.0.7}. 
2026-11-30T12:59:00.7519653Z 2026-11-30 09:55:48,224 WARN  [io.agr.pool] (agroal-11) Datasource '<default>': ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7519878Z https://docs.oracle.com/error-help/db/ora-17002/
2026-11-30T12:59:00.7520356Z 2026-11-30 09:55:58,223 INFO  [io.sma.health] (vert.x-eventloop-thread-1) SRHCK01001: Reporting health down status: {"status":"DOWN","checks":[{"name":"Database connections health check","status":"DOWN","data":{"<default>":"Unable to execute the validation check for the default DataSource: Acquisition timeout while waiting for new connection"}}]}
2026-11-30T12:59:00.7520740Z 2026-11-30 09:55:52,271 INFO  [ora.jdbc] (agroal-11) entering args (oracle.jdbc.internal.AbstractConnectionBuilder$1@45dd8bcc)
2026-11-30T12:59:00.7520984Z 2026-11-30 09:55:52,272 INFO  [ora.jdbc] (agroal-11) traceId=7CD38070. 
2026-11-30T12:59:00.7521201Z 2026-11-30 09:55:52,273 INFO  [ora.jdbc] (agroal-11) Session Attributes: 
2026-11-30T12:59:00.7521327Z sdu=8192, tdu=2097152
2026-11-30T12:59:00.7521656Z nt: host=cnpexdadvm01-scan8.extra.caixa.gov.br, port=1521, socketOptions={0=YES, 1=NO, 2=0, 38=TLS, 40=false, 11=/deployments/caixa-truststore-acteste-nprd.jks, 17=0, 18=false, 20=true, 23=40, 24=50, 25=0}
2026-11-30T12:59:00.7521842Z     socket=Socket[unconnected]
2026-11-30T12:59:00.7522102Z client profile={oracle.net.encryption_types_client=(), oracle.net.crypto_seed=, oracle.net.authentication_services=(), oracle.net.setFIPSMode=false, oracle.net.kerberos5_mutual_authentication=false, oracle.net.encryption_client=ACCEPTED, oracle.net.crypto_checksum_client=ACCEPTED, oracle.net.crypto_checksum_types_client=()}
2026-11-30T12:59:00.7522878Z connection options=[host=cnpexdadvm01-scan8.extra.caixa.gov.br port=1521 protocol=TCP service_name=ORAD01BC addr=(ADDRESS=(PROTOCOL=TCP)(HOST=cnpexdadvm01-scan8.extra.caixa.gov.br)(PORT=1521)) conn_data=(DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(PORT=1521)(HOST=10.116.101.27)(HOSTNAME=cnpexdadvm01-scan8.extra.caixa.gov.br))(CONNECT_DATA=(CID=(PROGRAM=QuarkusEntryPoint)(HOST=sidcx-backend-quarkus-des-458-xsqxh)(USER=1001))(SERVICE_NAME=ORAD01BC))) done=true]
2026-11-30T12:59:00.7523287Z onBreakReset=false, dataEOF=false, negotiatedOptions=0x0, connected=false
2026-11-30T12:59:00.7523437Z TTIINIT enabled=false, TTC cookie enabled=false
2026-11-30T12:59:00.7523494Z 
2026-11-30T12:59:00.7523702Z 2026-11-30 09:55:52,274 INFO  [ora.jdbc] (agroal-11) traceId=7CD38070, anoEnabled=true. 
2026-11-30T12:59:00.7523943Z 2026-11-30 09:55:52,275 FINEST [ora.jdbc] (agroal-11) 365 bytes written to the Socket.
2026-11-30T12:59:00.7524203Z 2026-11-30 09:55:57,271 INFO  [ora.jdbc] (agroal-11) Connection establishment interrupted externally, exiting.
2026-11-30T12:59:00.7524624Z 2026-11-30 09:55:57,272 INFO  [ora.jdbc] (agroal-11) throwing: java.sql.SQLRecoverableException: ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7524859Z https://docs.oracle.com/error-help/db/ora-17002/
2026-11-30T12:59:00.7525018Z 	at oracle.jdbc.driver.T4CConnection.handleLogonIOException(T4CConnection.java:1660)
2026-11-30T12:59:00.7525213Z 	at oracle.jdbc.driver.T4CConnection.handleLogonInterruptedIOException(T4CConnection.java:1521)
2026-11-30T12:59:00.7525395Z 	at oracle.jdbc.driver.T4CConnection.logon(T4CConnection.java:1134)
2026-11-30T12:59:00.7525570Z 	at oracle.jdbc.driver.PhysicalConnection.connect(PhysicalConnection.java:1206)
2026-11-30T12:59:00.7525745Z 	at oracle.jdbc.driver.T4CDriverExtension.getConnection(T4CDriverExtension.java:105)
2026-11-30T12:59:00.7525981Z 	at oracle.jdbc.driver.OracleDriver.connect(OracleDriver.java:886)
2026-11-30T12:59:00.7526146Z 	at oracle.jdbc.driver.OracleDriver.connect(OracleDriver.java:693)
2026-11-30T12:59:00.7526319Z 	at io.agroal.pool.ConnectionFactory.createConnection(ConnectionFactory.java:225)
2026-11-30T12:59:00.7526503Z 	at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:580)
2026-11-30T12:59:00.7526688Z 	at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:561)
2026-11-30T12:59:00.7526861Z 	at java.base/java.util.concurrent.FutureTask.run(FutureTask.java:264)
2026-11-30T12:59:00.7527044Z 	at io.agroal.pool.util.PriorityScheduledExecutor.beforeExecute(PriorityScheduledExecutor.java:75)
2026-11-30T12:59:00.7527248Z 	at java.base/java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1134)
2026-11-30T12:59:00.7527443Z 	at java.base/java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:635)
2026-11-30T12:59:00.7527602Z 	at java.base/java.lang.Thread.run(Thread.java:833)
2026-11-30T12:59:00.7527758Z Caused by: java.io.IOException: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7527931Z 	at oracle.jdbc.driver.T4CConnection.handleLogonIOException(T4CConnection.java:1655)
2026-11-30T12:59:00.7528068Z 	... 14 more
2026-11-30T12:59:00.7528191Z Caused by: java.io.InterruptedIOException: Socket read interrupted
2026-11-30T12:59:00.7528361Z 	at oracle.net.nt.TimeoutSocketChannel.doBlockedRead(TimeoutSocketChannel.java:612)
2026-11-30T12:59:00.7528540Z 	at oracle.net.nt.TimeoutSocketChannel.read(TimeoutSocketChannel.java:536)
2026-11-30T12:59:00.7528708Z 	at oracle.net.ns.NSProtocolNIO.doSocketRead(NSProtocolNIO.java:1224)
2026-11-30T12:59:00.7528867Z 	at oracle.net.ns.NIOPacket.readNIOPacket(NIOPacket.java:436)
2026-11-30T12:59:00.7529023Z 	at oracle.net.ns.NSProtocolNIO.negotiateConnection(NSProtocolNIO.java:216)
2026-11-30T12:59:00.7529183Z 	at oracle.net.ns.NSProtocol.connect(NSProtocol.java:352)
2026-11-30T12:59:00.7529357Z 	at oracle.jdbc.driver.T4CConnection.connectNetworkSessionProtocol(T4CConnection.java:3419)
2026-11-30T12:59:00.7529540Z 	at oracle.jdbc.driver.T4CConnection.logon(T4CConnection.java:1018)
2026-11-30T12:59:00.7529666Z 	... 12 more
2026-11-30T12:59:00.7529704Z 
2026-11-30T12:59:00.7530081Z 2026-11-30 09:55:57,273 INFO  [ora.jdbc] (agroal-11) properties={LOCALE=en_US, DriverVersion=23.5.0.24.07, java.library.path: =/usr/java/packages/lib:/usr/lib64:/lib64:/lib:/usr/lib, java.class.path: =/deployments/quarkus-run.jar, java.version: =17.0.7}. 
2026-11-30T12:59:00.7530462Z 2026-11-30 09:55:58,225 WARN  [io.agr.pool] (agroal-11) Datasource '<default>': ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7530688Z https://docs.oracle.com/error-help/db/ora-17002/
2026-11-30T12:59:00.7530942Z 2026-11-30 09:56:02,271 INFO  [ora.jdbc] (agroal-11) entering args (oracle.jdbc.internal.AbstractConnectionBuilder$1@453a89f7)
2026-11-30T12:59:00.7531182Z 2026-11-30 09:56:02,272 INFO  [ora.jdbc] (agroal-11) traceId=4B617E86. 
2026-11-30T12:59:00.7531658Z 2026-11-30 09:56:08,224 INFO  [io.sma.health] (vert.x-eventloop-thread-1) SRHCK01001: Reporting health down status: {"status":"DOWN","checks":[{"name":"Database connections health check","status":"DOWN","data":{"<default>":"Unable to execute the validation check for the default DataSource: Acquisition timeout while waiting for new connection"}}]}
2026-11-30T12:59:00.7532066Z 2026-11-30 09:56:02,273 INFO  [ora.jdbc] (agroal-11) Session Attributes: 
2026-11-30T12:59:00.7532198Z sdu=8192, tdu=2097152
2026-11-30T12:59:00.7532538Z nt: host=cnpexdadvm01-scan8.extra.caixa.gov.br, port=1521, socketOptions={0=YES, 1=NO, 2=0, 38=TLS, 40=false, 11=/deployments/caixa-truststore-acteste-nprd.jks, 17=0, 18=false, 20=true, 23=40, 24=50, 25=0}
2026-11-30T12:59:00.7532732Z     socket=Socket[unconnected]
2026-11-30T12:59:00.7532992Z client profile={oracle.net.encryption_types_client=(), oracle.net.crypto_seed=, oracle.net.authentication_services=(), oracle.net.setFIPSMode=false, oracle.net.kerberos5_mutual_authentication=false, oracle.net.encryption_client=ACCEPTED, oracle.net.crypto_checksum_client=ACCEPTED, oracle.net.crypto_checksum_types_client=()}
2026-11-30T12:59:00.7533827Z connection options=[host=cnpexdadvm01-scan8.extra.caixa.gov.br port=1521 protocol=TCP service_name=ORAD01BC addr=(ADDRESS=(PROTOCOL=TCP)(HOST=cnpexdadvm01-scan8.extra.caixa.gov.br)(PORT=1521)) conn_data=(DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(PORT=1521)(HOST=10.116.101.27)(HOSTNAME=cnpexdadvm01-scan8.extra.caixa.gov.br))(CONNECT_DATA=(CID=(PROGRAM=QuarkusEntryPoint)(HOST=sidcx-backend-quarkus-des-458-xsqxh)(USER=1001))(SERVICE_NAME=ORAD01BC))) done=true]
2026-11-30T12:59:00.7534147Z onBreakReset=false, dataEOF=false, negotiatedOptions=0x0, connected=false
2026-11-30T12:59:00.7534294Z TTIINIT enabled=false, TTC cookie enabled=false
2026-11-30T12:59:00.7534349Z 
2026-11-30T12:59:00.7534546Z 2026-11-30 09:56:02,274 INFO  [ora.jdbc] (agroal-11) traceId=4B617E86, anoEnabled=true. 
2026-11-30T12:59:00.7534786Z 2026-11-30 09:56:02,275 FINEST [ora.jdbc] (agroal-11) 365 bytes written to the Socket.
2026-11-30T12:59:00.7535045Z 2026-11-30 09:56:07,271 INFO  [ora.jdbc] (agroal-11) Connection establishment interrupted externally, exiting.
2026-11-30T12:59:00.7535373Z 2026-11-30 09:56:07,272 INFO  [ora.jdbc] (agroal-11) throwing: java.sql.SQLRecoverableException: ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7535604Z https://docs.oracle.com/error-help/db/ora-17002/
2026-11-30T12:59:00.7535766Z 	at oracle.jdbc.driver.T4CConnection.handleLogonIOException(T4CConnection.java:1660)
2026-11-30T12:59:00.7535957Z 	at oracle.jdbc.driver.T4CConnection.handleLogonInterruptedIOException(T4CConnection.java:1521)
2026-11-30T12:59:00.7536131Z 	at oracle.jdbc.driver.T4CConnection.logon(T4CConnection.java:1134)
2026-11-30T12:59:00.7536307Z 	at oracle.jdbc.driver.PhysicalConnection.connect(PhysicalConnection.java:1206)
2026-11-30T12:59:00.7536492Z 	at oracle.jdbc.driver.T4CDriverExtension.getConnection(T4CDriverExtension.java:105)
2026-11-30T12:59:00.7536667Z 	at oracle.jdbc.driver.OracleDriver.connect(OracleDriver.java:886)
2026-11-30T12:59:00.7536830Z 	at oracle.jdbc.driver.OracleDriver.connect(OracleDriver.java:693)
2026-11-30T12:59:00.7537000Z 	at io.agroal.pool.ConnectionFactory.createConnection(ConnectionFactory.java:225)
2026-11-30T12:59:00.7537184Z 	at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:580)
2026-11-30T12:59:00.7537368Z 	at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:561)
2026-11-30T12:59:00.7537538Z 	at java.base/java.util.concurrent.FutureTask.run(FutureTask.java:264)
2026-11-30T12:59:00.7537722Z 	at io.agroal.pool.util.PriorityScheduledExecutor.beforeExecute(PriorityScheduledExecutor.java:75)
2026-11-30T12:59:00.7537913Z 	at java.base/java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1134)
2026-11-30T12:59:00.7538112Z 	at java.base/java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:635)
2026-11-30T12:59:00.7538275Z 	at java.base/java.lang.Thread.run(Thread.java:833)
2026-11-30T12:59:00.7538496Z Caused by: java.io.IOException: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7538669Z 	at oracle.jdbc.driver.T4CConnection.handleLogonIOException(T4CConnection.java:1655)
2026-11-30T12:59:00.7538805Z 	... 14 more
2026-11-30T12:59:00.7538927Z Caused by: java.io.InterruptedIOException: Socket read interrupted
2026-11-30T12:59:00.7539093Z 	at oracle.net.nt.TimeoutSocketChannel.doBlockedRead(TimeoutSocketChannel.java:612)
2026-11-30T12:59:00.7539277Z 	at oracle.net.nt.TimeoutSocketChannel.read(TimeoutSocketChannel.java:536)
2026-11-30T12:59:00.7539447Z 	at oracle.net.ns.NSProtocolNIO.doSocketRead(NSProtocolNIO.java:1224)
2026-11-30T12:59:00.7539602Z 	at oracle.net.ns.NIOPacket.readNIOPacket(NIOPacket.java:436)
2026-11-30T12:59:00.7539770Z 	at oracle.net.ns.NSProtocolNIO.negotiateConnection(NSProtocolNIO.java:216)
2026-11-30T12:59:00.7540000Z 	at oracle.net.ns.NSProtocol.connect(NSProtocol.java:352)
2026-11-30T12:59:00.7540174Z 	at oracle.jdbc.driver.T4CConnection.connectNetworkSessionProtocol(T4CConnection.java:3419)
2026-11-30T12:59:00.7540356Z 	at oracle.jdbc.driver.T4CConnection.logon(T4CConnection.java:1018)
2026-11-30T12:59:00.7540484Z 	... 12 more
2026-11-30T12:59:00.7540522Z 
2026-11-30T12:59:00.7540894Z 2026-11-30 09:56:07,273 INFO  [ora.jdbc] (agroal-11) properties={LOCALE=en_US, DriverVersion=23.5.0.24.07, java.library.path: =/usr/java/packages/lib:/usr/lib64:/lib64:/lib:/usr/lib, java.class.path: =/deployments/quarkus-run.jar, java.version: =17.0.7}. 
2026-11-30T12:59:00.7541274Z 2026-11-30 09:56:08,225 WARN  [io.agr.pool] (agroal-11) Datasource '<default>': ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7541500Z https://docs.oracle.com/error-help/db/ora-17002/
2026-11-30T12:59:00.7541763Z 2026-11-30 09:56:12,271 INFO  [ora.jdbc] (agroal-11) entering args (oracle.jdbc.internal.AbstractConnectionBuilder$1@468f06ec)
2026-11-30T12:59:00.7542271Z 2026-11-30 09:56:18,223 INFO  [io.sma.health] (vert.x-eventloop-thread-1) SRHCK01001: Reporting health down status: {"status":"DOWN","checks":[{"name":"Database connections health check","status":"DOWN","data":{"<default>":"Unable to execute the validation check for the default DataSource: Acquisition timeout while waiting for new connection"}}]}
2026-11-30T12:59:00.7542611Z 2026-11-30 09:56:12,272 INFO  [ora.jdbc] (agroal-11) traceId=2DE06DDB. 
2026-11-30T12:59:00.7542825Z 2026-11-30 09:56:12,273 INFO  [ora.jdbc] (agroal-11) Session Attributes: 
2026-11-30T12:59:00.7542959Z sdu=8192, tdu=2097152
2026-11-30T12:59:00.7543350Z nt: host=cnpexdadvm01-scan8.extra.caixa.gov.br, port=1521, socketOptions={0=YES, 1=NO, 2=0, 38=TLS, 40=false, 11=/deployments/caixa-truststore-acteste-nprd.jks, 17=0, 18=false, 20=true, 23=40, 24=50, 25=0}
2026-11-30T12:59:00.7543548Z     socket=Socket[unconnected]
2026-11-30T12:59:00.7543811Z client profile={oracle.net.encryption_types_client=(), oracle.net.crypto_seed=, oracle.net.authentication_services=(), oracle.net.setFIPSMode=false, oracle.net.kerberos5_mutual_authentication=false, oracle.net.encryption_client=ACCEPTED, oracle.net.crypto_checksum_client=ACCEPTED, oracle.net.crypto_checksum_types_client=()}
2026-11-30T12:59:00.7544544Z connection options=[host=cnpexdadvm01-scan8.extra.caixa.gov.br port=1521 protocol=TCP service_name=ORAD01BC addr=(ADDRESS=(PROTOCOL=TCP)(HOST=cnpexdadvm01-scan8.extra.caixa.gov.br)(PORT=1521)) conn_data=(DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(PORT=1521)(HOST=10.116.101.27)(HOSTNAME=cnpexdadvm01-scan8.extra.caixa.gov.br))(CONNECT_DATA=(CID=(PROGRAM=QuarkusEntryPoint)(HOST=sidcx-backend-quarkus-des-458-xsqxh)(USER=1001))(SERVICE_NAME=ORAD01BC))) done=true]
2026-11-30T12:59:00.7544881Z onBreakReset=false, dataEOF=false, negotiatedOptions=0x0, connected=false
2026-11-30T12:59:00.7545026Z TTIINIT enabled=false, TTC cookie enabled=false
2026-11-30T12:59:00.7545083Z 
2026-11-30T12:59:00.7545282Z 2026-11-30 09:56:12,274 INFO  [ora.jdbc] (agroal-11) traceId=2DE06DDB, anoEnabled=true. 
2026-11-30T12:59:00.7545522Z 2026-11-30 09:56:12,275 FINEST [ora.jdbc] (agroal-11) 365 bytes written to the Socket.
2026-11-30T12:59:00.7545850Z 2026-11-30 09:56:17,271 INFO  [ora.jdbc] (agroal-11) Connection establishment interrupted externally, exiting.
2026-11-30T12:59:00.7546179Z 2026-11-30 09:56:17,272 INFO  [ora.jdbc] (agroal-11) throwing: java.sql.SQLRecoverableException: ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7546407Z https://docs.oracle.com/error-help/db/ora-17002/
2026-11-30T12:59:00.7546560Z 	at oracle.jdbc.driver.T4CConnection.handleLogonIOException(T4CConnection.java:1660)
2026-11-30T12:59:00.7546756Z 	at oracle.jdbc.driver.T4CConnection.handleLogonInterruptedIOException(T4CConnection.java:1521)
2026-11-30T12:59:00.7546937Z 	at oracle.jdbc.driver.T4CConnection.logon(T4CConnection.java:1134)
2026-11-30T12:59:00.7547176Z 	at oracle.jdbc.driver.PhysicalConnection.connect(PhysicalConnection.java:1206)
2026-11-30T12:59:00.7547359Z 	at oracle.jdbc.driver.T4CDriverExtension.getConnection(T4CDriverExtension.java:105)
2026-11-30T12:59:00.7547536Z 	at oracle.jdbc.driver.OracleDriver.connect(OracleDriver.java:886)
2026-11-30T12:59:00.7547700Z 	at oracle.jdbc.driver.OracleDriver.connect(OracleDriver.java:693)
2026-11-30T12:59:00.7547870Z 	at io.agroal.pool.ConnectionFactory.createConnection(ConnectionFactory.java:225)
2026-11-30T12:59:00.7548053Z 	at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:580)
2026-11-30T12:59:00.7548237Z 	at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:561)
2026-11-30T12:59:00.7548411Z 	at java.base/java.util.concurrent.FutureTask.run(FutureTask.java:264)
2026-11-30T12:59:00.7548586Z 	at io.agroal.pool.util.PriorityScheduledExecutor.beforeExecute(PriorityScheduledExecutor.java:75)
2026-11-30T12:59:00.7548781Z 	at java.base/java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1134)
2026-11-30T12:59:00.7548976Z 	at java.base/java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:635)
2026-11-30T12:59:00.7549142Z 	at java.base/java.lang.Thread.run(Thread.java:833)
2026-11-30T12:59:00.7549295Z Caused by: java.io.IOException: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7549469Z 	at oracle.jdbc.driver.T4CConnection.handleLogonIOException(T4CConnection.java:1655)
2026-11-30T12:59:00.7549602Z 	... 14 more
2026-11-30T12:59:00.7549723Z Caused by: java.io.InterruptedIOException: Socket read interrupted
2026-11-30T12:59:00.7549891Z 	at oracle.net.nt.TimeoutSocketChannel.doBlockedRead(TimeoutSocketChannel.java:612)
2026-11-30T12:59:00.7550072Z 	at oracle.net.nt.TimeoutSocketChannel.read(TimeoutSocketChannel.java:536)
2026-11-30T12:59:00.7550234Z 	at oracle.net.ns.NSProtocolNIO.doSocketRead(NSProtocolNIO.java:1224)
2026-11-30T12:59:00.7550394Z 	at oracle.net.ns.NIOPacket.readNIOPacket(NIOPacket.java:436)
2026-11-30T12:59:00.7550560Z 	at oracle.net.ns.NSProtocolNIO.negotiateConnection(NSProtocolNIO.java:216)
2026-11-30T12:59:00.7550723Z 	at oracle.net.ns.NSProtocol.connect(NSProtocol.java:352)
2026-11-30T12:59:00.7550900Z 	at oracle.jdbc.driver.T4CConnection.connectNetworkSessionProtocol(T4CConnection.java:3419)
2026-11-30T12:59:00.7551077Z 	at oracle.jdbc.driver.T4CConnection.logon(T4CConnection.java:1018)
2026-11-30T12:59:00.7551205Z 	... 12 more
2026-11-30T12:59:00.7551243Z 
2026-11-30T12:59:00.7551615Z 2026-11-30 09:56:17,273 INFO  [ora.jdbc] (agroal-11) properties={LOCALE=en_US, DriverVersion=23.5.0.24.07, java.library.path: =/usr/java/packages/lib:/usr/lib64:/lib64:/lib:/usr/lib, java.class.path: =/deployments/quarkus-run.jar, java.version: =17.0.7}. 
2026-11-30T12:59:00.7551991Z 2026-11-30 09:56:18,224 WARN  [io.agr.pool] (agroal-11) Datasource '<default>': ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7552212Z https://docs.oracle.com/error-help/db/ora-17002/
2026-11-30T12:59:00.7552525Z 2026-11-30 09:56:22,271 INFO  [ora.jdbc] (agroal-11) entering args (oracle.jdbc.internal.AbstractConnectionBuilder$1@b10bee7)
2026-11-30T12:59:00.7552846Z 2026-11-30 09:56:22,272 INFO  [ora.jdbc] (agroal-11) traceId=3F57050D. 
2026-11-30T12:59:00.7553064Z 2026-11-30 09:56:22,273 INFO  [ora.jdbc] (agroal-11) Session Attributes: 
2026-11-30T12:59:00.7553262Z sdu=8192, tdu=2097152
2026-11-30T12:59:00.7553588Z nt: host=cnpexdadvm01-scan8.extra.caixa.gov.br, port=1521, socketOptions={0=YES, 1=NO, 2=0, 38=TLS, 40=false, 11=/deployments/caixa-truststore-acteste-nprd.jks, 17=0, 18=false, 20=true, 23=40, 24=50, 25=0}
2026-11-30T12:59:00.7553779Z     socket=Socket[unconnected]
2026-11-30T12:59:00.7554042Z client profile={oracle.net.encryption_types_client=(), oracle.net.crypto_seed=, oracle.net.authentication_services=(), oracle.net.setFIPSMode=false, oracle.net.kerberos5_mutual_authentication=false, oracle.net.encryption_client=ACCEPTED, oracle.net.crypto_checksum_client=ACCEPTED, oracle.net.crypto_checksum_types_client=()}
2026-11-30T12:59:00.7554902Z connection options=[host=cnpexdadvm01-scan8.extra.caixa.gov.br port=1521 protocol=TCP service_name=ORAD01BC addr=(ADDRESS=(PROTOCOL=TCP)(HOST=cnpexdadvm01-scan8.extra.caixa.gov.br)(PORT=1521)) conn_data=(DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(PORT=1521)(HOST=10.116.101.27)(HOSTNAME=cnpexdadvm01-scan8.extra.caixa.gov.br))(CONNECT_DATA=(CID=(PROGRAM=QuarkusEntryPoint)(HOST=sidcx-backend-quarkus-des-458-xsqxh)(USER=1001))(SERVICE_NAME=ORAD01BC))) done=true]
2026-11-30T12:59:00.7555262Z onBreakReset=false, dataEOF=false, negotiatedOptions=0x0, connected=false
2026-11-30T12:59:00.7555399Z TTIINIT enabled=false, TTC cookie enabled=false
2026-11-30T12:59:00.7555469Z 
2026-11-30T12:59:00.7555672Z 2026-11-30 09:56:22,274 INFO  [ora.jdbc] (agroal-11) traceId=3F57050D, anoEnabled=true. 
2026-11-30T12:59:00.7556163Z 2026-11-30 09:56:28,223 INFO  [io.sma.health] (vert.x-eventloop-thread-0) SRHCK01001: Reporting health down status: {"status":"DOWN","checks":[{"name":"Database connections health check","status":"DOWN","data":{"<default>":"Unable to execute the validation check for the default DataSource: Acquisition timeout while waiting for new connection"}}]}
2026-11-30T12:59:00.7556525Z 2026-11-30 09:56:22,275 FINEST [ora.jdbc] (agroal-11) 365 bytes written to the Socket.
2026-11-30T12:59:00.7556784Z 2026-11-30 09:56:27,271 INFO  [ora.jdbc] (agroal-11) Connection establishment interrupted externally, exiting.
2026-11-30T12:59:00.7557115Z 2026-11-30 09:56:27,272 INFO  [ora.jdbc] (agroal-11) throwing: java.sql.SQLRecoverableException: ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7557340Z https://docs.oracle.com/error-help/db/ora-17002/
2026-11-30T12:59:00.7557506Z 	at oracle.jdbc.driver.T4CConnection.handleLogonIOException(T4CConnection.java:1660)
2026-11-30T12:59:00.7557701Z 	at oracle.jdbc.driver.T4CConnection.handleLogonInterruptedIOException(T4CConnection.java:1521)
2026-11-30T12:59:00.7557885Z 	at oracle.jdbc.driver.T4CConnection.logon(T4CConnection.java:1134)
2026-11-30T12:59:00.7558060Z 	at oracle.jdbc.driver.PhysicalConnection.connect(PhysicalConnection.java:1206)
2026-11-30T12:59:00.7558247Z 	at oracle.jdbc.driver.T4CDriverExtension.getConnection(T4CDriverExtension.java:105)
2026-11-30T12:59:00.7558423Z 	at oracle.jdbc.driver.OracleDriver.connect(OracleDriver.java:886)
2026-11-30T12:59:00.7558590Z 	at oracle.jdbc.driver.OracleDriver.connect(OracleDriver.java:693)
2026-11-30T12:59:00.7558766Z 	at io.agroal.pool.ConnectionFactory.createConnection(ConnectionFactory.java:225)
2026-11-30T12:59:00.7558954Z 	at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:580)
2026-11-30T12:59:00.7559134Z 	at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:561)
2026-11-30T12:59:00.7559310Z 	at java.base/java.util.concurrent.FutureTask.run(FutureTask.java:264)
2026-11-30T12:59:00.7559499Z 	at io.agroal.pool.util.PriorityScheduledExecutor.beforeExecute(PriorityScheduledExecutor.java:75)
2026-11-30T12:59:00.7559707Z 	at java.base/java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1134)
2026-11-30T12:59:00.7559966Z 	at java.base/java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:635)
2026-11-30T12:59:00.7560132Z 	at java.base/java.lang.Thread.run(Thread.java:833)
2026-11-30T12:59:00.7560289Z Caused by: java.io.IOException: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7560464Z 	at oracle.jdbc.driver.T4CConnection.handleLogonIOException(T4CConnection.java:1655)
2026-11-30T12:59:00.7560599Z 	... 14 more
2026-11-30T12:59:00.7560722Z Caused by: java.io.InterruptedIOException: Socket read interrupted
2026-11-30T12:59:00.7560882Z 	at oracle.net.nt.TimeoutSocketChannel.doBlockedRead(TimeoutSocketChannel.java:612)
2026-11-30T12:59:00.7561065Z 	at oracle.net.nt.TimeoutSocketChannel.read(TimeoutSocketChannel.java:536)
2026-11-30T12:59:00.7561237Z 	at oracle.net.ns.NSProtocolNIO.doSocketRead(NSProtocolNIO.java:1224)
2026-11-30T12:59:00.7561455Z 	at oracle.net.ns.NIOPacket.readNIOPacket(NIOPacket.java:436)
2026-11-30T12:59:00.7561622Z 	at oracle.net.ns.NSProtocolNIO.negotiateConnection(NSProtocolNIO.java:216)
2026-11-30T12:59:00.7561786Z 	at oracle.net.ns.NSProtocol.connect(NSProtocol.java:352)
2026-11-30T12:59:00.7561957Z 	at oracle.jdbc.driver.T4CConnection.connectNetworkSessionProtocol(T4CConnection.java:3419)
2026-11-30T12:59:00.7562136Z 	at oracle.jdbc.driver.T4CConnection.logon(T4CConnection.java:1018)
2026-11-30T12:59:00.7562262Z 	... 12 more
2026-11-30T12:59:00.7562300Z 
2026-11-30T12:59:00.7562678Z 2026-11-30 09:56:27,273 INFO  [ora.jdbc] (agroal-11) properties={LOCALE=en_US, DriverVersion=23.5.0.24.07, java.library.path: =/usr/java/packages/lib:/usr/lib64:/lib64:/lib:/usr/lib, java.class.path: =/deployments/quarkus-run.jar, java.version: =17.0.7}. 
2026-11-30T12:59:00.7563058Z 2026-11-30 09:56:28,224 WARN  [io.agr.pool] (agroal-11) Datasource '<default>': ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7563351Z https://docs.oracle.com/error-help/db/ora-17002/
2026-11-30T12:59:00.7563607Z 2026-11-30 09:56:32,271 INFO  [ora.jdbc] (agroal-11) entering args (oracle.jdbc.internal.AbstractConnectionBuilder$1@1bf9a771)
2026-11-30T12:59:00.7564107Z 2026-11-30 09:56:38,223 INFO  [io.sma.health] (vert.x-eventloop-thread-1) SRHCK01001: Reporting health down status: {"status":"DOWN","checks":[{"name":"Database connections health check","status":"DOWN","data":{"<default>":"Unable to execute the validation check for the default DataSource: Acquisition timeout while waiting for new connection"}}]}
2026-11-30T12:59:00.7564433Z 2026-11-30 09:56:32,272 INFO  [ora.jdbc] (agroal-11) traceId=A48FA92. 
2026-11-30T12:59:00.7564653Z 2026-11-30 09:56:32,273 INFO  [ora.jdbc] (agroal-11) Session Attributes: 
2026-11-30T12:59:00.7564782Z sdu=8192, tdu=2097152
2026-11-30T12:59:00.7565096Z nt: host=cnpexdadvm01-scan8.extra.caixa.gov.br, port=1521, socketOptions={0=YES, 1=NO, 2=0, 38=TLS, 40=false, 11=/deployments/caixa-truststore-acteste-nprd.jks, 17=0, 18=false, 20=true, 23=40, 24=50, 25=0}
2026-11-30T12:59:00.7565288Z     socket=Socket[unconnected]
2026-11-30T12:59:00.7565545Z client profile={oracle.net.encryption_types_client=(), oracle.net.crypto_seed=, oracle.net.authentication_services=(), oracle.net.setFIPSMode=false, oracle.net.kerberos5_mutual_authentication=false, oracle.net.encryption_client=ACCEPTED, oracle.net.crypto_checksum_client=ACCEPTED, oracle.net.crypto_checksum_types_client=()}
2026-11-30T12:59:00.7566253Z connection options=[host=cnpexdadvm01-scan8.extra.caixa.gov.br port=1521 protocol=TCP service_name=ORAD01BC addr=(ADDRESS=(PROTOCOL=TCP)(HOST=cnpexdadvm01-scan8.extra.caixa.gov.br)(PORT=1521)) conn_data=(DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(PORT=1521)(HOST=10.116.101.27)(HOSTNAME=cnpexdadvm01-scan8.extra.caixa.gov.br))(CONNECT_DATA=(CID=(PROGRAM=QuarkusEntryPoint)(HOST=sidcx-backend-quarkus-des-458-xsqxh)(USER=1001))(SERVICE_NAME=ORAD01BC))) done=true]
2026-11-30T12:59:00.7566592Z onBreakReset=false, dataEOF=false, negotiatedOptions=0x0, connected=false
2026-11-30T12:59:00.7566727Z TTIINIT enabled=false, TTC cookie enabled=false
2026-11-30T12:59:00.7566865Z 
2026-11-30T12:59:00.7567072Z 2026-11-30 09:56:32,274 INFO  [ora.jdbc] (agroal-11) traceId=A48FA92, anoEnabled=true. 
2026-11-30T12:59:00.7567314Z 2026-11-30 09:56:32,275 FINEST [ora.jdbc] (agroal-11) 365 bytes written to the Socket.
2026-11-30T12:59:00.7567563Z 2026-11-30 09:56:37,271 INFO  [ora.jdbc] (agroal-11) Connection establishment interrupted externally, exiting.
2026-11-30T12:59:00.7567893Z 2026-11-30 09:56:37,272 INFO  [ora.jdbc] (agroal-11) throwing: java.sql.SQLRecoverableException: ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7568124Z https://docs.oracle.com/error-help/db/ora-17002/
2026-11-30T12:59:00.7568283Z 	at oracle.jdbc.driver.T4CConnection.handleLogonIOException(T4CConnection.java:1660)
2026-11-30T12:59:00.7568473Z 	at oracle.jdbc.driver.T4CConnection.handleLogonInterruptedIOException(T4CConnection.java:1521)
2026-11-30T12:59:00.7568714Z 	at oracle.jdbc.driver.T4CConnection.logon(T4CConnection.java:1134)
2026-11-30T12:59:00.7568891Z 	at oracle.jdbc.driver.PhysicalConnection.connect(PhysicalConnection.java:1206)
2026-11-30T12:59:00.7569073Z 	at oracle.jdbc.driver.T4CDriverExtension.getConnection(T4CDriverExtension.java:105)
2026-11-30T12:59:00.7569250Z 	at oracle.jdbc.driver.OracleDriver.connect(OracleDriver.java:886)
2026-11-30T12:59:00.7569415Z 	at oracle.jdbc.driver.OracleDriver.connect(OracleDriver.java:693)
2026-11-30T12:59:00.7569590Z 	at io.agroal.pool.ConnectionFactory.createConnection(ConnectionFactory.java:225)
2026-11-30T12:59:00.7569766Z 	at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:580)
2026-11-30T12:59:00.7569958Z 	at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:561)
2026-11-30T12:59:00.7570143Z 	at java.base/java.util.concurrent.FutureTask.run(FutureTask.java:264)
2026-11-30T12:59:00.7570336Z 	at io.agroal.pool.util.PriorityScheduledExecutor.beforeExecute(PriorityScheduledExecutor.java:75)
2026-11-30T12:59:00.7570536Z 	at java.base/java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1134)
2026-11-30T12:59:00.7570734Z 	at java.base/java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:635)
2026-11-30T12:59:00.7570902Z 	at java.base/java.lang.Thread.run(Thread.java:833)
2026-11-30T12:59:00.7571056Z Caused by: java.io.IOException: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7571229Z 	at oracle.jdbc.driver.T4CConnection.handleLogonIOException(T4CConnection.java:1655)
2026-11-30T12:59:00.7571363Z 	... 14 more
2026-11-30T12:59:00.7571479Z Caused by: java.io.InterruptedIOException: Socket read interrupted
2026-11-30T12:59:00.7571649Z 	at oracle.net.nt.TimeoutSocketChannel.doBlockedRead(TimeoutSocketChannel.java:612)
2026-11-30T12:59:00.7571836Z 	at oracle.net.nt.TimeoutSocketChannel.read(TimeoutSocketChannel.java:536)
2026-11-30T12:59:00.7572008Z 	at oracle.net.ns.NSProtocolNIO.doSocketRead(NSProtocolNIO.java:1224)
2026-11-30T12:59:00.7572168Z 	at oracle.net.ns.NIOPacket.readNIOPacket(NIOPacket.java:436)
2026-11-30T12:59:00.7572336Z 	at oracle.net.ns.NSProtocolNIO.negotiateConnection(NSProtocolNIO.java:216)
2026-11-30T12:59:00.7572500Z 	at oracle.net.ns.NSProtocol.connect(NSProtocol.java:352)
2026-11-30T12:59:00.7572676Z 	at oracle.jdbc.driver.T4CConnection.connectNetworkSessionProtocol(T4CConnection.java:3419)
2026-11-30T12:59:00.7572853Z 	at oracle.jdbc.driver.T4CConnection.logon(T4CConnection.java:1018)
2026-11-30T12:59:00.7572979Z 	... 12 more
2026-11-30T12:59:00.7573018Z 
2026-11-30T12:59:00.7573456Z 2026-11-30 09:56:37,273 INFO  [ora.jdbc] (agroal-11) properties={LOCALE=en_US, DriverVersion=23.5.0.24.07, java.library.path: =/usr/java/packages/lib:/usr/lib64:/lib64:/lib:/usr/lib, java.class.path: =/deployments/quarkus-run.jar, java.version: =17.0.7}. 
2026-11-30T12:59:00.7573845Z 2026-11-30 09:56:38,224 WARN  [io.agr.pool] (agroal-11) Datasource '<default>': ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7574071Z https://docs.oracle.com/error-help/db/ora-17002/
2026-11-30T12:59:00.7574401Z 2026-11-30 09:56:37,274 INFO  [ora.jdbc] (agroal-11) entering args (oracle.jdbc.internal.AbstractConnectionBuilder$1@2e691a2)
2026-11-30T12:59:00.7574630Z 2026-11-30 09:56:37,275 INFO  [ora.jdbc] (agroal-11) traceId=368EFB03. 
2026-11-30T12:59:00.7574917Z 2026-11-30 09:56:37,276 INFO  [ora.jdbc] (agroal-11) throwing: java.sql.SQLRecoverableException: ORA-17002: I/O error: , Authentication lapse 0 ms.
2026-11-30T12:59:00.7575134Z https://docs.oracle.com/error-help/db/ora-17002/
2026-11-30T12:59:00.7575297Z 	at oracle.jdbc.driver.T4CConnection.handleLogonIOException(T4CConnection.java:1660)
2026-11-30T12:59:00.7575491Z 	at oracle.jdbc.driver.T4CConnection.handleLogonInterruptedIOException(T4CConnection.java:1521)
2026-11-30T12:59:00.7575669Z 	at oracle.jdbc.driver.T4CConnection.logon(T4CConnection.java:1134)
2026-11-30T12:59:00.7575914Z 	at oracle.jdbc.driver.PhysicalConnection.connect(PhysicalConnection.java:1206)
2026-11-30T12:59:00.7576098Z 	at oracle.jdbc.driver.T4CDriverExtension.getConnection(T4CDriverExtension.java:105)
2026-11-30T12:59:00.7576277Z 	at oracle.jdbc.driver.OracleDriver.connect(OracleDriver.java:886)
2026-11-30T12:59:00.7576440Z 	at oracle.jdbc.driver.OracleDriver.connect(OracleDriver.java:693)
2026-11-30T12:59:00.7576609Z 	at io.agroal.pool.ConnectionFactory.createConnection(ConnectionFactory.java:225)
2026-11-30T12:59:00.7576785Z 	at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:580)
2026-11-30T12:59:00.7576974Z 	at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:561)
2026-11-30T12:59:00.7577146Z 	at java.base/java.util.concurrent.FutureTask.run(FutureTask.java:264)
2026-11-30T12:59:00.7577327Z 	at io.agroal.pool.util.PriorityScheduledExecutor.beforeExecute(PriorityScheduledExecutor.java:75)
2026-11-30T12:59:00.7577528Z 	at java.base/java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1134)
2026-11-30T12:59:00.7577722Z 	at java.base/java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:635)
2026-11-30T12:59:00.7577889Z 	at java.base/java.lang.Thread.run(Thread.java:833)
2026-11-30T12:59:00.7578030Z Caused by: java.io.IOException: , Authentication lapse 0 ms.
2026-11-30T12:59:00.7578196Z 	at oracle.jdbc.driver.T4CConnection.handleLogonIOException(T4CConnection.java:1655)
2026-11-30T12:59:00.7578334Z 	... 14 more
2026-11-30T12:59:00.7578437Z Caused by: java.io.InterruptedIOException: 
2026-11-30T12:59:00.7578600Z 	at oracle.net.nt.TcpNTAdapter.handleEstablishSocketException(TcpNTAdapter.java:401)
2026-11-30T12:59:00.7578778Z 	at oracle.net.nt.TcpNTAdapter.establishSocket(TcpNTAdapter.java:346)
2026-11-30T12:59:00.7578943Z 	at oracle.net.nt.TcpNTAdapter.connect(TcpNTAdapter.java:224)
2026-11-30T12:59:00.7579100Z 	at oracle.net.nt.ConnOption.connect(ConnOption.java:332)
2026-11-30T12:59:00.7579265Z 	at oracle.net.nt.ConnStrategy.executeConnOption(ConnStrategy.java:1222)
2026-11-30T12:59:00.7579431Z 	at oracle.net.nt.ConnStrategy.execute(ConnStrategy.java:761)
2026-11-30T12:59:00.7579604Z 	at oracle.net.resolver.AddrResolution.resolveAndExecute(AddrResolution.java:711)
2026-11-30T12:59:00.7579775Z 	at oracle.net.ns.NSProtocol.establishConnection(NSProtocol.java:959)
2026-11-30T12:59:00.7579924Z 	at oracle.net.ns.NSProtocol.connect(NSProtocol.java:328)
2026-11-30T12:59:00.7580102Z 	at oracle.jdbc.driver.T4CConnection.connectNetworkSessionProtocol(T4CConnection.java:3419)
2026-11-30T12:59:00.7580281Z 	at oracle.jdbc.driver.T4CConnection.logon(T4CConnection.java:1018)
2026-11-30T12:59:00.7580406Z 	... 12 more
2026-11-30T12:59:00.7580527Z Caused by: java.io.InterruptedIOException: Socket read interrupted
2026-11-30T12:59:00.7580698Z 	at oracle.net.nt.TimeoutSocketChannel.initializeSocketChannel(TimeoutSocketChannel.java:278)
2026-11-30T12:59:00.7580889Z 	at oracle.net.nt.TimeoutSocketChannel.connect(TimeoutSocketChannel.java:235)
2026-11-30T12:59:00.7581070Z 	at oracle.net.nt.TimeoutSocketChannel.<init>(TimeoutSocketChannel.java:202)
2026-11-30T12:59:00.7581239Z 	at oracle.net.nt.TcpNTAdapter.establishSocket(TcpNTAdapter.java:335)
2026-11-30T12:59:00.7581441Z 	... 21 more
2026-11-30T12:59:00.7581480Z 
2026-11-30T12:59:00.7581850Z 2026-11-30 09:56:37,277 INFO  [ora.jdbc] (agroal-11) properties={LOCALE=en_US, DriverVersion=23.5.0.24.07, java.library.path: =/usr/java/packages/lib:/usr/lib64:/lib64:/lib:/usr/lib, java.class.path: =/deployments/quarkus-run.jar, java.version: =17.0.7}. 
2026-11-30T12:59:00.7582209Z 2026-11-30 09:56:38,227 WARN  [io.agr.pool] (agroal-11) Datasource '<default>': ORA-17002: I/O error: , Authentication lapse 0 ms.
2026-11-30T12:59:00.7582477Z https://docs.oracle.com/error-help/db/ora-17002/
2026-11-30T12:59:00.7582989Z 2026-11-30 09:56:38,228 INFO  [io.sma.health] (vert.x-eventloop-thread-1) SRHCK01001: Reporting health down status: {"status":"DOWN","checks":[{"name":"Database connections health check","status":"DOWN","data":{"<default>":"Unable to execute the validation check for the default DataSource: ORA-17002: I/O error: , Authentication lapse 0 ms.\nhttps://docs.oracle.com/error-help/db/ora-17002/"}}]}
2026-11-30T12:59:00.7583813Z 2026-11-30 09:56:48,223 INFO  [io.sma.health] (vert.x-eventloop-thread-0) SRHCK01001: Reporting health down status: {"status":"DOWN","checks":[{"name":"Database connections health check","status":"DOWN","data":{"<default>":"Unable to execute the validation check for the default DataSource: Acquisition timeout while waiting for new connection"}}]}
2026-11-30T12:59:00.7584192Z 2026-11-30 09:56:42,271 INFO  [ora.jdbc] (agroal-11) entering args (oracle.jdbc.internal.AbstractConnectionBuilder$1@5f52080d)
2026-11-30T12:59:00.7584430Z 2026-11-30 09:56:42,272 INFO  [ora.jdbc] (agroal-11) traceId=5203B6C8. 
2026-11-30T12:59:00.7584646Z 2026-11-30 09:56:42,273 INFO  [ora.jdbc] (agroal-11) Session Attributes: 
2026-11-30T12:59:00.7584779Z sdu=8192, tdu=2097152
2026-11-30T12:59:00.7585090Z nt: host=cnpexdadvm01-scan8.extra.caixa.gov.br, port=1521, socketOptions={0=YES, 1=NO, 2=0, 38=TLS, 40=false, 11=/deployments/caixa-truststore-acteste-nprd.jks, 17=0, 18=false, 20=true, 23=40, 24=50, 25=0}
2026-11-30T12:59:00.7585283Z     socket=Socket[unconnected]
2026-11-30T12:59:00.7585547Z client profile={oracle.net.encryption_types_client=(), oracle.net.crypto_seed=, oracle.net.authentication_services=(), oracle.net.setFIPSMode=false, oracle.net.kerberos5_mutual_authentication=false, oracle.net.encryption_client=ACCEPTED, oracle.net.crypto_checksum_client=ACCEPTED, oracle.net.crypto_checksum_types_client=()}
2026-11-30T12:59:00.7586256Z connection options=[host=cnpexdadvm01-scan8.extra.caixa.gov.br port=1521 protocol=TCP service_name=ORAD01BC addr=(ADDRESS=(PROTOCOL=TCP)(HOST=cnpexdadvm01-scan8.extra.caixa.gov.br)(PORT=1521)) conn_data=(DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(PORT=1521)(HOST=10.116.101.25)(HOSTNAME=cnpexdadvm01-scan8.extra.caixa.gov.br))(CONNECT_DATA=(CID=(PROGRAM=QuarkusEntryPoint)(HOST=sidcx-backend-quarkus-des-458-xsqxh)(USER=1001))(SERVICE_NAME=ORAD01BC))) done=true]
2026-11-30T12:59:00.7586602Z onBreakReset=false, dataEOF=false, negotiatedOptions=0x0, connected=false
2026-11-30T12:59:00.7586749Z TTIINIT enabled=false, TTC cookie enabled=false
2026-11-30T12:59:00.7586814Z 
2026-11-30T12:59:00.7587009Z 2026-11-30 09:56:42,274 INFO  [ora.jdbc] (agroal-11) traceId=5203B6C8, anoEnabled=true. 
2026-11-30T12:59:00.7587237Z 2026-11-30 09:56:42,275 FINEST [ora.jdbc] (agroal-11) 365 bytes written to the Socket.
2026-11-30T12:59:00.7587492Z 2026-11-30 09:56:47,271 INFO  [ora.jdbc] (agroal-11) Connection establishment interrupted externally, exiting.
2026-11-30T12:59:00.7587821Z 2026-11-30 09:56:47,272 INFO  [ora.jdbc] (agroal-11) throwing: java.sql.SQLRecoverableException: ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7588056Z https://docs.oracle.com/error-help/db/ora-17002/
2026-11-30T12:59:00.7588224Z 	at oracle.jdbc.driver.T4CConnection.handleLogonIOException(T4CConnection.java:1660)
2026-11-30T12:59:00.7588418Z 	at oracle.jdbc.driver.T4CConnection.handleLogonInterruptedIOException(T4CConnection.java:1521)
2026-11-30T12:59:00.7588669Z 	at oracle.jdbc.driver.T4CConnection.logon(T4CConnection.java:1134)
2026-11-30T12:59:00.7588842Z 	at oracle.jdbc.driver.PhysicalConnection.connect(PhysicalConnection.java:1206)
2026-11-30T12:59:00.7589023Z 	at oracle.jdbc.driver.T4CDriverExtension.getConnection(T4CDriverExtension.java:105)
2026-11-30T12:59:00.7589199Z 	at oracle.jdbc.driver.OracleDriver.connect(OracleDriver.java:886)
2026-11-30T12:59:00.7589451Z 	at oracle.jdbc.driver.OracleDriver.connect(OracleDriver.java:693)
2026-11-30T12:59:00.7589619Z 	at io.agroal.pool.ConnectionFactory.createConnection(ConnectionFactory.java:225)
2026-11-30T12:59:00.7589802Z 	at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:580)
2026-11-30T12:59:00.7589990Z 	at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:561)
2026-11-30T12:59:00.7590232Z 	at java.base/java.util.concurrent.FutureTask.run(FutureTask.java:264)
2026-11-30T12:59:00.7590416Z 	at io.agroal.pool.util.PriorityScheduledExecutor.beforeExecute(PriorityScheduledExecutor.java:75)
2026-11-30T12:59:00.7590616Z 	at java.base/java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1134)
2026-11-30T12:59:00.7590811Z 	at java.base/java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:635)
2026-11-30T12:59:00.7590975Z 	at java.base/java.lang.Thread.run(Thread.java:833)
2026-11-30T12:59:00.7591129Z Caused by: java.io.IOException: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7591302Z 	at oracle.jdbc.driver.T4CConnection.handleLogonIOException(T4CConnection.java:1655)
2026-11-30T12:59:00.7591436Z 	... 14 more
2026-11-30T12:59:00.7591552Z Caused by: java.io.InterruptedIOException: Socket read interrupted
2026-11-30T12:59:00.7591722Z 	at oracle.net.nt.TimeoutSocketChannel.doBlockedRead(TimeoutSocketChannel.java:612)
2026-11-30T12:59:00.7591905Z 	at oracle.net.nt.TimeoutSocketChannel.read(TimeoutSocketChannel.java:536)
2026-11-30T12:59:00.7592076Z 	at oracle.net.ns.NSProtocolNIO.doSocketRead(NSProtocolNIO.java:1224)
2026-11-30T12:59:00.7592239Z 	at oracle.net.ns.NIOPacket.readNIOPacket(NIOPacket.java:436)
2026-11-30T12:59:00.7592407Z 	at oracle.net.ns.NSProtocolNIO.negotiateConnection(NSProtocolNIO.java:216)
2026-11-30T12:59:00.7592570Z 	at oracle.net.ns.NSProtocol.connect(NSProtocol.java:352)
2026-11-30T12:59:00.7592825Z 	at oracle.jdbc.driver.T4CConnection.connectNetworkSessionProtocol(T4CConnection.java:3419)
2026-11-30T12:59:00.7593013Z 	at oracle.jdbc.driver.T4CConnection.logon(T4CConnection.java:1018)
2026-11-30T12:59:00.7593198Z 	... 12 more
2026-11-30T12:59:00.7593248Z 
2026-11-30T12:59:00.7593665Z 2026-11-30 09:56:47,273 INFO  [ora.jdbc] (agroal-11) properties={LOCALE=en_US, DriverVersion=23.5.0.24.07, java.library.path: =/usr/java/packages/lib:/usr/lib64:/lib64:/lib:/usr/lib, java.class.path: =/deployments/quarkus-run.jar, java.version: =17.0.7}. 
2026-11-30T12:59:00.7594062Z 2026-11-30 09:56:48,225 WARN  [io.agr.pool] (agroal-11) Datasource '<default>': ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7594295Z https://docs.oracle.com/error-help/db/ora-17002/
2026-11-30T12:59:00.7594556Z 2026-11-30 09:56:52,271 INFO  [ora.jdbc] (agroal-11) entering args (oracle.jdbc.internal.AbstractConnectionBuilder$1@635cb87c)
2026-11-30T12:59:00.7595053Z 2026-11-30 09:56:58,223 INFO  [io.sma.health] (vert.x-eventloop-thread-1) SRHCK01001: Reporting health down status: {"status":"DOWN","checks":[{"name":"Database connections health check","status":"DOWN","data":{"<default>":"Unable to execute the validation check for the default DataSource: Acquisition timeout while waiting for new connection"}}]}
2026-11-30T12:59:00.7595405Z 2026-11-30 09:56:52,272 INFO  [ora.jdbc] (agroal-11) traceId=3EFE7F5F. 
2026-11-30T12:59:00.7595614Z 2026-11-30 09:56:52,273 INFO  [ora.jdbc] (agroal-11) Session Attributes: 
2026-11-30T12:59:00.7595748Z sdu=8192, tdu=2097152
2026-11-30T12:59:00.7596081Z nt: host=cnpexdadvm01-scan8.extra.caixa.gov.br, port=1521, socketOptions={0=YES, 1=NO, 2=0, 38=TLS, 40=false, 11=/deployments/caixa-truststore-acteste-nprd.jks, 17=0, 18=false, 20=true, 23=40, 24=50, 25=0}
2026-11-30T12:59:00.7596345Z     socket=Socket[unconnected]
2026-11-30T12:59:00.7596608Z client profile={oracle.net.encryption_types_client=(), oracle.net.crypto_seed=, oracle.net.authentication_services=(), oracle.net.setFIPSMode=false, oracle.net.kerberos5_mutual_authentication=false, oracle.net.encryption_client=ACCEPTED, oracle.net.crypto_checksum_client=ACCEPTED, oracle.net.crypto_checksum_types_client=()}
2026-11-30T12:59:00.7597315Z connection options=[host=cnpexdadvm01-scan8.extra.caixa.gov.br port=1521 protocol=TCP service_name=ORAD01BC addr=(ADDRESS=(PROTOCOL=TCP)(HOST=cnpexdadvm01-scan8.extra.caixa.gov.br)(PORT=1521)) conn_data=(DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(PORT=1521)(HOST=10.116.101.25)(HOSTNAME=cnpexdadvm01-scan8.extra.caixa.gov.br))(CONNECT_DATA=(CID=(PROGRAM=QuarkusEntryPoint)(HOST=sidcx-backend-quarkus-des-458-xsqxh)(USER=1001))(SERVICE_NAME=ORAD01BC))) done=true]
2026-11-30T12:59:00.7597706Z onBreakReset=false, dataEOF=false, negotiatedOptions=0x0, connected=false
2026-11-30T12:59:00.7597853Z TTIINIT enabled=false, TTC cookie enabled=false
2026-11-30T12:59:00.7597917Z 
2026-11-30T12:59:00.7598111Z 2026-11-30 09:56:52,274 INFO  [ora.jdbc] (agroal-11) traceId=3EFE7F5F, anoEnabled=true. 
2026-11-30T12:59:00.7598349Z 2026-11-30 09:56:52,275 FINEST [ora.jdbc] (agroal-11) 365 bytes written to the Socket.
2026-11-30T12:59:00.7598605Z 2026-11-30 09:56:57,271 INFO  [ora.jdbc] (agroal-11) Connection establishment interrupted externally, exiting.
2026-11-30T12:59:00.7598937Z 2026-11-30 09:56:57,272 INFO  [ora.jdbc] (agroal-11) throwing: java.sql.SQLRecoverableException: ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7599168Z https://docs.oracle.com/error-help/db/ora-17002/
2026-11-30T12:59:00.7599332Z 	at oracle.jdbc.driver.T4CConnection.handleLogonIOException(T4CConnection.java:1660)
2026-11-30T12:59:00.7599532Z 	at oracle.jdbc.driver.T4CConnection.handleLogonInterruptedIOException(T4CConnection.java:1521)
2026-11-30T12:59:00.7599716Z 	at oracle.jdbc.driver.T4CConnection.logon(T4CConnection.java:1134)
2026-11-30T12:59:00.7599893Z 	at oracle.jdbc.driver.PhysicalConnection.connect(PhysicalConnection.java:1206)
2026-11-30T12:59:00.7600078Z 	at oracle.jdbc.driver.T4CDriverExtension.getConnection(T4CDriverExtension.java:105)
2026-11-30T12:59:00.7600257Z 	at oracle.jdbc.driver.OracleDriver.connect(OracleDriver.java:886)
2026-11-30T12:59:00.7600413Z 	at oracle.jdbc.driver.OracleDriver.connect(OracleDriver.java:693)
2026-11-30T12:59:00.7600586Z 	at io.agroal.pool.ConnectionFactory.createConnection(ConnectionFactory.java:225)
2026-11-30T12:59:00.7600769Z 	at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:580)
2026-11-30T12:59:00.7600958Z 	at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:561)
2026-11-30T12:59:00.7601133Z 	at java.base/java.util.concurrent.FutureTask.run(FutureTask.java:264)
2026-11-30T12:59:00.7601321Z 	at io.agroal.pool.util.PriorityScheduledExecutor.beforeExecute(PriorityScheduledExecutor.java:75)
2026-11-30T12:59:00.7601522Z 	at java.base/java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1134)
2026-11-30T12:59:00.7601717Z 	at java.base/java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:635)
2026-11-30T12:59:00.7601881Z 	at java.base/java.lang.Thread.run(Thread.java:833)
2026-11-30T12:59:00.7602035Z Caused by: java.io.IOException: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7602199Z 	at oracle.jdbc.driver.T4CConnection.handleLogonIOException(T4CConnection.java:1655)
2026-11-30T12:59:00.7602338Z 	... 14 more
2026-11-30T12:59:00.7602458Z Caused by: java.io.InterruptedIOException: Socket read interrupted
2026-11-30T12:59:00.7602627Z 	at oracle.net.nt.TimeoutSocketChannel.doBlockedRead(TimeoutSocketChannel.java:612)
2026-11-30T12:59:00.7602809Z 	at oracle.net.nt.TimeoutSocketChannel.read(TimeoutSocketChannel.java:536)
2026-11-30T12:59:00.7603043Z 	at oracle.net.ns.NSProtocolNIO.doSocketRead(NSProtocolNIO.java:1224)
2026-11-30T12:59:00.7603272Z 	at oracle.net.ns.NIOPacket.readNIOPacket(NIOPacket.java:436)
2026-11-30T12:59:00.7603444Z 	at oracle.net.ns.NSProtocolNIO.negotiateConnection(NSProtocolNIO.java:216)
2026-11-30T12:59:00.7603608Z 	at oracle.net.ns.NSProtocol.connect(NSProtocol.java:352)
2026-11-30T12:59:00.7603860Z 	at oracle.jdbc.driver.T4CConnection.connectNetworkSessionProtocol(T4CConnection.java:3419)
2026-11-30T12:59:00.7604056Z 	at oracle.jdbc.driver.T4CConnection.logon(T4CConnection.java:1018)
2026-11-30T12:59:00.7604185Z 	... 12 more
2026-11-30T12:59:00.7604233Z 
2026-11-30T12:59:00.7604658Z 2026-11-30 09:56:57,273 INFO  [ora.jdbc] (agroal-11) properties={LOCALE=en_US, DriverVersion=23.5.0.24.07, java.library.path: =/usr/java/packages/lib:/usr/lib64:/lib64:/lib:/usr/lib, java.class.path: =/deployments/quarkus-run.jar, java.version: =17.0.7}. 
2026-11-30T12:59:00.7605119Z 2026-11-30 09:56:58,224 WARN  [io.agr.pool] (agroal-11) Datasource '<default>': ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7605409Z https://docs.oracle.com/error-help/db/ora-17002/
2026-11-30T12:59:00.7605761Z 2026-11-30 09:57:02,271 INFO  [ora.jdbc] (agroal-11) entering args (oracle.jdbc.internal.AbstractConnectionBuilder$1@384927f9)
2026-11-30T12:59:00.7606251Z 2026-11-30 09:57:08,223 INFO  [io.sma.health] (vert.x-eventloop-thread-1) SRHCK01001: Reporting health down status: {"status":"DOWN","checks":[{"name":"Database connections health check","status":"DOWN","data":{"<default>":"Unable to execute the validation check for the default DataSource: Acquisition timeout while waiting for new connection"}}]}
2026-11-30T12:59:00.7606587Z 2026-11-30 09:57:02,272 INFO  [ora.jdbc] (agroal-11) traceId=21E0EC81. 
2026-11-30T12:59:00.7606808Z 2026-11-30 09:57:02,273 INFO  [ora.jdbc] (agroal-11) Session Attributes: 
2026-11-30T12:59:00.7606939Z sdu=8192, tdu=2097152
2026-11-30T12:59:00.7607272Z nt: host=cnpexdadvm01-scan8.extra.caixa.gov.br, port=1521, socketOptions={0=YES, 1=NO, 2=0, 38=TLS, 40=false, 11=/deployments/caixa-truststore-acteste-nprd.jks, 17=0, 18=false, 20=true, 23=40, 24=50, 25=0}
2026-11-30T12:59:00.7607468Z     socket=Socket[unconnected]
2026-11-30T12:59:00.7607730Z client profile={oracle.net.encryption_types_client=(), oracle.net.crypto_seed=, oracle.net.authentication_services=(), oracle.net.setFIPSMode=false, oracle.net.kerberos5_mutual_authentication=false, oracle.net.encryption_client=ACCEPTED, oracle.net.crypto_checksum_client=ACCEPTED, oracle.net.crypto_checksum_types_client=()}
2026-11-30T12:59:00.7608453Z connection options=[host=cnpexdadvm01-scan8.extra.caixa.gov.br port=1521 protocol=TCP service_name=ORAD01BC addr=(ADDRESS=(PROTOCOL=TCP)(HOST=cnpexdadvm01-scan8.extra.caixa.gov.br)(PORT=1521)) conn_data=(DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(PORT=1521)(HOST=10.116.101.26)(HOSTNAME=cnpexdadvm01-scan8.extra.caixa.gov.br))(CONNECT_DATA=(CID=(PROGRAM=QuarkusEntryPoint)(HOST=sidcx-backend-quarkus-des-458-xsqxh)(USER=1001))(SERVICE_NAME=ORAD01BC))) done=true]
2026-11-30T12:59:00.7608791Z onBreakReset=false, dataEOF=false, negotiatedOptions=0x0, connected=false
2026-11-30T12:59:00.7608934Z TTIINIT enabled=false, TTC cookie enabled=false
2026-11-30T12:59:00.7608992Z 
2026-11-30T12:59:00.7609252Z 2026-11-30 09:57:02,274 INFO  [ora.jdbc] (agroal-11) traceId=21E0EC81, anoEnabled=true. 
2026-11-30T12:59:00.7609500Z 2026-11-30 09:57:02,275 FINEST [ora.jdbc] (agroal-11) 365 bytes written to the Socket.
2026-11-30T12:59:00.7609756Z 2026-11-30 09:57:07,272 INFO  [ora.jdbc] (agroal-11) Connection establishment interrupted externally, exiting.
2026-11-30T12:59:00.7610135Z 2026-11-30 09:57:07,273 INFO  [ora.jdbc] (agroal-11) throwing: java.sql.SQLRecoverableException: ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7610373Z https://docs.oracle.com/error-help/db/ora-17002/
2026-11-30T12:59:00.7610535Z 	at oracle.jdbc.driver.T4CConnection.handleLogonIOException(T4CConnection.java:1660)
2026-11-30T12:59:00.7610806Z 	at oracle.jdbc.driver.T4CConnection.handleLogonInterruptedIOException(T4CConnection.java:1521)
2026-11-30T12:59:00.7610994Z 	at oracle.jdbc.driver.T4CConnection.logon(T4CConnection.java:1134)
2026-11-30T12:59:00.7611174Z 	at oracle.jdbc.driver.PhysicalConnection.connect(PhysicalConnection.java:1206)
2026-11-30T12:59:00.7611364Z 	at oracle.jdbc.driver.T4CDriverExtension.getConnection(T4CDriverExtension.java:105)
2026-11-30T12:59:00.7611535Z 	at oracle.jdbc.driver.OracleDriver.connect(OracleDriver.java:886)
2026-11-30T12:59:00.7611706Z 	at oracle.jdbc.driver.OracleDriver.connect(OracleDriver.java:693)
2026-11-30T12:59:00.7611879Z 	at io.agroal.pool.ConnectionFactory.createConnection(ConnectionFactory.java:225)
2026-11-30T12:59:00.7612132Z 	at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:580)
2026-11-30T12:59:00.7612323Z 	at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:561)
2026-11-30T12:59:00.7612501Z 	at java.base/java.util.concurrent.FutureTask.run(FutureTask.java:264)
2026-11-30T12:59:00.7612688Z 	at io.agroal.pool.util.PriorityScheduledExecutor.beforeExecute(PriorityScheduledExecutor.java:75)
2026-11-30T12:59:00.7612888Z 	at java.base/java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1134)
2026-11-30T12:59:00.7613082Z 	at java.base/java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:635)
2026-11-30T12:59:00.7613321Z 	at java.base/java.lang.Thread.run(Thread.java:833)
2026-11-30T12:59:00.7613470Z Caused by: java.io.IOException: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7613645Z 	at oracle.jdbc.driver.T4CConnection.handleLogonIOException(T4CConnection.java:1655)
2026-11-30T12:59:00.7613785Z 	... 14 more
2026-11-30T12:59:00.7613909Z Caused by: java.io.InterruptedIOException: Socket read interrupted
2026-11-30T12:59:00.7614076Z 	at oracle.net.nt.TimeoutSocketChannel.doBlockedRead(TimeoutSocketChannel.java:612)
2026-11-30T12:59:00.7614262Z 	at oracle.net.nt.TimeoutSocketChannel.read(TimeoutSocketChannel.java:536)
2026-11-30T12:59:00.7614431Z 	at oracle.net.ns.NSProtocolNIO.doSocketRead(NSProtocolNIO.java:1224)
2026-11-30T12:59:00.7614591Z 	at oracle.net.ns.NIOPacket.readNIOPacket(NIOPacket.java:436)
2026-11-30T12:59:00.7614759Z 	at oracle.net.ns.NSProtocolNIO.negotiateConnection(NSProtocolNIO.java:216)
2026-11-30T12:59:00.7614914Z 	at oracle.net.ns.NSProtocol.connect(NSProtocol.java:352)
2026-11-30T12:59:00.7615087Z 	at oracle.jdbc.driver.T4CConnection.connectNetworkSessionProtocol(T4CConnection.java:3419)
2026-11-30T12:59:00.7615267Z 	at oracle.jdbc.driver.T4CConnection.logon(T4CConnection.java:1018)
2026-11-30T12:59:00.7615392Z 	... 12 more
2026-11-30T12:59:00.7615439Z 
2026-11-30T12:59:00.7615804Z 2026-11-30 09:57:07,274 INFO  [ora.jdbc] (agroal-11) properties={LOCALE=en_US, DriverVersion=23.5.0.24.07, java.library.path: =/usr/java/packages/lib:/usr/lib64:/lib64:/lib:/usr/lib, java.class.path: =/deployments/quarkus-run.jar, java.version: =17.0.7}. 
2026-11-30T12:59:00.7616186Z 2026-11-30 09:57:08,224 WARN  [io.agr.pool] (agroal-11) Datasource '<default>': ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7616410Z https://docs.oracle.com/error-help/db/ora-17002/
2026-11-30T12:59:00.7616673Z 2026-11-30 09:57:12,271 INFO  [ora.jdbc] (agroal-11) entering args (oracle.jdbc.internal.AbstractConnectionBuilder$1@209e12e0)
2026-11-30T12:59:00.7616909Z 2026-11-30 09:57:12,272 INFO  [ora.jdbc] (agroal-11) traceId=3DD8A785. 
2026-11-30T12:59:00.7617389Z 2026-11-30 09:57:18,223 INFO  [io.sma.health] (vert.x-eventloop-thread-0) SRHCK01001: Reporting health down status: {"status":"DOWN","checks":[{"name":"Database connections health check","status":"DOWN","data":{"<default>":"Unable to execute the validation check for the default DataSource: Acquisition timeout while waiting for new connection"}}]}
2026-11-30T12:59:00.7617723Z 2026-11-30 09:57:12,273 INFO  [ora.jdbc] (agroal-11) Session Attributes: 
2026-11-30T12:59:00.7617931Z sdu=8192, tdu=2097152
2026-11-30T12:59:00.7618259Z nt: host=cnpexdadvm01-scan8.extra.caixa.gov.br, port=1521, socketOptions={0=YES, 1=NO, 2=0, 38=TLS, 40=false, 11=/deployments/caixa-truststore-acteste-nprd.jks, 17=0, 18=false, 20=true, 23=40, 24=50, 25=0}
2026-11-30T12:59:00.7618451Z     socket=Socket[unconnected]
2026-11-30T12:59:00.7618710Z client profile={oracle.net.encryption_types_client=(), oracle.net.crypto_seed=, oracle.net.authentication_services=(), oracle.net.setFIPSMode=false, oracle.net.kerberos5_mutual_authentication=false, oracle.net.encryption_client=ACCEPTED, oracle.net.crypto_checksum_client=ACCEPTED, oracle.net.crypto_checksum_types_client=()}
2026-11-30T12:59:00.7619440Z connection options=[host=cnpexdadvm01-scan8.extra.caixa.gov.br port=1521 protocol=TCP service_name=ORAD01BC addr=(ADDRESS=(PROTOCOL=TCP)(HOST=cnpexdadvm01-scan8.extra.caixa.gov.br)(PORT=1521)) conn_data=(DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(PORT=1521)(HOST=10.116.101.26)(HOSTNAME=cnpexdadvm01-scan8.extra.caixa.gov.br))(CONNECT_DATA=(CID=(PROGRAM=QuarkusEntryPoint)(HOST=sidcx-backend-quarkus-des-458-xsqxh)(USER=1001))(SERVICE_NAME=ORAD01BC))) done=true]
2026-11-30T12:59:00.7619843Z onBreakReset=false, dataEOF=false, negotiatedOptions=0x0, connected=false
2026-11-30T12:59:00.7620044Z TTIINIT enabled=false, TTC cookie enabled=false
2026-11-30T12:59:00.7620103Z 
2026-11-30T12:59:00.7620313Z 2026-11-30 09:57:12,274 INFO  [ora.jdbc] (agroal-11) traceId=3DD8A785, anoEnabled=true. 
2026-11-30T12:59:00.7620551Z 2026-11-30 09:57:12,275 FINEST [ora.jdbc] (agroal-11) 365 bytes written to the Socket.
2026-11-30T12:59:00.7620818Z 2026-11-30 09:57:17,271 INFO  [ora.jdbc] (agroal-11) Connection establishment interrupted externally, exiting.
2026-11-30T12:59:00.7621146Z 2026-11-30 09:57:17,272 INFO  [ora.jdbc] (agroal-11) throwing: java.sql.SQLRecoverableException: ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7621379Z https://docs.oracle.com/error-help/db/ora-17002/
2026-11-30T12:59:00.7621543Z 	at oracle.jdbc.driver.T4CConnection.handleLogonIOException(T4CConnection.java:1660)
2026-11-30T12:59:00.7621741Z 	at oracle.jdbc.driver.T4CConnection.handleLogonInterruptedIOException(T4CConnection.java:1521)
2026-11-30T12:59:00.7621922Z 	at oracle.jdbc.driver.T4CConnection.logon(T4CConnection.java:1134)
2026-11-30T12:59:00.7622088Z 	at oracle.jdbc.driver.PhysicalConnection.connect(PhysicalConnection.java:1206)
2026-11-30T12:59:00.7622270Z 	at oracle.jdbc.driver.T4CDriverExtension.getConnection(T4CDriverExtension.java:105)
2026-11-30T12:59:00.7622446Z 	at oracle.jdbc.driver.OracleDriver.connect(OracleDriver.java:886)
2026-11-30T12:59:00.7622610Z 	at oracle.jdbc.driver.OracleDriver.connect(OracleDriver.java:693)
2026-11-30T12:59:00.7622782Z 	at io.agroal.pool.ConnectionFactory.createConnection(ConnectionFactory.java:225)
2026-11-30T12:59:00.7622970Z 	at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:580)
2026-11-30T12:59:00.7623256Z 	at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:561)
2026-11-30T12:59:00.7623497Z 	at java.base/java.util.concurrent.FutureTask.run(FutureTask.java:264)
2026-11-30T12:59:00.7623682Z 	at io.agroal.pool.util.PriorityScheduledExecutor.beforeExecute(PriorityScheduledExecutor.java:75)
2026-11-30T12:59:00.7623879Z 	at java.base/java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1134)
2026-11-30T12:59:00.7624063Z 	at java.base/java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:635)
2026-11-30T12:59:00.7624231Z 	at java.base/java.lang.Thread.run(Thread.java:833)
2026-11-30T12:59:00.7624385Z Caused by: java.io.IOException: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7624555Z 	at oracle.jdbc.driver.T4CConnection.handleLogonIOException(T4CConnection.java:1655)
2026-11-30T12:59:00.7624690Z 	... 14 more
2026-11-30T12:59:00.7624811Z Caused by: java.io.InterruptedIOException: Socket read interrupted
2026-11-30T12:59:00.7625053Z 	at oracle.net.nt.TimeoutSocketChannel.doBlockedRead(TimeoutSocketChannel.java:612)
2026-11-30T12:59:00.7625235Z 	at oracle.net.nt.TimeoutSocketChannel.read(TimeoutSocketChannel.java:536)
2026-11-30T12:59:00.7625404Z 	at oracle.net.ns.NSProtocolNIO.doSocketRead(NSProtocolNIO.java:1224)
2026-11-30T12:59:00.7625566Z 	at oracle.net.ns.NIOPacket.readNIOPacket(NIOPacket.java:436)
2026-11-30T12:59:00.7625725Z 	at oracle.net.ns.NSProtocolNIO.negotiateConnection(NSProtocolNIO.java:216)
2026-11-30T12:59:00.7625889Z 	at oracle.net.ns.NSProtocol.connect(NSProtocol.java:352)
2026-11-30T12:59:00.7626096Z 	at oracle.jdbc.driver.T4CConnection.connectNetworkSessionProtocol(T4CConnection.java:3419)
2026-11-30T12:59:00.7626280Z 	at oracle.jdbc.driver.T4CConnection.logon(T4CConnection.java:1018)
2026-11-30T12:59:00.7626473Z 	... 12 more
2026-11-30T12:59:00.7626513Z 
2026-11-30T12:59:00.7626894Z 2026-11-30 09:57:17,273 INFO  [ora.jdbc] (agroal-11) properties={LOCALE=en_US, DriverVersion=23.5.0.24.07, java.library.path: =/usr/java/packages/lib:/usr/lib64:/lib64:/lib:/usr/lib, java.class.path: =/deployments/quarkus-run.jar, java.version: =17.0.7}. 
2026-11-30T12:59:00.7627282Z 2026-11-30 09:57:18,224 WARN  [io.agr.pool] (agroal-11) Datasource '<default>': ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7627504Z https://docs.oracle.com/error-help/db/ora-17002/
2026-11-30T12:59:00.7627979Z 2026-11-30 09:57:28,223 INFO  [io.sma.health] (vert.x-eventloop-thread-0) SRHCK01001: Reporting health down status: {"status":"DOWN","checks":[{"name":"Database connections health check","status":"DOWN","data":{"<default>":"Unable to execute the validation check for the default DataSource: Acquisition timeout while waiting for new connection"}}]}
2026-11-30T12:59:00.7628369Z 2026-11-30 09:57:22,272 INFO  [ora.jdbc] (agroal-11) entering args (oracle.jdbc.internal.AbstractConnectionBuilder$1@4d7a1781)
2026-11-30T12:59:00.7628608Z 2026-11-30 09:57:22,273 INFO  [ora.jdbc] (agroal-11) traceId=51F5108E. 
2026-11-30T12:59:00.7628825Z 2026-11-30 09:57:22,274 INFO  [ora.jdbc] (agroal-11) Session Attributes: 
2026-11-30T12:59:00.7628946Z sdu=8192, tdu=2097152
2026-11-30T12:59:00.7629281Z nt: host=cnpexdadvm01-scan8.extra.caixa.gov.br, port=1521, socketOptions={0=YES, 1=NO, 2=0, 38=TLS, 40=false, 11=/deployments/caixa-truststore-acteste-nprd.jks, 17=0, 18=false, 20=true, 23=40, 24=50, 25=0}
2026-11-30T12:59:00.7629476Z     socket=Socket[unconnected]
2026-11-30T12:59:00.7629735Z client profile={oracle.net.encryption_types_client=(), oracle.net.crypto_seed=, oracle.net.authentication_services=(), oracle.net.setFIPSMode=false, oracle.net.kerberos5_mutual_authentication=false, oracle.net.encryption_client=ACCEPTED, oracle.net.crypto_checksum_client=ACCEPTED, oracle.net.crypto_checksum_types_client=()}
2026-11-30T12:59:00.7630440Z connection options=[host=cnpexdadvm01-scan8.extra.caixa.gov.br port=1521 protocol=TCP service_name=ORAD01BC addr=(ADDRESS=(PROTOCOL=TCP)(HOST=cnpexdadvm01-scan8.extra.caixa.gov.br)(PORT=1521)) conn_data=(DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(PORT=1521)(HOST=10.116.101.26)(HOSTNAME=cnpexdadvm01-scan8.extra.caixa.gov.br))(CONNECT_DATA=(CID=(PROGRAM=QuarkusEntryPoint)(HOST=sidcx-backend-quarkus-des-458-xsqxh)(USER=1001))(SERVICE_NAME=ORAD01BC))) done=true]
2026-11-30T12:59:00.7630764Z onBreakReset=false, dataEOF=false, negotiatedOptions=0x0, connected=false
2026-11-30T12:59:00.7630909Z TTIINIT enabled=false, TTC cookie enabled=false
2026-11-30T12:59:00.7630971Z 
2026-11-30T12:59:00.7631169Z 2026-11-30 09:57:22,275 INFO  [ora.jdbc] (agroal-11) traceId=51F5108E, anoEnabled=true. 
2026-11-30T12:59:00.7631395Z 2026-11-30 09:57:22,276 FINEST [ora.jdbc] (agroal-11) 365 bytes written to the Socket.
2026-11-30T12:59:00.7649801Z 2026-11-30 09:57:27,271 INFO  [ora.jdbc] (agroal-11) Connection establishment interrupted externally, exiting.
2026-11-30T12:59:00.7650201Z 2026-11-30 09:57:27,272 INFO  [ora.jdbc] (agroal-11) throwing: java.sql.SQLRecoverableException: ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7650656Z https://docs.oracle.com/error-help/db/ora-17002/
2026-11-30T12:59:00.7650829Z 	at oracle.jdbc.driver.T4CConnection.handleLogonIOException(T4CConnection.java:1660)
2026-11-30T12:59:00.7651037Z 	at oracle.jdbc.driver.T4CConnection.handleLogonInterruptedIOException(T4CConnection.java:1521)
2026-11-30T12:59:00.7651230Z 	at oracle.jdbc.driver.T4CConnection.logon(T4CConnection.java:1134)
2026-11-30T12:59:00.7651403Z 	at oracle.jdbc.driver.PhysicalConnection.connect(PhysicalConnection.java:1206)
2026-11-30T12:59:00.7651594Z 	at oracle.jdbc.driver.T4CDriverExtension.getConnection(T4CDriverExtension.java:105)
2026-11-30T12:59:00.7651778Z 	at oracle.jdbc.driver.OracleDriver.connect(OracleDriver.java:886)
2026-11-30T12:59:00.7651945Z 	at oracle.jdbc.driver.OracleDriver.connect(OracleDriver.java:693)
2026-11-30T12:59:00.7652208Z 	at io.agroal.pool.ConnectionFactory.createConnection(ConnectionFactory.java:225)
2026-11-30T12:59:00.7652397Z 	at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:580)
2026-11-30T12:59:00.7652587Z 	at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:561)
2026-11-30T12:59:00.7652763Z 	at java.base/java.util.concurrent.FutureTask.run(FutureTask.java:264)
2026-11-30T12:59:00.7652949Z 	at io.agroal.pool.util.PriorityScheduledExecutor.beforeExecute(PriorityScheduledExecutor.java:75)
2026-11-30T12:59:00.7653277Z 	at java.base/java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1134)
2026-11-30T12:59:00.7653507Z 	at java.base/java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:635)
2026-11-30T12:59:00.7653664Z 	at java.base/java.lang.Thread.run(Thread.java:833)
2026-11-30T12:59:00.7653818Z Caused by: java.io.IOException: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7653999Z 	at oracle.jdbc.driver.T4CConnection.handleLogonIOException(T4CConnection.java:1655)
2026-11-30T12:59:00.7654139Z 	... 14 more
2026-11-30T12:59:00.7654265Z Caused by: java.io.InterruptedIOException: Socket read interrupted
2026-11-30T12:59:00.7654435Z 	at oracle.net.nt.TimeoutSocketChannel.doBlockedRead(TimeoutSocketChannel.java:612)
2026-11-30T12:59:00.7654622Z 	at oracle.net.nt.TimeoutSocketChannel.read(TimeoutSocketChannel.java:536)
2026-11-30T12:59:00.7654798Z 	at oracle.net.ns.NSProtocolNIO.doSocketRead(NSProtocolNIO.java:1224)
2026-11-30T12:59:00.7654962Z 	at oracle.net.ns.NIOPacket.readNIOPacket(NIOPacket.java:436)
2026-11-30T12:59:00.7655124Z 	at oracle.net.ns.NSProtocolNIO.negotiateConnection(NSProtocolNIO.java:216)
2026-11-30T12:59:00.7655288Z 	at oracle.net.ns.NSProtocol.connect(NSProtocol.java:352)
2026-11-30T12:59:00.7655466Z 	at oracle.jdbc.driver.T4CConnection.connectNetworkSessionProtocol(T4CConnection.java:3419)
2026-11-30T12:59:00.7655649Z 	at oracle.jdbc.driver.T4CConnection.logon(T4CConnection.java:1018)
2026-11-30T12:59:00.7655780Z 	... 12 more
2026-11-30T12:59:00.7655820Z 
2026-11-30T12:59:00.7656212Z 2026-11-30 09:57:27,273 INFO  [ora.jdbc] (agroal-11) properties={LOCALE=en_US, DriverVersion=23.5.0.24.07, java.library.path: =/usr/java/packages/lib:/usr/lib64:/lib64:/lib:/usr/lib, java.class.path: =/deployments/quarkus-run.jar, java.version: =17.0.7}. 
2026-11-30T12:59:00.7656609Z 2026-11-30 09:57:28,224 WARN  [io.agr.pool] (agroal-11) Datasource '<default>': ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7656839Z https://docs.oracle.com/error-help/db/ora-17002/
2026-11-30T12:59:00.7657098Z 2026-11-30 09:57:32,271 INFO  [ora.jdbc] (agroal-11) entering args (oracle.jdbc.internal.AbstractConnectionBuilder$1@26146571)
2026-11-30T12:59:00.7657606Z 2026-11-30 09:57:38,223 INFO  [io.sma.health] (vert.x-eventloop-thread-0) SRHCK01001: Reporting health down status: {"status":"DOWN","checks":[{"name":"Database connections health check","status":"DOWN","data":{"<default>":"Unable to execute the validation check for the default DataSource: Acquisition timeout while waiting for new connection"}}]}
2026-11-30T12:59:00.7658022Z 2026-11-30 09:57:32,272 INFO  [ora.jdbc] (agroal-11) traceId=6A239BB2. 
2026-11-30T12:59:00.7658240Z 2026-11-30 09:57:32,273 INFO  [ora.jdbc] (agroal-11) Session Attributes: 
2026-11-30T12:59:00.7658370Z sdu=8192, tdu=2097152
2026-11-30T12:59:00.7658709Z nt: host=cnpexdadvm01-scan8.extra.caixa.gov.br, port=1521, socketOptions={0=YES, 1=NO, 2=0, 38=TLS, 40=false, 11=/deployments/caixa-truststore-acteste-nprd.jks, 17=0, 18=false, 20=true, 23=40, 24=50, 25=0}
2026-11-30T12:59:00.7658905Z     socket=Socket[unconnected]
2026-11-30T12:59:00.7659169Z client profile={oracle.net.encryption_types_client=(), oracle.net.crypto_seed=, oracle.net.authentication_services=(), oracle.net.setFIPSMode=false, oracle.net.kerberos5_mutual_authentication=false, oracle.net.encryption_client=ACCEPTED, oracle.net.crypto_checksum_client=ACCEPTED, oracle.net.crypto_checksum_types_client=()}
2026-11-30T12:59:00.7659972Z connection options=[host=cnpexdadvm01-scan8.extra.caixa.gov.br port=1521 protocol=TCP service_name=ORAD01BC addr=(ADDRESS=(PROTOCOL=TCP)(HOST=cnpexdadvm01-scan8.extra.caixa.gov.br)(PORT=1521)) conn_data=(DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(PORT=1521)(HOST=10.116.101.26)(HOSTNAME=cnpexdadvm01-scan8.extra.caixa.gov.br))(CONNECT_DATA=(CID=(PROGRAM=QuarkusEntryPoint)(HOST=sidcx-backend-quarkus-des-458-xsqxh)(USER=1001))(SERVICE_NAME=ORAD01BC))) done=true]
2026-11-30T12:59:00.7660302Z onBreakReset=false, dataEOF=false, negotiatedOptions=0x0, connected=false
2026-11-30T12:59:00.7660449Z TTIINIT enabled=false, TTC cookie enabled=false
2026-11-30T12:59:00.7660506Z 
2026-11-30T12:59:00.7660704Z 2026-11-30 09:57:32,274 INFO  [ora.jdbc] (agroal-11) traceId=6A239BB2, anoEnabled=true. 
2026-11-30T12:59:00.7660939Z 2026-11-30 09:57:32,275 FINEST [ora.jdbc] (agroal-11) 365 bytes written to the Socket.
2026-11-30T12:59:00.7661197Z 2026-11-30 09:57:37,272 INFO  [ora.jdbc] (agroal-11) Connection establishment interrupted externally, exiting.
2026-11-30T12:59:00.7661521Z 2026-11-30 09:57:37,273 INFO  [ora.jdbc] (agroal-11) throwing: java.sql.SQLRecoverableException: ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7661756Z https://docs.oracle.com/error-help/db/ora-17002/
2026-11-30T12:59:00.7661917Z 	at oracle.jdbc.driver.T4CConnection.handleLogonIOException(T4CConnection.java:1660)
2026-11-30T12:59:00.7662107Z 	at oracle.jdbc.driver.T4CConnection.handleLogonInterruptedIOException(T4CConnection.java:1521)
2026-11-30T12:59:00.7662283Z 	at oracle.jdbc.driver.T4CConnection.logon(T4CConnection.java:1134)
2026-11-30T12:59:00.7662458Z 	at oracle.jdbc.driver.PhysicalConnection.connect(PhysicalConnection.java:1206)
2026-11-30T12:59:00.7662640Z 	at oracle.jdbc.driver.T4CDriverExtension.getConnection(T4CDriverExtension.java:105)
2026-11-30T12:59:00.7662815Z 	at oracle.jdbc.driver.OracleDriver.connect(OracleDriver.java:886)
2026-11-30T12:59:00.7662977Z 	at oracle.jdbc.driver.OracleDriver.connect(OracleDriver.java:693)
2026-11-30T12:59:00.7663249Z 	at io.agroal.pool.ConnectionFactory.createConnection(ConnectionFactory.java:225)
2026-11-30T12:59:00.7663467Z 	at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:580)
2026-11-30T12:59:00.7663651Z 	at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:561)
2026-11-30T12:59:00.7663825Z 	at java.base/java.util.concurrent.FutureTask.run(FutureTask.java:264)
2026-11-30T12:59:00.7664009Z 	at io.agroal.pool.util.PriorityScheduledExecutor.beforeExecute(PriorityScheduledExecutor.java:75)
2026-11-30T12:59:00.7664203Z 	at java.base/java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1134)
2026-11-30T12:59:00.7664401Z 	at java.base/java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:635)
2026-11-30T12:59:00.7664570Z 	at java.base/java.lang.Thread.run(Thread.java:833)
2026-11-30T12:59:00.7664727Z Caused by: java.io.IOException: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7664899Z 	at oracle.jdbc.driver.T4CConnection.handleLogonIOException(T4CConnection.java:1655)
2026-11-30T12:59:00.7665106Z 	... 14 more
2026-11-30T12:59:00.7665231Z Caused by: java.io.InterruptedIOException: Socket read interrupted
2026-11-30T12:59:00.7665400Z 	at oracle.net.nt.TimeoutSocketChannel.doBlockedRead(TimeoutSocketChannel.java:612)
2026-11-30T12:59:00.7665586Z 	at oracle.net.nt.TimeoutSocketChannel.read(TimeoutSocketChannel.java:536)
2026-11-30T12:59:00.7665758Z 	at oracle.net.ns.NSProtocolNIO.doSocketRead(NSProtocolNIO.java:1224)
2026-11-30T12:59:00.7665912Z 	at oracle.net.ns.NIOPacket.readNIOPacket(NIOPacket.java:436)
2026-11-30T12:59:00.7666082Z 	at oracle.net.ns.NSProtocolNIO.negotiateConnection(NSProtocolNIO.java:216)
2026-11-30T12:59:00.7666246Z 	at oracle.net.ns.NSProtocol.connect(NSProtocol.java:352)
2026-11-30T12:59:00.7666421Z 	at oracle.jdbc.driver.T4CConnection.connectNetworkSessionProtocol(T4CConnection.java:3419)
2026-11-30T12:59:00.7666666Z 	at oracle.jdbc.driver.T4CConnection.logon(T4CConnection.java:1018)
2026-11-30T12:59:00.7666795Z 	... 12 more
2026-11-30T12:59:00.7666835Z 
2026-11-30T12:59:00.7667210Z 2026-11-30 09:57:37,274 INFO  [ora.jdbc] (agroal-11) properties={LOCALE=en_US, DriverVersion=23.5.0.24.07, java.library.path: =/usr/java/packages/lib:/usr/lib64:/lib64:/lib:/usr/lib, java.class.path: =/deployments/quarkus-run.jar, java.version: =17.0.7}. 
2026-11-30T12:59:00.7667587Z 2026-11-30 09:57:38,224 WARN  [io.agr.pool] (agroal-11) Datasource '<default>': ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7667814Z https://docs.oracle.com/error-help/db/ora-17002/
2026-11-30T12:59:00.7668074Z 2026-11-30 09:57:42,271 INFO  [ora.jdbc] (agroal-11) entering args (oracle.jdbc.internal.AbstractConnectionBuilder$1@795decf5)
2026-11-30T12:59:00.7668583Z 2026-11-30 09:57:48,222 INFO  [io.sma.health] (vert.x-eventloop-thread-1) SRHCK01001: Reporting health down status: {"status":"DOWN","checks":[{"name":"Database connections health check","status":"DOWN","data":{"<default>":"Unable to execute the validation check for the default DataSource: Acquisition timeout while waiting for new connection"}}]}
2026-11-30T12:59:00.7668921Z 2026-11-30 09:57:42,272 INFO  [ora.jdbc] (agroal-11) traceId=31058407. 
2026-11-30T12:59:00.7669135Z 2026-11-30 09:57:42,273 INFO  [ora.jdbc] (agroal-11) Session Attributes: 
2026-11-30T12:59:00.7669264Z sdu=8192, tdu=2097152
2026-11-30T12:59:00.7669593Z nt: host=cnpexdadvm01-scan8.extra.caixa.gov.br, port=1521, socketOptions={0=YES, 1=NO, 2=0, 38=TLS, 40=false, 11=/deployments/caixa-truststore-acteste-nprd.jks, 17=0, 18=false, 20=true, 23=40, 24=50, 25=0}
2026-11-30T12:59:00.7669784Z     socket=Socket[unconnected]
2026-11-30T12:59:00.7670044Z client profile={oracle.net.encryption_types_client=(), oracle.net.crypto_seed=, oracle.net.authentication_services=(), oracle.net.setFIPSMode=false, oracle.net.kerberos5_mutual_authentication=false, oracle.net.encryption_client=ACCEPTED, oracle.net.crypto_checksum_client=ACCEPTED, oracle.net.crypto_checksum_types_client=()}
2026-11-30T12:59:00.7670785Z connection options=[host=cnpexdadvm01-scan8.extra.caixa.gov.br port=1521 protocol=TCP service_name=ORAD01BC addr=(ADDRESS=(PROTOCOL=TCP)(HOST=cnpexdadvm01-scan8.extra.caixa.gov.br)(PORT=1521)) conn_data=(DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(PORT=1521)(HOST=10.116.101.25)(HOSTNAME=cnpexdadvm01-scan8.extra.caixa.gov.br))(CONNECT_DATA=(CID=(PROGRAM=QuarkusEntryPoint)(HOST=sidcx-backend-quarkus-des-458-xsqxh)(USER=1001))(SERVICE_NAME=ORAD01BC))) done=true]
2026-11-30T12:59:00.7671110Z onBreakReset=false, dataEOF=false, negotiatedOptions=0x0, connected=false
2026-11-30T12:59:00.7671254Z TTIINIT enabled=false, TTC cookie enabled=false
2026-11-30T12:59:00.7671311Z 
2026-11-30T12:59:00.7671506Z 2026-11-30 09:57:42,274 INFO  [ora.jdbc] (agroal-11) traceId=31058407, anoEnabled=true. 
2026-11-30T12:59:00.7671740Z 2026-11-30 09:57:42,275 FINEST [ora.jdbc] (agroal-11) 365 bytes written to the Socket.
2026-11-30T12:59:00.7671997Z 2026-11-30 09:57:47,271 INFO  [ora.jdbc] (agroal-11) Connection establishment interrupted externally, exiting.
2026-11-30T12:59:00.7672431Z 2026-11-30 09:57:47,272 INFO  [ora.jdbc] (agroal-11) throwing: java.sql.SQLRecoverableException: ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7672678Z https://docs.oracle.com/error-help/db/ora-17002/
2026-11-30T12:59:00.7672829Z 	at oracle.jdbc.driver.T4CConnection.handleLogonIOException(T4CConnection.java:1660)
2026-11-30T12:59:00.7673022Z 	at oracle.jdbc.driver.T4CConnection.handleLogonInterruptedIOException(T4CConnection.java:1521)
2026-11-30T12:59:00.7673315Z 	at oracle.jdbc.driver.T4CConnection.logon(T4CConnection.java:1134)
2026-11-30T12:59:00.7673489Z 	at oracle.jdbc.driver.PhysicalConnection.connect(PhysicalConnection.java:1206)
2026-11-30T12:59:00.7673668Z 	at oracle.jdbc.driver.T4CDriverExtension.getConnection(T4CDriverExtension.java:105)
2026-11-30T12:59:00.7673916Z 	at oracle.jdbc.driver.OracleDriver.connect(OracleDriver.java:886)
2026-11-30T12:59:00.7674076Z 	at oracle.jdbc.driver.OracleDriver.connect(OracleDriver.java:693)
2026-11-30T12:59:00.7674246Z 	at io.agroal.pool.ConnectionFactory.createConnection(ConnectionFactory.java:225)
2026-11-30T12:59:00.7674431Z 	at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:580)
2026-11-30T12:59:00.7674614Z 	at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:561)
2026-11-30T12:59:00.7674777Z 	at java.base/java.util.concurrent.FutureTask.run(FutureTask.java:264)
2026-11-30T12:59:00.7674964Z 	at io.agroal.pool.util.PriorityScheduledExecutor.beforeExecute(PriorityScheduledExecutor.java:75)
2026-11-30T12:59:00.7675163Z 	at java.base/java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1134)
2026-11-30T12:59:00.7675358Z 	at java.base/java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:635)
2026-11-30T12:59:00.7675526Z 	at java.base/java.lang.Thread.run(Thread.java:833)
2026-11-30T12:59:00.7675680Z Caused by: java.io.IOException: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7675852Z 	at oracle.jdbc.driver.T4CConnection.handleLogonIOException(T4CConnection.java:1655)
2026-11-30T12:59:00.7675988Z 	... 14 more
2026-11-30T12:59:00.7676111Z Caused by: java.io.InterruptedIOException: Socket read interrupted
2026-11-30T12:59:00.7676282Z 	at oracle.net.nt.TimeoutSocketChannel.doBlockedRead(TimeoutSocketChannel.java:612)
2026-11-30T12:59:00.7676455Z 	at oracle.net.nt.TimeoutSocketChannel.read(TimeoutSocketChannel.java:536)
2026-11-30T12:59:00.7676630Z 	at oracle.net.ns.NSProtocolNIO.doSocketRead(NSProtocolNIO.java:1224)
2026-11-30T12:59:00.7676795Z 	at oracle.net.ns.NIOPacket.readNIOPacket(NIOPacket.java:436)
2026-11-30T12:59:00.7676962Z 	at oracle.net.ns.NSProtocolNIO.negotiateConnection(NSProtocolNIO.java:216)
2026-11-30T12:59:00.7677126Z 	at oracle.net.ns.NSProtocol.connect(NSProtocol.java:352)
2026-11-30T12:59:00.7677303Z 	at oracle.jdbc.driver.T4CConnection.connectNetworkSessionProtocol(T4CConnection.java:3419)
2026-11-30T12:59:00.7677483Z 	at oracle.jdbc.driver.T4CConnection.logon(T4CConnection.java:1018)
2026-11-30T12:59:00.7677611Z 	... 12 more
2026-11-30T12:59:00.7677650Z 
2026-11-30T12:59:00.7678023Z 2026-11-30 09:57:47,273 INFO  [ora.jdbc] (agroal-11) properties={LOCALE=en_US, DriverVersion=23.5.0.24.07, java.library.path: =/usr/java/packages/lib:/usr/lib64:/lib64:/lib:/usr/lib, java.class.path: =/deployments/quarkus-run.jar, java.version: =17.0.7}. 
2026-11-30T12:59:00.7678397Z 2026-11-30 09:57:48,223 WARN  [io.agr.pool] (agroal-11) Datasource '<default>': ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7678620Z https://docs.oracle.com/error-help/db/ora-17002/
2026-11-30T12:59:00.7678878Z 2026-11-30 09:57:52,271 INFO  [ora.jdbc] (agroal-11) entering args (oracle.jdbc.internal.AbstractConnectionBuilder$1@4ffb6b4f)
2026-11-30T12:59:00.7679375Z 2026-11-30 09:57:58,223 INFO  [io.sma.health] (vert.x-eventloop-thread-0) SRHCK01001: Reporting health down status: {"status":"DOWN","checks":[{"name":"Database connections health check","status":"DOWN","data":{"<default>":"Unable to execute the validation check for the default DataSource: Acquisition timeout while waiting for new connection"}}]}
2026-11-30T12:59:00.7679780Z 2026-11-30 09:57:52,272 INFO  [ora.jdbc] (agroal-11) traceId=D790167. 
2026-11-30T12:59:00.7679998Z 2026-11-30 09:57:52,273 INFO  [ora.jdbc] (agroal-11) Session Attributes: 
2026-11-30T12:59:00.7680129Z sdu=8192, tdu=2097152
2026-11-30T12:59:00.7680458Z nt: host=cnpexdadvm01-scan8.extra.caixa.gov.br, port=1521, socketOptions={0=YES, 1=NO, 2=0, 38=TLS, 40=false, 11=/deployments/caixa-truststore-acteste-nprd.jks, 17=0, 18=false, 20=true, 23=40, 24=50, 25=0}
2026-11-30T12:59:00.7680646Z     socket=Socket[unconnected]
2026-11-30T12:59:00.7680908Z client profile={oracle.net.encryption_types_client=(), oracle.net.crypto_seed=, oracle.net.authentication_services=(), oracle.net.setFIPSMode=false, oracle.net.kerberos5_mutual_authentication=false, oracle.net.encryption_client=ACCEPTED, oracle.net.crypto_checksum_client=ACCEPTED, oracle.net.crypto_checksum_types_client=()}
2026-11-30T12:59:00.7681699Z connection options=[host=cnpexdadvm01-scan8.extra.caixa.gov.br port=1521 protocol=TCP service_name=ORAD01BC addr=(ADDRESS=(PROTOCOL=TCP)(HOST=cnpexdadvm01-scan8.extra.caixa.gov.br)(PORT=1521)) conn_data=(DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(PORT=1521)(HOST=10.116.101.25)(HOSTNAME=cnpexdadvm01-scan8.extra.caixa.gov.br))(CONNECT_DATA=(CID=(PROGRAM=QuarkusEntryPoint)(HOST=sidcx-backend-quarkus-des-458-xsqxh)(USER=1001))(SERVICE_NAME=ORAD01BC))) done=true]
2026-11-30T12:59:00.7682053Z onBreakReset=false, dataEOF=false, negotiatedOptions=0x0, connected=false
2026-11-30T12:59:00.7682201Z TTIINIT enabled=false, TTC cookie enabled=false
2026-11-30T12:59:00.7682257Z 
2026-11-30T12:59:00.7682452Z 2026-11-30 09:57:52,274 INFO  [ora.jdbc] (agroal-11) traceId=D790167, anoEnabled=true. 
2026-11-30T12:59:00.7682691Z 2026-11-30 09:57:52,275 FINEST [ora.jdbc] (agroal-11) 365 bytes written to the Socket.
2026-11-30T12:59:00.7682948Z 2026-11-30 09:57:57,271 INFO  [ora.jdbc] (agroal-11) Connection establishment interrupted externally, exiting.
2026-11-30T12:59:00.7683371Z 2026-11-30 09:57:57,272 INFO  [ora.jdbc] (agroal-11) throwing: java.sql.SQLRecoverableException: ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7683621Z https://docs.oracle.com/error-help/db/ora-17002/
2026-11-30T12:59:00.7683787Z 	at oracle.jdbc.driver.T4CConnection.handleLogonIOException(T4CConnection.java:1660)
2026-11-30T12:59:00.7683980Z 	at oracle.jdbc.driver.T4CConnection.handleLogonInterruptedIOException(T4CConnection.java:1521)
2026-11-30T12:59:00.7684166Z 	at oracle.jdbc.driver.T4CConnection.logon(T4CConnection.java:1134)
2026-11-30T12:59:00.7684342Z 	at oracle.jdbc.driver.PhysicalConnection.connect(PhysicalConnection.java:1206)
2026-11-30T12:59:00.7684533Z 	at oracle.jdbc.driver.T4CDriverExtension.getConnection(T4CDriverExtension.java:105)
2026-11-30T12:59:00.7684710Z 	at oracle.jdbc.driver.OracleDriver.connect(OracleDriver.java:886)
2026-11-30T12:59:00.7684874Z 	at oracle.jdbc.driver.OracleDriver.connect(OracleDriver.java:693)
2026-11-30T12:59:00.7685045Z 	at io.agroal.pool.ConnectionFactory.createConnection(ConnectionFactory.java:225)
2026-11-30T12:59:00.7685231Z 	at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:580)
2026-11-30T12:59:00.7685411Z 	at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:561)
2026-11-30T12:59:00.7685585Z 	at java.base/java.util.concurrent.FutureTask.run(FutureTask.java:264)
2026-11-30T12:59:00.7685769Z 	at io.agroal.pool.util.PriorityScheduledExecutor.beforeExecute(PriorityScheduledExecutor.java:75)
2026-11-30T12:59:00.7685966Z 	at java.base/java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1134)
2026-11-30T12:59:00.7686165Z 	at java.base/java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:635)
2026-11-30T12:59:00.7686331Z 	at java.base/java.lang.Thread.run(Thread.java:833)
2026-11-30T12:59:00.7686613Z Caused by: java.io.IOException: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7686788Z 	at oracle.jdbc.driver.T4CConnection.handleLogonIOException(T4CConnection.java:1655)
2026-11-30T12:59:00.7686925Z 	... 14 more
2026-11-30T12:59:00.7687050Z Caused by: java.io.InterruptedIOException: Socket read interrupted
2026-11-30T12:59:00.7687212Z 	at oracle.net.nt.TimeoutSocketChannel.doBlockedRead(TimeoutSocketChannel.java:612)
2026-11-30T12:59:00.7687395Z 	at oracle.net.nt.TimeoutSocketChannel.read(TimeoutSocketChannel.java:536)
2026-11-30T12:59:00.7687576Z 	at oracle.net.ns.NSProtocolNIO.doSocketRead(NSProtocolNIO.java:1224)
2026-11-30T12:59:00.7687738Z 	at oracle.net.ns.NIOPacket.readNIOPacket(NIOPacket.java:436)
2026-11-30T12:59:00.7687906Z 	at oracle.net.ns.NSProtocolNIO.negotiateConnection(NSProtocolNIO.java:216)
2026-11-30T12:59:00.7688130Z 	at oracle.net.ns.NSProtocol.connect(NSProtocol.java:352)
2026-11-30T12:59:00.7688304Z 	at oracle.jdbc.driver.T4CConnection.connectNetworkSessionProtocol(T4CConnection.java:3419)
2026-11-30T12:59:00.7688484Z 	at oracle.jdbc.driver.T4CConnection.logon(T4CConnection.java:1018)
2026-11-30T12:59:00.7688612Z 	... 12 more
2026-11-30T12:59:00.7688649Z 
2026-11-30T12:59:00.7689017Z 2026-11-30 09:57:57,273 INFO  [ora.jdbc] (agroal-11) properties={LOCALE=en_US, DriverVersion=23.5.0.24.07, java.library.path: =/usr/java/packages/lib:/usr/lib64:/lib64:/lib:/usr/lib, java.class.path: =/deployments/quarkus-run.jar, java.version: =17.0.7}. 
2026-11-30T12:59:00.7689396Z 2026-11-30 09:57:58,223 WARN  [io.agr.pool] (agroal-11) Datasource '<default>': ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7689622Z https://docs.oracle.com/error-help/db/ora-17002/
2026-11-30T12:59:00.7689881Z 2026-11-30 09:58:02,271 INFO  [ora.jdbc] (agroal-11) entering args (oracle.jdbc.internal.AbstractConnectionBuilder$1@637c9aa8)
2026-11-30T12:59:00.7690392Z 2026-11-30 09:58:08,224 INFO  [io.sma.health] (vert.x-eventloop-thread-1) SRHCK01001: Reporting health down status: {"status":"DOWN","checks":[{"name":"Database connections health check","status":"DOWN","data":{"<default>":"Unable to execute the validation check for the default DataSource: Acquisition timeout while waiting for new connection"}}]}
2026-11-30T12:59:00.7690718Z 2026-11-30 09:58:02,272 INFO  [ora.jdbc] (agroal-11) traceId=24E48A26. 
2026-11-30T12:59:00.7690934Z 2026-11-30 09:58:02,273 INFO  [ora.jdbc] (agroal-11) Session Attributes: 
2026-11-30T12:59:00.7691054Z sdu=8192, tdu=2097152
2026-11-30T12:59:00.7691382Z nt: host=cnpexdadvm01-scan8.extra.caixa.gov.br, port=1521, socketOptions={0=YES, 1=NO, 2=0, 38=TLS, 40=false, 11=/deployments/caixa-truststore-acteste-nprd.jks, 17=0, 18=false, 20=true, 23=40, 24=50, 25=0}
2026-11-30T12:59:00.7691575Z     socket=Socket[unconnected]
2026-11-30T12:59:00.7691839Z client profile={oracle.net.encryption_types_client=(), oracle.net.crypto_seed=, oracle.net.authentication_services=(), oracle.net.setFIPSMode=false, oracle.net.kerberos5_mutual_authentication=false, oracle.net.encryption_client=ACCEPTED, oracle.net.crypto_checksum_client=ACCEPTED, oracle.net.crypto_checksum_types_client=()}
2026-11-30T12:59:00.7692569Z connection options=[host=cnpexdadvm01-scan8.extra.caixa.gov.br port=1521 protocol=TCP service_name=ORAD01BC addr=(ADDRESS=(PROTOCOL=TCP)(HOST=cnpexdadvm01-scan8.extra.caixa.gov.br)(PORT=1521)) conn_data=(DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(PORT=1521)(HOST=10.116.101.25)(HOSTNAME=cnpexdadvm01-scan8.extra.caixa.gov.br))(CONNECT_DATA=(CID=(PROGRAM=QuarkusEntryPoint)(HOST=sidcx-backend-quarkus-des-458-xsqxh)(USER=1001))(SERVICE_NAME=ORAD01BC))) done=true]
2026-11-30T12:59:00.7692905Z onBreakReset=false, dataEOF=false, negotiatedOptions=0x0, connected=false
2026-11-30T12:59:00.7693050Z TTIINIT enabled=false, TTC cookie enabled=false
2026-11-30T12:59:00.7693212Z 
2026-11-30T12:59:00.7693445Z 2026-11-30 09:58:02,274 INFO  [ora.jdbc] (agroal-11) traceId=24E48A26, anoEnabled=true. 
2026-11-30T12:59:00.7693677Z 2026-11-30 09:58:02,275 FINEST [ora.jdbc] (agroal-11) 365 bytes written to the Socket.
2026-11-30T12:59:00.7694004Z 2026-11-30 09:58:07,271 INFO  [ora.jdbc] (agroal-11) Connection establishment interrupted externally, exiting.
2026-11-30T12:59:00.7694338Z 2026-11-30 09:58:07,272 INFO  [ora.jdbc] (agroal-11) throwing: java.sql.SQLRecoverableException: ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7694568Z https://docs.oracle.com/error-help/db/ora-17002/
2026-11-30T12:59:00.7694733Z 	at oracle.jdbc.driver.T4CConnection.handleLogonIOException(T4CConnection.java:1660)
2026-11-30T12:59:00.7694929Z 	at oracle.jdbc.driver.T4CConnection.handleLogonInterruptedIOException(T4CConnection.java:1521)
2026-11-30T12:59:00.7695117Z 	at oracle.jdbc.driver.T4CConnection.logon(T4CConnection.java:1134)
2026-11-30T12:59:00.7695371Z 	at oracle.jdbc.driver.PhysicalConnection.connect(PhysicalConnection.java:1206)
2026-11-30T12:59:00.7695557Z 	at oracle.jdbc.driver.T4CDriverExtension.getConnection(T4CDriverExtension.java:105)
2026-11-30T12:59:00.7695735Z 	at oracle.jdbc.driver.OracleDriver.connect(OracleDriver.java:886)
2026-11-30T12:59:00.7695897Z 	at oracle.jdbc.driver.OracleDriver.connect(OracleDriver.java:693)
2026-11-30T12:59:00.7696060Z 	at io.agroal.pool.ConnectionFactory.createConnection(ConnectionFactory.java:225)
2026-11-30T12:59:00.7696247Z 	at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:580)
2026-11-30T12:59:00.7696431Z 	at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:561)
2026-11-30T12:59:00.7696609Z 	at java.base/java.util.concurrent.FutureTask.run(FutureTask.java:264)
2026-11-30T12:59:00.7696796Z 	at io.agroal.pool.util.PriorityScheduledExecutor.beforeExecute(PriorityScheduledExecutor.java:75)
2026-11-30T12:59:00.7696997Z 	at java.base/java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1134)
2026-11-30T12:59:00.7697198Z 	at java.base/java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:635)
2026-11-30T12:59:00.7697369Z 	at java.base/java.lang.Thread.run(Thread.java:833)
2026-11-30T12:59:00.7697525Z Caused by: java.io.IOException: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7697701Z 	at oracle.jdbc.driver.T4CConnection.handleLogonIOException(T4CConnection.java:1655)
2026-11-30T12:59:00.7697837Z 	... 14 more
2026-11-30T12:59:00.7697953Z Caused by: java.io.InterruptedIOException: Socket read interrupted
2026-11-30T12:59:00.7698123Z 	at oracle.net.nt.TimeoutSocketChannel.doBlockedRead(TimeoutSocketChannel.java:612)
2026-11-30T12:59:00.7698306Z 	at oracle.net.nt.TimeoutSocketChannel.read(TimeoutSocketChannel.java:536)
2026-11-30T12:59:00.7698479Z 	at oracle.net.ns.NSProtocolNIO.doSocketRead(NSProtocolNIO.java:1224)
2026-11-30T12:59:00.7698642Z 	at oracle.net.ns.NIOPacket.readNIOPacket(NIOPacket.java:436)
2026-11-30T12:59:00.7698812Z 	at oracle.net.ns.NSProtocolNIO.negotiateConnection(NSProtocolNIO.java:216)
2026-11-30T12:59:00.7698976Z 	at oracle.net.ns.NSProtocol.connect(NSProtocol.java:352)
2026-11-30T12:59:00.7699151Z 	at oracle.jdbc.driver.T4CConnection.connectNetworkSessionProtocol(T4CConnection.java:3419)
2026-11-30T12:59:00.7699335Z 	at oracle.jdbc.driver.T4CConnection.logon(T4CConnection.java:1018)
2026-11-30T12:59:00.7699455Z 	... 12 more
2026-11-30T12:59:00.7699501Z 
2026-11-30T12:59:00.7699871Z 2026-11-30 09:58:07,273 INFO  [ora.jdbc] (agroal-11) properties={LOCALE=en_US, DriverVersion=23.5.0.24.07, java.library.path: =/usr/java/packages/lib:/usr/lib64:/lib64:/lib:/usr/lib, java.class.path: =/deployments/quarkus-run.jar, java.version: =17.0.7}. 
2026-11-30T12:59:00.7700254Z 2026-11-30 09:58:08,225 WARN  [io.agr.pool] (agroal-11) Datasource '<default>': ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7700482Z https://docs.oracle.com/error-help/db/ora-17002/
2026-11-30T12:59:00.7700743Z 2026-11-30 09:58:07,274 INFO  [ora.jdbc] (agroal-11) entering args (oracle.jdbc.internal.AbstractConnectionBuilder$1@ff16586)
2026-11-30T12:59:00.7701044Z 2026-11-30 09:58:07,275 INFO  [ora.jdbc] (agroal-11) traceId=34C3CEBC. 
2026-11-30T12:59:00.7701334Z 2026-11-30 09:58:07,276 INFO  [ora.jdbc] (agroal-11) throwing: java.sql.SQLRecoverableException: ORA-17002: I/O error: , Authentication lapse 0 ms.
2026-11-30T12:59:00.7701554Z https://docs.oracle.com/error-help/db/ora-17002/
2026-11-30T12:59:00.7701716Z 	at oracle.jdbc.driver.T4CConnection.handleLogonIOException(T4CConnection.java:1660)
2026-11-30T12:59:00.7701911Z 	at oracle.jdbc.driver.T4CConnection.handleLogonInterruptedIOException(T4CConnection.java:1521)
2026-11-30T12:59:00.7702096Z 	at oracle.jdbc.driver.T4CConnection.logon(T4CConnection.java:1134)
2026-11-30T12:59:00.7702269Z 	at oracle.jdbc.driver.PhysicalConnection.connect(PhysicalConnection.java:1206)
2026-11-30T12:59:00.7702509Z 	at oracle.jdbc.driver.T4CDriverExtension.getConnection(T4CDriverExtension.java:105)
2026-11-30T12:59:00.7702751Z 	at oracle.jdbc.driver.OracleDriver.connect(OracleDriver.java:886)
2026-11-30T12:59:00.7702914Z 	at oracle.jdbc.driver.OracleDriver.connect(OracleDriver.java:693)
2026-11-30T12:59:00.7703079Z 	at io.agroal.pool.ConnectionFactory.createConnection(ConnectionFactory.java:225)
2026-11-30T12:59:00.7703335Z 	at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:580)
2026-11-30T12:59:00.7703524Z 	at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:561)
2026-11-30T12:59:00.7703699Z 	at java.base/java.util.concurrent.FutureTask.run(FutureTask.java:264)
2026-11-30T12:59:00.7703884Z 	at io.agroal.pool.util.PriorityScheduledExecutor.beforeExecute(PriorityScheduledExecutor.java:75)
2026-11-30T12:59:00.7704082Z 	at java.base/java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1134)
2026-11-30T12:59:00.7704280Z 	at java.base/java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:635)
2026-11-30T12:59:00.7704446Z 	at java.base/java.lang.Thread.run(Thread.java:833)
2026-11-30T12:59:00.7704592Z Caused by: java.io.IOException: , Authentication lapse 0 ms.
2026-11-30T12:59:00.7704759Z 	at oracle.jdbc.driver.T4CConnection.handleLogonIOException(T4CConnection.java:1655)
2026-11-30T12:59:00.7704898Z 	... 14 more
2026-11-30T12:59:00.7705004Z Caused by: java.io.InterruptedIOException: 
2026-11-30T12:59:00.7705164Z 	at oracle.net.nt.TcpNTAdapter.handleEstablishSocketException(TcpNTAdapter.java:401)
2026-11-30T12:59:00.7705510Z 	at oracle.net.nt.TcpNTAdapter.establishSocket(TcpNTAdapter.java:346)
2026-11-30T12:59:00.7705711Z 	at oracle.net.nt.TcpNTAdapter.connect(TcpNTAdapter.java:224)
2026-11-30T12:59:00.7705869Z 	at oracle.net.nt.ConnOption.connect(ConnOption.java:332)
2026-11-30T12:59:00.7706034Z 	at oracle.net.nt.ConnStrategy.executeConnOption(ConnStrategy.java:1222)
2026-11-30T12:59:00.7706200Z 	at oracle.net.nt.ConnStrategy.execute(ConnStrategy.java:761)
2026-11-30T12:59:00.7706369Z 	at oracle.net.resolver.AddrResolution.resolveAndExecute(AddrResolution.java:711)
2026-11-30T12:59:00.7706539Z 	at oracle.net.ns.NSProtocol.establishConnection(NSProtocol.java:959)
2026-11-30T12:59:00.7706691Z 	at oracle.net.ns.NSProtocol.connect(NSProtocol.java:328)
2026-11-30T12:59:00.7706863Z 	at oracle.jdbc.driver.T4CConnection.connectNetworkSessionProtocol(T4CConnection.java:3419)
2026-11-30T12:59:00.7707041Z 	at oracle.jdbc.driver.T4CConnection.logon(T4CConnection.java:1018)
2026-11-30T12:59:00.7707166Z 	... 12 more
2026-11-30T12:59:00.7707285Z Caused by: java.io.InterruptedIOException: Socket read interrupted
2026-11-30T12:59:00.7707456Z 	at oracle.net.nt.TimeoutSocketChannel.initializeSocketChannel(TimeoutSocketChannel.java:278)
2026-11-30T12:59:00.7707646Z 	at oracle.net.nt.TimeoutSocketChannel.connect(TimeoutSocketChannel.java:235)
2026-11-30T12:59:00.7707820Z 	at oracle.net.nt.TimeoutSocketChannel.<init>(TimeoutSocketChannel.java:202)
2026-11-30T12:59:00.7707991Z 	at oracle.net.nt.TcpNTAdapter.establishSocket(TcpNTAdapter.java:335)
2026-11-30T12:59:00.7708112Z 	... 21 more
2026-11-30T12:59:00.7708157Z 
2026-11-30T12:59:00.7708531Z 2026-11-30 09:58:07,277 INFO  [ora.jdbc] (agroal-11) properties={LOCALE=en_US, DriverVersion=23.5.0.24.07, java.library.path: =/usr/java/packages/lib:/usr/lib64:/lib64:/lib:/usr/lib, java.class.path: =/deployments/quarkus-run.jar, java.version: =17.0.7}. 
2026-11-30T12:59:00.7708984Z 2026-11-30 09:58:08,228 WARN  [io.agr.pool] (agroal-11) Datasource '<default>': ORA-17002: I/O error: , Authentication lapse 0 ms.
2026-11-30T12:59:00.7709205Z https://docs.oracle.com/error-help/db/ora-17002/
2026-11-30T12:59:00.7709718Z 2026-11-30 09:58:08,229 INFO  [io.sma.health] (vert.x-eventloop-thread-0) SRHCK01001: Reporting health down status: {"status":"DOWN","checks":[{"name":"Database connections health check","status":"DOWN","data":{"<default>":"Unable to execute the validation check for the default DataSource: ORA-17002: I/O error: , Authentication lapse 0 ms.\nhttps://docs.oracle.com/error-help/db/ora-17002/"}}]}
2026-11-30T12:59:00.7710214Z 2026-11-30 09:58:12,271 INFO  [ora.jdbc] (agroal-11) entering args (oracle.jdbc.internal.AbstractConnectionBuilder$1@51cd2c7e)
2026-11-30T12:59:00.7710708Z 2026-11-30 09:58:18,223 INFO  [io.sma.health] (vert.x-eventloop-thread-1) SRHCK01001: Reporting health down status: {"status":"DOWN","checks":[{"name":"Database connections health check","status":"DOWN","data":{"<default>":"Unable to execute the validation check for the default DataSource: Acquisition timeout while waiting for new connection"}}]}
2026-11-30T12:59:00.7711031Z 2026-11-30 09:58:12,272 INFO  [ora.jdbc] (agroal-11) traceId=5352A1EA. 
2026-11-30T12:59:00.7711245Z 2026-11-30 09:58:12,273 INFO  [ora.jdbc] (agroal-11) Session Attributes: 
2026-11-30T12:59:00.7711367Z sdu=8192, tdu=2097152
2026-11-30T12:59:00.7711694Z nt: host=cnpexdadvm01-scan8.extra.caixa.gov.br, port=1521, socketOptions={0=YES, 1=NO, 2=0, 38=TLS, 40=false, 11=/deployments/caixa-truststore-acteste-nprd.jks, 17=0, 18=false, 20=true, 23=40, 24=50, 25=0}
2026-11-30T12:59:00.7711890Z     socket=Socket[unconnected]
2026-11-30T12:59:00.7712153Z client profile={oracle.net.encryption_types_client=(), oracle.net.crypto_seed=, oracle.net.authentication_services=(), oracle.net.setFIPSMode=false, oracle.net.kerberos5_mutual_authentication=false, oracle.net.encryption_client=ACCEPTED, oracle.net.crypto_checksum_client=ACCEPTED, oracle.net.crypto_checksum_types_client=()}
2026-11-30T12:59:00.7712887Z connection options=[host=cnpexdadvm01-scan8.extra.caixa.gov.br port=1521 protocol=TCP service_name=ORAD01BC addr=(ADDRESS=(PROTOCOL=TCP)(HOST=cnpexdadvm01-scan8.extra.caixa.gov.br)(PORT=1521)) conn_data=(DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(PORT=1521)(HOST=10.116.101.25)(HOSTNAME=cnpexdadvm01-scan8.extra.caixa.gov.br))(CONNECT_DATA=(CID=(PROGRAM=QuarkusEntryPoint)(HOST=sidcx-backend-quarkus-des-458-xsqxh)(USER=1001))(SERVICE_NAME=ORAD01BC))) done=true]
2026-11-30T12:59:00.7713294Z onBreakReset=false, dataEOF=false, negotiatedOptions=0x0, connected=false
2026-11-30T12:59:00.7713440Z TTIINIT enabled=false, TTC cookie enabled=false
2026-11-30T12:59:00.7713505Z 
2026-11-30T12:59:00.7713705Z 2026-11-30 09:58:12,274 INFO  [ora.jdbc] (agroal-11) traceId=5352A1EA, anoEnabled=true. 
2026-11-30T12:59:00.7713937Z 2026-11-30 09:58:12,275 FINEST [ora.jdbc] (agroal-11) 365 bytes written to the Socket.
2026-11-30T12:59:00.7714193Z 2026-11-30 09:58:17,271 INFO  [ora.jdbc] (agroal-11) Connection establishment interrupted externally, exiting.
2026-11-30T12:59:00.7714524Z 2026-11-30 09:58:17,272 INFO  [ora.jdbc] (agroal-11) throwing: java.sql.SQLRecoverableException: ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7714755Z https://docs.oracle.com/error-help/db/ora-17002/
2026-11-30T12:59:00.7714916Z 	at oracle.jdbc.driver.T4CConnection.handleLogonIOException(T4CConnection.java:1660)
2026-11-30T12:59:00.7715109Z 	at oracle.jdbc.driver.T4CConnection.handleLogonInterruptedIOException(T4CConnection.java:1521)
2026-11-30T12:59:00.7715295Z 	at oracle.jdbc.driver.T4CConnection.logon(T4CConnection.java:1134)
2026-11-30T12:59:00.7715469Z 	at oracle.jdbc.driver.PhysicalConnection.connect(PhysicalConnection.java:1206)
2026-11-30T12:59:00.7715713Z 	at oracle.jdbc.driver.T4CDriverExtension.getConnection(T4CDriverExtension.java:105)
2026-11-30T12:59:00.7715888Z 	at oracle.jdbc.driver.OracleDriver.connect(OracleDriver.java:886)
2026-11-30T12:59:00.7716051Z 	at oracle.jdbc.driver.OracleDriver.connect(OracleDriver.java:693)
2026-11-30T12:59:00.7716214Z 	at io.agroal.pool.ConnectionFactory.createConnection(ConnectionFactory.java:225)
2026-11-30T12:59:00.7716397Z 	at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:580)
2026-11-30T12:59:00.7716580Z 	at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:561)
2026-11-30T12:59:00.7716754Z 	at java.base/java.util.concurrent.FutureTask.run(FutureTask.java:264)
2026-11-30T12:59:00.7716941Z 	at io.agroal.pool.util.PriorityScheduledExecutor.beforeExecute(PriorityScheduledExecutor.java:75)
2026-11-30T12:59:00.7717197Z 	at java.base/java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1134)
2026-11-30T12:59:00.7717396Z 	at java.base/java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:635)
2026-11-30T12:59:00.7717562Z 	at java.base/java.lang.Thread.run(Thread.java:833)
2026-11-30T12:59:00.7717716Z Caused by: java.io.IOException: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7717886Z 	at oracle.jdbc.driver.T4CConnection.handleLogonIOException(T4CConnection.java:1655)
2026-11-30T12:59:00.7718021Z 	... 14 more
2026-11-30T12:59:00.7718137Z Caused by: java.io.InterruptedIOException: Socket read interrupted
2026-11-30T12:59:00.7718301Z 	at oracle.net.nt.TimeoutSocketChannel.doBlockedRead(TimeoutSocketChannel.java:612)
2026-11-30T12:59:00.7718482Z 	at oracle.net.nt.TimeoutSocketChannel.read(TimeoutSocketChannel.java:536)
2026-11-30T12:59:00.7718652Z 	at oracle.net.ns.NSProtocolNIO.doSocketRead(NSProtocolNIO.java:1224)
2026-11-30T12:59:00.7718816Z 	at oracle.net.ns.NIOPacket.readNIOPacket(NIOPacket.java:436)
2026-11-30T12:59:00.7718984Z 	at oracle.net.ns.NSProtocolNIO.negotiateConnection(NSProtocolNIO.java:216)
2026-11-30T12:59:00.7719148Z 	at oracle.net.ns.NSProtocol.connect(NSProtocol.java:352)
2026-11-30T12:59:00.7719320Z 	at oracle.jdbc.driver.T4CConnection.connectNetworkSessionProtocol(T4CConnection.java:3419)
2026-11-30T12:59:00.7719609Z 	at oracle.jdbc.driver.T4CConnection.logon(T4CConnection.java:1018)
2026-11-30T12:59:00.7719738Z 	... 12 more
2026-11-30T12:59:00.7719776Z 
2026-11-30T12:59:00.7720145Z 2026-11-30 09:58:17,273 INFO  [ora.jdbc] (agroal-11) properties={LOCALE=en_US, DriverVersion=23.5.0.24.07, java.library.path: =/usr/java/packages/lib:/usr/lib64:/lib64:/lib:/usr/lib, java.class.path: =/deployments/quarkus-run.jar, java.version: =17.0.7}. 
2026-11-30T12:59:00.7720522Z 2026-11-30 09:58:18,224 WARN  [io.agr.pool] (agroal-11) Datasource '<default>': ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7720751Z https://docs.oracle.com/error-help/db/ora-17002/
2026-11-30T12:59:00.7721005Z 2026-11-30 09:58:22,271 INFO  [ora.jdbc] (agroal-11) entering args (oracle.jdbc.internal.AbstractConnectionBuilder$1@5268e152)
2026-11-30T12:59:00.7721247Z 2026-11-30 09:58:22,272 INFO  [ora.jdbc] (agroal-11) traceId=7DD362AB. 
2026-11-30T12:59:00.7721723Z 2026-11-30 09:58:28,223 INFO  [io.sma.health] (vert.x-eventloop-thread-1) SRHCK01001: Reporting health down status: {"status":"DOWN","checks":[{"name":"Database connections health check","status":"DOWN","data":{"<default>":"Unable to execute the validation check for the default DataSource: Acquisition timeout while waiting for new connection"}}]}
2026-11-30T12:59:00.7722056Z 2026-11-30 09:58:22,273 INFO  [ora.jdbc] (agroal-11) Session Attributes: 
2026-11-30T12:59:00.7722186Z sdu=8192, tdu=2097152
2026-11-30T12:59:00.7722518Z nt: host=cnpexdadvm01-scan8.extra.caixa.gov.br, port=1521, socketOptions={0=YES, 1=NO, 2=0, 38=TLS, 40=false, 11=/deployments/caixa-truststore-acteste-nprd.jks, 17=0, 18=false, 20=true, 23=40, 24=50, 25=0}
2026-11-30T12:59:00.7722716Z     socket=Socket[unconnected]
2026-11-30T12:59:00.7723038Z client profile={oracle.net.encryption_types_client=(), oracle.net.crypto_seed=, oracle.net.authentication_services=(), oracle.net.setFIPSMode=false, oracle.net.kerberos5_mutual_authentication=false, oracle.net.encryption_client=ACCEPTED, oracle.net.crypto_checksum_client=ACCEPTED, oracle.net.crypto_checksum_types_client=()}
2026-11-30T12:59:00.7723816Z connection options=[host=cnpexdadvm01-scan8.extra.caixa.gov.br port=1521 protocol=TCP service_name=ORAD01BC addr=(ADDRESS=(PROTOCOL=TCP)(HOST=cnpexdadvm01-scan8.extra.caixa.gov.br)(PORT=1521)) conn_data=(DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(PORT=1521)(HOST=10.116.101.26)(HOSTNAME=cnpexdadvm01-scan8.extra.caixa.gov.br))(CONNECT_DATA=(CID=(PROGRAM=QuarkusEntryPoint)(HOST=sidcx-backend-quarkus-des-458-xsqxh)(USER=1001))(SERVICE_NAME=ORAD01BC))) done=true]
2026-11-30T12:59:00.7724207Z onBreakReset=false, dataEOF=false, negotiatedOptions=0x0, connected=false
2026-11-30T12:59:00.7724351Z TTIINIT enabled=false, TTC cookie enabled=false
2026-11-30T12:59:00.7724410Z 
2026-11-30T12:59:00.7724611Z 2026-11-30 09:58:22,274 INFO  [ora.jdbc] (agroal-11) traceId=7DD362AB, anoEnabled=true. 
2026-11-30T12:59:00.7724851Z 2026-11-30 09:58:22,275 FINEST [ora.jdbc] (agroal-11) 365 bytes written to the Socket.
2026-11-30T12:59:00.7725112Z 2026-11-30 09:58:27,271 INFO  [ora.jdbc] (agroal-11) Connection establishment interrupted externally, exiting.
2026-11-30T12:59:00.7725442Z 2026-11-30 09:58:27,272 INFO  [ora.jdbc] (agroal-11) throwing: java.sql.SQLRecoverableException: ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7725675Z https://docs.oracle.com/error-help/db/ora-17002/
2026-11-30T12:59:00.7725834Z 	at oracle.jdbc.driver.T4CConnection.handleLogonIOException(T4CConnection.java:1660)
2026-11-30T12:59:00.7726022Z 	at oracle.jdbc.driver.T4CConnection.handleLogonInterruptedIOException(T4CConnection.java:1521)
2026-11-30T12:59:00.7726205Z 	at oracle.jdbc.driver.T4CConnection.logon(T4CConnection.java:1134)
2026-11-30T12:59:00.7726379Z 	at oracle.jdbc.driver.PhysicalConnection.connect(PhysicalConnection.java:1206)
2026-11-30T12:59:00.7726562Z 	at oracle.jdbc.driver.T4CDriverExtension.getConnection(T4CDriverExtension.java:105)
2026-11-30T12:59:00.7726738Z 	at oracle.jdbc.driver.OracleDriver.connect(OracleDriver.java:886)
2026-11-30T12:59:00.7726901Z 	at oracle.jdbc.driver.OracleDriver.connect(OracleDriver.java:693)
2026-11-30T12:59:00.7727095Z 	at io.agroal.pool.ConnectionFactory.createConnection(ConnectionFactory.java:225)
2026-11-30T12:59:00.7727280Z 	at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:580)
2026-11-30T12:59:00.7727463Z 	at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:561)
2026-11-30T12:59:00.7727650Z 	at java.base/java.util.concurrent.FutureTask.run(FutureTask.java:264)
2026-11-30T12:59:00.7727829Z 	at io.agroal.pool.util.PriorityScheduledExecutor.beforeExecute(PriorityScheduledExecutor.java:75)
2026-11-30T12:59:00.7728029Z 	at java.base/java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1134)
2026-11-30T12:59:00.7728225Z 	at java.base/java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:635)
2026-11-30T12:59:00.7728395Z 	at java.base/java.lang.Thread.run(Thread.java:833)
2026-11-30T12:59:00.7728549Z Caused by: java.io.IOException: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7728721Z 	at oracle.jdbc.driver.T4CConnection.handleLogonIOException(T4CConnection.java:1655)
2026-11-30T12:59:00.7728857Z 	... 14 more
2026-11-30T12:59:00.7728979Z Caused by: java.io.InterruptedIOException: Socket read interrupted
2026-11-30T12:59:00.7729148Z 	at oracle.net.nt.TimeoutSocketChannel.doBlockedRead(TimeoutSocketChannel.java:612)
2026-11-30T12:59:00.7729329Z 	at oracle.net.nt.TimeoutSocketChannel.read(TimeoutSocketChannel.java:536)
2026-11-30T12:59:00.7729493Z 	at oracle.net.ns.NSProtocolNIO.doSocketRead(NSProtocolNIO.java:1224)
2026-11-30T12:59:00.7729655Z 	at oracle.net.ns.NIOPacket.readNIOPacket(NIOPacket.java:436)
2026-11-30T12:59:00.7729889Z 	at oracle.net.ns.NSProtocolNIO.negotiateConnection(NSProtocolNIO.java:216)
2026-11-30T12:59:00.7730054Z 	at oracle.net.ns.NSProtocol.connect(NSProtocol.java:352)
2026-11-30T12:59:00.7730228Z 	at oracle.jdbc.driver.T4CConnection.connectNetworkSessionProtocol(T4CConnection.java:3419)
2026-11-30T12:59:00.7730410Z 	at oracle.jdbc.driver.T4CConnection.logon(T4CConnection.java:1018)
2026-11-30T12:59:00.7730534Z 	... 12 more
2026-11-30T12:59:00.7730573Z 
2026-11-30T12:59:00.7730953Z 2026-11-30 09:58:27,273 INFO  [ora.jdbc] (agroal-11) properties={LOCALE=en_US, DriverVersion=23.5.0.24.07, java.library.path: =/usr/java/packages/lib:/usr/lib64:/lib64:/lib:/usr/lib, java.class.path: =/deployments/quarkus-run.jar, java.version: =17.0.7}. 
2026-11-30T12:59:00.7731399Z 2026-11-30 09:58:28,224 WARN  [io.agr.pool] (agroal-11) Datasource '<default>': ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7731626Z https://docs.oracle.com/error-help/db/ora-17002/
2026-11-30T12:59:00.7731885Z 2026-11-30 09:58:32,271 INFO  [ora.jdbc] (agroal-11) entering args (oracle.jdbc.internal.AbstractConnectionBuilder$1@79fc2b06)
2026-11-30T12:59:00.7732428Z 2026-11-30 09:58:38,222 INFO  [io.sma.health] (vert.x-eventloop-thread-1) SRHCK01001: Reporting health down status: {"status":"DOWN","checks":[{"name":"Database connections health check","status":"DOWN","data":{"<default>":"Unable to execute the validation check for the default DataSource: Acquisition timeout while waiting for new connection"}}]}
2026-11-30T12:59:00.7732774Z 2026-11-30 09:58:32,272 INFO  [ora.jdbc] (agroal-11) traceId=546A9C1F. 
2026-11-30T12:59:00.7732987Z 2026-11-30 09:58:32,273 INFO  [ora.jdbc] (agroal-11) Session Attributes: 
2026-11-30T12:59:00.7733168Z sdu=8192, tdu=2097152
2026-11-30T12:59:00.7733511Z nt: host=cnpexdadvm01-scan8.extra.caixa.gov.br, port=1521, socketOptions={0=YES, 1=NO, 2=0, 38=TLS, 40=false, 11=/deployments/caixa-truststore-acteste-nprd.jks, 17=0, 18=false, 20=true, 23=40, 24=50, 25=0}
2026-11-30T12:59:00.7733707Z     socket=Socket[unconnected]
2026-11-30T12:59:00.7733955Z client profile={oracle.net.encryption_types_client=(), oracle.net.crypto_seed=, oracle.net.authentication_services=(), oracle.net.setFIPSMode=false, oracle.net.kerberos5_mutual_authentication=false, oracle.net.encryption_client=ACCEPTED, oracle.net.crypto_checksum_client=ACCEPTED, oracle.net.crypto_checksum_types_client=()}
2026-11-30T12:59:00.7734671Z connection options=[host=cnpexdadvm01-scan8.extra.caixa.gov.br port=1521 protocol=TCP service_name=ORAD01BC addr=(ADDRESS=(PROTOCOL=TCP)(HOST=cnpexdadvm01-scan8.extra.caixa.gov.br)(PORT=1521)) conn_data=(DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(PORT=1521)(HOST=10.116.101.26)(HOSTNAME=cnpexdadvm01-scan8.extra.caixa.gov.br))(CONNECT_DATA=(CID=(PROGRAM=QuarkusEntryPoint)(HOST=sidcx-backend-quarkus-des-458-xsqxh)(USER=1001))(SERVICE_NAME=ORAD01BC))) done=true]
2026-11-30T12:59:00.7735010Z onBreakReset=false, dataEOF=false, negotiatedOptions=0x0, connected=false
2026-11-30T12:59:00.7735158Z TTIINIT enabled=false, TTC cookie enabled=false
2026-11-30T12:59:00.7735215Z 
2026-11-30T12:59:00.7735412Z 2026-11-30 09:58:32,274 INFO  [ora.jdbc] (agroal-11) traceId=546A9C1F, anoEnabled=true. 
2026-11-30T12:59:00.7735649Z 2026-11-30 09:58:32,275 FINEST [ora.jdbc] (agroal-11) 365 bytes written to the Socket.
2026-11-30T12:59:00.7735907Z 2026-11-30 09:58:37,271 INFO  [ora.jdbc] (agroal-11) Connection establishment interrupted externally, exiting.
2026-11-30T12:59:00.7736231Z 2026-11-30 09:58:37,272 INFO  [ora.jdbc] (agroal-11) throwing: java.sql.SQLRecoverableException: ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7736463Z https://docs.oracle.com/error-help/db/ora-17002/
2026-11-30T12:59:00.7736614Z 	at oracle.jdbc.driver.T4CConnection.handleLogonIOException(T4CConnection.java:1660)
2026-11-30T12:59:00.7736807Z 	at oracle.jdbc.driver.T4CConnection.handleLogonInterruptedIOException(T4CConnection.java:1521)
2026-11-30T12:59:00.7737068Z 	at oracle.jdbc.driver.T4CConnection.logon(T4CConnection.java:1134)
2026-11-30T12:59:00.7737241Z 	at oracle.jdbc.driver.PhysicalConnection.connect(PhysicalConnection.java:1206)
2026-11-30T12:59:00.7737423Z 	at oracle.jdbc.driver.T4CDriverExtension.getConnection(T4CDriverExtension.java:105)
2026-11-30T12:59:00.7737597Z 	at oracle.jdbc.driver.OracleDriver.connect(OracleDriver.java:886)
2026-11-30T12:59:00.7737759Z 	at oracle.jdbc.driver.OracleDriver.connect(OracleDriver.java:693)
2026-11-30T12:59:00.7737930Z 	at io.agroal.pool.ConnectionFactory.createConnection(ConnectionFactory.java:225)
2026-11-30T12:59:00.7738112Z 	at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:580)
2026-11-30T12:59:00.7738297Z 	at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:561)
2026-11-30T12:59:00.7738524Z 	at java.base/java.util.concurrent.FutureTask.run(FutureTask.java:264)
2026-11-30T12:59:00.7738709Z 	at io.agroal.pool.util.PriorityScheduledExecutor.beforeExecute(PriorityScheduledExecutor.java:75)
2026-11-30T12:59:00.7738984Z 	at java.base/java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1134)
2026-11-30T12:59:00.7739185Z 	at java.base/java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:635)
2026-11-30T12:59:00.7739352Z 	at java.base/java.lang.Thread.run(Thread.java:833)
2026-11-30T12:59:00.7739508Z Caused by: java.io.IOException: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7739684Z 	at oracle.jdbc.driver.T4CConnection.handleLogonIOException(T4CConnection.java:1655)
2026-11-30T12:59:00.7739824Z 	... 14 more
2026-11-30T12:59:00.7739947Z Caused by: java.io.InterruptedIOException: Socket read interrupted
2026-11-30T12:59:00.7740114Z 	at oracle.net.nt.TimeoutSocketChannel.doBlockedRead(TimeoutSocketChannel.java:612)
2026-11-30T12:59:00.7740290Z 	at oracle.net.nt.TimeoutSocketChannel.read(TimeoutSocketChannel.java:536)
2026-11-30T12:59:00.7740464Z 	at oracle.net.ns.NSProtocolNIO.doSocketRead(NSProtocolNIO.java:1224)
2026-11-30T12:59:00.7740630Z 	at oracle.net.ns.NIOPacket.readNIOPacket(NIOPacket.java:436)
2026-11-30T12:59:00.7740803Z 	at oracle.net.ns.NSProtocolNIO.negotiateConnection(NSProtocolNIO.java:216)
2026-11-30T12:59:00.7740964Z 	at oracle.net.ns.NSProtocol.connect(NSProtocol.java:352)
2026-11-30T12:59:00.7741138Z 	at oracle.jdbc.driver.T4CConnection.connectNetworkSessionProtocol(T4CConnection.java:3419)
2026-11-30T12:59:00.7741317Z 	at oracle.jdbc.driver.T4CConnection.logon(T4CConnection.java:1018)
2026-11-30T12:59:00.7741445Z 	... 12 more
2026-11-30T12:59:00.7741483Z 
2026-11-30T12:59:00.7741853Z 2026-11-30 09:58:37,273 INFO  [ora.jdbc] (agroal-11) properties={LOCALE=en_US, DriverVersion=23.5.0.24.07, java.library.path: =/usr/java/packages/lib:/usr/lib64:/lib64:/lib:/usr/lib, java.class.path: =/deployments/quarkus-run.jar, java.version: =17.0.7}. 
2026-11-30T12:59:00.7742240Z 2026-11-30 09:58:38,223 WARN  [io.agr.pool] (agroal-11) Datasource '<default>': ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7742467Z https://docs.oracle.com/error-help/db/ora-17002/
2026-11-30T12:59:00.7742727Z 2026-11-30 09:58:42,272 INFO  [ora.jdbc] (agroal-11) entering args (oracle.jdbc.internal.AbstractConnectionBuilder$1@571914b1)
2026-11-30T12:59:00.7743279Z 2026-11-30 09:58:48,223 INFO  [io.sma.health] (vert.x-eventloop-thread-1) SRHCK01001: Reporting health down status: {"status":"DOWN","checks":[{"name":"Database connections health check","status":"DOWN","data":{"<default>":"Unable to execute the validation check for the default DataSource: Acquisition timeout while waiting for new connection"}}]}
2026-11-30T12:59:00.7743631Z 2026-11-30 09:58:42,273 INFO  [ora.jdbc] (agroal-11) traceId=1CB64127. 
2026-11-30T12:59:00.7743846Z 2026-11-30 09:58:42,274 INFO  [ora.jdbc] (agroal-11) Session Attributes: 
2026-11-30T12:59:00.7743976Z sdu=8192, tdu=2097152
2026-11-30T12:59:00.7744294Z nt: host=cnpexdadvm01-scan8.extra.caixa.gov.br, port=1521, socketOptions={0=YES, 1=NO, 2=0, 38=TLS, 40=false, 11=/deployments/caixa-truststore-acteste-nprd.jks, 17=0, 18=false, 20=true, 23=40, 24=50, 25=0}
2026-11-30T12:59:00.7744551Z     socket=Socket[unconnected]
2026-11-30T12:59:00.7744811Z client profile={oracle.net.encryption_types_client=(), oracle.net.crypto_seed=, oracle.net.authentication_services=(), oracle.net.setFIPSMode=false, oracle.net.kerberos5_mutual_authentication=false, oracle.net.encryption_client=ACCEPTED, oracle.net.crypto_checksum_client=ACCEPTED, oracle.net.crypto_checksum_types_client=()}
2026-11-30T12:59:00.7745540Z connection options=[host=cnpexdadvm01-scan8.extra.caixa.gov.br port=1521 protocol=TCP service_name=ORAD01BC addr=(ADDRESS=(PROTOCOL=TCP)(HOST=cnpexdadvm01-scan8.extra.caixa.gov.br)(PORT=1521)) conn_data=(DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(PORT=1521)(HOST=10.116.101.26)(HOSTNAME=cnpexdadvm01-scan8.extra.caixa.gov.br))(CONNECT_DATA=(CID=(PROGRAM=QuarkusEntryPoint)(HOST=sidcx-backend-quarkus-des-458-xsqxh)(USER=1001))(SERVICE_NAME=ORAD01BC))) done=true]
2026-11-30T12:59:00.7745943Z onBreakReset=false, dataEOF=false, negotiatedOptions=0x0, connected=false
2026-11-30T12:59:00.7746078Z TTIINIT enabled=false, TTC cookie enabled=false
2026-11-30T12:59:00.7746145Z 
2026-11-30T12:59:00.7746347Z 2026-11-30 09:58:42,275 INFO  [ora.jdbc] (agroal-11) traceId=1CB64127, anoEnabled=true. 
2026-11-30T12:59:00.7746587Z 2026-11-30 09:58:42,276 FINEST [ora.jdbc] (agroal-11) 365 bytes written to the Socket.
2026-11-30T12:59:00.7746851Z 2026-11-30 09:58:47,271 INFO  [ora.jdbc] (agroal-11) Connection establishment interrupted externally, exiting.
2026-11-30T12:59:00.7747173Z 2026-11-30 09:58:47,272 INFO  [ora.jdbc] (agroal-11) throwing: java.sql.SQLRecoverableException: ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7747407Z https://docs.oracle.com/error-help/db/ora-17002/
2026-11-30T12:59:00.7747571Z 	at oracle.jdbc.driver.T4CConnection.handleLogonIOException(T4CConnection.java:1660)
2026-11-30T12:59:00.7747767Z 	at oracle.jdbc.driver.T4CConnection.handleLogonInterruptedIOException(T4CConnection.java:1521)
2026-11-30T12:59:00.7747951Z 	at oracle.jdbc.driver.T4CConnection.logon(T4CConnection.java:1134)
2026-11-30T12:59:00.7748128Z 	at oracle.jdbc.driver.PhysicalConnection.connect(PhysicalConnection.java:1206)
2026-11-30T12:59:00.7748312Z 	at oracle.jdbc.driver.T4CDriverExtension.getConnection(T4CDriverExtension.java:105)
2026-11-30T12:59:00.7748486Z 	at oracle.jdbc.driver.OracleDriver.connect(OracleDriver.java:886)
2026-11-30T12:59:00.7748648Z 	at oracle.jdbc.driver.OracleDriver.connect(OracleDriver.java:693)
2026-11-30T12:59:00.7748818Z 	at io.agroal.pool.ConnectionFactory.createConnection(ConnectionFactory.java:225)
2026-11-30T12:59:00.7749006Z 	at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:580)
2026-11-30T12:59:00.7749190Z 	at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:561)
2026-11-30T12:59:00.7749364Z 	at java.base/java.util.concurrent.FutureTask.run(FutureTask.java:264)
2026-11-30T12:59:00.7749548Z 	at io.agroal.pool.util.PriorityScheduledExecutor.beforeExecute(PriorityScheduledExecutor.java:75)
2026-11-30T12:59:00.7749745Z 	at java.base/java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1134)
2026-11-30T12:59:00.7749944Z 	at java.base/java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:635)
2026-11-30T12:59:00.7750108Z 	at java.base/java.lang.Thread.run(Thread.java:833)
2026-11-30T12:59:00.7750260Z Caused by: java.io.IOException: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7750431Z 	at oracle.jdbc.driver.T4CConnection.handleLogonIOException(T4CConnection.java:1655)
2026-11-30T12:59:00.7750565Z 	... 14 more
2026-11-30T12:59:00.7750684Z Caused by: java.io.InterruptedIOException: Socket read interrupted
2026-11-30T12:59:00.7750844Z 	at oracle.net.nt.TimeoutSocketChannel.doBlockedRead(TimeoutSocketChannel.java:612)
2026-11-30T12:59:00.7751023Z 	at oracle.net.nt.TimeoutSocketChannel.read(TimeoutSocketChannel.java:536)
2026-11-30T12:59:00.7751264Z 	at oracle.net.ns.NSProtocolNIO.doSocketRead(NSProtocolNIO.java:1224)
2026-11-30T12:59:00.7751425Z 	at oracle.net.ns.NIOPacket.readNIOPacket(NIOPacket.java:436)
2026-11-30T12:59:00.7751596Z 	at oracle.net.ns.NSProtocolNIO.negotiateConnection(NSProtocolNIO.java:216)
2026-11-30T12:59:00.7751758Z 	at oracle.net.ns.NSProtocol.connect(NSProtocol.java:352)
2026-11-30T12:59:00.7751932Z 	at oracle.jdbc.driver.T4CConnection.connectNetworkSessionProtocol(T4CConnection.java:3419)
2026-11-30T12:59:00.7752109Z 	at oracle.jdbc.driver.T4CConnection.logon(T4CConnection.java:1018)
2026-11-30T12:59:00.7752235Z 	... 12 more
2026-11-30T12:59:00.7752272Z 
2026-11-30T12:59:00.7752643Z 2026-11-30 09:58:47,273 INFO  [ora.jdbc] (agroal-11) properties={LOCALE=en_US, DriverVersion=23.5.0.24.07, java.library.path: =/usr/java/packages/lib:/usr/lib64:/lib64:/lib:/usr/lib, java.class.path: =/deployments/quarkus-run.jar, java.version: =17.0.7}. 
2026-11-30T12:59:00.7753091Z 2026-11-30 09:58:48,224 WARN  [io.agr.pool] (agroal-11) Datasource '<default>': ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7753387Z https://docs.oracle.com/error-help/db/ora-17002/
2026-11-30T12:59:00.7753648Z 2026-11-30 09:58:52,271 INFO  [ora.jdbc] (agroal-11) entering args (oracle.jdbc.internal.AbstractConnectionBuilder$1@78d70201)
2026-11-30T12:59:00.7753886Z 2026-11-30 09:58:52,272 INFO  [ora.jdbc] (agroal-11) traceId=4AEF4469. 
2026-11-30T12:59:00.7754353Z 2026-11-30 09:58:58,223 INFO  [io.sma.health] (vert.x-eventloop-thread-1) SRHCK01001: Reporting health down status: {"status":"DOWN","checks":[{"name":"Database connections health check","status":"DOWN","data":{"<default>":"Unable to execute the validation check for the default DataSource: Acquisition timeout while waiting for new connection"}}]}
2026-11-30T12:59:00.7754705Z 2026-11-30 09:58:52,273 INFO  [ora.jdbc] (agroal-11) Session Attributes: 
2026-11-30T12:59:00.7754828Z sdu=8192, tdu=2097152
2026-11-30T12:59:00.7755167Z nt: host=cnpexdadvm01-scan8.extra.caixa.gov.br, port=1521, socketOptions={0=YES, 1=NO, 2=0, 38=TLS, 40=false, 11=/deployments/caixa-truststore-acteste-nprd.jks, 17=0, 18=false, 20=true, 23=40, 24=50, 25=0}
2026-11-30T12:59:00.7755363Z     socket=Socket[unconnected]
2026-11-30T12:59:00.7755622Z client profile={oracle.net.encryption_types_client=(), oracle.net.crypto_seed=, oracle.net.authentication_services=(), oracle.net.setFIPSMode=false, oracle.net.kerberos5_mutual_authentication=false, oracle.net.encryption_client=ACCEPTED, oracle.net.crypto_checksum_client=ACCEPTED, oracle.net.crypto_checksum_types_client=()}
2026-11-30T12:59:00.7756325Z connection options=[host=cnpexdadvm01-scan8.extra.caixa.gov.br port=1521 protocol=TCP service_name=ORAD01BC addr=(ADDRESS=(PROTOCOL=TCP)(HOST=cnpexdadvm01-scan8.extra.caixa.gov.br)(PORT=1521)) conn_data=(DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(PORT=1521)(HOST=10.116.101.26)(HOSTNAME=cnpexdadvm01-scan8.extra.caixa.gov.br))(CONNECT_DATA=(CID=(PROGRAM=QuarkusEntryPoint)(HOST=sidcx-backend-quarkus-des-458-xsqxh)(USER=1001))(SERVICE_NAME=ORAD01BC))) done=true]
2026-11-30T12:59:00.7756663Z onBreakReset=false, dataEOF=false, negotiatedOptions=0x0, connected=false
2026-11-30T12:59:00.7756806Z TTIINIT enabled=false, TTC cookie enabled=false
2026-11-30T12:59:00.7756871Z 
2026-11-30T12:59:00.7757069Z 2026-11-30 09:58:52,274 INFO  [ora.jdbc] (agroal-11) traceId=4AEF4469, anoEnabled=true. 
2026-11-30T12:59:00.7757296Z 2026-11-30 09:58:52,275 FINEST [ora.jdbc] (agroal-11) 365 bytes written to the Socket.
2026-11-30T12:59:00.7757552Z 2026-11-30 09:58:57,272 INFO  [ora.jdbc] (agroal-11) Connection establishment interrupted externally, exiting.
2026-11-30T12:59:00.7757875Z 2026-11-30 09:58:57,273 INFO  [ora.jdbc] (agroal-11) throwing: java.sql.SQLRecoverableException: ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7758105Z https://docs.oracle.com/error-help/db/ora-17002/
2026-11-30T12:59:00.7758266Z 	at oracle.jdbc.driver.T4CConnection.handleLogonIOException(T4CConnection.java:1660)
2026-11-30T12:59:00.7758533Z 	at oracle.jdbc.driver.T4CConnection.handleLogonInterruptedIOException(T4CConnection.java:1521)
2026-11-30T12:59:00.7758717Z 	at oracle.jdbc.driver.T4CConnection.logon(T4CConnection.java:1134)
2026-11-30T12:59:00.7758890Z 	at oracle.jdbc.driver.PhysicalConnection.connect(PhysicalConnection.java:1206)
2026-11-30T12:59:00.7759075Z 	at oracle.jdbc.driver.T4CDriverExtension.getConnection(T4CDriverExtension.java:105)
2026-11-30T12:59:00.7759249Z 	at oracle.jdbc.driver.OracleDriver.connect(OracleDriver.java:886)
2026-11-30T12:59:00.7759411Z 	at oracle.jdbc.driver.OracleDriver.connect(OracleDriver.java:693)
2026-11-30T12:59:00.7759570Z 	at io.agroal.pool.ConnectionFactory.createConnection(ConnectionFactory.java:225)
2026-11-30T12:59:00.7759755Z 	at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:580)
2026-11-30T12:59:00.7760000Z 	at io.agroal.pool.ConnectionPool$CreateConnectionTask.call(ConnectionPool.java:561)
2026-11-30T12:59:00.7760176Z 	at java.base/java.util.concurrent.FutureTask.run(FutureTask.java:264)
2026-11-30T12:59:00.7760360Z 	at io.agroal.pool.util.PriorityScheduledExecutor.beforeExecute(PriorityScheduledExecutor.java:75)
2026-11-30T12:59:00.7760559Z 	at java.base/java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1134)
2026-11-30T12:59:00.7760754Z 	at java.base/java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:635)
2026-11-30T12:59:00.7760920Z 	at java.base/java.lang.Thread.run(Thread.java:833)
2026-11-30T12:59:00.7761071Z Caused by: java.io.IOException: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7761243Z 	at oracle.jdbc.driver.T4CConnection.handleLogonIOException(T4CConnection.java:1655)
2026-11-30T12:59:00.7761380Z 	... 14 more
2026-11-30T12:59:00.7761497Z Caused by: java.io.InterruptedIOException: Socket read interrupted
2026-11-30T12:59:00.7761665Z 	at oracle.net.nt.TimeoutSocketChannel.doBlockedRead(TimeoutSocketChannel.java:612)
2026-11-30T12:59:00.7761852Z 	at oracle.net.nt.TimeoutSocketChannel.read(TimeoutSocketChannel.java:536)
2026-11-30T12:59:00.7762026Z 	at oracle.net.ns.NSProtocolNIO.doSocketRead(NSProtocolNIO.java:1224)
2026-11-30T12:59:00.7762188Z 	at oracle.net.ns.NIOPacket.readNIOPacket(NIOPacket.java:436)
2026-11-30T12:59:00.7762401Z 	at oracle.net.ns.NSProtocolNIO.negotiateConnection(NSProtocolNIO.java:216)
2026-11-30T12:59:00.7762579Z 	at oracle.net.ns.NSProtocol.connect(NSProtocol.java:352)
2026-11-30T12:59:00.7762752Z 	at oracle.jdbc.driver.T4CConnection.connectNetworkSessionProtocol(T4CConnection.java:3419)
2026-11-30T12:59:00.7762934Z 	at oracle.jdbc.driver.T4CConnection.logon(T4CConnection.java:1018)
2026-11-30T12:59:00.7763051Z 	... 12 more
2026-11-30T12:59:00.7763155Z 
2026-11-30T12:59:00.7763542Z 2026-11-30 09:58:57,274 INFO  [ora.jdbc] (agroal-11) properties={LOCALE=en_US, DriverVersion=23.5.0.24.07, java.library.path: =/usr/java/packages/lib:/usr/lib64:/lib64:/lib:/usr/lib, java.class.path: =/deployments/quarkus-run.jar, java.version: =17.0.7}. 
2026-11-30T12:59:00.7763925Z 2026-11-30 09:58:58,223 WARN  [io.agr.pool] (agroal-11) Datasource '<default>': ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30T12:59:00.7764148Z https://docs.oracle.com/error-help/db/ora-17002/
2026-11-30T12:59:00.7767068Z ##[section]Finishing: Logs da Aplicação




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
SIDCX-backend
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
SIDCX

SIDCX-backend
Predefined variables
Filter by keywords
Scope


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
7390
CGC_UNIDADE_OPS
7259
PASSWORD_TRUSTSTORE
changeit
SISTEMAAMBIENTE
prd
SISTEMANOME
SIDCX-backend
SITE
okd4_nprd
SITE
okd4_prd
TemplateRelease_OKD
openshift/quarkus-caixa-release
UNIDADE
BR
Row 9

Row 6

Row 2

Row 2

Row 2

Row 2

Row 3

No pipelines match your search

Select a release pipeline to view its releases

No pipelines match your search

Select a release pipeline to view its releases

14 pipelines found

Select a release pipeline to view its releases

3 pipelines found

Select a release pipeline to view its releases

3 pipelines found

Row 3

Row 4

Row 2

Showing filters 1 through 2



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
OperatorHub
Installed Operators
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
Storage
Builds
Observe
Compute
User Management
Administration

Project: sidcx-des
DeploymentConfigs

Name
back
/
Name
back

Name

Status

Labels

Pod selector
DeploymentConfig
DC
sidcx-backend-quarkus-des
1 of 1 pods	
CGC_DES
=
7390
CGC_OPS
=
7259
UNIDADE
app
=
sidcx-backend-quarkus-des
application
=
sidcx-backend-quarkus-des
template
=
quarkus-caixa-release
name=sidcx-backend-quarkus-des

DeploymentConfig
DC
sidcx-backend-remanejamento-des
1 of 1 pods	
CGC_DES
=
7390
CGC_OPS
=
7259
app
=
sidcx-backend-remanejamento-des
application
=
sidcx-backend-remanejamento-des
template
=
quarkus-caixa-release
name=sidcx-backend-remanejamento-des

DeploymentConfig
DC
sidcx-transferegov-backend-des
1 of 1 pods	
CGC_DES
=
7390
CGC_OPS
=
7259
UNIDADE
=
BR
app
=
sidcx-transferegov-backend-des
application
=
sidcx-transferegov-backend-des
template
=
quarkus-caixa-release
name=sidcx-transferegov-backend-des




tem algo errado porque tem esse omde de quakus ali???


<img width="1855" height="902" alt="image" src="https://github.com/user-attachments/assets/1bc4f527-4c5b-4711-814e-7f74e1834560" />


o souce alias ta apontando errado.

<img width="1865" height="890" alt="image" src="https://github.com/user-attachments/assets/67c71397-50ee-45a9-9a0f-a7e97c78e50e" />



acho que algue mrenomeu nao achei esse d equarkus


e outra tem um pod de hoje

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
OperatorHub
Installed Operators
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
Storage
Builds
Observe
Compute
User Management
Administration

Project: sidcx-des
DeploymentConfigs
DeploymentConfig details
DeploymentConfig
DC
sidcx-backend-quarkus-des

Actions
Details
YAML
ReplicationControllers
Pods
Environment
Events

Filter

Name
Search by name...
/

Name

Status

Ready

Restarts

Owner

Memory

CPU

Created
Pod
P
sidcx-backend-quarkus-des-451-dnxss
Running
0/1	0	
ReplicationController
RC
sidcx-backend-quarkus-des-451
408,9 MiB	0,003 cores	
30 de nov. de 2026, 08:41


que confusao eim
