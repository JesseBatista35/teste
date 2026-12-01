Próximo passo: descobrir o IP. Os pods que usam esses 3 PVs e ainda não reiniciaram continuam com o NFS montado. Mount NFS guarda o IP resolvido na opção addr=:

bash
# achar os pods que ainda montam esses volumes
oc get pvc -A -o custom-columns=NS:.metadata.namespace,PVC:.metadata.name,PV:.spec.volumeName | grep -E 'ansible-producao|automacoes-producao|pv-monitoracao-ceptibr'
oc get pods -n <NS> -o wide        # pega o nó de um pod Running

# no nó desse pod
oc debug node/<NO> -- chroot /host grep h6005 /proc/mounts

Procure o addr=10.x.x.x na saída. Com o IP em mãos:

bash
nslookup <IP>                 # mostra se o servidor foi renomeado (o reverso pode trazer o nome novo)
showmount -e <IP> | grep -i REGISTRY

O IP e o eventual nome novo são exatamente o que o time de DNS/AD precisa para restaurar o registro A. Também servem de base para a contingência do PV por IP, se o DNS demorar e o responsável pelo produtos4 aprovar.

Outro problema, separado: o oc debug no cadnpcldlx1180 deu no space left on device em /var/log/pods. O DiskPressure desse nó virou False às 15:34, mas o disco ainda está cheio. Mesmo depois que o DNS voltar, o registry não deve ficar nesse nó. Quando o nome resolver, apague o pod para ele ser recriado em outro nó:

bash
oc delete pod image-registry-b65fc846d-zz6rl -n openshift-image-registry

Se ele cair de novo no 1180, vale avisar quem administra o cluster para limpar o disco ou fazer o cordon do nó.
