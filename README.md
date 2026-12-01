1. Achar o namespace e o deployment do módulo

bash
oc get projects | grep -i sitch
oc get deploy,dc -n sitch-des | grep -i jsf

2. Ver se já existe PV/PVC ou volume montado

bash
oc get pvc -n sitch-des
oc get pv | grep -i sitch
oc get dc sitch-jsf-backend -n sitch-des -o jsonpath='{.spec.template.spec.volumes}{"\n"}{.spec.template.spec.containers[*].volumeMounts}{"\n"}'

Se for Deployment em vez de DC, troque dc por deploy.

3. Ver o export e os clientes liberados no storage

bash
oc debug node/<algum-worker> -- chroot /host showmount -e nprdnfs01.ad.caixa

Procure a linha do /fs_sitch. Se o storage publicar a lista de clientes, dá para ver se os IPs do mainframe (192.168.231.11 a .15) entraram.

4. Testar a montagem manual num worker, antes de criar o PV

bash
oc debug node/<algum-worker>
chroot /host
mkdir -p /tmp/teste_sitch
mount -t nfs -o nfsvers=3 nprdnfs01.ad.caixa:/fs_sitch /tmp/teste_sitch
ls -la /tmp/teste_sitch
touch /tmp/teste_sitch/teste_esteira && ls -l /tmp/teste_sitch/teste_esteira
rm -f /tmp/teste_sitch/teste_esteira
umount /tmp/teste_sitch && rmdir /tmp/teste_sitch
exit; exit
Montou e o touch funcionou: export e liberação estão certos.
access denied by server: o IP do worker não está na faixa liberada. Confira com ip a dentro do debug.
Montou mas o touch deu Permission denied: é permissão do export, ou seja, UID/GID ou root squash.

5. Depois de aplicar o PV/PVC

bash
oc get pv sitch-jsf-backend-data-des
oc get pvc sitch-jsf-backend-data-des -n sitch-des
oc describe pvc sitch-jsf-backend-data-des -n sitch-des

A PVC tem que ficar Bound.

6. Validar dentro do pod

bash
oc get pods -n sitch-des | grep jsf
oc rsh -n sitch-des <pod-sitch-jsf-backend>
id
df -h /sitch
touch /sitch/teste_pod && ls -l /sitch/teste_pod && rm -f /sitch/teste_pod

O id mostra o UID com que o container roda. Se o touch falhar só aqui, mas tiver funcionado no passo 4 como root, o storage precisa ajustar a permissão do export para esse UID.

7. Se o pod não subir por causa do volume

bash
oc describe pod <pod> -n sitch-des | sed -n '/Events/,$p'
oc get events -n sitch-des --sort-by=.lastTimestamp | tail -20
