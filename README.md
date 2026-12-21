oc get limitrange -n sigaq-des -o yaml        # confirmar o mínimo de 200m
oc set resources dc/sigaq-api-gestao-documental-des -n sigaq-des --requests=cpu=200m
oc rollout status dc/sigaq-api-gestao-documental-des -n sigaq-des
