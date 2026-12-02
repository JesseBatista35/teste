Na REQ anterior, o Thiago Jorge apontou que o erro de CORS na geração do token vinha da configuração de autenticação da aplicação e mandou exemplos de configuração de CORS. A análise faz sentido para um CORS de verdade, mas o problema era anterior a isso. O dev aplicou o que dava e o erro continuou.

O que encontrei investigando hoje:

O backend de TQS não conectava no banco. No log do pod aparece SqlException error: 40 - Could not open a connection to SQL Server. Quando a geração do token falha nesse ponto, a resposta de erro volta sem os headers de CORS, e o navegador mostra como "erro de CORS". O CORS era só o sintoma.
O grupo de variáveis de TQS era uma cópia do de DES. O banco apontava para o servidor de DES (10.116.93.230,21153) e a senha estava vazia. O Matheus confirmou que existe banco exclusivo de TQS (10.116.29.201,31153).
Testes de conectividade:
Pod de DES → banco de DES: conecta.
Pod de TQS → banco de DES e → banco de TQS: timeout.
VM interna → banco de TQS: conecta (o banco está no ar).
Pod de TQS → binario.caixa: conecta (o egress do namespace funciona).

Ou seja, o banco está no ar e o egress do OKD funciona, mas não existe regra liberando o egress do simov-tqs (10.116.209.2) para o banco de TQS.

O que foi feito:

Ajustei o DB_SERVER no grupo de TQS para o banco correto.
Abri a regra de firewall ID 99320 (10.116.209.2 → 10.116.29.201:31153/TCP), que está em aprovação com o Flávio.
Pedi ao time do Matheus que preencha a senha de TQS no grupo, como secret.

Depois que a regra for aplicada, a release de TQS deve subir conectando no banco e o login deve funcionar. Se ainda aparecer CORS depois disso, aí sim entra a parte de autenticação: o TQS ainda usa o SSO de DES, e o client de DES pode precisar ter a URL do front de TQS liberada. Nesse caso, os exemplos do Thiago passam a ser úteis.
