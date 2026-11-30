# 1. Para onde aponta o volume que monta normalmente
oc get pv sigcb-backend-data-des -o yaml | grep -A3 "^  nfs"

# 2. Existe pod de revisão anterior rodando? Em qual nó?
oc get pods -n sigcb-des -o wide

# 3. Eventos de mount negado em outros pods/nós do namespace
oc get events -n sigcb-des --field-selector reason=FailedMount# 1. Para onde aponta o volume que monta normalmente
oc get pv sigcb-backend-data-des -o yaml | grep -A3 "^  nfs"

# 2. Existe pod de revisão anterior rodando? Em qual nó?
oc get pods -n sigcb-des -o wide

# 3. Eventos de mount negado em outros pods/nós do namespace
oc get events -n sigcb-des --field-selector reason=FailedMount
