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



Dados inseridos com sucesso! ID:99320

me ajdua com uma menssemge para  fechar a req. e me ajjuda com a menssagem para o galgiardi




Skip to main content
Azure DevOps
projetos
/
Caixa
/
Pipelines
/
Library
Search


Caixa

Overview

Boards

Repos

Pipelines
Pipelines
Environments
Releases
Library
Task groups
Deployment groups
Portal Infra

Test Plans

Artifacts
Project settings

Library

SIMOV-IMOVEISCAIXA-BACKEND-TQS

Variable group
Properties
Variable group name
SIMOV-IMOVEISCAIXA-BACKEND-TQS
Description
Grupo de variáveis de SIMOV-IMOVEISCAIXA-BACKEND-TQS


Variables
_ENV.AMBIENTE
TQS
_ENV.API_TIMEOUT
5500
_ENV.APIM_BASE_URL
https://api.des.caixa:8443
_ENV.DB_CATALOG
MOVDB004
_ENV.DB_POOL_SIZE
20
_ENV.DB_SERVER
10.116.29.201,31153
_ENV.DB_TIMEOUT
20
_ENV.DB_USER_ID
SMOVDB01
_ENV.INTRANET_ISSUER
https://login.des.caixa/auth/realms/intranet
_ENV.KID_INTRANET
MFeJ65_D-xqNy3VmkMHoMVKScfP7KmYk7mV0IhK-kAw
_ENV.PATH_CERT_PFX
/etc/pki/tls/certs/caixa-truststore-acteste-nprd-mov.pfx
_ENV.PATH_DESTINO
/simov
_ENV.PATH_NFS
/ifs/CADSVISISD4/SERVIDORES/CEPTIRJ/NPRD/B2B/SIMOV
_ENV.PATH_NFS_MATRICULAS
/simov/matriculas
_ENV.PATH_NFS_RELATORIOS
/simov/relatorios
_ENV.PATH_NFS_SIMIL_FOTOS
/simov/fotos/ImoveisCaixa
_ENV.PUBLIC_KEY_INTRANET
zcYY_UbvrEldbQRd4TgLeP9bS8YnaL67MZUsfozWRyocBF3S0L7UEbkPaPoCoBnhoRv8VJHp0grqe3mqEmkMuDlt20Vx6q04ADDyS0c8xaU-Ot-g1Pgwjze944ATUjZogEMko6jvqqUGTt_Nt64yCCIaMaTB119vOBExQim7vPHNe_o7hLxh6VBYINxFA_esxjz8j28_uJWIiK0Gvt07Yx7ycn2DJlQHjnH2GzCSUL87AAYmjyYxW2JZaPLLvRlpcHIWrlr9GNtLiq0--xfJ0jFYxQWs1jxhlfXdqr8NE5vfA_RRRjRFnWzFOhIsOnIHPO9eEwwYzCZSoW2zXkFDYw
_ENV.SERVER_NFS
nfsctcnprd.ctc.caixa
_ENV.SIMIL_API
https://simil.des.caixa:8080
_ENV.SIMOV_CLIENT_ID
cli-ser-mov
_ENV.SIMOV_CLIENT_SECRET
c54de6b1-5d62-422c-8813-8df41e4fd729
_ENV.SIOPI_API
https://api.des.caixa:8443
_ENV.SIZE_VOLUME
20Gi
_ENV.SSO_INTRANET_URL
https://login.des.caixa
_SECRET.DB_PASSWORD
#{DB_PASSWORD}#
_SECRET.SIMOV_APIKEY
#{SIMOV_APIKEY}#
DB_PASSWORD
PATH_DESTINO
/simov
PATH_NFS
/ifs/CADSVISISD4/SERVIDORES/CEPTIRJ/NPRD/B2B/SIMOV
SERVER_NFS
nfsctcnprd.ctc.caixa
SIECM_BASE_URL
https://siecm.des.caixa/siecm-web/
SIMOV_APIKEY
l72825f607a7134a41b295bdad018cb41e
SIZE_VOLUME
20Gi
Variable 'DB_PASSWORD' is already defined

Variable 'DB_PASSWORD' is already defined
