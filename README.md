# IP de saída (egress) do namespace
oc get netnamespace sidcx-des -o jsonpath='{.egressIPs}{"\n"}' 2>/dev/null || oc get egressip -o wide
