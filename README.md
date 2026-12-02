
Rode estes comandos, só de leitura:

bash
# 1. Qual processo está de fato escutando as portas
sudo ss -ltnp | grep -E 'java|:443|:8443|:8080|:9990'

# 2. Estado dos deployments (procure .deployed, .failed, .undeployed, .isdeploying)
ls -la /opt/jboss/jboss/standalone/deployments/

# 3. Últimas mensagens do server.log sobre o sigoc e erros
sudo grep -iE 'sigoc|WFLYSRV|JBAS|ERROR' /opt/jboss/jboss/standalone/log/server.log | tail -40
ls -la /opt/jboss/jboss/standalone/log/

Como ler:
