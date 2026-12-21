1. Limpe a chave antiga e conecte de novo

bash
ssh-keygen -R 10.116.198.172
ssh-keygen -R caddeapllx1908.agil.nprd.caixa.gov.br
ssh caddeapllx1908.agil.nprd.caixa.gov.br

Também dá para apagar só a linha 110 do ~/.ssh/known_hosts. Antes de aceitar, verifique se o fingerprint novo (SHA256:W2i1ehqs...) bate com a VM recriada. Uma forma é consultar no console do vCenter com ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub.

2. Já dentro da VM

bash
ps -ef | grep [j]boss                      # confirme jboss.server.log.dir
ls -ltr /opt/*/standalone/log/ 2>/dev/null # ou o caminho que aparecer no ps
sudo tar czf /tmp/sisaq_server_log_$(date +%Y%m%d).tar.gz -C <log.dir> server.log

3. Se o login falhar mesmo depois de limpar a chave
Se aparecer Permission denied, aí sim é falta de acesso. Nesse caso, tente pegar o log pela própria esteira, já que é uma VM da esteira Terraform, ou peça a alguém do time que tenha acesso a essa VM.
