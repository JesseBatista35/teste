ls -la --time-style=full-iso /opt/jboss-eap/standalone/configuration/standalone-full-ha.xml
grep -c -E "OracleSirtaDS|jaas-sirta|SidConnectionFactory" /opt/jboss-eap/standalone/configuration/standalone-full-ha.xml
ls -la /opt/jboss-eap/standalone/deployments/
