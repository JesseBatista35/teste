O que ainda separa "ambiente" de "aplicação":

Os vizinhos do namespace. Veja se usam o mesmo banco e se estão conectando:
bash
oc set env dc --all -n sidcx-des --list | grep -iE "jdbc|datasource|url"

Se o remanejamento ou o transferegov apontam para cnpexdadvm01-scan8 / ORAD01BC e estão 1/1, o problema fica restrito a este DC (URL, parâmetros do datasource ou driver). Se nenhum usa esse banco, siga para os passos 2 e 3.

A URL e o timeout do datasource deste DC:
bash
oc set env dc/sidcx-backend-quarkus-des -n sidcx-des --list | grep -iE "jdbc|datasource|timeout"

Confira se mudou algo entre 16/11 e 18/11 no grupo de variáveis ou no config: URL, ? com parâmetros TLS, ou oracle.net.*.

Pedir à DBA para olhar o listener.log do SCAN do cnpexdadvm01 buscando conexões vindas do egress do OKD4 NPRD hoje entre 08:41 e 09:58. Se a requisição não chega lá, o problema está no meio do caminho (Redes). Se chega e o listener não responde, é com a DBA.

Um teste rápido, se você tiver alguma VM com Oracle client na mesma rede: tnsping cnpexdadvm01-scan8.extra.caixa.gov.br:1521/ORAD01BC. Se demorar ou travar, o problema é do banco e não do OKD.
