1. Backup e correção

bash
oc get route sipar-inter-frontend-des -n sipar-des -o yaml > ~/route-sipar-frontend-$(date +%Y%m%d%H%M).yaml
oc patch route sipar-inter-frontend-des -n sipar-des --type=merge -p '{"spec":{"tls":{"termination":"passthrough"}}}'

2. Validação

bash
sleep 5
oc get route sipar-inter-frontend-des -n sipar-des
H=sipar-inter-frontend-des.apps.nprd.caixa
timeout 15 openssl s_client -connect $H:443 -servername $H </dev/null 2>&1 | grep -iA3 "client certificate CA"

Tem que aparecer Acceptable client certificate CA names. Um curl sem certificado pode falhar no handshake, e isso é esperado.

3. Se precisar desfazer

bash
oc patch route sipar-inter-frontend-des -n sipar-des --type=merge -p '{"spec":{"tls":{"termination":"edge"}}}'

4. Depois da validação, mande no chat:
