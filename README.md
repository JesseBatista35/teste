oc get deploy,dc,cm,secret -n sigpf-des -o yaml | grep -il "eh-credito\|servicebus"
