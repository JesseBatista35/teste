
[sudo] senha para p585600:
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]# ps -ef | grep jboss
root       35295       1  0 14:32 ?        00:00:00 runuser jboss -c LAUNCH_JBOSS_IN_BACKGROUND=1 JBOSS_PIDFILE=/opt/jboss-eap/standalone/tmp/jboss-eap-standalone.pid /opt/jboss-eap/bin/standalone.sh                -b 0.0.0.0                -bmanagement 0.0.0.0                -Djboss.server.base.dir=/opt/jboss-eap/standalone                -Djboss.server.log.dir=/logs/jboss/jboss-eap/standalone/sirta-legado-esteira -c standalone-full-ha.xml
jboss      35298   35295  0 14:32 ?        00:00:00 /bin/sh /opt/jboss-eap/bin/standalone.sh -b 0.0.0.0 -bmanagement 0.0.0.0 -Djboss.server.base.dir=/opt/jboss-eap/standalone -Djboss.server.log.dir=/logs/jboss/jboss-eap/standalone/sirta-legado-esteira -c standalone-full-ha.xml
jboss      35408   35298  3 14:32 ?        00:00:30 java -D[Standalone] -server -verbose:gc -Xloggc:/logs/jboss/jboss-eap/standalone/sirta-legado-esteira/gc.log -XX:+PrintGCDetails -XX:+PrintGCDateStamps -XX:+UseGCLogFileRotation -XX:NumberOfGCLogFiles=5 -XX:GCLogFileSize=3M -XX:-TraceClassUnloading -Djdk.serialFilter=maxbytes=10485760;maxdepth=128;maxarray=100000;maxrefs=300000 -XX:+UseG1GC -XX:+ExplicitGCInvokesConcurrent -XX:MaxGCPauseMillis=500 -Djboss.modules.system.pkgs=org.jboss.byteman -Djava.awt.headless=true -Dorg.jboss.boot.log.file=/logs/jboss/jboss-eap/standalone/sirta-legado-esteira/server.log -Dlogging.configuration=file:/opt/jboss-eap/standalone/configuration/logging.properties -jar /opt/jboss-eap/jboss-modules.jar -mp /opt/jboss-eap/modules org.jboss.as.standalone -Djboss.home.dir=/opt/jboss-eap -Djboss.server.base.dir=/opt/jboss-eap/standalone -b 0.0.0.0 -bmanagement 0.0.0.0 -Djboss.server.base.dir=/opt/jboss-eap/standalone -Djboss.server.log.dir=/logs/jboss/jboss-eap/standalone/sirta-legado-esteira -c standalone-full-ha.xml
root       44381   44354  0 14:47 pts/4    00:00:00 grep --color=auto jboss
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]# cd /opt/jboss-eap/standalone/deployments/
[root@caddeapllx2898 deployments]#
[root@caddeapllx2898 deployments]#
[root@caddeapllx2898 deployments]#
[root@caddeapllx2898 deployments]# ls -la
total 90964
drwxrwxr-x 2 jboss jboss       55 nov 30 14:32 .
drwxrwxr-x 8 jboss jboss       91 nov 25 14:27 ..
-rwxrw-rw- 1 jboss jboss 93140146 nov 30 14:26 sirta-ear.ear
-rw-r--r-- 1 jboss jboss     3836 nov 30 14:32 sirta-ear.ear.failed
[root@caddeapllx2898 deployments]# cat sirta-ear.ear.failed
"{
    \"WFLYCTL0412: Serviços necessários que não estão instalados:\" => [
        \"jboss.naming.context.java.jms.SidConnectionFactory\",
        \"jboss.security.security-domain.jaas-sirta\",
        \"jboss.naming.context.java.jms.\\\"SIBAR.REQ.DEBITO_CONTA\\\"\",
        \"jboss.security.security-domain.java:/jaas/jaas-sirta\",
        \"jboss.naming.context.java.jms.\\\"SIBAR.RSP.DEBITO_CONTA\\\"\",
        \"jboss.naming.context.java.jms.SicliConnectionFactory\",
        \"jboss.naming.context.java.jms.SispiPixQueueConnectionFactory\",
        \"jboss.naming.context.java.jms.\\\"SIBAR.REQ.CONSULTA_CLIENTE\\\"\",
        \"jboss.naming.context.java.jms.\\\"SISPI.REQ.SIRTA_PIX\\\"\",
        \"jboss.naming.context.java.jms.\\\"SIBAR.RSP.CONSULTA_CLIENTE\\\"\",
        \"jboss.naming.context.java.jdbc.OracleSirtaDS\"
    ],
    \"WFLYCTL0180: Os serviços com falta/indisponibilidade de dependências \" => [
        \"jboss.naming.context.java.comp.sirta-ear.\\\"sirta-ejb-06.68.01.04\\\".CampanhaDevolucaoPixServiceBean.env.\\\"br.gov.caixa.sirta.service.CampanhaDevolucaoPixServiceBean\\\".connectionFactory faltam [jboss.naming.context.java.jms.SispiPixQueueConnectionFactory]\",
        \"jboss.deployment.subunit.\\\"sirta-ear.ear\\\".\\\"sirta-web-06.68.01.04.war\\\".component.InitDatabase.CREATE faltam [jboss.security.security-domain.java:/jaas/jaas-sirta]\",
        \"jboss.deployment.subunit.\\\"sirta-ear.ear\\\".\\\"sirta-web-06.68.01.04.war\\\".component.MontaCachevisaoCampanha.CREATE faltam [jboss.security.security-domain.java:/jaas/jaas-sirta]\",
        \"jboss.naming.context.java.comp.sirta-ear.\\\"sibar-ejb-06.68.01.04\\\".SidJmsServiceBean.env.\\\"br.gov.caixa.sibar.service.SidJmsServiceBean\\\".connectionFactory faltam [jboss.naming.context.java.jms.SidConnectionFactory]\",
        \"jboss.naming.context.java.comp.sirta-ear.\\\"sibar-ejb-06.68.01.04\\\".SidJmsServiceBean.env.\\\"br.gov.caixa.sibar.service.SidJmsServiceBean\\\".queueRSP faltam [jboss.naming.context.java.jms.\\\"SIBAR.RSP.DEBITO_CONTA\\\"]\",
        \"jboss.persistenceunit.\\\"sirta-ear.ear/sirta-ejb-06.68.01.04.jar#sirta-persistence-unit\\\".__FIRST_PHASE__ faltam [jboss.naming.context.java.jdbc.OracleSirtaDS]\",
        \"jboss.deployment.subunit.\\\"sirta-ear.ear\\\".\\\"sirta-web-06.68.01.04.war\\\".undertow-deployment.UndertowDeploymentInfoService faltam [jboss.security.security-domain.jaas-sirta]\",
        \"jboss.naming.context.java.comp.sirta-ear.\\\"sibar-ejb-06.68.01.04\\\".SicliJmsServiceBean.env.\\\"br.gov.caixa.sibar.service.SicliJmsServiceBean\\\".queueREQ faltam [jboss.naming.context.java.jms.\\\"SIBAR.REQ.CONSULTA_CLIENTE\\\"]\",
        \"jboss.naming.context.java.comp.sirta-ear.\\\"sibar-ejb-06.68.01.04\\\".SicliJmsServiceBean.env.\\\"br.gov.caixa.sibar.service.SicliJmsServiceBean\\\".connectionFactory faltam [jboss.naming.context.java.jms.SicliConnectionFactory]\",
        \"jboss.persistenceunit.\\\"sirta-ear.ear/sirta-ejb-06.68.01.04.jar#sirta-persistence-unit\\\" faltam [jboss.naming.context.java.jdbc.OracleSirtaDS]\",
        \"jboss.naming.context.java.comp.sirta-ear.\\\"sirta-ejb-06.68.01.04\\\".CampanhaDevolucaoPixServiceBean.env.\\\"br.gov.caixa.sirta.service.CampanhaDevolucaoPixServiceBean\\\".queueREQ faltam [jboss.naming.context.java.jms.\\\"SISPI.REQ.SIRTA_PIX\\\"]\",
        \"jboss.naming.context.java.comp.sirta-ear.\\\"sibar-ejb-06.68.01.04\\\".SicliJmsServiceBean.env.\\\"br.gov.caixa.sibar.service.SicliJmsServiceBean\\\".queueRSP faltam [jboss.naming.context.java.jms.\\\"SIBAR.RSP.CONSULTA_CLIENTE\\\"]\",
        \"jboss.naming.context.java.comp.sirta-ear.\\\"sibar-ejb-06.68.01.04\\\".SidJmsServiceBean.env.\\\"br.gov.caixa.sibar.service.SidJmsServiceBean\\\".queueREQ faltam [jboss.naming.context.java.jms.\\\"SIBAR.REQ.DEBITO_CONTA\\\"]\"
    ]
}"[root@caddeapllx2898 deployments]#
[root@caddeapllx2898 deployments]#
[root@caddeapllx2898 deployments]#
[root@caddeapllx2898 deployments]# grep -n -E "ERROR|WFLYCTL0412|WFLYCTL0180|JBAS014775|missing|MSC000001" \
  /logs/jboss/jboss-eap/standalone/sirta-legado-esteira/server.log | tail -40
200:2026-11-30 14:26:35,898 ERROR [org.jboss.modcluster] (ServerService Thread Pool -- 84) MODCLUSTER000034: Failed to start advertise listener: java.net.SocketException: bad argument for IP_MULTICAST_IF: address not bound to any interface
1939:2026-11-30 14:26:46,014 ERROR [org.jboss.as.controller.management-operation] (Controller Boot Thread) WFLYCTL0013: Falha na operação ("deploy") - endereço ([("deployment" => "sirta-ear.ear")]) - falha na descrição: {
1940:    "WFLYCTL0412: Serviços necessários que não estão instalados:" => [
1953:    "WFLYCTL0180: Os serviços com falta/indisponibilidade de dependências " => [
1985:2026-11-30 14:26:46,201 ERROR [org.jboss.as] (Controller Boot Thread) WFLYSRV0026: JBoss EAP 7.4.23.GA (WildFly Core 15.0.43.Final-redhat-00001) iniciado (com erros) em 13608ms - Iniciado(s) 6469 de serviços 7581 (881 serviços falharam ou tinham dependências ausentes, os serviços 550 estão lentos, passivos ou sob demanda)
1988:2026-11-30 14:26:47,088 ERROR [org.jboss.as.controller.management-operation] (ServerService Thread Pool -- 44) WFLYCTL0013: Falha na operação ("read-attribute") - endereço ([
2161:2026-11-30 14:32:22,412 ERROR [org.jboss.modcluster] (ServerService Thread Pool -- 84) MODCLUSTER000034: Failed to start advertise listener: java.net.SocketException: bad argument for IP_MULTICAST_IF: address not bound to any interface
3899:2026-11-30 14:32:32,040 ERROR [org.jboss.as.controller.management-operation] (Controller Boot Thread) WFLYCTL0013: Falha na operação ("deploy") - endereço ([("deployment" => "sirta-ear.ear")]) - falha na descrição: {
3900:    "WFLYCTL0412: Serviços necessários que não estão instalados:" => [
3913:    "WFLYCTL0180: Os serviços com falta/indisponibilidade de dependências " => [
3945:2026-11-30 14:32:32,195 ERROR [org.jboss.as] (Controller Boot Thread) WFLYSRV0026: JBoss EAP 7.4.23.GA (WildFly Core 15.0.43.Final-redhat-00001) iniciado (com erros) em 13573ms - Iniciado(s) 6469 de serviços 7581 (881 serviços falharam ou tinham dependências ausentes, os serviços 550 estão lentos, passivos ou sob demanda)
3948:2026-11-30 14:32:32,924 ERROR [org.jboss.as.controller.management-operation] (ServerService Thread Pool -- 44) WFLYCTL0013: Falha na operação ("read-attribute") - endereço ([
[root@caddeapllx2898 deployments]#
[root@caddeapllx2898 deployments]#
[root@caddeapllx2898 deployments]#
[root@caddeapllx2898 deployments]# ls -la /opt/jboss-eap/standalone/deployments/ | grep -i -E "wmq|rar"
[root@caddeapllx2898 deployments]#
[root@caddeapllx2898 deployments]#
[root@caddeapllx2898 deployments]#
[root@caddeapllx2898 deployments]# find /opt/jboss-eap/modules -iname "*ojdbc*"
find /opt/jboss-eap/modules -path "*oracle*" -name module.xml -exec cat {} \;
/opt/jboss-eap/modules/system/layers/base/oracle/main/ojdbc8-19.3.0.0.jar
<?xml version='1.0' encoding='UTF-8'?>

<module xmlns="urn:jboss:module:1.1" name="com.oracle">

    <resources>
        <resource-root path="ojdbc8-19.3.0.0.jar"/>
    </resources>

    <dependencies>
        <module name="javax.api"/>
        <module name="javax.transaction.api"/>
    </dependencies>
</module>[root@caddeapllx2898 deployments]#
[root@caddeapllx2898 deployments]#
[root@caddeapllx2898 deployments]#
[root@caddeapllx2898 deployments]# /opt/jboss-eap/bin/jboss-cli.sh -c --controller=localhost:9990 \
  --commands="/subsystem=resource-adapters:read-resource(recursive=true),/subsystem=datasources:read-resource(recursive=true)"
{
    "outcome" => "success",
    "result" => {"resource-adapter" => undefined}
}
{
    "outcome" => "success",
    "result" => {
        "data-source" => {"ExampleDS" => {
            "allocation-retry" => undefined,
            "allocation-retry-wait-millis" => undefined,
            "allow-multiple-users" => false,
            "authentication-context" => undefined,
            "background-validation" => undefined,
            "background-validation-millis" => undefined,
            "blocking-timeout-wait-millis" => undefined,
            "capacity-decrementer-class" => undefined,
            "capacity-decrementer-properties" => undefined,
            "capacity-incrementer-class" => undefined,
            "capacity-incrementer-properties" => undefined,
            "check-valid-connection-sql" => undefined,
            "connectable" => false,
            "connection-listener-class" => undefined,
            "connection-listener-property" => undefined,
            "connection-url" => "jdbc:h2:mem:test;DB_CLOSE_DELAY=-1;DB_CLOSE_ON_EXIT=FALSE",
            "credential-reference" => undefined,
            "datasource-class" => undefined,
            "driver-class" => undefined,
            "driver-name" => "h2",
            "elytron-enabled" => false,
            "enabled" => true,
            "enlistment-trace" => false,
            "exception-sorter-class-name" => undefined,
            "exception-sorter-properties" => undefined,
            "flush-strategy" => undefined,
            "idle-timeout-minutes" => undefined,
            "initial-pool-size" => undefined,
            "jndi-name" => "java:jboss/datasources/ExampleDS",
            "jta" => true,
            "max-pool-size" => undefined,
            "mcp" => "org.jboss.jca.core.connectionmanager.pool.mcp.SemaphoreConcurrentLinkedDequeManagedConnectionPool",
            "min-pool-size" => undefined,
            "new-connection-sql" => undefined,
            "password" => "sa",
            "pool-fair" => undefined,
            "pool-prefill" => undefined,
            "pool-use-strict-min" => undefined,
            "prepared-statements-cache-size" => undefined,
            "query-timeout" => undefined,
            "reauth-plugin-class-name" => undefined,
            "reauth-plugin-properties" => undefined,
            "security-domain" => undefined,
            "set-tx-query-timeout" => false,
            "share-prepared-statements" => false,
            "spy" => false,
            "stale-connection-checker-class-name" => undefined,
            "stale-connection-checker-properties" => undefined,
            "statistics-enabled" => expression "${wildfly.datasources.statistics-enabled:${wildfly.statistics-enabled:false}}",
            "track-statements" => "NOWARN",
            "tracking" => false,
            "transaction-isolation" => undefined,
            "url-delimiter" => undefined,
            "url-selector-strategy-class-name" => undefined,
            "use-ccm" => true,
            "use-fast-fail" => false,
            "use-java-context" => true,
            "use-try-lock" => undefined,
            "user-name" => "sa",
            "valid-connection-checker-class-name" => undefined,
            "valid-connection-checker-properties" => undefined,
            "validate-on-match" => undefined,
            "connection-properties" => undefined,
            "statistics" => undefined
        }},
        "jdbc-driver" => {"h2" => {
            "deployment-name" => undefined,
            "driver-class-name" => undefined,
            "driver-datasource-class-name" => undefined,
            "driver-major-version" => undefined,
            "driver-minor-version" => undefined,
            "driver-module-name" => "com.h2database.h2",
            "driver-name" => "h2",
            "driver-xa-datasource-class-name" => "org.h2.jdbcx.JdbcDataSource",
            "jdbc-compliant" => undefined,
            "module-slot" => undefined,
            "profile" => undefined,
            "xa-datasource-class" => undefined
        }},
        "xa-data-source" => undefined
    }
}
[root@caddeapllx2898 deployments]# cd /opt/jboss-eap/standalone/deployments/
rm -f sirta-ear.ear.failed
touch sirta-ear.ear.dodeploy
tail -f /logs/jboss/jboss-eap/standalone/sirta-legado-esteira/server.log
    ("subdeployment" => "sibar-ejb-06.68.01.04.jar"),
    ("subsystem" => "ejb3"),
    ("stateless-session-bean" => "SicliJmsServiceBean")
]) - falha na descrição: "WFLYEJB0370: Jakarta Enterprise Beans component for address [
    (\"deployment\" => \"sirta-ear.ear\"),
    (\"subdeployment\" => \"sibar-ejb-06.68.01.04.jar\"),
    (\"subsystem\" => \"ejb3\"),
    (\"stateless-session-bean\" => \"SicliJmsServiceBean\")
] is in
 state DOWN, must be in state UP"
2026-11-30 14:50:48,044 INFO  [org.jboss.as.server.deployment] (MSC service thread 1-4) WFLYSRV0208: Interrompendo a subimplantação (runtime-name: sirta-api-pix-06.68.01.04.war) em 198ms
2026-11-30 14:50:48,045 INFO  [org.jboss.as.server.deployment] (MSC service thread 1-4) WFLYSRV0208: Interrompendo a subimplantação (runtime-name: sirta-api-tarifa-06.68.01.04.war) em 198ms
2026-11-30 14:50:48,045 INFO  [org.jboss.as.server.deployment] (MSC service thread 1-4) WFLYSRV0208: Interrompendo a subimplantação (runtime-name: sirta-ejb-06.68.01.04.jar) em 199ms
2026-11-30 14:50:48,048 INFO  [org.jboss.as.server.deployment] (MSC service thread 1-3) WFLYSRV0208: Interrompendo a subimplantação (runtime-name: sirta-api-06.68.01.04.war) em 202ms
2026-11-30 14:50:48,048 INFO  [org.jboss.as.server.deployment] (MSC service thread 1-4) WFLYSRV0208: Interrompendo a subimplantação (runtime-name: sirta-api-ura-06.68.01.04.war) em 202ms
2026-11-30 14:50:48,064 INFO  [org.jboss.as.server.deployment] (MSC service thread 1-4) WFLYSRV0208: Interrompendo a subimplantação (runtime-name: sirta-web-06.68.01.04.war) em 218ms
2026-11-30 14:50:48,064 INFO  [org.jboss.as.server.deployment] (MSC service thread 1-3) WFLYSRV0208: Interrompendo a subimplantação (runtime-name: sibar-ejb-06.68.01.04.jar) em 218ms
2026-11-30 14:50:48,072 INFO  [org.jboss.as.server.deployment] (MSC service thread 1-3) WFLYSRV0028: Implantação interrompida sirta-ear.ear (runtime-name: sirta-ear.ear) em 227ms
2026-11-30 14:50:48,073 INFO  [org.jboss.as.server.deployment] (MSC service thread 1-4) WFLYSRV0027: Iniciando a implantação do "sirta-ear.ear" (runtime-name: "sirta-ear.ear")
2026-11-30 14:50:49,991 INFO  [org.jboss.as.server.deployment] (MSC service thread 1-4) WFLYSRV0207: Iniciando a subimplantação (runtime-name: "sirta-api-tarifa-06.68.01.04.war")
2026-11-30 14:50:49,991 INFO  [org.jboss.as.server.deployment] (MSC service thread 1-3) WFLYSRV0207: Iniciando a subimplantação (runtime-name: "sirta-web-06.68.01.04.war")
2026-11-30 14:50:49,991 INFO  [org.jboss.as.server.deployment] (MSC service thread 1-3) WFLYSRV0207: Iniciando a subimplantação (runtime-name: "sibar-ejb-06.68.01.04.jar")
2026-11-30 14:50:49,991 INFO  [org.jboss.as.server.deployment] (MSC service thread 1-4) WFLYSRV0207: Iniciando a subimplantação (runtime-name: "sirta-api-06.68.01.04.war")
2026-11-30 14:50:49,991 INFO  [org.jboss.as.server.deployment] (MSC service thread 1-3) WFLYSRV0207: Iniciando a subimplantação (runtime-name: "sirta-api-ura-06.68.01.04.war")
2026-11-30 14:50:49,991 INFO  [org.jboss.as.server.deployment] (MSC service thread 1-2) WFLYSRV0207: Iniciando a subimplantação (runtime-name: "sirta-api-pix-06.68.01.04.war")
2026-11-30 14:50:49,991 INFO  [org.jboss.as.server.deployment] (MSC service thread 1-1) WFLYSRV0207: Iniciando a subimplantação (runtime-name: "sirta-ejb-06.68.01.04.jar")
2026-11-30 14:50:50,314 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-2) WFLYSRV0059: A entrada do caminho da classe commons-logging-1.1.3.jar em /content/sirta-ear.ear/sibar-ejb-06.68.01.04.jar não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:50,316 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-2) WFLYSRV0059: A entrada do caminho da classe commons-codec-1.6.jar em /content/sirta-ear.ear/sibar-ejb-06.68.01.04.jar não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:51,609 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-1) WFLYSRV0059: A entrada do caminho da classe javax.json-1.0.4.jar em /content/sirta-ear.ear/sirta-api-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:51,609 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-1) WFLYSRV0059: A entrada do caminho da classe xmlbeans-2.5.0.jar em /content/sirta-ear.ear/sirta-api-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:51,669 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-1) WFLYSRV0059: A entrada do caminho da classe stax-api-1.0.1.jar em /content/sirta-ear.ear/sirta-api-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:51,677 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-1) WFLYSRV0059: A entrada do caminho da classe itext-2.0.8.jar em /content/sirta-ear.ear/sirta-api-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:51,681 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-1) WFLYSRV0059: A entrada do caminho da classe poi-3.10-FINAL.jar em /content/sirta-ear.ear/sirta-api-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:51,681 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-1) WFLYSRV0059: A entrada do caminho da classe swagger-jaxrs-1.6.4.jar em /content/sirta-ear.ear/sirta-api-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:51,681 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-1) WFLYSRV0059: A entrada do caminho da classe jackson-databind-2.11.1.jar em /content/sirta-ear.ear/sirta-api-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:51,681 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-1) WFLYSRV0059: A entrada do caminho da classe jackson-core-2.11.1.jar em /content/sirta-ear.ear/sirta-api-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:51,681 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-1) WFLYSRV0059: A entrada do caminho da classe swagger-core-1.6.4.jar em /content/sirta-ear.ear/sirta-api-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:51,681 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-1) WFLYSRV0059: A entrada do caminho da classe commons-lang3-3.2.1.jar em /content/sirta-ear.ear/sirta-api-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:51,681 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-1) WFLYSRV0059: A entrada do caminho da classe slf4j-api-1.7.22.jar em /content/sirta-ear.ear/sirta-api-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:51,681 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-1) WFLYSRV0059: A entrada do caminho da classe jackson-dataformat-yaml-2.11.1.jar em /content/sirta-ear.ear/sirta-api-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:51,682 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-1) WFLYSRV0059: A entrada do caminho da classe snakeyaml-1.26.jar em /content/sirta-ear.ear/sirta-api-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:51,682 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-1) WFLYSRV0059: A entrada do caminho da classe swagger-models-1.6.4.jar em /content/sirta-ear.ear/sirta-api-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:51,682 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-1) WFLYSRV0059: A entrada do caminho da classe swagger-annotations-1.6.4.jar em /content/sirta-ear.ear/sirta-api-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:51,682 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-1) WFLYSRV0059: A entrada do caminho da classe validation-api-1.1.0.Final.jar em /content/sirta-ear.ear/sirta-api-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:51,682 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-1) WFLYSRV0059: A entrada do caminho da classe reflections-0.9.11.jar em /content/sirta-ear.ear/sirta-api-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:51,682 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-1) WFLYSRV0059: A entrada do caminho da classe javassist-3.21.0-GA.jar em /content/sirta-ear.ear/sirta-api-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:51,682 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-1) WFLYSRV0059: A entrada do caminho da classe guava-27.0.1-android.jar em /content/sirta-ear.ear/sirta-api-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:51,682 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-1) WFLYSRV0059: A entrada do caminho da classe failureaccess-1.0.1.jar em /content/sirta-ear.ear/sirta-api-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:51,682 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-1) WFLYSRV0059: A entrada do caminho da classe listenablefuture-9999.0-empty-to-avoid-conflict-with-guava.jar em /content/sirta-ear.ear/sirta-api-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:51,682 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-1) WFLYSRV0059: A entrada do caminho da classe jsr305-3.0.2.jar em /content/sirta-ear.ear/sirta-api-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:51,682 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-1) WFLYSRV0059: A entrada do caminho da classe checker-compat-qual-2.5.2.jar em /content/sirta-ear.ear/sirta-api-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:51,682 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-1) WFLYSRV0059: A entrada do caminho da classe error_prone_annotations-2.2.0.jar em /content/sirta-ear.ear/sirta-api-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:51,682 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-1) WFLYSRV0059: A entrada do caminho da classe j2objc-annotations-1.1.jar em /content/sirta-ear.ear/sirta-api-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:51,682 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-1) WFLYSRV0059: A entrada do caminho da classe animal-sniffer-annotations-1.17.jar em /content/sirta-ear.ear/sirta-api-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:51,699 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-1) WFLYSRV0059: A entrada do caminho da classe toolbox.jar em /content/sirta-ear.ear/sirta-api-06.68.01.04.war/WEB-INF/lib/itext-2.0.8.jar não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:51,699 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-1) WFLYSRV0059: A entrada do caminho da classe bcmail-jdk14-138.jar em /content/sirta-ear.ear/sirta-api-06.68.01.04.war/WEB-INF/lib/itext-2.0.8.jar não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:51,699 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-1) WFLYSRV0059: A entrada do caminho da classe bcprov-jdk14-138.jar em /content/sirta-ear.ear/sirta-api-06.68.01.04.war/WEB-INF/lib/itext-2.0.8.jar não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:51,724 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-4) WFLYSRV0059: A entrada do caminho da classe swagger-jaxrs-1.6.4.jar em /content/sirta-ear.ear/sirta-api-tarifa-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:51,725 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-4) WFLYSRV0059: A entrada do caminho da classe jackson-databind-2.11.1.jar em /content/sirta-ear.ear/sirta-api-tarifa-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:51,725 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-4) WFLYSRV0059: A entrada do caminho da classe jackson-core-2.11.1.jar em /content/sirta-ear.ear/sirta-api-tarifa-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:51,725 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-4) WFLYSRV0059: A entrada do caminho da classe swagger-core-1.6.4.jar em /content/sirta-ear.ear/sirta-api-tarifa-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:51,725 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-4) WFLYSRV0059: A entrada do caminho da classe commons-lang3-3.2.1.jar em /content/sirta-ear.ear/sirta-api-tarifa-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:51,725 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-4) WFLYSRV0059: A entrada do caminho da classe slf4j-api-1.7.22.jar em /content/sirta-ear.ear/sirta-api-tarifa-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:51,725 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-4) WFLYSRV0059: A entrada do caminho da classe jackson-dataformat-yaml-2.11.1.jar em /content/sirta-ear.ear/sirta-api-tarifa-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:51,725 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-4) WFLYSRV0059: A entrada do caminho da classe snakeyaml-1.26.jar em /content/sirta-ear.ear/sirta-api-tarifa-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:51,725 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-4) WFLYSRV0059: A entrada do caminho da classe swagger-models-1.6.4.jar em /content/sirta-ear.ear/sirta-api-tarifa-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:51,725 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-4) WFLYSRV0059: A entrada do caminho da classe swagger-annotations-1.6.4.jar em /content/sirta-ear.ear/sirta-api-tarifa-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:51,725 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-4) WFLYSRV0059: A entrada do caminho da classe validation-api-1.1.0.Final.jar em /content/sirta-ear.ear/sirta-api-tarifa-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:51,725 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-4) WFLYSRV0059: A entrada do caminho da classe reflections-0.9.11.jar em /content/sirta-ear.ear/sirta-api-tarifa-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:51,725 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-4) WFLYSRV0059: A entrada do caminho da classe javassist-3.21.0-GA.jar em /content/sirta-ear.ear/sirta-api-tarifa-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:51,725 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-4) WFLYSRV0059: A entrada do caminho da classe guava-27.0.1-android.jar em /content/sirta-ear.ear/sirta-api-tarifa-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:51,725 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-4) WFLYSRV0059: A entrada do caminho da classe failureaccess-1.0.1.jar em /content/sirta-ear.ear/sirta-api-tarifa-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:51,725 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-4) WFLYSRV0059: A entrada do caminho da classe listenablefuture-9999.0-empty-to-avoid-conflict-with-guava.jar em /content/sirta-ear.ear/sirta-api-tarifa-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:51,725 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-4) WFLYSRV0059: A entrada do caminho da classe jsr305-3.0.2.jar em /content/sirta-ear.ear/sirta-api-tarifa-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:51,726 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-4) WFLYSRV0059: A entrada do caminho da classe checker-compat-qual-2.5.2.jar em /content/sirta-ear.ear/sirta-api-tarifa-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:51,726 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-4) WFLYSRV0059: A entrada do caminho da classe error_prone_annotations-2.2.0.jar em /content/sirta-ear.ear/sirta-api-tarifa-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:51,726 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-4) WFLYSRV0059: A entrada do caminho da classe j2objc-annotations-1.1.jar em /content/sirta-ear.ear/sirta-api-tarifa-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:51,726 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-4) WFLYSRV0059: A entrada do caminho da classe animal-sniffer-annotations-1.17.jar em /content/sirta-ear.ear/sirta-api-tarifa-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:51,726 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-4) WFLYSRV0059: A entrada do caminho da classe javax.json-1.0.4.jar em /content/sirta-ear.ear/sirta-api-tarifa-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:51,726 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-4) WFLYSRV0059: A entrada do caminho da classe xmlbeans-2.5.0.jar em /content/sirta-ear.ear/sirta-api-tarifa-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:51,726 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-4) WFLYSRV0059: A entrada do caminho da classe stax-api-1.0.1.jar em /content/sirta-ear.ear/sirta-api-tarifa-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:51,726 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-4) WFLYSRV0059: A entrada do caminho da classe itext-2.0.8.jar em /content/sirta-ear.ear/sirta-api-tarifa-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:51,726 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-4) WFLYSRV0059: A entrada do caminho da classe poi-3.10-FINAL.jar em /content/sirta-ear.ear/sirta-api-tarifa-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:51,758 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-4) WFLYSRV0059: A entrada do caminho da classe toolbox.jar em /content/sirta-ear.ear/sirta-api-tarifa-06.68.01.04.war/WEB-INF/lib/itext-2.0.8.jar não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:51,762 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-4) WFLYSRV0059: A entrada do caminho da classe bcmail-jdk14-138.jar em /content/sirta-ear.ear/sirta-api-tarifa-06.68.01.04.war/WEB-INF/lib/itext-2.0.8.jar não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:51,762 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-4) WFLYSRV0059: A entrada do caminho da classe bcprov-jdk14-138.jar em /content/sirta-ear.ear/sirta-api-tarifa-06.68.01.04.war/WEB-INF/lib/itext-2.0.8.jar não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,616 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-2) WFLYSRV0059: A entrada do caminho da classe javax.json-1.0.4.jar em /content/sirta-ear.ear/sirta-api-ura-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,616 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-2) WFLYSRV0059: A entrada do caminho da classe xmlbeans-2.5.0.jar em /content/sirta-ear.ear/sirta-api-ura-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,616 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-2) WFLYSRV0059: A entrada do caminho da classe stax-api-1.0.1.jar em /content/sirta-ear.ear/sirta-api-ura-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,616 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-2) WFLYSRV0059: A entrada do caminho da classe itext-2.0.8.jar em /content/sirta-ear.ear/sirta-api-ura-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,616 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-2) WFLYSRV0059: A entrada do caminho da classe poi-3.10-FINAL.jar em /content/sirta-ear.ear/sirta-api-ura-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,616 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-2) WFLYSRV0059: A entrada do caminho da classe jjwt-0.9.1.jar em /content/sirta-ear.ear/sirta-api-ura-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,616 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-2) WFLYSRV0059: A entrada do caminho da classe jackson-databind-2.9.6.jar em /content/sirta-ear.ear/sirta-api-ura-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,616 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-2) WFLYSRV0059: A entrada do caminho da classe jackson-core-2.9.6.jar em /content/sirta-ear.ear/sirta-api-ura-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,617 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-2) WFLYSRV0059: A entrada do caminho da classe swagger-jaxrs-1.6.4.jar em /content/sirta-ear.ear/sirta-api-ura-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,617 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-2) WFLYSRV0059: A entrada do caminho da classe swagger-core-1.6.4.jar em /content/sirta-ear.ear/sirta-api-ura-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,617 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-2) WFLYSRV0059: A entrada do caminho da classe commons-lang3-3.2.1.jar em /content/sirta-ear.ear/sirta-api-ura-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,617 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-2) WFLYSRV0059: A entrada do caminho da classe slf4j-api-1.7.22.jar em /content/sirta-ear.ear/sirta-api-ura-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,617 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-2) WFLYSRV0059: A entrada do caminho da classe jackson-dataformat-yaml-2.11.1.jar em /content/sirta-ear.ear/sirta-api-ura-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,617 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-2) WFLYSRV0059: A entrada do caminho da classe snakeyaml-1.26.jar em /content/sirta-ear.ear/sirta-api-ura-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,617 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-2) WFLYSRV0059: A entrada do caminho da classe swagger-models-1.6.4.jar em /content/sirta-ear.ear/sirta-api-ura-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,617 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-2) WFLYSRV0059: A entrada do caminho da classe swagger-annotations-1.6.4.jar em /content/sirta-ear.ear/sirta-api-ura-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,617 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-2) WFLYSRV0059: A entrada do caminho da classe validation-api-1.1.0.Final.jar em /content/sirta-ear.ear/sirta-api-ura-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,617 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-2) WFLYSRV0059: A entrada do caminho da classe reflections-0.9.11.jar em /content/sirta-ear.ear/sirta-api-ura-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,617 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-2) WFLYSRV0059: A entrada do caminho da classe javassist-3.21.0-GA.jar em /content/sirta-ear.ear/sirta-api-ura-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,617 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-2) WFLYSRV0059: A entrada do caminho da classe guava-27.0.1-android.jar em /content/sirta-ear.ear/sirta-api-ura-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,617 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-2) WFLYSRV0059: A entrada do caminho da classe failureaccess-1.0.1.jar em /content/sirta-ear.ear/sirta-api-ura-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,617 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-2) WFLYSRV0059: A entrada do caminho da classe listenablefuture-9999.0-empty-to-avoid-conflict-with-guava.jar em /content/sirta-ear.ear/sirta-api-ura-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,617 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-2) WFLYSRV0059: A entrada do caminho da classe jsr305-3.0.2.jar em /content/sirta-ear.ear/sirta-api-ura-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,617 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-2) WFLYSRV0059: A entrada do caminho da classe checker-compat-qual-2.5.2.jar em /content/sirta-ear.ear/sirta-api-ura-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,617 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-2) WFLYSRV0059: A entrada do caminho da classe error_prone_annotations-2.2.0.jar em /content/sirta-ear.ear/sirta-api-ura-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,617 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-2) WFLYSRV0059: A entrada do caminho da classe j2objc-annotations-1.1.jar em /content/sirta-ear.ear/sirta-api-ura-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,617 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-2) WFLYSRV0059: A entrada do caminho da classe animal-sniffer-annotations-1.17.jar em /content/sirta-ear.ear/sirta-api-ura-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,626 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-2) WFLYSRV0059: A entrada do caminho da classe toolbox.jar em /content/sirta-ear.ear/sirta-api-ura-06.68.01.04.war/WEB-INF/lib/itext-2.0.8.jar não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,626 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-2) WFLYSRV0059: A entrada do caminho da classe bcmail-jdk14-138.jar em /content/sirta-ear.ear/sirta-api-ura-06.68.01.04.war/WEB-INF/lib/itext-2.0.8.jar não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,626 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-2) WFLYSRV0059: A entrada do caminho da classe bcprov-jdk14-138.jar em /content/sirta-ear.ear/sirta-api-ura-06.68.01.04.war/WEB-INF/lib/itext-2.0.8.jar não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,631 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-3) WFLYSRV0059: A entrada do caminho da classe swagger-jaxrs-1.5.7.jar em /content/sirta-ear.ear/sirta-web-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,631 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-3) WFLYSRV0059: A entrada do caminho da classe jackson-dataformat-yaml-2.4.5.jar em /content/sirta-ear.ear/sirta-web-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,631 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-3) WFLYSRV0059: A entrada do caminho da classe jackson-core-2.4.5.jar em /content/sirta-ear.ear/sirta-web-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,632 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-3) WFLYSRV0059: A entrada do caminho da classe snakeyaml-1.12.jar em /content/sirta-ear.ear/sirta-web-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,632 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-3) WFLYSRV0059: A entrada do caminho da classe jackson-dataformat-xml-2.4.5.jar em /content/sirta-ear.ear/sirta-web-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,632 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-3) WFLYSRV0059: A entrada do caminho da classe jackson-databind-2.4.5.jar em /content/sirta-ear.ear/sirta-web-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,632 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-3) WFLYSRV0059: A entrada do caminho da classe jackson-module-jaxb-annotations-2.4.5.jar em /content/sirta-ear.ear/sirta-web-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,632 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-3) WFLYSRV0059: A entrada do caminho da classe stax2-api-3.1.4.jar em /content/sirta-ear.ear/sirta-web-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,632 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-3) WFLYSRV0059: A entrada do caminho da classe swagger-core-1.5.7.jar em /content/sirta-ear.ear/sirta-web-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,632 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-3) WFLYSRV0059: A entrada do caminho da classe swagger-models-1.5.7.jar em /content/sirta-ear.ear/sirta-web-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,632 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-3) WFLYSRV0059: A entrada do caminho da classe swagger-annotations-1.5.7.jar em /content/sirta-ear.ear/sirta-web-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,632 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-3) WFLYSRV0059: A entrada do caminho da classe reflections-0.9.10.jar em /content/sirta-ear.ear/sirta-web-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,632 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-3) WFLYSRV0059: A entrada do caminho da classe javassist-3.19.0-GA.jar em /content/sirta-ear.ear/sirta-web-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,632 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-3) WFLYSRV0059: A entrada do caminho da classe annotations-2.0.1.jar em /content/sirta-ear.ear/sirta-web-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,632 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-3) WFLYSRV0059: A entrada do caminho da classe guava-18.0.jar em /content/sirta-ear.ear/sirta-web-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,632 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-3) WFLYSRV0059: A entrada do caminho da classe jackson-jaxrs-json-provider-2.4.5.jar em /content/sirta-ear.ear/sirta-web-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,632 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-3) WFLYSRV0059: A entrada do caminho da classe jackson-jaxrs-base-2.4.5.jar em /content/sirta-ear.ear/sirta-web-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,632 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-3) WFLYSRV0059: A entrada do caminho da classe swagger-core-1.5.1-M2.jar em /content/sirta-ear.ear/sirta-web-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,632 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-3) WFLYSRV0059: A entrada do caminho da classe commons-lang3-3.2.1.jar em /content/sirta-ear.ear/sirta-web-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,632 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-3) WFLYSRV0059: A entrada do caminho da classe slf4j-api-1.6.3.jar em /content/sirta-ear.ear/sirta-web-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,632 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-3) WFLYSRV0059: A entrada do caminho da classe jackson-datatype-joda-2.4.2.jar em /content/sirta-ear.ear/sirta-web-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,632 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-3) WFLYSRV0059: A entrada do caminho da classe joda-time-2.2.jar em /content/sirta-ear.ear/sirta-web-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,632 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-3) WFLYSRV0059: A entrada do caminho da classe swagger-models-1.5.1-M2.jar em /content/sirta-ear.ear/sirta-web-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,633 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-3) WFLYSRV0059: A entrada do caminho da classe swagger-annotations-1.5.1-M2.jar em /content/sirta-ear.ear/sirta-web-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,633 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-3) WFLYSRV0059: A entrada do caminho da classe validation-api-1.1.0.Final.jar em /content/sirta-ear.ear/sirta-web-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,633 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-3) WFLYSRV0059: A entrada do caminho da classe javax.json-1.0.4.jar em /content/sirta-ear.ear/sirta-web-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,633 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-3) WFLYSRV0059: A entrada do caminho da classe xmlbeans-2.5.0.jar em /content/sirta-ear.ear/sirta-web-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,633 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-3) WFLYSRV0059: A entrada do caminho da classe stax-api-1.0.1.jar em /content/sirta-ear.ear/sirta-web-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,633 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-3) WFLYSRV0059: A entrada do caminho da classe itextpdf-5.5.7.jar em /content/sirta-ear.ear/sirta-web-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,633 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-3) WFLYSRV0059: A entrada do caminho da classe poi-3.10-FINAL.jar em /content/sirta-ear.ear/sirta-web-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,642 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-1) WFLYSRV0059: A entrada do caminho da classe swagger-jaxrs-1.6.4.jar em /content/sirta-ear.ear/sirta-api-pix-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,642 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-1) WFLYSRV0059: A entrada do caminho da classe jackson-databind-2.11.1.jar em /content/sirta-ear.ear/sirta-api-pix-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,642 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-1) WFLYSRV0059: A entrada do caminho da classe jackson-core-2.11.1.jar em /content/sirta-ear.ear/sirta-api-pix-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,643 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-1) WFLYSRV0059: A entrada do caminho da classe swagger-core-1.6.4.jar em /content/sirta-ear.ear/sirta-api-pix-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,644 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-1) WFLYSRV0059: A entrada do caminho da classe commons-lang3-3.2.1.jar em /content/sirta-ear.ear/sirta-api-pix-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,644 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-1) WFLYSRV0059: A entrada do caminho da classe slf4j-api-1.7.22.jar em /content/sirta-ear.ear/sirta-api-pix-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,644 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-1) WFLYSRV0059: A entrada do caminho da classe jackson-dataformat-yaml-2.11.1.jar em /content/sirta-ear.ear/sirta-api-pix-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,644 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-1) WFLYSRV0059: A entrada do caminho da classe snakeyaml-1.26.jar em /content/sirta-ear.ear/sirta-api-pix-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,644 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-1) WFLYSRV0059: A entrada do caminho da classe swagger-models-1.6.4.jar em /content/sirta-ear.ear/sirta-api-pix-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,644 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-1) WFLYSRV0059: A entrada do caminho da classe swagger-annotations-1.6.4.jar em /content/sirta-ear.ear/sirta-api-pix-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,644 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-1) WFLYSRV0059: A entrada do caminho da classe validation-api-1.1.0.Final.jar em /content/sirta-ear.ear/sirta-api-pix-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,644 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-1) WFLYSRV0059: A entrada do caminho da classe reflections-0.9.11.jar em /content/sirta-ear.ear/sirta-api-pix-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,644 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-1) WFLYSRV0059: A entrada do caminho da classe javassist-3.21.0-GA.jar em /content/sirta-ear.ear/sirta-api-pix-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,644 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-1) WFLYSRV0059: A entrada do caminho da classe guava-27.0.1-android.jar em /content/sirta-ear.ear/sirta-api-pix-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,644 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-1) WFLYSRV0059: A entrada do caminho da classe failureaccess-1.0.1.jar em /content/sirta-ear.ear/sirta-api-pix-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,644 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-1) WFLYSRV0059: A entrada do caminho da classe listenablefuture-9999.0-empty-to-avoid-conflict-with-guava.jar em /content/sirta-ear.ear/sirta-api-pix-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,644 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-1) WFLYSRV0059: A entrada do caminho da classe jsr305-3.0.2.jar em /content/sirta-ear.ear/sirta-api-pix-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,644 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-1) WFLYSRV0059: A entrada do caminho da classe checker-compat-qual-2.5.2.jar em /content/sirta-ear.ear/sirta-api-pix-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,644 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-1) WFLYSRV0059: A entrada do caminho da classe error_prone_annotations-2.2.0.jar em /content/sirta-ear.ear/sirta-api-pix-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,644 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-1) WFLYSRV0059: A entrada do caminho da classe j2objc-annotations-1.1.jar em /content/sirta-ear.ear/sirta-api-pix-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,644 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-1) WFLYSRV0059: A entrada do caminho da classe animal-sniffer-annotations-1.17.jar em /content/sirta-ear.ear/sirta-api-pix-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,644 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-1) WFLYSRV0059: A entrada do caminho da classe javax.json-1.0.4.jar em /content/sirta-ear.ear/sirta-api-pix-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,644 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-1) WFLYSRV0059: A entrada do caminho da classe xmlbeans-2.5.0.jar em /content/sirta-ear.ear/sirta-api-pix-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,644 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-1) WFLYSRV0059: A entrada do caminho da classe stax-api-1.0.1.jar em /content/sirta-ear.ear/sirta-api-pix-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,644 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-1) WFLYSRV0059: A entrada do caminho da classe itext-2.0.8.jar em /content/sirta-ear.ear/sirta-api-pix-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,644 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-1) WFLYSRV0059: A entrada do caminho da classe poi-3.10-FINAL.jar em /content/sirta-ear.ear/sirta-api-pix-06.68.01.04.war não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,657 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-1) WFLYSRV0059: A entrada do caminho da classe toolbox.jar em /content/sirta-ear.ear/sirta-api-pix-06.68.01.04.war/WEB-INF/lib/itext-2.0.8.jar não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,657 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-1) WFLYSRV0059: A entrada do caminho da classe bcmail-jdk14-138.jar em /content/sirta-ear.ear/sirta-api-pix-06.68.01.04.war/WEB-INF/lib/itext-2.0.8.jar não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,657 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-1) WFLYSRV0059: A entrada do caminho da classe bcprov-jdk14-138.jar em /content/sirta-ear.ear/sirta-api-pix-06.68.01.04.war/WEB-INF/lib/itext-2.0.8.jar não direciona a um jar válido para a referência do caminho da classe.
2026-11-30 14:50:52,767 INFO  [org.jboss.as.jpa] (MSC service thread 1-4) WFLYJPA0002: Ler persistence.xml para sirta-persistence-unit
2026-11-30 14:50:53,193 INFO  [org.jipijapa] (MSC service thread 1-2) JIPIORMV53020253: Cache de segundo nível habilitado para sirta-ear.ear/sirta-ejb-06.68.01.04.jar#sirta-persistence-unit
2026-11-30 14:50:53,326 INFO  [org.jboss.weld.deployer] (MSC service thread 1-3) WFLYWELD0003: Processando da implantação weld sirta-ear.ear
2026-11-30 14:50:53,346 WARN  [org.hibernate.validator.internal.engine.ValidatorFactoryImpl] (MSC service thread 1-3) HV000258: Expression Language interpolation features are not explicitly enabled/disabled. Use 'ORG_HIBERNATE_VALIDATOR_EXPRESSION_LANGUAGE_ENABLED' environment variable, or 'org.hibernate.validator.expressionLanguageEnabled' system property to define the behavior. Defaulting to expression language features being disabled.
2026-11-30 14:50:53,350 INFO  [org.jboss.weld.deployer] (MSC service thread 1-2) WFLYWELD0003: Processando da implantação weld sirta-api-tarifa-06.68.01.04.war
2026-11-30 14:50:53,363 INFO  [org.jboss.weld.deployer] (MSC service thread 1-3) WFLYWELD0003: Processando da implantação weld sirta-api-ura-06.68.01.04.war
2026-11-30 14:50:53,364 INFO  [org.jboss.weld.deployer] (MSC service thread 1-4) WFLYWELD0003: Processando da implantação weld sirta-api-06.68.01.04.war
2026-11-30 14:50:53,364 INFO  [org.jboss.weld.deployer] (MSC service thread 1-1) WFLYWELD0003: Processando da implantação weld sirta-api-pix-06.68.01.04.war
2026-11-30 14:50:53,431 INFO  [org.jboss.weld.deployer] (MSC service thread 1-4) WFLYWELD0003: Processando da implantação weld sibar-ejb-06.68.01.04.jar
2026-11-30 14:50:53,442 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-4) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'SidJmsServiceBean' na unidade de implementação 'subdeployment "sibar-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sibar-ejb-06.68.01.04/SidJmsServiceBean!br.gov.caixa.sibar.service.SidJmsService
        java:app/sibar-ejb-06.68.01.04/SidJmsServiceBean!br.gov.caixa.sibar.service.SidJmsService
        java:module/SidJmsServiceBean!br.gov.caixa.sibar.service.SidJmsService
        java:global/sirta-ear/sibar-ejb-06.68.01.04/SidJmsServiceBean
        java:app/sibar-ejb-06.68.01.04/SidJmsServiceBean
        java:module/SidJmsServiceBean

2026-11-30 14:50:53,443 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-4) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'Sid02Client' na unidade de implementação 'subdeployment "sibar-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sibar-ejb-06.68.01.04/Sid02Client!br.gov.caixa.sibar.client.Sid02Client
        java:app/sibar-ejb-06.68.01.04/Sid02Client!br.gov.caixa.sibar.client.Sid02Client
        java:module/Sid02Client!br.gov.caixa.sibar.client.Sid02Client
        java:global/sirta-ear/sibar-ejb-06.68.01.04/Sid02Client
        java:app/sibar-ejb-06.68.01.04/Sid02Client
        java:module/Sid02Client

2026-11-30 14:50:53,445 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-4) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'ConsultaCPFServiceBean' na unidade de implementação 'subdeployment "sibar-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sibar-ejb-06.68.01.04/ConsultaCPFServiceBean!br.gov.caixa.sibar.service.ConsultaCPFService
        java:app/sibar-ejb-06.68.01.04/ConsultaCPFServiceBean!br.gov.caixa.sibar.service.ConsultaCPFService
        java:module/ConsultaCPFServiceBean!br.gov.caixa.sibar.service.ConsultaCPFService
        java:global/sirta-ear/sibar-ejb-06.68.01.04/ConsultaCPFServiceBean
        java:app/sibar-ejb-06.68.01.04/ConsultaCPFServiceBean
        java:module/ConsultaCPFServiceBean

2026-11-30 14:50:53,446 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-4) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'Sid01Client' na unidade de implementação 'subdeployment "sibar-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sibar-ejb-06.68.01.04/Sid01Client!br.gov.caixa.sibar.client.Sid01Client
        java:app/sibar-ejb-06.68.01.04/Sid01Client!br.gov.caixa.sibar.client.Sid01Client
        java:module/Sid01Client!br.gov.caixa.sibar.client.Sid01Client
        java:global/sirta-ear/sibar-ejb-06.68.01.04/Sid01Client
        java:app/sibar-ejb-06.68.01.04/Sid01Client
        java:module/Sid01Client

2026-11-30 14:50:53,446 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-4) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'SicliServiceBean' na unidade de implementação 'subdeployment "sibar-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sibar-ejb-06.68.01.04/SicliServiceBean!br.gov.caixa.sibar.service.SicliService
        java:app/sibar-ejb-06.68.01.04/SicliServiceBean!br.gov.caixa.sibar.service.SicliService
        java:module/SicliServiceBean!br.gov.caixa.sibar.service.SicliService
        java:global/sirta-ear/sibar-ejb-06.68.01.04/SicliServiceBean
        java:app/sibar-ejb-06.68.01.04/SicliServiceBean
        java:module/SicliServiceBean

2026-11-30 14:50:53,446 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-4) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'SidServiceBean' na unidade de implementação 'subdeployment "sibar-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sibar-ejb-06.68.01.04/SidServiceBean!br.gov.caixa.sibar.service.SidService
        java:app/sibar-ejb-06.68.01.04/SidServiceBean!br.gov.caixa.sibar.service.SidService
        java:module/SidServiceBean!br.gov.caixa.sibar.service.SidService
        java:global/sirta-ear/sibar-ejb-06.68.01.04/SidServiceBean
        java:app/sibar-ejb-06.68.01.04/SidServiceBean
        java:module/SidServiceBean

2026-11-30 14:50:53,446 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-4) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'SicliJmsServiceBean' na unidade de implementação 'subdeployment "sibar-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sibar-ejb-06.68.01.04/SicliJmsServiceBean!br.gov.caixa.sibar.service.SicliJmsService
        java:app/sibar-ejb-06.68.01.04/SicliJmsServiceBean!br.gov.caixa.sibar.service.SicliJmsService
        java:module/SicliJmsServiceBean!br.gov.caixa.sibar.service.SicliJmsService
        java:global/sirta-ear/sibar-ejb-06.68.01.04/SicliJmsServiceBean
        java:app/sibar-ejb-06.68.01.04/SicliJmsServiceBean
        java:module/SicliJmsServiceBean

2026-11-30 14:50:53,497 INFO  [org.jboss.weld.deployer] (MSC service thread 1-2) WFLYWELD0003: Processando da implantação weld sirta-web-06.68.01.04.war
2026-11-30 14:50:53,505 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'MontaCachevisaoCampanha' na unidade de implementação 'subdeployment "sirta-web-06.68.01.04.war" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-web-06.68.01.04/MontaCachevisaoCampanha!br.gov.caixa.sirta.action.MontaCachevisaoCampanha
        java:app/sirta-web-06.68.01.04/MontaCachevisaoCampanha!br.gov.caixa.sirta.action.MontaCachevisaoCampanha
        java:module/MontaCachevisaoCampanha!br.gov.caixa.sirta.action.MontaCachevisaoCampanha
        java:global/sirta-ear/sirta-web-06.68.01.04/MontaCachevisaoCampanha
        java:app/sirta-web-06.68.01.04/MontaCachevisaoCampanha
        java:module/MontaCachevisaoCampanha

2026-11-30 14:50:53,507 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-2) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'InitDatabase' na unidade de implementação 'subdeployment "sirta-web-06.68.01.04.war" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-web-06.68.01.04/InitDatabase!br.gov.caixa.sirta.action.InitDatabase
        java:app/sirta-web-06.68.01.04/InitDatabase!br.gov.caixa.sirta.action.InitDatabase
        java:module/InitDatabase!br.gov.caixa.sirta.action.InitDatabase
        java:global/sirta-ear/sirta-web-06.68.01.04/InitDatabase
        java:app/sirta-web-06.68.01.04/InitDatabase
        java:module/InitDatabase

2026-11-30 14:50:53,605 INFO  [org.jboss.weld.deployer] (MSC service thread 1-3) WFLYWELD0003: Processando da implantação weld sirta-ejb-06.68.01.04.jar
2026-11-30 14:50:53,608 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'CanalAtendimentoBean' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/CanalAtendimentoBean!br.gov.caixa.sirta.service.CanalAtendimentoService
        java:app/sirta-ejb-06.68.01.04/CanalAtendimentoBean!br.gov.caixa.sirta.service.CanalAtendimentoService
        java:module/CanalAtendimentoBean!br.gov.caixa.sirta.service.CanalAtendimentoService
        java:global/sirta-ear/sirta-ejb-06.68.01.04/CanalAtendimentoBean
        java:app/sirta-ejb-06.68.01.04/CanalAtendimentoBean
        java:module/CanalAtendimentoBean

2026-11-30 14:50:53,608 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'FeriadoServiceBean' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/FeriadoServiceBean!br.gov.caixa.sirta.service.FeriadoService
        java:app/sirta-ejb-06.68.01.04/FeriadoServiceBean!br.gov.caixa.sirta.service.FeriadoService
        java:module/FeriadoServiceBean!br.gov.caixa.sirta.service.FeriadoService
        java:global/sirta-ear/sirta-ejb-06.68.01.04/FeriadoServiceBean
        java:app/sirta-ejb-06.68.01.04/FeriadoServiceBean
        java:module/FeriadoServiceBean

2026-11-30 14:50:53,609 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'TipoMensagemSIACCDao' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/TipoMensagemSIACCDao!br.gov.caixa.sirta.dao.TipoMensagemSIACCDao
        java:app/sirta-ejb-06.68.01.04/TipoMensagemSIACCDao!br.gov.caixa.sirta.dao.TipoMensagemSIACCDao
        java:module/TipoMensagemSIACCDao!br.gov.caixa.sirta.dao.TipoMensagemSIACCDao
        java:global/sirta-ear/sirta-ejb-06.68.01.04/TipoMensagemSIACCDao
        java:app/sirta-ejb-06.68.01.04/TipoMensagemSIACCDao
        java:module/TipoMensagemSIACCDao

2026-11-30 14:50:53,609 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'RelatorioAnaliticoEventosContabeisCampanhaServiceBean' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/RelatorioAnaliticoEventosContabeisCampanhaServiceBean!br.gov.caixa.sirta.service.RelatorioAnaliticoEventosContabeisCampanhaService
        java:app/sirta-ejb-06.68.01.04/RelatorioAnaliticoEventosContabeisCampanhaServiceBean!br.gov.caixa.sirta.service.RelatorioAnaliticoEventosContabeisCampanhaService
        java:module/RelatorioAnaliticoEventosContabeisCampanhaServiceBean!br.gov.caixa.sirta.service.RelatorioAnaliticoEventosContabeisCampanhaService
        java:global/sirta-ear/sirta-ejb-06.68.01.04/RelatorioAnaliticoEventosContabeisCampanhaServiceBean
        java:app/sirta-ejb-06.68.01.04/RelatorioAnaliticoEventosContabeisCampanhaServiceBean
        java:module/RelatorioAnaliticoEventosContabeisCampanhaServiceBean

2026-11-30 14:50:53,609 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'HistoricoLancamentoDao' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/HistoricoLancamentoDao!br.gov.caixa.sirta.dao.HistoricoLancamentoDao
        java:app/sirta-ejb-06.68.01.04/HistoricoLancamentoDao!br.gov.caixa.sirta.dao.HistoricoLancamentoDao
        java:module/HistoricoLancamentoDao!br.gov.caixa.sirta.dao.HistoricoLancamentoDao
        java:global/sirta-ear/sirta-ejb-06.68.01.04/HistoricoLancamentoDao
        java:app/sirta-ejb-06.68.01.04/HistoricoLancamentoDao
        java:module/HistoricoLancamentoDao

2026-11-30 14:50:53,609 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'DetalheMovimentoAuditoriaPorModuloConfEmailPublicacao' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloConfEmailPublicacao!br.gov.caixa.sirta.to.DetalheMovimentoAuditoriaPorModulo
        java:app/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloConfEmailPublicacao!br.gov.caixa.sirta.to.DetalheMovimentoAuditoriaPorModulo
        java:module/DetalheMovimentoAuditoriaPorModuloConfEmailPublicacao!br.gov.caixa.sirta.to.DetalheMovimentoAuditoriaPorModulo
        java:global/sirta-ear/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloConfEmailPublicacao
        java:app/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloConfEmailPublicacao
        java:module/DetalheMovimentoAuditoriaPorModuloConfEmailPublicacao

2026-11-30 14:50:53,609 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'FaixaHistoricoExtratoDao' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/FaixaHistoricoExtratoDao!br.gov.caixa.sirta.dao.FaixaHistoricoExtratoDao
        java:app/sirta-ejb-06.68.01.04/FaixaHistoricoExtratoDao!br.gov.caixa.sirta.dao.FaixaHistoricoExtratoDao
        java:module/FaixaHistoricoExtratoDao!br.gov.caixa.sirta.dao.FaixaHistoricoExtratoDao
        java:global/sirta-ear/sirta-ejb-06.68.01.04/FaixaHistoricoExtratoDao
        java:app/sirta-ejb-06.68.01.04/FaixaHistoricoExtratoDao
        java:module/FaixaHistoricoExtratoDao

2026-11-30 14:50:53,609 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'MensagemPublicacaoExtraBean' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/MensagemPublicacaoExtraBean!br.gov.caixa.sirta.service.MensagemPublicacaoExtraService
        java:app/sirta-ejb-06.68.01.04/MensagemPublicacaoExtraBean!br.gov.caixa.sirta.service.MensagemPublicacaoExtraService
        java:module/MensagemPublicacaoExtraBean!br.gov.caixa.sirta.service.MensagemPublicacaoExtraService
        java:global/sirta-ear/sirta-ejb-06.68.01.04/MensagemPublicacaoExtraBean
        java:app/sirta-ejb-06.68.01.04/MensagemPublicacaoExtraBean
        java:module/MensagemPublicacaoExtraBean

2026-11-30 14:50:53,609 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'TarifaServicoDao' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/TarifaServicoDao!br.gov.caixa.sirta.dao.TarifaServicoDao
        java:app/sirta-ejb-06.68.01.04/TarifaServicoDao!br.gov.caixa.sirta.dao.TarifaServicoDao
        java:module/TarifaServicoDao!br.gov.caixa.sirta.dao.TarifaServicoDao
        java:global/sirta-ear/sirta-ejb-06.68.01.04/TarifaServicoDao
        java:app/sirta-ejb-06.68.01.04/TarifaServicoDao
        java:module/TarifaServicoDao

2026-11-30 14:50:53,609 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'ReenvioTarifaServiceBean' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/ReenvioTarifaServiceBean!br.gov.caixa.sirta.service.ReenvioTarifaService
        java:app/sirta-ejb-06.68.01.04/ReenvioTarifaServiceBean!br.gov.caixa.sirta.service.ReenvioTarifaService
        java:module/ReenvioTarifaServiceBean!br.gov.caixa.sirta.service.ReenvioTarifaService
        java:global/sirta-ear/sirta-ejb-06.68.01.04/ReenvioTarifaServiceBean
        java:app/sirta-ejb-06.68.01.04/ReenvioTarifaServiceBean
        java:module/ReenvioTarifaServiceBean

2026-11-30 14:50:53,609 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'SispiProcessamentoSchedule' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/SispiProcessamentoSchedule!br.gov.caixa.sirta.service.SispiProcessamentoSchedule
        java:app/sirta-ejb-06.68.01.04/SispiProcessamentoSchedule!br.gov.caixa.sirta.service.SispiProcessamentoSchedule
        java:module/SispiProcessamentoSchedule!br.gov.caixa.sirta.service.SispiProcessamentoSchedule
        java:global/sirta-ear/sirta-ejb-06.68.01.04/SispiProcessamentoSchedule
        java:app/sirta-ejb-06.68.01.04/SispiProcessamentoSchedule
        java:module/SispiProcessamentoSchedule

2026-11-30 14:50:53,609 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'MovimentoRegistroDao' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/MovimentoRegistroDao!br.gov.caixa.sirta.dao.MovimentoRegistroDao
        java:app/sirta-ejb-06.68.01.04/MovimentoRegistroDao!br.gov.caixa.sirta.dao.MovimentoRegistroDao
        java:module/MovimentoRegistroDao!br.gov.caixa.sirta.dao.MovimentoRegistroDao
        java:global/sirta-ear/sirta-ejb-06.68.01.04/MovimentoRegistroDao
        java:app/sirta-ejb-06.68.01.04/MovimentoRegistroDao
        java:module/MovimentoRegistroDao

2026-11-30 14:50:53,609 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'ParametrizacaoRoteiroPadraoServiceBean' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/ParametrizacaoRoteiroPadraoServiceBean!br.gov.caixa.sirta.service.ParametrizacaoRoteiroPadraoService
        java:app/sirta-ejb-06.68.01.04/ParametrizacaoRoteiroPadraoServiceBean!br.gov.caixa.sirta.service.ParametrizacaoRoteiroPadraoService
        java:module/ParametrizacaoRoteiroPadraoServiceBean!br.gov.caixa.sirta.service.ParametrizacaoRoteiroPadraoService
        java:global/sirta-ear/sirta-ejb-06.68.01.04/ParametrizacaoRoteiroPadraoServiceBean
        java:app/sirta-ejb-06.68.01.04/ParametrizacaoRoteiroPadraoServiceBean
        java:module/ParametrizacaoRoteiroPadraoServiceBean

2026-11-30 14:50:53,609 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'AreaResponsavelServiceBean' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/AreaResponsavelServiceBean!br.gov.caixa.sirta.service.AreaResponsavelService
        java:app/sirta-ejb-06.68.01.04/AreaResponsavelServiceBean!br.gov.caixa.sirta.service.AreaResponsavelService
        java:module/AreaResponsavelServiceBean!br.gov.caixa.sirta.service.AreaResponsavelService
        java:global/sirta-ear/sirta-ejb-06.68.01.04/AreaResponsavelServiceBean
        java:app/sirta-ejb-06.68.01.04/AreaResponsavelServiceBean
        java:module/AreaResponsavelServiceBean

2026-11-30 14:50:53,609 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'ProdutoServiceBean' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/ProdutoServiceBean!br.gov.caixa.sirta.service.ProdutoService
        java:app/sirta-ejb-06.68.01.04/ProdutoServiceBean!br.gov.caixa.sirta.service.ProdutoService
        java:module/ProdutoServiceBean!br.gov.caixa.sirta.service.ProdutoService
        java:global/sirta-ear/sirta-ejb-06.68.01.04/ProdutoServiceBean
        java:app/sirta-ejb-06.68.01.04/ProdutoServiceBean
        java:module/ProdutoServiceBean

2026-11-30 14:50:53,609 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'IsencaoPixServiceBean' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/IsencaoPixServiceBean!br.gov.caixa.sirta.service.IsencaoPixService
        java:app/sirta-ejb-06.68.01.04/IsencaoPixServiceBean!br.gov.caixa.sirta.service.IsencaoPixService
        java:module/IsencaoPixServiceBean!br.gov.caixa.sirta.service.IsencaoPixService
        java:global/sirta-ear/sirta-ejb-06.68.01.04/IsencaoPixServiceBean
        java:app/sirta-ejb-06.68.01.04/IsencaoPixServiceBean
        java:module/IsencaoPixServiceBean

2026-11-30 14:50:53,609 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'RelatorioAnaliticoGerenciaNacionalDao' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/RelatorioAnaliticoGerenciaNacionalDao!br.gov.caixa.sirta.dao.RelatorioAnaliticoGerenciaNacionalDao
        java:app/sirta-ejb-06.68.01.04/RelatorioAnaliticoGerenciaNacionalDao!br.gov.caixa.sirta.dao.RelatorioAnaliticoGerenciaNacionalDao
        java:module/RelatorioAnaliticoGerenciaNacionalDao!br.gov.caixa.sirta.dao.RelatorioAnaliticoGerenciaNacionalDao
        java:global/sirta-ear/sirta-ejb-06.68.01.04/RelatorioAnaliticoGerenciaNacionalDao
        java:app/sirta-ejb-06.68.01.04/RelatorioAnaliticoGerenciaNacionalDao
        java:module/RelatorioAnaliticoGerenciaNacionalDao

2026-11-30 14:50:53,609 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'IndiceReajusteServiceSelicBean' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/IndiceReajusteServiceSelicBean!br.gov.caixa.sirta.service.IndiceReajusteService
        java:app/sirta-ejb-06.68.01.04/IndiceReajusteServiceSelicBean!br.gov.caixa.sirta.service.IndiceReajusteService
        java:module/IndiceReajusteServiceSelicBean!br.gov.caixa.sirta.service.IndiceReajusteService
        java:global/sirta-ear/sirta-ejb-06.68.01.04/IndiceReajusteServiceSelicBean
        java:app/sirta-ejb-06.68.01.04/IndiceReajusteServiceSelicBean
        java:module/IndiceReajusteServiceSelicBean

2026-11-30 14:50:53,609 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'RelatorioAnaliticoEventosContabeisCampanhaDao' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/RelatorioAnaliticoEventosContabeisCampanhaDao!br.gov.caixa.sirta.dao.RelatorioAnaliticoEventosContabeisCampanhaDao
        java:app/sirta-ejb-06.68.01.04/RelatorioAnaliticoEventosContabeisCampanhaDao!br.gov.caixa.sirta.dao.RelatorioAnaliticoEventosContabeisCampanhaDao
        java:module/RelatorioAnaliticoEventosContabeisCampanhaDao!br.gov.caixa.sirta.dao.RelatorioAnaliticoEventosContabeisCampanhaDao
        java:global/sirta-ear/sirta-ejb-06.68.01.04/RelatorioAnaliticoEventosContabeisCampanhaDao
        java:app/sirta-ejb-06.68.01.04/RelatorioAnaliticoEventosContabeisCampanhaDao
        java:module/RelatorioAnaliticoEventosContabeisCampanhaDao

2026-11-30 14:50:53,609 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'ArquivoServiceBean' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/ArquivoServiceBean!br.gov.caixa.sirta.service.ArquivoService
        java:app/sirta-ejb-06.68.01.04/ArquivoServiceBean!br.gov.caixa.sirta.service.ArquivoService
        java:module/ArquivoServiceBean!br.gov.caixa.sirta.service.ArquivoService
        java:global/sirta-ear/sirta-ejb-06.68.01.04/ArquivoServiceBean
        java:app/sirta-ejb-06.68.01.04/ArquivoServiceBean
        java:module/ArquivoServiceBean

2026-11-30 14:50:53,609 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'LancamentoCampanhaServiceBean' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/LancamentoCampanhaServiceBean!br.gov.caixa.sirta.service.LancamentoCampanhaService
        java:app/sirta-ejb-06.68.01.04/LancamentoCampanhaServiceBean!br.gov.caixa.sirta.service.LancamentoCampanhaService
        java:module/LancamentoCampanhaServiceBean!br.gov.caixa.sirta.service.LancamentoCampanhaService
        java:global/sirta-ear/sirta-ejb-06.68.01.04/LancamentoCampanhaServiceBean
        java:app/sirta-ejb-06.68.01.04/LancamentoCampanhaServiceBean
        java:module/LancamentoCampanhaServiceBean

2026-11-30 14:50:53,609 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'ParametrizacaoRoteiroPadraoDao' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/ParametrizacaoRoteiroPadraoDao!br.gov.caixa.sirta.dao.ParametrizacaoRoteiroPadraoDao
        java:app/sirta-ejb-06.68.01.04/ParametrizacaoRoteiroPadraoDao!br.gov.caixa.sirta.dao.ParametrizacaoRoteiroPadraoDao
        java:module/ParametrizacaoRoteiroPadraoDao!br.gov.caixa.sirta.dao.ParametrizacaoRoteiroPadraoDao
        java:global/sirta-ear/sirta-ejb-06.68.01.04/ParametrizacaoRoteiroPadraoDao
        java:app/sirta-ejb-06.68.01.04/ParametrizacaoRoteiroPadraoDao
        java:module/ParametrizacaoRoteiroPadraoDao

2026-11-30 14:50:53,609 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'GrupoServicoTarifaDao' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/GrupoServicoTarifaDao!br.gov.caixa.sirta.dao.GrupoServicoTarifaDao
        java:app/sirta-ejb-06.68.01.04/GrupoServicoTarifaDao!br.gov.caixa.sirta.dao.GrupoServicoTarifaDao
        java:module/GrupoServicoTarifaDao!br.gov.caixa.sirta.dao.GrupoServicoTarifaDao
        java:global/sirta-ear/sirta-ejb-06.68.01.04/GrupoServicoTarifaDao
        java:app/sirta-ejb-06.68.01.04/GrupoServicoTarifaDao
        java:module/GrupoServicoTarifaDao

2026-11-30 14:50:53,609 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'RelatorioUnidadeArrecadadoraDao' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/RelatorioUnidadeArrecadadoraDao!br.gov.caixa.sirta.dao.RelatorioUnidadeArrecadadoraDao
        java:app/sirta-ejb-06.68.01.04/RelatorioUnidadeArrecadadoraDao!br.gov.caixa.sirta.dao.RelatorioUnidadeArrecadadoraDao
        java:module/RelatorioUnidadeArrecadadoraDao!br.gov.caixa.sirta.dao.RelatorioUnidadeArrecadadoraDao
        java:global/sirta-ear/sirta-ejb-06.68.01.04/RelatorioUnidadeArrecadadoraDao
        java:app/sirta-ejb-06.68.01.04/RelatorioUnidadeArrecadadoraDao
        java:module/RelatorioUnidadeArrecadadoraDao

2026-11-30 14:50:53,609 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'FeriadoDao' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/FeriadoDao!br.gov.caixa.sirta.dao.FeriadoDao
        java:app/sirta-ejb-06.68.01.04/FeriadoDao!br.gov.caixa.sirta.dao.FeriadoDao
        java:module/FeriadoDao!br.gov.caixa.sirta.dao.FeriadoDao
        java:global/sirta-ear/sirta-ejb-06.68.01.04/FeriadoDao
        java:app/sirta-ejb-06.68.01.04/FeriadoDao
        java:module/FeriadoDao

2026-11-30 14:50:53,609 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'UnidadeServiceBean' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/UnidadeServiceBean!br.gov.caixa.sirta.service.UnidadeService
        java:app/sirta-ejb-06.68.01.04/UnidadeServiceBean!br.gov.caixa.sirta.service.UnidadeService
        java:module/UnidadeServiceBean!br.gov.caixa.sirta.service.UnidadeService
        java:global/sirta-ear/sirta-ejb-06.68.01.04/UnidadeServiceBean
        java:app/sirta-ejb-06.68.01.04/UnidadeServiceBean
        java:module/UnidadeServiceBean

2026-11-30 14:50:53,609 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'DetalheMovimentoAuditoriaPorModuloConfGrupoServico' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloConfGrupoServico!br.gov.caixa.sirta.to.DetalheMovimentoAuditoriaPorModulo
        java:app/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloConfGrupoServico!br.gov.caixa.sirta.to.DetalheMovimentoAuditoriaPorModulo
        java:module/DetalheMovimentoAuditoriaPorModuloConfGrupoServico!br.gov.caixa.sirta.to.DetalheMovimentoAuditoriaPorModulo
        java:global/sirta-ear/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloConfGrupoServico
        java:app/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloConfGrupoServico
        java:module/DetalheMovimentoAuditoriaPorModuloConfGrupoServico

2026-11-30 14:50:53,610 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'CanalAtendimentoDao' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/CanalAtendimentoDao!br.gov.caixa.sirta.dao.CanalAtendimentoDao
        java:app/sirta-ejb-06.68.01.04/CanalAtendimentoDao!br.gov.caixa.sirta.dao.CanalAtendimentoDao
        java:module/CanalAtendimentoDao!br.gov.caixa.sirta.dao.CanalAtendimentoDao
        java:global/sirta-ear/sirta-ejb-06.68.01.04/CanalAtendimentoDao
        java:app/sirta-ejb-06.68.01.04/CanalAtendimentoDao
        java:module/CanalAtendimentoDao

2026-11-30 14:50:53,610 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'CampanhaDevolucaoDao' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/CampanhaDevolucaoDao!br.gov.caixa.sirta.dao.CampanhaDevolucaoDao
        java:app/sirta-ejb-06.68.01.04/CampanhaDevolucaoDao!br.gov.caixa.sirta.dao.CampanhaDevolucaoDao
        java:module/CampanhaDevolucaoDao!br.gov.caixa.sirta.dao.CampanhaDevolucaoDao
        java:global/sirta-ear/sirta-ejb-06.68.01.04/CampanhaDevolucaoDao
        java:app/sirta-ejb-06.68.01.04/CampanhaDevolucaoDao
        java:module/CampanhaDevolucaoDao

2026-11-30 14:50:53,610 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'ArquivoCampanhaServiceBean' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/ArquivoCampanhaServiceBean!br.gov.caixa.sirta.service.ArquivoCampanhaService
        java:app/sirta-ejb-06.68.01.04/ArquivoCampanhaServiceBean!br.gov.caixa.sirta.service.ArquivoCampanhaService
        java:module/ArquivoCampanhaServiceBean!br.gov.caixa.sirta.service.ArquivoCampanhaService
        java:global/sirta-ear/sirta-ejb-06.68.01.04/ArquivoCampanhaServiceBean
        java:app/sirta-ejb-06.68.01.04/ArquivoCampanhaServiceBean
        java:module/ArquivoCampanhaServiceBean

2026-11-30 14:50:53,610 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'SSOServiceBean' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/SSOServiceBean!br.gov.caixa.sirta.service.SSOService
        java:app/sirta-ejb-06.68.01.04/SSOServiceBean!br.gov.caixa.sirta.service.SSOService
        java:module/SSOServiceBean!br.gov.caixa.sirta.service.SSOService
        java:global/sirta-ear/sirta-ejb-06.68.01.04/SSOServiceBean
        java:app/sirta-ejb-06.68.01.04/SSOServiceBean
        java:module/SSOServiceBean

2026-11-30 14:50:53,610 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'DetalheMovimentoAuditoriaPorModuloCancelamentoArquivoCampanha' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloCancelamentoArquivoCampanha!br.gov.caixa.sirta.to.DetalheMovimentoAuditoriaPorModulo
        java:app/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloCancelamentoArquivoCampanha!br.gov.caixa.sirta.to.DetalheMovimentoAuditoriaPorModulo
        java:module/DetalheMovimentoAuditoriaPorModuloCancelamentoArquivoCampanha!br.gov.caixa.sirta.to.DetalheMovimentoAuditoriaPorModulo
        java:global/sirta-ear/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloCancelamentoArquivoCampanha
        java:app/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloCancelamentoArquivoCampanha
        java:module/DetalheMovimentoAuditoriaPorModuloCancelamentoArquivoCampanha

2026-11-30 14:50:53,610 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'CampanhaDevolucaoHashServiceBean' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/CampanhaDevolucaoHashServiceBean!br.gov.caixa.sirta.service.CampanhaDevolucaoHashService
        java:app/sirta-ejb-06.68.01.04/CampanhaDevolucaoHashServiceBean!br.gov.caixa.sirta.service.CampanhaDevolucaoHashService
        java:module/CampanhaDevolucaoHashServiceBean!br.gov.caixa.sirta.service.CampanhaDevolucaoHashService
        java:global/sirta-ear/sirta-ejb-06.68.01.04/CampanhaDevolucaoHashServiceBean
        java:app/sirta-ejb-06.68.01.04/CampanhaDevolucaoHashServiceBean
        java:module/CampanhaDevolucaoHashServiceBean

2026-11-30 14:50:53,610 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'RegistroCampanhaDao' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/RegistroCampanhaDao!br.gov.caixa.sirta.dao.RegistroCampanhaDao
        java:app/sirta-ejb-06.68.01.04/RegistroCampanhaDao!br.gov.caixa.sirta.dao.RegistroCampanhaDao
        java:module/RegistroCampanhaDao!br.gov.caixa.sirta.dao.RegistroCampanhaDao
        java:global/sirta-ear/sirta-ejb-06.68.01.04/RegistroCampanhaDao
        java:app/sirta-ejb-06.68.01.04/RegistroCampanhaDao
        java:module/RegistroCampanhaDao

2026-11-30 14:50:53,610 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'MarcaContaDao' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/MarcaContaDao!br.gov.caixa.sirta.dao.MarcaContaDao
        java:app/sirta-ejb-06.68.01.04/MarcaContaDao!br.gov.caixa.sirta.dao.MarcaContaDao
        java:module/MarcaContaDao!br.gov.caixa.sirta.dao.MarcaContaDao
        java:global/sirta-ear/sirta-ejb-06.68.01.04/MarcaContaDao
        java:app/sirta-ejb-06.68.01.04/MarcaContaDao
        java:module/MarcaContaDao

2026-11-30 14:50:53,610 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'DetalheMovimentoAuditoriaPorModuloConfFaixaHistoricoExtrato' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloConfFaixaHistoricoExtrato!br.gov.caixa.sirta.to.DetalheMovimentoAuditoriaPorModulo
        java:app/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloConfFaixaHistoricoExtrato!br.gov.caixa.sirta.to.DetalheMovimentoAuditoriaPorModulo
        java:module/DetalheMovimentoAuditoriaPorModuloConfFaixaHistoricoExtrato!br.gov.caixa.sirta.to.DetalheMovimentoAuditoriaPorModulo
        java:global/sirta-ear/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloConfFaixaHistoricoExtrato
        java:app/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloConfFaixaHistoricoExtrato
        java:module/DetalheMovimentoAuditoriaPorModuloConfFaixaHistoricoExtrato

2026-11-30 14:50:53,610 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'ContabilidadeServiceBean' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/ContabilidadeServiceBean!br.gov.caixa.sirta.service.ContabilidadeService
        java:app/sirta-ejb-06.68.01.04/ContabilidadeServiceBean!br.gov.caixa.sirta.service.ContabilidadeService
        java:module/ContabilidadeServiceBean!br.gov.caixa.sirta.service.ContabilidadeService
        java:global/sirta-ear/sirta-ejb-06.68.01.04/ContabilidadeServiceBean
        java:app/sirta-ejb-06.68.01.04/ContabilidadeServiceBean
        java:module/ContabilidadeServiceBean

2026-11-30 14:50:53,610 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'PeriodicidadeCobrancaBean' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/PeriodicidadeCobrancaBean!br.gov.caixa.sirta.service.PeriodicidadeCobrancaService
        java:app/sirta-ejb-06.68.01.04/PeriodicidadeCobrancaBean!br.gov.caixa.sirta.service.PeriodicidadeCobrancaService
        java:module/PeriodicidadeCobrancaBean!br.gov.caixa.sirta.service.PeriodicidadeCobrancaService
        java:global/sirta-ear/sirta-ejb-06.68.01.04/PeriodicidadeCobrancaBean
        java:app/sirta-ejb-06.68.01.04/PeriodicidadeCobrancaBean
        java:module/PeriodicidadeCobrancaBean

2026-11-30 14:50:53,610 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'DetalheMovimentoAuditoriaPorModuloServico' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloServico!br.gov.caixa.sirta.to.DetalheMovimentoAuditoriaPorModulo
        java:app/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloServico!br.gov.caixa.sirta.to.DetalheMovimentoAuditoriaPorModulo
        java:module/DetalheMovimentoAuditoriaPorModuloServico!br.gov.caixa.sirta.to.DetalheMovimentoAuditoriaPorModulo
        java:global/sirta-ear/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloServico
        java:app/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloServico
        java:module/DetalheMovimentoAuditoriaPorModuloServico

2026-11-30 14:50:53,610 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'EnvioLancamentoDao' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/EnvioLancamentoDao!br.gov.caixa.sirta.dao.EnvioLancamentoDao
        java:app/sirta-ejb-06.68.01.04/EnvioLancamentoDao!br.gov.caixa.sirta.dao.EnvioLancamentoDao
        java:module/EnvioLancamentoDao!br.gov.caixa.sirta.dao.EnvioLancamentoDao
        java:global/sirta-ear/sirta-ejb-06.68.01.04/EnvioLancamentoDao
        java:app/sirta-ejb-06.68.01.04/EnvioLancamentoDao
        java:module/EnvioLancamentoDao

2026-11-30 14:50:53,610 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'AssinadorJwtService' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/AssinadorJwtService!br.gov.caixa.sirta.service.AssinadorJwtService
        java:app/sirta-ejb-06.68.01.04/AssinadorJwtService!br.gov.caixa.sirta.service.AssinadorJwtService
        java:module/AssinadorJwtService!br.gov.caixa.sirta.service.AssinadorJwtService
        java:global/sirta-ear/sirta-ejb-06.68.01.04/AssinadorJwtService
        java:app/sirta-ejb-06.68.01.04/AssinadorJwtService
        java:module/AssinadorJwtService

2026-11-30 14:50:53,610 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'DetalheMovimentoAuditoriaPorModuloConfEmailGestao' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloConfEmailGestao!br.gov.caixa.sirta.to.DetalheMovimentoAuditoriaPorModulo
        java:app/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloConfEmailGestao!br.gov.caixa.sirta.to.DetalheMovimentoAuditoriaPorModulo
        java:module/DetalheMovimentoAuditoriaPorModuloConfEmailGestao!br.gov.caixa.sirta.to.DetalheMovimentoAuditoriaPorModulo
        java:global/sirta-ear/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloConfEmailGestao
        java:app/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloConfEmailGestao
        java:module/DetalheMovimentoAuditoriaPorModuloConfEmailGestao

2026-11-30 14:50:53,610 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'CriterioAutorizacaoPublicacaoDao' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/CriterioAutorizacaoPublicacaoDao!br.gov.caixa.sirta.dao.CriterioAutorizacaoPublicacaoDao
        java:app/sirta-ejb-06.68.01.04/CriterioAutorizacaoPublicacaoDao!br.gov.caixa.sirta.dao.CriterioAutorizacaoPublicacaoDao
        java:module/CriterioAutorizacaoPublicacaoDao!br.gov.caixa.sirta.dao.CriterioAutorizacaoPublicacaoDao
        java:global/sirta-ear/sirta-ejb-06.68.01.04/CriterioAutorizacaoPublicacaoDao
        java:app/sirta-ejb-06.68.01.04/CriterioAutorizacaoPublicacaoDao
        java:module/CriterioAutorizacaoPublicacaoDao

2026-11-30 14:50:53,610 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'BancoServiceBean' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/BancoServiceBean!br.gov.caixa.sirta.service.BancoService
        java:app/sirta-ejb-06.68.01.04/BancoServiceBean!br.gov.caixa.sirta.service.BancoService
        java:module/BancoServiceBean!br.gov.caixa.sirta.service.BancoService
        java:global/sirta-ear/sirta-ejb-06.68.01.04/BancoServiceBean
        java:app/sirta-ejb-06.68.01.04/BancoServiceBean
        java:module/BancoServiceBean

2026-11-30 14:50:53,610 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'MovimentoValorCampanhaDao' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/MovimentoValorCampanhaDao!br.gov.caixa.sirta.dao.MovimentoValorCampanhaDao
        java:app/sirta-ejb-06.68.01.04/MovimentoValorCampanhaDao!br.gov.caixa.sirta.dao.MovimentoValorCampanhaDao
        java:module/MovimentoValorCampanhaDao!br.gov.caixa.sirta.dao.MovimentoValorCampanhaDao
        java:global/sirta-ear/sirta-ejb-06.68.01.04/MovimentoValorCampanhaDao
        java:app/sirta-ejb-06.68.01.04/MovimentoValorCampanhaDao
        java:module/MovimentoValorCampanhaDao

2026-11-30 14:50:53,610 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'ResponsavelGestaoNormativoDAO' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/ResponsavelGestaoNormativoDAO!br.gov.caixa.sirta.dao.ResponsavelGestaoNormativoDAO
        java:app/sirta-ejb-06.68.01.04/ResponsavelGestaoNormativoDAO!br.gov.caixa.sirta.dao.ResponsavelGestaoNormativoDAO
        java:module/ResponsavelGestaoNormativoDAO!br.gov.caixa.sirta.dao.ResponsavelGestaoNormativoDAO
        java:global/sirta-ear/sirta-ejb-06.68.01.04/ResponsavelGestaoNormativoDAO
        java:app/sirta-ejb-06.68.01.04/ResponsavelGestaoNormativoDAO
        java:module/ResponsavelGestaoNormativoDAO

2026-11-30 14:50:53,610 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'GrupoServicoTarifaServiceBean' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/GrupoServicoTarifaServiceBean!br.gov.caixa.sirta.service.GrupoServicoTarifaService
        java:app/sirta-ejb-06.68.01.04/GrupoServicoTarifaServiceBean!br.gov.caixa.sirta.service.GrupoServicoTarifaService
        java:module/GrupoServicoTarifaServiceBean!br.gov.caixa.sirta.service.GrupoServicoTarifaService
        java:global/sirta-ear/sirta-ejb-06.68.01.04/GrupoServicoTarifaServiceBean
        java:app/sirta-ejb-06.68.01.04/GrupoServicoTarifaServiceBean
        java:module/GrupoServicoTarifaServiceBean

2026-11-30 14:50:53,610 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'ParametrizacaoAlcadaPermissaoDao' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/ParametrizacaoAlcadaPermissaoDao!br.gov.caixa.sirta.dao.ParametrizacaoAlcadaPermissaoDao
        java:app/sirta-ejb-06.68.01.04/ParametrizacaoAlcadaPermissaoDao!br.gov.caixa.sirta.dao.ParametrizacaoAlcadaPermissaoDao
        java:module/ParametrizacaoAlcadaPermissaoDao!br.gov.caixa.sirta.dao.ParametrizacaoAlcadaPermissaoDao
        java:global/sirta-ear/sirta-ejb-06.68.01.04/ParametrizacaoAlcadaPermissaoDao
        java:app/sirta-ejb-06.68.01.04/ParametrizacaoAlcadaPermissaoDao
        java:module/ParametrizacaoAlcadaPermissaoDao

2026-11-30 14:50:53,610 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'CampanhaDevolucaoPixServiceBean' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/CampanhaDevolucaoPixServiceBean!br.gov.caixa.sirta.service.CampanhaDevolucaoPixService
        java:app/sirta-ejb-06.68.01.04/CampanhaDevolucaoPixServiceBean!br.gov.caixa.sirta.service.CampanhaDevolucaoPixService
        java:module/CampanhaDevolucaoPixServiceBean!br.gov.caixa.sirta.service.CampanhaDevolucaoPixService
        java:global/sirta-ear/sirta-ejb-06.68.01.04/CampanhaDevolucaoPixServiceBean
        java:app/sirta-ejb-06.68.01.04/CampanhaDevolucaoPixServiceBean
        java:module/CampanhaDevolucaoPixServiceBean

2026-11-30 14:50:53,610 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'TipoLancamentoDao' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/TipoLancamentoDao!br.gov.caixa.sirta.dao.TipoLancamentoDao
        java:app/sirta-ejb-06.68.01.04/TipoLancamentoDao!br.gov.caixa.sirta.dao.TipoLancamentoDao
        java:module/TipoLancamentoDao!br.gov.caixa.sirta.dao.TipoLancamentoDao
        java:global/sirta-ear/sirta-ejb-06.68.01.04/TipoLancamentoDao
        java:app/sirta-ejb-06.68.01.04/TipoLancamentoDao
        java:module/TipoLancamentoDao

2026-11-30 14:50:53,610 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'RelatorioContabilCampanhaDao' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/RelatorioContabilCampanhaDao!br.gov.caixa.sirta.dao.RelatorioContabilCampanhaDao
        java:app/sirta-ejb-06.68.01.04/RelatorioContabilCampanhaDao!br.gov.caixa.sirta.dao.RelatorioContabilCampanhaDao
        java:module/RelatorioContabilCampanhaDao!br.gov.caixa.sirta.dao.RelatorioContabilCampanhaDao
        java:global/sirta-ear/sirta-ejb-06.68.01.04/RelatorioContabilCampanhaDao
        java:app/sirta-ejb-06.68.01.04/RelatorioContabilCampanhaDao
        java:module/RelatorioContabilCampanhaDao

2026-11-30 14:50:53,610 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'BancoDao' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/BancoDao!br.gov.caixa.sirta.dao.BancoDao
        java:app/sirta-ejb-06.68.01.04/BancoDao!br.gov.caixa.sirta.dao.BancoDao
        java:module/BancoDao!br.gov.caixa.sirta.dao.BancoDao
        java:global/sirta-ear/sirta-ejb-06.68.01.04/BancoDao
        java:app/sirta-ejb-06.68.01.04/BancoDao
        java:module/BancoDao

2026-11-30 14:50:53,611 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'AtualizaoMonetariaBean' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/AtualizaoMonetariaBean!br.gov.caixa.sirta.service.AtualizaoMonetariaBean
        java:app/sirta-ejb-06.68.01.04/AtualizaoMonetariaBean!br.gov.caixa.sirta.service.AtualizaoMonetariaBean
        java:module/AtualizaoMonetariaBean!br.gov.caixa.sirta.service.AtualizaoMonetariaBean
        java:global/sirta-ear/sirta-ejb-06.68.01.04/AtualizaoMonetariaBean
        java:app/sirta-ejb-06.68.01.04/AtualizaoMonetariaBean
        java:module/AtualizaoMonetariaBean

2026-11-30 14:50:53,611 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'LancamentoDao' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/LancamentoDao!br.gov.caixa.sirta.dao.LancamentoDao
        java:app/sirta-ejb-06.68.01.04/LancamentoDao!br.gov.caixa.sirta.dao.LancamentoDao
        java:module/LancamentoDao!br.gov.caixa.sirta.dao.LancamentoDao
        java:global/sirta-ear/sirta-ejb-06.68.01.04/LancamentoDao
        java:app/sirta-ejb-06.68.01.04/LancamentoDao
        java:module/LancamentoDao

2026-11-30 14:50:53,611 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'DetalheMovimentoAuditoriaPorModuloHistoricoPendenciaGuia' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloHistoricoPendenciaGuia!br.gov.caixa.sirta.to.DetalheMovimentoAuditoriaPorModulo
        java:app/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloHistoricoPendenciaGuia!br.gov.caixa.sirta.to.DetalheMovimentoAuditoriaPorModulo
        java:module/DetalheMovimentoAuditoriaPorModuloHistoricoPendenciaGuia!br.gov.caixa.sirta.to.DetalheMovimentoAuditoriaPorModulo
        java:global/sirta-ear/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloHistoricoPendenciaGuia
        java:app/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloHistoricoPendenciaGuia
        java:module/DetalheMovimentoAuditoriaPorModuloHistoricoPendenciaGuia

2026-11-30 14:50:53,611 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'DetalheMovimentoAuditoriaPorModuloCancelamentoProtocoloCampanha' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloCancelamentoProtocoloCampanha!br.gov.caixa.sirta.to.DetalheMovimentoAuditoriaPorModulo
        java:app/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloCancelamentoProtocoloCampanha!br.gov.caixa.sirta.to.DetalheMovimentoAuditoriaPorModulo
        java:module/DetalheMovimentoAuditoriaPorModuloCancelamentoProtocoloCampanha!br.gov.caixa.sirta.to.DetalheMovimentoAuditoriaPorModulo
        java:global/sirta-ear/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloCancelamentoProtocoloCampanha
        java:app/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloCancelamentoProtocoloCampanha
        java:module/DetalheMovimentoAuditoriaPorModuloCancelamentoProtocoloCampanha

2026-11-30 14:50:53,611 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'RelatorioValidacaoCampanhaDao' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/RelatorioValidacaoCampanhaDao!br.gov.caixa.sirta.dao.RelatorioValidacaoCampanhaDao
        java:app/sirta-ejb-06.68.01.04/RelatorioValidacaoCampanhaDao!br.gov.caixa.sirta.dao.RelatorioValidacaoCampanhaDao
        java:module/RelatorioValidacaoCampanhaDao!br.gov.caixa.sirta.dao.RelatorioValidacaoCampanhaDao
        java:global/sirta-ear/sirta-ejb-06.68.01.04/RelatorioValidacaoCampanhaDao
        java:app/sirta-ejb-06.68.01.04/RelatorioValidacaoCampanhaDao
        java:module/RelatorioValidacaoCampanhaDao

2026-11-30 14:50:53,611 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'SegmentoServiceBean' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/SegmentoServiceBean!br.gov.caixa.sirta.service.SegmentoService
        java:app/sirta-ejb-06.68.01.04/SegmentoServiceBean!br.gov.caixa.sirta.service.SegmentoService
        java:module/SegmentoServiceBean!br.gov.caixa.sirta.service.SegmentoService
        java:global/sirta-ear/sirta-ejb-06.68.01.04/SegmentoServiceBean
        java:app/sirta-ejb-06.68.01.04/SegmentoServiceBean
        java:module/SegmentoServiceBean

2026-11-30 14:50:53,611 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'ValidacaoHashProtocoloServiceBean' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/ValidacaoHashProtocoloServiceBean!br.gov.caixa.sirta.service.ValidacaoHashProtocoloService
        java:app/sirta-ejb-06.68.01.04/ValidacaoHashProtocoloServiceBean!br.gov.caixa.sirta.service.ValidacaoHashProtocoloService
        java:module/ValidacaoHashProtocoloServiceBean!br.gov.caixa.sirta.service.ValidacaoHashProtocoloService
        java:global/sirta-ear/sirta-ejb-06.68.01.04/ValidacaoHashProtocoloServiceBean
        java:app/sirta-ejb-06.68.01.04/ValidacaoHashProtocoloServiceBean
        java:module/ValidacaoHashProtocoloServiceBean

2026-11-30 14:50:53,611 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'DetalheMovimentoAuditoriaPorModuloTributo' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloTributo!br.gov.caixa.sirta.to.DetalheMovimentoAuditoriaPorModulo
        java:app/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloTributo!br.gov.caixa.sirta.to.DetalheMovimentoAuditoriaPorModulo
        java:module/DetalheMovimentoAuditoriaPorModuloTributo!br.gov.caixa.sirta.to.DetalheMovimentoAuditoriaPorModulo
        java:global/sirta-ear/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloTributo
        java:app/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloTributo
        java:module/DetalheMovimentoAuditoriaPorModuloTributo

2026-11-30 14:50:53,611 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'AssinadorJwtPkcs12Service' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/AssinadorJwtPkcs12Service!br.gov.caixa.sirta.service.AssinadorJwtPkcs12Service
        java:app/sirta-ejb-06.68.01.04/AssinadorJwtPkcs12Service!br.gov.caixa.sirta.service.AssinadorJwtPkcs12Service
        java:module/AssinadorJwtPkcs12Service!br.gov.caixa.sirta.service.AssinadorJwtPkcs12Service
        java:global/sirta-ear/sirta-ejb-06.68.01.04/AssinadorJwtPkcs12Service
        java:app/sirta-ejb-06.68.01.04/AssinadorJwtPkcs12Service
        java:module/AssinadorJwtPkcs12Service

2026-11-30 14:50:53,611 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'ParametrizacaoAlcadaBean' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/ParametrizacaoAlcadaBean!br.gov.caixa.sirta.service.ParametrizacaoAlcadaService
        java:app/sirta-ejb-06.68.01.04/ParametrizacaoAlcadaBean!br.gov.caixa.sirta.service.ParametrizacaoAlcadaService
        java:module/ParametrizacaoAlcadaBean!br.gov.caixa.sirta.service.ParametrizacaoAlcadaService
        java:global/sirta-ear/sirta-ejb-06.68.01.04/ParametrizacaoAlcadaBean
        java:app/sirta-ejb-06.68.01.04/ParametrizacaoAlcadaBean
        java:module/ParametrizacaoAlcadaBean

2026-11-30 14:50:53,611 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'LancamentoReiniciadoDao' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/LancamentoReiniciadoDao!br.gov.caixa.sirta.dao.LancamentoReiniciadoDao
        java:app/sirta-ejb-06.68.01.04/LancamentoReiniciadoDao!br.gov.caixa.sirta.dao.LancamentoReiniciadoDao
        java:module/LancamentoReiniciadoDao!br.gov.caixa.sirta.dao.LancamentoReiniciadoDao
        java:global/sirta-ear/sirta-ejb-06.68.01.04/LancamentoReiniciadoDao
        java:app/sirta-ejb-06.68.01.04/LancamentoReiniciadoDao
        java:module/LancamentoReiniciadoDao

2026-11-30 14:50:53,611 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'ArquivoProcessadoDao' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/ArquivoProcessadoDao!br.gov.caixa.sirta.dao.ArquivoProcessadoDao
        java:app/sirta-ejb-06.68.01.04/ArquivoProcessadoDao!br.gov.caixa.sirta.dao.ArquivoProcessadoDao
        java:module/ArquivoProcessadoDao!br.gov.caixa.sirta.dao.ArquivoProcessadoDao
        java:global/sirta-ear/sirta-ejb-06.68.01.04/ArquivoProcessadoDao
        java:app/sirta-ejb-06.68.01.04/ArquivoProcessadoDao
        java:module/ArquivoProcessadoDao

2026-11-30 14:50:53,611 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'MensagemPublicacaoExtraDao' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/MensagemPublicacaoExtraDao!br.gov.caixa.sirta.dao.MensagemPublicacaoExtraDao
        java:app/sirta-ejb-06.68.01.04/MensagemPublicacaoExtraDao!br.gov.caixa.sirta.dao.MensagemPublicacaoExtraDao
        java:module/MensagemPublicacaoExtraDao!br.gov.caixa.sirta.dao.MensagemPublicacaoExtraDao
        java:global/sirta-ear/sirta-ejb-06.68.01.04/MensagemPublicacaoExtraDao
        java:app/sirta-ejb-06.68.01.04/MensagemPublicacaoExtraDao
        java:module/MensagemPublicacaoExtraDao

2026-11-30 14:50:53,611 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'ServicoServiceBean' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/ServicoServiceBean!br.gov.caixa.sirta.service.ServicoService
        java:app/sirta-ejb-06.68.01.04/ServicoServiceBean!br.gov.caixa.sirta.service.ServicoService
        java:module/ServicoServiceBean!br.gov.caixa.sirta.service.ServicoService
        java:global/sirta-ear/sirta-ejb-06.68.01.04/ServicoServiceBean
        java:app/sirta-ejb-06.68.01.04/ServicoServiceBean
        java:module/ServicoServiceBean

2026-11-30 14:50:53,611 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'CadastroReceitaServiceBean' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/CadastroReceitaServiceBean!br.gov.caixa.sirta.service.CadastroReceitaService
        java:app/sirta-ejb-06.68.01.04/CadastroReceitaServiceBean!br.gov.caixa.sirta.service.CadastroReceitaService
        java:module/CadastroReceitaServiceBean!br.gov.caixa.sirta.service.CadastroReceitaService
        java:global/sirta-ear/sirta-ejb-06.68.01.04/CadastroReceitaServiceBean
        java:app/sirta-ejb-06.68.01.04/CadastroReceitaServiceBean
        java:module/CadastroReceitaServiceBean

2026-11-30 14:50:53,611 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'DetalheMovimentoAuditoriaPorModuloPendenciaTributo' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloPendenciaTributo!br.gov.caixa.sirta.to.DetalheMovimentoAuditoriaPorModulo
        java:app/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloPendenciaTributo!br.gov.caixa.sirta.to.DetalheMovimentoAuditoriaPorModulo
        java:module/DetalheMovimentoAuditoriaPorModuloPendenciaTributo!br.gov.caixa.sirta.to.DetalheMovimentoAuditoriaPorModulo
        java:global/sirta-ear/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloPendenciaTributo
        java:app/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloPendenciaTributo
        java:module/DetalheMovimentoAuditoriaPorModuloPendenciaTributo

2026-11-30 14:50:53,611 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'MovimentoRegistroServiceBean' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/MovimentoRegistroServiceBean!br.gov.caixa.sirta.service.MovimentoRegistroService
        java:app/sirta-ejb-06.68.01.04/MovimentoRegistroServiceBean!br.gov.caixa.sirta.service.MovimentoRegistroService
        java:module/MovimentoRegistroServiceBean!br.gov.caixa.sirta.service.MovimentoRegistroService
        java:global/sirta-ear/sirta-ejb-06.68.01.04/MovimentoRegistroServiceBean
        java:app/sirta-ejb-06.68.01.04/MovimentoRegistroServiceBean
        java:module/MovimentoRegistroServiceBean

2026-11-30 14:50:53,611 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'AcaoTributoDao' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/AcaoTributoDao!br.gov.caixa.sirta.dao.AcaoTributoDao
        java:app/sirta-ejb-06.68.01.04/AcaoTributoDao!br.gov.caixa.sirta.dao.AcaoTributoDao
        java:module/AcaoTributoDao!br.gov.caixa.sirta.dao.AcaoTributoDao
        java:global/sirta-ear/sirta-ejb-06.68.01.04/AcaoTributoDao
        java:app/sirta-ejb-06.68.01.04/AcaoTributoDao
        java:module/AcaoTributoDao

2026-11-30 14:50:53,611 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'AgendaCancelamentoArquivoDao' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/AgendaCancelamentoArquivoDao!br.gov.caixa.sirta.dao.AgendaCancelamentoArquivoDao
        java:app/sirta-ejb-06.68.01.04/AgendaCancelamentoArquivoDao!br.gov.caixa.sirta.dao.AgendaCancelamentoArquivoDao
        java:module/AgendaCancelamentoArquivoDao!br.gov.caixa.sirta.dao.AgendaCancelamentoArquivoDao
        java:global/sirta-ear/sirta-ejb-06.68.01.04/AgendaCancelamentoArquivoDao
        java:app/sirta-ejb-06.68.01.04/AgendaCancelamentoArquivoDao
        java:module/AgendaCancelamentoArquivoDao

2026-11-30 14:50:53,611 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'UnidadeDao' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/UnidadeDao!br.gov.caixa.sirta.dao.UnidadeDao
        java:app/sirta-ejb-06.68.01.04/UnidadeDao!br.gov.caixa.sirta.dao.UnidadeDao
        java:module/UnidadeDao!br.gov.caixa.sirta.dao.UnidadeDao
        java:global/sirta-ear/sirta-ejb-06.68.01.04/UnidadeDao
        java:app/sirta-ejb-06.68.01.04/UnidadeDao
        java:module/UnidadeDao

2026-11-30 14:50:53,611 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'ValorTarifaCadastroDao' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/ValorTarifaCadastroDao!br.gov.caixa.sirta.dao.ValorTarifaCadastroDao
        java:app/sirta-ejb-06.68.01.04/ValorTarifaCadastroDao!br.gov.caixa.sirta.dao.ValorTarifaCadastroDao
        java:module/ValorTarifaCadastroDao!br.gov.caixa.sirta.dao.ValorTarifaCadastroDao
        java:global/sirta-ear/sirta-ejb-06.68.01.04/ValorTarifaCadastroDao
        java:app/sirta-ejb-06.68.01.04/ValorTarifaCadastroDao
        java:module/ValorTarifaCadastroDao

2026-11-30 14:50:53,611 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'DetalheMovimentoAuditoriaPorModuloCarregamentoArquivoCampanha' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloCarregamentoArquivoCampanha!br.gov.caixa.sirta.to.DetalheMovimentoAuditoriaPorModulo
        java:app/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloCarregamentoArquivoCampanha!br.gov.caixa.sirta.to.DetalheMovimentoAuditoriaPorModulo
        java:module/DetalheMovimentoAuditoriaPorModuloCarregamentoArquivoCampanha!br.gov.caixa.sirta.to.DetalheMovimentoAuditoriaPorModulo
        java:global/sirta-ear/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloCarregamentoArquivoCampanha
        java:app/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloCarregamentoArquivoCampanha
        java:module/DetalheMovimentoAuditoriaPorModuloCarregamentoArquivoCampanha

2026-11-30 14:50:53,611 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'LancamentoCampanhaDao' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/LancamentoCampanhaDao!br.gov.caixa.sirta.dao.LancamentoCampanhaDao
        java:app/sirta-ejb-06.68.01.04/LancamentoCampanhaDao!br.gov.caixa.sirta.dao.LancamentoCampanhaDao
        java:module/LancamentoCampanhaDao!br.gov.caixa.sirta.dao.LancamentoCampanhaDao
        java:global/sirta-ear/sirta-ejb-06.68.01.04/LancamentoCampanhaDao
        java:app/sirta-ejb-06.68.01.04/LancamentoCampanhaDao
        java:module/LancamentoCampanhaDao

2026-11-30 14:50:53,611 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'ParametrizacaoAlcadaCargoServiceBean' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/ParametrizacaoAlcadaCargoServiceBean!br.gov.caixa.sirta.service.ParametrizacaoAlcadaCargoService
        java:app/sirta-ejb-06.68.01.04/ParametrizacaoAlcadaCargoServiceBean!br.gov.caixa.sirta.service.ParametrizacaoAlcadaCargoService
        java:module/ParametrizacaoAlcadaCargoServiceBean!br.gov.caixa.sirta.service.ParametrizacaoAlcadaCargoService
        java:global/sirta-ear/sirta-ejb-06.68.01.04/ParametrizacaoAlcadaCargoServiceBean
        java:app/sirta-ejb-06.68.01.04/ParametrizacaoAlcadaCargoServiceBean
        java:module/ParametrizacaoAlcadaCargoServiceBean

2026-11-30 14:50:53,611 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'GestaoTransversalServiceBean' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/GestaoTransversalServiceBean!br.gov.caixa.sirta.service.GestaoTransversalService
        java:app/sirta-ejb-06.68.01.04/GestaoTransversalServiceBean!br.gov.caixa.sirta.service.GestaoTransversalService
        java:module/GestaoTransversalServiceBean!br.gov.caixa.sirta.service.GestaoTransversalService
        java:global/sirta-ear/sirta-ejb-06.68.01.04/GestaoTransversalServiceBean
        java:app/sirta-ejb-06.68.01.04/GestaoTransversalServiceBean
        java:module/GestaoTransversalServiceBean

2026-11-30 14:50:53,611 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'DetalheMovimentoAuditoriaPorModuloConfPeriodicidade' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloConfPeriodicidade!br.gov.caixa.sirta.to.DetalheMovimentoAuditoriaPorModulo
        java:app/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloConfPeriodicidade!br.gov.caixa.sirta.to.DetalheMovimentoAuditoriaPorModulo
        java:module/DetalheMovimentoAuditoriaPorModuloConfPeriodicidade!br.gov.caixa.sirta.to.DetalheMovimentoAuditoriaPorModulo
        java:global/sirta-ear/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloConfPeriodicidade
        java:app/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloConfPeriodicidade
        java:module/DetalheMovimentoAuditoriaPorModuloConfPeriodicidade

2026-11-30 14:50:53,612 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'ServicoDao' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/ServicoDao!br.gov.caixa.sirta.dao.ServicoDao
        java:app/sirta-ejb-06.68.01.04/ServicoDao!br.gov.caixa.sirta.dao.ServicoDao
        java:module/ServicoDao!br.gov.caixa.sirta.dao.ServicoDao
        java:global/sirta-ear/sirta-ejb-06.68.01.04/ServicoDao
        java:app/sirta-ejb-06.68.01.04/ServicoDao
        java:module/ServicoDao

2026-11-30 14:50:53,612 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'RelatorioSinteticoGerenciaNacionalDao' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/RelatorioSinteticoGerenciaNacionalDao!br.gov.caixa.sirta.dao.RelatorioSinteticoGerenciaNacionalDao
        java:app/sirta-ejb-06.68.01.04/RelatorioSinteticoGerenciaNacionalDao!br.gov.caixa.sirta.dao.RelatorioSinteticoGerenciaNacionalDao
        java:module/RelatorioSinteticoGerenciaNacionalDao!br.gov.caixa.sirta.dao.RelatorioSinteticoGerenciaNacionalDao
        java:global/sirta-ear/sirta-ejb-06.68.01.04/RelatorioSinteticoGerenciaNacionalDao
        java:app/sirta-ejb-06.68.01.04/RelatorioSinteticoGerenciaNacionalDao
        java:module/RelatorioSinteticoGerenciaNacionalDao

2026-11-30 14:50:53,612 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'DetalheMovimentoAuditoriaPorModuloContabilidade' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloContabilidade!br.gov.caixa.sirta.to.DetalheMovimentoAuditoriaPorModulo
        java:app/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloContabilidade!br.gov.caixa.sirta.to.DetalheMovimentoAuditoriaPorModulo
        java:module/DetalheMovimentoAuditoriaPorModuloContabilidade!br.gov.caixa.sirta.to.DetalheMovimentoAuditoriaPorModulo
        java:global/sirta-ear/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloContabilidade
        java:app/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloContabilidade
        java:module/DetalheMovimentoAuditoriaPorModuloContabilidade

2026-11-30 14:50:53,612 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'PublicacaoDao' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/PublicacaoDao!br.gov.caixa.sirta.dao.PublicacaoDao
        java:app/sirta-ejb-06.68.01.04/PublicacaoDao!br.gov.caixa.sirta.dao.PublicacaoDao
        java:module/PublicacaoDao!br.gov.caixa.sirta.dao.PublicacaoDao
        java:global/sirta-ear/sirta-ejb-06.68.01.04/PublicacaoDao
        java:app/sirta-ejb-06.68.01.04/PublicacaoDao
        java:module/PublicacaoDao

2026-11-30 14:50:53,612 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'EmpregadoServiceBean' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/EmpregadoServiceBean!br.gov.caixa.sirta.service.EmpregadoService
        java:app/sirta-ejb-06.68.01.04/EmpregadoServiceBean!br.gov.caixa.sirta.service.EmpregadoService
        java:module/EmpregadoServiceBean!br.gov.caixa.sirta.service.EmpregadoService
        java:global/sirta-ear/sirta-ejb-06.68.01.04/EmpregadoServiceBean
        java:app/sirta-ejb-06.68.01.04/EmpregadoServiceBean
        java:module/EmpregadoServiceBean

2026-11-30 14:50:53,612 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'DetalheMovimentoAuditoriaPorModuloConfCanalAtendimento' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloConfCanalAtendimento!br.gov.caixa.sirta.to.DetalheMovimentoAuditoriaPorModulo
        java:app/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloConfCanalAtendimento!br.gov.caixa.sirta.to.DetalheMovimentoAuditoriaPorModulo
        java:module/DetalheMovimentoAuditoriaPorModuloConfCanalAtendimento!br.gov.caixa.sirta.to.DetalheMovimentoAuditoriaPorModulo
        java:global/sirta-ear/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloConfCanalAtendimento
        java:app/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloConfCanalAtendimento
        java:module/DetalheMovimentoAuditoriaPorModuloConfCanalAtendimento

2026-11-30 14:50:53,612 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'SirtaJwksHsm' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/SirtaJwksHsm!br.gov.caixa.sirta.service.SirtaJwksHsm
        java:app/sirta-ejb-06.68.01.04/SirtaJwksHsm!br.gov.caixa.sirta.service.SirtaJwksHsm
        java:module/SirtaJwksHsm!br.gov.caixa.sirta.service.SirtaJwksHsm
        java:global/sirta-ear/sirta-ejb-06.68.01.04/SirtaJwksHsm
        java:app/sirta-ejb-06.68.01.04/SirtaJwksHsm
        java:module/SirtaJwksHsm

2026-11-30 14:50:53,612 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'TipoLancamentoServiceBean' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/TipoLancamentoServiceBean!br.gov.caixa.sirta.service.TipoLancamentoService
        java:app/sirta-ejb-06.68.01.04/TipoLancamentoServiceBean!br.gov.caixa.sirta.service.TipoLancamentoService
        java:module/TipoLancamentoServiceBean!br.gov.caixa.sirta.service.TipoLancamentoService
        java:global/sirta-ear/sirta-ejb-06.68.01.04/TipoLancamentoServiceBean
        java:app/sirta-ejb-06.68.01.04/TipoLancamentoServiceBean
        java:module/TipoLancamentoServiceBean

2026-11-30 14:50:53,612 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'IndiceReajusteCompostoServiceBean' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/IndiceReajusteCompostoServiceBean!br.gov.caixa.sirta.service.IndiceReajusteCompostoService
        java:app/sirta-ejb-06.68.01.04/IndiceReajusteCompostoServiceBean!br.gov.caixa.sirta.service.IndiceReajusteCompostoService
        java:module/IndiceReajusteCompostoServiceBean!br.gov.caixa.sirta.service.IndiceReajusteCompostoService
        java:global/sirta-ear/sirta-ejb-06.68.01.04/IndiceReajusteCompostoServiceBean
        java:app/sirta-ejb-06.68.01.04/IndiceReajusteCompostoServiceBean
        java:module/IndiceReajusteCompostoServiceBean

2026-11-30 14:50:53,612 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'AgendaCancelamentoProtocoloDao' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/AgendaCancelamentoProtocoloDao!br.gov.caixa.sirta.dao.AgendaCancelamentoProtocoloDao
        java:app/sirta-ejb-06.68.01.04/AgendaCancelamentoProtocoloDao!br.gov.caixa.sirta.dao.AgendaCancelamentoProtocoloDao
        java:module/AgendaCancelamentoProtocoloDao!br.gov.caixa.sirta.dao.AgendaCancelamentoProtocoloDao
        java:global/sirta-ear/sirta-ejb-06.68.01.04/AgendaCancelamentoProtocoloDao
        java:app/sirta-ejb-06.68.01.04/AgendaCancelamentoProtocoloDao
        java:module/AgendaCancelamentoProtocoloDao

2026-11-30 14:50:53,612 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'BaseDao' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/BaseDao!br.gov.caixa.sirta.dao.BaseDao
        java:app/sirta-ejb-06.68.01.04/BaseDao!br.gov.caixa.sirta.dao.BaseDao
        java:module/BaseDao!br.gov.caixa.sirta.dao.BaseDao
        java:global/sirta-ear/sirta-ejb-06.68.01.04/BaseDao
        java:app/sirta-ejb-06.68.01.04/BaseDao
        java:module/BaseDao

2026-11-30 14:50:53,612 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'CampanhaTarifaDao' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/CampanhaTarifaDao!br.gov.caixa.sirta.dao.CampanhaTarifaDao
        java:app/sirta-ejb-06.68.01.04/CampanhaTarifaDao!br.gov.caixa.sirta.dao.CampanhaTarifaDao
        java:module/CampanhaTarifaDao!br.gov.caixa.sirta.dao.CampanhaTarifaDao
        java:global/sirta-ear/sirta-ejb-06.68.01.04/CampanhaTarifaDao
        java:app/sirta-ejb-06.68.01.04/CampanhaTarifaDao
        java:module/CampanhaTarifaDao

2026-11-30 14:50:53,612 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'VigenciaServicoDao' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/VigenciaServicoDao!br.gov.caixa.sirta.dao.VigenciaServicoDao
        java:app/sirta-ejb-06.68.01.04/VigenciaServicoDao!br.gov.caixa.sirta.dao.VigenciaServicoDao
        java:module/VigenciaServicoDao!br.gov.caixa.sirta.dao.VigenciaServicoDao
        java:global/sirta-ear/sirta-ejb-06.68.01.04/VigenciaServicoDao
        java:app/sirta-ejb-06.68.01.04/VigenciaServicoDao
        java:module/VigenciaServicoDao

2026-11-30 14:50:53,612 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'UploadArquivoCampanhaServiceBean' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/UploadArquivoCampanhaServiceBean!br.gov.caixa.sirta.service.UploadArquivoCampanhaService
        java:app/sirta-ejb-06.68.01.04/UploadArquivoCampanhaServiceBean!br.gov.caixa.sirta.service.UploadArquivoCampanhaService
        java:module/UploadArquivoCampanhaServiceBean!br.gov.caixa.sirta.service.UploadArquivoCampanhaService
        java:global/sirta-ear/sirta-ejb-06.68.01.04/UploadArquivoCampanhaServiceBean
        java:app/sirta-ejb-06.68.01.04/UploadArquivoCampanhaServiceBean
        java:module/UploadArquivoCampanhaServiceBean

2026-11-30 14:50:53,612 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'AuditoriaDao' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/AuditoriaDao!br.gov.caixa.sirta.dao.AuditoriaDao
        java:app/sirta-ejb-06.68.01.04/AuditoriaDao!br.gov.caixa.sirta.dao.AuditoriaDao
        java:module/AuditoriaDao!br.gov.caixa.sirta.dao.AuditoriaDao
        java:global/sirta-ear/sirta-ejb-06.68.01.04/AuditoriaDao
        java:app/sirta-ejb-06.68.01.04/AuditoriaDao
        java:module/AuditoriaDao

2026-11-30 14:50:53,612 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'AreaResponsavelDao' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/AreaResponsavelDao!br.gov.caixa.sirta.dao.AreaResponsavelDao
        java:app/sirta-ejb-06.68.01.04/AreaResponsavelDao!br.gov.caixa.sirta.dao.AreaResponsavelDao
        java:module/AreaResponsavelDao!br.gov.caixa.sirta.dao.AreaResponsavelDao
        java:global/sirta-ear/sirta-ejb-06.68.01.04/AreaResponsavelDao
        java:app/sirta-ejb-06.68.01.04/AreaResponsavelDao
        java:module/AreaResponsavelDao

2026-11-30 14:50:53,612 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'DetalheMovimentoAuditoriaPorModuloConfAlcadaAutorizacaoArquivoCampanha' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloConfAlcadaAutorizacaoArquivoCampanha!br.gov.caixa.sirta.to.DetalheMovimentoAuditoriaPorModulo
        java:app/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloConfAlcadaAutorizacaoArquivoCampanha!br.gov.caixa.sirta.to.DetalheMovimentoAuditoriaPorModulo
        java:module/DetalheMovimentoAuditoriaPorModuloConfAlcadaAutorizacaoArquivoCampanha!br.gov.caixa.sirta.to.DetalheMovimentoAuditoriaPorModulo
        java:global/sirta-ear/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloConfAlcadaAutorizacaoArquivoCampanha
        java:app/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloConfAlcadaAutorizacaoArquivoCampanha
        java:module/DetalheMovimentoAuditoriaPorModuloConfAlcadaAutorizacaoArquivoCampanha

2026-11-30 14:50:53,612 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'EmailPublicacaoBean' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/EmailPublicacaoBean!br.gov.caixa.sirta.service.EmailPublicacaoService
        java:app/sirta-ejb-06.68.01.04/EmailPublicacaoBean!br.gov.caixa.sirta.service.EmailPublicacaoService
        java:module/EmailPublicacaoBean!br.gov.caixa.sirta.service.EmailPublicacaoService
        java:global/sirta-ear/sirta-ejb-06.68.01.04/EmailPublicacaoBean
        java:app/sirta-ejb-06.68.01.04/EmailPublicacaoBean
        java:module/EmailPublicacaoBean

2026-11-30 14:50:53,612 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'MovimentoGuiaCampanhaServiceBean' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/MovimentoGuiaCampanhaServiceBean!br.gov.caixa.sirta.service.MovimentoGuiaCampanhaService
        java:app/sirta-ejb-06.68.01.04/MovimentoGuiaCampanhaServiceBean!br.gov.caixa.sirta.service.MovimentoGuiaCampanhaService
        java:module/MovimentoGuiaCampanhaServiceBean!br.gov.caixa.sirta.service.MovimentoGuiaCampanhaService
        java:global/sirta-ear/sirta-ejb-06.68.01.04/MovimentoGuiaCampanhaServiceBean
        java:app/sirta-ejb-06.68.01.04/MovimentoGuiaCampanhaServiceBean
        java:module/MovimentoGuiaCampanhaServiceBean

2026-11-30 14:50:53,612 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'TipoCriterioAutorizacaoPublicacaoDao' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/TipoCriterioAutorizacaoPublicacaoDao!br.gov.caixa.sirta.dao.TipoCriterioAutorizacaoPublicacaoDao
        java:app/sirta-ejb-06.68.01.04/TipoCriterioAutorizacaoPublicacaoDao!br.gov.caixa.sirta.dao.TipoCriterioAutorizacaoPublicacaoDao
        java:module/TipoCriterioAutorizacaoPublicacaoDao!br.gov.caixa.sirta.dao.TipoCriterioAutorizacaoPublicacaoDao
        java:global/sirta-ear/sirta-ejb-06.68.01.04/TipoCriterioAutorizacaoPublicacaoDao
        java:app/sirta-ejb-06.68.01.04/TipoCriterioAutorizacaoPublicacaoDao
        java:module/TipoCriterioAutorizacaoPublicacaoDao

2026-11-30 14:50:53,612 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'LancamentoServiceBean' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/LancamentoServiceBean!br.gov.caixa.sirta.service.LancamentoService
        java:app/sirta-ejb-06.68.01.04/LancamentoServiceBean!br.gov.caixa.sirta.service.LancamentoService
        java:module/LancamentoServiceBean!br.gov.caixa.sirta.service.LancamentoService
        java:global/sirta-ear/sirta-ejb-06.68.01.04/LancamentoServiceBean
        java:app/sirta-ejb-06.68.01.04/LancamentoServiceBean
        java:module/LancamentoServiceBean

2026-11-30 14:50:53,612 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'ParametrizacaoAlcadaDao' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/ParametrizacaoAlcadaDao!br.gov.caixa.sirta.dao.ParametrizacaoAlcadaDao
        java:app/sirta-ejb-06.68.01.04/ParametrizacaoAlcadaDao!br.gov.caixa.sirta.dao.ParametrizacaoAlcadaDao
        java:module/ParametrizacaoAlcadaDao!br.gov.caixa.sirta.dao.ParametrizacaoAlcadaDao
        java:global/sirta-ear/sirta-ejb-06.68.01.04/ParametrizacaoAlcadaDao
        java:app/sirta-ejb-06.68.01.04/ParametrizacaoAlcadaDao
        java:module/ParametrizacaoAlcadaDao

2026-11-30 14:50:53,612 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'ExtracaoDleDao' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/ExtracaoDleDao!br.gov.caixa.sirta.dao.ExtracaoDleDao
        java:app/sirta-ejb-06.68.01.04/ExtracaoDleDao!br.gov.caixa.sirta.dao.ExtracaoDleDao
        java:module/ExtracaoDleDao!br.gov.caixa.sirta.dao.ExtracaoDleDao
        java:global/sirta-ear/sirta-ejb-06.68.01.04/ExtracaoDleDao
        java:app/sirta-ejb-06.68.01.04/ExtracaoDleDao
        java:module/ExtracaoDleDao

2026-11-30 14:50:53,612 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'EmailAvisoPublicacaoDAO' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/EmailAvisoPublicacaoDAO!br.gov.caixa.sirta.dao.EmailAvisoPublicacaoDAO
        java:app/sirta-ejb-06.68.01.04/EmailAvisoPublicacaoDAO!br.gov.caixa.sirta.dao.EmailAvisoPublicacaoDAO
        java:module/EmailAvisoPublicacaoDAO!br.gov.caixa.sirta.dao.EmailAvisoPublicacaoDAO
        java:global/sirta-ear/sirta-ejb-06.68.01.04/EmailAvisoPublicacaoDAO
        java:app/sirta-ejb-06.68.01.04/EmailAvisoPublicacaoDAO
        java:module/EmailAvisoPublicacaoDAO

2026-11-30 14:50:53,612 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'ContabilidadeDao' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/ContabilidadeDao!br.gov.caixa.sirta.dao.ContabilidadeDao
        java:app/sirta-ejb-06.68.01.04/ContabilidadeDao!br.gov.caixa.sirta.dao.ContabilidadeDao
        java:module/ContabilidadeDao!br.gov.caixa.sirta.dao.ContabilidadeDao
        java:global/sirta-ear/sirta-ejb-06.68.01.04/ContabilidadeDao
        java:app/sirta-ejb-06.68.01.04/ContabilidadeDao
        java:module/ContabilidadeDao

2026-11-30 14:50:53,612 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'RegraDescontoDao' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/RegraDescontoDao!br.gov.caixa.sirta.dao.RegraDescontoDao
        java:app/sirta-ejb-06.68.01.04/RegraDescontoDao!br.gov.caixa.sirta.dao.RegraDescontoDao
        java:module/RegraDescontoDao!br.gov.caixa.sirta.dao.RegraDescontoDao
        java:global/sirta-ear/sirta-ejb-06.68.01.04/RegraDescontoDao
        java:app/sirta-ejb-06.68.01.04/RegraDescontoDao
        java:module/RegraDescontoDao

2026-11-30 14:50:53,612 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'RelatorioCampanhaSICVRServiceBean' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/RelatorioCampanhaSICVRServiceBean!br.gov.caixa.sirta.service.RelatorioCampanhaSICVRService
        java:app/sirta-ejb-06.68.01.04/RelatorioCampanhaSICVRServiceBean!br.gov.caixa.sirta.service.RelatorioCampanhaSICVRService
        java:module/RelatorioCampanhaSICVRServiceBean!br.gov.caixa.sirta.service.RelatorioCampanhaSICVRService
        java:global/sirta-ear/sirta-ejb-06.68.01.04/RelatorioCampanhaSICVRServiceBean
        java:app/sirta-ejb-06.68.01.04/RelatorioCampanhaSICVRServiceBean
        java:module/RelatorioCampanhaSICVRServiceBean

2026-11-30 14:50:53,612 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'EmpregadoSiicoServiceBean' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/EmpregadoSiicoServiceBean!br.gov.caixa.sirta.service.EmpregadoSiicoService
        java:app/sirta-ejb-06.68.01.04/EmpregadoSiicoServiceBean!br.gov.caixa.sirta.service.EmpregadoSiicoService
        java:module/EmpregadoSiicoServiceBean!br.gov.caixa.sirta.service.EmpregadoSiicoService
        java:global/sirta-ear/sirta-ejb-06.68.01.04/EmpregadoSiicoServiceBean
        java:app/sirta-ejb-06.68.01.04/EmpregadoSiicoServiceBean
        java:module/EmpregadoSiicoServiceBean

2026-11-30 14:50:53,613 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'SegmentoDao' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/SegmentoDao!br.gov.caixa.sirta.dao.SegmentoDao
        java:app/sirta-ejb-06.68.01.04/SegmentoDao!br.gov.caixa.sirta.dao.SegmentoDao
        java:module/SegmentoDao!br.gov.caixa.sirta.dao.SegmentoDao
        java:global/sirta-ear/sirta-ejb-06.68.01.04/SegmentoDao
        java:app/sirta-ejb-06.68.01.04/SegmentoDao
        java:module/SegmentoDao

2026-11-30 14:50:53,613 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'IndiceReajusteDao' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/IndiceReajusteDao!br.gov.caixa.sirta.dao.IndiceReajusteDao
        java:app/sirta-ejb-06.68.01.04/IndiceReajusteDao!br.gov.caixa.sirta.dao.IndiceReajusteDao
        java:module/IndiceReajusteDao!br.gov.caixa.sirta.dao.IndiceReajusteDao
        java:global/sirta-ear/sirta-ejb-06.68.01.04/IndiceReajusteDao
        java:app/sirta-ejb-06.68.01.04/IndiceReajusteDao
        java:module/IndiceReajusteDao

2026-11-30 14:50:53,613 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'DetalheMovimentoAuditoriaPorModuloLancamento' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloLancamento!br.gov.caixa.sirta.to.DetalheMovimentoAuditoriaPorModulo
        java:app/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloLancamento!br.gov.caixa.sirta.to.DetalheMovimentoAuditoriaPorModulo
        java:module/DetalheMovimentoAuditoriaPorModuloLancamento!br.gov.caixa.sirta.to.DetalheMovimentoAuditoriaPorModulo
        java:global/sirta-ear/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloLancamento
        java:app/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloLancamento
        java:module/DetalheMovimentoAuditoriaPorModuloLancamento

2026-11-30 14:50:53,613 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'ClienteServiceBean' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/ClienteServiceBean!br.gov.caixa.sirta.service.ClienteService
        java:app/sirta-ejb-06.68.01.04/ClienteServiceBean!br.gov.caixa.sirta.service.ClienteService
        java:module/ClienteServiceBean!br.gov.caixa.sirta.service.ClienteService
        java:global/sirta-ear/sirta-ejb-06.68.01.04/ClienteServiceBean
        java:app/sirta-ejb-06.68.01.04/ClienteServiceBean
        java:module/ClienteServiceBean

2026-11-30 14:50:53,613 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'RelatorioAnaliticoVisaoCampanhaServiceBean' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/RelatorioAnaliticoVisaoCampanhaServiceBean!br.gov.caixa.sirta.service.RelatorioAnaliticoVisaoCampanhaService
        java:app/sirta-ejb-06.68.01.04/RelatorioAnaliticoVisaoCampanhaServiceBean!br.gov.caixa.sirta.service.RelatorioAnaliticoVisaoCampanhaService
        java:module/RelatorioAnaliticoVisaoCampanhaServiceBean!br.gov.caixa.sirta.service.RelatorioAnaliticoVisaoCampanhaService
        java:global/sirta-ear/sirta-ejb-06.68.01.04/RelatorioAnaliticoVisaoCampanhaServiceBean
        java:app/sirta-ejb-06.68.01.04/RelatorioAnaliticoVisaoCampanhaServiceBean
        java:module/RelatorioAnaliticoVisaoCampanhaServiceBean

2026-11-30 14:50:53,613 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'TributoServiceBean' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/TributoServiceBean!br.gov.caixa.sirta.service.TributoService
        java:app/sirta-ejb-06.68.01.04/TributoServiceBean!br.gov.caixa.sirta.service.TributoService
        java:module/TributoServiceBean!br.gov.caixa.sirta.service.TributoService
        java:global/sirta-ear/sirta-ejb-06.68.01.04/TributoServiceBean
        java:app/sirta-ejb-06.68.01.04/TributoServiceBean
        java:module/TributoServiceBean

2026-11-30 14:50:53,613 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'SicvrJwksCache' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/SicvrJwksCache!br.gov.caixa.sirta.service.SicvrJwksCache
        java:app/sirta-ejb-06.68.01.04/SicvrJwksCache!br.gov.caixa.sirta.service.SicvrJwksCache
        java:module/SicvrJwksCache!br.gov.caixa.sirta.service.SicvrJwksCache
        java:global/sirta-ear/sirta-ejb-06.68.01.04/SicvrJwksCache
        java:app/sirta-ejb-06.68.01.04/SicvrJwksCache
        java:module/SicvrJwksCache

2026-11-30 14:50:53,613 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'DetalheMovimentoAuditoriaPorModuloConfCriterioAutorizacao' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloConfCriterioAutorizacao!br.gov.caixa.sirta.to.DetalheMovimentoAuditoriaPorModulo
        java:app/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloConfCriterioAutorizacao!br.gov.caixa.sirta.to.DetalheMovimentoAuditoriaPorModulo
        java:module/DetalheMovimentoAuditoriaPorModuloConfCriterioAutorizacao!br.gov.caixa.sirta.to.DetalheMovimentoAuditoriaPorModulo
        java:global/sirta-ear/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloConfCriterioAutorizacao
        java:app/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloConfCriterioAutorizacao
        java:module/DetalheMovimentoAuditoriaPorModuloConfCriterioAutorizacao

2026-11-30 14:50:53,613 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'MovimentoGuiaTarifaDao' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/MovimentoGuiaTarifaDao!br.gov.caixa.sirta.dao.MovimentoGuiaTarifaDao
        java:app/sirta-ejb-06.68.01.04/MovimentoGuiaTarifaDao!br.gov.caixa.sirta.dao.MovimentoGuiaTarifaDao
        java:module/MovimentoGuiaTarifaDao!br.gov.caixa.sirta.dao.MovimentoGuiaTarifaDao
        java:global/sirta-ear/sirta-ejb-06.68.01.04/MovimentoGuiaTarifaDao
        java:app/sirta-ejb-06.68.01.04/MovimentoGuiaTarifaDao
        java:module/MovimentoGuiaTarifaDao

2026-11-30 14:50:53,613 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'RelatorioCampanhaSICVRDAO' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/RelatorioCampanhaSICVRDAO!br.gov.caixa.sirta.dao.RelatorioCampanhaSICVRDAO
        java:app/sirta-ejb-06.68.01.04/RelatorioCampanhaSICVRDAO!br.gov.caixa.sirta.dao.RelatorioCampanhaSICVRDAO
        java:module/RelatorioCampanhaSICVRDAO!br.gov.caixa.sirta.dao.RelatorioCampanhaSICVRDAO
        java:global/sirta-ear/sirta-ejb-06.68.01.04/RelatorioCampanhaSICVRDAO
        java:app/sirta-ejb-06.68.01.04/RelatorioCampanhaSICVRDAO
        java:module/RelatorioCampanhaSICVRDAO

2026-11-30 14:50:53,613 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'RegraDescontoServiceBean' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/RegraDescontoServiceBean!br.gov.caixa.sirta.service.RegraDescontoService
        java:app/sirta-ejb-06.68.01.04/RegraDescontoServiceBean!br.gov.caixa.sirta.service.RegraDescontoService
        java:module/RegraDescontoServiceBean!br.gov.caixa.sirta.service.RegraDescontoService
        java:global/sirta-ear/sirta-ejb-06.68.01.04/RegraDescontoServiceBean
        java:app/sirta-ejb-06.68.01.04/RegraDescontoServiceBean
        java:module/RegraDescontoServiceBean

2026-11-30 14:50:53,613 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'PeriodicidadeCobrancaDao' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/PeriodicidadeCobrancaDao!br.gov.caixa.sirta.dao.PeriodicidadeCobrancaDao
        java:app/sirta-ejb-06.68.01.04/PeriodicidadeCobrancaDao!br.gov.caixa.sirta.dao.PeriodicidadeCobrancaDao
        java:module/PeriodicidadeCobrancaDao!br.gov.caixa.sirta.dao.PeriodicidadeCobrancaDao
        java:global/sirta-ear/sirta-ejb-06.68.01.04/PeriodicidadeCobrancaDao
        java:app/sirta-ejb-06.68.01.04/PeriodicidadeCobrancaDao
        java:module/PeriodicidadeCobrancaDao

2026-11-30 14:50:53,613 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'PrazoAvisoPublicacaoDAO' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/PrazoAvisoPublicacaoDAO!br.gov.caixa.sirta.dao.PrazoAvisoPublicacaoDAO
        java:app/sirta-ejb-06.68.01.04/PrazoAvisoPublicacaoDAO!br.gov.caixa.sirta.dao.PrazoAvisoPublicacaoDAO
        java:module/PrazoAvisoPublicacaoDAO!br.gov.caixa.sirta.dao.PrazoAvisoPublicacaoDAO
        java:global/sirta-ear/sirta-ejb-06.68.01.04/PrazoAvisoPublicacaoDAO
        java:app/sirta-ejb-06.68.01.04/PrazoAvisoPublicacaoDAO
        java:module/PrazoAvisoPublicacaoDAO

2026-11-30 14:50:53,613 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'RelatorioCampanhaBean' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/RelatorioCampanhaBean!br.gov.caixa.sirta.service.RelatorioCampanhaService
        java:app/sirta-ejb-06.68.01.04/RelatorioCampanhaBean!br.gov.caixa.sirta.service.RelatorioCampanhaService
        java:module/RelatorioCampanhaBean!br.gov.caixa.sirta.service.RelatorioCampanhaService
        java:global/sirta-ear/sirta-ejb-06.68.01.04/RelatorioCampanhaBean
        java:app/sirta-ejb-06.68.01.04/RelatorioCampanhaBean
        java:module/RelatorioCampanhaBean

2026-11-30 14:50:53,613 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'ArquivoCampanhaDao' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/ArquivoCampanhaDao!br.gov.caixa.sirta.dao.ArquivoCampanhaDao
        java:app/sirta-ejb-06.68.01.04/ArquivoCampanhaDao!br.gov.caixa.sirta.dao.ArquivoCampanhaDao
        java:module/ArquivoCampanhaDao!br.gov.caixa.sirta.dao.ArquivoCampanhaDao
        java:global/sirta-ear/sirta-ejb-06.68.01.04/ArquivoCampanhaDao
        java:app/sirta-ejb-06.68.01.04/ArquivoCampanhaDao
        java:module/ArquivoCampanhaDao

2026-11-30 14:50:53,613 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'AuditoriaServiceBean' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/AuditoriaServiceBean!br.gov.caixa.sirta.service.AuditoriaService
        java:app/sirta-ejb-06.68.01.04/AuditoriaServiceBean!br.gov.caixa.sirta.service.AuditoriaService
        java:module/AuditoriaServiceBean!br.gov.caixa.sirta.service.AuditoriaService
        java:global/sirta-ear/sirta-ejb-06.68.01.04/AuditoriaServiceBean
        java:app/sirta-ejb-06.68.01.04/AuditoriaServiceBean
        java:module/AuditoriaServiceBean

2026-11-30 14:50:53,613 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'EmailContabilidadeDao' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/EmailContabilidadeDao!br.gov.caixa.sirta.dao.EmailContabilidadeDao
        java:app/sirta-ejb-06.68.01.04/EmailContabilidadeDao!br.gov.caixa.sirta.dao.EmailContabilidadeDao
        java:module/EmailContabilidadeDao!br.gov.caixa.sirta.dao.EmailContabilidadeDao
        java:global/sirta-ear/sirta-ejb-06.68.01.04/EmailContabilidadeDao
        java:app/sirta-ejb-06.68.01.04/EmailContabilidadeDao
        java:module/EmailContabilidadeDao

2026-11-30 14:50:53,613 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'RelatorioProcessamentoArquivoCampanhaServiceBean' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/RelatorioProcessamentoArquivoCampanhaServiceBean!br.gov.caixa.sirta.service.RelatorioProcessamentoArquivoCampanhaService
        java:app/sirta-ejb-06.68.01.04/RelatorioProcessamentoArquivoCampanhaServiceBean!br.gov.caixa.sirta.service.RelatorioProcessamentoArquivoCampanhaService
        java:module/RelatorioProcessamentoArquivoCampanhaServiceBean!br.gov.caixa.sirta.service.RelatorioProcessamentoArquivoCampanhaService
        java:global/sirta-ear/sirta-ejb-06.68.01.04/RelatorioProcessamentoArquivoCampanhaServiceBean
        java:app/sirta-ejb-06.68.01.04/RelatorioProcessamentoArquivoCampanhaServiceBean
        java:module/RelatorioProcessamentoArquivoCampanhaServiceBean

2026-11-30 14:50:53,613 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'EmpregadoDao' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/EmpregadoDao!br.gov.caixa.sirta.dao.EmpregadoDao
        java:app/sirta-ejb-06.68.01.04/EmpregadoDao!br.gov.caixa.sirta.dao.EmpregadoDao
        java:module/EmpregadoDao!br.gov.caixa.sirta.dao.EmpregadoDao
        java:global/sirta-ear/sirta-ejb-06.68.01.04/EmpregadoDao
        java:app/sirta-ejb-06.68.01.04/EmpregadoDao
        java:module/EmpregadoDao

2026-11-30 14:50:53,613 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'RegistroElegivelServiceBean' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/RegistroElegivelServiceBean!br.gov.caixa.sirta.service.RegistroElegivelService
        java:app/sirta-ejb-06.68.01.04/RegistroElegivelServiceBean!br.gov.caixa.sirta.service.RegistroElegivelService
        java:module/RegistroElegivelServiceBean!br.gov.caixa.sirta.service.RegistroElegivelService
        java:global/sirta-ear/sirta-ejb-06.68.01.04/RegistroElegivelServiceBean
        java:app/sirta-ejb-06.68.01.04/RegistroElegivelServiceBean
        java:module/RegistroElegivelServiceBean

2026-11-30 14:50:53,613 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'ProdutoDao' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/ProdutoDao!br.gov.caixa.sirta.dao.ProdutoDao
        java:app/sirta-ejb-06.68.01.04/ProdutoDao!br.gov.caixa.sirta.dao.ProdutoDao
        java:module/ProdutoDao!br.gov.caixa.sirta.dao.ProdutoDao
        java:global/sirta-ear/sirta-ejb-06.68.01.04/ProdutoDao
        java:app/sirta-ejb-06.68.01.04/ProdutoDao
        java:module/ProdutoDao

2026-11-30 14:50:53,613 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'ComprovanteLancamentoCampanhaBean' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/ComprovanteLancamentoCampanhaBean!br.gov.caixa.sirta.service.ComprovanteLancamentoCampanhaService
        java:app/sirta-ejb-06.68.01.04/ComprovanteLancamentoCampanhaBean!br.gov.caixa.sirta.service.ComprovanteLancamentoCampanhaService
        java:module/ComprovanteLancamentoCampanhaBean!br.gov.caixa.sirta.service.ComprovanteLancamentoCampanhaService
        java:global/sirta-ear/sirta-ejb-06.68.01.04/ComprovanteLancamentoCampanhaBean
        java:app/sirta-ejb-06.68.01.04/ComprovanteLancamentoCampanhaBean
        java:module/ComprovanteLancamentoCampanhaBean

2026-11-30 14:50:53,613 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'MarcaContaEspecificaDao' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/MarcaContaEspecificaDao!br.gov.caixa.sirta.dao.MarcaContaEspecificaDao
        java:app/sirta-ejb-06.68.01.04/MarcaContaEspecificaDao!br.gov.caixa.sirta.dao.MarcaContaEspecificaDao
        java:module/MarcaContaEspecificaDao!br.gov.caixa.sirta.dao.MarcaContaEspecificaDao
        java:global/sirta-ear/sirta-ejb-06.68.01.04/MarcaContaEspecificaDao
        java:app/sirta-ejb-06.68.01.04/MarcaContaEspecificaDao
        java:module/MarcaContaEspecificaDao

2026-11-30 14:50:53,613 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'RelatorioContabilDao' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/RelatorioContabilDao!br.gov.caixa.sirta.dao.RelatorioContabilDao
        java:app/sirta-ejb-06.68.01.04/RelatorioContabilDao!br.gov.caixa.sirta.dao.RelatorioContabilDao
        java:module/RelatorioContabilDao!br.gov.caixa.sirta.dao.RelatorioContabilDao
        java:global/sirta-ear/sirta-ejb-06.68.01.04/RelatorioContabilDao
        java:app/sirta-ejb-06.68.01.04/RelatorioContabilDao
        java:module/RelatorioContabilDao

2026-11-30 14:50:53,613 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'DetalheMovimentoAuditoriaPorModuloLancamantoCampanha' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloLancamantoCampanha!br.gov.caixa.sirta.to.DetalheMovimentoAuditoriaPorModulo
        java:app/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloLancamantoCampanha!br.gov.caixa.sirta.to.DetalheMovimentoAuditoriaPorModulo
        java:module/DetalheMovimentoAuditoriaPorModuloLancamantoCampanha!br.gov.caixa.sirta.to.DetalheMovimentoAuditoriaPorModulo
        java:global/sirta-ear/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloLancamantoCampanha
        java:app/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloLancamantoCampanha
        java:module/DetalheMovimentoAuditoriaPorModuloLancamantoCampanha

2026-11-30 14:50:53,613 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'DetalheMovimentoAuditoriaPorModuloConfMensagemRodape' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloConfMensagemRodape!br.gov.caixa.sirta.to.DetalheMovimentoAuditoriaPorModulo
        java:app/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloConfMensagemRodape!br.gov.caixa.sirta.to.DetalheMovimentoAuditoriaPorModulo
        java:module/DetalheMovimentoAuditoriaPorModuloConfMensagemRodape!br.gov.caixa.sirta.to.DetalheMovimentoAuditoriaPorModulo
        java:global/sirta-ear/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloConfMensagemRodape
        java:app/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloConfMensagemRodape
        java:module/DetalheMovimentoAuditoriaPorModuloConfMensagemRodape

2026-11-30 14:50:53,614 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'CampanhaDevolucaoServiceBean' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/CampanhaDevolucaoServiceBean!br.gov.caixa.sirta.service.CampanhaDevolucaoService
        java:app/sirta-ejb-06.68.01.04/CampanhaDevolucaoServiceBean!br.gov.caixa.sirta.service.CampanhaDevolucaoService
        java:module/CampanhaDevolucaoServiceBean!br.gov.caixa.sirta.service.CampanhaDevolucaoService
        java:global/sirta-ear/sirta-ejb-06.68.01.04/CampanhaDevolucaoServiceBean
        java:app/sirta-ejb-06.68.01.04/CampanhaDevolucaoServiceBean
        java:module/CampanhaDevolucaoServiceBean

2026-11-30 14:50:53,614 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'DetalheMovimentoAuditoriaPorModuloConfParametroRoteiroPadrao' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloConfParametroRoteiroPadrao!br.gov.caixa.sirta.to.DetalheMovimentoAuditoriaPorModulo
        java:app/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloConfParametroRoteiroPadrao!br.gov.caixa.sirta.to.DetalheMovimentoAuditoriaPorModulo
        java:module/DetalheMovimentoAuditoriaPorModuloConfParametroRoteiroPadrao!br.gov.caixa.sirta.to.DetalheMovimentoAuditoriaPorModulo
        java:global/sirta-ear/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloConfParametroRoteiroPadrao
        java:app/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloConfParametroRoteiroPadrao
        java:module/DetalheMovimentoAuditoriaPorModuloConfParametroRoteiroPadrao

2026-11-30 14:50:53,614 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'PublicacaoServiceBean' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/PublicacaoServiceBean!br.gov.caixa.sirta.service.PublicacaoService
        java:app/sirta-ejb-06.68.01.04/PublicacaoServiceBean!br.gov.caixa.sirta.service.PublicacaoService
        java:module/PublicacaoServiceBean!br.gov.caixa.sirta.service.PublicacaoService
        java:global/sirta-ear/sirta-ejb-06.68.01.04/PublicacaoServiceBean
        java:app/sirta-ejb-06.68.01.04/PublicacaoServiceBean
        java:module/PublicacaoServiceBean

2026-11-30 14:50:53,614 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'DetalheMovimentoAuditoriaPorModuloConfResponsavelGestao' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloConfResponsavelGestao!br.gov.caixa.sirta.to.DetalheMovimentoAuditoriaPorModulo
        java:app/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloConfResponsavelGestao!br.gov.caixa.sirta.to.DetalheMovimentoAuditoriaPorModulo
        java:module/DetalheMovimentoAuditoriaPorModuloConfResponsavelGestao!br.gov.caixa.sirta.to.DetalheMovimentoAuditoriaPorModulo
        java:global/sirta-ear/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloConfResponsavelGestao
        java:app/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloConfResponsavelGestao
        java:module/DetalheMovimentoAuditoriaPorModuloConfResponsavelGestao

2026-11-30 14:50:53,614 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'EnvioLancamentoServiceBean' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/EnvioLancamentoServiceBean!br.gov.caixa.sirta.service.EnvioLancamentoService
        java:app/sirta-ejb-06.68.01.04/EnvioLancamentoServiceBean!br.gov.caixa.sirta.service.EnvioLancamentoService
        java:module/EnvioLancamentoServiceBean!br.gov.caixa.sirta.service.EnvioLancamentoService
        java:global/sirta-ear/sirta-ejb-06.68.01.04/EnvioLancamentoServiceBean
        java:app/sirta-ejb-06.68.01.04/EnvioLancamentoServiceBean
        java:module/EnvioLancamentoServiceBean

2026-11-30 14:50:53,614 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'FaixaHistoricoExtratoBean' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/FaixaHistoricoExtratoBean!br.gov.caixa.sirta.service.FaixaHistoricoExtratoService
        java:app/sirta-ejb-06.68.01.04/FaixaHistoricoExtratoBean!br.gov.caixa.sirta.service.FaixaHistoricoExtratoService
        java:module/FaixaHistoricoExtratoBean!br.gov.caixa.sirta.service.FaixaHistoricoExtratoService
        java:global/sirta-ear/sirta-ejb-06.68.01.04/FaixaHistoricoExtratoBean
        java:app/sirta-ejb-06.68.01.04/FaixaHistoricoExtratoBean
        java:module/FaixaHistoricoExtratoBean

2026-11-30 14:50:53,614 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'ProcessaArquivoCampanhaServiceBean' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/ProcessaArquivoCampanhaServiceBean!br.gov.caixa.sirta.service.ProcessaArquivoCampanhaService
        java:app/sirta-ejb-06.68.01.04/ProcessaArquivoCampanhaServiceBean!br.gov.caixa.sirta.service.ProcessaArquivoCampanhaService
        java:module/ProcessaArquivoCampanhaServiceBean!br.gov.caixa.sirta.service.ProcessaArquivoCampanhaService
        java:global/sirta-ear/sirta-ejb-06.68.01.04/ProcessaArquivoCampanhaServiceBean
        java:app/sirta-ejb-06.68.01.04/ProcessaArquivoCampanhaServiceBean
        java:module/ProcessaArquivoCampanhaServiceBean

2026-11-30 14:50:53,614 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'ContaClienteIsencaoDao' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/ContaClienteIsencaoDao!br.gov.caixa.sirta.dao.ContaClienteIsencaoDao
        java:app/sirta-ejb-06.68.01.04/ContaClienteIsencaoDao!br.gov.caixa.sirta.dao.ContaClienteIsencaoDao
        java:module/ContaClienteIsencaoDao!br.gov.caixa.sirta.dao.ContaClienteIsencaoDao
        java:global/sirta-ear/sirta-ejb-06.68.01.04/ContaClienteIsencaoDao
        java:app/sirta-ejb-06.68.01.04/ContaClienteIsencaoDao
        java:module/ContaClienteIsencaoDao

2026-11-30 14:50:53,614 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'EventoContabilDao' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/EventoContabilDao!br.gov.caixa.sirta.dao.EventoContabilDao
        java:app/sirta-ejb-06.68.01.04/EventoContabilDao!br.gov.caixa.sirta.dao.EventoContabilDao
        java:module/EventoContabilDao!br.gov.caixa.sirta.dao.EventoContabilDao
        java:global/sirta-ear/sirta-ejb-06.68.01.04/EventoContabilDao
        java:app/sirta-ejb-06.68.01.04/EventoContabilDao
        java:module/EventoContabilDao

2026-11-30 14:50:53,614 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'RelatorioCampanhaDao' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/RelatorioCampanhaDao!br.gov.caixa.sirta.dao.RelatorioCampanhaDao
        java:app/sirta-ejb-06.68.01.04/RelatorioCampanhaDao!br.gov.caixa.sirta.dao.RelatorioCampanhaDao
        java:module/RelatorioCampanhaDao!br.gov.caixa.sirta.dao.RelatorioCampanhaDao
        java:global/sirta-ear/sirta-ejb-06.68.01.04/RelatorioCampanhaDao
        java:app/sirta-ejb-06.68.01.04/RelatorioCampanhaDao
        java:module/RelatorioCampanhaDao

2026-11-30 14:50:53,614 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'RegistroElegivelDao' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/RegistroElegivelDao!br.gov.caixa.sirta.dao.RegistroElegivelDao
        java:app/sirta-ejb-06.68.01.04/RegistroElegivelDao!br.gov.caixa.sirta.dao.RegistroElegivelDao
        java:module/RegistroElegivelDao!br.gov.caixa.sirta.dao.RegistroElegivelDao
        java:global/sirta-ear/sirta-ejb-06.68.01.04/RegistroElegivelDao
        java:app/sirta-ejb-06.68.01.04/RegistroElegivelDao
        java:module/RegistroElegivelDao

2026-11-30 14:50:53,614 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'HistoricoServiceBean' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/HistoricoServiceBean!br.gov.caixa.sirta.service.HistoricoService
        java:app/sirta-ejb-06.68.01.04/HistoricoServiceBean!br.gov.caixa.sirta.service.HistoricoService
        java:module/HistoricoServiceBean!br.gov.caixa.sirta.service.HistoricoService
        java:global/sirta-ear/sirta-ejb-06.68.01.04/HistoricoServiceBean
        java:app/sirta-ejb-06.68.01.04/HistoricoServiceBean
        java:module/HistoricoServiceBean

2026-11-30 14:50:53,614 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'TarifaServiceBean' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/TarifaServiceBean!br.gov.caixa.sirta.service.TarifaService
        java:app/sirta-ejb-06.68.01.04/TarifaServiceBean!br.gov.caixa.sirta.service.TarifaService
        java:module/TarifaServiceBean!br.gov.caixa.sirta.service.TarifaService
        java:global/sirta-ear/sirta-ejb-06.68.01.04/TarifaServiceBean
        java:app/sirta-ejb-06.68.01.04/TarifaServiceBean
        java:module/TarifaServiceBean

2026-11-30 14:50:53,614 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'GrupoServicoPublicacaoServiceBean' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/GrupoServicoPublicacaoServiceBean!br.gov.caixa.sirta.service.GrupoServicoPublicacaoService
        java:app/sirta-ejb-06.68.01.04/GrupoServicoPublicacaoServiceBean!br.gov.caixa.sirta.service.GrupoServicoPublicacaoService
        java:module/GrupoServicoPublicacaoServiceBean!br.gov.caixa.sirta.service.GrupoServicoPublicacaoService
        java:global/sirta-ear/sirta-ejb-06.68.01.04/GrupoServicoPublicacaoServiceBean
        java:app/sirta-ejb-06.68.01.04/GrupoServicoPublicacaoServiceBean
        java:module/GrupoServicoPublicacaoServiceBean

2026-11-30 14:50:53,614 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'AtendimentoVirtualServiceBean' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/AtendimentoVirtualServiceBean!br.gov.caixa.sirta.service.AtendimentoVirtualService
        java:app/sirta-ejb-06.68.01.04/AtendimentoVirtualServiceBean!br.gov.caixa.sirta.service.AtendimentoVirtualService
        java:module/AtendimentoVirtualServiceBean!br.gov.caixa.sirta.service.AtendimentoVirtualService
        java:global/sirta-ear/sirta-ejb-06.68.01.04/AtendimentoVirtualServiceBean
        java:app/sirta-ejb-06.68.01.04/AtendimentoVirtualServiceBean
        java:module/AtendimentoVirtualServiceBean

2026-11-30 14:50:53,614 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'RelatorioListaServicosServiceBean' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/RelatorioListaServicosServiceBean!br.gov.caixa.sirta.service.RelatorioListaServicosService
        java:app/sirta-ejb-06.68.01.04/RelatorioListaServicosServiceBean!br.gov.caixa.sirta.service.RelatorioListaServicosService
        java:module/RelatorioListaServicosServiceBean!br.gov.caixa.sirta.service.RelatorioListaServicosService
        java:global/sirta-ear/sirta-ejb-06.68.01.04/RelatorioListaServicosServiceBean
        java:app/sirta-ejb-06.68.01.04/RelatorioListaServicosServiceBean
        java:module/RelatorioListaServicosServiceBean

2026-11-30 14:50:53,614 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'DetalheMovimentoAuditoriaPorModuloConfPrazoGestao' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloConfPrazoGestao!br.gov.caixa.sirta.to.DetalheMovimentoAuditoriaPorModulo
        java:app/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloConfPrazoGestao!br.gov.caixa.sirta.to.DetalheMovimentoAuditoriaPorModulo
        java:module/DetalheMovimentoAuditoriaPorModuloConfPrazoGestao!br.gov.caixa.sirta.to.DetalheMovimentoAuditoriaPorModulo
        java:global/sirta-ear/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloConfPrazoGestao
        java:app/sirta-ejb-06.68.01.04/DetalheMovimentoAuditoriaPorModuloConfPrazoGestao
        java:module/DetalheMovimentoAuditoriaPorModuloConfPrazoGestao

2026-11-30 14:50:53,614 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'HSMCaixaServiceBean' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/HSMCaixaServiceBean!br.gov.caixa.sirta.service.HSMCaixaService
        java:app/sirta-ejb-06.68.01.04/HSMCaixaServiceBean!br.gov.caixa.sirta.service.HSMCaixaService
        java:module/HSMCaixaServiceBean!br.gov.caixa.sirta.service.HSMCaixaService
        java:global/sirta-ear/sirta-ejb-06.68.01.04/HSMCaixaServiceBean
        java:app/sirta-ejb-06.68.01.04/HSMCaixaServiceBean
        java:module/HSMCaixaServiceBean

2026-11-30 14:50:53,614 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'TributoDao' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/TributoDao!br.gov.caixa.sirta.dao.TributoDao
        java:app/sirta-ejb-06.68.01.04/TributoDao!br.gov.caixa.sirta.dao.TributoDao
        java:module/TributoDao!br.gov.caixa.sirta.dao.TributoDao
        java:global/sirta-ear/sirta-ejb-06.68.01.04/TributoDao
        java:app/sirta-ejb-06.68.01.04/TributoDao
        java:module/TributoDao

2026-11-30 14:50:53,614 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'SictbServiceBean' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/SictbServiceBean!br.gov.caixa.sirta.service.SictbService
        java:app/sirta-ejb-06.68.01.04/SictbServiceBean!br.gov.caixa.sirta.service.SictbService
        java:module/SictbServiceBean!br.gov.caixa.sirta.service.SictbService
        java:global/sirta-ear/sirta-ejb-06.68.01.04/SictbServiceBean
        java:app/sirta-ejb-06.68.01.04/SictbServiceBean
        java:module/SictbServiceBean

2026-11-30 14:50:53,614 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'RelatorioDao' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/RelatorioDao!br.gov.caixa.sirta.dao.RelatorioDao
        java:app/sirta-ejb-06.68.01.04/RelatorioDao!br.gov.caixa.sirta.dao.RelatorioDao
        java:module/RelatorioDao!br.gov.caixa.sirta.dao.RelatorioDao
        java:global/sirta-ear/sirta-ejb-06.68.01.04/RelatorioDao
        java:app/sirta-ejb-06.68.01.04/RelatorioDao
        java:module/RelatorioDao

2026-11-30 14:50:53,614 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'RelatorioContabilBean' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/RelatorioContabilBean!br.gov.caixa.sirta.service.RelatorioContabilService
        java:app/sirta-ejb-06.68.01.04/RelatorioContabilBean!br.gov.caixa.sirta.service.RelatorioContabilService
        java:module/RelatorioContabilBean!br.gov.caixa.sirta.service.RelatorioContabilService
        java:global/sirta-ear/sirta-ejb-06.68.01.04/RelatorioContabilBean
        java:app/sirta-ejb-06.68.01.04/RelatorioContabilBean
        java:module/RelatorioContabilBean

2026-11-30 14:50:53,614 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'EmailPublicacaoDao' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/EmailPublicacaoDao!br.gov.caixa.sirta.dao.EmailPublicacaoDao
        java:app/sirta-ejb-06.68.01.04/EmailPublicacaoDao!br.gov.caixa.sirta.dao.EmailPublicacaoDao
        java:module/EmailPublicacaoDao!br.gov.caixa.sirta.dao.EmailPublicacaoDao
        java:global/sirta-ear/sirta-ejb-06.68.01.04/EmailPublicacaoDao
        java:app/sirta-ejb-06.68.01.04/EmailPublicacaoDao
        java:module/EmailPublicacaoDao

2026-11-30 14:50:53,614 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'MovimentoGuiaCampanhaDao' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/MovimentoGuiaCampanhaDao!br.gov.caixa.sirta.dao.MovimentoGuiaCampanhaDao
        java:app/sirta-ejb-06.68.01.04/MovimentoGuiaCampanhaDao!br.gov.caixa.sirta.dao.MovimentoGuiaCampanhaDao
        java:module/MovimentoGuiaCampanhaDao!br.gov.caixa.sirta.dao.MovimentoGuiaCampanhaDao
        java:global/sirta-ear/sirta-ejb-06.68.01.04/MovimentoGuiaCampanhaDao
        java:app/sirta-ejb-06.68.01.04/MovimentoGuiaCampanhaDao
        java:module/MovimentoGuiaCampanhaDao

2026-11-30 14:50:53,614 INFO  [org.jboss.as.ejb3.deployment] (MSC service thread 1-3) WFLYEJB0473: As associações JNDI para o bean de sessão chamado 'AtendimentoVirtualDao' na unidade de implementação 'subdeployment "sirta-ejb-06.68.01.04.jar" of deployment "sirta-ear.ear"' são como segue:

        java:global/sirta-ear/sirta-ejb-06.68.01.04/AtendimentoVirtualDao!br.gov.caixa.sirta.dao.AtendimentoVirtualDao
        java:app/sirta-ejb-06.68.01.04/AtendimentoVirtualDao!br.gov.caixa.sirta.dao.AtendimentoVirtualDao
        java:module/AtendimentoVirtualDao!br.gov.caixa.sirta.dao.AtendimentoVirtualDao
        java:global/sirta-ear/sirta-ejb-06.68.01.04/AtendimentoVirtualDao
        java:app/sirta-ejb-06.68.01.04/AtendimentoVirtualDao
        java:module/AtendimentoVirtualDao

2026-11-30 14:50:53,690 WARN  [org.jboss.as.jaxrs] (MSC service thread 1-2) WFLYRS0018: Uso explícito da anotação Jackson em uma implantação de Jakarta RESTful Web Services; o sistema desativará o processamento de Jakarta JSON Binding para a implantação atual. Considere definir a propriedade 'resteasy.preferJacksonOverJsonB' para 'falso' para restaurar o Jakarta JSON Binding.
2026-11-30 14:50:53,704 WARN  [org.jboss.as.jaxrs] (MSC service thread 1-4) WFLYRS0018: Uso explícito da anotação Jackson em uma implantação de Jakarta RESTful Web Services; o sistema desativará o processamento de Jakarta JSON Binding para a implantação atual. Considere definir a propriedade 'resteasy.preferJacksonOverJsonB' para 'falso' para restaurar o Jakarta JSON Binding.
2026-11-30 14:50:53,709 WARN  [org.jboss.as.jaxrs] (MSC service thread 1-1) WFLYRS0018: Uso explícito da anotação Jackson em uma implantação de Jakarta RESTful Web Services; o sistema desativará o processamento de Jakarta JSON Binding para a implantação atual. Considere definir a propriedade 'resteasy.preferJacksonOverJsonB' para 'falso' para restaurar o Jakarta JSON Binding.
2026-11-30 14:50:53,715 WARN  [org.jboss.as.jaxrs] (MSC service thread 1-4) WFLYRS0018: Uso explícito da anotação Jackson em uma implantação de Jakarta RESTful Web Services; o sistema desativará o processamento de Jakarta JSON Binding para a implantação atual. Considere definir a propriedade 'resteasy.preferJacksonOverJsonB' para 'falso' para restaurar o Jakarta JSON Binding.
2026-11-30 14:50:53,733 WARN  [org.jboss.as.jaxrs] (MSC service thread 1-1) WFLYRS0018: Uso explícito da anotação Jackson em uma implantação de Jakarta RESTful Web Services; o sistema desativará o processamento de Jakarta JSON Binding para a implantação atual. Considere definir a propriedade 'resteasy.preferJacksonOverJsonB' para 'falso' para restaurar o Jakarta JSON Binding.
2026-11-30 14:50:54,082 INFO  [org.jipijapa] (MSC service thread 1-2) JIPIORMV53020253: Cache de segundo nível habilitado para sirta-ear.ear/sirta-ejb-06.68.01.04.jar#sirta-persistence-unit
2026-11-30 14:50:54,257 ERROR [org.jboss.as.controller.management-operation] (DeploymentScanner-threads - 2) WFLYCTL0013: Falha na operação ("full-replace-deployment") - endereço ([]) - falha na descrição: {
    "WFLYCTL0412: Serviços necessários que não estão instalados:" => [
        "jboss.naming.context.java.jms.SidConnectionFactory",
        "jboss.naming.context.java.jms.\"SIBAR.REQ.DEBITO_CONTA\"",
        "jboss.security.security-domain.jaas-sirta",
        "jboss.security.security-domain.java:/jaas/jaas-sirta",
        "jboss.naming.context.java.jms.\"SIBAR.RSP.DEBITO_CONTA\"",
        "jboss.naming.context.java.jms.SicliConnectionFactory",
        "jboss.naming.context.java.jms.SispiPixQueueConnectionFactory",
        "jboss.naming.context.java.jms.\"SISPI.REQ.SIRTA_PIX\"",
        "jboss.naming.context.java.jms.\"SIBAR.REQ.CONSULTA_CLIENTE\"",
        "jboss.naming.context.java.jms.\"SIBAR.RSP.CONSULTA_CLIENTE\"",
        "jboss.naming.context.java.jdbc.OracleSirtaDS"
    ],
    "WFLYCTL0180: Os serviços com falta/indisponibilidade de dependências " => [
        "jboss.naming.context.java.comp.sirta-ear.\"sibar-ejb-06.68.01.04\".SicliJmsServiceBean.env.\"br.gov.caixa.sibar.service.SicliJmsServiceBean\".connectionFactory faltam [jboss.naming.context.java.jms.SicliConnectionFactory]",
        "jboss.naming.context.java.comp.sirta-ear.\"sibar-ejb-06.68.01.04\".SicliJmsServiceBean.env.\"br.gov.caixa.sibar.service.SicliJmsServiceBean\".queueRSP faltam [jboss.naming.context.java.jms.\"SIBAR.RSP.CONSULTA_CLIENTE\"]",
        "jboss.persistenceunit.\"sirta-ear.ear/sirta-ejb-06.68.01.04.jar#sirta-persistence-unit\" faltam [jboss.naming.context.java.jdbc.OracleSirtaDS]",
        "jboss.deployment.subunit.\"sirta-ear.ear\".\"sirta-web-06.68.01.04.war\".component.MontaCachevisaoCampanha.CREATE faltam [jboss.security.security-domain.java:/jaas/jaas-sirta]",
        "jboss.naming.context.java.comp.sirta-ear.\"sibar-ejb-06.68.01.04\".SidJmsServiceBean.env.\"br.gov.caixa.sibar.service.SidJmsServiceBean\".queueREQ faltam [jboss.naming.context.java.jms.\"SIBAR.REQ.DEBITO_CONTA\"]",
        "jboss.naming.context.java.comp.sirta-ear.\"sibar-ejb-06.68.01.04\".SidJmsServiceBean.env.\"br.gov.caixa.sibar.service.SidJmsServiceBean\".connectionFactory faltam [jboss.naming.context.java.jms.SidConnectionFactory]",
        "jboss.naming.context.java.comp.sirta-ear.\"sirta-ejb-06.68.01.04\".CampanhaDevolucaoPixServiceBean.env.\"br.gov.caixa.sirta.service.CampanhaDevolucaoPixServiceBean\".queueREQ faltam [jboss.naming.context.java.jms.\"SISPI.REQ.SIRTA_PIX\"]",
        "jboss.naming.context.java.comp.sirta-ear.\"sibar-ejb-06.68.01.04\".SidJmsServiceBean.env.\"br.gov.caixa.sibar.service.SidJmsServiceBean\".queueRSP faltam [jboss.naming.context.java.jms.\"SIBAR.RSP.DEBITO_CONTA\"]",
        "jboss.naming.context.java.comp.sirta-ear.\"sibar-ejb-06.68.01.04\".SicliJmsServiceBean.env.\"br.gov.caixa.sibar.service.SicliJmsServiceBean\".queueREQ faltam [jboss.naming.context.java.jms.\"SIBAR.REQ.CONSULTA_CLIENTE\"]",
        "jboss.persistenceunit.\"sirta-ear.ear/sirta-ejb-06.68.01.04.jar#sirta-persistence-unit\".__FIRST_PHASE__ faltam [jboss.naming.context.java.jdbc.OracleSirtaDS]",
        "jboss.deployment.subunit.\"sirta-ear.ear\".\"sirta-web-06.68.01.04.war\".component.InitDatabase.CREATE faltam [jboss.security.security-domain.java:/jaas/jaas-sirta]",
        "jboss.naming.context.java.comp.sirta-ear.\"sirta-ejb-06.68.01.04\".CampanhaDevolucaoPixServiceBean.env.\"br.gov.caixa.sirta.service.CampanhaDevolucaoPixServiceBean\".connectionFactory faltam [jboss.naming.context.java.jms.SispiPixQueueConnectionFactory]",
        "jboss.deployment.subunit.\"sirta-ear.ear\".\"sirta-web-06.68.01.04.war\".undertow-deployment.UndertowDeploymentInfoService faltam [jboss.security.security-domain.jaas-sirta]"
    ]
}
2026-11-30 14:50:54,291 INFO  [org.jboss.as.server] (DeploymentScanner-threads - 2) WFLYSRV0016: A implantação "sirta-ear.ear" foi substituída pela implantação "sirta-ear.ear"

