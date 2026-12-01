000 quer dizer que nem conectou: o curl bateu no timeout de 10 s sem resposta. O nc não existe na imagem, mas dá para confirmar só com o bash:

bash
timeout 5 bash -c '</dev/tcp/10.122.154.12/80' && echo ABERTA || echo BLOQUEADA

Para saber se é só esta VM ou a rede toda, rode o mesmo curl de outra VM da esteira em DES. Pode ser a do SIBDO (caddeapllx2835) ou a do SIIFX-caixinhas (caddeapllx2695):

bash
curl -m 10 -s -o /dev/null -w "%{http_code}\n" http://10.122.154.12/deploy/node_exporter
Lá dá 200: falta a regra para a VM nova do SIRTA. Abra a solicitação de firewall com origem 10.116.202.84 → destino 10.122.154.12, TCP 80 (servidor de distribuição da stack de monitoração).
Lá também dá 000: o problema é do servidor 10.122.154.12 ou de uma regra geral. Aí não é do SIRTA, e vale avisar o time que mantém a esteira e a stack de monitoração.

Enquanto isso, o SIRTA funciona normalmente. Só fica sem as métricas do node_exporter nessa VM.
