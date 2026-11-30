getent hosts nfsctcnprd.ctc.caixa
ip route get 192.168.224.104
timeout 5 bash -c '</dev/tcp/192.168.224.104/2049' && echo OK || echo FALHA
ping -c3 192.168.224.104
