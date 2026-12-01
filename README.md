Confirmado: são dois volumes. O atual continua em /sistemas/SITCH para o SIB2B/SINAF, e o /fs_sitch entra como volume novo em /sitch para os cheques do SICCP. Nada do que existe hoje é apagado.

1. Criar o PV/PVC novo

bash
cat <<EOF | oc apply -f -
apiVersion: v1
kind: PersistentVolume
metadata:
  name: sitch-jsf-backend-siccp-des
spec:
  capacity: {storage: 50Gi}
  accessModes: [ReadWriteMany]
  persistentVolumeReclaimPolicy: Retain
  mountOptions: [nfsvers=3, hard]
  nfs: {server: nprdnfs01.ad.caixa, path: /fs_sitch}
  claimRef: {namespace: sitch-des, name: sitch-jsf-backend-siccp-des}
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata: {name: sitch-jsf-backend-siccp-des, namespace: sitch-des}
spec:
  accessModes: [ReadWriteMany]
  resources: {requests: {storage: 50Gi}}
  volumeName: sitch-jsf-backend-siccp-des
  storageClassName: ""
EOF

oc get pvc sitch-jsf-backend-siccp-des -n sitch-des     # Bound

2. Acrescentar o volume no DC
Antes, faça backup do DC:

bash
oc get dc sitch-jsf-backend-des -n sitch-des -o yaml > dc-sitch-jsf-backend-des-bkp.yaml

oc set volume dc/sitch-jsf-backend-des -n sitch-des --add \
  --name=sitch-jsf-backend-siccp-des \
  --type=persistentVolumeClaim \
  --claim-name=sitch-jsf-backend-siccp-des \
  --mount-path=/sitch

Isso dispara um rollout novo, que vai ser a revisão 132.

3. Validar

bash
oc get pods -n sitch-des -w          # espere o -132-xxxx ficar 1/1
POD=$(oc get pods -n sitch-des --no-headers | awk '/sitch-jsf-backend-des-132-/ && !/deploy/ {print $1}')
oc rsh -n sitch-des $POD sh -c 'df -h /sitch /sistemas/SITCH; touch /sitch/teste_esteira && echo ESCRITA OK && rm -f /sitch/teste_esteira'

O resultado esperado tem duas partes:

/sitch aparece como nprdnfs01.ad.caixa:/fs_sitch com 50G, e a escrita funciona;
/sistemas/SITCH continua apontando para o caminho do SIACB.

Dois pontos antes de encerrar

A release: o DC já está na revisão 131, então é atualizado pela release. Confira se a release aplica um template de DC ou o task group NFS_OKD. Se aplicar, acrescente lá o volume /sitch, senão o próximo deploy remove o volume que você acabou de colocar. Se a release só troca a imagem, não precisa mexer.
O mainframe: do lado do OKD está resolvido. Os IPs DSP1 e DSP2 (192.168.231.11 a .15) continuam sem liberação no /fs_sitch. Sem isso, o SICCP não grava lá. Vale registrar essa pendência para o CESTI53, ou deixar a Débora ciente de que o teste ponta a ponta depende dela.

Quando o pod novo estiver validado, me mande a saída que eu redijo o texto de encerramento da WO.
 
