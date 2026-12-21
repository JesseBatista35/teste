ps -ef | grep [j]ava
tail -n 100 /opt/jboss-eap/standalone/log/server.log | grep -Ei 'WFLYSRV0025|WFLYSRV0026|ERROR|Deployed'
