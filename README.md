oc get svc sipar-inter-frontend-des -n sipar-des -o jsonpath='{range .spec.ports[*]}{.name}{" "}{.port}{" -> "}{.targetPort}{"\n"}{end}'
oc get pods -n sipar-des
curl -skI https://sipar-inter-frontend-des.apps.nprd.caixa/ | head -5

POD=$(oc get pods -n sipar-des --field-selector=status.phase=Running -o name | grep sipar-inter-frontend-des | grep -v deploy | head -1)
oc port-forward -n sipar-des $POD 18443:8443 >/dev/null 2>&1 &
PF=$!; sleep 4
timeout 15 openssl s_client -connect localhost:18443 </dev/null 2>&1 | grep -iE -A6 "client certificate|^CONNECTED|errno|^subject"
kill $PF
