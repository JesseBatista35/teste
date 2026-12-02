
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ POD=$(oc get pods -n sipgc-des --no-headers | grep informacoes | grep Running | awk '{print $1}' | head -1); date
Qua Dez  2 13:49:57 -03 2026
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc exec -it $POD -n sipgc-des -- bash -c "curl -sk -m 20 -o /dev/null -w 'http=%{http_code} connect=%{time_connect} tls=%{time_appconnect} total=%{time_total}\n' 'https://des.sigoc.caixa/sigoc-web/rest/prestadores?matricula=F579079&pagina=1'"
http=404 connect=0.012331 tls=0.020880 total=0.022591
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc exec -it $POD -n sipgc-des -- bash -c "timeout 15 openssl s_client -connect des.sigoc.caixa:443 -servername des.sigoc.caixa -brief </dev/null"
timeout: failed to run command 'openssl': No such file or directory
command terminated with exit code 127
-sh-4.2$
