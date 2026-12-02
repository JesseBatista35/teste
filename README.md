
ARPING 192.168.243.3 de 0.0.0.0 ens256
Enviadas 3 sondas (3 broadcast(s))
Recebida(s) 0 resposta(s)
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$ sudo nmcli con mod ens256 ipv4.method manual ipv4.addresses 192.168.243.3/19 ipv4.gateway "" ipv4.never-default yes
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$ sudo nmcli con up ens256
Conexão ativada com sucesso (caminho D-Bus ativo: /org/freedesktop/NetworkManager/ActiveConnection/250)
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$ ip -br addr show ens256
ens256           UP             192.168.243.3/19 fe80::250:56ff:fe82:249d/64
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$ ip route get 192.168.224.102
192.168.224.102 dev ens256 src 192.168.243.3 uid 10585600
    cache
[p585600@caddeapllx1790 ~]$ timeout 5 bash -c '</dev/tcp/nfsctcnprd.ctc.caixa/2049' && echo "2049 OK"
2049 OK
[p585600@caddeapllx1790 ~]$


uma perguntoa foi agnete que tirou esse ip?
