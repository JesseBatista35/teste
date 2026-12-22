1. No cluster OKD4

Confirme o nome e o namespace:

bash
oc get dc,deploy -A | grep -i siacc
Com o namespace, dá para rodar direto. São só comandos de leitura, não alteram nada:

bash
NS=siacc-des

oc get dc,deploy,pods -n $NS | grep -i pix
oc get route -n $NS | grep -i pix
oc get secret,cm -n $NS | grep -iE 'pix|mq|key|trust|cert'

Esse namespace pode ter outras apps do Pix (como as do Pix Automático), então confirme qual é a api-pix antes de seguir. Se o nome seguir o padrão da esteira, deve ser siacc-api-pix-des ou siacc-api-pix-okd4-des.

Depois, com o nome que aparecer:

bash
APP=dc/<nome-que-apareceu>     # ou deploy/<nome>

# imagem/TAG em uso
oc get $APP -n $NS -o jsonpath='{.spec.template.spec.containers[*].image}{"\n"}'

# volumes e pontos de montagem
oc set volume $APP -n $NS

# variáveis de MQ/certificado, com senhas mascaradas
oc set env $APP -n $NS --list | grep -iE 'mq|key|trust|ssl|cert|java_' \
  | sed -E '/pass|senha|pwd|secret/I s/=.*/=***/'

# arquivos de certificado que já existem no pod
oc rsh -n $NS $APP sh -c \
  'find / \( -name "*.p12" -o -name "*.jks" -o -name "*.pfx" \) 2>/dev/null'

Se aparecer JAVA_OPTS ou similar, veja se há senha no meio da linha (-Djavax.net.ssl.keyStorePassword=...) e apague antes de me mandar, porque o sed não pega esse caso.

O resultado define o caminho:

O que aparecer	O que fazer
Já existe keystore e variáveis de MQ	Trocar o arquivo e a senha, mantendo caminho e nomes
Só truststore	Adicionar o keystore do mTLS: Secure File, secret, volume e variáveis
Nada de MQ ou SSL	A TAG atual pode não ter o mTLS. Confirmar com o dev antes de instalar

Me cole a saída dos dois blocos que eu monto os comandos finais e o ajuste na release.
Com eles em mãos (troque dc por deploy se for Deployment):

bash
NS=<namespace>
APP=<nome-da-app>

oc get pods -n $NS | grep -i $APP
oc set volume dc/$APP -n $NS
oc set env dc/$APP -n $NS --list | grep -iE 'mq|key|trust|ssl|cert' | sed -E '/pass|senha|pwd|secret/I s/=.*/=***/'
oc get secret -n $NS
