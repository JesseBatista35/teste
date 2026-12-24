
[p585600@cadsvaprlx067 ~]$
[p585600@cadsvaprlx067 ~]$
[p585600@cadsvaprlx067 ~]$
[p585600@cadsvaprlx067 ~]$ oc get svc sipar-inter-frontend-des -n sipar-des -o jsonpath='{range .spec.ports[*]}{.name}{" "}{.port}{" -> "}{.targetPort}{"\n"}{end}'
web 8080 -> 8080
jmx 8778 -> 8778
ajp 8009 -> 8009
https 8443 -> 8443
[p585600@cadsvaprlx067 ~]$ oc get pods -n sipar-des
NAME                                 READY     STATUS      RESTARTS   AGE
sipar-inter-des-26-deploy            0/1       Completed   0          84d
sipar-inter-des-27-deploy            0/1       Completed   0          12d
sipar-inter-des-27-f8dp2             1/1       Running     0          12d
sipar-inter-frontend-des-33-deploy   0/1       Completed   0          83d
sipar-inter-frontend-des-34-2c7hw    1/1       Running     0          12d
sipar-inter-frontend-des-34-deploy   0/1       Completed   0          12d
[p585600@cadsvaprlx067 ~]$ curl -skI https://sipar-inter-frontend-des.apps.nprd.caixa/ | head -5
HTTP/1.1 400 Bad Request
date: Thu, 24 Dec 2026 15:15:17 GMT
server: Apache/2.4.37 (centos) OpenSSL/1.1.1c
content-length: 362
Content-Type: text/html; charset=iso-8859-1
[p585600@cadsvaprlx067 ~]$
[p585600@cadsvaprlx067 ~]$ POD=$(oc get pods -n sipar-des --field-selector=status.phase=Running -o name | grep sipar-inter-frontend-des | grep -v deploy | head -1)
[p585600@cadsvaprlx067 ~]$ oc port-forward -n sipar-des $POD 18443:8443 >/dev/null 2>&1 &
[1] 31056
[p585600@cadsvaprlx067 ~]$ PF=$!; sleep 4
[p585600@cadsvaprlx067 ~]$ timeout 15 openssl s_client -connect localhost:18443 </dev/null 2>&1 | grep -iE -A6 "client certificate|^CONNECTED|errno|^subject"
CONNECTED(00000003)
---
Certificate chain
 0 s:/C=BR/O=Caixa Economica Federal/CN=sipar-inter-frontend-des.apps.nprd.caixa
   i:/C=BR/O=Caixa Economica Federal/CN=AC Icptestes Sub
 1 s:/C=BR/O=ICP-Brasil/OU=Instituto Nacional de Tecnologia da Informacao - ITI/CN=Autoridade Certificadora Raiz Brasileira v2
   i:/C=BR/O=ICP-Brasil/OU=Instituto Nacional de Tecnologia da Informacao - ITI/CN=Autoridade Certificadora Raiz Brasileira v2
--
subject=/C=BR/O=Caixa Economica Federal/CN=sipar-inter-frontend-des.apps.nprd.caixa
issuer=/C=BR/O=Caixa Economica Federal/CN=AC Icptestes Sub
---
Acceptable client certificate CA names
/C=BR/O=ICP-Brasil/CN=AC FENACOR v1
/C=BR/O=ICP-Brasil/CN=AC Imprensa Oficial SP G2
/C=BR/O=ICP-Brasil/OU=CSPB-6/CN=AC VALID SPB
/C=BR/O=Caixa Economica Federal/CN=AC Icptestes Sub
/C=BR/O=Caixa Economica Federal/CN=AC Icptestes Raiz
/C=BR/O=ICP-Brasil/CN=SERASA Certificadora Digital v1
--
Client Certificate Types: RSA sign, DSA sign, ECDSA sign
Requested Signature Algorithms: ECDSA+SHA256:ECDSA+SHA384:ECDSA+SHA512:0x07+0x08:0x08+0x08:0x09+0x08:0x0A+0x08:0x0B+0x08:0x04+0x08:0x05+0x08:0x06+0x08:RSA+SHA256:RSA+SHA384:RSA+SHA512:ECDSA+SHA224:ECDSA+SHA1:RSA+SHA224:RSA+SHA1:DSA+SHA224:DSA+SHA1:DSA+SHA256:DSA+SHA384:DSA+SHA512
Shared Requested Signature Algorithms: ECDSA+SHA256:ECDSA+SHA384:ECDSA+SHA512:RSA+SHA256:RSA+SHA384:RSA+SHA512:ECDSA+SHA224:ECDSA+SHA1:RSA+SHA224:RSA+SHA1:DSA+SHA224:DSA+SHA1:DSA+SHA256:DSA+SHA384:DSA+SHA512
Peer signing digest: SHA256
Server Temp Key: ECDH, P-256, 256 bits
---
SSL handshake has read 31251 bytes and written 138 bytes
[p585600@cadsvaprlx067 ~]$ kill $PF
