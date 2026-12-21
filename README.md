oc get dc sipii-jboss-internet-novo-tqs -n sipii-tqs -o jsonpath='{.spec.template.spec.containers[0].readinessProbe}{"\n"}{.spec.template.spec.containers[0].livenessProbe}{"\n"}'
