O backup não foi apagado. O comando ficou com ojscb6-bkp em vez de ojdbc6-bkp, e como o rm -rf não reclama de pasta inexistente, passou em silêncio. O correto é:
bash
rm -rf /root/ojdbc6-bkp
ls /root/ /opt/jboss-eap/modules/com/

O ls deve mostrar só oracle em modules/com/. O com/ibm foi removido certo.

O último curl rodou de novo na 2898 (o prompt mostra caddeapllx2898). Para comparar, ele precisa rodar em outra VM da esteira em DES, como a caddeapllx2835 (SIBDO) ou a caddeapllx2695 (SIIFX):
bash
timeout 5 bash -c '</dev/tcp/10.122.154.12/80' && echo ABERTA || echo BLOQUEADA
ABERTA lá: é regra específica da VM nova. Abra a solicitação de firewall 10.116.202.84 → 10.122.154.12, TCP 80.
BLOQUEADA lá também: o problema é geral do servidor de distribuição. Repasse ao time da esteira/monitoração.
