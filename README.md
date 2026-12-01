LOG=/logs/jboss/jboss-eap/standalone/sirta-legado-esteira/server.log
L=$(grep -n "WFLYSRV0049" $LOG | tail -1 | cut -d: -f1)

echo "===== ERROS DE BOOT ====="
/opt/jboss-eap/bin/jboss-cli.sh -c --controller=localhost:9990 --commands="/core-service=management:read-boot-errors" | grep -E "address|failure-description" | cut -c1-400

echo "===== DATASOURCE / DRIVER NO LOG ====="
sed -n "${L},\$p" $LOG | grep -iE "SirtaDS|OracleSirtaDS|jdbc-driver|WFLYJCA|ORA-" | cut -c1-400 | head -30

echo "===== HORA DO ULTIMO BOOT ====="
sed -n "${L}p" $LOG | cut -c1-120
