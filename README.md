# conferir que o request agora é 200m
oc get dc sigaq-api-gestao-documental-des -n sigaq-des -o jsonpath='{.spec.template.spec.containers[0].resources}{"\n"}'

# conferir se está pausado (se der "true", faça o resume antes)
oc get dc sigaq-api-gestao-documental-des -n sigaq-des -o jsonpath='{.spec.paused}{"\n"}'
# oc rollout resume dc/sigaq-api-gestao-documental-des -n sigaq-des

# disparar a revisão 68 com o template corrigido
oc rollout latest dc/sigaq-api-gestao-documental-des -n sigaq-des
oc get pods -n sigaq-des -w | grep gestao-documental
