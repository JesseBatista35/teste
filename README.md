Prezados,

Analisamos o ambiente de TQS do SIMOV 2.0 (SIMOV-imoveiscaixa-backend e SIMOV-imoveiscaixa-frontend-intranet).

O erro de CORS no login decorre de falha do backend ao conectar no banco de dados. Quando a geração do token falha, a resposta de erro volta sem os cabeçalhos de CORS, e o navegador exibe a falha como CORS.

Identificamos e tratamos os seguintes pontos:

O grupo de variáveis SIMOV-IMOVEISCAIXA-BACKEND-TQS apontava para o banco de DES. Ajustamos a variável DB_SERVER para o banco exclusivo de TQS (10.116.29.201,31153).
Não havia liberação de firewall do OKD4 NPRD (namespace simov-tqs) para o banco de TQS. Registramos a regra ID 99320, que está em aprovação.

Pendência da equipe de desenvolvimento: preencher a senha do usuário SMOVDB01 de TQS na variável DB_PASSWORD (marcada como secret) do grupo SIMOV-IMOVEISCAIXA-BACKEND-TQS. Depois que a regra for aplicada, basta executar a release de TQS do backend e validar o login.

Observação: o ambiente de TQS continua usando o SSO de DES, porque não há client do SIMOV cadastrado no SSO de TQS. Se após a correção do banco persistir algum erro de CORS na chamada ao SSO, será necessário solicitar à equipe de SSO a inclusão da URL do frontend de TQS como origem autorizada no client, ou a criação do client no SSO de TQS.

Permanecemos à disposição.

At.te,
Jessé Batista
Analista
CTIS/CESTI/ESTEIRA - DEVOPS

Mensagem para o Flávio (Teams)

Boa noite, Flávio! Tudo bem?

Registrei a regra de firewall ID 99320 e preciso da sua aprovação, por favor.

É para liberar o acesso do backend do SIMOV 2.0 no OKD4 NPRD TQS (egress 10.116.209.2, namespace simov-tqs) ao SQL Server de TQS (10.116.29.201:31153/TCP). Hoje a conexão dá timeout e impede o login na aplicação (REQ000147205086).

Obrigado!
