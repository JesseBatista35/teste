
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ openssl s_client -connect HOST:443 -servername HOST </dev/null 2>/dev/null | grep -iA5 "client certificate"
-sh-4.2$ oc get route -n sipar-des -o custom-columns=NAME:.metadata.name,HOST:.spec.host,TLS:.spec.tls.termination
NAME                       HOST                                       TLS
sipar-inter-des            sipar-inter-des.apps.nprd.caixa            edge
sipar-inter-frontend-des   sipar-inter-frontend-des.apps.nprd.caixa   edge
-sh-4.2$ edge: o caminho costuma ser passthrough, com o Apache do pod fazendo o TLS e exigindo o certificado, ou um Apache na frente, como no SICRF.
-sh: edge:: comando não encontrado
-sh-4.2$ passthrough: confira SSLVerifyClient e SSLCACertificateFile no Apache do pod.
-sh: passthrough:: comando não encontrado
-sh-4.2$


<img width="1909" height="1019" alt="image" src="https://github.com/user-attachments/assets/3d8f99fd-306c-4bf4-b620-6ac40d004322" />
