LOG=/logs/jboss/jboss-eap/standalone/siopi-relatorio-des1/server.log
grep -E 'WFLYSRV0025|WFLYSRV0026' $LOG | tail -n 2
grep -E 'WFLYSRV0010|WFLYSRV0016|WFLYCTL0013|WFLYCTL0186' $LOG | tail -n 20
grep -c ' ERROR ' $LOG
ls -l /opt/jboss-eap/standalone/deployments/
