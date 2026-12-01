
[root@cadnpcldlx157 p585600]#
[root@cadnpcldlx157 p585600]#
[root@cadnpcldlx157 p585600]#
[root@cadnpcldlx157 p585600]# oc get pvc -A -o custom-columns=NS:.metadata.namespace,PVC:.metadata.name,PV:.spec.volumeName | grep -E 'ansible-producao|automacoes-producao|pv-monitoracao-ceptibr'
ansible-producao                     ansible-producao                                         ansible-producao
automacoes-producao                  automacoes-producao                                      automacoes-producao
automacoes-producao                  automacoes-producao-validacoes                           pvc-0e75013f-2737-4aa3-bd67-47245cd06607
automacoes-producao                  db-data                                                  pvc-3e9cbbeb-ae11-4fdc-ae81-6fb25f18cbc6
automacoes-producao                  pvc-cicsmonitor                                          pv-cicsmonitor-300g
monitoracao-ceptibr                  pvc-monitoracao-ceptibr                                  pv-monitoracao-ceptibr
[root@cadnpcldlx157 p585600]# oc get pods -n <NS> -o wide        # pega o nó de um pod Running
bash: NS: Arquivo ou diretório não encontrado
[root@cadnpcldlx157 p585600]#
[root@cadnpcldlx157 p585600]#
[root@cadnpcldlx157 p585600]#
[root@cadnpcldlx157 p585600]#
[root@cadnpcldlx157 p585600]#
[root@cadnpcldlx157 p585600]#
