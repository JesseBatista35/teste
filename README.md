

[p585600@caddeapllx1790 ~]$ ping -c2 -W1 192.168.243.3
PING 192.168.243.3 (192.168.243.3) 56(84) bytes de dados.

--- 192.168.243.3 estatísticas de ping ---
2 pacotes transmitidos, 0 recebidos, 100% packet loss, time 1008ms

[p585600@caddeapllx1790 ~]$




<img width="1884" height="683" alt="image" src="https://github.com/user-attachments/assets/2fee3076-eaa6-469a-a6e2-f7504deb7f42" />



[p585600@caddeapllx1790 ~]$ ip -br addr
ip route get 192.168.224.102
nmcli -f NAME,DEVICE con show
lo               UNKNOWN        127.0.0.1/8 ::1/128
ens192           UP             10.116.200.211/19 fe80::250:56ff:fe82:23e/64
ens256           UP             10.188.15.58/16 fe80::250:56ff:fe82:249d/64
192.168.224.102 via 10.116.192.1 dev ens192 src 10.116.200.211 uid 10585600
    cache
NAME                         DEVICE
VMware customization ens192  ens192
ens256                       ens256
lo                           lo
Conexão cabeada 1            --
VMware customization ens224  --
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$


<img width="870" height="718" alt="image" src="https://github.com/user-attachments/assets/e14ccad5-2dc3-4759-ae58-fd8111766254" />
<img width="1223" height="682" alt="image" src="https://github.com/user-attachments/assets/c4548de6-ff56-4c21-8ec8-89e8a52858ce" />

