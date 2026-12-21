-sh-4.2$ curl -kv https://sispi-batch-resolve-pendencia-des.apps.pixnprd4.caixa/q/health/ready
* About to connect() to sispi-batch-resolve-pendencia-des.apps.pixnprd4.caixa port 443 (#0)
*   Trying 10.116.180.109...
* Connected to sispi-batch-resolve-pendencia-des.apps.pixnprd4.caixa (10.116.180.109) port 443 (#0)
* Initializing NSS with certpath: sql:/etc/pki/nssdb
* skipping SSL peer certificate verification
* SSL connection using TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256
* Server certificate:
*       subject: CN=*.apps.pixnprd4.caixa,O=Caixa Economica Federal,C=BR
*       start date: Jul 13 20:31:38 2023 GMT
*       expire date: Jul 13 20:41:38 2028 GMT
*       common name: *.apps.pixnprd4.caixa
*       issuer: CN=AC Icptestes Sub,O=Caixa Economica Federal,C=BR
> GET /q/health/ready HTTP/1.1
> User-Agent: curl/7.29.0
> Host: sispi-batch-resolve-pendencia-des.apps.pixnprd4.caixa
> Accept: */*
>
< HTTP/1.1 404 Not Found
< date: Mon, 21 Dec 2026 18:00:43 GMT
< server: istio-envoy
< content-length: 0
< set-cookie: bbae8dc547d4c8e1845a613b69a6a7f2=8cd1a83b943c4fcb26bd73fb01b8b0ea; path=/; HttpOnly
<
* Connection #0 to host sispi-batch-resolve-pendencia-des.apps.pixnprd4.caixa left intact
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ curl -kv https://sispi-batch-resolve-pendencia-des.apps.pixnprd4.caixa/
* About to connect() to sispi-batch-resolve-pendencia-des.apps.pixnprd4.caixa port 443 (#0)
*   Trying 10.116.180.109...
* Connected to sispi-batch-resolve-pendencia-des.apps.pixnprd4.caixa (10.116.180.109) port 443 (#0)
* Initializing NSS with certpath: sql:/etc/pki/nssdb
* skipping SSL peer certificate verification
* SSL connection using TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256
* Server certificate:
*       subject: CN=*.apps.pixnprd4.caixa,O=Caixa Economica Federal,C=BR
*       start date: Jul 13 20:31:38 2023 GMT
*       expire date: Jul 13 20:41:38 2028 GMT
*       common name: *.apps.pixnprd4.caixa
*       issuer: CN=AC Icptestes Sub,O=Caixa Economica Federal,C=BR
> GET / HTTP/1.1
> User-Agent: curl/7.29.0
> Host: sispi-batch-resolve-pendencia-des.apps.pixnprd4.caixa
> Accept: */*
>
< HTTP/1.1 404 Not Found
< date: Mon, 21 Dec 2026 18:00:53 GMT
< server: istio-envoy
< content-length: 0
< set-cookie: bbae8dc547d4c8e1845a613b69a6a7f2=9c4dfcda887b3968c8cf67f187aaf21f; path=/; HttpOnly
<
* Connection #0 to host sispi-batch-resolve-pendencia-des.apps.pixnprd4.caixa left intact
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc exec -n sispi-des sispi-batch-resolve-pendencia-des-117-t5nb7 -- curl -s -o /dev/null -w '%{http_code}\n' localhost:8080/q/health/ready
Error from server (NotFound): pods "sispi-batch-resolve-pendencia-des-117-t5nb7" not found
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc login --token=sha256~tokenaquiapaguei --server=https://api.pixnprd4.caixa:6443
Logged into "https://api.pixnprd4.caixa:6443" as "p585600@corp.caixa.gov.br" using the token provided.

You have access to 167 projects, the list has been suppressed. You can list all projects with 'oc projects'

Using project "default".
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc exec -n sispi-des sispi-batch-resolve-pendencia-des-117-t5nb7 -- curl -s -o /dev/null -w '%{http_code}\n' localhost:8080/q/health/ready
Defaulting container name to sispi-batch-resolve-pendencia-des.
Use 'oc describe pod/sispi-batch-resolve-pendencia-des-117-t5nb7 -n sispi-des' to see all of the containers in this pod.
200
-sh-4.2$ oc get route -n sispi-des | grep resolve-pendencia

-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ curl -kv https://sispi-batch-resolve-pendencia-des.apps.pixnprd4.caixa/q/health/ready
* About to connect() to sispi-batch-resolve-pendencia-des.apps.pixnprd4.caixa port 443 (#0)
*   Trying 10.116.180.109...
* Connected to sispi-batch-resolve-pendencia-des.apps.pixnprd4.caixa (10.116.180.109) port 443 (#0)
* Initializing NSS with certpath: sql:/etc/pki/nssdb
* skipping SSL peer certificate verification
* SSL connection using TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256
* Server certificate:
*       subject: CN=*.apps.pixnprd4.caixa,O=Caixa Economica Federal,C=BR
*       start date: Jul 13 20:31:38 2023 GMT
*       expire date: Jul 13 20:41:38 2028 GMT
*       common name: *.apps.pixnprd4.caixa
*       issuer: CN=AC Icptestes Sub,O=Caixa Economica Federal,C=BR
> GET /q/health/ready HTTP/1.1
> User-Agent: curl/7.29.0
> Host: sispi-batch-resolve-pendencia-des.apps.pixnprd4.caixa
> Accept: */*
>
< HTTP/1.1 404 Not Found
< date: Mon, 21 Dec 2026 18:02:18 GMT
< server: istio-envoy
< content-length: 0
< set-cookie: bbae8dc547d4c8e1845a613b69a6a7f2=ccdd69f29fc840c14d4d59433b9951fb; path=/; HttpOnly
<
* Connection #0 to host sispi-batch-resolve-pendencia-des.apps.pixnprd4.caixa left intact
-sh-4.2$ curl -kv https://sispi-batch-resolve-pendencia-des.apps.pixnprd4.caixa/
* About to connect() to sispi-batch-resolve-pendencia-des.apps.pixnprd4.caixa port 443 (#0)
*   Trying 10.116.180.109...
* Connected to sispi-batch-resolve-pendencia-des.apps.pixnprd4.caixa (10.116.180.109) port 443 (#0)
* Initializing NSS with certpath: sql:/etc/pki/nssdb
* skipping SSL peer certificate verification
* SSL connection using TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256
* Server certificate:
*       subject: CN=*.apps.pixnprd4.caixa,O=Caixa Economica Federal,C=BR
*       start date: Jul 13 20:31:38 2023 GMT
*       expire date: Jul 13 20:41:38 2028 GMT
*       common name: *.apps.pixnprd4.caixa
*       issuer: CN=AC Icptestes Sub,O=Caixa Economica Federal,C=BR
> GET / HTTP/1.1
> User-Agent: curl/7.29.0
> Host: sispi-batch-resolve-pendencia-des.apps.pixnprd4.caixa
> Accept: */*
>
< HTTP/1.1 404 Not Found
< date: Mon, 21 Dec 2026 18:02:19 GMT
< server: istio-envoy
< content-length: 0
< set-cookie: bbae8dc547d4c8e1845a613b69a6a7f2=8cd1a83b943c4fcb26bd73fb01b8b0ea; path=/; HttpOnly
<
* Connection #0 to host sispi-batch-resolve-pendencia-des.apps.pixnprd4.caixa left intact
-sh-4.2$
