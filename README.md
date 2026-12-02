Rode isto:

bash
cd /opt/jboss/jboss-eap/dc/configuration
ls host*.xml
grep -A2 '<domain-controller>' host*.xml
awk '/<server-group name=/{sg=$0} /SICCR_PJ_(TESTE_MOCK_RETORNO_SICLI|IS_SICLI_REST_MOCK)/{print NR": "sg; print "    "$0}' domain.xml

Para ver todos os server-groups, e localizar quais são o DES1 e o DES2:

bash
grep -n '<server-group name=' domain.xml

Me manda a saída. Com ela eu monto os comandos do CLI já com os nomes certos.
