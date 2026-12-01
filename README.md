# 1. motivo exato (ver a seção Events no final)
oc describe pod image-registry-b65fc846d-zz6rl -n openshift-image-registry | tail -25
oc get events -n openshift-image-registry --sort-by=.lastTimestamp | tail -20

# 2. qual storage o registry usa
oc get deploy image-registry -n openshift-image-registry -o jsonpath='{.spec.template.spec.volumes}' ; echo
oc get pvc -n openshift-image-registry
oc get pv $(oc get pvc -n openshift-image-registry -o jsonpath='{.items[0].spec.volumeName}') -o yaml | grep -A4 -E 'nfs:|server|path'

# 3. saúde do nó onde o pod caiu
oc get node cadnpcldlx1180
oc describe node cadnpcldlx1180 | grep -A8 Conditions
