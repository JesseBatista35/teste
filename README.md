
-sh-4.2$
-sh-4.2$ for h in sispi-med-gestao-des sispi-batch-resolve-pendencia-des; do
>   echo "== $h"
>   curl -ks -o /dev/null -D - https://$h.apps.pixnprd4.caixa/q/health/ready | egrep -i '^HTTP|server|x-envoy'
> done
== sispi-med-gestao-des
HTTP/1.1 200 OK
x-envoy-upstream-service-time: 6
server: istio-envoy
== sispi-batch-resolve-pendencia-des
HTTP/1.1 404 Not Found
server: istio-envoy
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc get route -n istio-system -o custom-columns=NAME:.metadata.name,HOST:.spec.host,GW:.metadata.labels.maistra\\.io/gateway-name,GWNS:.metadata.labels.maistra\\.io/gateway-namespace \
>   | egrep 'NAME|med-gestao|resolve-pendencia'
NAME                                                                        HOST                                                                  GW                                               GWNS
simpi-api-resolve-pendencia-des                                             simpi-api-resolve-pendencia-des.apps.pixnprd4.caixa                   <none>                                           <none>
simpi-api-resolve-pendencia-tqs                                             simpi-api-resolve-pendencia-tqs.apps.pixnprd4.caixa                   <none>                                           <none>
simpi-pix-resolve-pendencia-des                                             simpi-pix-resolve-pendencia-des.apps.pixnprd4.caixa                   <none>                                           <none>
simpi-pix-resolve-pendencia-externo-des                                     simpi-pix-resolve-pendencia-externo-des.apps.pixnprd4.caixa           <none>                                           <none>
simpi-pix-resolve-pendencia-tqs                                             simpi-pix-resolve-pendencia-tqs.apps.pixnprd4.caixa                   <none>                                           <none>
simpi-resolve-pendencia-des                                                 simpi-resolve-pendencia-des.apps.pixnprd4.caixa                       <none>                                           <none>
simpi-resolve-pendencia-des-custom                                          simpi-resolve-pendencia.gestaompides.caixa                            <none>                                           <none>
sispi-batch-resolve-pendencia-custom                                        sispi-batch-resolve-pendencia.gestaospides.caixa                      <none>                                           <none>
sispi-batch-resolve-pendencia-des                                           sispi-batch-resolve-pendencia-des.apps.pixnprd4.caixa                 <none>                                           <none>
sispi-des-vs-sispi-processar-resolve-pendencia-des-91a51a2638f3d5c4         sispi-processar-resolve-pendencia-des.apps.pixnprd4.caixa             vs-sispi-processar-resolve-pendencia-des         sispi-des
sispi-med-gestao-des                                                        sispi-med-gestao-des.apps.pixnprd4.caixa                              <none>                                           <none>
sispi-processar-resolve-pendencia-des                                       sispi-processar-resolve-pendencia-des.apps.pixnprd4.caixa             <none>                                           <none>
sispi-resolve-pendencia-notif-intra-bacen-des                               sispi-resolve-pendencia-notif-intra-bacen-des.apps.pixnprd4.caixa     <none>                                           <none>
sispi-resolve-pendencia-notif-intra-bacen-tqs                               sispi-resolve-pendencia-notif-intra-bacen-tqs.apps.pixnprd4.caixa     <none>                                           <none>
-sh-4.2$
-sh-4.2$
-sh-4.2$ for r in virtualservices gateways destinationrules; do echo -n "$r: "; oc auth can-i get $r -n sispi-des; done
virtualservices: yes
gateways: yes
destinationrules: yes
-sh-4.2$ oc get smmr -n istio-system -o jsonpath='{.items[*].status.configuredMembers}' 2>&1 | tr ' ' '\n' | grep sispi
sispi-datagrid-des
sispi-des
sispi-hmp
sispi-tqs
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ for s in sispi-med-gestao-des sispi-batch-resolve-pendencia-des; do
>   echo "== svc $s"; oc get svc $s -n sispi-des -o jsonpath='{range .spec.ports[*]}{.name}{" "}{.port}{"->"}{.targetPort}{"\n"}{end}{.spec.selector}{"\n"}'
> done
== svc sispi-med-gestao-des
web 8080->8080
map[name:sispi-med-gestao-des]
== svc sispi-batch-resolve-pendencia-des
web 8080->8080
map[name:sispi-batch-resolve-pendencia-des]
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc get pods -n sispi-des -o custom-columns=POD:.metadata.name,CONTAINERS:.spec.containers[*].name | egrep 'POD|med-gestao|resolve-pendencia'
POD                                                        CONTAINERS
sispi-batch-resolve-pendencia-des-117-deploy               deployment
sispi-batch-resolve-pendencia-des-117-t5nb7                sispi-batch-resolve-pendencia-des,istio-proxy
sispi-med-gestao-des-33-deploy                             deployment
sispi-med-gestao-des-34-deploy                             deployment
sispi-med-gestao-des-34-txvtg                              sispi-med-gestao-des,istio-proxy
sispi-processar-resolve-pendencia-des-263-deploy           deployment
sispi-processar-resolve-pendencia-des-264-bhr2m            sispi-processar-resolve-pendencia-des,istio-proxy
sispi-processar-resolve-pendencia-des-264-deploy           deployment
sispi-resolve-pendencia-notif-intra-bacen-des-68-deploy    deployment
sispi-resolve-pendencia-notif-intra-bacen-des-69-29xvq     sispi-resolve-pendencia-notif-intra-bacen-des,istio-proxy
sispi-resolve-pendencia-notif-intra-bacen-des-69-deploy    deployment
-sh-4.2$
-sh-4.2$
-sh-4.2$
