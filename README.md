1. Rode onde você tem o oc (só leitura):

bash
for H in sipar-inter-des.apps.nprd.caixa sipar-inter-frontend-des.apps.nprd.caixa; do
  echo "== $H"
  timeout 15 openssl s_client -connect $H:443 -servername $H </dev/null 2>&1 | grep -iE "client certificate|^CONNECTED|errno|verify return code"
done
oc get svc -n sipar-des
oc get route sipar-inter-frontend-des -n sipar-des -o yaml

2. Rode no srjdeaprlx0010, o Apache que o Roger alterou, para ver se já existe algo do SIPAR na frente:

bash
grep -rniE "sipar|parcelamento" /opt/open/apache/2.4.46/*/conf/ 2>/dev/null | grep -v backup
grep -rnE "SSLVerifyClient|SSLCACertificateFile" /opt/open/apache/2.4.46/*/conf/ 2>/dev/null
