# 1. Qual security-domain a aplicação pede
cd /tmp && unzip -o -q /opt/jboss-eap/standalone/deployments/sisaq-ear.ear 'sisaq-web*.war'
unzip -p /tmp/sisaq-web-1.27.0-SNAPSHOT.war WEB-INF/jboss-web.xml WEB-INF/keycloak.json 2>/dev/null
unzip -p /tmp/sisaq-web-1.27.0-SNAPSHOT.war WEB-INF/web.xml | grep -iA3 'login-config'

# 2. Como o servidor está configurado
CFG=/opt/jboss-eap/standalone/configuration/standalone-full-ha.xml
grep -n 'application-security-domain' $CFG
grep -n 'keycloak' $CFG | head -20
ls /opt/jboss-eap/modules/system/add-ons/keycloak/ 2>/dev/null

# 3. Funcionou antes? (o .ear é de 11/12)
zgrep -E 'WFLYSRV0010|WFLYSRV0026|Legacy WildFly security' /logs/jboss/jboss-eap/standalone/sisaq-web/server.log.2026-12-1*.gz
