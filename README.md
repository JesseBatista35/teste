# Em qual nó o pod está, e qual o IP desse nó
oc get pod -n siifx-des -o wide | grep siifx-api-aplicacao
oc get node <nome_do_no> -o wide

# Qual nó está segurando o egress IP do projeto
oc get netnamespace siifx-des
oc get hostsubnet | grep -E "NAME|10.116.220.69"
