ip -br a
ip route get 192.168.224.100
timeout 5 bash -c '</dev/tcp/192.168.224.100/2049' && echo OK || echo FALHA
for ip in 100 101 102 103 104 105 106 107; do printf "192.168.224.$ip: "; timeout 3 bash -c "</dev/tcp/192.168.224.$ip/2049" 2>/dev/null && echo OK || echo FALHA; done
