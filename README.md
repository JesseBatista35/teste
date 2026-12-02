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
