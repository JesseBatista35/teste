
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc exec -it $POD -n sipgc-des -- bash -c "for p in /sigoc-web/ /sigoc-web/rest/ /sigoc-web/principal/index.cef; do echo -n \"\$p -> \"; curl -sk -m 15 -o /dev/null -w '%{http_code}\n' https://des.sigoc.caixa\$p; done"
/sigoc-web/ -> 404
/sigoc-web/rest/ -> 404
/sigoc-web/principal/index.cef -> 404
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
