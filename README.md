O oc 3.11 não aceita -A, é preciso usar a forma longa. Use também o filtro por nó direto no servidor, que é mais rápido:

bash
oc get pods --all-namespaces -o wide --field-selector spec.nodeName=ceadecldlx082.nprd.caixa | grep -i -E "ContainerCreating|Init|Pending"

Se der Forbidden (falta permissão para listar todos os namespaces), confira só o seu:

bash
oc get pods -n sitch-des -o wide

Leitura:

Vários pods de outros sistemas presos no 082: o problema é do nó. Leve à INFRA/CETEL com o nó ceadecldlx082 (10.116.208.102), o destino nfsctcnprd.ctc.caixa e o "No route to host".
Só o SITCH preso: ainda é o caminho do nó até o Isilon, só que ninguém mais naquele nó usa esse storage.

Confirme também se o 133 continua 1/1, para garantir que a aplicação está de pé enquanto isso.
