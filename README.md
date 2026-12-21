# 1. por que o deploy 66 falhou
oc logs sigaq-api-gestao-documental-des-66-deploy -n sigaq-des

# 2. o que mudou entre a versão boa (60) e a que falha (66): imagem, env, probes
oc rollout history dc/sigaq-api-gestao-documental-des -n sigaq-des --revision=60
oc rollout history dc/sigaq-api-gestao-documental-des -n sigaq-des --revision=66

# 3. eventos da app (o sort por lastTimestamp quebra nesse oc; use este)
oc get events -n sigaq-des --sort-by=.metadata.creationTimestamp | grep -i gestao-documental | tail -30


oc rollout latest dc/sigaq-api-gestao-documental-des -n sigaq-des
oc get pods -n sigaq-des -w | grep gestao-documental
# quando aparecer o pod -67-xxxxx:
oc describe pod <pod-67> -n sigaq-des
oc logs -f <pod-67> -n sigaq-des
