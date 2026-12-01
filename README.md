
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc get secret bt-client-secret-sidis-internet-backend-des -n sidis-des -o jsonpath='{.data.BT_CLIENT_ID}' | base64 -d; echo
e566e421-eba4-4ab5-a075-7b9658b051ed
-sh-4.2$ oc get secret bt-client-secret-sidis-internet-backend-des -n sidis-des -o jsonpath='{.metadata.creationTimestamp}{"\n"}'
2026-01-22T15:25:56Z
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ ID=$(oc get secret bt-client-secret-sidis-internet-backend-des -n sidis-des -o jsonpath='{.data.BT_CLIENT_ID}' | base64 -d)
-sh-4.2$ SEC=$(oc get secret bt-client-secret-sidis-internet-backend-des -n sidis-des -o jsonpath='{.data.BT_CLIENT_SECRET}' | base64 -d)
-sh-4.2$ curl -sk -X POST https://sicsn.caixa/BeyondTrust/api/public/v3/Auth/connect/token \
>   -d "grant_type=client_credentials" --data-urlencode "client_id=$ID" --data-urlencode "client_secret=$SEC"; ech
{"error":"Users client secret is expired"}-sh: ech: comando não encontrado
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
