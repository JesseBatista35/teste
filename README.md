Encaminhamento – Equipe de Redes

Assunto: Falha no handshake Oracle Net entre o OKD4 NPRD (namespace sidcx-des) e o RAC cnpexdadvm01 (ORAD01BC)

Contexto
Desde aproximadamente 17/11/2026, as aplicações do SIDCX em DES (namespace sidcx-des, cluster OKD4 NPRD api.nprd.caixa) não conseguem abrir conexões novas no banco Oracle ORAD01BC.

A equipe DBA analisou o caso nesta WO e confirmou que:

o banco e os listeners estão disponíveis;
o uso de recursos é normal (47% de processes);
não há restrição no sqlnet.ora.

Os logs do banco registram ORA-12170, TNS-12535 e ORA-3136: as conexões chegam ao Oracle, mas não completam o handshake Oracle Net dentro do tempo esperado. A DBA indicou como causa provável a comunicação entre o OKD e o RAC.

Origem

Cluster OKD4 NPRD, namespace sidcx-des
Egress IP: 10.116.220.220

Destino

SCAN: cnpexdadvm01-scan8.extra.caixa.gov.br, porta 1521 (10.116.101.25, 10.116.101.26, 10.116.101.27)
Node VIPs do RAC cnpexdadvm01, porta 1521
Service: ORAD01BC

Evidências do lado da aplicação

O TCP na porta 1521 abre normalmente nos três IPs do SCAN (teste feito de dentro do pod).
O cliente envia o pacote de CONNECT do SQL*Net e não recebe resposta (ORA-17002 Socket read interrupted). Ao mesmo tempo, o banco registra que o cliente não concluiu o handshake (ORA-3136). Os dois lados ficam aguardando um ao outro.
Algumas tentativas falham já na abertura do socket. Isso é compatível com falha na conexão que o SCAN redireciona para o listener local (node VIP).
O problema afeta três aplicações distintas: sidcx-backend-quarkus-des, sidcx-transferegov-backend-des e sidcx-transferegov-api-des. Não houve alteração de configuração de conexão, e até 16/11/2026 a conexão funcionava normalmente.

Solicitação
Por favor, verificar no caminho entre o egress 10.116.220.220 e o RAC cnpexdadvm01:

Logs de firewall/IPS para as sessões na porta 1521 (SCAN e node VIPs), principalmente descarte ou reset depois que a sessão TCP é estabelecida.
Se há inspeção de SQL*Net (ALG/IPS) ativa nesse fluxo.
Se os node VIPs do RAC estão liberados para o egress 10.116.220.220, e não apenas os IPs do SCAN.
Possível problema de MTU/fragmentação no caminho.
Qualquer mudança (CRQ) em firewall, roteamento ou balanceamento nesse fluxo entre 16/11 e 17/11/2026.

Fico à disposição para repetir os testes a partir dos pods durante a análise.

Atenciosamente,

Jessé Mouta Pereira Batista
Analista
CTIS / CESTI Esteira DEVOPS DES TQS NPRD
