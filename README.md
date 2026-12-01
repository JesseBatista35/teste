# 1) O egress do simov-tqs funciona para outros destinos? (algo que todo pod NPRD alcança)
oc exec -n $NS $P -- curl -sv --connect-timeout 5 telnet://binario.caixa:443 </dev/null
oc exec -n $NS $P -- curl -sv --connect-timeout 5 telnet://sicsn.caixa:443 </dev/null

# 2) O DES usa o mesmo SQL Server? Se sim, ele alcança?
oc get pod -n simov-des -o wide
oc exec -n simov-des <pod-backend-des> -- env | grep -E 'DB_SERVER|DB_CATALOG'
oc exec -n simov-des <pod-backend-des> -- curl -sv --connect-timeout 5 telnet://10.116.93.230:21153 </dev/null
oc get netnamespace simov-des -o jsonpath='{.egressIPs}{"\n"}'
