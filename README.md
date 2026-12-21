
[p585600@caddeapllx1908 ~]$
[p585600@caddeapllx1908 ~]$
[p585600@caddeapllx1908 ~]$ cd /tmp && unzip -o -q /opt/jboss-eap/standalone/deployments/sisaq-ear.ear 'sisaq-web*.war'
error:  cannot delete old sisaq-web-1.27.0-SNAPSHOT.war
        Operation not permitted
[p585600@caddeapllx1908 tmp]$ cd ..
[p585600@caddeapllx1908 /]$ sudo su
[sudo] senha para p585600:
[root@caddeapllx1908 /]#
[root@caddeapllx1908 /]#
[root@caddeapllx1908 /]#
[root@caddeapllx1908 /]# cd /tmp && unzip -o -q /opt/jboss-eap/standalone/deployments/sisaq-ear.ear 'sisaq-web*.war'
unzip -p /tmp/sisaq-web-1.27.0-SNAPSHOT.war WEB-INF/jboss-web.xml WEB-INF/keycloak.json 2>/dev/null
unzip -p /tmp/sisaq-web-1.27.0-SNAPSHOT.war WEB-INF/web.xml | grep -iA3 'login-config'
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE RelativeLayout>
<jboss-web>
    <!-- Links with JBoss the Realm to use -->
    <security-domain flushOnSessionInvalidation="true">sisaqSecurityDomain</security-domain>

</jboss-web>
  <login-config>
   <auth-method>KEYCLOAK</auth-method>
  </login-config>

  <error-page>
    <error-code>403</error-code>
[root@caddeapllx1908 tmp]#
[root@caddeapllx1908 tmp]#
[root@caddeapllx1908 tmp]# CFG=/opt/jboss-eap/standalone/configuration/standalone-full-ha.xml
grep -n 'application-security-domain' $CFG
grep -n 'keycloak' $CFG | head -20
ls /opt/jboss-eap/modules/system/add-ons/keycloak/ 2>/dev/null
24:             <extension module="org.keycloak.keycloak-adapter-subsystem" />
507:            <subsystem xmlns="urn:jboss:domain:keycloak:1.1">
org
[root@caddeapllx1908 tmp]#
[root@caddeapllx1908 tmp]#
[root@caddeapllx1908 tmp]#
[root@caddeapllx1908 tmp]# zgrep -E 'WFLYSRV0010|WFLYSRV0026|Legacy WildFly security' /logs/jboss/jboss-eap/standalone/sisaq-web/server.log.2026-12-1*.gz
/logs/jboss/jboss-eap/standalone/sisaq-web/server.log.2026-12-11.gz:Caused by: java.lang.RuntimeException: Legacy WildFly security layer is no longer supported by the Keycloak WildFly adapter
/logs/jboss/jboss-eap/standalone/sisaq-web/server.log.2026-12-11.gz:    Caused by: java.lang.RuntimeException: Legacy WildFly security layer is no longer supported by the Keycloak WildFly adapter"}}
/logs/jboss/jboss-eap/standalone/sisaq-web/server.log.2026-12-11.gz:2026-12-11 14:59:25,023 INFO  [org.jboss.as.server] (ServerService Thread Pool -- 44) WFLYSRV0010: "sisaq-ear.ear" foi implantado (runtime-name: "sisaq-ear.ear")
/logs/jboss/jboss-eap/standalone/sisaq-web/server.log.2026-12-11.gz:2026-12-11 14:59:25,133 ERROR [org.jboss.as] (Controller Boot Thread) WFLYSRV0026: JBoss EAP 7.4.23.GA (WildFly Core 15.0.43.Final-redhat-00001) iniciado (com erros) em 14098ms - Iniciado(s) 424 de serviços 643 (4 serviços falharam ou tinham dependências ausentes, os serviços 365 estão lentos, passivos ou sob demanda)
/logs/jboss/jboss-eap/standalone/sisaq-web/server.log.2026-12-11.gz:Caused by: java.lang.RuntimeException: Legacy WildFly security layer is no longer supported by the Keycloak WildFly adapter
/logs/jboss/jboss-eap/standalone/sisaq-web/server.log.2026-12-11.gz:    Caused by: java.lang.RuntimeException: Legacy WildFly security layer is no longer supported by the Keycloak WildFly adapter"}}
/logs/jboss/jboss-eap/standalone/sisaq-web/server.log.2026-12-11.gz:2026-12-11 15:03:27,386 INFO  [org.jboss.as.server] (ServerService Thread Pool -- 44) WFLYSRV0010: "sisaq-ear.ear" foi implantado (runtime-name: "sisaq-ear.ear")
/logs/jboss/jboss-eap/standalone/sisaq-web/server.log.2026-12-11.gz:2026-12-11 15:03:27,437 ERROR [org.jboss.as] (Controller Boot Thread) WFLYSRV0026: JBoss EAP 7.4.23.GA (WildFly Core 15.0.43.Final-redhat-00001) iniciado (com erros) em 6654ms - Iniciado(s) 424 de serviços 643 (4 serviços falharam ou tinham dependências ausentes, os serviços 365 estão lentos, passivos ou sob demanda)
/logs/jboss/jboss-eap/standalone/sisaq-web/server.log.2026-12-11.gz:Caused by: java.lang.RuntimeException: Legacy WildFly security layer is no longer supported by the Keycloak WildFly adapter
/logs/jboss/jboss-eap/standalone/sisaq-web/server.log.2026-12-11.gz:    Caused by: java.lang.RuntimeException: Legacy WildFly security layer is no longer supported by the Keycloak WildFly adapter"}}
/logs/jboss/jboss-eap/standalone/sisaq-web/server.log.2026-12-11.gz:2026-12-11 15:03:47,820 INFO  [org.jboss.as.server] (ServerService Thread Pool -- 44) WFLYSRV0010: "sisaq-ear.ear" foi implantado (runtime-name: "sisaq-ear.ear")
/logs/jboss/jboss-eap/standalone/sisaq-web/server.log.2026-12-11.gz:2026-12-11 15:03:47,861 ERROR [org.jboss.as] (Controller Boot Thread) WFLYSRV0026: JBoss EAP 7.4.23.GA (WildFly Core 15.0.43.Final-redhat-00001) iniciado (com erros) em 7219ms - Iniciado(s) 424 de serviços 643 (4 serviços falharam ou tinham dependências ausentes, os serviços 365 estão lentos, passivos ou sob demanda)
/logs/jboss/jboss-eap/standalone/sisaq-web/server.log.2026-12-11.gz:Caused by: java.lang.RuntimeException: Legacy WildFly security layer is no longer supported by the Keycloak WildFly adapter
/logs/jboss/jboss-eap/standalone/sisaq-web/server.log.2026-12-11.gz:    Caused by: java.lang.RuntimeException: Legacy WildFly security layer is no longer supported by the Keycloak WildFly adapter"}}
/logs/jboss/jboss-eap/standalone/sisaq-web/server.log.2026-12-11.gz:2026-12-11 15:09:23,703 INFO  [org.jboss.as.server] (ServerService Thread Pool -- 44) WFLYSRV0010: "sisaq-ear.ear" foi implantado (runtime-name: "sisaq-ear.ear")
/logs/jboss/jboss-eap/standalone/sisaq-web/server.log.2026-12-11.gz:2026-12-11 15:09:23,739 ERROR [org.jboss.as] (Controller Boot Thread) WFLYSRV0026: JBoss EAP 7.4.23.GA (WildFly Core 15.0.43.Final-redhat-00001) iniciado (com erros) em 7781ms - Iniciado(s) 424 de serviços 643 (4 serviços falharam ou tinham dependências ausentes, os serviços 365 estão lentos, passivos ou sob demanda)
/logs/jboss/jboss-eap/standalone/sisaq-web/server.log.2026-12-11.gz:Caused by: java.lang.RuntimeException: Legacy WildFly security layer is no longer supported by the Keycloak WildFly adapter
/logs/jboss/jboss-eap/standalone/sisaq-web/server.log.2026-12-11.gz:    Caused by: java.lang.RuntimeException: Legacy WildFly security layer is no longer supported by the Keycloak WildFly adapter"}}
/logs/jboss/jboss-eap/standalone/sisaq-web/server.log.2026-12-11.gz:2026-12-11 15:45:15,270 INFO  [org.jboss.as.server] (ServerService Thread Pool -- 44) WFLYSRV0010: "sisaq-ear.ear" foi implantado (runtime-name: "sisaq-ear.ear")
/logs/jboss/jboss-eap/standalone/sisaq-web/server.log.2026-12-11.gz:2026-12-11 15:45:15,307 ERROR [org.jboss.as] (Controller Boot Thread) WFLYSRV0026: JBoss EAP 7.4.23.GA (WildFly Core 15.0.43.Final-redhat-00001) iniciado (com erros) em 8336ms - Iniciado(s) 424 de serviços 643 (4 serviços falharam ou tinham dependências ausentes, os serviços 365 estão lentos, passivos ou sob demanda)
/logs/jboss/jboss-eap/standalone/sisaq-web/server.log.2026-12-11.gz:Caused by: java.lang.RuntimeException: Legacy WildFly security layer is no longer supported by the Keycloak WildFly adapter
/logs/jboss/jboss-eap/standalone/sisaq-web/server.log.2026-12-11.gz:    Caused by: java.lang.RuntimeException: Legacy WildFly security layer is no longer supported by the Keycloak WildFly adapter"}}
/logs/jboss/jboss-eap/standalone/sisaq-web/server.log.2026-12-11.gz:2026-12-11 15:55:16,660 INFO  [org.jboss.as.server] (ServerService Thread Pool -- 44) WFLYSRV0010: "sisaq-ear.ear" foi implantado (runtime-name: "sisaq-ear.ear")
/logs/jboss/jboss-eap/standalone/sisaq-web/server.log.2026-12-11.gz:2026-12-11 15:55:16,713 ERROR [org.jboss.as] (Controller Boot Thread) WFLYSRV0026: JBoss EAP 7.4.23.GA (WildFly Core 15.0.43.Final-redhat-00001) iniciado (com erros) em 7095ms - Iniciado(s) 424 de serviços 643 (4 serviços falharam ou tinham dependências ausentes, os serviços 365 estão lentos, passivos ou sob demanda)
[root@caddeapllx1908 tmp]#
