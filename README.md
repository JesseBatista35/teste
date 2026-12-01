Oi Matheus, boa tarde! Tudo bem?

Estou analisando o problema do login no TQS do SIMOV 2.0 (imoveiscaixa). Pelo que levantei, o "erro de CORS" na geração do token é efeito de outra coisa: o backend de TQS não está conseguindo conectar no SQL Server, e aí a requisição falha sem os headers de CORS.

Olhando o grupo de variáveis da release de TQS (SIMOV-IMOVEISCAIXA-BACKEND-TQS), ele está praticamente igual ao de DES:

Banco: mesmo servidor/catálogo/usuário de DES (10.116.93.230,21153 / MOVDB004 / SMOVDB01), e a senha está vazia no grupo de TQS
NFS: mesmo caminho de DES
SSO: login.des (mesmo client e chave de DES)
APIs (APIM, SIOPI, SIECM, SIMIL): todas apontando para DES

Para eu seguir com a correção, preciso confirmar com você:

O TQS do SIMOV 2.0 deve ter recursos próprios (banco, NFS, SSO e APIs de TQS) ou a ideia é rodar em cima dos de DES?
Se tiver banco de TQS: qual o servidor/porta, catálogo e usuário? (A senha a gente vê como cadastrar de forma segura, não precisa mandar por aqui.)
Existe client do SIMOV cadastrado no SSO de TQS (login.tqs)?

Se a decisão for usar o banco de DES mesmo, eu abro a regra de firewall para o egress do TQS e só falta cadastrar a senha no grupo.

Obrigado!
