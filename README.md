hostname -I
ls -la --time-style=full-iso /opt/jboss-eap/standalone/configuration/standalone-full-ha.xml
grep -c -E "OracleSirtaDS|jaas-sirta|SidConnectionFactory" /opt/jboss-eap/standalone/configuration/standalone-full-ha.xml
ps -o lstart= -p $(pgrep -f jboss-modules.jar)
