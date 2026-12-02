1. Confirmar que o sbrdeapllx0001 é o domain controller

bash
sudo su - jboss
cd $JBOSS_HOME/domain/configuration     # ajuste se o caminho for outro
grep -A2 '<domain-controller>' host*.xml

Se aparecer <local/>, ele é o DC. Se aparecer <remote .../>, o DC é outro host, e é nele que você faz a alteração.

2. Ver onde as propriedades estão e em qual server-group (DES1 e DES2)

bash
grep -n 'SICCR_PJ_TESTE_MOCK_RETORNO_SICLI\|SICCR_PJ_IS_SICLI_REST_MOCK' domain.xml

awk '/<server-group name=/{sg=$0} /SICCR_PJ_(TESTE_MOCK_RETORNO_SICLI|IS_SICLI_REST_MOCK)/{print NR": "sg; print "    "$0}' domain.xml

O awk mostra o server-group de cada ocorrência. Na REQ de referência só o "SIFEC 4" foi alterado. O DES1 e o DES2 devem ser outros server-groups. Se pelos nomes não der para saber quais são, confirme com o Thiago antes de alterar.

3. Fazer o backup com o número desta W.O.

bash
cp -p domain.xml backup/domain.xml.<WO_ATUAL>.$(date +%d%m%Y)

4. Alterar pelo jboss-cli, e não editando o XML

Não edite o domain.xml direto com o DC no ar. O DC mantém a configuração em memória e regrava o arquivo na próxima operação de gerenciamento, então a sua edição se perde.

bash
$JBOSS_HOME/bin/jboss-cli.sh --connect --controller=sbrdeapllx0001:9990   # EAP 6 costuma ser 9999

Dentro do CLI, repita para cada server-group (DES1 e DES2):

/server-group=<SG_DES1>/system-property=SICCR_PJ_TESTE_MOCK_RETORNO_SICLI:write-attribute(name=value,value=false)
/server-group=<SG_DES1>/system-property=SICCR_PJ_IS_SICLI_REST_MOCK:write-attribute(name=value,value=false)

/server-group=<SG_DES1>/system-property=SICCR_PJ_TESTE_MOCK_RETORNO_SICLI:read-resource

Se no passo 2 a propriedade aparecer num <server name=...> do host.xml, e não no server-group, o caminho muda para /host=<host>/server-config=<server>/system-property=....

5. Reiniciar os servidores

As propriedades são boot-time, então só passam a valer depois do restart:

/server-group=<SG_DES1>:restart-servers
/server-group=<SG_DES2>:restart-servers

Avise o Thiago antes, porque o restart derruba a aplicação por alguns instantes.

6. Gerar a evidência

bash
diff domain.xml backup/domain.xml.<WO_ATUAL>.<data>

Me manda a saída dos passos 1 e 2. Com ela eu te passo os comandos já com os nomes certos dos server-groups.
