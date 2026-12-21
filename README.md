
-sh-4.2$
-sh-4.2$ oc get dc sipii-jboss-internet-novo-tqs -n sipii-tqs -o jsonpath='{.spec.template.spec.containers[0].readinessProbe}{"\n"}{.spec.template.spec.containers[0].livenessProbe}{"\n"}'
map[periodSeconds:10 successThreshold:1 failureThreshold:3 tcpSocket:map[port:8080] initialDelaySeconds:60 timeoutSeconds:1]
map[tcpSocket:map[port:8080] initialDelaySeconds:60 timeoutSeconds:1 periodSeconds:10 successThreshold:1 failureThreshold:3]
-sh-4.2$
-sh-4.2$
-sh-4.2$
