Acompanhar o log ao vivo, só com erros e o resultado do deploy:

bash
tail -f /logs/jboss/jboss-eap/standalone/sirta-legado-esteira/server.log | grep --line-buffered -E "ERROR|WFLYSRV0010|WFLYSRV0025|WFLYSRV0026|WFLYCTL0412|Exception"
WFLYSRV0010: o deploy subiu.
WFLYSRV0025: o JBoss iniciou sem erros.
WFLYSRV0026: o JBoss iniciou com erros.

Ver como ficou o deploy:

bash
ls -la /opt/jboss-eap/standalone/deployments/
cat /opt/jboss-eap/standalone/deployments/*.failed 2>/dev/null

O que esperar: wmq.jmsra.rar.deployed e sirta-ear.ear.deployed. Se aparecer .failed, o cat mostra o motivo.

Ver os erros depois do último boot:

bash
grep -n -E "ERROR|WFLYCTL0412|WFLYJCA" /logs/jboss/jboss-eap/standalone/sirta-legado-esteira/server.log | tail -40

Confirmar que o config entrou:

bash
grep -c -E "OracleSirtaDS|jaas-sirta|SidConnectionFactory" /opt/jboss-eap/standalone/configuration/standalone-full-ha.xml
grep -oE "__[A-Z0-9._]+__" /opt/jboss-eap/standalone/configuration/standalone-full-ha.xml | sort -u

O primeiro tem que dar maior que 0. O segundo tem que dar vazio; se aparecer algo, é placeholder sem variável.

Se der erro, me cola o .failed ou as últimas linhas do grep de erros.
