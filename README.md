1. Ver o IP dos nós (rápido)

bash
oc version
oc get nodes -o wide | awk '{print $1, $6}'

A coluna INTERNAL-IP mostra a rede dos workers. Se forem 192.168.236.x e nenhum 10.188.x, a liberação do storage não vai funcionar, e essa lista de nós já é o que você manda para o CESTI53. Se houver outro oc mais novo no servidor (ls /usr/local/bin/oc*), o oc debug node funciona com ele.

2. Montar o export num pod de teste
O mount NFS é feito pelo nó, então um pod de teste com um PV apontando para o /fs_sitch reproduz exatamente o cenário real. Ele usa a mesma imagem da aplicação, para não depender de imagem externa:

bash
IMG=$(oc get dc sitch-jsf-backend-des -n sitch-des -o jsonpath='{.spec.template.spec.containers[0].image}')

cat <<EOF | oc apply -f -
apiVersion: v1
kind: PersistentVolume
metadata:
  name: teste-sitch-fs-des
spec:
  capacity: {storage: 1Gi}
  accessModes: [ReadWriteMany]
  persistentVolumeReclaimPolicy: Retain
  mountOptions: [nfsvers=3, hard]
  nfs: {server: nprdnfs01.ad.caixa, path: /fs_sitch}
  claimRef: {namespace: sitch-des, name: teste-sitch-fs-des}
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata: {name: teste-sitch-fs-des, namespace: sitch-des}
spec:
  accessModes: [ReadWriteMany]
  resources: {requests: {storage: 1Gi}}
  volumeName: teste-sitch-fs-des
  storageClassName: ""
---
apiVersion: v1
kind: Pod
metadata: {name: teste-sitch-fs, namespace: sitch-des}
spec:
  nodeName: ceadecldlx021.nprd.caixa
  restartPolicy: Never
  containers:
  - name: t
    image: $IMG
    command: [sh, -c, 'id; df -h /mnt/t; ls -lan /mnt/t; touch /mnt/t/teste_esteira && echo ESCRITA OK && rm -f /mnt/t/teste_esteira; sleep 600']
    volumeMounts: [{name: v, mountPath: /mnt/t}]
  volumes: [{name: v, persistentVolumeClaim: {claimName: teste-sitch-fs-des}}]
EOF

sleep 20
oc get pod teste-sitch-fs -n sitch-des
oc logs teste-sitch-fs -n sitch-des
oc describe pod teste-sitch-fs -n sitch-des | sed -n '/Events/,$p'

Como ler o resultado:

Pod Running e log com ESCRITA OK: o export e a liberação estão certos, e o uid 185 consegue gravar.
Pod em ContainerCreating com evento access denied by server: o IP do nó não foi liberado. Mande ao storage a lista de nós do passo 1.
Log com Permission denied: o mount passou, mas a permissão do export precisa liberar o uid 185.

Depois do teste, limpe:

bash
oc delete pod teste-sitch-fs -n sitch-des
oc delete pvc teste-sitch-fs-des -n sitch-des
oc delete pv teste-sitch-fs-des

O PV é Retain, então apagar não toca em nada no storage.
