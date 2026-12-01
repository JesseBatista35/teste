Para a release do SITCH concluir agora
Apague o pod preso. O ReplicationController do 134 cria outro, e o scheduler tende a colocá-lo em outro nó:

bash
oc delete pod sitch-jsf-backend-des-134-6xl6q -n sitch-des
oc get pods -n sitch-des -o wide -w

Se cair no 082 de novo, apague de novo. Quando o 134 ficar 1/1 num nó bom, o 133 sai e a release fecha como sucesso. Valide de novo no pod novo:

bash
POD=$(oc get pods -n sitch-des --no-headers | grep sitch-jsf-backend-des-134 | grep -v deploy | grep Running | awk '{print $1}')
oc rsh -n sitch-des $POD df -h /sitch /sistemas/SITCH

Para o nó 082 (fora da WO)
Vale abrir um chamado para a equipe que administra o cluster OKD NPRD:

Nó ceadecldlx082.nprd.caixa (10.116.208.102) com falha de mount NFS: "No route to host" para nfsctcnprd.ctc.caixa.
Pods presos em ContainerCreating há meses (siptn-tqs com 419 dias, sirft-tqs com 251 dias, sicow-des).
Sugestão: corrigir a rota/interface de storage do nó, ou dar cordon nele até a correção, para parar de receber pods.

Com o 134 rodando e o /sitch validado de novo, a WO pode ser encerrada com o texto que já está pronto, sem a observação 2, porque a release preservou o volume.
