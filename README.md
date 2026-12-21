LOGDIR=/logs/jboss/jboss-eap/standalone/sisaq-web
ls -ltr $LOGDIR/
sudo tar czf /tmp/sisaq-web_server_log_$(date +%Y%m%d).tar.gz -C $LOGDIR server.log
sudo chmod 644 /tmp/sisaq-web_server_log_$(date +%Y%m%d).tar.gz
ls -lh /tmp/sisaq-web_server_log_*.tar.gz


scp p585600@caddeapllx1908.agil.nprd.caixa.gov.br:/tmp/sisaq-web_server_log_*.tar.gz .
