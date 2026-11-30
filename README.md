oc exec sigpf-servicos-des-1023-bnxd2 -n sigpf-des -- getent hosts eh-credito-des-001.servicebus.windows.net eh-compartilhado-des.servicebus.windows.net
oc get netnamespace sigpf-des -o yaml | grep -A2 egressIPs
oc get egressip 2>/dev/null
