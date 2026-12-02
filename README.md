À INFRA

Prezados,

A release do SISME-rotinas (DES) falha no step Configura Control-M por timeout na porta TCP/2049 do Isilon nfsctcnprd.ctc.caixa (exports /ifs/CADSVISISD4/SERVIDORES/CETAD/SISME e .../SISME_TQS_FGW) a partir do servidor caddeapllx1790.

Conforme o Armazenamento, esses exports só aceitam montagem a partir das redes 192.168.224.0/19 e 10.123.40.0/23, e o IP de backup cadastrado para o servidor (192.168.243.3, GestioIP e InfraFácil) consta na lista de clients.

Ao analisar os eventos da VM no vCenter, identificamos as seguintes alterações na placa de rede de backup:

24/11/2026 16:53, usuário CORPCAIXA\p764597: adicionado o Network adapter 3 (MAC 00:50:56:82:24:9d) no port group dvportgroup-1065714.
24/11/2026 19:28, usuário CORPCAIXA\p919255: removido o Network adapter 2 (MAC 00:50:56:82:3a:f8), que estava no port group dvportgroup-72342 (NPRD_BKP, VLAN 3697) e já constava como desconectado.
30/11/2026 12:54, conta de serviço da esteira (s736660): o Network adapter 3 foi movido para o dvportgroup-72342.

Com isso, a interface de backup do servidor ficou sem IP na rede 192.168.224.0/19, e o tráfego para o storage passou a sair pela interface de serviço (10.116.200.211), que não tem acesso à rede de backup.

Para confirmar o diagnóstico, foi feito um teste pontual configurando o IP 192.168.243.3 na interface de backup, e a conexão com o Isilon na porta 2049 funcionou. O teste foi desfeito em seguida, e nenhuma outra alteração foi feita no servidor.

Solicitamos a análise:

Qual foi o motivo da troca da placa de rede de backup em 24/11 (migração de rede de backup/PowerProtect)? A alteração se aplica a outros servidores?
Qual deve ser a configuração final da interface de backup do caddeapllx1790 para que ele volte a acessar o NFS do Isilon?

Após o retorno, a release será reexecutada.

Atenciosamente,
Jessé Mouta Pereira Batista
CTIS / CESTI Esteira DEVOPS DES TQS NPRD
