1. Ver o que roda no caddeapllx1908

bash
ps -ef | grep -i [j]boss          # procure jboss.home.dir e jboss.server.log.dir
ls -ltr <jboss.server.log.dir>/   # costuma ser .../standalone/log/

Se tiver um JBoss rodando com um deployment do SISAQ, o pedido faz sentido. O "log de hoje" é o server.log atual, porque a rotação diária gera server.log.2026-12-20 e assim por diante. Para pegar:

bash
cd <jboss.server.log.dir>
tar czf /tmp/sisaq_server_log_$(hostname -s)_$(date +%Y%m%d).tar.gz server.log

2. Se não tiver JBoss na VM e o módulo estiver só no OKD
Não existe server.log de VM nesse caso, mas dá para entregar o equivalente. O namespace deve ser sisaq-des, mas confira antes:

bash
oc get pods -n sisaq-des | grep frontend-intranet
oc logs -n sisaq-des <pod> --since=24h > sisaq-frontend-intranet-des_$(date +%Y%m%d).log
# se a imagem for EAP e gravar arquivo além do console:
oc rsh -n sisaq-des <pod> ls -l /opt/eap/standalone/log/
oc cp sisaq-des/<pod>:/opt/eap/standalone/log/server.log ./server.log

Se o pod reiniciou hoje, adicione --previous para pegar o log do container anterior.

3. Ver a REQ000145264700
O solicitante quer o log "igual ao deste chamado". Veja nessa REQ quem fez a coleta, de qual host e de qual caminho, para entregar no mesmo formato. Se ela foi atendida a partir do caddeapllx1908, a resposta para o passo 1 já está lá.

4. Ver a release no Azure DevOps
Abra a release do SISAQ-frontend-intranet e veja se o stage DES aponta para a VM (esteira-jboss-vm-v2) ou para o OKD. Pode ser que o módulo tenha sido migrado e o solicitante ainda use o host antigo como referência, ou o contrário.

Se o caddeapllx1908 tiver JBoss com o SISAQ, basta coletar e anexar. Se não tiver, a W.O. precisa de uma explicação clara de que o módulo roda no OKD, com o log do pod anexado. Quando resolver, me diga qual dos dois casos foi e eu escrevo o texto da W.O.
