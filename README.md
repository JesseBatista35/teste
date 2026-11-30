POD=$(oc get pod -l name=sigpf-servicos-des -n sigpf-des -o name | tail -1)
oc exec $POD -n sigpf-des -- bash -c 'for h in eh-credito-des-001 eh-compartilhado-des; do for p in 5671 443; do timeout 5 bash -c "</dev/tcp/$h.servicebus.windows.net/$p" 2>/dev/null && echo "$h:$p OK" || echo "$h:$p FALHA"; done; done'
