
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc project sigpf-des
Now using project "sigpf-des" on server "https://api.nprd.caixa:6443".
-sh-4.2$
-sh-4.2$
-sh-4.2$ for p in $(oc get pods -n sigpf-des -o name); do
>   oc logs $p -n sigpf-des --all-containers --since=96h 2>/dev/null | grep -q "eh-credito" && echo "$p"
> done

-sh-4.2$
-sh-4.2$ for p in $(oc get pods -n sigpf-des -o name); do   oc logs $p -n sigpf-des --all-containers --since=96h 2>/dev/null | grep -q "eh-credito" && echo "$p"; done
-sh-4.2$


viu nem acha
