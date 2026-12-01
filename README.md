# Para onde o PV atual aponta (servidor/path/opções)
oc get pv sitch-jsf-backend-data-des -o jsonpath='{.spec.nfs}{"\n"}{.spec.mountOptions}{"\n"}'

# Compare com o TQS, criado há 39 dias (provavelmente já no padrão novo)
oc get pv sitch-jsf-backend-data-tqs -o jsonpath='{.spec.nfs}{"\n"}{.spec.mountOptions}{"\n"}'

# Volumes e mountPath no DC correto
oc get dc sitch-jsf-backend-des -n sitch-des -o jsonpath='{.spec.template.spec.volumes}{"\n"}{.spec.template.spec.containers[*].volumeMounts}{"\n"}'

# O que tem hoje dentro do volume (para não perder arquivo na troca)
oc get pods -n sitch-des | grep jsf
oc rsh -n sitch-des <pod> sh -c 'df -h | grep -i -E "sitch|nfs"; ls -la <mountPath>'
