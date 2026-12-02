2. Testar se o .3 está livre (no 1790):

bash
sudo arping -D -I ens256 -c 3 192.168.243.3

Received 0 response(s) → livre. Alternativa: ping -c2 -W1 192.168.243.3 a partir do 2781.

3. Aplicar:

bash
sudo nmcli con mod ens256 ipv4.method manual ipv4.addresses 192.168.243.3/19 ipv4.gateway "" ipv4.never-default yes
sudo nmcli con up ens256

ip -br addr show ens256
ip route get 192.168.224.102          # tem que sair por dev ens256
timeout 5 bash -c '</dev/tcp/nfsctcnprd.ctc.caixa/2049' && echo "2049 OK"

O never-default garante que o default continua pela ens192, então o SSH não cai.

4. InfraFácil: troque o "IP de Backup" do 1790 de 10.188.15.58 para 192.168.243.3. Senão a próxima release reaplica o IP errado.

5. Rode a release. O .3 já está nos clients dos dois exports (SISME e SISME_TQS_FGW), então não precisa acionar o Storage.

As conexões VMware customization ens224 e Conexão cabeada 1 aparecem sem device: são restos do adapter 2 removido e não atrapalham. Limpe depois, se quiser.



85600@caddeapllx2781 ~]$
[p585600@caddeapllx2781 ~]$
[p585600@caddeapllx2781 ~]$
[p585600@caddeapllx2781 ~]$ ping -c2 -W1 192.168.243.3
PING 192.168.243.3 (192.168.243.3) 56(84) bytes de dados.

--- 192.168.243.3 estatísticas de ping ---
2 pacotes transmitidos, 0 recebidos, 100% packet loss, time 1012ms

[p585600@caddeapllx2781 ~]$



[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$ sudo arping -D -I ens256 -c 3 192.168.243.3

Presumimos que você recebeu as instruções de sempre do administrador
de sistema local. Basicamente, resume-se a estas três coisas:

    #1) Respeite a privacidade dos outros.
    #2) Pense antes de digitar.
    #3) Com grandes poderes vêm grandes responsabilidades.

[sudo] senha para p585600:
ARPING 192.168.243.3 de 0.0.0.0 ens256
Enviadas 3 sondas (3 broadcast(s))
Recebida(s) 0 resposta(s)
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$

