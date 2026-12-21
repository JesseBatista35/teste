# 1. Todos os VS e Gateways do namespace, com hosts e gateways
oc get virtualservice -n sispi-des -o custom-columns=NAME:.metadata.name,HOSTS:.spec.hosts,GATEWAYS:.spec.gateways \
  | egrep 'NAME|med-gestao|resolve-pendencia'
oc get gateway -n sispi-des -o custom-columns=NAME:.metadata.name,HOSTS:.spec.servers[*].hosts,SELECTOR:.spec.selector \
  | egrep 'NAME|med-gestao|resolve-pendencia'

# 2. YAML completo do VS do med-gestao (o modelo que funciona)
oc get virtualservice -n sispi-des -o name | grep med-gestao | xargs -I{} oc get {} -n sispi-des -o yaml

# 3. YAML do VS e do Gateway do batch, se existirem
oc get virtualservice,gateway -n sispi-des -o name | grep batch-resolve | xargs -r -I{} oc get {} -n sispi-des -o yaml
