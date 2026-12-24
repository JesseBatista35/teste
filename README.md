
SSL handshake has read 31251 bytes and written 138 bytes
[p585600@cadsvaprlx067 ~]$ kill $PF
[p585600@cadsvaprlx067 ~]$
[1]+  Terminado               oc port-forward -n sipar-des $POD 18443:8443 > /dev/null 2>&1
[p585600@cadsvaprlx067 ~]$
[p585600@cadsvaprlx067 ~]$
[p585600@cadsvaprlx067 ~]$
[p585600@cadsvaprlx067 ~]$
[p585600@cadsvaprlx067 ~]$
[p585600@cadsvaprlx067 ~]$
[p585600@cadsvaprlx067 ~]$
[p585600@cadsvaprlx067 ~]$
[p585600@cadsvaprlx067 ~]$
[p585600@cadsvaprlx067 ~]$ oc get route sipar-inter-frontend-des -n sipar-des -o yaml > ~/route-sipar-frontend-$(date +%Y%m%d%H%M).yaml
[p585600@cadsvaprlx067 ~]$
[p585600@cadsvaprlx067 ~]$
[p585600@cadsvaprlx067 ~]$ oc patch route sipar-inter-frontend-des -n sipar-des --type=merge -p '{"spec":{"tls":{"termination":"passthrough"}}}'
route.route.openshift.io/sipar-inter-frontend-des patched
[p585600@cadsvaprlx067 ~]$
[p585600@cadsvaprlx067 ~]$
[p585600@cadsvaprlx067 ~]$ sleep 5
[p585600@cadsvaprlx067 ~]$ oc get route sipar-inter-frontend-des -n sipar-des
NAME                       HOST/PORT                                  PATH      SERVICES                   PORT      TERMINATION            WILDCARD
sipar-inter-frontend-des   sipar-inter-frontend-des.apps.nprd.caixa             sipar-inter-frontend-des   https     passthrough/Redirect   None
[p585600@cadsvaprlx067 ~]$ H=sipar-inter-frontend-des.apps.nprd.caixa
[p585600@cadsvaprlx067 ~]$ timeout 15 openssl s_client -connect $H:443 -servername $H </dev/null 2>&1 | grep -iA3 "client certificate CA"
Acceptable client certificate CA names
/C=BR/O=ICP-Brasil/CN=AC FENACOR v1
/C=BR/O=ICP-Brasil/CN=AC Imprensa Oficial SP G2
/C=BR/O=ICP-Brasil/OU=CSPB-6/CN=AC VALID SPB
[p585600@cadsvaprlx067 ~]$
[p585600@cadsvaprlx067 ~]$
[p585600@cadsvaprlx067 ~]$
[p585600@cadsvaprlx067 ~]$
