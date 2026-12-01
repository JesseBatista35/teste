find /opt/jboss-eap/modules -path "*com/oracle/ojdbc8*"
/opt/jboss-eap/bin/jboss-cli.sh -c --controller=localhost:9990 --commands="/subsystem=datasources:installed-drivers-list,deployment-info,/subsystem=datasources/data-source=SirtaDS-Des:test-connection-in-pool"
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8080/sirta-web/
