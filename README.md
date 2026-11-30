
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc exec sigpf-servicos-des-1023-bnxd2 -n sigpf-des -- getent hosts eh-credito-des-001.servicebus.windows.net eh-compartilhado-des.servicebus.windows.net
10.245.230.156  eh-credito-des-001.privatelink.servicebus.windows.net eh-credito-des-001.servicebus.windows.net
10.245.148.4    eh-compartilhado-des.privatelink.servicebus.windows.net eh-compartilhado-des.servicebus.windows.net
-sh-4.2$ oc get netnamespace sigpf-des -o yaml | grep -A2 egressIPs
egressIPs:
- 10.116.220.194
kind: NetNamespace
--
      f:egressIPs: {}
      f:metadata:
        f:labels:
-sh-4.2$ oc get egressip 2>/dev/null
-sh-4.2$


<img width="1866" height="958" alt="image" src="https://github.com/user-attachments/assets/f5ade052-f161-45c9-8fd2-0a33ace73fdd" />


me ajuda a preencher essa lista
