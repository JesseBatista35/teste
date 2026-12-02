Assunto: Aplicações do SIDCX (DES) sem conseguir abrir conexão no banco ORAD01BC – ORA-17002



Histórico de Informações de Trabalho da Ordem de Trabalho
ID da Ordem de Trabalho	 WO0000082492307
Criado em	 02/12/2026 10:38:11
Criado por	 P744791
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	 O banco ORAD01BC está aceitando conexões e disponibilizando o serviço normalmente. Os erros registrados (ORA-12170, TNS-12535 e ORA-3136) indicam conexões que alcançam o Oracle, porém não completam o handshake Oracle Net dentro do tempo esperado. Como não há esgotamento de recursos, indisponibilidade do serviço, erro de listener ou configuração restritiva no sqlnet.ora, a causa mais provável está na comunicação entre o ambiente OKD e o RAC Oracle (rede, firewall, inspeção SQL*Net, balanceamento ou perda/intermitência no caminho).
ID da Ordem de Trabalho	 WO0000082492307
Criado em	 02/12/2026 10:23:06
Criado por	 P744791
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	 Quantidade de processo e utilizacao normal para o periodo. sem historico ate o momento para falta de recursos desta parte

processes = 3072
current_utilization = 1448

1448 / 3072 = 47%
ID da Ordem de Trabalho	 WO0000082492307
Criado em	 01/12/2026 12:56:47
Criado por	 P796413
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	 Ocorrência em analise
ID da Ordem de Trabalho	 WO0000082492307
Criado em	 01/12/2026 09:31:29
Criado por	 C052460
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	 Ambiente DES.
ID da Ordem de Trabalho	 WO0000082492307
Criado em	 30/11/2026 13:13:02
Criado por	 P796189
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	 Qual ambiente ip ou hostname por favor
ID da Ordem de Trabalho	 WO0000082492307
Criado em	 30/11/2026 11:15:23
Criado por	 P767992
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	 Campo "Notas" ajustado pelo Operação Datacenter conforme abaixo:

Verificar a falha no deploy da versão 1.9.3.000 do sidcx-backend-quarkus-des, identificando a causa da etapa "Verificando Status do Deployment" permanecer aguardando a conclusão da implantação, conforme detalhamento em REQ.
ID da Ordem de Trabalho	 WO0000082492307
Criado em	 30/11/2026 11:15:03
Criado por	 P767992
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	 Demanda inicial com viés de falha, erro, degradação ou esgotamento de infraestrutura, serviço, máquina, armazenamento, rotina ou situação que esteja na iminência de tornar-se incidente. Previsto atendimento em até 8 horas.

[CENTRAL-SID]
ID da Ordem de Trabalho	 WO0000082492307
Criado em	 30/11/2026 11:05:48
Criado por	 P585600
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	 Encaminhamento – Equipe DBA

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


Atenciosamente,

Jessé Mouta Pereira Batista
Analista
CTIS / CESTI Esteira DEVOPS DES TQS NPRD
ID da Ordem de Trabalho	 WO0000082492307
Criado em	 30/11/2026 10:37:15
Criado por	 P768728
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	 Prezado(a),

Informamos que sua solicitação PRIORIZADA foi recebida .

Conforme definição da Coordenação NPRD (CESTI36) e em conformidade com o fluxo de atendimento estabelecido para a Esteira DevOps NPRD, os atendimentos realizados por esta equipe seguem SLAs específicos, distintos dos praticados pelas demais macrocélulas.

Dessa forma, o SLA desta solicitação foi ajustado para até 8 horas úteis, prazo aplicável à sua classificação.

Nesse período, a demanda será analisada para validação do escopo de atuação da equipe e definição do tratamento adequado.

Caso seja identificado que a solicitação não pertence ao escopo de atendimento da Esteira DevOps NPRD, a demanda será direcionada à equipe responsável, observando os fluxos e processos vigentes.

Novas informações e atualizações serão registradas diretamente nesta WO.

Atenciosamente,

Esteira DevOps NPRD
ID da Ordem de Trabalho	 WO0000082492307
Criado em	 30/11/2026 10:09:51
Criado por	 P768728
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	 Prezado(a),

Informamos que sua solicitação foi recebida.

Conforme definição da Coordenação NPRD (CESTI36) e em conformidade com o fluxo de atendimento estabelecido para a Esteira DevOps NPRD, os atendimentos realizados por esta equipe seguem SLAs específicos, distintos dos praticados pelas demais macrocélulas.

Dessa forma, o SLA desta solicitação foi ajustado para até 24 horas úteis, prazo aplicável à sua classificação.

Nesse período, a demanda será analisada para validação do escopo de atuação da equipe e definição do tratamento adequado.

Caso seja identificado que a solicitação não pertence ao escopo de atendimento da Esteira DevOps NPRD, a demanda será direcionada à equipe responsável, observando os fluxos e processos vigentes.

Novas informações e atualizações serão registradas diretamente nesta WO.

Atenciosamente,

Esteira DevOps NPRD
ID da Ordem de Trabalho	 WO0000082492307
Criado em	 30/11/2026 09:57:58
Criado por	 Remedy Application Service
Origem de Comunicação	 E-mail
Exibir Acesso	 Interno
Notas	 Este ticket foi criado a partir do sistema de solicitação de serviço.
Impresso por P585600 em Quarta-feira, 02/12/2026 14:20:44
