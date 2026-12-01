
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]# LOG=/logs/jboss/jboss-eap/standalone/sirta-legado-esteira/server.log
L=$(grep -n "WFLYSRV0049" $LOG | tail -1 | cut -d: -f1)

echo "===== ERROS DE BOOT ====="
/opt/jboss-eap/bin/jboss-cli.sh -c --controller=localhost:9990 --commands="/core-service=management:read-boot-errors" | grep -E "address|failure-description" | cut -c1-400

echo "===== DATASOURCE / DRIVER NO LOG ====="
sed -n "${L},\$p" $LOG | grep -iE "SirtaDS|OracleSirtaDS|jdbc-driver|WFLYJCA|ORA-" | cut -c1-400 | head -30

echo "===== HORA DO ULTIMO BOOT ====="
sed -n "${L}p" $LOG | cut -c1-120
===== ERROS DE BOOT =====
                "address" => [("subsystem" => "modcluster")]
            "failure-description" => "WFLYMODCLS0014: São necessários um host e uma porta válidos no formulário host:port,  não é válido"
                "address" => [
            "failure-description" => "{\"WFLYCTL0412: Serviços necessários que não estão instalados:\" => [\"jboss.jdbc-driver.ojdbc6\"],\"WFLYCTL0180: Os serviços com falta/indisponibilidade de dependências \" => [\"jboss.driver-demander.java:/jdbc/OracleSirtaDS faltam [jboss.jdbc-driver.ojdbc6]\",\"org.wildfly.data-source.SirtaDS-Des faltam [jboss.jdbc-driver.ojdbc6]\"]}",
                "address" => [
            "failure-description" => "{\"WFLYCTL0412: Serviços necessários que não estão instalados:\" => [\"jboss.jdbc-driver.ojdbc6\",\"jboss.jdbc-driver.ojdbc6\"],\"WFLYCTL0180: Os serviços com falta/indisponibilidade de dependências \" => [\"jboss.driver-demander.java:/jdbc/OracleSirtaDS faltam [jboss.jdbc-driver.ojdbc6]\",\"org.wildfly.data-source.SirtaDS-Des faltam [jboss.jdbc-driver.ojdbc6]
===== DATASOURCE / DRIVER NO LOG =====
2026-12-01 10:00:01,358 INFO  [org.jboss.as.connector.subsystems.datasources] (ServerService Thread Pool -- 47) WFLYJCA0004: Implantação do driver compatível-JDBC class oracle.jdbc.driver.OracleDriver (versão 12.2)
2026-12-01 10:00:01,413 INFO  [org.jboss.as.connector.subsystems.datasources] (ServerService Thread Pool -- 47) WFLYJCA0004: Implantação do driver compatível-JDBC class org.h2.Driver (versão 1.4)
2026-12-01 10:00:01,478 INFO  [org.jboss.as.connector] (MSC service thread 1-3) WFLYJCA0009: Inicialização do Subsistema Jakarta Connectors (WildFly/IronJacamar 1.5.21.Final-redhat-00001)
2026-12-01 10:00:01,613 INFO  [org.jboss.as.connector.deployers.jdbc] (MSC service thread 1-3) WFLYJCA0018: Serviço de driver iniciado com nome-do-driver = oracle
2026-12-01 10:00:01,613 INFO  [org.jboss.as.connector.deployers.jdbc] (MSC service thread 1-3) WFLYJCA0018: Serviço de driver iniciado com nome-do-driver = h2
2026-12-01 10:00:02,350 INFO  [org.jboss.as.connector.subsystems.datasources] (MSC service thread 1-2) WFLYJCA0001: Fonte de dados vinculada[java:jboss/datasources/ExampleDS]
2026-12-01 10:00:03,732 INFO  [org.jboss.as.connector.deployment] (MSC service thread 1-2) WFLYJCA0007: Criação de conexão registrada java:/JmsXA
2026-12-01 10:00:03,937 INFO  [org.jboss.as.connector.deployment] (MSC service thread 1-2) WFLYJCA0002: Conectores de Jakarta vinculados ConnectionFactory [java:/JmsXA]
2026-12-01 10:00:03,938 INFO  [org.jboss.as.connector.deployment] (MSC service thread 1-2) WFLYJCA0118: Vínculo de criação de conexão chamado java:/JmsXA para o alias java:jboss/DefaultJMSConnectionFactory
2026-12-01 10:00:04,291 INFO  [org.jboss.as.connector.deployment] (MSC service thread 1-4) WFLYJCA0007: Criação de conexão registrada java:/jms/SispiPixQueueConnectionFactory
2026-12-01 10:00:04,292 INFO  [org.jboss.as.connector.deployment] (MSC service thread 1-4) WFLYJCA0007: Criação de conexão registrada java:/jms/SicliConnectionFactory
2026-12-01 10:00:04,292 INFO  [org.jboss.as.connector.deployment] (MSC service thread 1-4) WFLYJCA0007: Criação de conexão registrada java:/jms/SidConnectionFactory
2026-12-01 10:00:04,355 INFO  [org.jboss.as.connector.deployment] (MSC service thread 1-4) WFLYJCA0006: Objeto de administrador registrado no java:/jms/SIBAR.RSP.CONSULTA_CLIENTE
2026-12-01 10:00:04,356 INFO  [org.jboss.as.connector.deployment] (MSC service thread 1-4) WFLYJCA0006: Objeto de administrador registrado no java:/jms/SIBAR.RSP.DEBITO_CONTA
2026-12-01 10:00:04,356 INFO  [org.jboss.as.connector.deployment] (MSC service thread 1-4) WFLYJCA0006: Objeto de administrador registrado no java:/jms/SIBAR.REQ.CONSULTA_CLIENTE
2026-12-01 10:00:04,357 INFO  [org.jboss.as.connector.deployment] (MSC service thread 1-4) WFLYJCA0006: Objeto de administrador registrado no java:/jms/SISPI.REQ.SIRTA_PIX
2026-12-01 10:00:04,358 INFO  [org.jboss.as.connector.deployment] (MSC service thread 1-4) WFLYJCA0006: Objeto de administrador registrado no java:/jms/SIBAR.REQ.DEBITO_CONTA
2026-12-01 10:00:04,386 INFO  [org.jboss.as.connector.deployment] (MSC service thread 1-1) WFLYJCA0002: Conectores de Jakarta vinculados ConnectionFactory [java:/jms/SispiPixQueueConnectionFactory]
2026-12-01 10:00:04,387 INFO  [org.jboss.as.connector.deployment] (MSC service thread 1-1) WFLYJCA0002: Conectores de Jakarta vinculados ConnectionFactory [java:/jms/SicliConnectionFactory]
2026-12-01 10:00:04,387 INFO  [org.jboss.as.connector.deployment] (MSC service thread 1-1) WFLYJCA0002: Conectores de Jakarta vinculados AdminObject [java:/jms/SIBAR.RSP.CONSULTA_CLIENTE]
2026-12-01 10:00:04,387 INFO  [org.jboss.as.connector.deployment] (MSC service thread 1-1) WFLYJCA0002: Conectores de Jakarta vinculados AdminObject [java:/jms/SIBAR.REQ.DEBITO_CONTA]
2026-12-01 10:00:04,387 INFO  [org.jboss.as.connector.deployment] (MSC service thread 1-1) WFLYJCA0002: Conectores de Jakarta vinculados ConnectionFactory [java:/jms/SidConnectionFactory]
2026-12-01 10:00:04,387 INFO  [org.jboss.as.connector.deployment] (MSC service thread 1-2) WFLYJCA0002: Conectores de Jakarta vinculados AdminObject [java:/jms/SIBAR.REQ.CONSULTA_CLIENTE]
2026-12-01 10:00:04,387 INFO  [org.jboss.as.connector.deployment] (MSC service thread 1-1) WFLYJCA0002: Conectores de Jakarta vinculados AdminObject [java:/jms/SISPI.REQ.SIRTA_PIX]
2026-12-01 10:00:04,387 INFO  [org.jboss.as.connector.deployment] (MSC service thread 1-4) WFLYJCA0002: Conectores de Jakarta vinculados AdminObject [java:/jms/SIBAR.RSP.DEBITO_CONTA]
    ("data-source" => "SirtaDS-Des")
    "WFLYCTL0412: Serviços necessários que não estão instalados:" => ["jboss.jdbc-driver.ojdbc6"],
        "jboss.driver-demander.java:/jdbc/OracleSirtaDS faltam [jboss.jdbc-driver.ojdbc6]",
        "org.wildfly.data-source.SirtaDS-Des faltam [jboss.jdbc-driver.ojdbc6]"
    ("data-source" => "SirtaDS-Des")
===== HORA DO ULTIMO BOOT =====
2026-12-01 09:59:59,113 INFO  [org.jboss.as] (MSC service thread 1-1) WFLYSRV0049: Inicializando JBoss EAP 7.4.23.GA (Wi
[root@caddeapllx2898 p585600]#
