Abrir no "Inclusão de Regras":

Origem: 10.116.209.2, egress IP do namespace simov-tqs (OKD4 NPRD)
Destino: 10.116.29.201, SQL Server do SIMOV TQS (MOVDB004)
Porta: 31153/TCP
Vínculo: REQ000147205086 ou a REQ atual do Matheus
Aprovação: Flávio / Reinaldo

Em paralelo, no grupo SIMOV-IMOVEISCAIXA-BACKEND-TQS:

_ENV.DB_SERVER → 10.116.29.201,31153
DB_PASSWORD → senha de TQS, marcada como secret (vem do Matheus/DBA)

Depois que a regra for aplicada:

Rode curl telnet://10.116.29.201:31153 a partir do pod TQS. Tem que dar Connected.
Faça a release de TQS do backend e confira se o log não mostra mais o error: 40 no health check.
Peça para o Matheus testar o login. Se ainda der CORS na chamada ao login.des, aí é o client de DES sem a origem do front TQS em Web Origins.

Se a regra for aplicada e o pod continuar com timeout, peça à CETEL para olhar o túnel entre sites, como aconteceu no SIPDM.


Liberação de acesso do backend SIMOV 2.0 no OKD4 NPRD TQS (egress 10.116.209.2, namespace simov-tqs) ao SQL Server exclusivo de TQS (10.116.29.201:31153/TCP), que hoje dá timeout e impede o login na aplicação, conforme REQ000147205086.




na req anterio o thiago jorge colocu essa analise


O erro de CORS durante a geração do token está na configuração da aplicação ou na integração com o serviço de autenticação.

Solicitamos verificar com o desenvolvedor sobre os parâmetros de autenticação.

Caso precisem de referência, segue 2 módulos já existentes com as configurações de CORS.

exemplo1:
 https://devops.caixa/projetos/Caixa/_releaseDefinition?definitionId=4621&_a=definition-variables

exemplo2:
 https://devops.caixa/projetos/Caixa/_git/SIMTR-web-config?path=/simtr-nginx.conf


Permanecemos à disposição para maiores esclarecimentos. 

At.te,
Thiago Jorge Araújo
Analista
CTIS/CESTI/ESTEIRA - DEVOPS
