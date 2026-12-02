sudo nmcli con mod ens256 ipv4.method manual ipv4.addresses 192.168.243.3/19 ipv4.gateway "" ipv4.never-default yes
sudo nmcli con up ens256

ip -br addr show ens256
ip route get 192.168.224.102
timeout 5 bash -c '</dev/tcp/nfsctcnprd.ctc.caixa/2049' && echo "2049 OK"

