ncaminhamento – Equipe DBA

Assunto: Aplicações do SIDCX (DES) sem conseguir abrir conexão no banco ORAD01BC – ORA-17002

Banco de destino

Host: cnpexdadvm01-scan8.extra.caixa.gov.br, porta 1521
IPs SCAN: 10.116.101.25, 10.116.101.26, 10.116.101.27
Service: ORAD01BC
Usuário: SDCXDS01

Origem

Cluster OKD4 NPRD (api.nprd.caixa), namespace sidcx-des

Sintoma
Desde aproximadamente 17/11/2026, as aplicações do namespace não conseguem abrir conexões novas no banco. O erro retornado é:

ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms

Análise realizada pela esteira

A conexão TCP com a porta 1521 abre normalmente nos três IPs do SCAN. O teste foi feito de dentro do pod e não há bloqueio de firewall na porta.
Pelo trace do driver JDBC, o cliente envia o pacote de CONNECT do SQL*Net (365 bytes), mas o listener não envia nenhuma resposta. A tentativa é encerrada por timeout após cerca de 5 segundos. O erro ocorre antes da etapa de autenticação, então não se trata de usuário ou senha.
O problema afeta três aplicações distintas, com builds e versões de Java diferentes (17 e 21), todas apontando para o mesmo banco:
sidcx-backend-quarkus-des
sidcx-transferegov-backend-des
sidcx-transferegov-api-des
A configuração de conexão (URL JDBC, usuário e service) não foi alterada. O último deploy bem-sucedido conectando ao banco foi em 16/11/2026.

Com isso, descartamos causa na aplicação, na versão publicada e na esteira de deploy.

Solicitação à equipe DBA
Por favor, verificar:

O estado dos listeners SCAN e locais do cluster cnpexdadvm01, e se o service ORAD01BC está registrado e disponível.
No listener.log, se as tentativas de conexão vindas do OKD4 NPRD estão chegando, especialmente hoje (30/11) entre 08:40 e 11:05.
Se o banco atingiu o limite de processes/sessions, ou se há outro motivo para o listener não estar aceitando conexões novas.
Se houve alguma mudança (CRQ, manutenção ou patch) no banco ou nos listeners entre 16/11 e 17/11/2026.

Caso o banco e os listeners estejam normais
Se as conexões vindas do OKD4 NPRD não aparecerem no listener.log, o tráfego está sendo interrompido no caminho de rede (por exemplo, inspeção de SQL*Net em firewall ou IPS). Nesse caso, solicitamos que a demanda seja encaminhada à equipe de Redes, com as informações de origem e destino acima.

Fico à disposição para repetir os testes a partir dos pods.

Jessé Batista – CESTI / Esteiras DevOps DES/TQS
