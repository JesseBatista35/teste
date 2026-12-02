curl -s -o /dev/null -w '%{http_code}\n' http://localhost:8080/sigoc-web/
sudo grep -n -A6 '<deployments>' /opt/jboss/jboss/standalone/configuration/standalone.xml
sudo grep -iE 'sigoc|undeploy|deploy' /opt/jboss/jboss/standalone/log/server.log.2026-12-01 | tail -30
