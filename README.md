
[root@caddeapllx2770 p585600]#
[root@caddeapllx2770 p585600]#
[root@caddeapllx2770 p585600]#
[root@caddeapllx2770 p585600]# ip -br a
lo               UNKNOWN        127.0.0.1/8 ::1/128
ens192           UP             10.116.201.242/19 fe80::250:56ff:fe82:b944/64
ens224           UP             192.168.236.242/19 fe80::250:56ff:fe82:fe49/64
[root@caddeapllx2770 p585600]#
[root@caddeapllx2770 p585600]#
[root@caddeapllx2770 p585600]# ip route get 192.168.236.242
local 192.168.236.242 dev lo src 192.168.236.242 uid 0
    cache <local>
[root@caddeapllx2770 p585600]# ip route get 10.116.201.242
local 10.116.201.242 dev lo src 10.116.201.242 uid 0
    cache <local>
[root@caddeapllx2770 p585600]# imeout 5 bash -c '</dev/tcp/nfsctcnprd.ctc.caixa/2049' && echo OK || echo FALHA
bash: imeout: comando não encontrado
FALHA
[root@caddeapllx2770 p585600]# timeout 5 bash -c '</dev/tcp/nfsctcnprd.ctc.caixa/2049' && echo OK || echo FALHA
OK
[root@caddeapllx2770 p585600]#
