NS=siacc-des
APP=dc/siacc-api-pix-des

# imagem/TAG em uso
oc get $APP -n $NS -o jsonpath='{.spec.template.spec.containers[*].image}{"\n"}'

# volumes montados na api-pix
oc set volume $APP -n $NS

# variáveis de MQ/certificado, com senhas mascaradas
oc set env $APP -n $NS --list | grep -iE 'mq|key|trust|ssl|cert|java_' \
  | sed -E '/pass|senha|pwd|secret/I s/=.*/=***/'

# certificados dentro do pod
oc rsh -n $NS $APP sh -c \
  'find / \( -name "*.p12" -o -name "*.jks" -o -name "*.pfx" -o -name "*.jceks" \) 2>/dev/null'

# nomes e tamanhos das chaves dos secrets (não mostra os valores)
oc describe secret -n $NS siacc-api-pix-des siacc-pixaut-api-webhook \
  siacc-caixa-truststore-acteste-nprd dskeystore-okd-acc-des-jceks

# como o webhook monta o certificado dele
oc set volume dc/siacc-pixautomatico-api-webhook-des -n $NS
