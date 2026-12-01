1. Testar se o pod TQS alcança o banco de TQS
bash
oc exec -n simov-tqs simov-imoveiscaixa-backend-tqs-6-b2gff -- curl -sv --connect-timeout 5 telnet://10.116.29.201:31153 </dev/null
Connected: siga para o passo 2.
Timeout: abra regra de firewall 10.116.209.2 → 10.116.29.201:31153/TCP e depois siga para o passo 2.
2. Ajustar o grupo SIMOV-IMOVEISCAIXA-BACKEND-TQS
Variável	Atual	Novo
_ENV.DB_SERVER	10.116.93.230,21153	10.116.29.201,31153
DB_PASSWORD	vazio	senha do SMOVDB01 no banco de TQS, com cadeado

DB_CATALOG e DB_USER_ID continuam iguais. NFS e APIs ficam como estão, já que ele confirmou que são compartilhados com DES.

A senha de TQS precisa vir do Matheus ou do DBA, e não pode ser assumida igual à de DES. Se ele não tiver, peça que mande por um canal seguro ou que cadastre ele mesmo no grupo.

Depois é só rodar a release de TQS do backend e conferir no log se não aparece mais o error: 40 no health check.

3. SSO: manter o de DES por enquanto

O "Cliente não encontrado" confirma que não existe o client cli-ser-mov no realm intranet do login.tqs. Para migrar para o SSO de TQS, seria preciso pedir à equipe de SSO a criação do client e depois trocar tudo junto: SSO_INTRANET_URL, INTRANET_ISSUER, KID_INTRANET, PUBLIC_KEY_INTRANET, SIMOV_CLIENT_SECRET, além da config do frontend-intranet. Só trocar a URL não basta.

Para destravar agora, mantenha tudo em login.des, que hoje está consistente no backend. Se ele mudou alguma variável de SSO para TQS durante o teste, peça para voltar.

Depois que o banco responder, peça para ele testar o login de novo:

Funcionou: o "CORS" era só o 500 do banco.
Ainda dá CORS na chamada ao login.des: aí é o client de DES sem a URL do front TQS em Web Origins / Valid Redirect URIs. Resolva com a equipe de SSO incluindo essa origem, ou com o client novo no login.tqs.
