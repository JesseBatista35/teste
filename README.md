
-sh-4.2$
-sh-4.2$ oc get netnamespace sidcx-des -o jsonpath='{.egressIPs}{"\n"}' 2>/dev/null || oc get egressip -o wide
[10.116.220.220]
-sh-4.2$
