
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$ ip -br a
lo               UNKNOWN        127.0.0.1/8 ::1/128
ens192           UP             10.116.200.211/19 fe80::250:56ff:fe82:23e/64
ens256           UP             10.188.15.58/16 fe80::250:56ff:fe82:249d/64
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$ ip route get 192.168.224.100
192.168.224.100 via 10.116.192.1 dev ens192 src 10.116.200.211 uid 10585600
    cache
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$ timeout 5 bash -c '</dev/tcp/192.168.224.100/2049' && echo OK || echo FALHA
FALHA
[p585600@caddeapllx1790 ~]$ for ip in 100 101 102 103 104 105 106 107; do printf "192.168.224.$ip: "; timeout 3 bash -c "</dev/tcp/192.168.224.$ip/2049" 2>/dev/null && echo OK || echo FALHA; done
192.168.224.100: FALHA
192.168.224.101: FALHA
192.168.224.102: FALHA
192.168.224.103: FALHA
192.168.224.104: FALHA
192.168.224.105: FALHA
192.168.224.106: FALHA
192.168.224.107: FALHA
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$
