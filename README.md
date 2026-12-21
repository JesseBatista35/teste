oc get pods -n sineb-des -o wide
oc get rs -n sineb-des          # ReplicaSets antigos com réplicas > 0
oc get dc,deploy -n sineb-des   # algum app parado/descontinuado ocupando vaga
oc get quota quota-resources -n sineb-des -o yaml
