2026-12-01T23:24:09.8575925Z ##[section]Starting: Logs da Aplicação
2026-12-01T23:24:09.8578934Z ==============================================================================
2026-12-01T23:24:09.8579019Z Task         : Bash
2026-12-01T23:24:09.8579060Z Description  : Run a Bash script on macOS, Linux, or Windows
2026-12-01T23:24:09.8579122Z Version      : 3.227.0
2026-12-01T23:24:09.8579175Z Author       : Microsoft Corporation
2026-12-01T23:24:09.8579221Z Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/utility/bash
2026-12-01T23:24:09.8579287Z ==============================================================================
2026-12-01T23:24:10.6063939Z Generating script.
2026-12-01T23:24:10.6076350Z ========================== Starting Command Output ===========================
2026-12-01T23:24:10.6084499Z [command]/bin/bash /opt/ads-agent/_work/_temp/8cb9eb03-b2a9-450d-82ff-a6d4340fed77.sh
2026-12-01T23:24:10.6152620Z + shopt -s expand_aliases
2026-12-01T23:24:10.6152787Z + [[ -n okd4_nprd ]]
2026-12-01T23:24:10.6152979Z + [[ okd4_nprd =~ ocp ]]
2026-12-01T23:24:10.6153098Z + [[ -n okd4_nprd ]]
2026-12-01T23:24:10.6153211Z + [[ okd4_nprd =~ (okd4|openshift|apl4) ]]
2026-12-01T23:24:10.6153362Z + app=sitch-jsf-backend-des
2026-12-01T23:24:10.6153470Z + oc version
2026-12-01T23:24:10.7598492Z oc v3.11.0+0cbc58b
2026-12-01T23:24:10.7598719Z kubernetes v1.11.0+d4cacc0
2026-12-01T23:24:10.7599024Z features: Basic-Auth GSSAPI Kerberos SPNEGO
2026-12-01T23:24:10.7722229Z 
2026-12-01T23:24:10.7722963Z Server https://api.nprd.caixa:6443
2026-12-01T23:24:10.7723671Z kubernetes v1.25.0-2824+27e744f55d2e99-dirty
2026-12-01T23:24:10.7763875Z ++ oc get pod -l name=sitch-jsf-backend-des -n sitch-des -o 'jsonpath={range .items[*]}{.metadata.name}{"\n"}' --sort-by=.metadata.creationTimestamp
2026-12-01T23:24:10.7765366Z ++ tac
2026-12-01T23:24:10.7765884Z ++ grep -v '^$'
2026-12-01T23:24:10.7766013Z ++ head -n1
2026-12-01T23:24:11.0356603Z + last_pod=sitch-jsf-backend-des-135-nxpqc
2026-12-01T23:24:11.0356874Z + echo 'Logs do POD: sitch-jsf-backend-des-135-nxpqc'
2026-12-01T23:24:11.0357095Z + oc logs sitch-jsf-backend-des-135-nxpqc -c sitch-jsf-backend-des -n sitch-des
2026-12-01T23:24:11.0357281Z Logs do POD: sitch-jsf-backend-des-135-nxpqc
2026-12-01T23:24:11.3712257Z =========================================================================
2026-12-01T23:24:11.3712388Z 
2026-12-01T23:24:11.3713174Z   JBoss Bootstrap Environment
2026-12-01T23:24:11.3713458Z 
2026-12-01T23:24:11.3713619Z   JBOSS_HOME: /opt/jboss
2026-12-01T23:24:11.3713680Z 
2026-12-01T23:24:11.3713775Z   JAVA: /usr/java/latest/bin/java
2026-12-01T23:24:11.3714281Z 
2026-12-01T23:24:11.3716406Z   JAVA_OPTS:  -Xlog:gc*:file="/opt/jboss/standalone/log/gc.log":time,uptimemillis:filecount=5,filesize=3M -Xms1024m -Xmx2048m -XX:MetaspaceSize=256m -XX:MaxMetaspaceSize=512m -Djava.net.preferIPv4Stack=true -Djboss.modules.system.pkgs=org.jboss.byteman,org.jboss.logmanager -Djava.awt.headless=true -Djavax.net.ssl.trustStore=/opt/jboss/standalone/configuration/caixa-truststore-acteste-nprd.jks -Djavax.net.ssl.trustStorePassword=changeit -Djboss.modules.policy-permissions=true -server -XX:+ExplicitGCInvokesConcurrent -XX:+UseG1GC -XX:MaxGCPauseMillis=500 -Xbootclasspath/a:/opt/jboss/modules/system/layers/base/org/wildfly/common/main/wildfly-common-1.5.4.Final-redhat-00001.jar -Xbootclasspath/a:/opt/jboss/modules/system/layers/base/org/jboss/logmanager/main/jboss-logmanager-2.1.18.Final-redhat-00001.jar -Dsun.util.logging.disableCallerCheck=true -Djava.util.logging.manager=org.jboss.logmanager.LogManager -javaagent:/opt/jmx_exporter/jmx_prometheus.jar=8778:/opt/jmx_exporter/jmx_prometheus.yaml -Djboss.http.proxy-address-forwarding=true  --add-exports=java.base/sun.nio.ch=ALL-UNNAMED --add-exports=jdk.unsupported/sun.misc=ALL-UNNAMED --add-exports=jdk.unsupported/sun.reflect=ALL-UNNAMED --add-exports=java.desktop/sun.awt=ALL-UNNAMED --add-exports=java.naming/com.sun.jndi.ldap=ALL-UNNAMED --add-opens=java.base/java.lang=ALL-UNNAMED --add-opens=java.base/java.lang.invoke=ALL-UNNAMED --add-opens=java.base/java.lang.reflect=ALL-UNNAMED --add-opens=java.base/java.io=ALL-UNNAMED --add-opens=java.base/java.security=ALL-UNNAMED --add-opens=java.base/java.util=ALL-UNNAMED --add-opens=java.base/java.util.concurrent=ALL-UNNAMED --add-opens=java.management/javax.management=ALL-UNNAMED --add-opens=java.naming/javax.naming=ALL-UNNAMED
2026-12-01T23:24:11.3717607Z 
2026-12-01T23:24:11.3717743Z =========================================================================
2026-12-01T23:24:11.3717809Z 
2026-12-01T23:24:11.3717941Z Dec 01, 2026 8:22:58 PM java.lang.System$LoggerFinder lambda$accessProvider$0
2026-12-01T23:24:11.3718105Z WARNING: Failed to instantiate LoggerFinder provider; Using default.
2026-12-01T23:24:11.3718353Z [0m20:22:58,725 INFO  [org.jboss.modules] (main) JBoss Modules version 1.12.0.Final-redhat-00001
2026-12-01T23:24:11.3718607Z [0m[0m20:22:59,748 INFO  [org.jboss.msc] (main) JBoss MSC version 1.4.12.Final-redhat-00001
2026-12-01T23:24:11.3718852Z [0m[0m20:22:59,753 INFO  [org.jboss.threads] (main) JBoss Threads version 2.4.0.Final-redhat-00001
2026-12-01T23:24:11.3719150Z [0m[0m20:23:00,034 INFO  [org.jboss.as] (MSC service thread 1-2) WFLYSRV0049: JBoss EAP 7.4.4.GA (WildFly Core 15.0.8.Final-redhat-00001) starting
2026-12-01T23:24:11.3719504Z [0m[0m20:23:00,244 INFO  [org.jboss.vfs] (MSC service thread 1-4) VFS000002: Failed to clean existing content for temp file provider of type temp. Enable DEBUG level log to find what caused this
2026-12-01T23:24:11.3719750Z [0mWARNING: An illegal reflective access operation has occurred
2026-12-01T23:24:11.3720214Z WARNING: Illegal reflective access by org.wildfly.extension.elytron.SSLDefinitions (jar:file:/opt/jboss/modules/system/layers/base/.overlays/layer-base-jboss-eap-7.4.4.CP/org/wildfly/extension/elytron/main/wildfly-elytron-integration-15.0.8.Final-redhat-00001.jar!/) to method com.sun.net.ssl.internal.ssl.Provider.isFIPS()
2026-12-01T23:24:11.3720514Z WARNING: Please consider reporting this to the maintainers of org.wildfly.extension.elytron.SSLDefinitions
2026-12-01T23:24:11.3720764Z WARNING: Use --illegal-access=warn to enable warnings of further illegal reflective access operations
2026-12-01T23:24:11.3720924Z WARNING: All illegal access operations will be denied in a future release
2026-12-01T23:24:11.3721193Z [0m20:23:02,429 INFO  [org.wildfly.security] (ServerService Thread Pool -- 29) ELY00001: WildFly Elytron version 1.15.11.Final-redhat-00002
2026-12-01T23:24:11.3723123Z [0m[0m20:23:03,322 INFO  [org.jboss.as.controller.management-deprecated] (ServerService Thread Pool -- 19) WFLYCTL0033: Extension 'security' is deprecated and may not be supported in future versions
2026-12-01T23:24:11.3724020Z [0m[0m20:23:04,134 INFO  [org.jboss.as.controller.management-deprecated] (Controller Boot Thread) WFLYCTL0028: Attribute 'security-realm' in the resource at address '/core-service=management/management-interface=http-interface' is deprecated, and may be removed in a future version. See the attribute description in the output of the read-resource-description operation to learn more about the deprecation.
2026-12-01T23:24:11.3724819Z [0m[0m20:23:04,228 INFO  [org.jboss.as.controller.management-deprecated] (ServerService Thread Pool -- 16) WFLYCTL0028: Attribute 'security-realm' in the resource at address '/subsystem=undertow/server=default-server/https-listener=https' is deprecated, and may be removed in a future version. See the attribute description in the output of the read-resource-description operation to learn more about the deprecation.
2026-12-01T23:24:11.3725436Z [0m[0m20:23:05,030 INFO  [org.jboss.as.repository] (ServerService Thread Pool -- 19) WFLYDR0001: Content added at location /opt/jboss/standalone/data/content/0c/0536d3145727ca694278af96a92503d7fc2ed6/content
2026-12-01T23:24:11.3725801Z [0m[0m20:23:05,141 INFO  [org.jboss.as.server] (Controller Boot Thread) WFLYSRV0039: Creating http management service using socket-binding (management-http)
2026-12-01T23:24:11.3726077Z [0m[0m20:23:05,237 INFO  [org.xnio] (MSC service thread 1-1) XNIO version 3.8.6.Final-redhat-00001
2026-12-01T23:24:11.3726445Z [0m[0m20:23:05,242 INFO  [org.xnio.nio] (MSC service thread 1-1) XNIO NIO Implementation Version 3.8.6.Final-redhat-00001
2026-12-01T23:24:11.3726723Z [0m[0m20:23:05,344 INFO  [org.jboss.remoting] (MSC service thread 1-2) JBoss Remoting version 5.0.23.SP1-redhat-00001
2026-12-01T23:24:11.3727088Z [0m[0m20:23:05,432 INFO  [org.wildfly.extension.io] (ServerService Thread Pool -- 52) WFLYIO001: Worker 'default' has auto-configured to 64 IO threads with 512 max task threads based on your 32 available processors
2026-12-01T23:24:11.3727557Z [0m[33m20:23:05,434 WARN  [org.jboss.as.txn] (ServerService Thread Pool -- 70) WFLYTX0013: The node-identifier attribute on the /subsystem=transactions is set to the default value. This is a danger for environments running multiple servers. Please make sure the attribute value is unique.
2026-12-01T23:24:11.3727926Z [0m[0m20:23:05,439 INFO  [org.wildfly.extension.health] (ServerService Thread Pool -- 50) WFLYHEALTH0001: Activating Base Health Subsystem
2026-12-01T23:24:11.3728250Z [0m[0m20:23:05,441 INFO  [org.jboss.as.jsf] (ServerService Thread Pool -- 58) WFLYJSF0007: Activated the following Jakarta Server Faces Implementations: [main]
2026-12-01T23:24:11.3730910Z [0m[0m20:23:05,442 INFO  [org.jboss.as.jaxrs] (ServerService Thread Pool -- 53) WFLYRS0016: RESTEasy version 3.15.3.Final-redhat-00001
2026-12-01T23:24:11.3731213Z [0m[0m20:23:05,446 INFO  [org.jboss.as.security] (ServerService Thread Pool -- 68) WFLYSEC0002: Activating Security Subsystem
2026-12-01T23:24:11.3731530Z [0m[0m20:23:05,520 INFO  [org.jboss.as.security] (MSC service thread 1-5) WFLYSEC0001: Current PicketBox version=5.0.3.Final-redhat-00008
2026-12-01T23:24:11.3731838Z [0m[0m20:23:05,528 INFO  [org.jboss.as.clustering.infinispan] (ServerService Thread Pool -- 51) WFLYCLINF0001: Activating Infinispan subsystem.
2026-12-01T23:24:11.3732128Z [0m[0m20:23:05,530 INFO  [org.jboss.as.webservices] (ServerService Thread Pool -- 72) WFLYWS0002: Activating WebServices Extension
2026-12-01T23:24:11.3732412Z [0m[0m20:23:05,534 INFO  [org.jboss.as.naming] (ServerService Thread Pool -- 62) WFLYNAM0001: Activating Naming Subsystem
2026-12-01T23:24:11.3732725Z [0m[0m20:23:05,637 INFO  [org.jboss.as.connector] (MSC service thread 1-6) WFLYJCA0009: Starting Jakarta Connectors Subsystem (WildFly/IronJacamar 1.5.3.Final-redhat-00001)
2026-12-01T23:24:11.3733041Z [0m[0m20:23:05,824 INFO  [org.wildfly.extension.metrics] (ServerService Thread Pool -- 61) WFLYMETRICS0001: Activating Base Metrics Subsystem
2026-12-01T23:24:11.3733477Z [0m[0m20:23:06,021 INFO  [org.jboss.as.connector.subsystems.datasources] (ServerService Thread Pool -- 42) WFLYJCA0005: Deploying non-JDBC-compliant driver class org.postgresql.Driver (version 42.2)
2026-12-01T23:24:11.3733807Z [0m[0m20:23:06,033 INFO  [org.wildfly.extension.undertow] (MSC service thread 1-2) WFLYUT0003: Undertow 2.2.16.Final-redhat-00001 starting
2026-12-01T23:24:11.3734115Z [0m[0m20:23:06,131 INFO  [org.jboss.as.connector.deployers.jdbc] (MSC service thread 1-2) WFLYJCA0018: Started Driver service with driver-name = postgresql
2026-12-01T23:24:11.3734538Z [0m[0m20:23:06,145 INFO  [org.jboss.as.connector.subsystems.datasources] (ServerService Thread Pool -- 42) WFLYJCA0004: Deploying JDBC-compliant driver class org.h2.Driver (version 1.4)
2026-12-01T23:24:11.3734878Z [0m[0m20:23:06,221 INFO  [org.jboss.as.naming] (MSC service thread 1-2) WFLYNAM0003: Starting Naming Service
2026-12-01T23:24:11.3735274Z [0m[0m20:23:06,223 INFO  [org.jboss.as.mail.extension] (MSC service thread 1-6) WFLYMAIL0001: Bound mail session [java:jboss/mail/Default]
2026-12-01T23:24:11.3735600Z [0m[0m20:23:06,225 INFO  [org.jboss.as.connector.deployers.jdbc] (MSC service thread 1-2) WFLYJCA0018: Started Driver service with driver-name = h2
2026-12-01T23:24:11.3735952Z [0m[33m20:23:07,225 WARN  [org.wildfly.extension.elytron] (MSC service thread 1-1) WFLYELY00023: KeyStore file '/opt/jboss/standalone/configuration/application.keystore' does not exist. Used blank.
2026-12-01T23:24:11.3736479Z [0m[0m20:23:07,327 INFO  [org.wildfly.extension.undertow] (ServerService Thread Pool -- 71) WFLYUT0014: Creating file handler for path '/opt/jboss/welcome-content' with options [directory-listing: 'false', follow-symlink: 'false', case-sensitive: 'true', safe-symlink-paths: '[]']
2026-12-01T23:24:11.3736944Z [0m[0m20:23:07,424 INFO  [org.jboss.as.ejb3] (MSC service thread 1-7) WFLYEJB0481: Strict pool slsb-strict-max-pool is using a max instance size of 512 (per class), which is derived from thread worker pool sizing.
2026-12-01T23:24:11.3737349Z [0m[0m20:23:07,424 INFO  [org.jboss.as.ejb3] (MSC service thread 1-2) WFLYEJB0482: Strict pool mdb-strict-max-pool is using a max instance size of 128 (per class), which is derived from the number of CPUs on this host.
2026-12-01T23:24:11.3737795Z [0m[33m20:23:07,522 WARN  [org.wildfly.extension.elytron] (MSC service thread 1-2) WFLYELY01084: KeyStore /opt/jboss/standalone/configuration/application.keystore not found, it will be auto generated on first use with a self-signed certificate for host localhost
2026-12-01T23:24:11.3738141Z [0m[0m20:23:07,921 INFO  [org.wildfly.extension.undertow] (MSC service thread 1-5) WFLYUT0012: Started server default-server.
2026-12-01T23:24:11.3738395Z [0m[0m20:23:07,921 INFO  [org.wildfly.extension.undertow] (MSC service thread 1-5) Queuing requests.
2026-12-01T23:24:11.3738658Z [0m[0m20:23:07,923 INFO  [org.wildfly.extension.undertow] (MSC service thread 1-5) WFLYUT0018: Host default-host starting
2026-12-01T23:24:11.3738970Z [0m[0m20:23:08,226 INFO  [org.wildfly.extension.undertow] (MSC service thread 1-7) WFLYUT0006: Undertow HTTP listener default listening on 0.0.0.0:8080
2026-12-01T23:24:11.3739293Z [0m[0m20:23:08,226 INFO  [org.wildfly.extension.undertow] (MSC service thread 1-4) WFLYUT0006: Undertow AJP listener ajp listening on 0.0.0.0:8009
2026-12-01T23:24:11.3739647Z [0m[0m20:23:08,426 INFO  [org.jboss.as.connector.subsystems.datasources] (MSC service thread 1-7) WFLYJCA0098: Bound non-transactional data source: java:jboss/datasources/siico-tch-ds
2026-12-01T23:24:11.3739969Z [0m[0m20:23:08,928 INFO  [org.jboss.as.ejb3] (MSC service thread 1-2) WFLYEJB0493: Jakarta Enterprise Beans subsystem suspension complete
2026-12-01T23:24:11.3740298Z [0m[0m20:23:09,026 INFO  [org.jboss.as.connector.subsystems.datasources] (MSC service thread 1-5) WFLYJCA0001: Bound data source [java:jboss/datasources/ExampleDS]
2026-12-01T23:24:11.3740628Z [0m[0m20:23:09,026 INFO  [org.jboss.as.connector.subsystems.datasources] (MSC service thread 1-4) WFLYJCA0001: Bound data source [java:jboss/datasources/sitch-ds]
2026-12-01T23:24:11.3741022Z [0m[0m20:23:09,229 INFO  [org.jboss.as.patching] (MSC service thread 1-4) WFLYPAT0050: JBoss EAP cumulative patch ID is: jboss-eap-7.4.4.CP, one-off patches include: none
2026-12-01T23:24:11.3741955Z [0m[33m20:23:09,239 WARN  [org.jboss.as.domain.management.security] (MSC service thread 1-3) WFLYDM0111: Keystore /opt/jboss/standalone/configuration/application.keystore not found, it will be auto generated on first use with a self signed certificate for host localhost
2026-12-01T23:24:11.3742359Z [0m[0m20:23:09,242 INFO  [org.jboss.as.server.deployment.scanner] (MSC service thread 1-2) WFLYDS0013: Started FileSystemDeploymentService for directory /opt/jboss/standalone/deployments
2026-12-01T23:24:11.3742718Z [0m[0m20:23:09,341 INFO  [org.jboss.as.server.deployment] (MSC service thread 1-7) WFLYSRV0027: Starting deployment of "sitch-jsf-backend.war" (runtime-name: "sitch-jsf-backend.war")
2026-12-01T23:24:11.3743053Z [0m[0m20:23:09,436 INFO  [org.wildfly.extension.undertow] (MSC service thread 1-5) WFLYUT0006: Undertow HTTPS listener https listening on 0.0.0.0:8443
2026-12-01T23:24:11.3743391Z [0m[0m20:23:09,832 INFO  [org.jboss.ws.common.management] (MSC service thread 1-3) JBWS022052: Starting JBossWS 5.4.4.Final-redhat-00001 (Apache CXF 3.3.12.redhat-00001) 
2026-12-01T23:24:11.3743804Z [0m[33m20:23:19,781 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-4) WFLYSRV0059: Class Path entry commons-logging.jar in /content/sitch-jsf-backend.war/WEB-INF/lib/mockejb-0.6-beta2.jar  does not point to a valid jar for a Class-Path reference.
2026-12-01T23:24:11.3744199Z [0m[0m20:23:21,237 INFO  [org.jboss.as.jpa] (MSC service thread 1-3) WFLYJPA0002: Read persistence.xml for sitchPersistUnit
2026-12-01T23:24:11.3744556Z [0m[0m20:23:21,237 INFO  [org.jboss.as.jpa] (MSC service thread 1-3) WFLYJPA0002: Read persistence.xml for SiicoPersistUnit
2026-12-01T23:24:11.3744950Z [0m[0m20:23:22,539 INFO  [org.jipijapa] (MSC service thread 1-4) JIPIORMV53020253: Second level cache enabled for sitch-jsf-backend.war#SiicoPersistUnit
2026-12-01T23:24:11.3745456Z [0m[0m20:23:22,620 INFO  [org.jipijapa] (MSC service thread 1-4) JIPIORMV53020253: Second level cache enabled for sitch-jsf-backend.war#sitchPersistUnit
2026-12-01T23:24:11.3745818Z [0m[0m20:23:23,931 INFO  [org.jboss.keycloak] (MSC service thread 1-2) Keycloak subsystem override for deployment sitch-jsf-backend.war
2026-12-01T23:24:11.3746185Z [0m[0m20:23:23,932 INFO  [org.jboss.weld.deployer] (MSC service thread 1-2) WFLYWELD0003: Processing weld deployment sitch-jsf-backend.war
2026-12-01T23:24:11.3746579Z [0m[0m20:23:23,939 INFO  [org.infinispan.CONTAINER] (ServerService Thread Pool -- 75) ISPN000128: Infinispan version: Infinispan 'Corona Extra' 11.0.15.Final-redhat-00001
2026-12-01T23:24:11.3746997Z [0m[0m20:23:24,228 INFO  [org.jboss.as.jpa] (ServerService Thread Pool -- 75) WFLYJPA0010: Starting Persistence Unit (phase 1 of 2) Service 'sitch-jsf-backend.war#SiicoPersistUnit'
2026-12-01T23:24:11.3747419Z [0m[0m20:23:24,228 INFO  [org.jboss.as.jpa] (ServerService Thread Pool -- 76) WFLYJPA0010: Starting Persistence Unit (phase 1 of 2) Service 'sitch-jsf-backend.war#sitchPersistUnit'
2026-12-01T23:24:11.3747799Z [0m[0m20:23:24,732 INFO  [org.hibernate.validator.internal.util.Version] (MSC service thread 1-2) HV000001: Hibernate Validator 6.0.22.Final-redhat-00002
2026-12-01T23:24:11.3748166Z [0m[0m20:23:24,839 INFO  [org.hibernate.Version] (ServerService Thread Pool -- 75) HHH000412: Hibernate Core {5.3.25.Final-redhat-00002}
2026-12-01T23:24:11.3748517Z [0m[0m20:23:24,840 INFO  [org.hibernate.cfg.Environment] (ServerService Thread Pool -- 75) HHH000206: hibernate.properties not found
2026-12-01T23:24:11.3749034Z [0m[0m20:23:25,326 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'CorrentistaDao' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:
2026-12-01T23:24:11.3749331Z 
2026-12-01T23:24:11.3749616Z 	java:global/sitch-jsf-backend/CorrentistaDao!br.gov.caixa.sitch.dao.CorrentistaDao
2026-12-01T23:24:11.3749913Z 	java:app/sitch-jsf-backend/CorrentistaDao!br.gov.caixa.sitch.dao.CorrentistaDao
2026-12-01T23:24:11.3750128Z 	java:module/CorrentistaDao!br.gov.caixa.sitch.dao.CorrentistaDao
2026-12-01T23:24:11.3750376Z 	java:global/sitch-jsf-backend/CorrentistaDao
2026-12-01T23:24:11.3750614Z 	java:app/sitch-jsf-backend/CorrentistaDao
2026-12-01T23:24:11.3750768Z 	java:module/CorrentistaDao
2026-12-01T23:24:11.3750840Z 
2026-12-01T23:24:11.3751264Z [0m[0m20:23:25,326 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'HistoricoSituacaoDao' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:
2026-12-01T23:24:11.3751440Z 
2026-12-01T23:24:11.3751699Z 	java:global/sitch-jsf-backend/HistoricoSituacaoDao!br.gov.caixa.sitch.dao.HistoricoSituacaoDao
2026-12-01T23:24:11.3752032Z 	java:app/sitch-jsf-backend/HistoricoSituacaoDao!br.gov.caixa.sitch.dao.HistoricoSituacaoDao
2026-12-01T23:24:11.3752253Z 	java:module/HistoricoSituacaoDao!br.gov.caixa.sitch.dao.HistoricoSituacaoDao
2026-12-01T23:24:11.3752521Z 	java:global/sitch-jsf-backend/HistoricoSituacaoDao
2026-12-01T23:24:11.3752755Z 	java:app/sitch-jsf-backend/HistoricoSituacaoDao
2026-12-01T23:24:11.3752919Z 	java:module/HistoricoSituacaoDao
2026-12-01T23:24:11.3753103Z 
2026-12-01T23:24:11.3753530Z [0m[0m20:23:25,326 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'HistoricoCorrentistaDao' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:
2026-12-01T23:24:11.3753718Z 
2026-12-01T23:24:11.3753996Z 	java:global/sitch-jsf-backend/HistoricoCorrentistaDao!br.gov.caixa.sitch.dao.HistoricoCorrentistaDao
2026-12-01T23:24:11.3754348Z 	java:app/sitch-jsf-backend/HistoricoCorrentistaDao!br.gov.caixa.sitch.dao.HistoricoCorrentistaDao
2026-12-01T23:24:11.3754601Z 	java:module/HistoricoCorrentistaDao!br.gov.caixa.sitch.dao.HistoricoCorrentistaDao
2026-12-01T23:24:11.3754865Z 	java:global/sitch-jsf-backend/HistoricoCorrentistaDao
2026-12-01T23:24:11.3755227Z 	java:app/sitch-jsf-backend/HistoricoCorrentistaDao
2026-12-01T23:24:11.3755396Z 	java:module/HistoricoCorrentistaDao
2026-12-01T23:24:11.3755482Z 
2026-12-01T23:24:11.3755909Z [0m[0m20:23:25,326 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'UnidadesSrDao' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:
2026-12-01T23:24:11.3756077Z 
2026-12-01T23:24:11.3756308Z 	java:global/sitch-jsf-backend/UnidadesSrDao!br.gov.caixa.siico.dao.UnidadesSrDao
2026-12-01T23:24:11.3756596Z 	java:app/sitch-jsf-backend/UnidadesSrDao!br.gov.caixa.siico.dao.UnidadesSrDao
2026-12-01T23:24:11.3756797Z 	java:module/UnidadesSrDao!br.gov.caixa.siico.dao.UnidadesSrDao
2026-12-01T23:24:11.3757046Z 	java:global/sitch-jsf-backend/UnidadesSrDao
2026-12-01T23:24:11.3757267Z 	java:app/sitch-jsf-backend/UnidadesSrDao
2026-12-01T23:24:11.3757426Z 	java:module/UnidadesSrDao
2026-12-01T23:24:11.3757485Z 
2026-12-01T23:24:11.3757897Z [0m[0m20:23:25,326 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'UnidadesSiicoDao' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:
2026-12-01T23:24:11.3758114Z 
2026-12-01T23:24:11.3758430Z 	java:global/sitch-jsf-backend/UnidadesSiicoDao!br.gov.caixa.siico.dao.UnidadesSiicoDao
2026-12-01T23:24:11.3758822Z 	java:app/sitch-jsf-backend/UnidadesSiicoDao!br.gov.caixa.siico.dao.UnidadesSiicoDao
2026-12-01T23:24:11.3759110Z 	java:module/UnidadesSiicoDao!br.gov.caixa.siico.dao.UnidadesSiicoDao
2026-12-01T23:24:11.3759416Z 	java:global/sitch-jsf-backend/UnidadesSiicoDao
2026-12-01T23:24:11.3759700Z 	java:app/sitch-jsf-backend/UnidadesSiicoDao
2026-12-01T23:24:11.3759894Z 	java:module/UnidadesSiicoDao
2026-12-01T23:24:11.3760119Z 
2026-12-01T23:24:11.3760588Z [0m[0m20:23:25,326 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'LancamentoContabilDao' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:
2026-12-01T23:24:11.3760838Z 
2026-12-01T23:24:11.3761174Z 	java:global/sitch-jsf-backend/LancamentoContabilDao!br.gov.caixa.sitch.dao.LancamentoContabilDao
2026-12-01T23:24:11.3761556Z 	java:app/sitch-jsf-backend/LancamentoContabilDao!br.gov.caixa.sitch.dao.LancamentoContabilDao
2026-12-01T23:24:11.3761858Z 	java:module/LancamentoContabilDao!br.gov.caixa.sitch.dao.LancamentoContabilDao
2026-12-01T23:24:11.3762189Z 	java:global/sitch-jsf-backend/LancamentoContabilDao
2026-12-01T23:24:11.3762499Z 	java:app/sitch-jsf-backend/LancamentoContabilDao
2026-12-01T23:24:11.3762728Z 	java:module/LancamentoContabilDao
2026-12-01T23:24:11.3762816Z 
2026-12-01T23:24:11.3763316Z [0m[0m20:23:25,326 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'ProtocoloDao' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:
2026-12-01T23:24:11.3763553Z 
2026-12-01T23:24:11.3763867Z 	java:global/sitch-jsf-backend/ProtocoloDao!br.gov.caixa.sitch.dao.ProtocoloDao
2026-12-01T23:24:11.3764236Z 	java:app/sitch-jsf-backend/ProtocoloDao!br.gov.caixa.sitch.dao.ProtocoloDao
2026-12-01T23:24:11.3764482Z 	java:module/ProtocoloDao!br.gov.caixa.sitch.dao.ProtocoloDao
2026-12-01T23:24:11.3764877Z 	java:global/sitch-jsf-backend/ProtocoloDao
2026-12-01T23:24:11.3765288Z 	java:app/sitch-jsf-backend/ProtocoloDao
2026-12-01T23:24:11.3765518Z 	java:module/ProtocoloDao
2026-12-01T23:24:11.3765611Z 
2026-12-01T23:24:11.3766110Z [0m[0m20:23:25,326 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'CargaChequeRotina' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:
2026-12-01T23:24:11.3766356Z 
2026-12-01T23:24:11.3766698Z 	java:global/sitch-jsf-backend/CargaChequeRotina!br.gov.caixa.sitch.rotina.CargaChequeRotina
2026-12-01T23:24:11.3767092Z 	java:app/sitch-jsf-backend/CargaChequeRotina!br.gov.caixa.sitch.rotina.CargaChequeRotina
2026-12-01T23:24:11.3767405Z 	java:module/CargaChequeRotina!br.gov.caixa.sitch.rotina.CargaChequeRotina
2026-12-01T23:24:11.3767742Z 	java:global/sitch-jsf-backend/CargaChequeRotina
2026-12-01T23:24:11.3768028Z 	java:app/sitch-jsf-backend/CargaChequeRotina
2026-12-01T23:24:11.3768229Z 	java:module/CargaChequeRotina
2026-12-01T23:24:11.3768296Z 
2026-12-01T23:24:11.3768703Z [0m[0m20:23:25,327 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'ChequeDao' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:
2026-12-01T23:24:11.3768877Z 
2026-12-01T23:24:11.3769137Z 	java:global/sitch-jsf-backend/ChequeDao!br.gov.caixa.sitch.dao.ChequeDao
2026-12-01T23:24:11.3769457Z 	java:app/sitch-jsf-backend/ChequeDao!br.gov.caixa.sitch.dao.ChequeDao
2026-12-01T23:24:11.3769698Z 	java:module/ChequeDao!br.gov.caixa.sitch.dao.ChequeDao
2026-12-01T23:24:11.3769929Z 	java:global/sitch-jsf-backend/ChequeDao
2026-12-01T23:24:11.3770100Z 	java:app/sitch-jsf-backend/ChequeDao
2026-12-01T23:24:11.3770219Z 	java:module/ChequeDao
2026-12-01T23:24:11.3770265Z 
2026-12-01T23:24:11.3770646Z [0m[0m20:23:25,327 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'ChequeBean' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:
2026-12-01T23:24:11.3770788Z 
2026-12-01T23:24:11.3770976Z 	java:global/sitch-jsf-backend/ChequeBean!br.gov.caixa.sitch.bean.ChequeBean
2026-12-01T23:24:11.3771200Z 	java:app/sitch-jsf-backend/ChequeBean!br.gov.caixa.sitch.bean.ChequeBean
2026-12-01T23:24:11.3771355Z 	java:module/ChequeBean!br.gov.caixa.sitch.bean.ChequeBean
2026-12-01T23:24:11.3771537Z 	java:global/sitch-jsf-backend/ChequeBean
2026-12-01T23:24:11.3771813Z 	java:app/sitch-jsf-backend/ChequeBean
2026-12-01T23:24:11.3771923Z 	java:module/ChequeBean
2026-12-01T23:24:11.3771980Z 
2026-12-01T23:24:11.3772298Z [0m[0m20:23:25,327 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'LogImportacaoDao' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:
2026-12-01T23:24:11.3772424Z 
2026-12-01T23:24:11.3772620Z 	java:global/sitch-jsf-backend/LogImportacaoDao!br.gov.caixa.sitch.dao.LogImportacaoDao
2026-12-01T23:24:11.3772857Z 	java:app/sitch-jsf-backend/LogImportacaoDao!br.gov.caixa.sitch.dao.LogImportacaoDao
2026-12-01T23:24:11.3773009Z 	java:module/LogImportacaoDao!br.gov.caixa.sitch.dao.LogImportacaoDao
2026-12-01T23:24:11.3773195Z 	java:global/sitch-jsf-backend/LogImportacaoDao
2026-12-01T23:24:11.3773369Z 	java:app/sitch-jsf-backend/LogImportacaoDao
2026-12-01T23:24:11.3773495Z 	java:module/LogImportacaoDao
2026-12-01T23:24:11.3773542Z 
2026-12-01T23:24:11.3773863Z [0m[0m20:23:25,327 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'UnidadesVinculadasBean' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:
2026-12-01T23:24:11.3774003Z 
2026-12-01T23:24:11.3774209Z 	java:global/sitch-jsf-backend/UnidadesVinculadasBean!br.gov.caixa.siico.bean.UnidadesVinculadasBean
2026-12-01T23:24:11.3774467Z 	java:app/sitch-jsf-backend/UnidadesVinculadasBean!br.gov.caixa.siico.bean.UnidadesVinculadasBean
2026-12-01T23:24:11.3774697Z 	java:module/UnidadesVinculadasBean!br.gov.caixa.siico.bean.UnidadesVinculadasBean
2026-12-01T23:24:11.3774898Z 	java:global/sitch-jsf-backend/UnidadesVinculadasBean
2026-12-01T23:24:11.3775177Z 	java:app/sitch-jsf-backend/UnidadesVinculadasBean
2026-12-01T23:24:11.3775302Z 	java:module/UnidadesVinculadasBean
2026-12-01T23:24:11.3775363Z 
2026-12-01T23:24:11.3775676Z [0m[0m20:23:25,327 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'MensagemGestorBean' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:
2026-12-01T23:24:11.3775820Z 
2026-12-01T23:24:11.3776021Z 	java:global/sitch-jsf-backend/MensagemGestorBean!br.gov.caixa.sitch.bean.MensagemGestorBean
2026-12-01T23:24:11.3776268Z 	java:app/sitch-jsf-backend/MensagemGestorBean!br.gov.caixa.sitch.bean.MensagemGestorBean
2026-12-01T23:24:11.3776428Z 	java:module/MensagemGestorBean!br.gov.caixa.sitch.bean.MensagemGestorBean
2026-12-01T23:24:11.3776622Z 	java:global/sitch-jsf-backend/MensagemGestorBean
2026-12-01T23:24:11.3776799Z 	java:app/sitch-jsf-backend/MensagemGestorBean
2026-12-01T23:24:11.3776921Z 	java:module/MensagemGestorBean
2026-12-01T23:24:11.3776969Z 
2026-12-01T23:24:11.3777296Z [0m[0m20:23:25,327 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'EnviarLancamentoContabilSinafBean' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:
2026-12-01T23:24:11.3777434Z 
2026-12-01T23:24:11.3777668Z 	java:global/sitch-jsf-backend/EnviarLancamentoContabilSinafBean!br.gov.caixa.sitch.bean.EnviarLancamentoContabilSinafBean
2026-12-01T23:24:11.3777956Z 	java:app/sitch-jsf-backend/EnviarLancamentoContabilSinafBean!br.gov.caixa.sitch.bean.EnviarLancamentoContabilSinafBean
2026-12-01T23:24:11.3778151Z 	java:module/EnviarLancamentoContabilSinafBean!br.gov.caixa.sitch.bean.EnviarLancamentoContabilSinafBean
2026-12-01T23:24:11.3778373Z 	java:global/sitch-jsf-backend/EnviarLancamentoContabilSinafBean
2026-12-01T23:24:11.3778573Z 	java:app/sitch-jsf-backend/EnviarLancamentoContabilSinafBean
2026-12-01T23:24:11.3778705Z 	java:module/EnviarLancamentoContabilSinafBean
2026-12-01T23:24:11.3778770Z 
2026-12-01T23:24:11.3779096Z [0m[0m20:23:25,327 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'ContabilizacaoAutomaticaBean' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:
2026-12-01T23:24:11.3779240Z 
2026-12-01T23:24:11.3779526Z 	java:global/sitch-jsf-backend/ContabilizacaoAutomaticaBean!br.gov.caixa.sitch.bean.ContabilizacaoAutomaticaBean
2026-12-01T23:24:11.3779799Z 	java:app/sitch-jsf-backend/ContabilizacaoAutomaticaBean!br.gov.caixa.sitch.bean.ContabilizacaoAutomaticaBean
2026-12-01T23:24:11.3779975Z 	java:module/ContabilizacaoAutomaticaBean!br.gov.caixa.sitch.bean.ContabilizacaoAutomaticaBean
2026-12-01T23:24:11.3780186Z 	java:global/sitch-jsf-backend/ContabilizacaoAutomaticaBean
2026-12-01T23:24:11.3780378Z 	java:app/sitch-jsf-backend/ContabilizacaoAutomaticaBean
2026-12-01T23:24:11.3780513Z 	java:module/ContabilizacaoAutomaticaBean
2026-12-01T23:24:11.3780566Z 
2026-12-01T23:24:11.3780887Z [0m[0m20:23:25,327 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'RotinaLimpezaCheques' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:
2026-12-01T23:24:11.3781015Z 
2026-12-01T23:24:11.3781218Z 	java:global/sitch-jsf-backend/RotinaLimpezaCheques!br.gov.caixa.sitch.rotina.RotinaLimpezaCheques
2026-12-01T23:24:11.3781466Z 	java:app/sitch-jsf-backend/RotinaLimpezaCheques!br.gov.caixa.sitch.rotina.RotinaLimpezaCheques
2026-12-01T23:24:11.3781632Z 	java:module/RotinaLimpezaCheques!br.gov.caixa.sitch.rotina.RotinaLimpezaCheques
2026-12-01T23:24:11.3781827Z 	java:global/sitch-jsf-backend/RotinaLimpezaCheques
2026-12-01T23:24:11.3782004Z 	java:app/sitch-jsf-backend/RotinaLimpezaCheques
2026-12-01T23:24:11.3782173Z 	java:module/RotinaLimpezaCheques
2026-12-01T23:24:11.3782231Z 
2026-12-01T23:24:11.3782549Z [0m[0m20:23:25,327 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'CargaChequeFTPRotina' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:
2026-12-01T23:24:11.3782686Z 
2026-12-01T23:24:11.3782893Z 	java:global/sitch-jsf-backend/CargaChequeFTPRotina!br.gov.caixa.sitch.rotina.CargaChequeFTPRotina
2026-12-01T23:24:11.3783142Z 	java:app/sitch-jsf-backend/CargaChequeFTPRotina!br.gov.caixa.sitch.rotina.CargaChequeFTPRotina
2026-12-01T23:24:11.3783311Z 	java:module/CargaChequeFTPRotina!br.gov.caixa.sitch.rotina.CargaChequeFTPRotina
2026-12-01T23:24:11.3783506Z 	java:global/sitch-jsf-backend/CargaChequeFTPRotina
2026-12-01T23:24:11.3783685Z 	java:app/sitch-jsf-backend/CargaChequeFTPRotina
2026-12-01T23:24:11.3783808Z 	java:module/CargaChequeFTPRotina
2026-12-01T23:24:11.3783857Z 
2026-12-01T23:24:11.3784180Z [0m[0m20:23:25,327 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'SaldoVisaoContabilDAO' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:
2026-12-01T23:24:11.3784310Z 
2026-12-01T23:24:11.3784511Z 	java:global/sitch-jsf-backend/SaldoVisaoContabilDAO!br.gov.caixa.sitch.dao.SaldoVisaoContabilDAO
2026-12-01T23:24:11.3784757Z 	java:app/sitch-jsf-backend/SaldoVisaoContabilDAO!br.gov.caixa.sitch.dao.SaldoVisaoContabilDAO
2026-12-01T23:24:11.3784925Z 	java:module/SaldoVisaoContabilDAO!br.gov.caixa.sitch.dao.SaldoVisaoContabilDAO
2026-12-01T23:24:11.3785196Z 	java:global/sitch-jsf-backend/SaldoVisaoContabilDAO
2026-12-01T23:24:11.3785382Z 	java:app/sitch-jsf-backend/SaldoVisaoContabilDAO
2026-12-01T23:24:11.3785502Z 	java:module/SaldoVisaoContabilDAO
2026-12-01T23:24:11.3785561Z 
2026-12-01T23:24:11.3785867Z [0m[0m20:23:25,327 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'ContaClienteDAO' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:
2026-12-01T23:24:11.3786005Z 
2026-12-01T23:24:11.3786194Z 	java:global/sitch-jsf-backend/ContaClienteDAO!br.gov.caixa.sitch.dao.ContaClienteDAO
2026-12-01T23:24:11.3786424Z 	java:app/sitch-jsf-backend/ContaClienteDAO!br.gov.caixa.sitch.dao.ContaClienteDAO
2026-12-01T23:24:11.3786575Z 	java:module/ContaClienteDAO!br.gov.caixa.sitch.dao.ContaClienteDAO
2026-12-01T23:24:11.3786758Z 	java:global/sitch-jsf-backend/ContaClienteDAO
2026-12-01T23:24:11.3786929Z 	java:app/sitch-jsf-backend/ContaClienteDAO
2026-12-01T23:24:11.3787108Z 	java:module/ContaClienteDAO
2026-12-01T23:24:11.3787155Z 
2026-12-01T23:24:11.3787461Z [0m[0m20:23:25,327 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'DetalheDleDao' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:
2026-12-01T23:24:11.3787581Z 
2026-12-01T23:24:11.3787768Z 	java:global/sitch-jsf-backend/DetalheDleDao!br.gov.caixa.sitch.dao.DetalheDleDao
2026-12-01T23:24:11.3787993Z 	java:app/sitch-jsf-backend/DetalheDleDao!br.gov.caixa.sitch.dao.DetalheDleDao
2026-12-01T23:24:11.3788146Z 	java:module/DetalheDleDao!br.gov.caixa.sitch.dao.DetalheDleDao
2026-12-01T23:24:11.3788325Z 	java:global/sitch-jsf-backend/DetalheDleDao
2026-12-01T23:24:11.3788484Z 	java:app/sitch-jsf-backend/DetalheDleDao
2026-12-01T23:24:11.3788607Z 	java:module/DetalheDleDao
2026-12-01T23:24:11.3788662Z 
2026-12-01T23:24:11.3788955Z [0m[0m20:23:25,327 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'UnidadesDao' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:
2026-12-01T23:24:11.3789089Z 
2026-12-01T23:24:11.3789270Z 	java:global/sitch-jsf-backend/UnidadesDao!br.gov.caixa.sitch.dao.UnidadesDao
2026-12-01T23:24:11.3789473Z 	java:app/sitch-jsf-backend/UnidadesDao!br.gov.caixa.sitch.dao.UnidadesDao
2026-12-01T23:24:11.3789624Z 	java:module/UnidadesDao!br.gov.caixa.sitch.dao.UnidadesDao
2026-12-01T23:24:11.3789877Z 	java:global/sitch-jsf-backend/UnidadesDao
2026-12-01T23:24:11.3790044Z 	java:app/sitch-jsf-backend/UnidadesDao
2026-12-01T23:24:11.3790158Z 	java:module/UnidadesDao
2026-12-01T23:24:11.3790205Z 
2026-12-01T23:24:11.3790529Z [0m[0m20:23:25,327 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'SituacaoChequeDao' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:
2026-12-01T23:24:11.3790654Z 
2026-12-01T23:24:11.3790854Z 	java:global/sitch-jsf-backend/SituacaoChequeDao!br.gov.caixa.sitch.dao.SituacaoChequeDao
2026-12-01T23:24:11.3791093Z 	java:app/sitch-jsf-backend/SituacaoChequeDao!br.gov.caixa.sitch.dao.SituacaoChequeDao
2026-12-01T23:24:11.3791256Z 	java:module/SituacaoChequeDao!br.gov.caixa.sitch.dao.SituacaoChequeDao
2026-12-01T23:24:11.3791437Z 	java:global/sitch-jsf-backend/SituacaoChequeDao
2026-12-01T23:24:11.3791611Z 	java:app/sitch-jsf-backend/SituacaoChequeDao
2026-12-01T23:24:11.3791736Z 	java:module/SituacaoChequeDao
2026-12-01T23:24:11.3791783Z 
2026-12-01T23:24:11.3792098Z [0m[0m20:23:25,327 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'RotinaGeracaoArquivo' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:
2026-12-01T23:24:11.3792235Z 
2026-12-01T23:24:11.3792428Z 	java:global/sitch-jsf-backend/RotinaGeracaoArquivo!br.gov.caixa.sitch.rotina.RotinaGeracaoArquivo
2026-12-01T23:24:11.3792675Z 	java:app/sitch-jsf-backend/RotinaGeracaoArquivo!br.gov.caixa.sitch.rotina.RotinaGeracaoArquivo
2026-12-01T23:24:11.3792847Z 	java:module/RotinaGeracaoArquivo!br.gov.caixa.sitch.rotina.RotinaGeracaoArquivo
2026-12-01T23:24:11.3793041Z 	java:global/sitch-jsf-backend/RotinaGeracaoArquivo
2026-12-01T23:24:11.3793215Z 	java:app/sitch-jsf-backend/RotinaGeracaoArquivo
2026-12-01T23:24:11.3793340Z 	java:module/RotinaGeracaoArquivo
2026-12-01T23:24:11.3793389Z 
2026-12-01T23:24:11.3793894Z [0m[0m20:23:25,327 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'ContaMaloteDao' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:
2026-12-01T23:24:11.3794019Z 
2026-12-01T23:24:11.3794208Z 	java:global/sitch-jsf-backend/ContaMaloteDao!br.gov.caixa.sitch.dao.ContaMaloteDao
2026-12-01T23:24:11.3794434Z 	java:app/sitch-jsf-backend/ContaMaloteDao!br.gov.caixa.sitch.dao.ContaMaloteDao
2026-12-01T23:24:11.3794593Z 	java:module/ContaMaloteDao!br.gov.caixa.sitch.dao.ContaMaloteDao
2026-12-01T23:24:11.3794815Z 	java:global/sitch-jsf-backend/ContaMaloteDao
2026-12-01T23:24:11.3794982Z 	java:app/sitch-jsf-backend/ContaMaloteDao
2026-12-01T23:24:11.3795167Z 	java:module/ContaMaloteDao
2026-12-01T23:24:11.3795214Z 
2026-12-01T23:24:11.3795540Z [0m[0m20:23:25,327 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'CustodiaOutrosItensBean' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:
2026-12-01T23:24:11.3795683Z 
2026-12-01T23:24:11.3795885Z 	java:global/sitch-jsf-backend/CustodiaOutrosItensBean!br.gov.caixa.sitch.bean.CustodiaOutrosItensBean
2026-12-01T23:24:11.3796144Z 	java:app/sitch-jsf-backend/CustodiaOutrosItensBean!br.gov.caixa.sitch.bean.CustodiaOutrosItensBean
2026-12-01T23:24:11.3796325Z 	java:module/CustodiaOutrosItensBean!br.gov.caixa.sitch.bean.CustodiaOutrosItensBean
2026-12-01T23:24:11.3796527Z 	java:global/sitch-jsf-backend/CustodiaOutrosItensBean
2026-12-01T23:24:11.3796713Z 	java:app/sitch-jsf-backend/CustodiaOutrosItensBean
2026-12-01T23:24:11.3796847Z 	java:module/CustodiaOutrosItensBean
2026-12-01T23:24:11.3796899Z 
2026-12-01T23:24:11.3797210Z [0m[0m20:23:25,327 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'TipoItemCustodiaDAO' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:
2026-12-01T23:24:11.3797337Z 
2026-12-01T23:24:11.3797531Z 	java:global/sitch-jsf-backend/TipoItemCustodiaDAO!br.gov.caixa.sitch.dao.TipoItemCustodiaDAO
2026-12-01T23:24:11.3797817Z 	java:app/sitch-jsf-backend/TipoItemCustodiaDAO!br.gov.caixa.sitch.dao.TipoItemCustodiaDAO
2026-12-01T23:24:11.3797987Z 	java:module/TipoItemCustodiaDAO!br.gov.caixa.sitch.dao.TipoItemCustodiaDAO
2026-12-01T23:24:11.3798178Z 	java:global/sitch-jsf-backend/TipoItemCustodiaDAO
2026-12-01T23:24:11.3798431Z 	java:app/sitch-jsf-backend/TipoItemCustodiaDAO
2026-12-01T23:24:11.3798611Z 	java:module/TipoItemCustodiaDAO
2026-12-01T23:24:11.3798682Z 
2026-12-01T23:24:11.3799139Z [0m[0m20:23:25,327 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'MaloteEmpresaBean' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:
2026-12-01T23:24:11.3799353Z 
2026-12-01T23:24:11.3799654Z 	java:global/sitch-jsf-backend/MaloteEmpresaBean!br.gov.caixa.sitch.bean.MaloteEmpresaBean
2026-12-01T23:24:11.3800055Z 	java:app/sitch-jsf-backend/MaloteEmpresaBean!br.gov.caixa.sitch.bean.MaloteEmpresaBean
2026-12-01T23:24:11.3800340Z 	java:module/MaloteEmpresaBean!br.gov.caixa.sitch.bean.MaloteEmpresaBean
2026-12-01T23:24:11.3800741Z 	java:global/sitch-jsf-backend/MaloteEmpresaBean
2026-12-01T23:24:11.3801052Z 	java:app/sitch-jsf-backend/MaloteEmpresaBean
2026-12-01T23:24:11.3801256Z 	java:module/MaloteEmpresaBean
2026-12-01T23:24:11.3801351Z 
2026-12-01T23:24:11.3801859Z [0m[0m20:23:25,327 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'LogCapturaSICTBDao' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:
2026-12-01T23:24:11.3802105Z 
2026-12-01T23:24:11.3802437Z 	java:global/sitch-jsf-backend/LogCapturaSICTBDao!br.gov.caixa.sitch.dao.LogCapturaSICTBDao
2026-12-01T23:24:11.3802849Z 	java:app/sitch-jsf-backend/LogCapturaSICTBDao!br.gov.caixa.sitch.dao.LogCapturaSICTBDao
2026-12-01T23:24:11.3803148Z 	java:module/LogCapturaSICTBDao!br.gov.caixa.sitch.dao.LogCapturaSICTBDao
2026-12-01T23:24:11.3803477Z 	java:global/sitch-jsf-backend/LogCapturaSICTBDao
2026-12-01T23:24:11.3803774Z 	java:app/sitch-jsf-backend/LogCapturaSICTBDao
2026-12-01T23:24:11.3803997Z 	java:module/LogCapturaSICTBDao
2026-12-01T23:24:11.3804082Z 
2026-12-01T23:24:11.3804576Z [0m[0m20:23:25,327 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'MensagemGestorDao' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:
2026-12-01T23:24:11.3804809Z 
2026-12-01T23:24:11.3805414Z 	java:global/sitch-jsf-backend/MensagemGestorDao!br.gov.caixa.sitch.dao.MensagemGestorDao
2026-12-01T23:24:11.3805811Z 	java:app/sitch-jsf-backend/MensagemGestorDao!br.gov.caixa.sitch.dao.MensagemGestorDao
2026-12-01T23:24:11.3806110Z 	java:module/MensagemGestorDao!br.gov.caixa.sitch.dao.MensagemGestorDao
2026-12-01T23:24:11.3806438Z 	java:global/sitch-jsf-backend/MensagemGestorDao
2026-12-01T23:24:11.3806739Z 	java:app/sitch-jsf-backend/MensagemGestorDao
2026-12-01T23:24:11.3806952Z 	java:module/MensagemGestorDao
2026-12-01T23:24:11.3807051Z 
2026-12-01T23:24:11.3807563Z [0m[0m20:23:25,327 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'CorrelacaoContasDao' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:
2026-12-01T23:24:11.3807819Z 
2026-12-01T23:24:11.3808155Z 	java:global/sitch-jsf-backend/CorrelacaoContasDao!br.gov.caixa.sitch.dao.CorrelacaoContasDao
2026-12-01T23:24:11.3808575Z 	java:app/sitch-jsf-backend/CorrelacaoContasDao!br.gov.caixa.sitch.dao.CorrelacaoContasDao
2026-12-01T23:24:11.3808874Z 	java:module/CorrelacaoContasDao!br.gov.caixa.sitch.dao.CorrelacaoContasDao
2026-12-01T23:24:11.3809205Z 	java:global/sitch-jsf-backend/CorrelacaoContasDao
2026-12-01T23:24:11.3809512Z 	java:app/sitch-jsf-backend/CorrelacaoContasDao
2026-12-01T23:24:11.3809733Z 	java:module/CorrelacaoContasDao
2026-12-01T23:24:11.3809823Z 
2026-12-01T23:24:11.3810347Z [0m[0m20:23:25,328 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'EnviarLancamentoBean' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:
2026-12-01T23:24:11.3810652Z 
2026-12-01T23:24:11.3810979Z 	java:global/sitch-jsf-backend/EnviarLancamentoBean!br.gov.caixa.sitch.bean.EnviarLancamentoBean
2026-12-01T23:24:11.3811383Z 	java:app/sitch-jsf-backend/EnviarLancamentoBean!br.gov.caixa.sitch.bean.EnviarLancamentoBean
2026-12-01T23:24:11.3811691Z 	java:module/EnviarLancamentoBean!br.gov.caixa.sitch.bean.EnviarLancamentoBean
2026-12-01T23:24:11.3812026Z 	java:global/sitch-jsf-backend/EnviarLancamentoBean
2026-12-01T23:24:11.3812311Z 	java:app/sitch-jsf-backend/EnviarLancamentoBean
2026-12-01T23:24:11.3812531Z 	java:module/EnviarLancamentoBean
2026-12-01T23:24:11.3812630Z 
2026-12-01T23:24:11.3813137Z [0m[0m20:23:25,328 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'UnidadesVinculadasDao' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:
2026-12-01T23:24:11.3813378Z 
2026-12-01T23:24:11.3813694Z 	java:global/sitch-jsf-backend/UnidadesVinculadasDao!br.gov.caixa.siico.dao.UnidadesVinculadasDao
2026-12-01T23:24:11.3814094Z 	java:app/sitch-jsf-backend/UnidadesVinculadasDao!br.gov.caixa.siico.dao.UnidadesVinculadasDao
2026-12-01T23:24:11.3814378Z 	java:module/UnidadesVinculadasDao!br.gov.caixa.siico.dao.UnidadesVinculadasDao
2026-12-01T23:24:11.3814708Z 	java:global/sitch-jsf-backend/UnidadesVinculadasDao
2026-12-01T23:24:11.3815084Z 	java:app/sitch-jsf-backend/UnidadesVinculadasDao
2026-12-01T23:24:11.3815317Z 	java:module/UnidadesVinculadasDao
2026-12-01T23:24:11.3815406Z 
2026-12-01T23:24:11.3815914Z [0m[0m20:23:25,328 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'ArquivoRelatorioDEGBean' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:
2026-12-01T23:24:11.3816136Z 
2026-12-01T23:24:11.3816480Z 	java:global/sitch-jsf-backend/ArquivoRelatorioDEGBean!br.gov.caixa.sitch.bean.ArquivoRelatorioDEGBean
2026-12-01T23:24:11.3816909Z 	java:app/sitch-jsf-backend/ArquivoRelatorioDEGBean!br.gov.caixa.sitch.bean.ArquivoRelatorioDEGBean
2026-12-01T23:24:11.3817217Z 	java:module/ArquivoRelatorioDEGBean!br.gov.caixa.sitch.bean.ArquivoRelatorioDEGBean
2026-12-01T23:24:11.3817560Z 	java:global/sitch-jsf-backend/ArquivoRelatorioDEGBean
2026-12-01T23:24:11.3817863Z 	java:app/sitch-jsf-backend/ArquivoRelatorioDEGBean
2026-12-01T23:24:11.3818180Z 	java:module/ArquivoRelatorioDEGBean
2026-12-01T23:24:11.3818283Z 
2026-12-01T23:24:11.3818809Z [0m[0m20:23:25,328 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'TipoItemCustodiaTipoDleDAO' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:
2026-12-01T23:24:11.3819060Z 
2026-12-01T23:24:11.3819418Z 	java:global/sitch-jsf-backend/TipoItemCustodiaTipoDleDAO!br.gov.caixa.sitch.dao.TipoItemCustodiaTipoDleDAO
2026-12-01T23:24:11.3819867Z 	java:app/sitch-jsf-backend/TipoItemCustodiaTipoDleDAO!br.gov.caixa.sitch.dao.TipoItemCustodiaTipoDleDAO
2026-12-01T23:24:11.3820197Z 	java:module/TipoItemCustodiaTipoDleDAO!br.gov.caixa.sitch.dao.TipoItemCustodiaTipoDleDAO
2026-12-01T23:24:11.3820552Z 	java:global/sitch-jsf-backend/TipoItemCustodiaTipoDleDAO
2026-12-01T23:24:11.3820849Z 	java:app/sitch-jsf-backend/TipoItemCustodiaTipoDleDAO
2026-12-01T23:24:11.3821077Z 	java:module/TipoItemCustodiaTipoDleDAO
2026-12-01T23:24:11.3821175Z 
2026-12-01T23:24:11.3821688Z [0m[0m20:23:25,328 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'SaldoContabilBean' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:
2026-12-01T23:24:11.3821920Z 
2026-12-01T23:24:11.3822254Z 	java:global/sitch-jsf-backend/SaldoContabilBean!br.gov.caixa.sitch.bean.SaldoContabilBean
2026-12-01T23:24:11.3822670Z 	java:app/sitch-jsf-backend/SaldoContabilBean!br.gov.caixa.sitch.bean.SaldoContabilBean
2026-12-01T23:24:11.3823032Z 	java:module/SaldoContabilBean!br.gov.caixa.sitch.bean.SaldoContabilBean
2026-12-01T23:24:11.3823370Z 	java:global/sitch-jsf-backend/SaldoContabilBean
2026-12-01T23:24:11.3823648Z 	java:app/sitch-jsf-backend/SaldoContabilBean
2026-12-01T23:24:11.3823868Z 	java:module/SaldoContabilBean
2026-12-01T23:24:11.3823970Z 
2026-12-01T23:24:11.3824453Z [0m[0m20:23:25,328 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'DleBean' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:
2026-12-01T23:24:11.3824684Z 
2026-12-01T23:24:11.3825089Z 	java:global/sitch-jsf-backend/DleBean!br.gov.caixa.sitch.bean.DleBean
2026-12-01T23:24:11.3825436Z 	java:app/sitch-jsf-backend/DleBean!br.gov.caixa.sitch.bean.DleBean
2026-12-01T23:24:11.3825703Z 	java:module/DleBean!br.gov.caixa.sitch.bean.DleBean
2026-12-01T23:24:11.3826001Z 	java:global/sitch-jsf-backend/DleBean
2026-12-01T23:24:11.3826274Z 	java:app/sitch-jsf-backend/DleBean
2026-12-01T23:24:11.3826473Z 	java:module/DleBean
2026-12-01T23:24:11.3826553Z 
2026-12-01T23:24:11.3827084Z [0m[0m20:23:25,328 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'CapturaRelatorioBean' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:
2026-12-01T23:24:11.3827312Z 
2026-12-01T23:24:11.3827652Z 	java:global/sitch-jsf-backend/CapturaRelatorioBean!br.gov.caixa.sitch.bean.CapturaRelatorioBean
2026-12-01T23:24:11.3828079Z 	java:app/sitch-jsf-backend/CapturaRelatorioBean!br.gov.caixa.sitch.bean.CapturaRelatorioBean
2026-12-01T23:24:11.3828394Z 	java:module/CapturaRelatorioBean!br.gov.caixa.sitch.bean.CapturaRelatorioBean
2026-12-01T23:24:11.3828721Z 	java:global/sitch-jsf-backend/CapturaRelatorioBean
2026-12-01T23:24:11.3829021Z 	java:app/sitch-jsf-backend/CapturaRelatorioBean
2026-12-01T23:24:11.3829250Z 	java:module/CapturaRelatorioBean
2026-12-01T23:24:11.3829345Z 
2026-12-01T23:24:11.3829876Z [0m[0m20:23:25,328 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'HistoricoCorrentistaBean' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:
2026-12-01T23:24:11.3830128Z 
2026-12-01T23:24:11.3830476Z 	java:global/sitch-jsf-backend/HistoricoCorrentistaBean!br.gov.caixa.sitch.bean.HistoricoCorrentistaBean
2026-12-01T23:24:11.3831009Z 	java:app/sitch-jsf-backend/HistoricoCorrentistaBean!br.gov.caixa.sitch.bean.HistoricoCorrentistaBean
2026-12-01T23:24:11.3831425Z 	java:module/HistoricoCorrentistaBean!br.gov.caixa.sitch.bean.HistoricoCorrentistaBean
2026-12-01T23:24:11.3831787Z 	java:global/sitch-jsf-backend/HistoricoCorrentistaBean
2026-12-01T23:24:11.3832101Z 	java:app/sitch-jsf-backend/HistoricoCorrentistaBean
2026-12-01T23:24:11.3832344Z 	java:module/HistoricoCorrentistaBean
2026-12-01T23:24:11.3832441Z 
2026-12-01T23:24:11.3832958Z [0m[0m20:23:25,328 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'ConsultaSibarBean' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:
2026-12-01T23:24:11.3833184Z 
2026-12-01T23:24:11.3833495Z 	java:global/sitch-jsf-backend/ConsultaSibarBean!br.gov.caixa.sitch.bean.ConsultaSibarBean
2026-12-01T23:24:11.3833893Z 	java:app/sitch-jsf-backend/ConsultaSibarBean!br.gov.caixa.sitch.bean.ConsultaSibarBean
2026-12-01T23:24:11.3834178Z 	java:module/ConsultaSibarBean!br.gov.caixa.sitch.bean.ConsultaSibarBean
2026-12-01T23:24:11.3834494Z 	java:global/sitch-jsf-backend/ConsultaSibarBean
2026-12-01T23:24:11.3834783Z 	java:app/sitch-jsf-backend/ConsultaSibarBean
2026-12-01T23:24:11.3835077Z 	java:module/ConsultaSibarBean
2026-12-01T23:24:11.3835162Z 
2026-12-01T23:24:11.3835686Z [0m[0m20:23:25,328 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'TotalizadorDiaDao' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:
2026-12-01T23:24:11.3835991Z 
2026-12-01T23:24:11.3836306Z 	java:global/sitch-jsf-backend/TotalizadorDiaDao!br.gov.caixa.sitch.dao.TotalizadorDiaDao
2026-12-01T23:24:11.3836705Z 	java:app/sitch-jsf-backend/TotalizadorDiaDao!br.gov.caixa.sitch.dao.TotalizadorDiaDao
2026-12-01T23:24:11.3837015Z 	java:module/TotalizadorDiaDao!br.gov.caixa.sitch.dao.TotalizadorDiaDao
2026-12-01T23:24:11.3837333Z 	java:global/sitch-jsf-backend/TotalizadorDiaDao
2026-12-01T23:24:11.3837637Z 	java:app/sitch-jsf-backend/TotalizadorDiaDao
2026-12-01T23:24:11.3837848Z 	java:module/TotalizadorDiaDao
2026-12-01T23:24:11.3837946Z 
2026-12-01T23:24:11.3838470Z [0m[0m20:23:25,328 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'ImportarChequeBean' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:
2026-12-01T23:24:11.3838706Z 
2026-12-01T23:24:11.3839029Z 	java:global/sitch-jsf-backend/ImportarChequeBean!br.gov.caixa.sitch.bean.ImportarChequeBean
2026-12-01T23:24:11.3839436Z 	java:app/sitch-jsf-backend/ImportarChequeBean!br.gov.caixa.sitch.bean.ImportarChequeBean
2026-12-01T23:24:11.3839727Z 	java:module/ImportarChequeBean!br.gov.caixa.sitch.bean.ImportarChequeBean
2026-12-01T23:24:11.3840051Z 	java:global/sitch-jsf-backend/ImportarChequeBean
2026-12-01T23:24:11.3840366Z 	java:app/sitch-jsf-backend/ImportarChequeBean
2026-12-01T23:24:11.3840593Z 	java:module/ImportarChequeBean
2026-12-01T23:24:11.3840680Z 
2026-12-01T23:24:11.3841192Z [0m[0m20:23:25,328 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'LogImportacaoBean' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:
2026-12-01T23:24:11.3841449Z 
2026-12-01T23:24:11.3841788Z 	java:global/sitch-jsf-backend/LogImportacaoBean!br.gov.caixa.sitch.bean.LogImportacaoBean
2026-12-01T23:24:11.3842205Z 	java:app/sitch-jsf-backend/LogImportacaoBean!br.gov.caixa.sitch.bean.LogImportacaoBean
2026-12-01T23:24:11.3842503Z 	java:module/LogImportacaoBean!br.gov.caixa.sitch.bean.LogImportacaoBean
2026-12-01T23:24:11.3842832Z 	java:global/sitch-jsf-backend/LogImportacaoBean
2026-12-01T23:24:11.3843128Z 	java:app/sitch-jsf-backend/LogImportacaoBean
2026-12-01T23:24:11.3843339Z 	java:module/LogImportacaoBean
2026-12-01T23:24:11.3843432Z 
2026-12-01T23:24:11.3843949Z [0m[0m20:23:25,328 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'SaldoContabilDao' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:
2026-12-01T23:24:11.3844268Z 
2026-12-01T23:24:11.3844589Z 	java:global/sitch-jsf-backend/SaldoContabilDao!br.gov.caixa.sitch.dao.SaldoContabilDao
2026-12-01T23:24:11.3845059Z 	java:app/sitch-jsf-backend/SaldoContabilDao!br.gov.caixa.sitch.dao.SaldoContabilDao
2026-12-01T23:24:11.3845367Z 	java:module/SaldoContabilDao!br.gov.caixa.sitch.dao.SaldoContabilDao
2026-12-01T23:24:11.3845702Z 	java:global/sitch-jsf-backend/SaldoContabilDao
2026-12-01T23:24:11.3846009Z 	java:app/sitch-jsf-backend/SaldoContabilDao
2026-12-01T23:24:11.3846235Z 	java:module/SaldoContabilDao
2026-12-01T23:24:11.3846325Z 
2026-12-01T23:24:11.3846852Z [0m[0m20:23:25,328 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'AgenciaChequeDAO' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:
2026-12-01T23:24:11.3847083Z 
2026-12-01T23:24:11.3847402Z 	java:global/sitch-jsf-backend/AgenciaChequeDAO!br.gov.caixa.sitch.dao.AgenciaChequeDAO
2026-12-01T23:24:11.3847812Z 	java:app/sitch-jsf-backend/AgenciaChequeDAO!br.gov.caixa.sitch.dao.AgenciaChequeDAO
2026-12-01T23:24:11.3848108Z 	java:module/AgenciaChequeDAO!br.gov.caixa.sitch.dao.AgenciaChequeDAO
2026-12-01T23:24:11.3848433Z 	java:global/sitch-jsf-backend/AgenciaChequeDAO
2026-12-01T23:24:11.3848727Z 	java:app/sitch-jsf-backend/AgenciaChequeDAO
2026-12-01T23:24:11.3848944Z 	java:module/AgenciaChequeDAO
2026-12-01T23:24:11.3849041Z 
2026-12-01T23:24:11.3849622Z [0m[0m20:23:25,328 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'TipoDleDAO' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:
2026-12-01T23:24:11.3849862Z 
2026-12-01T23:24:11.3850182Z 	java:global/sitch-jsf-backend/TipoDleDAO!br.gov.caixa.sitch.dao.TipoDleDAO
2026-12-01T23:24:11.3850529Z 	java:app/sitch-jsf-backend/TipoDleDAO!br.gov.caixa.sitch.dao.TipoDleDAO
2026-12-01T23:24:11.3850787Z 	java:module/TipoDleDAO!br.gov.caixa.sitch.dao.TipoDleDAO
2026-12-01T23:24:11.3851095Z 	java:global/sitch-jsf-backend/TipoDleDAO
2026-12-01T23:24:11.3851379Z 	java:app/sitch-jsf-backend/TipoDleDAO
2026-12-01T23:24:11.3851586Z 	java:module/TipoDleDAO
2026-12-01T23:24:11.3851671Z 
2026-12-01T23:24:11.3852205Z [0m[0m20:23:25,328 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'UnidadesSrBean' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:
2026-12-01T23:24:11.3852433Z 
2026-12-01T23:24:11.3852764Z 	java:global/sitch-jsf-backend/UnidadesSrBean!br.gov.caixa.siico.bean.UnidadesSrBean
2026-12-01T23:24:11.3853193Z 	java:app/sitch-jsf-backend/UnidadesSrBean!br.gov.caixa.siico.bean.UnidadesSrBean
2026-12-01T23:24:11.3853484Z 	java:module/UnidadesSrBean!br.gov.caixa.siico.bean.UnidadesSrBean
2026-12-01T23:24:11.3853799Z 	java:global/sitch-jsf-backend/UnidadesSrBean
2026-12-01T23:24:11.3854086Z 	java:app/sitch-jsf-backend/UnidadesSrBean
2026-12-01T23:24:11.3854309Z 	java:module/UnidadesSrBean
2026-12-01T23:24:11.3854388Z 
2026-12-01T23:24:11.3854879Z [0m[0m20:23:25,328 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'DetalheDleBean' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:
2026-12-01T23:24:11.3855204Z 
2026-12-01T23:24:11.3855526Z 	java:global/sitch-jsf-backend/DetalheDleBean!br.gov.caixa.sitch.bean.DetalheDleBean
2026-12-01T23:24:11.3855914Z 	java:app/sitch-jsf-backend/DetalheDleBean!br.gov.caixa.sitch.bean.DetalheDleBean
2026-12-01T23:24:11.3856212Z 	java:module/DetalheDleBean!br.gov.caixa.sitch.bean.DetalheDleBean
2026-12-01T23:24:11.3856521Z 	java:global/sitch-jsf-backend/DetalheDleBean
2026-12-01T23:24:11.3856814Z 	java:app/sitch-jsf-backend/DetalheDleBean
2026-12-01T23:24:11.3857028Z 	java:module/DetalheDleBean
2026-12-01T23:24:11.3857122Z 
2026-12-01T23:24:11.3857636Z [0m[0m20:23:25,328 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'OperacaoEventoDao' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:
2026-12-01T23:24:11.3858038Z 
2026-12-01T23:24:11.3858369Z 	java:global/sitch-jsf-backend/OperacaoEventoDao!br.gov.caixa.sitch.dao.OperacaoEventoDao
2026-12-01T23:24:11.3858769Z 	java:app/sitch-jsf-backend/OperacaoEventoDao!br.gov.caixa.sitch.dao.OperacaoEventoDao
2026-12-01T23:24:11.3859055Z 	java:module/OperacaoEventoDao!br.gov.caixa.sitch.dao.OperacaoEventoDao
2026-12-01T23:24:11.3859378Z 	java:global/sitch-jsf-backend/OperacaoEventoDao
2026-12-01T23:24:11.3859685Z 	java:app/sitch-jsf-backend/OperacaoEventoDao
2026-12-01T23:24:11.3859907Z 	java:module/OperacaoEventoDao
2026-12-01T23:24:11.3859995Z 
2026-12-01T23:24:11.3860532Z [0m[0m20:23:25,328 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'SaldoVisaoOperacionalDAO' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:
2026-12-01T23:24:11.3860851Z 
2026-12-01T23:24:11.3861197Z 	java:global/sitch-jsf-backend/SaldoVisaoOperacionalDAO!br.gov.caixa.sitch.dao.SaldoVisaoOperacionalDAO
2026-12-01T23:24:11.3861623Z 	java:app/sitch-jsf-backend/SaldoVisaoOperacionalDAO!br.gov.caixa.sitch.dao.SaldoVisaoOperacionalDAO
2026-12-01T23:24:11.3861961Z 	java:module/SaldoVisaoOperacionalDAO!br.gov.caixa.sitch.dao.SaldoVisaoOperacionalDAO
2026-12-01T23:24:11.3862292Z 	java:global/sitch-jsf-backend/SaldoVisaoOperacionalDAO
2026-12-01T23:24:11.3862693Z 	java:app/sitch-jsf-backend/SaldoVisaoOperacionalDAO
2026-12-01T23:24:11.3862918Z 	java:module/SaldoVisaoOperacionalDAO
2026-12-01T23:24:11.3863022Z 
2026-12-01T23:24:11.3863537Z [0m[0m20:23:25,328 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'MotivoBaixaDao' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:
2026-12-01T23:24:11.3863765Z 
2026-12-01T23:24:11.3864089Z 	java:global/sitch-jsf-backend/MotivoBaixaDao!br.gov.caixa.sitch.dao.MotivoBaixaDao
2026-12-01T23:24:11.3864473Z 	java:app/sitch-jsf-backend/MotivoBaixaDao!br.gov.caixa.sitch.dao.MotivoBaixaDao
2026-12-01T23:24:11.3864748Z 	java:module/MotivoBaixaDao!br.gov.caixa.sitch.dao.MotivoBaixaDao
2026-12-01T23:24:11.3865150Z 	java:global/sitch-jsf-backend/MotivoBaixaDao
2026-12-01T23:24:11.3865472Z 	java:app/sitch-jsf-backend/MotivoBaixaDao
2026-12-01T23:24:11.3865691Z 	java:module/MotivoBaixaDao
2026-12-01T23:24:11.3865767Z 
2026-12-01T23:24:11.3866290Z [0m[0m20:23:25,328 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'CategoriaItemDAO' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:
2026-12-01T23:24:11.3866527Z 
2026-12-01T23:24:11.3866829Z 	java:global/sitch-jsf-backend/CategoriaItemDAO!br.gov.caixa.sitch.dao.CategoriaItemDAO
2026-12-01T23:24:11.3867225Z 	java:app/sitch-jsf-backend/CategoriaItemDAO!br.gov.caixa.sitch.dao.CategoriaItemDAO
2026-12-01T23:24:11.3867518Z 	java:module/CategoriaItemDAO!br.gov.caixa.sitch.dao.CategoriaItemDAO
2026-12-01T23:24:11.3867839Z 	java:global/sitch-jsf-backend/CategoriaItemDAO
2026-12-01T23:24:11.3868137Z 	java:app/sitch-jsf-backend/CategoriaItemDAO
2026-12-01T23:24:11.3868339Z 	java:module/CategoriaItemDAO
2026-12-01T23:24:11.3868438Z 
2026-12-01T23:24:11.3868946Z [0m[0m20:23:25,328 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'TotalizadorDiaBean' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:
2026-12-01T23:24:11.3869202Z 
2026-12-01T23:24:11.3869524Z 	java:global/sitch-jsf-backend/TotalizadorDiaBean!br.gov.caixa.sitch.bean.TotalizadorDiaBean
2026-12-01T23:24:11.3869915Z 	java:app/sitch-jsf-backend/TotalizadorDiaBean!br.gov.caixa.sitch.bean.TotalizadorDiaBean
2026-12-01T23:24:11.3870212Z 	java:module/TotalizadorDiaBean!br.gov.caixa.sitch.bean.TotalizadorDiaBean
2026-12-01T23:24:11.3870531Z 	java:global/sitch-jsf-backend/TotalizadorDiaBean
2026-12-01T23:24:11.3870838Z 	java:app/sitch-jsf-backend/TotalizadorDiaBean
2026-12-01T23:24:11.3871150Z 	java:module/TotalizadorDiaBean
2026-12-01T23:24:11.3871234Z 
2026-12-01T23:24:11.3871768Z [0m[0m20:23:25,328 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'ProcessamentoImportacaoCCDBean' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:
2026-12-01T23:24:11.3872009Z 
2026-12-01T23:24:11.3872380Z 	java:global/sitch-jsf-backend/ProcessamentoImportacaoCCDBean!br.gov.caixa.sitch.bean.ProcessamentoImportacaoCCDBean
2026-12-01T23:24:11.3872855Z 	java:app/sitch-jsf-backend/ProcessamentoImportacaoCCDBean!br.gov.caixa.sitch.bean.ProcessamentoImportacaoCCDBean
2026-12-01T23:24:11.3873196Z 	java:module/ProcessamentoImportacaoCCDBean!br.gov.caixa.sitch.bean.ProcessamentoImportacaoCCDBean
2026-12-01T23:24:11.3873566Z 	java:global/sitch-jsf-backend/ProcessamentoImportacaoCCDBean
2026-12-01T23:24:11.3873890Z 	java:app/sitch-jsf-backend/ProcessamentoImportacaoCCDBean
2026-12-01T23:24:11.3874143Z 	java:module/ProcessamentoImportacaoCCDBean
2026-12-01T23:24:11.3874252Z 
2026-12-01T23:24:11.3874738Z [0m[0m20:23:25,328 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'ProtocoloBean' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:
2026-12-01T23:24:11.3874979Z 
2026-12-01T23:24:11.3875384Z 	java:global/sitch-jsf-backend/ProtocoloBean!br.gov.caixa.sitch.bean.ProtocoloBean
2026-12-01T23:24:11.3875869Z 	java:app/sitch-jsf-backend/ProtocoloBean!br.gov.caixa.sitch.bean.ProtocoloBean
2026-12-01T23:24:11.3876141Z 	java:module/ProtocoloBean!br.gov.caixa.sitch.bean.ProtocoloBean
2026-12-01T23:24:11.3876442Z 	java:global/sitch-jsf-backend/ProtocoloBean
2026-12-01T23:24:11.3876721Z 	java:app/sitch-jsf-backend/ProtocoloBean
2026-12-01T23:24:11.3876935Z 	java:module/ProtocoloBean
2026-12-01T23:24:11.3877015Z 
2026-12-01T23:24:11.3877519Z [0m[0m20:23:25,328 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'MaloteEmpresaDao' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:
2026-12-01T23:24:11.3877751Z 
2026-12-01T23:24:11.3878079Z 	java:global/sitch-jsf-backend/MaloteEmpresaDao!br.gov.caixa.sitch.dao.MaloteEmpresaDao
2026-12-01T23:24:11.3878476Z 	java:app/sitch-jsf-backend/MaloteEmpresaDao!br.gov.caixa.sitch.dao.MaloteEmpresaDao
2026-12-01T23:24:11.3878770Z 	java:module/MaloteEmpresaDao!br.gov.caixa.sitch.dao.MaloteEmpresaDao
2026-12-01T23:24:11.3879103Z 	java:global/sitch-jsf-backend/MaloteEmpresaDao
2026-12-01T23:24:11.3879386Z 	java:app/sitch-jsf-backend/MaloteEmpresaDao
2026-12-01T23:24:11.3879605Z 	java:module/MaloteEmpresaDao
2026-12-01T23:24:11.3879696Z 
2026-12-01T23:24:11.3880224Z [0m[0m20:23:25,328 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'OutrosItensCustodiaDao' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:
2026-12-01T23:24:11.3880480Z 
2026-12-01T23:24:11.3880802Z 	java:global/sitch-jsf-backend/OutrosItensCustodiaDao!br.gov.caixa.sitch.dao.OutrosItensCustodiaDao
2026-12-01T23:24:11.3881207Z 	java:app/sitch-jsf-backend/OutrosItensCustodiaDao!br.gov.caixa.sitch.dao.OutrosItensCustodiaDao
2026-12-01T23:24:11.3881510Z 	java:module/OutrosItensCustodiaDao!br.gov.caixa.sitch.dao.OutrosItensCustodiaDao
2026-12-01T23:24:11.3881849Z 	java:global/sitch-jsf-backend/OutrosItensCustodiaDao
2026-12-01T23:24:11.3882150Z 	java:app/sitch-jsf-backend/OutrosItensCustodiaDao
2026-12-01T23:24:11.3882376Z 	java:module/OutrosItensCustodiaDao
2026-12-01T23:24:11.3882474Z 
2026-12-01T23:24:11.3882966Z [0m[0m20:23:25,328 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'DleDao' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:
2026-12-01T23:24:11.3883175Z 
2026-12-01T23:24:11.3883474Z 	java:global/sitch-jsf-backend/DleDao!br.gov.caixa.sitch.dao.DleDao
2026-12-01T23:24:11.3883892Z 	java:app/sitch-jsf-backend/DleDao!br.gov.caixa.sitch.dao.DleDao
2026-12-01T23:24:11.3884152Z 	java:module/DleDao!br.gov.caixa.sitch.dao.DleDao
2026-12-01T23:24:11.3884426Z 	java:global/sitch-jsf-backend/DleDao
2026-12-01T23:24:11.3884696Z 	java:app/sitch-jsf-backend/DleDao
2026-12-01T23:24:11.3884897Z 	java:module/DleDao
2026-12-01T23:24:11.3884975Z 
2026-12-01T23:24:11.3885573Z [0m[0m20:23:25,328 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'SituacaoChequeBean' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:
2026-12-01T23:24:11.3885823Z 
2026-12-01T23:24:11.3886154Z 	java:global/sitch-jsf-backend/SituacaoChequeBean!br.gov.caixa.sitch.bean.SituacaoChequeBean
2026-12-01T23:24:11.3886568Z 	java:app/sitch-jsf-backend/SituacaoChequeBean!br.gov.caixa.sitch.bean.SituacaoChequeBean
2026-12-01T23:24:11.3886883Z 	java:module/SituacaoChequeBean!br.gov.caixa.sitch.bean.SituacaoChequeBean
2026-12-01T23:24:11.3887225Z 	java:global/sitch-jsf-backend/SituacaoChequeBean
2026-12-01T23:24:11.3887533Z 	java:app/sitch-jsf-backend/SituacaoChequeBean
2026-12-01T23:24:11.3887752Z 	java:module/SituacaoChequeBean
2026-12-01T23:24:11.3887853Z 
2026-12-01T23:24:11.3888382Z [0m[0m20:23:25,328 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'ImportarDadosCCDBean' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:
2026-12-01T23:24:11.3888713Z 
2026-12-01T23:24:11.3889062Z 	java:global/sitch-jsf-backend/ImportarDadosCCDBean!br.gov.caixa.sitch.bean.ImportarDadosCCDBean
2026-12-01T23:24:11.3889483Z 	java:app/sitch-jsf-backend/ImportarDadosCCDBean!br.gov.caixa.sitch.bean.ImportarDadosCCDBean
2026-12-01T23:24:11.3889777Z 	java:module/ImportarDadosCCDBean!br.gov.caixa.sitch.bean.ImportarDadosCCDBean
2026-12-01T23:24:11.3890121Z 	java:global/sitch-jsf-backend/ImportarDadosCCDBean
2026-12-01T23:24:11.3890436Z 	java:app/sitch-jsf-backend/ImportarDadosCCDBean
2026-12-01T23:24:11.3890725Z 	java:module/ImportarDadosCCDBean
2026-12-01T23:24:11.3890817Z 
2026-12-01T23:24:11.3891341Z [0m[0m20:23:25,328 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'CorrelacaoContasBean' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:
2026-12-01T23:24:11.3891588Z 
2026-12-01T23:24:11.3891915Z 	java:global/sitch-jsf-backend/CorrelacaoContasBean!br.gov.caixa.sitch.bean.CorrelacaoContasBean
2026-12-01T23:24:11.3892343Z 	java:app/sitch-jsf-backend/CorrelacaoContasBean!br.gov.caixa.sitch.bean.CorrelacaoContasBean
2026-12-01T23:24:11.3892652Z 	java:module/CorrelacaoContasBean!br.gov.caixa.sitch.bean.CorrelacaoContasBean
2026-12-01T23:24:11.3892986Z 	java:global/sitch-jsf-backend/CorrelacaoContasBean
2026-12-01T23:24:11.3893288Z 	java:app/sitch-jsf-backend/CorrelacaoContasBean
2026-12-01T23:24:11.3893498Z 	java:module/CorrelacaoContasBean
2026-12-01T23:24:11.3893598Z 
2026-12-01T23:24:11.3894120Z [0m[0m20:23:25,328 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'ImportarArquivoSICCPBean' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:
2026-12-01T23:24:11.3894354Z 
2026-12-01T23:24:11.3894696Z 	java:global/sitch-jsf-backend/ImportarArquivoSICCPBean!br.gov.caixa.sitch.bean.ImportarArquivoSICCPBean
2026-12-01T23:24:11.3895217Z 	java:app/sitch-jsf-backend/ImportarArquivoSICCPBean!br.gov.caixa.sitch.bean.ImportarArquivoSICCPBean
2026-12-01T23:24:11.3895521Z 	java:module/ImportarArquivoSICCPBean!br.gov.caixa.sitch.bean.ImportarArquivoSICCPBean
2026-12-01T23:24:11.3895861Z 	java:global/sitch-jsf-backend/ImportarArquivoSICCPBean
2026-12-01T23:24:11.3896169Z 	java:app/sitch-jsf-backend/ImportarArquivoSICCPBean
2026-12-01T23:24:11.3896403Z 	java:module/ImportarArquivoSICCPBean
2026-12-01T23:24:11.3896492Z 
2026-12-01T23:24:11.3896992Z [0m[0m20:23:25,328 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'MotivoDevolucaoDao' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:
2026-12-01T23:24:11.3897312Z 
2026-12-01T23:24:11.3897634Z 	java:global/sitch-jsf-backend/MotivoDevolucaoDao!br.gov.caixa.sitch.dao.MotivoDevolucaoDao
2026-12-01T23:24:11.3898036Z 	java:app/sitch-jsf-backend/MotivoDevolucaoDao!br.gov.caixa.sitch.dao.MotivoDevolucaoDao
2026-12-01T23:24:11.3898340Z 	java:module/MotivoDevolucaoDao!br.gov.caixa.sitch.dao.MotivoDevolucaoDao
2026-12-01T23:24:11.3898658Z 	java:global/sitch-jsf-backend/MotivoDevolucaoDao
2026-12-01T23:24:11.3898960Z 	java:app/sitch-jsf-backend/MotivoDevolucaoDao
2026-12-01T23:24:11.3899174Z 	java:module/MotivoDevolucaoDao
2026-12-01T23:24:11.3899272Z 
2026-12-01T23:24:11.3899799Z [0m[0m20:23:25,328 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'AgenciaEncaminhamentoChequeBean' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:
2026-12-01T23:24:11.3900061Z 
2026-12-01T23:24:11.3900400Z 	java:global/sitch-jsf-backend/AgenciaEncaminhamentoChequeBean!br.gov.caixa.sitch.bean.AgenciaEncaminhamentoChequeBean
2026-12-01T23:24:11.3900783Z 	java:app/sitch-jsf-backend/AgenciaEncaminhamentoChequeBean!br.gov.caixa.sitch.bean.AgenciaEncaminhamentoChequeBean
2026-12-01T23:24:11.3901078Z 	java:module/AgenciaEncaminhamentoChequeBean!br.gov.caixa.sitch.bean.AgenciaEncaminhamentoChequeBean
2026-12-01T23:24:11.3901384Z 	java:global/sitch-jsf-backend/AgenciaEncaminhamentoChequeBean
2026-12-01T23:24:11.3901676Z 	java:app/sitch-jsf-backend/AgenciaEncaminhamentoChequeBean
2026-12-01T23:24:11.3901818Z 	java:module/AgenciaEncaminhamentoChequeBean
2026-12-01T23:24:11.3901872Z 
2026-12-01T23:24:11.3902199Z [0m[0m20:23:25,328 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'ChequeBaixadoDao' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:
2026-12-01T23:24:11.3902329Z 
2026-12-01T23:24:11.3902531Z 	java:global/sitch-jsf-backend/ChequeBaixadoDao!br.gov.caixa.sitch.dao.ChequeBaixadoDao
2026-12-01T23:24:11.3902769Z 	java:app/sitch-jsf-backend/ChequeBaixadoDao!br.gov.caixa.sitch.dao.ChequeBaixadoDao
2026-12-01T23:24:11.3902936Z 	java:module/ChequeBaixadoDao!br.gov.caixa.sitch.dao.ChequeBaixadoDao
2026-12-01T23:24:11.3903126Z 	java:global/sitch-jsf-backend/ChequeBaixadoDao
2026-12-01T23:24:11.3903297Z 	java:app/sitch-jsf-backend/ChequeBaixadoDao
2026-12-01T23:24:11.3903417Z 	java:module/ChequeBaixadoDao
2026-12-01T23:24:11.3903471Z 
2026-12-01T23:24:11.3903785Z [0m[0m20:23:25,328 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'ParametrosOutroItensBean' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:
2026-12-01T23:24:11.3903926Z 
2026-12-01T23:24:11.3904135Z 	java:global/sitch-jsf-backend/ParametrosOutroItensBean!br.gov.caixa.sitch.bean.ParametrosOutroItensBean
2026-12-01T23:24:11.3904389Z 	java:app/sitch-jsf-backend/ParametrosOutroItensBean!br.gov.caixa.sitch.bean.ParametrosOutroItensBean
2026-12-01T23:24:11.3904560Z 	java:module/ParametrosOutroItensBean!br.gov.caixa.sitch.bean.ParametrosOutroItensBean
2026-12-01T23:24:11.3904762Z 	java:global/sitch-jsf-backend/ParametrosOutroItensBean
2026-12-01T23:24:11.3904946Z 	java:app/sitch-jsf-backend/ParametrosOutroItensBean
2026-12-01T23:24:11.3905183Z 	java:module/ParametrosOutroItensBean
2026-12-01T23:24:11.3905239Z 
2026-12-01T23:24:11.3905525Z [0m[0m20:23:25,923 INFO  [org.hibernate.annotations.common.Version] (ServerService Thread Pool -- 76) HCANN000001: Hibernate Commons Annotations {5.0.5.Final-redhat-00002}
2026-12-01T23:24:11.3905900Z [0m[0m20:23:26,024 INFO  [org.infinispan.CONFIG] (MSC service thread 1-7) ISPN000152: Passivation configured without an eviction policy being selected. Only manually evicted entities will be passivated.
2026-12-01T23:24:11.3906279Z [0m[0m20:23:26,037 INFO  [org.infinispan.CONFIG] (MSC service thread 1-7) ISPN000152: Passivation configured without an eviction policy being selected. Only manually evicted entities will be passivated.
2026-12-01T23:24:11.3906743Z [0m[0m20:23:26,434 INFO  [org.infinispan.PERSISTENCE] (ServerService Thread Pool -- 78) ISPN000556: Starting user marshaller 'org.wildfly.clustering.infinispan.spi.marshalling.InfinispanProtoStreamMarshaller'
2026-12-01T23:24:11.3907097Z [0m[0m20:23:27,723 INFO  [org.jboss.as.clustering.infinispan] (ServerService Thread Pool -- 78) WFLYCLINF0002: Started http-remoting-connector cache from ejb container
2026-12-01T23:24:11.3907479Z [0m[33m20:23:28,230 WARN  [org.jboss.as.ejb3] (MSC service thread 1-6) WFLYEJB0131: Jakarta Enterprise Beans br.gov.caixa.sitch.bean.ProcessamentoImportacaoCCDBean should not have a final or static method (isError)
2026-12-01T23:24:11.3907886Z [0m[33m20:23:28,230 WARN  [org.jboss.as.ejb3] (MSC service thread 1-6) WFLYEJB0131: Jakarta Enterprise Beans br.gov.caixa.sitch.bean.ProcessamentoImportacaoCCDBean should not have a final or static method (isProcessando)
2026-12-01T23:24:11.3908292Z [0m[33m20:23:28,424 WARN  [org.jboss.as.ejb3] (MSC service thread 1-6) WFLYEJB0131: Jakarta Enterprise Beans br.gov.caixa.sitch.bean.SituacaoChequeBean should not have a final or static method (getSituacoesPendentesNaTrocaAEC)
2026-12-01T23:24:11.3908705Z [0m[33m20:23:28,424 WARN  [org.jboss.as.ejb3] (MSC service thread 1-6) WFLYEJB0131: Jakarta Enterprise Beans br.gov.caixa.sitch.bean.SituacaoChequeBean should not have a final or static method (getSituacoesTratadosNaTrocaAEC)
2026-12-01T23:24:11.3909092Z [0m[0m20:23:28,727 INFO  [org.jipijapa] (MSC service thread 1-6) JIPIORMV53020253: Second level cache enabled for sitch-jsf-backend.war#SiicoPersistUnit
2026-12-01T23:24:11.3909399Z [0m[0m20:23:28,836 INFO  [org.jipijapa] (MSC service thread 1-6) JIPIORMV53020253: Second level cache enabled for sitch-jsf-backend.war#sitchPersistUnit
2026-12-01T23:24:11.3909748Z [0m[0m20:23:29,742 INFO  [org.jboss.as.connector.deployers.jdbc] (MSC service thread 1-6) WFLYJCA0004: Deploying JDBC-compliant driver class net.ucanaccess.jdbc.UcanaccessDriver (version 0.0)
2026-12-01T23:24:11.3910108Z [0m[0m20:23:29,743 INFO  [org.jboss.as.connector.deployers.jdbc] (MSC service thread 1-6) WFLYJCA0004: Deploying JDBC-compliant driver class org.hsqldb.jdbc.JDBCDriver (version 2.3)
2026-12-01T23:24:11.3910470Z [0m[0m20:23:29,744 INFO  [org.jboss.as.connector.deployers.jdbc] (MSC service thread 1-6) WFLYJCA0005: Deploying non-JDBC-compliant driver class net.sourceforge.jtds.jdbc.Driver (version 1.3)
2026-12-01T23:24:11.3910756Z [0m[0m20:23:30,166 INFO  [org.jboss.weld.Version] (MSC service thread 1-6) WELD-000900: 3.1.6 (redhat)
2026-12-01T23:24:11.3911106Z [0m[0m20:23:30,379 INFO  [org.jboss.as.connector.deployers.jdbc] (MSC service thread 1-3) WFLYJCA0018: Started Driver service with driver-name = sitch-jsf-backend.war_net.ucanaccess.jdbc.UcanaccessDriver_0_0
2026-12-01T23:24:11.3911449Z [0m[0m20:23:30,379 INFO  [org.jboss.as.connector.deployers.jdbc] (MSC service thread 1-1) WFLYJCA0018: Started Driver service with driver-name = sitch-jsf-backend.war
2026-12-01T23:24:11.3911810Z [0m[0m20:23:30,378 INFO  [org.jboss.as.connector.deployers.jdbc] (MSC service thread 1-8) WFLYJCA0018: Started Driver service with driver-name = sitch-jsf-backend.war_net.sourceforge.jtds.jdbc.Driver_1_3
2026-12-01T23:24:11.3912177Z [0m[0m20:23:30,420 INFO  [org.jboss.as.connector.deployers.jdbc] (MSC service thread 1-1) WFLYJCA0018: Started Driver service with driver-name = sitch-jsf-backend.war_org.hsqldb.jdbc.JDBCDriver_2_3
2026-12-01T23:24:11.3912532Z [0m[0m20:23:30,947 INFO  [org.jboss.as.jpa] (ServerService Thread Pool -- 75) WFLYJPA0010: Starting Persistence Unit (phase 2 of 2) Service 'sitch-jsf-backend.war#SiicoPersistUnit'
2026-12-01T23:24:11.3912867Z [0m[0m20:23:30,947 INFO  [org.jboss.as.jpa] (ServerService Thread Pool -- 76) WFLYJPA0010: Starting Persistence Unit (phase 2 of 2) Service 'sitch-jsf-backend.war#sitchPersistUnit'
2026-12-01T23:24:11.3913202Z [0m[0m20:23:31,442 INFO  [org.hibernate.dialect.Dialect] (ServerService Thread Pool -- 76) HHH000400: Using dialect: org.hibernate.dialect.PostgreSQLDialect
2026-12-01T23:24:11.3913568Z [0m[0m20:23:31,442 INFO  [org.hibernate.dialect.Dialect] (ServerService Thread Pool -- 75) HHH000400: Using dialect: org.hibernate.dialect.PostgreSQLDialect
2026-12-01T23:24:11.3913979Z [0m[0m20:23:31,634 INFO  [org.hibernate.engine.jdbc.env.internal.LobCreatorBuilderImpl] (ServerService Thread Pool -- 75) HHH000424: Disabling contextual LOB creation as createClob() method threw error : java.lang.reflect.InvocationTargetException
2026-12-01T23:24:11.3914436Z [0m[0m20:23:31,634 INFO  [org.hibernate.engine.jdbc.env.internal.LobCreatorBuilderImpl] (ServerService Thread Pool -- 76) HHH000424: Disabling contextual LOB creation as createClob() method threw error : java.lang.reflect.InvocationTargetException
2026-12-01T23:24:11.3914847Z [0m[0m20:23:31,639 INFO  [org.hibernate.type.BasicTypeRegistry] (ServerService Thread Pool -- 76) HHH000270: Type registration [java.util.UUID] overrides previous : org.hibernate.type.UUIDBinaryType@7c955672
2026-12-01T23:24:11.3915323Z [0m[0m20:23:31,639 INFO  [org.hibernate.type.BasicTypeRegistry] (ServerService Thread Pool -- 75) HHH000270: Type registration [java.util.UUID] overrides previous : org.hibernate.type.UUIDBinaryType@7c955672
2026-12-01T23:24:11.3915714Z [0m[0m20:23:31,725 INFO  [org.hibernate.envers.boot.internal.EnversServiceImpl] (ServerService Thread Pool -- 75) Envers integration enabled? : true
2026-12-01T23:24:11.3916228Z [0m[0m20:23:31,725 INFO  [org.hibernate.envers.boot.internal.EnversServiceImpl] (ServerService Thread Pool -- 76) Envers integration enabled? : true
2026-12-01T23:24:11.3916787Z [0m[0m20:23:37,241 INFO  [org.jboss.weld.Event] (MSC service thread 1-2) WELD-000411: Observer method [BackedAnnotatedMethod] public org.omnifaces.VetoAnnotatedTypeExtension.processAnnotatedType(@Observes ProcessAnnotatedType<T>) receives events for all annotated types. Consider restricting events using @WithAnnotations or a generic type with bounds.
2026-12-01T23:24:11.3917302Z [0m[33m20:23:37,536 WARN  [org.jboss.weld.Bootstrap] (MSC service thread 1-2) WELD-000146: BeforeBeanDiscovery.addAnnotatedType(AnnotatedType<?>) used for class com.sun.faces.flow.FlowDiscoveryCDIHelper is deprecated from CDI 1.1!
2026-12-01T23:24:11.3917844Z [0m[33m20:23:39,030 WARN  [org.jboss.as.weld] (Weld Thread Pool -- 4) WFLYWELD0008: @Resource injection of type javax.ejb.TimerService is not supported for non-Jakarta Enterprise Beans components. Injection point: private javax.ejb.TimerService br.gov.caixa.nucleo.comum.agendadortarefa.AgendadorTarefa.timerService
2026-12-01T23:24:11.3918421Z [0m[33m20:23:39,127 WARN  [org.jboss.as.weld] (Weld Thread Pool -- 18) WFLYWELD0008: @Resource injection of type javax.ejb.TimerService is not supported for non-Jakarta Enterprise Beans components. Injection point: private javax.ejb.TimerService br.gov.caixa.nucleo.comum.agendadortarefa.AgendadorTarefa.timerService
2026-12-01T23:24:11.3918997Z [0m[33m20:23:40,830 WARN  [org.jboss.weld.Validator] (MSC service thread 1-2) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.RelatorioChequesPorSituacaoAGMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
2026-12-01T23:24:11.3919297Z 	at br.gov.caixa.sitch.mb.RelatorioChequesPorSituacaoAGMB.init(RelatorioChequesPorSituacaoAGMB.java:0)
2026-12-01T23:24:11.3919453Z   StackTrace
2026-12-01T23:24:11.3919885Z [0m[33m20:23:40,830 WARN  [org.jboss.weld.Validator] (MSC service thread 1-2) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.RelatorioChequesEnviadosMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
2026-12-01T23:24:11.3920170Z 	at br.gov.caixa.sitch.mb.RelatorioChequesEnviadosMB.init(RelatorioChequesEnviadosMB.java:0)
2026-12-01T23:24:11.3920366Z   StackTrace
2026-12-01T23:24:11.3920843Z [0m[33m20:23:40,835 WARN  [org.jboss.weld.Validator] (MSC service thread 1-2) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.MensagemGestorMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
2026-12-01T23:24:11.3921120Z 	at br.gov.caixa.sitch.mb.MensagemGestorMB.init(MensagemGestorMB.java:0)
2026-12-01T23:24:11.3921253Z   StackTrace
2026-12-01T23:24:11.3921687Z [0m[33m20:23:40,836 WARN  [org.jboss.weld.Validator] (MSC service thread 1-2) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.BaixarChequeContingenciaMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
2026-12-01T23:24:11.3921971Z 	at br.gov.caixa.sitch.mb.BaixarChequeContingenciaMB.init(BaixarChequeContingenciaMB.java:0)
2026-12-01T23:24:11.3922106Z   StackTrace
2026-12-01T23:24:11.3922542Z [0m[33m20:23:40,836 WARN  [org.jboss.weld.Validator] (MSC service thread 1-2) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.ConsultaCustodiaOutrosItensMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
2026-12-01T23:24:11.3922827Z 	at br.gov.caixa.sitch.mb.ConsultaCustodiaOutrosItensMB.init(ConsultaCustodiaOutrosItensMB.java:0)
2026-12-01T23:24:11.3923026Z   StackTrace
2026-12-01T23:24:11.3923459Z [0m[33m20:23:40,836 WARN  [org.jboss.weld.Validator] (MSC service thread 1-2) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.RelatorioOcorrenciasCcGestorMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
2026-12-01T23:24:11.3923740Z 	at br.gov.caixa.sitch.mb.RelatorioOcorrenciasCcGestorMB.init(RelatorioOcorrenciasCcGestorMB.java:0)
2026-12-01T23:24:11.3923889Z   StackTrace
2026-12-01T23:24:11.3924291Z [0m[33m20:23:40,837 WARN  [org.jboss.weld.Validator] (MSC service thread 1-2) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.HomeMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
2026-12-01T23:24:11.3924531Z 	at br.gov.caixa.sitch.mb.HomeMB.init(HomeMB.java:0)
2026-12-01T23:24:11.3924641Z   StackTrace
2026-12-01T23:24:11.3925111Z [0m[33m20:23:40,838 WARN  [org.jboss.weld.Validator] (MSC service thread 1-2) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.ImprimirDleMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
2026-12-01T23:24:11.3925375Z 	at br.gov.caixa.sitch.mb.ImprimirDleMB.init(ImprimirDleMB.java:0)
2026-12-01T23:24:11.3925558Z   StackTrace
2026-12-01T23:24:11.3926010Z [0m[33m20:23:40,839 WARN  [org.jboss.weld.Validator] (MSC service thread 1-2) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.InclusaoChequesContingenciaGestorMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
2026-12-01T23:24:11.3926311Z 	at br.gov.caixa.sitch.mb.InclusaoChequesContingenciaGestorMB.init(InclusaoChequesContingenciaGestorMB.java:0)
2026-12-01T23:24:11.3926463Z   StackTrace
2026-12-01T23:24:11.3926869Z [0m[33m20:23:40,839 WARN  [org.jboss.weld.Validator] (MSC service thread 1-2) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.web.mb.CommonSessionMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
2026-12-01T23:24:11.3927133Z 	at br.gov.caixa.sitch.web.mb.CommonSessionMB.init(CommonSessionMB.java:0)
2026-12-01T23:24:11.3927267Z   StackTrace
2026-12-01T23:24:11.3927692Z [0m[33m20:23:40,839 WARN  [org.jboss.weld.Validator] (MSC service thread 1-2) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.ConsultarLancamentosContabeisGestorMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
2026-12-01T23:24:11.3928027Z 	at br.gov.caixa.sitch.mb.ConsultarLancamentosContabeisGestorMB.init(ConsultarLancamentosContabeisGestorMB.java:0)
2026-12-01T23:24:11.3928186Z   StackTrace
2026-12-01T23:24:11.3928694Z [0m[33m20:23:40,840 WARN  [org.jboss.weld.Validator] (MSC service thread 1-2) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.RelatorioInclusaoManualGestorMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
2026-12-01T23:24:11.3928977Z 	at br.gov.caixa.sitch.mb.RelatorioInclusaoManualGestorMB.init(RelatorioInclusaoManualGestorMB.java:0)
2026-12-01T23:24:11.3929125Z   StackTrace
2026-12-01T23:24:11.3929546Z [0m[33m20:23:40,840 WARN  [org.jboss.weld.Validator] (MSC service thread 1-2) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.BatimentoFisicoMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
2026-12-01T23:24:11.3929805Z 	at br.gov.caixa.sitch.mb.BatimentoFisicoMB.init(BatimentoFisicoMB.java:0)
2026-12-01T23:24:11.3929938Z   StackTrace
2026-12-01T23:24:11.3930387Z [0m[33m20:23:40,840 WARN  [org.jboss.weld.Validator] (MSC service thread 1-2) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.RelatorioOcorrenciasCcMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
2026-12-01T23:24:11.3930655Z 	at br.gov.caixa.sitch.mb.RelatorioOcorrenciasCcMB.init(RelatorioOcorrenciasCcMB.java:0)
2026-12-01T23:24:11.3930797Z   StackTrace
2026-12-01T23:24:11.3931217Z [0m[33m20:23:40,841 WARN  [org.jboss.weld.Validator] (MSC service thread 1-2) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.InclusaoProtocolosContingenciaMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
2026-12-01T23:24:11.3931505Z 	at br.gov.caixa.sitch.mb.InclusaoProtocolosContingenciaMB.init(InclusaoProtocolosContingenciaMB.java:0)
2026-12-01T23:24:11.3931655Z   StackTrace
2026-12-01T23:24:11.3932085Z [0m[33m20:23:40,841 WARN  [org.jboss.weld.Validator] (MSC service thread 1-2) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.RelatorioChequesPorSituacaoGestorMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
2026-12-01T23:24:11.3932374Z 	at br.gov.caixa.sitch.mb.RelatorioChequesPorSituacaoGestorMB.init(RelatorioChequesPorSituacaoGestorMB.java:0)
2026-12-01T23:24:11.3932530Z   StackTrace
2026-12-01T23:24:11.3932929Z [0m[33m20:23:40,922 WARN  [org.jboss.weld.Validator] (MSC service thread 1-2) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.ContaMaloteMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
2026-12-01T23:24:11.3933180Z 	at br.gov.caixa.sitch.mb.ContaMaloteMB.init(ContaMaloteMB.java:0)
2026-12-01T23:24:11.3933309Z   StackTrace
2026-12-01T23:24:11.3933729Z [0m[33m20:23:40,923 WARN  [org.jboss.weld.Validator] (MSC service thread 1-2) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.RotinaImportacaoCCDMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
2026-12-01T23:24:11.3933999Z 	at br.gov.caixa.sitch.mb.RotinaImportacaoCCDMB.init(RotinaImportacaoCCDMB.java:0)
2026-12-01T23:24:11.3934136Z   StackTrace
2026-12-01T23:24:11.3934563Z [0m[33m20:23:40,924 WARN  [org.jboss.weld.Validator] (MSC service thread 1-2) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.ConsultarLancamentosContabeisAgMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
2026-12-01T23:24:11.3934889Z 	at br.gov.caixa.sitch.mb.ConsultarLancamentosContabeisAgMB.init(ConsultarLancamentosContabeisAgMB.java:0)
2026-12-01T23:24:11.3935103Z   StackTrace
2026-12-01T23:24:11.3935549Z [0m[33m20:23:40,924 WARN  [org.jboss.weld.Validator] (MSC service thread 1-2) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.GeracaoArquivoSinafMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
2026-12-01T23:24:11.3935928Z 	at br.gov.caixa.sitch.mb.GeracaoArquivoSinafMB.init(GeracaoArquivoSinafMB.java:0)
2026-12-01T23:24:11.3936064Z   StackTrace
2026-12-01T23:24:11.3936495Z [0m[33m20:23:40,925 WARN  [org.jboss.weld.Validator] (MSC service thread 1-2) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.ReimpressaoProtocolosMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
2026-12-01T23:24:11.3936759Z 	at br.gov.caixa.sitch.mb.ReimpressaoProtocolosMB.init(ReimpressaoProtocolosMB.java:0)
2026-12-01T23:24:11.3936896Z   StackTrace
2026-12-01T23:24:11.3937394Z [0m[33m20:23:40,925 WARN  [org.jboss.weld.Validator] (MSC service thread 1-2) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.InclusaoChequesContingenciaMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
2026-12-01T23:24:11.3937677Z 	at br.gov.caixa.sitch.mb.InclusaoChequesContingenciaMB.init(InclusaoChequesContingenciaMB.java:0)
2026-12-01T23:24:11.3937813Z   StackTrace
2026-12-01T23:24:11.3938245Z [0m[33m20:23:40,926 WARN  [org.jboss.weld.Validator] (MSC service thread 1-2) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.ParametrosOutrosItensCustodiaMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
2026-12-01T23:24:11.3938534Z 	at br.gov.caixa.sitch.mb.ParametrosOutrosItensCustodiaMB.init(ParametrosOutrosItensCustodiaMB.java:0)
2026-12-01T23:24:11.3938685Z   StackTrace
2026-12-01T23:24:11.3939111Z [0m[33m20:23:40,926 WARN  [org.jboss.weld.Validator] (MSC service thread 1-2) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.InclusaoOutrosItensCustodiaMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
2026-12-01T23:24:11.3939387Z 	at br.gov.caixa.sitch.mb.InclusaoOutrosItensCustodiaMB.init(InclusaoOutrosItensCustodiaMB.java:0)
2026-12-01T23:24:11.3939531Z   StackTrace
2026-12-01T23:24:11.3939942Z [0m[33m20:23:40,927 WARN  [org.jboss.weld.Validator] (MSC service thread 1-2) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.BaixarChequeMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
2026-12-01T23:24:11.3940205Z 	at br.gov.caixa.sitch.mb.BaixarChequeMB.init(BaixarChequeMB.java:0)
2026-12-01T23:24:11.3940338Z   StackTrace
2026-12-01T23:24:11.3940770Z [0m[33m20:23:41,923 WARN  [org.jboss.weld.Validator] (MSC service thread 1-3) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.ConsultarLancamentosContabeisAgMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
2026-12-01T23:24:11.3941061Z 	at br.gov.caixa.sitch.mb.ConsultarLancamentosContabeisAgMB.init(ConsultarLancamentosContabeisAgMB.java:0)
2026-12-01T23:24:11.3941213Z   StackTrace
2026-12-01T23:24:11.3941770Z [0m[33m20:23:41,924 WARN  [org.jboss.weld.Validator] (MSC service thread 1-6) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.ConsultaCustodiaOutrosItensMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
2026-12-01T23:24:11.3942048Z 	at br.gov.caixa.sitch.mb.ConsultaCustodiaOutrosItensMB.init(ConsultaCustodiaOutrosItensMB.java:0)
2026-12-01T23:24:11.3942197Z   StackTrace
2026-12-01T23:24:11.3942586Z [0m[33m20:23:41,928 WARN  [org.jboss.weld.Validator] (MSC service thread 1-8) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.BaixarChequeContingenciaMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
2026-12-01T23:24:11.3942867Z 	at br.gov.caixa.sitch.mb.BaixarChequeContingenciaMB.init(BaixarChequeContingenciaMB.java:0)
2026-12-01T23:24:11.3943017Z   StackTrace
2026-12-01T23:24:11.3943422Z [0m[33m20:23:41,929 WARN  [org.jboss.weld.Validator] (MSC service thread 1-7) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.RelatorioOcorrenciasCcMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
2026-12-01T23:24:11.3943692Z 	at br.gov.caixa.sitch.mb.RelatorioOcorrenciasCcMB.init(RelatorioOcorrenciasCcMB.java:0)
2026-12-01T23:24:11.3943883Z   StackTrace
2026-12-01T23:24:11.3944308Z [0m[33m20:23:41,929 WARN  [org.jboss.weld.Validator] (MSC service thread 1-6) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.InclusaoOutrosItensCustodiaMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
2026-12-01T23:24:11.3944577Z 	at br.gov.caixa.sitch.mb.InclusaoOutrosItensCustodiaMB.init(InclusaoOutrosItensCustodiaMB.java:0)
2026-12-01T23:24:11.3944723Z   StackTrace
2026-12-01T23:24:11.3945162Z [0m[33m20:23:41,931 WARN  [org.jboss.weld.Validator] (MSC service thread 1-8) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.HomeMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
2026-12-01T23:24:11.3945412Z 	at br.gov.caixa.sitch.mb.HomeMB.init(HomeMB.java:0)
2026-12-01T23:24:11.3945572Z   StackTrace
2026-12-01T23:24:11.3946012Z [0m[33m20:23:41,933 WARN  [org.jboss.weld.Validator] (MSC service thread 1-3) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.RotinaImportacaoCCDMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
2026-12-01T23:24:11.3946285Z 	at br.gov.caixa.sitch.mb.RotinaImportacaoCCDMB.init(RotinaImportacaoCCDMB.java:0)
2026-12-01T23:24:11.3946425Z   StackTrace
2026-12-01T23:24:11.3946840Z [0m[33m20:23:41,933 WARN  [org.jboss.weld.Validator] (MSC service thread 1-6) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.InclusaoChequesContingenciaMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
2026-12-01T23:24:11.3947122Z 	at br.gov.caixa.sitch.mb.InclusaoChequesContingenciaMB.init(InclusaoChequesContingenciaMB.java:0)
2026-12-01T23:24:11.3947257Z   StackTrace
2026-12-01T23:24:11.3947668Z [0m[33m20:23:41,934 WARN  [org.jboss.weld.Validator] (MSC service thread 1-3) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.MensagemGestorMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
2026-12-01T23:24:11.3947928Z 	at br.gov.caixa.sitch.mb.MensagemGestorMB.init(MensagemGestorMB.java:0)
2026-12-01T23:24:11.3948059Z   StackTrace
2026-12-01T23:24:11.3948473Z [0m[33m20:23:41,935 WARN  [org.jboss.weld.Validator] (MSC service thread 1-7) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.RelatorioChequesPorSituacaoAGMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
2026-12-01T23:24:11.3948806Z 	at br.gov.caixa.sitch.mb.RelatorioChequesPorSituacaoAGMB.init(RelatorioChequesPorSituacaoAGMB.java:0)
2026-12-01T23:24:11.3948953Z   StackTrace
2026-12-01T23:24:11.3949345Z [0m[33m20:23:42,021 WARN  [org.jboss.weld.Validator] (MSC service thread 1-8) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.ImprimirDleMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
2026-12-01T23:24:11.3949593Z 	at br.gov.caixa.sitch.mb.ImprimirDleMB.init(ImprimirDleMB.java:0)
2026-12-01T23:24:11.3949717Z   StackTrace
2026-12-01T23:24:11.3950129Z [0m[33m20:23:42,021 WARN  [org.jboss.weld.Validator] (MSC service thread 1-6) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.RelatorioChequesPorSituacaoGestorMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
2026-12-01T23:24:11.3950442Z 	at br.gov.caixa.sitch.mb.RelatorioChequesPorSituacaoGestorMB.init(RelatorioChequesPorSituacaoGestorMB.java:0)
2026-12-01T23:24:11.3950652Z   StackTrace
2026-12-01T23:24:11.3951146Z [0m[33m20:23:42,021 WARN  [org.jboss.weld.Validator] (MSC service thread 1-4) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.InclusaoChequesContingenciaGestorMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
2026-12-01T23:24:11.3951434Z 	at br.gov.caixa.sitch.mb.InclusaoChequesContingenciaGestorMB.init(InclusaoChequesContingenciaGestorMB.java:0)
2026-12-01T23:24:11.3951586Z   StackTrace
2026-12-01T23:24:11.3951998Z [0m[33m20:23:42,022 WARN  [org.jboss.weld.Validator] (MSC service thread 1-5) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.RelatorioChequesEnviadosMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
2026-12-01T23:24:11.3952273Z 	at br.gov.caixa.sitch.mb.RelatorioChequesEnviadosMB.init(RelatorioChequesEnviadosMB.java:0)
2026-12-01T23:24:11.3952417Z   StackTrace
2026-12-01T23:24:11.3952833Z [0m[33m20:23:42,023 WARN  [org.jboss.weld.Validator] (MSC service thread 1-1) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.GeracaoArquivoSinafMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
2026-12-01T23:24:11.3953099Z 	at br.gov.caixa.sitch.mb.GeracaoArquivoSinafMB.init(GeracaoArquivoSinafMB.java:0)
2026-12-01T23:24:11.3953233Z   StackTrace
2026-12-01T23:24:11.3953655Z [0m[33m20:23:42,024 WARN  [org.jboss.weld.Validator] (MSC service thread 1-7) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.InclusaoProtocolosContingenciaMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
2026-12-01T23:24:11.3953939Z 	at br.gov.caixa.sitch.mb.InclusaoProtocolosContingenciaMB.init(InclusaoProtocolosContingenciaMB.java:0)
2026-12-01T23:24:11.3954079Z   StackTrace
2026-12-01T23:24:11.3954478Z [0m[33m20:23:42,024 WARN  [org.jboss.weld.Validator] (MSC service thread 1-2) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.web.mb.CommonSessionMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
2026-12-01T23:24:11.3954738Z 	at br.gov.caixa.sitch.web.mb.CommonSessionMB.init(CommonSessionMB.java:0)
2026-12-01T23:24:11.3954870Z   StackTrace
2026-12-01T23:24:11.3955371Z [0m[33m20:23:42,025 WARN  [org.jboss.weld.Validator] (MSC service thread 1-5) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.RelatorioInclusaoManualGestorMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
2026-12-01T23:24:11.3955720Z 	at br.gov.caixa.sitch.mb.RelatorioInclusaoManualGestorMB.init(RelatorioInclusaoManualGestorMB.java:0)
2026-12-01T23:24:11.3955871Z   StackTrace
2026-12-01T23:24:11.3956284Z [0m[33m20:23:42,025 WARN  [org.jboss.weld.Validator] (MSC service thread 1-8) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.ReimpressaoProtocolosMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
2026-12-01T23:24:11.3956556Z 	at br.gov.caixa.sitch.mb.ReimpressaoProtocolosMB.init(ReimpressaoProtocolosMB.java:0)
2026-12-01T23:24:11.3956682Z   StackTrace
2026-12-01T23:24:11.3957106Z [0m[33m20:23:42,025 WARN  [org.jboss.weld.Validator] (MSC service thread 1-2) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.ParametrosOutrosItensCustodiaMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
2026-12-01T23:24:11.3957387Z 	at br.gov.caixa.sitch.mb.ParametrosOutrosItensCustodiaMB.init(ParametrosOutrosItensCustodiaMB.java:0)
2026-12-01T23:24:11.3957621Z   StackTrace
2026-12-01T23:24:11.3958027Z [0m[33m20:23:42,026 WARN  [org.jboss.weld.Validator] (MSC service thread 1-7) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.BaixarChequeMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
2026-12-01T23:24:11.3958281Z 	at br.gov.caixa.sitch.mb.BaixarChequeMB.init(BaixarChequeMB.java:0)
2026-12-01T23:24:11.3958409Z   StackTrace
2026-12-01T23:24:11.3958797Z [0m[33m20:23:42,026 WARN  [org.jboss.weld.Validator] (MSC service thread 1-2) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.BatimentoFisicoMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
2026-12-01T23:24:11.3959052Z 	at br.gov.caixa.sitch.mb.BatimentoFisicoMB.init(BatimentoFisicoMB.java:0)
2026-12-01T23:24:11.3959185Z   StackTrace
2026-12-01T23:24:11.3959591Z [0m[33m20:23:42,026 WARN  [org.jboss.weld.Validator] (MSC service thread 1-4) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.RelatorioOcorrenciasCcGestorMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
2026-12-01T23:24:11.3959867Z 	at br.gov.caixa.sitch.mb.RelatorioOcorrenciasCcGestorMB.init(RelatorioOcorrenciasCcGestorMB.java:0)
2026-12-01T23:24:11.3960011Z   StackTrace
2026-12-01T23:24:11.3960435Z [0m[33m20:23:42,127 WARN  [org.jboss.weld.Validator] (MSC service thread 1-2) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.ConsultarLancamentosContabeisGestorMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
2026-12-01T23:24:11.3960733Z 	at br.gov.caixa.sitch.mb.ConsultarLancamentosContabeisGestorMB.init(ConsultarLancamentosContabeisGestorMB.java:0)
2026-12-01T23:24:11.3960889Z   StackTrace
2026-12-01T23:24:11.3961270Z [0m[33m20:23:42,127 WARN  [org.jboss.weld.Validator] (MSC service thread 1-3) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.ContaMaloteMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
2026-12-01T23:24:11.3961522Z 	at br.gov.caixa.sitch.mb.ContaMaloteMB.init(ContaMaloteMB.java:0)
2026-12-01T23:24:11.3961649Z   StackTrace
2026-12-01T23:24:11.3962058Z [0m[0m20:23:42,629 INFO  [br.gov.caixa.nucleo.comum.agendadortarefa.AgendadorTarefa] (ServerService Thread Pool -- 82) Tarefa: CargaCheque agendada com sucesso conforme express?o: ScheduleExpression [second=0;minute=0;hour=5;dayOfMonth=*;month=*;dayOfWeek=*;year=*;timezoneID=null;start=null;end=null]
2026-12-01T23:24:11.3962636Z [0m[0m20:23:42,633 INFO  [br.gov.caixa.nucleo.comum.agendadortarefa.AgendadorTarefa] (ServerService Thread Pool -- 98) Tarefa: RotinaGeracaoArquivo agendada com sucesso conforme express?o: ScheduleExpression [second=0;minute=0;hour=21;dayOfMonth=*;month=*;dayOfWeek=*;year=*;timezoneID=null;start=null;end=null]
2026-12-01T23:24:11.3963180Z [0m[0m20:23:42,633 INFO  [br.gov.caixa.nucleo.comum.agendadortarefa.AgendadorTarefa] (ServerService Thread Pool -- 102) Tarefa: RotinaLimpezaCheques agendada com sucesso conforme express?o: ScheduleExpression [second=0;minute=0;hour=20;dayOfMonth=*;month=*;dayOfWeek=*;year=*;timezoneID=null;start=null;end=null]
2026-12-01T23:24:11.3963536Z [0m[0m20:23:43,050 INFO  [org.omnifaces.ApplicationInitializer] (ServerService Thread Pool -- 102) Using OmniFaces version 2.0
2026-12-01T23:24:11.3963850Z [0m[0m20:23:43,129 INFO  [javax.enterprise.resource.webcontainer.jsf.config] (ServerService Thread Pool -- 102) Initializing Mojarra 2.3.14.SP04 for context '/sitch'
2026-12-01T23:24:11.3964167Z [0m[0m20:23:46,870 INFO  [org.primefaces.webapp.PostConstructApplicationEventListener] (ServerService Thread Pool -- 102) Running on PrimeFaces 5.2
2026-12-01T23:24:11.3964544Z [0m[0m20:23:46,871 INFO  [org.primefaces.extensions.application.PostConstructApplicationEventListener] (ServerService Thread Pool -- 102) Running on PrimeFaces Extensions 2.0.0
2026-12-01T23:24:11.3964872Z [0m[0m20:23:46,932 INFO  [org.wildfly.extension.undertow] (ServerService Thread Pool -- 102) WFLYUT0021: Registered web context: '/sitch' for server 'default-server'
2026-12-01T23:24:11.3965267Z [0m[0m20:23:47,237 INFO  [org.jboss.as.server] (ServerService Thread Pool -- 43) WFLYSRV0010: Deployed "sitch-jsf-backend.war" (runtime-name : "sitch-jsf-backend.war")
2026-12-01T23:24:11.3965586Z [0m[0m20:23:47,434 INFO  [org.jboss.as.server] (Controller Boot Thread) WFLYSRV0212: Resuming server
2026-12-01T23:24:11.3965979Z [0m[0m20:23:47,438 INFO  [org.jboss.as] (Controller Boot Thread) WFLYSRV0025: JBoss EAP 7.4.4.GA (WildFly Core 15.0.8.Final-redhat-00001) started in 49205ms - Started 2842 of 3022 services (360 services are lazy, passive or on-demand)
2026-12-01T23:24:11.3966361Z [0m[0m20:23:47,520 INFO  [org.jboss.as] (Controller Boot Thread) WFLYSRV0060: Http management interface listening on http://127.0.0.1:9990/management
2026-12-01T23:24:11.3966672Z [0m[0m20:23:47,520 INFO  [org.jboss.as] (Controller Boot Thread) WFLYSRV0051: Admin console listening on http://127.0.0.1:9990
2026-12-01T23:24:11.3969569Z ##[section]Finishing: Logs da Aplicação




=========================================================================

  JBoss Bootstrap Environment

  JBOSS_HOME: /opt/jboss

  JAVA: /usr/java/latest/bin/java

  JAVA_OPTS:  -Xlog:gc*:file="/opt/jboss/standalone/log/gc.log":time,uptimemillis:filecount=5,filesize=3M -Xms1024m -Xmx2048m -XX:MetaspaceSize=256m -XX:MaxMetaspaceSize=512m -Djava.net.preferIPv4Stack=true -Djboss.modules.system.pkgs=org.jboss.byteman,org.jboss.logmanager -Djava.awt.headless=true -Djavax.net.ssl.trustStore=/opt/jboss/standalone/configuration/caixa-truststore-acteste-nprd.jks -Djavax.net.ssl.trustStorePassword=changeit -Djboss.modules.policy-permissions=true -server -XX:+ExplicitGCInvokesConcurrent -XX:+UseG1GC -XX:MaxGCPauseMillis=500 -Xbootclasspath/a:/opt/jboss/modules/system/layers/base/org/wildfly/common/main/wildfly-common-1.5.4.Final-redhat-00001.jar -Xbootclasspath/a:/opt/jboss/modules/system/layers/base/org/jboss/logmanager/main/jboss-logmanager-2.1.18.Final-redhat-00001.jar -Dsun.util.logging.disableCallerCheck=true -Djava.util.logging.manager=org.jboss.logmanager.LogManager -javaagent:/opt/jmx_exporter/jmx_prometheus.jar=8778:/opt/jmx_exporter/jmx_prometheus.yaml -Djboss.http.proxy-address-forwarding=true  --add-exports=java.base/sun.nio.ch=ALL-UNNAMED --add-exports=jdk.unsupported/sun.misc=ALL-UNNAMED --add-exports=jdk.unsupported/sun.reflect=ALL-UNNAMED --add-exports=java.desktop/sun.awt=ALL-UNNAMED --add-exports=java.naming/com.sun.jndi.ldap=ALL-UNNAMED --add-opens=java.base/java.lang=ALL-UNNAMED --add-opens=java.base/java.lang.invoke=ALL-UNNAMED --add-opens=java.base/java.lang.reflect=ALL-UNNAMED --add-opens=java.base/java.io=ALL-UNNAMED --add-opens=java.base/java.security=ALL-UNNAMED --add-opens=java.base/java.util=ALL-UNNAMED --add-opens=java.base/java.util.concurrent=ALL-UNNAMED --add-opens=java.management/javax.management=ALL-UNNAMED --add-opens=java.naming/javax.naming=ALL-UNNAMED

=========================================================================

Dec 01, 2026 8:22:58 PM java.lang.System$LoggerFinder lambda$accessProvider$0
WARNING: Failed to instantiate LoggerFinder provider; Using default.
[0m20:22:58,725 INFO  [org.jboss.modules] (main) JBoss Modules version 1.12.0.Final-redhat-00001
[0m[0m20:22:59,748 INFO  [org.jboss.msc] (main) JBoss MSC version 1.4.12.Final-redhat-00001
[0m[0m20:22:59,753 INFO  [org.jboss.threads] (main) JBoss Threads version 2.4.0.Final-redhat-00001
[0m[0m20:23:00,034 INFO  [org.jboss.as] (MSC service thread 1-2) WFLYSRV0049: JBoss EAP 7.4.4.GA (WildFly Core 15.0.8.Final-redhat-00001) starting
[0m[0m20:23:00,244 INFO  [org.jboss.vfs] (MSC service thread 1-4) VFS000002: Failed to clean existing content for temp file provider of type temp. Enable DEBUG level log to find what caused this
[0mWARNING: An illegal reflective access operation has occurred
WARNING: Illegal reflective access by org.wildfly.extension.elytron.SSLDefinitions (jar:file:/opt/jboss/modules/system/layers/base/.overlays/layer-base-jboss-eap-7.4.4.CP/org/wildfly/extension/elytron/main/wildfly-elytron-integration-15.0.8.Final-redhat-00001.jar!/) to method com.sun.net.ssl.internal.ssl.Provider.isFIPS()
WARNING: Please consider reporting this to the maintainers of org.wildfly.extension.elytron.SSLDefinitions
WARNING: Use --illegal-access=warn to enable warnings of further illegal reflective access operations
WARNING: All illegal access operations will be denied in a future release
[0m20:23:02,429 INFO  [org.wildfly.security] (ServerService Thread Pool -- 29) ELY00001: WildFly Elytron version 1.15.11.Final-redhat-00002
[0m[0m20:23:03,322 INFO  [org.jboss.as.controller.management-deprecated] (ServerService Thread Pool -- 19) WFLYCTL0033: Extension 'security' is deprecated and may not be supported in future versions
[0m[0m20:23:04,134 INFO  [org.jboss.as.controller.management-deprecated] (Controller Boot Thread) WFLYCTL0028: Attribute 'security-realm' in the resource at address '/core-service=management/management-interface=http-interface' is deprecated, and may be removed in a future version. See the attribute description in the output of the read-resource-description operation to learn more about the deprecation.
[0m[0m20:23:04,228 INFO  [org.jboss.as.controller.management-deprecated] (ServerService Thread Pool -- 16) WFLYCTL0028: Attribute 'security-realm' in the resource at address '/subsystem=undertow/server=default-server/https-listener=https' is deprecated, and may be removed in a future version. See the attribute description in the output of the read-resource-description operation to learn more about the deprecation.
[0m[0m20:23:05,030 INFO  [org.jboss.as.repository] (ServerService Thread Pool -- 19) WFLYDR0001: Content added at location /opt/jboss/standalone/data/content/0c/0536d3145727ca694278af96a92503d7fc2ed6/content
[0m[0m20:23:05,141 INFO  [org.jboss.as.server] (Controller Boot Thread) WFLYSRV0039: Creating http management service using socket-binding (management-http)
[0m[0m20:23:05,237 INFO  [org.xnio] (MSC service thread 1-1) XNIO version 3.8.6.Final-redhat-00001
[0m[0m20:23:05,242 INFO  [org.xnio.nio] (MSC service thread 1-1) XNIO NIO Implementation Version 3.8.6.Final-redhat-00001
[0m[0m20:23:05,344 INFO  [org.jboss.remoting] (MSC service thread 1-2) JBoss Remoting version 5.0.23.SP1-redhat-00001
[0m[0m20:23:05,432 INFO  [org.wildfly.extension.io] (ServerService Thread Pool -- 52) WFLYIO001: Worker 'default' has auto-configured to 64 IO threads with 512 max task threads based on your 32 available processors
[0m[33m20:23:05,434 WARN  [org.jboss.as.txn] (ServerService Thread Pool -- 70) WFLYTX0013: The node-identifier attribute on the /subsystem=transactions is set to the default value. This is a danger for environments running multiple servers. Please make sure the attribute value is unique.
[0m[0m20:23:05,439 INFO  [org.wildfly.extension.health] (ServerService Thread Pool -- 50) WFLYHEALTH0001: Activating Base Health Subsystem
[0m[0m20:23:05,441 INFO  [org.jboss.as.jsf] (ServerService Thread Pool -- 58) WFLYJSF0007: Activated the following Jakarta Server Faces Implementations: [main]
[0m[0m20:23:05,442 INFO  [org.jboss.as.jaxrs] (ServerService Thread Pool -- 53) WFLYRS0016: RESTEasy version 3.15.3.Final-redhat-00001
[0m[0m20:23:05,446 INFO  [org.jboss.as.security] (ServerService Thread Pool -- 68) WFLYSEC0002: Activating Security Subsystem
[0m[0m20:23:05,520 INFO  [org.jboss.as.security] (MSC service thread 1-5) WFLYSEC0001: Current PicketBox version=5.0.3.Final-redhat-00008
[0m[0m20:23:05,528 INFO  [org.jboss.as.clustering.infinispan] (ServerService Thread Pool -- 51) WFLYCLINF0001: Activating Infinispan subsystem.
[0m[0m20:23:05,530 INFO  [org.jboss.as.webservices] (ServerService Thread Pool -- 72) WFLYWS0002: Activating WebServices Extension
[0m[0m20:23:05,534 INFO  [org.jboss.as.naming] (ServerService Thread Pool -- 62) WFLYNAM0001: Activating Naming Subsystem
[0m[0m20:23:05,637 INFO  [org.jboss.as.connector] (MSC service thread 1-6) WFLYJCA0009: Starting Jakarta Connectors Subsystem (WildFly/IronJacamar 1.5.3.Final-redhat-00001)
[0m[0m20:23:05,824 INFO  [org.wildfly.extension.metrics] (ServerService Thread Pool -- 61) WFLYMETRICS0001: Activating Base Metrics Subsystem
[0m[0m20:23:06,021 INFO  [org.jboss.as.connector.subsystems.datasources] (ServerService Thread Pool -- 42) WFLYJCA0005: Deploying non-JDBC-compliant driver class org.postgresql.Driver (version 42.2)
[0m[0m20:23:06,033 INFO  [org.wildfly.extension.undertow] (MSC service thread 1-2) WFLYUT0003: Undertow 2.2.16.Final-redhat-00001 starting
[0m[0m20:23:06,131 INFO  [org.jboss.as.connector.deployers.jdbc] (MSC service thread 1-2) WFLYJCA0018: Started Driver service with driver-name = postgresql
[0m[0m20:23:06,145 INFO  [org.jboss.as.connector.subsystems.datasources] (ServerService Thread Pool -- 42) WFLYJCA0004: Deploying JDBC-compliant driver class org.h2.Driver (version 1.4)
[0m[0m20:23:06,221 INFO  [org.jboss.as.naming] (MSC service thread 1-2) WFLYNAM0003: Starting Naming Service
[0m[0m20:23:06,223 INFO  [org.jboss.as.mail.extension] (MSC service thread 1-6) WFLYMAIL0001: Bound mail session [java:jboss/mail/Default]
[0m[0m20:23:06,225 INFO  [org.jboss.as.connector.deployers.jdbc] (MSC service thread 1-2) WFLYJCA0018: Started Driver service with driver-name = h2
[0m[33m20:23:07,225 WARN  [org.wildfly.extension.elytron] (MSC service thread 1-1) WFLYELY00023: KeyStore file '/opt/jboss/standalone/configuration/application.keystore' does not exist. Used blank.
[0m[0m20:23:07,327 INFO  [org.wildfly.extension.undertow] (ServerService Thread Pool -- 71) WFLYUT0014: Creating file handler for path '/opt/jboss/welcome-content' with options [directory-listing: 'false', follow-symlink: 'false', case-sensitive: 'true', safe-symlink-paths: '[]']
[0m[0m20:23:07,424 INFO  [org.jboss.as.ejb3] (MSC service thread 1-7) WFLYEJB0481: Strict pool slsb-strict-max-pool is using a max instance size of 512 (per class), which is derived from thread worker pool sizing.
[0m[0m20:23:07,424 INFO  [org.jboss.as.ejb3] (MSC service thread 1-2) WFLYEJB0482: Strict pool mdb-strict-max-pool is using a max instance size of 128 (per class), which is derived from the number of CPUs on this host.
[0m[33m20:23:07,522 WARN  [org.wildfly.extension.elytron] (MSC service thread 1-2) WFLYELY01084: KeyStore /opt/jboss/standalone/configuration/application.keystore not found, it will be auto generated on first use with a self-signed certificate for host localhost
[0m[0m20:23:07,921 INFO  [org.wildfly.extension.undertow] (MSC service thread 1-5) WFLYUT0012: Started server default-server.
[0m[0m20:23:07,921 INFO  [org.wildfly.extension.undertow] (MSC service thread 1-5) Queuing requests.
[0m[0m20:23:07,923 INFO  [org.wildfly.extension.undertow] (MSC service thread 1-5) WFLYUT0018: Host default-host starting
[0m[0m20:23:08,226 INFO  [org.wildfly.extension.undertow] (MSC service thread 1-7) WFLYUT0006: Undertow HTTP listener default listening on 0.0.0.0:8080
[0m[0m20:23:08,226 INFO  [org.wildfly.extension.undertow] (MSC service thread 1-4) WFLYUT0006: Undertow AJP listener ajp listening on 0.0.0.0:8009
[0m[0m20:23:08,426 INFO  [org.jboss.as.connector.subsystems.datasources] (MSC service thread 1-7) WFLYJCA0098: Bound non-transactional data source: java:jboss/datasources/siico-tch-ds
[0m[0m20:23:08,928 INFO  [org.jboss.as.ejb3] (MSC service thread 1-2) WFLYEJB0493: Jakarta Enterprise Beans subsystem suspension complete
[0m[0m20:23:09,026 INFO  [org.jboss.as.connector.subsystems.datasources] (MSC service thread 1-5) WFLYJCA0001: Bound data source [java:jboss/datasources/ExampleDS]
[0m[0m20:23:09,026 INFO  [org.jboss.as.connector.subsystems.datasources] (MSC service thread 1-4) WFLYJCA0001: Bound data source [java:jboss/datasources/sitch-ds]
[0m[0m20:23:09,229 INFO  [org.jboss.as.patching] (MSC service thread 1-4) WFLYPAT0050: JBoss EAP cumulative patch ID is: jboss-eap-7.4.4.CP, one-off patches include: none
[0m[33m20:23:09,239 WARN  [org.jboss.as.domain.management.security] (MSC service thread 1-3) WFLYDM0111: Keystore /opt/jboss/standalone/configuration/application.keystore not found, it will be auto generated on first use with a self signed certificate for host localhost
[0m[0m20:23:09,242 INFO  [org.jboss.as.server.deployment.scanner] (MSC service thread 1-2) WFLYDS0013: Started FileSystemDeploymentService for directory /opt/jboss/standalone/deployments
[0m[0m20:23:09,341 INFO  [org.jboss.as.server.deployment] (MSC service thread 1-7) WFLYSRV0027: Starting deployment of "sitch-jsf-backend.war" (runtime-name: "sitch-jsf-backend.war")
[0m[0m20:23:09,436 INFO  [org.wildfly.extension.undertow] (MSC service thread 1-5) WFLYUT0006: Undertow HTTPS listener https listening on 0.0.0.0:8443
[0m[0m20:23:09,832 INFO  [org.jboss.ws.common.management] (MSC service thread 1-3) JBWS022052: Starting JBossWS 5.4.4.Final-redhat-00001 (Apache CXF 3.3.12.redhat-00001) 
[0m[33m20:23:19,781 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-4) WFLYSRV0059: Class Path entry commons-logging.jar in /content/sitch-jsf-backend.war/WEB-INF/lib/mockejb-0.6-beta2.jar  does not point to a valid jar for a Class-Path reference.
[0m[0m20:23:21,237 INFO  [org.jboss.as.jpa] (MSC service thread 1-3) WFLYJPA0002: Read persistence.xml for sitchPersistUnit
[0m[0m20:23:21,237 INFO  [org.jboss.as.jpa] (MSC service thread 1-3) WFLYJPA0002: Read persistence.xml for SiicoPersistUnit
[0m[0m20:23:22,539 INFO  [org.jipijapa] (MSC service thread 1-4) JIPIORMV53020253: Second level cache enabled for sitch-jsf-backend.war#SiicoPersistUnit
[0m[0m20:23:22,620 INFO  [org.jipijapa] (MSC service thread 1-4) JIPIORMV53020253: Second level cache enabled for sitch-jsf-backend.war#sitchPersistUnit
[0m[0m20:23:23,931 INFO  [org.jboss.keycloak] (MSC service thread 1-2) Keycloak subsystem override for deployment sitch-jsf-backend.war
[0m[0m20:23:23,932 INFO  [org.jboss.weld.deployer] (MSC service thread 1-2) WFLYWELD0003: Processing weld deployment sitch-jsf-backend.war
[0m[0m20:23:23,939 INFO  [org.infinispan.CONTAINER] (ServerService Thread Pool -- 75) ISPN000128: Infinispan version: Infinispan 'Corona Extra' 11.0.15.Final-redhat-00001
[0m[0m20:23:24,228 INFO  [org.jboss.as.jpa] (ServerService Thread Pool -- 75) WFLYJPA0010: Starting Persistence Unit (phase 1 of 2) Service 'sitch-jsf-backend.war#SiicoPersistUnit'
[0m[0m20:23:24,228 INFO  [org.jboss.as.jpa] (ServerService Thread Pool -- 76) WFLYJPA0010: Starting Persistence Unit (phase 1 of 2) Service 'sitch-jsf-backend.war#sitchPersistUnit'
[0m[0m20:23:24,732 INFO  [org.hibernate.validator.internal.util.Version] (MSC service thread 1-2) HV000001: Hibernate Validator 6.0.22.Final-redhat-00002
[0m[0m20:23:24,839 INFO  [org.hibernate.Version] (ServerService Thread Pool -- 75) HHH000412: Hibernate Core {5.3.25.Final-redhat-00002}
[0m[0m20:23:24,840 INFO  [org.hibernate.cfg.Environment] (ServerService Thread Pool -- 75) HHH000206: hibernate.properties not found
[0m[0m20:23:25,326 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'CorrentistaDao' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:

	java:global/sitch-jsf-backend/CorrentistaDao!br.gov.caixa.sitch.dao.CorrentistaDao
	java:app/sitch-jsf-backend/CorrentistaDao!br.gov.caixa.sitch.dao.CorrentistaDao
	java:module/CorrentistaDao!br.gov.caixa.sitch.dao.CorrentistaDao
	java:global/sitch-jsf-backend/CorrentistaDao
	java:app/sitch-jsf-backend/CorrentistaDao
	java:module/CorrentistaDao

[0m[0m20:23:25,326 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'HistoricoSituacaoDao' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:

	java:global/sitch-jsf-backend/HistoricoSituacaoDao!br.gov.caixa.sitch.dao.HistoricoSituacaoDao
	java:app/sitch-jsf-backend/HistoricoSituacaoDao!br.gov.caixa.sitch.dao.HistoricoSituacaoDao
	java:module/HistoricoSituacaoDao!br.gov.caixa.sitch.dao.HistoricoSituacaoDao
	java:global/sitch-jsf-backend/HistoricoSituacaoDao
	java:app/sitch-jsf-backend/HistoricoSituacaoDao
	java:module/HistoricoSituacaoDao

[0m[0m20:23:25,326 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'HistoricoCorrentistaDao' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:

	java:global/sitch-jsf-backend/HistoricoCorrentistaDao!br.gov.caixa.sitch.dao.HistoricoCorrentistaDao
	java:app/sitch-jsf-backend/HistoricoCorrentistaDao!br.gov.caixa.sitch.dao.HistoricoCorrentistaDao
	java:module/HistoricoCorrentistaDao!br.gov.caixa.sitch.dao.HistoricoCorrentistaDao
	java:global/sitch-jsf-backend/HistoricoCorrentistaDao
	java:app/sitch-jsf-backend/HistoricoCorrentistaDao
	java:module/HistoricoCorrentistaDao

[0m[0m20:23:25,326 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'UnidadesSrDao' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:

	java:global/sitch-jsf-backend/UnidadesSrDao!br.gov.caixa.siico.dao.UnidadesSrDao
	java:app/sitch-jsf-backend/UnidadesSrDao!br.gov.caixa.siico.dao.UnidadesSrDao
	java:module/UnidadesSrDao!br.gov.caixa.siico.dao.UnidadesSrDao
	java:global/sitch-jsf-backend/UnidadesSrDao
	java:app/sitch-jsf-backend/UnidadesSrDao
	java:module/UnidadesSrDao

[0m[0m20:23:25,326 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'UnidadesSiicoDao' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:

	java:global/sitch-jsf-backend/UnidadesSiicoDao!br.gov.caixa.siico.dao.UnidadesSiicoDao
	java:app/sitch-jsf-backend/UnidadesSiicoDao!br.gov.caixa.siico.dao.UnidadesSiicoDao
	java:module/UnidadesSiicoDao!br.gov.caixa.siico.dao.UnidadesSiicoDao
	java:global/sitch-jsf-backend/UnidadesSiicoDao
	java:app/sitch-jsf-backend/UnidadesSiicoDao
	java:module/UnidadesSiicoDao

[0m[0m20:23:25,326 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'LancamentoContabilDao' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:

	java:global/sitch-jsf-backend/LancamentoContabilDao!br.gov.caixa.sitch.dao.LancamentoContabilDao
	java:app/sitch-jsf-backend/LancamentoContabilDao!br.gov.caixa.sitch.dao.LancamentoContabilDao
	java:module/LancamentoContabilDao!br.gov.caixa.sitch.dao.LancamentoContabilDao
	java:global/sitch-jsf-backend/LancamentoContabilDao
	java:app/sitch-jsf-backend/LancamentoContabilDao
	java:module/LancamentoContabilDao

[0m[0m20:23:25,326 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'ProtocoloDao' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:

	java:global/sitch-jsf-backend/ProtocoloDao!br.gov.caixa.sitch.dao.ProtocoloDao
	java:app/sitch-jsf-backend/ProtocoloDao!br.gov.caixa.sitch.dao.ProtocoloDao
	java:module/ProtocoloDao!br.gov.caixa.sitch.dao.ProtocoloDao
	java:global/sitch-jsf-backend/ProtocoloDao
	java:app/sitch-jsf-backend/ProtocoloDao
	java:module/ProtocoloDao

[0m[0m20:23:25,326 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'CargaChequeRotina' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:

	java:global/sitch-jsf-backend/CargaChequeRotina!br.gov.caixa.sitch.rotina.CargaChequeRotina
	java:app/sitch-jsf-backend/CargaChequeRotina!br.gov.caixa.sitch.rotina.CargaChequeRotina
	java:module/CargaChequeRotina!br.gov.caixa.sitch.rotina.CargaChequeRotina
	java:global/sitch-jsf-backend/CargaChequeRotina
	java:app/sitch-jsf-backend/CargaChequeRotina
	java:module/CargaChequeRotina

[0m[0m20:23:25,327 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'ChequeDao' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:

	java:global/sitch-jsf-backend/ChequeDao!br.gov.caixa.sitch.dao.ChequeDao
	java:app/sitch-jsf-backend/ChequeDao!br.gov.caixa.sitch.dao.ChequeDao
	java:module/ChequeDao!br.gov.caixa.sitch.dao.ChequeDao
	java:global/sitch-jsf-backend/ChequeDao
	java:app/sitch-jsf-backend/ChequeDao
	java:module/ChequeDao

[0m[0m20:23:25,327 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'ChequeBean' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:

	java:global/sitch-jsf-backend/ChequeBean!br.gov.caixa.sitch.bean.ChequeBean
	java:app/sitch-jsf-backend/ChequeBean!br.gov.caixa.sitch.bean.ChequeBean
	java:module/ChequeBean!br.gov.caixa.sitch.bean.ChequeBean
	java:global/sitch-jsf-backend/ChequeBean
	java:app/sitch-jsf-backend/ChequeBean
	java:module/ChequeBean

[0m[0m20:23:25,327 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'LogImportacaoDao' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:

	java:global/sitch-jsf-backend/LogImportacaoDao!br.gov.caixa.sitch.dao.LogImportacaoDao
	java:app/sitch-jsf-backend/LogImportacaoDao!br.gov.caixa.sitch.dao.LogImportacaoDao
	java:module/LogImportacaoDao!br.gov.caixa.sitch.dao.LogImportacaoDao
	java:global/sitch-jsf-backend/LogImportacaoDao
	java:app/sitch-jsf-backend/LogImportacaoDao
	java:module/LogImportacaoDao

[0m[0m20:23:25,327 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'UnidadesVinculadasBean' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:

	java:global/sitch-jsf-backend/UnidadesVinculadasBean!br.gov.caixa.siico.bean.UnidadesVinculadasBean
	java:app/sitch-jsf-backend/UnidadesVinculadasBean!br.gov.caixa.siico.bean.UnidadesVinculadasBean
	java:module/UnidadesVinculadasBean!br.gov.caixa.siico.bean.UnidadesVinculadasBean
	java:global/sitch-jsf-backend/UnidadesVinculadasBean
	java:app/sitch-jsf-backend/UnidadesVinculadasBean
	java:module/UnidadesVinculadasBean

[0m[0m20:23:25,327 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'MensagemGestorBean' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:

	java:global/sitch-jsf-backend/MensagemGestorBean!br.gov.caixa.sitch.bean.MensagemGestorBean
	java:app/sitch-jsf-backend/MensagemGestorBean!br.gov.caixa.sitch.bean.MensagemGestorBean
	java:module/MensagemGestorBean!br.gov.caixa.sitch.bean.MensagemGestorBean
	java:global/sitch-jsf-backend/MensagemGestorBean
	java:app/sitch-jsf-backend/MensagemGestorBean
	java:module/MensagemGestorBean

[0m[0m20:23:25,327 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'EnviarLancamentoContabilSinafBean' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:

	java:global/sitch-jsf-backend/EnviarLancamentoContabilSinafBean!br.gov.caixa.sitch.bean.EnviarLancamentoContabilSinafBean
	java:app/sitch-jsf-backend/EnviarLancamentoContabilSinafBean!br.gov.caixa.sitch.bean.EnviarLancamentoContabilSinafBean
	java:module/EnviarLancamentoContabilSinafBean!br.gov.caixa.sitch.bean.EnviarLancamentoContabilSinafBean
	java:global/sitch-jsf-backend/EnviarLancamentoContabilSinafBean
	java:app/sitch-jsf-backend/EnviarLancamentoContabilSinafBean
	java:module/EnviarLancamentoContabilSinafBean

[0m[0m20:23:25,327 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'ContabilizacaoAutomaticaBean' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:

	java:global/sitch-jsf-backend/ContabilizacaoAutomaticaBean!br.gov.caixa.sitch.bean.ContabilizacaoAutomaticaBean
	java:app/sitch-jsf-backend/ContabilizacaoAutomaticaBean!br.gov.caixa.sitch.bean.ContabilizacaoAutomaticaBean
	java:module/ContabilizacaoAutomaticaBean!br.gov.caixa.sitch.bean.ContabilizacaoAutomaticaBean
	java:global/sitch-jsf-backend/ContabilizacaoAutomaticaBean
	java:app/sitch-jsf-backend/ContabilizacaoAutomaticaBean
	java:module/ContabilizacaoAutomaticaBean

[0m[0m20:23:25,327 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'RotinaLimpezaCheques' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:

	java:global/sitch-jsf-backend/RotinaLimpezaCheques!br.gov.caixa.sitch.rotina.RotinaLimpezaCheques
	java:app/sitch-jsf-backend/RotinaLimpezaCheques!br.gov.caixa.sitch.rotina.RotinaLimpezaCheques
	java:module/RotinaLimpezaCheques!br.gov.caixa.sitch.rotina.RotinaLimpezaCheques
	java:global/sitch-jsf-backend/RotinaLimpezaCheques
	java:app/sitch-jsf-backend/RotinaLimpezaCheques
	java:module/RotinaLimpezaCheques

[0m[0m20:23:25,327 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'CargaChequeFTPRotina' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:

	java:global/sitch-jsf-backend/CargaChequeFTPRotina!br.gov.caixa.sitch.rotina.CargaChequeFTPRotina
	java:app/sitch-jsf-backend/CargaChequeFTPRotina!br.gov.caixa.sitch.rotina.CargaChequeFTPRotina
	java:module/CargaChequeFTPRotina!br.gov.caixa.sitch.rotina.CargaChequeFTPRotina
	java:global/sitch-jsf-backend/CargaChequeFTPRotina
	java:app/sitch-jsf-backend/CargaChequeFTPRotina
	java:module/CargaChequeFTPRotina

[0m[0m20:23:25,327 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'SaldoVisaoContabilDAO' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:

	java:global/sitch-jsf-backend/SaldoVisaoContabilDAO!br.gov.caixa.sitch.dao.SaldoVisaoContabilDAO
	java:app/sitch-jsf-backend/SaldoVisaoContabilDAO!br.gov.caixa.sitch.dao.SaldoVisaoContabilDAO
	java:module/SaldoVisaoContabilDAO!br.gov.caixa.sitch.dao.SaldoVisaoContabilDAO
	java:global/sitch-jsf-backend/SaldoVisaoContabilDAO
	java:app/sitch-jsf-backend/SaldoVisaoContabilDAO
	java:module/SaldoVisaoContabilDAO

[0m[0m20:23:25,327 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'ContaClienteDAO' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:

	java:global/sitch-jsf-backend/ContaClienteDAO!br.gov.caixa.sitch.dao.ContaClienteDAO
	java:app/sitch-jsf-backend/ContaClienteDAO!br.gov.caixa.sitch.dao.ContaClienteDAO
	java:module/ContaClienteDAO!br.gov.caixa.sitch.dao.ContaClienteDAO
	java:global/sitch-jsf-backend/ContaClienteDAO
	java:app/sitch-jsf-backend/ContaClienteDAO
	java:module/ContaClienteDAO

[0m[0m20:23:25,327 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'DetalheDleDao' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:

	java:global/sitch-jsf-backend/DetalheDleDao!br.gov.caixa.sitch.dao.DetalheDleDao
	java:app/sitch-jsf-backend/DetalheDleDao!br.gov.caixa.sitch.dao.DetalheDleDao
	java:module/DetalheDleDao!br.gov.caixa.sitch.dao.DetalheDleDao
	java:global/sitch-jsf-backend/DetalheDleDao
	java:app/sitch-jsf-backend/DetalheDleDao
	java:module/DetalheDleDao

[0m[0m20:23:25,327 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'UnidadesDao' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:

	java:global/sitch-jsf-backend/UnidadesDao!br.gov.caixa.sitch.dao.UnidadesDao
	java:app/sitch-jsf-backend/UnidadesDao!br.gov.caixa.sitch.dao.UnidadesDao
	java:module/UnidadesDao!br.gov.caixa.sitch.dao.UnidadesDao
	java:global/sitch-jsf-backend/UnidadesDao
	java:app/sitch-jsf-backend/UnidadesDao
	java:module/UnidadesDao

[0m[0m20:23:25,327 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'SituacaoChequeDao' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:

	java:global/sitch-jsf-backend/SituacaoChequeDao!br.gov.caixa.sitch.dao.SituacaoChequeDao
	java:app/sitch-jsf-backend/SituacaoChequeDao!br.gov.caixa.sitch.dao.SituacaoChequeDao
	java:module/SituacaoChequeDao!br.gov.caixa.sitch.dao.SituacaoChequeDao
	java:global/sitch-jsf-backend/SituacaoChequeDao
	java:app/sitch-jsf-backend/SituacaoChequeDao
	java:module/SituacaoChequeDao

[0m[0m20:23:25,327 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'RotinaGeracaoArquivo' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:

	java:global/sitch-jsf-backend/RotinaGeracaoArquivo!br.gov.caixa.sitch.rotina.RotinaGeracaoArquivo
	java:app/sitch-jsf-backend/RotinaGeracaoArquivo!br.gov.caixa.sitch.rotina.RotinaGeracaoArquivo
	java:module/RotinaGeracaoArquivo!br.gov.caixa.sitch.rotina.RotinaGeracaoArquivo
	java:global/sitch-jsf-backend/RotinaGeracaoArquivo
	java:app/sitch-jsf-backend/RotinaGeracaoArquivo
	java:module/RotinaGeracaoArquivo

[0m[0m20:23:25,327 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'ContaMaloteDao' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:

	java:global/sitch-jsf-backend/ContaMaloteDao!br.gov.caixa.sitch.dao.ContaMaloteDao
	java:app/sitch-jsf-backend/ContaMaloteDao!br.gov.caixa.sitch.dao.ContaMaloteDao
	java:module/ContaMaloteDao!br.gov.caixa.sitch.dao.ContaMaloteDao
	java:global/sitch-jsf-backend/ContaMaloteDao
	java:app/sitch-jsf-backend/ContaMaloteDao
	java:module/ContaMaloteDao

[0m[0m20:23:25,327 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'CustodiaOutrosItensBean' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:

	java:global/sitch-jsf-backend/CustodiaOutrosItensBean!br.gov.caixa.sitch.bean.CustodiaOutrosItensBean
	java:app/sitch-jsf-backend/CustodiaOutrosItensBean!br.gov.caixa.sitch.bean.CustodiaOutrosItensBean
	java:module/CustodiaOutrosItensBean!br.gov.caixa.sitch.bean.CustodiaOutrosItensBean
	java:global/sitch-jsf-backend/CustodiaOutrosItensBean
	java:app/sitch-jsf-backend/CustodiaOutrosItensBean
	java:module/CustodiaOutrosItensBean

[0m[0m20:23:25,327 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'TipoItemCustodiaDAO' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:

	java:global/sitch-jsf-backend/TipoItemCustodiaDAO!br.gov.caixa.sitch.dao.TipoItemCustodiaDAO
	java:app/sitch-jsf-backend/TipoItemCustodiaDAO!br.gov.caixa.sitch.dao.TipoItemCustodiaDAO
	java:module/TipoItemCustodiaDAO!br.gov.caixa.sitch.dao.TipoItemCustodiaDAO
	java:global/sitch-jsf-backend/TipoItemCustodiaDAO
	java:app/sitch-jsf-backend/TipoItemCustodiaDAO
	java:module/TipoItemCustodiaDAO

[0m[0m20:23:25,327 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'MaloteEmpresaBean' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:

	java:global/sitch-jsf-backend/MaloteEmpresaBean!br.gov.caixa.sitch.bean.MaloteEmpresaBean
	java:app/sitch-jsf-backend/MaloteEmpresaBean!br.gov.caixa.sitch.bean.MaloteEmpresaBean
	java:module/MaloteEmpresaBean!br.gov.caixa.sitch.bean.MaloteEmpresaBean
	java:global/sitch-jsf-backend/MaloteEmpresaBean
	java:app/sitch-jsf-backend/MaloteEmpresaBean
	java:module/MaloteEmpresaBean

[0m[0m20:23:25,327 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'LogCapturaSICTBDao' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:

	java:global/sitch-jsf-backend/LogCapturaSICTBDao!br.gov.caixa.sitch.dao.LogCapturaSICTBDao
	java:app/sitch-jsf-backend/LogCapturaSICTBDao!br.gov.caixa.sitch.dao.LogCapturaSICTBDao
	java:module/LogCapturaSICTBDao!br.gov.caixa.sitch.dao.LogCapturaSICTBDao
	java:global/sitch-jsf-backend/LogCapturaSICTBDao
	java:app/sitch-jsf-backend/LogCapturaSICTBDao
	java:module/LogCapturaSICTBDao

[0m[0m20:23:25,327 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'MensagemGestorDao' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:

	java:global/sitch-jsf-backend/MensagemGestorDao!br.gov.caixa.sitch.dao.MensagemGestorDao
	java:app/sitch-jsf-backend/MensagemGestorDao!br.gov.caixa.sitch.dao.MensagemGestorDao
	java:module/MensagemGestorDao!br.gov.caixa.sitch.dao.MensagemGestorDao
	java:global/sitch-jsf-backend/MensagemGestorDao
	java:app/sitch-jsf-backend/MensagemGestorDao
	java:module/MensagemGestorDao

[0m[0m20:23:25,327 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'CorrelacaoContasDao' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:

	java:global/sitch-jsf-backend/CorrelacaoContasDao!br.gov.caixa.sitch.dao.CorrelacaoContasDao
	java:app/sitch-jsf-backend/CorrelacaoContasDao!br.gov.caixa.sitch.dao.CorrelacaoContasDao
	java:module/CorrelacaoContasDao!br.gov.caixa.sitch.dao.CorrelacaoContasDao
	java:global/sitch-jsf-backend/CorrelacaoContasDao
	java:app/sitch-jsf-backend/CorrelacaoContasDao
	java:module/CorrelacaoContasDao

[0m[0m20:23:25,328 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'EnviarLancamentoBean' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:

	java:global/sitch-jsf-backend/EnviarLancamentoBean!br.gov.caixa.sitch.bean.EnviarLancamentoBean
	java:app/sitch-jsf-backend/EnviarLancamentoBean!br.gov.caixa.sitch.bean.EnviarLancamentoBean
	java:module/EnviarLancamentoBean!br.gov.caixa.sitch.bean.EnviarLancamentoBean
	java:global/sitch-jsf-backend/EnviarLancamentoBean
	java:app/sitch-jsf-backend/EnviarLancamentoBean
	java:module/EnviarLancamentoBean

[0m[0m20:23:25,328 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'UnidadesVinculadasDao' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:

	java:global/sitch-jsf-backend/UnidadesVinculadasDao!br.gov.caixa.siico.dao.UnidadesVinculadasDao
	java:app/sitch-jsf-backend/UnidadesVinculadasDao!br.gov.caixa.siico.dao.UnidadesVinculadasDao
	java:module/UnidadesVinculadasDao!br.gov.caixa.siico.dao.UnidadesVinculadasDao
	java:global/sitch-jsf-backend/UnidadesVinculadasDao
	java:app/sitch-jsf-backend/UnidadesVinculadasDao
	java:module/UnidadesVinculadasDao

[0m[0m20:23:25,328 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'ArquivoRelatorioDEGBean' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:

	java:global/sitch-jsf-backend/ArquivoRelatorioDEGBean!br.gov.caixa.sitch.bean.ArquivoRelatorioDEGBean
	java:app/sitch-jsf-backend/ArquivoRelatorioDEGBean!br.gov.caixa.sitch.bean.ArquivoRelatorioDEGBean
	java:module/ArquivoRelatorioDEGBean!br.gov.caixa.sitch.bean.ArquivoRelatorioDEGBean
	java:global/sitch-jsf-backend/ArquivoRelatorioDEGBean
	java:app/sitch-jsf-backend/ArquivoRelatorioDEGBean
	java:module/ArquivoRelatorioDEGBean

[0m[0m20:23:25,328 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'TipoItemCustodiaTipoDleDAO' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:

	java:global/sitch-jsf-backend/TipoItemCustodiaTipoDleDAO!br.gov.caixa.sitch.dao.TipoItemCustodiaTipoDleDAO
	java:app/sitch-jsf-backend/TipoItemCustodiaTipoDleDAO!br.gov.caixa.sitch.dao.TipoItemCustodiaTipoDleDAO
	java:module/TipoItemCustodiaTipoDleDAO!br.gov.caixa.sitch.dao.TipoItemCustodiaTipoDleDAO
	java:global/sitch-jsf-backend/TipoItemCustodiaTipoDleDAO
	java:app/sitch-jsf-backend/TipoItemCustodiaTipoDleDAO
	java:module/TipoItemCustodiaTipoDleDAO

[0m[0m20:23:25,328 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'SaldoContabilBean' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:

	java:global/sitch-jsf-backend/SaldoContabilBean!br.gov.caixa.sitch.bean.SaldoContabilBean
	java:app/sitch-jsf-backend/SaldoContabilBean!br.gov.caixa.sitch.bean.SaldoContabilBean
	java:module/SaldoContabilBean!br.gov.caixa.sitch.bean.SaldoContabilBean
	java:global/sitch-jsf-backend/SaldoContabilBean
	java:app/sitch-jsf-backend/SaldoContabilBean
	java:module/SaldoContabilBean

[0m[0m20:23:25,328 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'DleBean' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:

	java:global/sitch-jsf-backend/DleBean!br.gov.caixa.sitch.bean.DleBean
	java:app/sitch-jsf-backend/DleBean!br.gov.caixa.sitch.bean.DleBean
	java:module/DleBean!br.gov.caixa.sitch.bean.DleBean
	java:global/sitch-jsf-backend/DleBean
	java:app/sitch-jsf-backend/DleBean
	java:module/DleBean

[0m[0m20:23:25,328 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'CapturaRelatorioBean' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:

	java:global/sitch-jsf-backend/CapturaRelatorioBean!br.gov.caixa.sitch.bean.CapturaRelatorioBean
	java:app/sitch-jsf-backend/CapturaRelatorioBean!br.gov.caixa.sitch.bean.CapturaRelatorioBean
	java:module/CapturaRelatorioBean!br.gov.caixa.sitch.bean.CapturaRelatorioBean
	java:global/sitch-jsf-backend/CapturaRelatorioBean
	java:app/sitch-jsf-backend/CapturaRelatorioBean
	java:module/CapturaRelatorioBean

[0m[0m20:23:25,328 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'HistoricoCorrentistaBean' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:

	java:global/sitch-jsf-backend/HistoricoCorrentistaBean!br.gov.caixa.sitch.bean.HistoricoCorrentistaBean
	java:app/sitch-jsf-backend/HistoricoCorrentistaBean!br.gov.caixa.sitch.bean.HistoricoCorrentistaBean
	java:module/HistoricoCorrentistaBean!br.gov.caixa.sitch.bean.HistoricoCorrentistaBean
	java:global/sitch-jsf-backend/HistoricoCorrentistaBean
	java:app/sitch-jsf-backend/HistoricoCorrentistaBean
	java:module/HistoricoCorrentistaBean

[0m[0m20:23:25,328 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'ConsultaSibarBean' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:

	java:global/sitch-jsf-backend/ConsultaSibarBean!br.gov.caixa.sitch.bean.ConsultaSibarBean
	java:app/sitch-jsf-backend/ConsultaSibarBean!br.gov.caixa.sitch.bean.ConsultaSibarBean
	java:module/ConsultaSibarBean!br.gov.caixa.sitch.bean.ConsultaSibarBean
	java:global/sitch-jsf-backend/ConsultaSibarBean
	java:app/sitch-jsf-backend/ConsultaSibarBean
	java:module/ConsultaSibarBean

[0m[0m20:23:25,328 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'TotalizadorDiaDao' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:

	java:global/sitch-jsf-backend/TotalizadorDiaDao!br.gov.caixa.sitch.dao.TotalizadorDiaDao
	java:app/sitch-jsf-backend/TotalizadorDiaDao!br.gov.caixa.sitch.dao.TotalizadorDiaDao
	java:module/TotalizadorDiaDao!br.gov.caixa.sitch.dao.TotalizadorDiaDao
	java:global/sitch-jsf-backend/TotalizadorDiaDao
	java:app/sitch-jsf-backend/TotalizadorDiaDao
	java:module/TotalizadorDiaDao

[0m[0m20:23:25,328 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'ImportarChequeBean' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:

	java:global/sitch-jsf-backend/ImportarChequeBean!br.gov.caixa.sitch.bean.ImportarChequeBean
	java:app/sitch-jsf-backend/ImportarChequeBean!br.gov.caixa.sitch.bean.ImportarChequeBean
	java:module/ImportarChequeBean!br.gov.caixa.sitch.bean.ImportarChequeBean
	java:global/sitch-jsf-backend/ImportarChequeBean
	java:app/sitch-jsf-backend/ImportarChequeBean
	java:module/ImportarChequeBean

[0m[0m20:23:25,328 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'LogImportacaoBean' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:

	java:global/sitch-jsf-backend/LogImportacaoBean!br.gov.caixa.sitch.bean.LogImportacaoBean
	java:app/sitch-jsf-backend/LogImportacaoBean!br.gov.caixa.sitch.bean.LogImportacaoBean
	java:module/LogImportacaoBean!br.gov.caixa.sitch.bean.LogImportacaoBean
	java:global/sitch-jsf-backend/LogImportacaoBean
	java:app/sitch-jsf-backend/LogImportacaoBean
	java:module/LogImportacaoBean

[0m[0m20:23:25,328 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'SaldoContabilDao' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:

	java:global/sitch-jsf-backend/SaldoContabilDao!br.gov.caixa.sitch.dao.SaldoContabilDao
	java:app/sitch-jsf-backend/SaldoContabilDao!br.gov.caixa.sitch.dao.SaldoContabilDao
	java:module/SaldoContabilDao!br.gov.caixa.sitch.dao.SaldoContabilDao
	java:global/sitch-jsf-backend/SaldoContabilDao
	java:app/sitch-jsf-backend/SaldoContabilDao
	java:module/SaldoContabilDao

[0m[0m20:23:25,328 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'AgenciaChequeDAO' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:

	java:global/sitch-jsf-backend/AgenciaChequeDAO!br.gov.caixa.sitch.dao.AgenciaChequeDAO
	java:app/sitch-jsf-backend/AgenciaChequeDAO!br.gov.caixa.sitch.dao.AgenciaChequeDAO
	java:module/AgenciaChequeDAO!br.gov.caixa.sitch.dao.AgenciaChequeDAO
	java:global/sitch-jsf-backend/AgenciaChequeDAO
	java:app/sitch-jsf-backend/AgenciaChequeDAO
	java:module/AgenciaChequeDAO

[0m[0m20:23:25,328 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'TipoDleDAO' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:

	java:global/sitch-jsf-backend/TipoDleDAO!br.gov.caixa.sitch.dao.TipoDleDAO
	java:app/sitch-jsf-backend/TipoDleDAO!br.gov.caixa.sitch.dao.TipoDleDAO
	java:module/TipoDleDAO!br.gov.caixa.sitch.dao.TipoDleDAO
	java:global/sitch-jsf-backend/TipoDleDAO
	java:app/sitch-jsf-backend/TipoDleDAO
	java:module/TipoDleDAO

[0m[0m20:23:25,328 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'UnidadesSrBean' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:

	java:global/sitch-jsf-backend/UnidadesSrBean!br.gov.caixa.siico.bean.UnidadesSrBean
	java:app/sitch-jsf-backend/UnidadesSrBean!br.gov.caixa.siico.bean.UnidadesSrBean
	java:module/UnidadesSrBean!br.gov.caixa.siico.bean.UnidadesSrBean
	java:global/sitch-jsf-backend/UnidadesSrBean
	java:app/sitch-jsf-backend/UnidadesSrBean
	java:module/UnidadesSrBean

[0m[0m20:23:25,328 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'DetalheDleBean' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:

	java:global/sitch-jsf-backend/DetalheDleBean!br.gov.caixa.sitch.bean.DetalheDleBean
	java:app/sitch-jsf-backend/DetalheDleBean!br.gov.caixa.sitch.bean.DetalheDleBean
	java:module/DetalheDleBean!br.gov.caixa.sitch.bean.DetalheDleBean
	java:global/sitch-jsf-backend/DetalheDleBean
	java:app/sitch-jsf-backend/DetalheDleBean
	java:module/DetalheDleBean

[0m[0m20:23:25,328 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'OperacaoEventoDao' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:

	java:global/sitch-jsf-backend/OperacaoEventoDao!br.gov.caixa.sitch.dao.OperacaoEventoDao
	java:app/sitch-jsf-backend/OperacaoEventoDao!br.gov.caixa.sitch.dao.OperacaoEventoDao
	java:module/OperacaoEventoDao!br.gov.caixa.sitch.dao.OperacaoEventoDao
	java:global/sitch-jsf-backend/OperacaoEventoDao
	java:app/sitch-jsf-backend/OperacaoEventoDao
	java:module/OperacaoEventoDao

[0m[0m20:23:25,328 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'SaldoVisaoOperacionalDAO' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:

	java:global/sitch-jsf-backend/SaldoVisaoOperacionalDAO!br.gov.caixa.sitch.dao.SaldoVisaoOperacionalDAO
	java:app/sitch-jsf-backend/SaldoVisaoOperacionalDAO!br.gov.caixa.sitch.dao.SaldoVisaoOperacionalDAO
	java:module/SaldoVisaoOperacionalDAO!br.gov.caixa.sitch.dao.SaldoVisaoOperacionalDAO
	java:global/sitch-jsf-backend/SaldoVisaoOperacionalDAO
	java:app/sitch-jsf-backend/SaldoVisaoOperacionalDAO
	java:module/SaldoVisaoOperacionalDAO

[0m[0m20:23:25,328 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'MotivoBaixaDao' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:

	java:global/sitch-jsf-backend/MotivoBaixaDao!br.gov.caixa.sitch.dao.MotivoBaixaDao
	java:app/sitch-jsf-backend/MotivoBaixaDao!br.gov.caixa.sitch.dao.MotivoBaixaDao
	java:module/MotivoBaixaDao!br.gov.caixa.sitch.dao.MotivoBaixaDao
	java:global/sitch-jsf-backend/MotivoBaixaDao
	java:app/sitch-jsf-backend/MotivoBaixaDao
	java:module/MotivoBaixaDao

[0m[0m20:23:25,328 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'CategoriaItemDAO' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:

	java:global/sitch-jsf-backend/CategoriaItemDAO!br.gov.caixa.sitch.dao.CategoriaItemDAO
	java:app/sitch-jsf-backend/CategoriaItemDAO!br.gov.caixa.sitch.dao.CategoriaItemDAO
	java:module/CategoriaItemDAO!br.gov.caixa.sitch.dao.CategoriaItemDAO
	java:global/sitch-jsf-backend/CategoriaItemDAO
	java:app/sitch-jsf-backend/CategoriaItemDAO
	java:module/CategoriaItemDAO

[0m[0m20:23:25,328 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'TotalizadorDiaBean' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:

	java:global/sitch-jsf-backend/TotalizadorDiaBean!br.gov.caixa.sitch.bean.TotalizadorDiaBean
	java:app/sitch-jsf-backend/TotalizadorDiaBean!br.gov.caixa.sitch.bean.TotalizadorDiaBean
	java:module/TotalizadorDiaBean!br.gov.caixa.sitch.bean.TotalizadorDiaBean
	java:global/sitch-jsf-backend/TotalizadorDiaBean
	java:app/sitch-jsf-backend/TotalizadorDiaBean
	java:module/TotalizadorDiaBean

[0m[0m20:23:25,328 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'ProcessamentoImportacaoCCDBean' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:

	java:global/sitch-jsf-backend/ProcessamentoImportacaoCCDBean!br.gov.caixa.sitch.bean.ProcessamentoImportacaoCCDBean
	java:app/sitch-jsf-backend/ProcessamentoImportacaoCCDBean!br.gov.caixa.sitch.bean.ProcessamentoImportacaoCCDBean
	java:module/ProcessamentoImportacaoCCDBean!br.gov.caixa.sitch.bean.ProcessamentoImportacaoCCDBean
	java:global/sitch-jsf-backend/ProcessamentoImportacaoCCDBean
	java:app/sitch-jsf-backend/ProcessamentoImportacaoCCDBean
	java:module/ProcessamentoImportacaoCCDBean

[0m[0m20:23:25,328 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'ProtocoloBean' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:

	java:global/sitch-jsf-backend/ProtocoloBean!br.gov.caixa.sitch.bean.ProtocoloBean
	java:app/sitch-jsf-backend/ProtocoloBean!br.gov.caixa.sitch.bean.ProtocoloBean
	java:module/ProtocoloBean!br.gov.caixa.sitch.bean.ProtocoloBean
	java:global/sitch-jsf-backend/ProtocoloBean
	java:app/sitch-jsf-backend/ProtocoloBean
	java:module/ProtocoloBean

[0m[0m20:23:25,328 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'MaloteEmpresaDao' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:

	java:global/sitch-jsf-backend/MaloteEmpresaDao!br.gov.caixa.sitch.dao.MaloteEmpresaDao
	java:app/sitch-jsf-backend/MaloteEmpresaDao!br.gov.caixa.sitch.dao.MaloteEmpresaDao
	java:module/MaloteEmpresaDao!br.gov.caixa.sitch.dao.MaloteEmpresaDao
	java:global/sitch-jsf-backend/MaloteEmpresaDao
	java:app/sitch-jsf-backend/MaloteEmpresaDao
	java:module/MaloteEmpresaDao

[0m[0m20:23:25,328 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'OutrosItensCustodiaDao' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:

	java:global/sitch-jsf-backend/OutrosItensCustodiaDao!br.gov.caixa.sitch.dao.OutrosItensCustodiaDao
	java:app/sitch-jsf-backend/OutrosItensCustodiaDao!br.gov.caixa.sitch.dao.OutrosItensCustodiaDao
	java:module/OutrosItensCustodiaDao!br.gov.caixa.sitch.dao.OutrosItensCustodiaDao
	java:global/sitch-jsf-backend/OutrosItensCustodiaDao
	java:app/sitch-jsf-backend/OutrosItensCustodiaDao
	java:module/OutrosItensCustodiaDao

[0m[0m20:23:25,328 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'DleDao' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:

	java:global/sitch-jsf-backend/DleDao!br.gov.caixa.sitch.dao.DleDao
	java:app/sitch-jsf-backend/DleDao!br.gov.caixa.sitch.dao.DleDao
	java:module/DleDao!br.gov.caixa.sitch.dao.DleDao
	java:global/sitch-jsf-backend/DleDao
	java:app/sitch-jsf-backend/DleDao
	java:module/DleDao

[0m[0m20:23:25,328 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'SituacaoChequeBean' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:

	java:global/sitch-jsf-backend/SituacaoChequeBean!br.gov.caixa.sitch.bean.SituacaoChequeBean
	java:app/sitch-jsf-backend/SituacaoChequeBean!br.gov.caixa.sitch.bean.SituacaoChequeBean
	java:module/SituacaoChequeBean!br.gov.caixa.sitch.bean.SituacaoChequeBean
	java:global/sitch-jsf-backend/SituacaoChequeBean
	java:app/sitch-jsf-backend/SituacaoChequeBean
	java:module/SituacaoChequeBean

[0m[0m20:23:25,328 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'ImportarDadosCCDBean' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:

	java:global/sitch-jsf-backend/ImportarDadosCCDBean!br.gov.caixa.sitch.bean.ImportarDadosCCDBean
	java:app/sitch-jsf-backend/ImportarDadosCCDBean!br.gov.caixa.sitch.bean.ImportarDadosCCDBean
	java:module/ImportarDadosCCDBean!br.gov.caixa.sitch.bean.ImportarDadosCCDBean
	java:global/sitch-jsf-backend/ImportarDadosCCDBean
	java:app/sitch-jsf-backend/ImportarDadosCCDBean
	java:module/ImportarDadosCCDBean

[0m[0m20:23:25,328 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'CorrelacaoContasBean' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:

	java:global/sitch-jsf-backend/CorrelacaoContasBean!br.gov.caixa.sitch.bean.CorrelacaoContasBean
	java:app/sitch-jsf-backend/CorrelacaoContasBean!br.gov.caixa.sitch.bean.CorrelacaoContasBean
	java:module/CorrelacaoContasBean!br.gov.caixa.sitch.bean.CorrelacaoContasBean
	java:global/sitch-jsf-backend/CorrelacaoContasBean
	java:app/sitch-jsf-backend/CorrelacaoContasBean
	java:module/CorrelacaoContasBean

[0m[0m20:23:25,328 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'ImportarArquivoSICCPBean' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:

	java:global/sitch-jsf-backend/ImportarArquivoSICCPBean!br.gov.caixa.sitch.bean.ImportarArquivoSICCPBean
	java:app/sitch-jsf-backend/ImportarArquivoSICCPBean!br.gov.caixa.sitch.bean.ImportarArquivoSICCPBean
	java:module/ImportarArquivoSICCPBean!br.gov.caixa.sitch.bean.ImportarArquivoSICCPBean
	java:global/sitch-jsf-backend/ImportarArquivoSICCPBean
	java:app/sitch-jsf-backend/ImportarArquivoSICCPBean
	java:module/ImportarArquivoSICCPBean

[0m[0m20:23:25,328 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'MotivoDevolucaoDao' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:

	java:global/sitch-jsf-backend/MotivoDevolucaoDao!br.gov.caixa.sitch.dao.MotivoDevolucaoDao
	java:app/sitch-jsf-backend/MotivoDevolucaoDao!br.gov.caixa.sitch.dao.MotivoDevolucaoDao
	java:module/MotivoDevolucaoDao!br.gov.caixa.sitch.dao.MotivoDevolucaoDao
	java:global/sitch-jsf-backend/MotivoDevolucaoDao
	java:app/sitch-jsf-backend/MotivoDevolucaoDao
	java:module/MotivoDevolucaoDao

[0m[0m20:23:25,328 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'AgenciaEncaminhamentoChequeBean' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:

	java:global/sitch-jsf-backend/AgenciaEncaminhamentoChequeBean!br.gov.caixa.sitch.bean.AgenciaEncaminhamentoChequeBean
	java:app/sitch-jsf-backend/AgenciaEncaminhamentoChequeBean!br.gov.caixa.sitch.bean.AgenciaEncaminhamentoChequeBean
	java:module/AgenciaEncaminhamentoChequeBean!br.gov.caixa.sitch.bean.AgenciaEncaminhamentoChequeBean
	java:global/sitch-jsf-backend/AgenciaEncaminhamentoChequeBean
	java:app/sitch-jsf-backend/AgenciaEncaminhamentoChequeBean
	java:module/AgenciaEncaminhamentoChequeBean

[0m[0m20:23:25,328 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'ChequeBaixadoDao' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:

	java:global/sitch-jsf-backend/ChequeBaixadoDao!br.gov.caixa.sitch.dao.ChequeBaixadoDao
	java:app/sitch-jsf-backend/ChequeBaixadoDao!br.gov.caixa.sitch.dao.ChequeBaixadoDao
	java:module/ChequeBaixadoDao!br.gov.caixa.sitch.dao.ChequeBaixadoDao
	java:global/sitch-jsf-backend/ChequeBaixadoDao
	java:app/sitch-jsf-backend/ChequeBaixadoDao
	java:module/ChequeBaixadoDao

[0m[0m20:23:25,328 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: JNDI bindings for session bean named 'ParametrosOutroItensBean' in deployment unit 'deployment "sitch-jsf-backend.war"' are as follows:

	java:global/sitch-jsf-backend/ParametrosOutroItensBean!br.gov.caixa.sitch.bean.ParametrosOutroItensBean
	java:app/sitch-jsf-backend/ParametrosOutroItensBean!br.gov.caixa.sitch.bean.ParametrosOutroItensBean
	java:module/ParametrosOutroItensBean!br.gov.caixa.sitch.bean.ParametrosOutroItensBean
	java:global/sitch-jsf-backend/ParametrosOutroItensBean
	java:app/sitch-jsf-backend/ParametrosOutroItensBean
	java:module/ParametrosOutroItensBean

[0m[0m20:23:25,923 INFO  [org.hibernate.annotations.common.Version] (ServerService Thread Pool -- 76) HCANN000001: Hibernate Commons Annotations {5.0.5.Final-redhat-00002}
[0m[0m20:23:26,024 INFO  [org.infinispan.CONFIG] (MSC service thread 1-7) ISPN000152: Passivation configured without an eviction policy being selected. Only manually evicted entities will be passivated.
[0m[0m20:23:26,037 INFO  [org.infinispan.CONFIG] (MSC service thread 1-7) ISPN000152: Passivation configured without an eviction policy being selected. Only manually evicted entities will be passivated.
[0m[0m20:23:26,434 INFO  [org.infinispan.PERSISTENCE] (ServerService Thread Pool -- 78) ISPN000556: Starting user marshaller 'org.wildfly.clustering.infinispan.spi.marshalling.InfinispanProtoStreamMarshaller'
[0m[0m20:23:27,723 INFO  [org.jboss.as.clustering.infinispan] (ServerService Thread Pool -- 78) WFLYCLINF0002: Started http-remoting-connector cache from ejb container
[0m[33m20:23:28,230 WARN  [org.jboss.as.ejb3] (MSC service thread 1-6) WFLYEJB0131: Jakarta Enterprise Beans br.gov.caixa.sitch.bean.ProcessamentoImportacaoCCDBean should not have a final or static method (isError)
[0m[33m20:23:28,230 WARN  [org.jboss.as.ejb3] (MSC service thread 1-6) WFLYEJB0131: Jakarta Enterprise Beans br.gov.caixa.sitch.bean.ProcessamentoImportacaoCCDBean should not have a final or static method (isProcessando)
[0m[33m20:23:28,424 WARN  [org.jboss.as.ejb3] (MSC service thread 1-6) WFLYEJB0131: Jakarta Enterprise Beans br.gov.caixa.sitch.bean.SituacaoChequeBean should not have a final or static method (getSituacoesPendentesNaTrocaAEC)
[0m[33m20:23:28,424 WARN  [org.jboss.as.ejb3] (MSC service thread 1-6) WFLYEJB0131: Jakarta Enterprise Beans br.gov.caixa.sitch.bean.SituacaoChequeBean should not have a final or static method (getSituacoesTratadosNaTrocaAEC)
[0m[0m20:23:28,727 INFO  [org.jipijapa] (MSC service thread 1-6) JIPIORMV53020253: Second level cache enabled for sitch-jsf-backend.war#SiicoPersistUnit
[0m[0m20:23:28,836 INFO  [org.jipijapa] (MSC service thread 1-6) JIPIORMV53020253: Second level cache enabled for sitch-jsf-backend.war#sitchPersistUnit
[0m[0m20:23:29,742 INFO  [org.jboss.as.connector.deployers.jdbc] (MSC service thread 1-6) WFLYJCA0004: Deploying JDBC-compliant driver class net.ucanaccess.jdbc.UcanaccessDriver (version 0.0)
[0m[0m20:23:29,743 INFO  [org.jboss.as.connector.deployers.jdbc] (MSC service thread 1-6) WFLYJCA0004: Deploying JDBC-compliant driver class org.hsqldb.jdbc.JDBCDriver (version 2.3)
[0m[0m20:23:29,744 INFO  [org.jboss.as.connector.deployers.jdbc] (MSC service thread 1-6) WFLYJCA0005: Deploying non-JDBC-compliant driver class net.sourceforge.jtds.jdbc.Driver (version 1.3)
[0m[0m20:23:30,166 INFO  [org.jboss.weld.Version] (MSC service thread 1-6) WELD-000900: 3.1.6 (redhat)
[0m[0m20:23:30,379 INFO  [org.jboss.as.connector.deployers.jdbc] (MSC service thread 1-3) WFLYJCA0018: Started Driver service with driver-name = sitch-jsf-backend.war_net.ucanaccess.jdbc.UcanaccessDriver_0_0
[0m[0m20:23:30,379 INFO  [org.jboss.as.connector.deployers.jdbc] (MSC service thread 1-1) WFLYJCA0018: Started Driver service with driver-name = sitch-jsf-backend.war
[0m[0m20:23:30,378 INFO  [org.jboss.as.connector.deployers.jdbc] (MSC service thread 1-8) WFLYJCA0018: Started Driver service with driver-name = sitch-jsf-backend.war_net.sourceforge.jtds.jdbc.Driver_1_3
[0m[0m20:23:30,420 INFO  [org.jboss.as.connector.deployers.jdbc] (MSC service thread 1-1) WFLYJCA0018: Started Driver service with driver-name = sitch-jsf-backend.war_org.hsqldb.jdbc.JDBCDriver_2_3
[0m[0m20:23:30,947 INFO  [org.jboss.as.jpa] (ServerService Thread Pool -- 75) WFLYJPA0010: Starting Persistence Unit (phase 2 of 2) Service 'sitch-jsf-backend.war#SiicoPersistUnit'
[0m[0m20:23:30,947 INFO  [org.jboss.as.jpa] (ServerService Thread Pool -- 76) WFLYJPA0010: Starting Persistence Unit (phase 2 of 2) Service 'sitch-jsf-backend.war#sitchPersistUnit'
[0m[0m20:23:31,442 INFO  [org.hibernate.dialect.Dialect] (ServerService Thread Pool -- 76) HHH000400: Using dialect: org.hibernate.dialect.PostgreSQLDialect
[0m[0m20:23:31,442 INFO  [org.hibernate.dialect.Dialect] (ServerService Thread Pool -- 75) HHH000400: Using dialect: org.hibernate.dialect.PostgreSQLDialect
[0m[0m20:23:31,634 INFO  [org.hibernate.engine.jdbc.env.internal.LobCreatorBuilderImpl] (ServerService Thread Pool -- 75) HHH000424: Disabling contextual LOB creation as createClob() method threw error : java.lang.reflect.InvocationTargetException
[0m[0m20:23:31,634 INFO  [org.hibernate.engine.jdbc.env.internal.LobCreatorBuilderImpl] (ServerService Thread Pool -- 76) HHH000424: Disabling contextual LOB creation as createClob() method threw error : java.lang.reflect.InvocationTargetException
[0m[0m20:23:31,639 INFO  [org.hibernate.type.BasicTypeRegistry] (ServerService Thread Pool -- 76) HHH000270: Type registration [java.util.UUID] overrides previous : org.hibernate.type.UUIDBinaryType@7c955672
[0m[0m20:23:31,639 INFO  [org.hibernate.type.BasicTypeRegistry] (ServerService Thread Pool -- 75) HHH000270: Type registration [java.util.UUID] overrides previous : org.hibernate.type.UUIDBinaryType@7c955672
[0m[0m20:23:31,725 INFO  [org.hibernate.envers.boot.internal.EnversServiceImpl] (ServerService Thread Pool -- 75) Envers integration enabled? : true
[0m[0m20:23:31,725 INFO  [org.hibernate.envers.boot.internal.EnversServiceImpl] (ServerService Thread Pool -- 76) Envers integration enabled? : true
[0m[0m20:23:37,241 INFO  [org.jboss.weld.Event] (MSC service thread 1-2) WELD-000411: Observer method [BackedAnnotatedMethod] public org.omnifaces.VetoAnnotatedTypeExtension.processAnnotatedType(@Observes ProcessAnnotatedType<T>) receives events for all annotated types. Consider restricting events using @WithAnnotations or a generic type with bounds.
[0m[33m20:23:37,536 WARN  [org.jboss.weld.Bootstrap] (MSC service thread 1-2) WELD-000146: BeforeBeanDiscovery.addAnnotatedType(AnnotatedType<?>) used for class com.sun.faces.flow.FlowDiscoveryCDIHelper is deprecated from CDI 1.1!
[0m[33m20:23:39,030 WARN  [org.jboss.as.weld] (Weld Thread Pool -- 4) WFLYWELD0008: @Resource injection of type javax.ejb.TimerService is not supported for non-Jakarta Enterprise Beans components. Injection point: private javax.ejb.TimerService br.gov.caixa.nucleo.comum.agendadortarefa.AgendadorTarefa.timerService
[0m[33m20:23:39,127 WARN  [org.jboss.as.weld] (Weld Thread Pool -- 18) WFLYWELD0008: @Resource injection of type javax.ejb.TimerService is not supported for non-Jakarta Enterprise Beans components. Injection point: private javax.ejb.TimerService br.gov.caixa.nucleo.comum.agendadortarefa.AgendadorTarefa.timerService
[0m[33m20:23:40,830 WARN  [org.jboss.weld.Validator] (MSC service thread 1-2) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.RelatorioChequesPorSituacaoAGMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
	at br.gov.caixa.sitch.mb.RelatorioChequesPorSituacaoAGMB.init(RelatorioChequesPorSituacaoAGMB.java:0)
  StackTrace
[0m[33m20:23:40,830 WARN  [org.jboss.weld.Validator] (MSC service thread 1-2) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.RelatorioChequesEnviadosMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
	at br.gov.caixa.sitch.mb.RelatorioChequesEnviadosMB.init(RelatorioChequesEnviadosMB.java:0)
  StackTrace
[0m[33m20:23:40,835 WARN  [org.jboss.weld.Validator] (MSC service thread 1-2) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.MensagemGestorMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
	at br.gov.caixa.sitch.mb.MensagemGestorMB.init(MensagemGestorMB.java:0)
  StackTrace
[0m[33m20:23:40,836 WARN  [org.jboss.weld.Validator] (MSC service thread 1-2) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.BaixarChequeContingenciaMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
	at br.gov.caixa.sitch.mb.BaixarChequeContingenciaMB.init(BaixarChequeContingenciaMB.java:0)
  StackTrace
[0m[33m20:23:40,836 WARN  [org.jboss.weld.Validator] (MSC service thread 1-2) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.ConsultaCustodiaOutrosItensMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
	at br.gov.caixa.sitch.mb.ConsultaCustodiaOutrosItensMB.init(ConsultaCustodiaOutrosItensMB.java:0)
  StackTrace
[0m[33m20:23:40,836 WARN  [org.jboss.weld.Validator] (MSC service thread 1-2) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.RelatorioOcorrenciasCcGestorMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
	at br.gov.caixa.sitch.mb.RelatorioOcorrenciasCcGestorMB.init(RelatorioOcorrenciasCcGestorMB.java:0)
  StackTrace
[0m[33m20:23:40,837 WARN  [org.jboss.weld.Validator] (MSC service thread 1-2) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.HomeMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
	at br.gov.caixa.sitch.mb.HomeMB.init(HomeMB.java:0)
  StackTrace
[0m[33m20:23:40,838 WARN  [org.jboss.weld.Validator] (MSC service thread 1-2) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.ImprimirDleMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
	at br.gov.caixa.sitch.mb.ImprimirDleMB.init(ImprimirDleMB.java:0)
  StackTrace
[0m[33m20:23:40,839 WARN  [org.jboss.weld.Validator] (MSC service thread 1-2) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.InclusaoChequesContingenciaGestorMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
	at br.gov.caixa.sitch.mb.InclusaoChequesContingenciaGestorMB.init(InclusaoChequesContingenciaGestorMB.java:0)
  StackTrace
[0m[33m20:23:40,839 WARN  [org.jboss.weld.Validator] (MSC service thread 1-2) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.web.mb.CommonSessionMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
	at br.gov.caixa.sitch.web.mb.CommonSessionMB.init(CommonSessionMB.java:0)
  StackTrace
[0m[33m20:23:40,839 WARN  [org.jboss.weld.Validator] (MSC service thread 1-2) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.ConsultarLancamentosContabeisGestorMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
	at br.gov.caixa.sitch.mb.ConsultarLancamentosContabeisGestorMB.init(ConsultarLancamentosContabeisGestorMB.java:0)
  StackTrace
[0m[33m20:23:40,840 WARN  [org.jboss.weld.Validator] (MSC service thread 1-2) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.RelatorioInclusaoManualGestorMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
	at br.gov.caixa.sitch.mb.RelatorioInclusaoManualGestorMB.init(RelatorioInclusaoManualGestorMB.java:0)
  StackTrace
[0m[33m20:23:40,840 WARN  [org.jboss.weld.Validator] (MSC service thread 1-2) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.BatimentoFisicoMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
	at br.gov.caixa.sitch.mb.BatimentoFisicoMB.init(BatimentoFisicoMB.java:0)
  StackTrace
[0m[33m20:23:40,840 WARN  [org.jboss.weld.Validator] (MSC service thread 1-2) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.RelatorioOcorrenciasCcMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
	at br.gov.caixa.sitch.mb.RelatorioOcorrenciasCcMB.init(RelatorioOcorrenciasCcMB.java:0)
  StackTrace
[0m[33m20:23:40,841 WARN  [org.jboss.weld.Validator] (MSC service thread 1-2) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.InclusaoProtocolosContingenciaMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
	at br.gov.caixa.sitch.mb.InclusaoProtocolosContingenciaMB.init(InclusaoProtocolosContingenciaMB.java:0)
  StackTrace
[0m[33m20:23:40,841 WARN  [org.jboss.weld.Validator] (MSC service thread 1-2) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.RelatorioChequesPorSituacaoGestorMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
	at br.gov.caixa.sitch.mb.RelatorioChequesPorSituacaoGestorMB.init(RelatorioChequesPorSituacaoGestorMB.java:0)
  StackTrace
[0m[33m20:23:40,922 WARN  [org.jboss.weld.Validator] (MSC service thread 1-2) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.ContaMaloteMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
	at br.gov.caixa.sitch.mb.ContaMaloteMB.init(ContaMaloteMB.java:0)
  StackTrace
[0m[33m20:23:40,923 WARN  [org.jboss.weld.Validator] (MSC service thread 1-2) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.RotinaImportacaoCCDMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
	at br.gov.caixa.sitch.mb.RotinaImportacaoCCDMB.init(RotinaImportacaoCCDMB.java:0)
  StackTrace
[0m[33m20:23:40,924 WARN  [org.jboss.weld.Validator] (MSC service thread 1-2) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.ConsultarLancamentosContabeisAgMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
	at br.gov.caixa.sitch.mb.ConsultarLancamentosContabeisAgMB.init(ConsultarLancamentosContabeisAgMB.java:0)
  StackTrace
[0m[33m20:23:40,924 WARN  [org.jboss.weld.Validator] (MSC service thread 1-2) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.GeracaoArquivoSinafMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
	at br.gov.caixa.sitch.mb.GeracaoArquivoSinafMB.init(GeracaoArquivoSinafMB.java:0)
  StackTrace
[0m[33m20:23:40,925 WARN  [org.jboss.weld.Validator] (MSC service thread 1-2) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.ReimpressaoProtocolosMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
	at br.gov.caixa.sitch.mb.ReimpressaoProtocolosMB.init(ReimpressaoProtocolosMB.java:0)
  StackTrace
[0m[33m20:23:40,925 WARN  [org.jboss.weld.Validator] (MSC service thread 1-2) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.InclusaoChequesContingenciaMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
	at br.gov.caixa.sitch.mb.InclusaoChequesContingenciaMB.init(InclusaoChequesContingenciaMB.java:0)
  StackTrace
[0m[33m20:23:40,926 WARN  [org.jboss.weld.Validator] (MSC service thread 1-2) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.ParametrosOutrosItensCustodiaMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
	at br.gov.caixa.sitch.mb.ParametrosOutrosItensCustodiaMB.init(ParametrosOutrosItensCustodiaMB.java:0)
  StackTrace
[0m[33m20:23:40,926 WARN  [org.jboss.weld.Validator] (MSC service thread 1-2) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.InclusaoOutrosItensCustodiaMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
	at br.gov.caixa.sitch.mb.InclusaoOutrosItensCustodiaMB.init(InclusaoOutrosItensCustodiaMB.java:0)
  StackTrace
[0m[33m20:23:40,927 WARN  [org.jboss.weld.Validator] (MSC service thread 1-2) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.BaixarChequeMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
	at br.gov.caixa.sitch.mb.BaixarChequeMB.init(BaixarChequeMB.java:0)
  StackTrace
[0m[33m20:23:41,923 WARN  [org.jboss.weld.Validator] (MSC service thread 1-3) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.ConsultarLancamentosContabeisAgMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
	at br.gov.caixa.sitch.mb.ConsultarLancamentosContabeisAgMB.init(ConsultarLancamentosContabeisAgMB.java:0)
  StackTrace
[0m[33m20:23:41,924 WARN  [org.jboss.weld.Validator] (MSC service thread 1-6) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.ConsultaCustodiaOutrosItensMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
	at br.gov.caixa.sitch.mb.ConsultaCustodiaOutrosItensMB.init(ConsultaCustodiaOutrosItensMB.java:0)
  StackTrace
[0m[33m20:23:41,928 WARN  [org.jboss.weld.Validator] (MSC service thread 1-8) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.BaixarChequeContingenciaMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
	at br.gov.caixa.sitch.mb.BaixarChequeContingenciaMB.init(BaixarChequeContingenciaMB.java:0)
  StackTrace
[0m[33m20:23:41,929 WARN  [org.jboss.weld.Validator] (MSC service thread 1-7) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.RelatorioOcorrenciasCcMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
	at br.gov.caixa.sitch.mb.RelatorioOcorrenciasCcMB.init(RelatorioOcorrenciasCcMB.java:0)
  StackTrace
[0m[33m20:23:41,929 WARN  [org.jboss.weld.Validator] (MSC service thread 1-6) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.InclusaoOutrosItensCustodiaMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
	at br.gov.caixa.sitch.mb.InclusaoOutrosItensCustodiaMB.init(InclusaoOutrosItensCustodiaMB.java:0)
  StackTrace
[0m[33m20:23:41,931 WARN  [org.jboss.weld.Validator] (MSC service thread 1-8) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.HomeMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
	at br.gov.caixa.sitch.mb.HomeMB.init(HomeMB.java:0)
  StackTrace
[0m[33m20:23:41,933 WARN  [org.jboss.weld.Validator] (MSC service thread 1-3) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.RotinaImportacaoCCDMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
	at br.gov.caixa.sitch.mb.RotinaImportacaoCCDMB.init(RotinaImportacaoCCDMB.java:0)
  StackTrace
[0m[33m20:23:41,933 WARN  [org.jboss.weld.Validator] (MSC service thread 1-6) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.InclusaoChequesContingenciaMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
	at br.gov.caixa.sitch.mb.InclusaoChequesContingenciaMB.init(InclusaoChequesContingenciaMB.java:0)
  StackTrace
[0m[33m20:23:41,934 WARN  [org.jboss.weld.Validator] (MSC service thread 1-3) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.MensagemGestorMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
	at br.gov.caixa.sitch.mb.MensagemGestorMB.init(MensagemGestorMB.java:0)
  StackTrace
[0m[33m20:23:41,935 WARN  [org.jboss.weld.Validator] (MSC service thread 1-7) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.RelatorioChequesPorSituacaoAGMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
	at br.gov.caixa.sitch.mb.RelatorioChequesPorSituacaoAGMB.init(RelatorioChequesPorSituacaoAGMB.java:0)
  StackTrace
[0m[33m20:23:42,021 WARN  [org.jboss.weld.Validator] (MSC service thread 1-8) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.ImprimirDleMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
	at br.gov.caixa.sitch.mb.ImprimirDleMB.init(ImprimirDleMB.java:0)
  StackTrace
[0m[33m20:23:42,021 WARN  [org.jboss.weld.Validator] (MSC service thread 1-6) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.RelatorioChequesPorSituacaoGestorMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
	at br.gov.caixa.sitch.mb.RelatorioChequesPorSituacaoGestorMB.init(RelatorioChequesPorSituacaoGestorMB.java:0)
  StackTrace
[0m[33m20:23:42,021 WARN  [org.jboss.weld.Validator] (MSC service thread 1-4) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.InclusaoChequesContingenciaGestorMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
	at br.gov.caixa.sitch.mb.InclusaoChequesContingenciaGestorMB.init(InclusaoChequesContingenciaGestorMB.java:0)
  StackTrace
[0m[33m20:23:42,022 WARN  [org.jboss.weld.Validator] (MSC service thread 1-5) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.RelatorioChequesEnviadosMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
	at br.gov.caixa.sitch.mb.RelatorioChequesEnviadosMB.init(RelatorioChequesEnviadosMB.java:0)
  StackTrace
[0m[33m20:23:42,023 WARN  [org.jboss.weld.Validator] (MSC service thread 1-1) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.GeracaoArquivoSinafMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
	at br.gov.caixa.sitch.mb.GeracaoArquivoSinafMB.init(GeracaoArquivoSinafMB.java:0)
  StackTrace
[0m[33m20:23:42,024 WARN  [org.jboss.weld.Validator] (MSC service thread 1-7) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.InclusaoProtocolosContingenciaMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
	at br.gov.caixa.sitch.mb.InclusaoProtocolosContingenciaMB.init(InclusaoProtocolosContingenciaMB.java:0)
  StackTrace
[0m[33m20:23:42,024 WARN  [org.jboss.weld.Validator] (MSC service thread 1-2) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.web.mb.CommonSessionMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
	at br.gov.caixa.sitch.web.mb.CommonSessionMB.init(CommonSessionMB.java:0)
  StackTrace
[0m[33m20:23:42,025 WARN  [org.jboss.weld.Validator] (MSC service thread 1-5) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.RelatorioInclusaoManualGestorMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
	at br.gov.caixa.sitch.mb.RelatorioInclusaoManualGestorMB.init(RelatorioInclusaoManualGestorMB.java:0)
  StackTrace
[0m[33m20:23:42,025 WARN  [org.jboss.weld.Validator] (MSC service thread 1-8) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.ReimpressaoProtocolosMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
	at br.gov.caixa.sitch.mb.ReimpressaoProtocolosMB.init(ReimpressaoProtocolosMB.java:0)
  StackTrace
[0m[33m20:23:42,025 WARN  [org.jboss.weld.Validator] (MSC service thread 1-2) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.ParametrosOutrosItensCustodiaMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
	at br.gov.caixa.sitch.mb.ParametrosOutrosItensCustodiaMB.init(ParametrosOutrosItensCustodiaMB.java:0)
  StackTrace
[0m[33m20:23:42,026 WARN  [org.jboss.weld.Validator] (MSC service thread 1-7) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.BaixarChequeMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
	at br.gov.caixa.sitch.mb.BaixarChequeMB.init(BaixarChequeMB.java:0)
  StackTrace
[0m[33m20:23:42,026 WARN  [org.jboss.weld.Validator] (MSC service thread 1-2) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.BatimentoFisicoMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
	at br.gov.caixa.sitch.mb.BatimentoFisicoMB.init(BatimentoFisicoMB.java:0)
  StackTrace
[0m[33m20:23:42,026 WARN  [org.jboss.weld.Validator] (MSC service thread 1-4) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.RelatorioOcorrenciasCcGestorMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
	at br.gov.caixa.sitch.mb.RelatorioOcorrenciasCcGestorMB.init(RelatorioOcorrenciasCcGestorMB.java:0)
  StackTrace
[0m[33m20:23:42,127 WARN  [org.jboss.weld.Validator] (MSC service thread 1-2) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.ConsultarLancamentosContabeisGestorMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
	at br.gov.caixa.sitch.mb.ConsultarLancamentosContabeisGestorMB.init(ConsultarLancamentosContabeisGestorMB.java:0)
  StackTrace
[0m[33m20:23:42,127 WARN  [org.jboss.weld.Validator] (MSC service thread 1-3) WELD-001471: Interceptor method init defined on class br.gov.caixa.sitch.mb.ContaMaloteMB is not defined according to the specification. It should not throw br.gov.caixa.nucleo.excecao.WebException, which is a checked exception.
	at br.gov.caixa.sitch.mb.ContaMaloteMB.init(ContaMaloteMB.java:0)
  StackTrace
[0m[0m20:23:42,629 INFO  [br.gov.caixa.nucleo.comum.agendadortarefa.AgendadorTarefa] (ServerService Thread Pool -- 82) Tarefa: CargaCheque agendada com sucesso conforme express?o: ScheduleExpression [second=0;minute=0;hour=5;dayOfMonth=*;month=*;dayOfWeek=*;year=*;timezoneID=null;start=null;end=null]
[0m[0m20:23:42,633 INFO  [br.gov.caixa.nucleo.comum.agendadortarefa.AgendadorTarefa] (ServerService Thread Pool -- 98) Tarefa: RotinaGeracaoArquivo agendada com sucesso conforme express?o: ScheduleExpression [second=0;minute=0;hour=21;dayOfMonth=*;month=*;dayOfWeek=*;year=*;timezoneID=null;start=null;end=null]
[0m[0m20:23:42,633 INFO  [br.gov.caixa.nucleo.comum.agendadortarefa.AgendadorTarefa] (ServerService Thread Pool -- 102) Tarefa: RotinaLimpezaCheques agendada com sucesso conforme express?o: ScheduleExpression [second=0;minute=0;hour=20;dayOfMonth=*;month=*;dayOfWeek=*;year=*;timezoneID=null;start=null;end=null]
[0m[0m20:23:43,050 INFO  [org.omnifaces.ApplicationInitializer] (ServerService Thread Pool -- 102) Using OmniFaces version 2.0
[0m[0m20:23:43,129 INFO  [javax.enterprise.resource.webcontainer.jsf.config] (ServerService Thread Pool -- 102) Initializing Mojarra 2.3.14.SP04 for context '/sitch'
[0m[0m20:23:46,870 INFO  [org.primefaces.webapp.PostConstructApplicationEventListener] (ServerService Thread Pool -- 102) Running on PrimeFaces 5.2
[0m[0m20:23:46,871 INFO  [org.primefaces.extensions.application.PostConstructApplicationEventListener] (ServerService Thread Pool -- 102) Running on PrimeFaces Extensions 2.0.0
[0m[0m20:23:46,932 INFO  [org.wildfly.extension.undertow] (ServerService Thread Pool -- 102) WFLYUT0021: Registered web context: '/sitch' for server 'default-server'
[0m[0m20:23:47,237 INFO  [org.jboss.as.server] (ServerService Thread Pool -- 43) WFLYSRV0010: Deployed "sitch-jsf-backend.war" (runtime-name : "sitch-jsf-backend.war")
[0m[0m20:23:47,434 INFO  [org.jboss.as.server] (Controller Boot Thread) WFLYSRV0212: Resuming server
[0m[0m20:23:47,438 INFO  [org.jboss.as] (Controller Boot Thread) WFLYSRV0025: JBoss EAP 7.4.4.GA (WildFly Core 15.0.8.Final-redhat-00001) started in 49205ms - Started 2842 of 3022 services (360 services are lazy, passive or on-demand)
[0m[0m20:23:47,520 INFO  [org.jboss.as] (Controller Boot Thread) WFLYSRV0060: Http management interface listening on http://127.0.0.1:9990/management
[0m[0m20:23:47,520 INFO  [org.jboss.as] (Controller Boot Thread) WFLYSRV0051: Admin console listening on http://127.0.0.1:9990
[0m

