
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$ getent hosts nfsctcnprd.ctc.caixa
192.168.224.100 nfsctcnprd.ctc.caixa
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$ ip route get 192.168.224.104
192.168.224.104 via 10.116.192.1 dev ens192 src 10.116.200.211 uid 10585600
    cache
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$ timeout 5 bash -c '</dev/tcp/192.168.224.104/2049' && echo OK || echo FALHA
FALHA
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$ ping -c3 192.168.224.104
PING 192.168.224.104 (192.168.224.104) 56(84) bytes de dados.

--- 192.168.224.104 estatísticas de ping ---
3 pacotes transmitidos, 0 recebidos, 100% packet loss, time 2086ms

[p585600@caddeapllx1790 ~]$



