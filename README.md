Caminho mais rápido: devolver o 192.168.243.3 ao 1790
Esse IP já está liberado nos dois exports, então não precisa de demanda ao Storage.

Confirmar que o .3 está livre. Do 2781, que agora está na rede de backup:
bash
ping -c2 -W1 192.168.243.3        # não pode responder

No GestioIP, busque 192.168.243.3 em hosts e confira se está registrado para o 1790 (um CADDEBKPLXnnnn com descrição SISME). Se estiver com outro sistema, pare e me avise.

No 1790, levantar o estado atual:
bash
ip -br addr
ip route get 192.168.224.102
nmcli -f NAME,DEVICE con show
vCenter (caddeapllx1790 → Edit Settings): veja quantos adaptadores existem e em qual port group está o da ens256.
Se existir um adaptador no tn-NPRD|NPRD_BKP-ap|VL3697-ep|192.168.226./23, só falta o IP nele.
Se a ens256 (10.188) for o único adaptador de backup, não troque ainda. Me manda o print, porque o 10.188.15.58 pode estar sendo usado pelo NetWorker e talvez seja melhor adicionar um adaptador do que substituir.
InfraFácil: atualize o "IP de Backup" do 1790 para 192.168.243.3 (hoje deve estar 10.188.15.58). Senão a próxima release volta a aplicar o IP errado.
Aplicar e testar:
bash
sudo nmcli con mod "<conexao-backup>" ipv4.method manual ipv4.addresses 192.168.243.3/19 ipv4.gateway "" ipv4.never-default yes
sudo nmcli con up "<conexao-backup>"
ip route get 192.168.224.102          # tem que sair pela interface de backup
timeout 5 bash -c '</dev/tcp/nfsctcnprd.ctc.caixa/2049' && echo "2049 OK"
Deu 2049 OK: rode a release de novo.

Se o .3 não puder ser usado: aloque outro IP pelo alocaIP como fizemos no 2781 (Site CTC, Unidade CETAD, Vertical Desenvolvimento, Ambiente Backup, Categoria Linux, rede 192.168.224.0/19). Nesse caso é preciso pedir ao Armazenamento a inclusão do IP novo nos clients dos dois exports, SISME (ID 560) e SISME_TQS_FGW (ID 665).

Para o time da esteira, já são dois casos de VM do SISME recriada com o IP de backup fora da 192.168.224.0/19 (2781 e 1790). Vale olhar de onde sai esse IP no provisionamento.

Me manda as saídas do passo 2 e o print do vCenter que eu te digo qual interface usar.
