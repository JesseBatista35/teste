
[root@caddeapllx2898 p585600]# cat /opt/jboss-eap/standalone/deployments/*.failed
"{
    \"WFLYCTL0412: Serviços necessários que não estão instalados:\" => [
        \"jboss.naming.context.java.jms.SidConnectionFactory\",
        \"jboss.naming.context.java.jms.\\\"SIBAR.REQ.DEBITO_CONTA\\\"\",
        \"jboss.security.security-domain.jaas-sirta\",
        \"jboss.security.security-domain.java:/jaas/jaas-sirta\",
        \"jboss.naming.context.java.jms.\\\"SIBAR.RSP.DEBITO_CONTA\\\"\",
        \"jboss.naming.context.java.jms.SicliConnectionFactory\",
        \"jboss.naming.context.java.jms.SispiPixQueueConnectionFactory\",
        \"jboss.naming.context.java.jms.\\\"SISPI.REQ.SIRTA_PIX\\\"\",
        \"jboss.naming.context.java.jms.\\\"SIBAR.REQ.CONSULTA_CLIENTE\\\"\",
        \"jboss.naming.context.java.jms.\\\"SIBAR.RSP.CONSULTA_CLIENTE\\\"\",
        \"jboss.naming.context.java.jdbc.OracleSirtaDS\"
    ],
    \"WFLYCTL0180: Os serviços com falta/indisponibilidade de dependências \" => [
        \"jboss.naming.context.java.comp.sirta-ear.\\\"sibar-ejb-06.68.01.04\\\".SidJmsServiceBean.env.\\\"br.gov.caixa.sibar.service.SidJmsServiceBean\\\".queueREQ faltam [jboss.naming.context.java.jms.\\\"SIBAR.REQ.DEBITO_CONTA\\\"]\",
        \"jboss.naming.context.java.comp.sirta-ear.\\\"sibar-ejb-06.68.01.04\\\".SicliJmsServiceBean.env.\\\"br.gov.caixa.sibar.service.SicliJmsServiceBean\\\".connectionFactory faltam [jboss.naming.context.java.jms.SicliConnectionFactory]\",
        \"jboss.naming.context.java.comp.sirta-ear.\\\"sibar-ejb-06.68.01.04\\\".SicliJmsServiceBean.env.\\\"br.gov.caixa.sibar.service.SicliJmsServiceBean\\\".queueRSP faltam [jboss.naming.context.java.jms.\\\"SIBAR.RSP.CONSULTA_CLIENTE\\\"]\",
        \"jboss.naming.context.java.comp.sirta-ear.\\\"sirta-ejb-06.68.01.04\\\".CampanhaDevolucaoPixServiceBean.env.\\\"br.gov.caixa.sirta.service.CampanhaDevolucaoPixServiceBean\\\".queueREQ faltam [jboss.naming.context.java.jms.\\\"SISPI.REQ.SIRTA_PIX\\\"]\",
        \"jboss.deployment.subunit.\\\"sirta-ear.ear\\\".\\\"sirta-web-06.68.01.04.war\\\".component.MontaCachevisaoCampanha.CREATE faltam [jboss.security.security-domain.java:/jaas/jaas-sirta]\",
        \"jboss.persistenceunit.\\\"sirta-ear.ear/sirta-ejb-06.68.01.04.jar#sirta-persistence-unit\\\" faltam [jboss.naming.context.java.jdbc.OracleSirtaDS]\",
        \"jboss.deployment.subunit.\\\"sirta-ear.ear\\\".\\\"sirta-web-06.68.01.04.war\\\".undertow-deployment.UndertowDeploymentInfoService faltam [jboss.security.security-domain.jaas-sirta]\",
        \"jboss.deployment.subunit.\\\"sirta-ear.ear\\\".\\\"sirta-web-06.68.01.04.war\\\".component.InitDatabase.CREATE faltam [jboss.security.security-domain.java:/jaas/jaas-sirta]\",
        \"jboss.naming.context.java.comp.sirta-ear.\\\"sirta-ejb-06.68.01.04\\\".CampanhaDevolucaoPixServiceBean.env.\\\"br.gov.caixa.sirta.service.CampanhaDevolucaoPixServiceBean\\\".connectionFactory faltam [jboss.naming.context.java.jms.SispiPixQueueConnectionFactory]\",
        \"jboss.naming.context.java.comp.sirta-ear.\\\"sibar-ejb-06.68.01.04\\\".SicliJmsServiceBean.env.\\\"br.gov.caixa.sibar.service.SicliJmsServiceBean\\\".queueREQ faltam [jboss.naming.context.java.jms.\\\"SIBAR.REQ.CONSULTA_CLIENTE\\\"]\",
        \"jboss.persistenceunit.\\\"sirta-ear.ear/sirta-ejb-06.68.01.04.jar#sirta-persistence-unit\\\".__FIRST_PHASE__ faltam [jboss.naming.context.java.jdbc.OracleSirtaDS]\",
        \"jboss.naming.context.java.comp.sirta-ear.\\\"sibar-ejb-06.68.01.04\\\".SidJmsServiceBean.env.\\\"br.gov.caixa.sibar.service.SidJmsServiceBean\\\".queueRSP faltam [jboss.naming.context.java.jms.\\\"SIBAR.RSP.DEBITO_CONTA\\\"]\",
        \"jboss.naming.context.java.comp.sirta-ear.\\\"sibar-ejb-06.68.01.04\\\".SidJmsServiceBean.env.\\\"br.gov.caixa.sibar.service.SidJmsServiceBean\\\".connectionFactory faltam [jboss.naming.context.java.jms.SidConnectionFactory]\"
    ]
}"[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]# ls -la /opt/jboss-eap/standalone/deployments/
total 90964
drwxrwxr-x 2 jboss jboss       55 nov 30 15:32 .
drwxrwxr-x 8 jboss jboss       91 nov 25 14:27 ..
-rwxrw-rw- 1 jboss jboss 93140146 nov 30 15:32 sirta-ear.ear
-rw-r--r-- 1 jboss jboss     3836 nov 30 15:32 sirta-ear.ear.failed
[root@caddeapllx2898 p585600]#
