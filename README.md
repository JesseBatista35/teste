sh-4.2$
-sh-4.2$
-sh-4.2$ oc get pv sigcb-backend-data-des -o yaml | grep -A3 "^  nfs"
  nfs:
    path: /ifs/CADSVISISD4/SERVIDORES/CESTI/SIGCB
    server: nfsctcnprd.ctc.caixa
  persistentVolumeReclaimPolicy: Retain
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc get pods -n sigcb-des -o wide
NAME                                       READY     STATUS              RESTARTS   AGE       IP            NODE                       NOMINATED NODE   READINESS GATES
sigcb-22-mensageria-pcr-des-1-deploy       0/1       Error               0          24d       25.1.41.116   ceadecldlx083.nprd.caixa   <none>           <none>
sigcb-22-mensageria-pcr-des-2-deploy       0/1       Error               0          24d       25.3.40.18    ceadecldlx084.nprd.caixa   <none>           <none>
sigcb-api-des-23-deploy                    0/1       Completed           0          42d       25.0.26.183   ceadecldlx054.nprd.caixa   <none>           <none>
sigcb-api-des-24-cdjcm                     1/1       Running             0          23d       25.3.30.178   ceadecldlx064.nprd.caixa   <none>           <none>
sigcb-api-des-24-deploy                    0/1       Completed           0          41d       25.3.40.95    ceadecldlx084.nprd.caixa   <none>           <none>
sigcb-backend-des-2074-deploy              0/1       Completed           0          166m      25.3.37.226   ceadecldlx079.nprd.caixa   <none>           <none>
sigcb-backend-des-2074-sj84j               1/1       Running             0          166m      25.0.23.204   ceadecldlx047.nprd.caixa   <none>           <none>
sigcb-backend-des-2075-deploy              0/1       Error               0          161m      25.1.44.55    ceadecldlx062.nprd.caixa   <none>           <none>
sigcb-backend-des-2076-deploy              0/1       Error               0          43m       25.2.15.73    ceadecldlx030.nprd.caixa   <none>           <none>
sigcb-backend-des-2077-deploy              0/1       Error               0          21m       25.0.32.98    ceadecldlx066.nprd.caixa   <none>           <none>
sigcb-backend-des-2078-ckdl8               0/1       ContainerCreating   0          10m       <none>        ceadecldlx053.nprd.caixa   <none>           <none>
sigcb-backend-des-2078-deploy              0/1       Error               0          10m       25.1.41.149   ceadecldlx083.nprd.caixa   <none>           <none>
sigcb-cadastro-sandbox-des-45-deploy       0/1       Completed           0          25d       25.2.18.46    ceadecldlx042.nprd.caixa   <none>           <none>
sigcb-cadastro-sandbox-des-45-qspb4        1/1       Running             0          24d       25.3.16.131   ceadecldlx039.nprd.caixa   <none>           <none>
sigcb-carteira-des-131-deploy              0/1       Completed           0          62d       25.1.27.218   ceadecldlx055.nprd.caixa   <none>           <none>
sigcb-carteira-des-132-h6ccv               1/1       Running             0          46d       25.0.34.171   ceadecldlx070.nprd.caixa   <none>           <none>
sigcb-carteira-des-132-qbx9r               1/1       Running             0          46d       25.1.26.120   ceadecldlx055.nprd.caixa   <none>           <none>
sigcb-carteira-des-132-tq2hg               1/1       Running             0          46d       25.3.8.76     ceadecldlx021.nprd.caixa   <none>           <none>
sigcb-frontend-des-1362-deploy             0/1       Completed           0          3d5h      25.3.14.13    ceadecldlx035.nprd.caixa   <none>           <none>
sigcb-frontend-des-1363-deploy             0/1       Completed           0          2d20h     25.3.42.53    ceadecldlx086.nprd.caixa   <none>           <none>
sigcb-frontend-des-1363-gsjxb              2/2       Running             0          2d20h     25.1.22.240   ceadecldlx049.nprd.caixa   <none>           <none>
sigcb-frontend-des-1363-w297p              2/2       Running             0          2d20h     25.3.25.144   ceadecldlx052.nprd.caixa   <none>           <none>
sigcb-integracao-des-267-deploy            0/1       Error               0          4d        25.2.33.244   ceadecldlx068.nprd.caixa   <none>           <none>
sigcb-integracao-des-268-4lblc             1/1       Running             0          4d        25.0.22.136   ceadecldlx047.nprd.caixa   <none>           <none>
sigcb-integracao-des-268-deploy            0/1       Completed           0          4d        25.3.31.153   ceadecldlx064.nprd.caixa   <none>           <none>
sigcb-notificacao-pagamento-des-11-tbdxg   1/1       Running             0          347d      25.1.29.189   ceadecldlx061.nprd.caixa   <none>           <none>
sigcb-pesquisa-cadastral-des-13-d67p2      1/1       Running             0          418d      25.2.29.139   ceadecldlx059.nprd.caixa   <none>           <none>
sigcb-pix-des-12-gj4kp                     1/1       Running             0          40d       25.1.10.227   ceadecldlx028.nprd.caixa   <none>           <none>
sigcb-sisng-backend-des-29-t85jp           1/1       Running             0          177m      25.0.15.123   ceadecldlx078.nprd.caixa   <none>           <none>
sigcb-sisng-frontend-des-21-deploy         0/1       Completed           0          265d      25.3.16.203   ceadecldlx039.nprd.caixa   <none>           <none>
sigcb-sisng-frontend-des-21-v8pcr          2/2       Running             0          265d      25.2.13.68    ceadecldlx031.nprd.caixa   <none>           <none>
sigcb-superapp-des-33-deploy               0/1       Completed           0          3d1h      25.0.3.199    ceadecldlx024.nprd.caixa   <none>           <none>
sigcb-superapp-des-34-deploy               0/1       Completed           0          3d1h      25.2.24.211   ceadecldlx053.nprd.caixa   <none>           <none>
sigcb-superapp-des-34-n29kj                1/1       Running             0          3d1h      25.1.13.204   ceadecldlx025.nprd.caixa   <none>           <none>
sigcb-webhooknotificacao-des-45-deploy     0/1       Completed           0          55d       25.3.26.87    ceadecldlx057.nprd.caixa   <none>           <none>
sigcb-webhooknotificacao-des-46-deploy     0/1       Completed           0          51d       25.3.7.253    ceadecldlx019.nprd.caixa   <none>           <none>
sigcb-webhooknotificacao-des-46-p6brg      1/1       Running             0          51d       25.3.7.254    ceadecldlx019.nprd.caixa   <none>           <none>
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc get events -n sigcb-des --field-selector reason=FailedMount# 1. Para onde aponta o volume que monta normalmente
error: name cannot be provided when a selector is specified
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc get pv sigcb-backend-data-des -o yaml | grep -A3 "^  nfs"
  nfs:
    path: /ifs/CADSVISISD4/SERVIDORES/CESTI/SIGCB
    server: nfsctcnprd.ctc.caixa
  persistentVolumeReclaimPolicy: Retain
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc get pods -n sigcb-des -o wide
NAME                                       READY     STATUS        RESTARTS   AGE       IP            NODE                       NOMINATED NODE   READINESS GATES
sigcb-22-mensageria-pcr-des-1-deploy       0/1       Error         0          24d       25.1.41.116   ceadecldlx083.nprd.caixa   <none>           <none>
sigcb-22-mensageria-pcr-des-2-deploy       0/1       Error         0          24d       25.3.40.18    ceadecldlx084.nprd.caixa   <none>           <none>
sigcb-api-des-23-deploy                    0/1       Completed     0          42d       25.0.26.183   ceadecldlx054.nprd.caixa   <none>           <none>
sigcb-api-des-24-cdjcm                     1/1       Running       0          23d       25.3.30.178   ceadecldlx064.nprd.caixa   <none>           <none>
sigcb-api-des-24-deploy                    0/1       Completed     0          41d       25.3.40.95    ceadecldlx084.nprd.caixa   <none>           <none>
sigcb-backend-des-2074-deploy              0/1       Completed     0          167m      25.3.37.226   ceadecldlx079.nprd.caixa   <none>           <none>
sigcb-backend-des-2074-sj84j               1/1       Running       0          167m      25.0.23.204   ceadecldlx047.nprd.caixa   <none>           <none>
sigcb-backend-des-2075-deploy              0/1       Error         0          161m      25.1.44.55    ceadecldlx062.nprd.caixa   <none>           <none>
sigcb-backend-des-2076-deploy              0/1       Error         0          44m       25.2.15.73    ceadecldlx030.nprd.caixa   <none>           <none>
sigcb-backend-des-2077-deploy              0/1       Error         0          21m       25.0.32.98    ceadecldlx066.nprd.caixa   <none>           <none>
sigcb-backend-des-2078-ckdl8               0/1       Terminating   0          10m       <none>        ceadecldlx053.nprd.caixa   <none>           <none>
sigcb-backend-des-2078-deploy              0/1       Error         0          10m       25.1.41.149   ceadecldlx083.nprd.caixa   <none>           <none>
sigcb-cadastro-sandbox-des-45-deploy       0/1       Completed     0          25d       25.2.18.46    ceadecldlx042.nprd.caixa   <none>           <none>
sigcb-cadastro-sandbox-des-45-qspb4        1/1       Running       0          24d       25.3.16.131   ceadecldlx039.nprd.caixa   <none>           <none>
sigcb-carteira-des-131-deploy              0/1       Completed     0          62d       25.1.27.218   ceadecldlx055.nprd.caixa   <none>           <none>
sigcb-carteira-des-132-h6ccv               1/1       Running       0          46d       25.0.34.171   ceadecldlx070.nprd.caixa   <none>           <none>
sigcb-carteira-des-132-qbx9r               1/1       Running       0          46d       25.1.26.120   ceadecldlx055.nprd.caixa   <none>           <none>
sigcb-carteira-des-132-tq2hg               1/1       Running       0          46d       25.3.8.76     ceadecldlx021.nprd.caixa   <none>           <none>
sigcb-frontend-des-1362-deploy             0/1       Completed     0          3d5h      25.3.14.13    ceadecldlx035.nprd.caixa   <none>           <none>
sigcb-frontend-des-1363-deploy             0/1       Completed     0          2d20h     25.3.42.53    ceadecldlx086.nprd.caixa   <none>           <none>
sigcb-frontend-des-1363-gsjxb              2/2       Running       0          2d20h     25.1.22.240   ceadecldlx049.nprd.caixa   <none>           <none>
sigcb-frontend-des-1363-w297p              2/2       Running       0          2d20h     25.3.25.144   ceadecldlx052.nprd.caixa   <none>           <none>
sigcb-integracao-des-267-deploy            0/1       Error         0          4d        25.2.33.244   ceadecldlx068.nprd.caixa   <none>           <none>
sigcb-integracao-des-268-4lblc             1/1       Running       0          4d        25.0.22.136   ceadecldlx047.nprd.caixa   <none>           <none>
sigcb-integracao-des-268-deploy            0/1       Completed     0          4d        25.3.31.153   ceadecldlx064.nprd.caixa   <none>           <none>
sigcb-notificacao-pagamento-des-11-tbdxg   1/1       Running       0          347d      25.1.29.189   ceadecldlx061.nprd.caixa   <none>           <none>
sigcb-pesquisa-cadastral-des-13-d67p2      1/1       Running       0          418d      25.2.29.139   ceadecldlx059.nprd.caixa   <none>           <none>
sigcb-pix-des-12-gj4kp                     1/1       Running       0          40d       25.1.10.227   ceadecldlx028.nprd.caixa   <none>           <none>
sigcb-sisng-backend-des-29-t85jp           1/1       Running       0          178m      25.0.15.123   ceadecldlx078.nprd.caixa   <none>           <none>
sigcb-sisng-frontend-des-21-deploy         0/1       Completed     0          265d      25.3.16.203   ceadecldlx039.nprd.caixa   <none>           <none>
sigcb-sisng-frontend-des-21-v8pcr          2/2       Running       0          265d      25.2.13.68    ceadecldlx031.nprd.caixa   <none>           <none>
sigcb-superapp-des-33-deploy               0/1       Completed     0          3d1h      25.0.3.199    ceadecldlx024.nprd.caixa   <none>           <none>
sigcb-superapp-des-34-deploy               0/1       Completed     0          3d1h      25.2.24.211   ceadecldlx053.nprd.caixa   <none>           <none>
sigcb-superapp-des-34-n29kj                1/1       Running       0          3d1h      25.1.13.204   ceadecldlx025.nprd.caixa   <none>           <none>
sigcb-webhooknotificacao-des-45-deploy     0/1       Completed     0          55d       25.3.26.87    ceadecldlx057.nprd.caixa   <none>           <none>
sigcb-webhooknotificacao-des-46-deploy     0/1       Completed     0          51d       25.3.7.253    ceadecldlx019.nprd.caixa   <none>           <none>
sigcb-webhooknotificacao-des-46-p6brg      1/1       Running       0          51d       25.3.7.254    ceadecldlx019.nprd.caixa   <none>           <none>
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc get events -n sigcb-des --field-selector reason=FailedMount
LAST SEEN   TYPE      REASON        OBJECT                             MESSAGE
178m        Warning   FailedMount   pod/sigcb-backend-des-2072-cxhpd   MountVolume.SetUp failed for volume "sigcb-backend-data-des" : mount failed: exit status 32
Mounting command: mount
Mounting arguments: -t nfs nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CESTI/SIGCB /var/lib/kubelet/pods/0853925c-503e-41e6-9ffb-1afeb705de9d/volumes/kubernetes.io~nfs/sigcb-backend-data-des
Output: mount.nfs: access denied by server while mounting nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CESTI/SIGCB
177m      Warning   FailedMount   pod/sigcb-backend-des-2072-cxhpd   Unable to attach or mount volumes: unmounted volumes=[sigcb-backend-data-des], unattached volumes=[kube-api-access-jg92z caixa-truststore-azure certificados-caixa-completo-gcb2024 caixa-truststore-azure2024v4-acteste sigcb-backend-data-des sigcb-backend-fgw-data-des caixa-truststore-azure2025v1-acteste caixa-truststore-acteste-nprd]: timed out waiting for the condition
171m      Warning   FailedMount   pod/sigcb-backend-des-2073-r2lsq   Unable to attach or mount volumes: unmounted volumes=[sigcb-backend-fgw-data-des sigcb-backend-data-des], unattached volumes=[sigcb-backend-fgw-data-des caixa-truststore-azure2025v1-acteste caixa-truststore-acteste-nprd kube-api-access-7rnsq caixa-truststore-azure certificados-caixa-completo-gcb2024 caixa-truststore-azure2024v4-acteste sigcb-backend-data-des]: timed out waiting for the condition
166m      Warning   FailedMount   pod/sigcb-backend-des-2073-r2lsq   MountVolume.SetUp failed for volume "sigcb-backend-data-des" : mount failed: exit status 32
Mounting command: mount
Mounting arguments: -t nfs nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CESTI/SIGCB /var/lib/kubelet/pods/878f3494-79e8-48de-8c09-3d390a74412a/volumes/kubernetes.io~nfs/sigcb-backend-data-des
Output: mount.nfs: Connection timed out
166m      Warning   FailedMount   pod/sigcb-backend-des-2073-r2lsq   MountVolume.SetUp failed for volume "sigcb-backend-fgw-data-des" : mount failed: exit status 32
Mounting command: mount
Mounting arguments: -t nfs nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CESTI/SIGCB_DES_FGW /var/lib/kubelet/pods/878f3494-79e8-48de-8c09-3d390a74412a/volumes/kubernetes.io~nfs/sigcb-backend-fgw-data-des
Output: mount.nfs: Connection timed out
169m      Warning   FailedMount   pod/sigcb-backend-des-2073-r2lsq   Unable to attach or mount volumes: unmounted volumes=[sigcb-backend-data-des sigcb-backend-fgw-data-des], unattached volumes=[caixa-truststore-azure certificados-caixa-completo-gcb2024 caixa-truststore-azure2024v4-acteste sigcb-backend-data-des sigcb-backend-fgw-data-des caixa-truststore-azure2025v1-acteste caixa-truststore-acteste-nprd kube-api-access-7rnsq]: timed out waiting for the condition
166m      Warning   FailedMount   pod/sigcb-backend-des-2073-r2lsq   Unable to attach or mount volumes: unmounted volumes=[sigcb-backend-data-des sigcb-backend-fgw-data-des], unattached volumes=[kube-api-access-7rnsq caixa-truststore-azure certificados-caixa-completo-gcb2024 caixa-truststore-azure2024v4-acteste sigcb-backend-data-des sigcb-backend-fgw-data-des caixa-truststore-azure2025v1-acteste caixa-truststore-acteste-nprd]: timed out waiting for the condition
151m      Warning   FailedMount   pod/sigcb-backend-des-2075-tqhjw   MountVolume.SetUp failed for volume "sigcb-backend-fgw-data-des" : mount failed: exit status 32
Mounting command: mount
Mounting arguments: -t nfs nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CESTI/SIGCB_DES_FGW /var/lib/kubelet/pods/fd1bfdd6-c35e-4aa9-a0c3-9b1f551ab3f4/volumes/kubernetes.io~nfs/sigcb-backend-fgw-data-des
Output: mount.nfs: access denied by server while mounting nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CESTI/SIGCB_DES_FGW
159m      Warning   FailedMount   pod/sigcb-backend-des-2075-tqhjw   Unable to attach or mount volumes: unmounted volumes=[sigcb-backend-fgw-data-des], unattached volumes=[kube-api-access-vmlcd caixa-truststore-azure certificados-caixa-completo-gcb2024 caixa-truststore-azure2024v4-acteste sigcb-backend-data-des sigcb-backend-fgw-data-des caixa-truststore-azure2025v1-acteste caixa-truststore-acteste-nprd]: timed out waiting for the condition
157m      Warning   FailedMount   pod/sigcb-backend-des-2075-tqhjw   Unable to attach or mount volumes: unmounted volumes=[sigcb-backend-fgw-data-des], unattached volumes=[sigcb-backend-fgw-data-des caixa-truststore-azure2025v1-acteste caixa-truststore-acteste-nprd kube-api-access-vmlcd caixa-truststore-azure certificados-caixa-completo-gcb2024 caixa-truststore-azure2024v4-acteste sigcb-backend-data-des]: timed out waiting for the condition
152m      Warning   FailedMount   pod/sigcb-backend-des-2075-tqhjw   Unable to attach or mount volumes: unmounted volumes=[sigcb-backend-fgw-data-des], unattached volumes=[caixa-truststore-azure2024v4-acteste sigcb-backend-data-des sigcb-backend-fgw-data-des caixa-truststore-azure2025v1-acteste caixa-truststore-acteste-nprd kube-api-access-vmlcd caixa-truststore-azure certificados-caixa-completo-gcb2024]: timed out waiting for the condition
150m      Warning   FailedMount   pod/sigcb-backend-des-2075-tqhjw   Unable to attach or mount volumes: unmounted volumes=[sigcb-backend-fgw-data-des], unattached volumes=[caixa-truststore-azure certificados-caixa-completo-gcb2024 caixa-truststore-azure2024v4-acteste sigcb-backend-data-des sigcb-backend-fgw-data-des caixa-truststore-azure2025v1-acteste caixa-truststore-acteste-nprd kube-api-access-vmlcd]: timed out waiting for the condition
33m       Warning   FailedMount   pod/sigcb-backend-des-2076-sxsq2   MountVolume.SetUp failed for volume "sigcb-backend-fgw-data-des" : mount failed: exit status 32
Mounting command: mount
Mounting arguments: -t nfs nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CESTI/SIGCB_DES_FGW /var/lib/kubelet/pods/1ac3e6e1-9b37-41ee-b227-757b6beca79d/volumes/kubernetes.io~nfs/sigcb-backend-fgw-data-des
Output: mount.nfs: access denied by server while mounting nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CESTI/SIGCB_DES_FGW
37m       Warning   FailedMount   pod/sigcb-backend-des-2076-sxsq2   Unable to attach or mount volumes: unmounted volumes=[sigcb-backend-fgw-data-des], unattached volumes=[sigcb-backend-fgw-data-des caixa-truststore-azure2025v1-acteste caixa-truststore-acteste-nprd kube-api-access-4229m caixa-truststore-azure certificados-caixa-completo-gcb2024 caixa-truststore-azure2024v4-acteste sigcb-backend-data-des]: timed out waiting for the condition
32m       Warning   FailedMount   pod/sigcb-backend-des-2076-sxsq2   Unable to attach or mount volumes: unmounted volumes=[sigcb-backend-fgw-data-des], unattached volumes=[kube-api-access-4229m caixa-truststore-azure certificados-caixa-completo-gcb2024 caixa-truststore-azure2024v4-acteste sigcb-backend-data-des sigcb-backend-fgw-data-des caixa-truststore-azure2025v1-acteste caixa-truststore-acteste-nprd]: timed out waiting for the condition
35m       Warning   FailedMount   pod/sigcb-backend-des-2076-sxsq2   Unable to attach or mount volumes: unmounted volumes=[sigcb-backend-fgw-data-des], unattached volumes=[caixa-truststore-azure2024v4-acteste sigcb-backend-data-des sigcb-backend-fgw-data-des caixa-truststore-azure2025v1-acteste caixa-truststore-acteste-nprd kube-api-access-4229m caixa-truststore-azure certificados-caixa-completo-gcb2024]: timed out waiting for the condition
11m       Warning   FailedMount   pod/sigcb-backend-des-2077-bk49t   MountVolume.SetUp failed for volume "sigcb-backend-fgw-data-des" : mount failed: exit status 32
Mounting command: mount
Mounting arguments: -t nfs nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CESTI/SIGCB_DES_FGW /var/lib/kubelet/pods/f922daf2-4807-4862-b787-882462493912/volumes/kubernetes.io~nfs/sigcb-backend-fgw-data-des
Output: mount.nfs: access denied by server while mounting nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CESTI/SIGCB_DES_FGW
19m       Warning   FailedMount   pod/sigcb-backend-des-2077-bk49t   Unable to attach or mount volumes: unmounted volumes=[sigcb-backend-fgw-data-des], unattached volumes=[caixa-truststore-azure certificados-caixa-completo-gcb2024 caixa-truststore-azure2024v4-acteste sigcb-backend-data-des sigcb-backend-fgw-data-des caixa-truststore-azure2025v1-acteste caixa-truststore-acteste-nprd kube-api-access-4vcbp]: timed out waiting for the condition
10m       Warning   FailedMount   pod/sigcb-backend-des-2077-bk49t   Unable to attach or mount volumes: unmounted volumes=[sigcb-backend-fgw-data-des], unattached volumes=[sigcb-backend-data-des sigcb-backend-fgw-data-des caixa-truststore-azure2025v1-acteste caixa-truststore-acteste-nprd kube-api-access-4vcbp caixa-truststore-azure certificados-caixa-completo-gcb2024 caixa-truststore-azure2024v4-acteste]: timed out waiting for the condition
15m       Warning   FailedMount   pod/sigcb-backend-des-2077-bk49t   Unable to attach or mount volumes: unmounted volumes=[sigcb-backend-fgw-data-des], unattached volumes=[caixa-truststore-azure2024v4-acteste sigcb-backend-data-des sigcb-backend-fgw-data-des caixa-truststore-azure2025v1-acteste caixa-truststore-acteste-nprd kube-api-access-4vcbp caixa-truststore-azure certificados-caixa-completo-gcb2024]: timed out waiting for the condition
20s       Warning   FailedMount   pod/sigcb-backend-des-2078-ckdl8   MountVolume.SetUp failed for volume "sigcb-backend-fgw-data-des" : mount failed: exit status 32
Mounting command: mount
Mounting arguments: -t nfs nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CESTI/SIGCB_DES_FGW /var/lib/kubelet/pods/7d715e90-c9d7-4361-a7b6-d2ecc63c4c14/volumes/kubernetes.io~nfs/sigcb-backend-fgw-data-des
Output: mount.nfs: access denied by server while mounting nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CESTI/SIGCB_DES_FGW
6m19s     Warning   FailedMount   pod/sigcb-backend-des-2078-ckdl8   Unable to attach or mount volumes: unmounted volumes=[sigcb-backend-fgw-data-des], unattached volumes=[certificados-caixa-completo-gcb2024 caixa-truststore-azure2024v4-acteste sigcb-backend-data-des sigcb-backend-fgw-data-des caixa-truststore-azure2025v1-acteste caixa-truststore-acteste-nprd kube-api-access-bftvb caixa-truststore-azure]: timed out waiting for the condition
4m3s      Warning   FailedMount   pod/sigcb-backend-des-2078-ckdl8   Unable to attach or mount volumes: unmounted volumes=[sigcb-backend-fgw-data-des], unattached volumes=[sigcb-backend-fgw-data-des caixa-truststore-azure2025v1-acteste caixa-truststore-acteste-nprd kube-api-access-bftvb caixa-truststore-azure certificados-caixa-completo-gcb2024 caixa-truststore-azure2024v4-acteste sigcb-backend-data-des]: timed out waiting for the condition
107s      Warning   FailedMount   pod/sigcb-backend-des-2078-ckdl8   Unable to attach or mount volumes: unmounted volumes=[sigcb-backend-fgw-data-des], unattached volumes=[caixa-truststore-acteste-nprd kube-api-access-bftvb caixa-truststore-azure certificados-caixa-completo-gcb2024 caixa-truststore-azure2024v4-acteste sigcb-backend-data-des sigcb-backend-fgw-data-des caixa-truststore-azure2025v1-acteste]: timed out waiting for the condition
-sh-4.2$




sh-4.2$
-sh-4.2$
-sh-4.2$ oc get pv sigcb-backend-data-des -o yaml | grep -A3 "^  nfs"
  nfs:
    path: /ifs/CADSVISISD4/SERVIDORES/CESTI/SIGCB
    server: nfsctcnprd.ctc.caixa
  persistentVolumeReclaimPolicy: Retain
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc get pods -n sigcb-des -o wide
NAME                                       READY     STATUS              RESTARTS   AGE       IP            NODE                       NOMINATED NODE   READINESS GATES
sigcb-22-mensageria-pcr-des-1-deploy       0/1       Error               0          24d       25.1.41.116   ceadecldlx083.nprd.caixa   <none>           <none>
sigcb-22-mensageria-pcr-des-2-deploy       0/1       Error               0          24d       25.3.40.18    ceadecldlx084.nprd.caixa   <none>           <none>
sigcb-api-des-23-deploy                    0/1       Completed           0          42d       25.0.26.183   ceadecldlx054.nprd.caixa   <none>           <none>
sigcb-api-des-24-cdjcm                     1/1       Running             0          23d       25.3.30.178   ceadecldlx064.nprd.caixa   <none>           <none>
sigcb-api-des-24-deploy                    0/1       Completed           0          41d       25.3.40.95    ceadecldlx084.nprd.caixa   <none>           <none>
sigcb-backend-des-2074-deploy              0/1       Completed           0          166m      25.3.37.226   ceadecldlx079.nprd.caixa   <none>           <none>
sigcb-backend-des-2074-sj84j               1/1       Running             0          166m      25.0.23.204   ceadecldlx047.nprd.caixa   <none>           <none>
sigcb-backend-des-2075-deploy              0/1       Error               0          161m      25.1.44.55    ceadecldlx062.nprd.caixa   <none>           <none>
sigcb-backend-des-2076-deploy              0/1       Error               0          43m       25.2.15.73    ceadecldlx030.nprd.caixa   <none>           <none>
sigcb-backend-des-2077-deploy              0/1       Error               0          21m       25.0.32.98    ceadecldlx066.nprd.caixa   <none>           <none>
sigcb-backend-des-2078-ckdl8               0/1       ContainerCreating   0          10m       <none>        ceadecldlx053.nprd.caixa   <none>           <none>
sigcb-backend-des-2078-deploy              0/1       Error               0          10m       25.1.41.149   ceadecldlx083.nprd.caixa   <none>           <none>
sigcb-cadastro-sandbox-des-45-deploy       0/1       Completed           0          25d       25.2.18.46    ceadecldlx042.nprd.caixa   <none>           <none>
sigcb-cadastro-sandbox-des-45-qspb4        1/1       Running             0          24d       25.3.16.131   ceadecldlx039.nprd.caixa   <none>           <none>
sigcb-carteira-des-131-deploy              0/1       Completed           0          62d       25.1.27.218   ceadecldlx055.nprd.caixa   <none>           <none>
sigcb-carteira-des-132-h6ccv               1/1       Running             0          46d       25.0.34.171   ceadecldlx070.nprd.caixa   <none>           <none>
sigcb-carteira-des-132-qbx9r               1/1       Running             0          46d       25.1.26.120   ceadecldlx055.nprd.caixa   <none>           <none>
sigcb-carteira-des-132-tq2hg               1/1       Running             0          46d       25.3.8.76     ceadecldlx021.nprd.caixa   <none>           <none>
sigcb-frontend-des-1362-deploy             0/1       Completed           0          3d5h      25.3.14.13    ceadecldlx035.nprd.caixa   <none>           <none>
sigcb-frontend-des-1363-deploy             0/1       Completed           0          2d20h     25.3.42.53    ceadecldlx086.nprd.caixa   <none>           <none>
sigcb-frontend-des-1363-gsjxb              2/2       Running             0          2d20h     25.1.22.240   ceadecldlx049.nprd.caixa   <none>           <none>
sigcb-frontend-des-1363-w297p              2/2       Running             0          2d20h     25.3.25.144   ceadecldlx052.nprd.caixa   <none>           <none>
sigcb-integracao-des-267-deploy            0/1       Error               0          4d        25.2.33.244   ceadecldlx068.nprd.caixa   <none>           <none>
sigcb-integracao-des-268-4lblc             1/1       Running             0          4d        25.0.22.136   ceadecldlx047.nprd.caixa   <none>           <none>
sigcb-integracao-des-268-deploy            0/1       Completed           0          4d        25.3.31.153   ceadecldlx064.nprd.caixa   <none>           <none>
sigcb-notificacao-pagamento-des-11-tbdxg   1/1       Running             0          347d      25.1.29.189   ceadecldlx061.nprd.caixa   <none>           <none>
sigcb-pesquisa-cadastral-des-13-d67p2      1/1       Running             0          418d      25.2.29.139   ceadecldlx059.nprd.caixa   <none>           <none>
sigcb-pix-des-12-gj4kp                     1/1       Running             0          40d       25.1.10.227   ceadecldlx028.nprd.caixa   <none>           <none>
sigcb-sisng-backend-des-29-t85jp           1/1       Running             0          177m      25.0.15.123   ceadecldlx078.nprd.caixa   <none>           <none>
sigcb-sisng-frontend-des-21-deploy         0/1       Completed           0          265d      25.3.16.203   ceadecldlx039.nprd.caixa   <none>           <none>
sigcb-sisng-frontend-des-21-v8pcr          2/2       Running             0          265d      25.2.13.68    ceadecldlx031.nprd.caixa   <none>           <none>
sigcb-superapp-des-33-deploy               0/1       Completed           0          3d1h      25.0.3.199    ceadecldlx024.nprd.caixa   <none>           <none>
sigcb-superapp-des-34-deploy               0/1       Completed           0          3d1h      25.2.24.211   ceadecldlx053.nprd.caixa   <none>           <none>
sigcb-superapp-des-34-n29kj                1/1       Running             0          3d1h      25.1.13.204   ceadecldlx025.nprd.caixa   <none>           <none>
sigcb-webhooknotificacao-des-45-deploy     0/1       Completed           0          55d       25.3.26.87    ceadecldlx057.nprd.caixa   <none>           <none>
sigcb-webhooknotificacao-des-46-deploy     0/1       Completed           0          51d       25.3.7.253    ceadecldlx019.nprd.caixa   <none>           <none>
sigcb-webhooknotificacao-des-46-p6brg      1/1       Running             0          51d       25.3.7.254    ceadecldlx019.nprd.caixa   <none>           <none>
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc get events -n sigcb-des --field-selector reason=FailedMount# 1. Para onde aponta o volume que monta normalmente
error: name cannot be provided when a selector is specified
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc get pv sigcb-backend-data-des -o yaml | grep -A3 "^  nfs"
  nfs:
    path: /ifs/CADSVISISD4/SERVIDORES/CESTI/SIGCB
    server: nfsctcnprd.ctc.caixa
  persistentVolumeReclaimPolicy: Retain
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc get pods -n sigcb-des -o wide
NAME                                       READY     STATUS        RESTARTS   AGE       IP            NODE                       NOMINATED NODE   READINESS GATES
sigcb-22-mensageria-pcr-des-1-deploy       0/1       Error         0          24d       25.1.41.116   ceadecldlx083.nprd.caixa   <none>           <none>
sigcb-22-mensageria-pcr-des-2-deploy       0/1       Error         0          24d       25.3.40.18    ceadecldlx084.nprd.caixa   <none>           <none>
sigcb-api-des-23-deploy                    0/1       Completed     0          42d       25.0.26.183   ceadecldlx054.nprd.caixa   <none>           <none>
sigcb-api-des-24-cdjcm                     1/1       Running       0          23d       25.3.30.178   ceadecldlx064.nprd.caixa   <none>           <none>
sigcb-api-des-24-deploy                    0/1       Completed     0          41d       25.3.40.95    ceadecldlx084.nprd.caixa   <none>           <none>
sigcb-backend-des-2074-deploy              0/1       Completed     0          167m      25.3.37.226   ceadecldlx079.nprd.caixa   <none>           <none>
sigcb-backend-des-2074-sj84j               1/1       Running       0          167m      25.0.23.204   ceadecldlx047.nprd.caixa   <none>           <none>
sigcb-backend-des-2075-deploy              0/1       Error         0          161m      25.1.44.55    ceadecldlx062.nprd.caixa   <none>           <none>
sigcb-backend-des-2076-deploy              0/1       Error         0          44m       25.2.15.73    ceadecldlx030.nprd.caixa   <none>           <none>
sigcb-backend-des-2077-deploy              0/1       Error         0          21m       25.0.32.98    ceadecldlx066.nprd.caixa   <none>           <none>
sigcb-backend-des-2078-ckdl8               0/1       Terminating   0          10m       <none>        ceadecldlx053.nprd.caixa   <none>           <none>
sigcb-backend-des-2078-deploy              0/1       Error         0          10m       25.1.41.149   ceadecldlx083.nprd.caixa   <none>           <none>
sigcb-cadastro-sandbox-des-45-deploy       0/1       Completed     0          25d       25.2.18.46    ceadecldlx042.nprd.caixa   <none>           <none>
sigcb-cadastro-sandbox-des-45-qspb4        1/1       Running       0          24d       25.3.16.131   ceadecldlx039.nprd.caixa   <none>           <none>
sigcb-carteira-des-131-deploy              0/1       Completed     0          62d       25.1.27.218   ceadecldlx055.nprd.caixa   <none>           <none>
sigcb-carteira-des-132-h6ccv               1/1       Running       0          46d       25.0.34.171   ceadecldlx070.nprd.caixa   <none>           <none>
sigcb-carteira-des-132-qbx9r               1/1       Running       0          46d       25.1.26.120   ceadecldlx055.nprd.caixa   <none>           <none>
sigcb-carteira-des-132-tq2hg               1/1       Running       0          46d       25.3.8.76     ceadecldlx021.nprd.caixa   <none>           <none>
sigcb-frontend-des-1362-deploy             0/1       Completed     0          3d5h      25.3.14.13    ceadecldlx035.nprd.caixa   <none>           <none>
sigcb-frontend-des-1363-deploy             0/1       Completed     0          2d20h     25.3.42.53    ceadecldlx086.nprd.caixa   <none>           <none>
sigcb-frontend-des-1363-gsjxb              2/2       Running       0          2d20h     25.1.22.240   ceadecldlx049.nprd.caixa   <none>           <none>
sigcb-frontend-des-1363-w297p              2/2       Running       0          2d20h     25.3.25.144   ceadecldlx052.nprd.caixa   <none>           <none>
sigcb-integracao-des-267-deploy            0/1       Error         0          4d        25.2.33.244   ceadecldlx068.nprd.caixa   <none>           <none>
sigcb-integracao-des-268-4lblc             1/1       Running       0          4d        25.0.22.136   ceadecldlx047.nprd.caixa   <none>           <none>
sigcb-integracao-des-268-deploy            0/1       Completed     0          4d        25.3.31.153   ceadecldlx064.nprd.caixa   <none>           <none>
sigcb-notificacao-pagamento-des-11-tbdxg   1/1       Running       0          347d      25.1.29.189   ceadecldlx061.nprd.caixa   <none>           <none>
sigcb-pesquisa-cadastral-des-13-d67p2      1/1       Running       0          418d      25.2.29.139   ceadecldlx059.nprd.caixa   <none>           <none>
sigcb-pix-des-12-gj4kp                     1/1       Running       0          40d       25.1.10.227   ceadecldlx028.nprd.caixa   <none>           <none>
sigcb-sisng-backend-des-29-t85jp           1/1       Running       0          178m      25.0.15.123   ceadecldlx078.nprd.caixa   <none>           <none>
sigcb-sisng-frontend-des-21-deploy         0/1       Completed     0          265d      25.3.16.203   ceadecldlx039.nprd.caixa   <none>           <none>
sigcb-sisng-frontend-des-21-v8pcr          2/2       Running       0          265d      25.2.13.68    ceadecldlx031.nprd.caixa   <none>           <none>
sigcb-superapp-des-33-deploy               0/1       Completed     0          3d1h      25.0.3.199    ceadecldlx024.nprd.caixa   <none>           <none>
sigcb-superapp-des-34-deploy               0/1       Completed     0          3d1h      25.2.24.211   ceadecldlx053.nprd.caixa   <none>           <none>
sigcb-superapp-des-34-n29kj                1/1       Running       0          3d1h      25.1.13.204   ceadecldlx025.nprd.caixa   <none>           <none>
sigcb-webhooknotificacao-des-45-deploy     0/1       Completed     0          55d       25.3.26.87    ceadecldlx057.nprd.caixa   <none>           <none>
sigcb-webhooknotificacao-des-46-deploy     0/1       Completed     0          51d       25.3.7.253    ceadecldlx019.nprd.caixa   <none>           <none>
sigcb-webhooknotificacao-des-46-p6brg      1/1       Running       0          51d       25.3.7.254    ceadecldlx019.nprd.caixa   <none>           <none>
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc get events -n sigcb-des --field-selector reason=FailedMount
LAST SEEN   TYPE      REASON        OBJECT                             MESSAGE
178m        Warning   FailedMount   pod/sigcb-backend-des-2072-cxhpd   MountVolume.SetUp failed for volume "sigcb-backend-data-des" : mount failed: exit status 32
Mounting command: mount
Mounting arguments: -t nfs nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CESTI/SIGCB /var/lib/kubelet/pods/0853925c-503e-41e6-9ffb-1afeb705de9d/volumes/kubernetes.io~nfs/sigcb-backend-data-des
Output: mount.nfs: access denied by server while mounting nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CESTI/SIGCB
177m      Warning   FailedMount   pod/sigcb-backend-des-2072-cxhpd   Unable to attach or mount volumes: unmounted volumes=[sigcb-backend-data-des], unattached volumes=[kube-api-access-jg92z caixa-truststore-azure certificados-caixa-completo-gcb2024 caixa-truststore-azure2024v4-acteste sigcb-backend-data-des sigcb-backend-fgw-data-des caixa-truststore-azure2025v1-acteste caixa-truststore-acteste-nprd]: timed out waiting for the condition
171m      Warning   FailedMount   pod/sigcb-backend-des-2073-r2lsq   Unable to attach or mount volumes: unmounted volumes=[sigcb-backend-fgw-data-des sigcb-backend-data-des], unattached volumes=[sigcb-backend-fgw-data-des caixa-truststore-azure2025v1-acteste caixa-truststore-acteste-nprd kube-api-access-7rnsq caixa-truststore-azure certificados-caixa-completo-gcb2024 caixa-truststore-azure2024v4-acteste sigcb-backend-data-des]: timed out waiting for the condition
166m      Warning   FailedMount   pod/sigcb-backend-des-2073-r2lsq   MountVolume.SetUp failed for volume "sigcb-backend-data-des" : mount failed: exit status 32
Mounting command: mount
Mounting arguments: -t nfs nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CESTI/SIGCB /var/lib/kubelet/pods/878f3494-79e8-48de-8c09-3d390a74412a/volumes/kubernetes.io~nfs/sigcb-backend-data-des
Output: mount.nfs: Connection timed out
166m      Warning   FailedMount   pod/sigcb-backend-des-2073-r2lsq   MountVolume.SetUp failed for volume "sigcb-backend-fgw-data-des" : mount failed: exit status 32
Mounting command: mount
Mounting arguments: -t nfs nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CESTI/SIGCB_DES_FGW /var/lib/kubelet/pods/878f3494-79e8-48de-8c09-3d390a74412a/volumes/kubernetes.io~nfs/sigcb-backend-fgw-data-des
Output: mount.nfs: Connection timed out
169m      Warning   FailedMount   pod/sigcb-backend-des-2073-r2lsq   Unable to attach or mount volumes: unmounted volumes=[sigcb-backend-data-des sigcb-backend-fgw-data-des], unattached volumes=[caixa-truststore-azure certificados-caixa-completo-gcb2024 caixa-truststore-azure2024v4-acteste sigcb-backend-data-des sigcb-backend-fgw-data-des caixa-truststore-azure2025v1-acteste caixa-truststore-acteste-nprd kube-api-access-7rnsq]: timed out waiting for the condition
166m      Warning   FailedMount   pod/sigcb-backend-des-2073-r2lsq   Unable to attach or mount volumes: unmounted volumes=[sigcb-backend-data-des sigcb-backend-fgw-data-des], unattached volumes=[kube-api-access-7rnsq caixa-truststore-azure certificados-caixa-completo-gcb2024 caixa-truststore-azure2024v4-acteste sigcb-backend-data-des sigcb-backend-fgw-data-des caixa-truststore-azure2025v1-acteste caixa-truststore-acteste-nprd]: timed out waiting for the condition
151m      Warning   FailedMount   pod/sigcb-backend-des-2075-tqhjw   MountVolume.SetUp failed for volume "sigcb-backend-fgw-data-des" : mount failed: exit status 32
Mounting command: mount
Mounting arguments: -t nfs nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CESTI/SIGCB_DES_FGW /var/lib/kubelet/pods/fd1bfdd6-c35e-4aa9-a0c3-9b1f551ab3f4/volumes/kubernetes.io~nfs/sigcb-backend-fgw-data-des
Output: mount.nfs: access denied by server while mounting nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CESTI/SIGCB_DES_FGW
159m      Warning   FailedMount   pod/sigcb-backend-des-2075-tqhjw   Unable to attach or mount volumes: unmounted volumes=[sigcb-backend-fgw-data-des], unattached volumes=[kube-api-access-vmlcd caixa-truststore-azure certificados-caixa-completo-gcb2024 caixa-truststore-azure2024v4-acteste sigcb-backend-data-des sigcb-backend-fgw-data-des caixa-truststore-azure2025v1-acteste caixa-truststore-acteste-nprd]: timed out waiting for the condition
157m      Warning   FailedMount   pod/sigcb-backend-des-2075-tqhjw   Unable to attach or mount volumes: unmounted volumes=[sigcb-backend-fgw-data-des], unattached volumes=[sigcb-backend-fgw-data-des caixa-truststore-azure2025v1-acteste caixa-truststore-acteste-nprd kube-api-access-vmlcd caixa-truststore-azure certificados-caixa-completo-gcb2024 caixa-truststore-azure2024v4-acteste sigcb-backend-data-des]: timed out waiting for the condition
152m      Warning   FailedMount   pod/sigcb-backend-des-2075-tqhjw   Unable to attach or mount volumes: unmounted volumes=[sigcb-backend-fgw-data-des], unattached volumes=[caixa-truststore-azure2024v4-acteste sigcb-backend-data-des sigcb-backend-fgw-data-des caixa-truststore-azure2025v1-acteste caixa-truststore-acteste-nprd kube-api-access-vmlcd caixa-truststore-azure certificados-caixa-completo-gcb2024]: timed out waiting for the condition
150m      Warning   FailedMount   pod/sigcb-backend-des-2075-tqhjw   Unable to attach or mount volumes: unmounted volumes=[sigcb-backend-fgw-data-des], unattached volumes=[caixa-truststore-azure certificados-caixa-completo-gcb2024 caixa-truststore-azure2024v4-acteste sigcb-backend-data-des sigcb-backend-fgw-data-des caixa-truststore-azure2025v1-acteste caixa-truststore-acteste-nprd kube-api-access-vmlcd]: timed out waiting for the condition
33m       Warning   FailedMount   pod/sigcb-backend-des-2076-sxsq2   MountVolume.SetUp failed for volume "sigcb-backend-fgw-data-des" : mount failed: exit status 32
Mounting command: mount
Mounting arguments: -t nfs nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CESTI/SIGCB_DES_FGW /var/lib/kubelet/pods/1ac3e6e1-9b37-41ee-b227-757b6beca79d/volumes/kubernetes.io~nfs/sigcb-backend-fgw-data-des
Output: mount.nfs: access denied by server while mounting nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CESTI/SIGCB_DES_FGW
37m       Warning   FailedMount   pod/sigcb-backend-des-2076-sxsq2   Unable to attach or mount volumes: unmounted volumes=[sigcb-backend-fgw-data-des], unattached volumes=[sigcb-backend-fgw-data-des caixa-truststore-azure2025v1-acteste caixa-truststore-acteste-nprd kube-api-access-4229m caixa-truststore-azure certificados-caixa-completo-gcb2024 caixa-truststore-azure2024v4-acteste sigcb-backend-data-des]: timed out waiting for the condition
32m       Warning   FailedMount   pod/sigcb-backend-des-2076-sxsq2   Unable to attach or mount volumes: unmounted volumes=[sigcb-backend-fgw-data-des], unattached volumes=[kube-api-access-4229m caixa-truststore-azure certificados-caixa-completo-gcb2024 caixa-truststore-azure2024v4-acteste sigcb-backend-data-des sigcb-backend-fgw-data-des caixa-truststore-azure2025v1-acteste caixa-truststore-acteste-nprd]: timed out waiting for the condition
35m       Warning   FailedMount   pod/sigcb-backend-des-2076-sxsq2   Unable to attach or mount volumes: unmounted volumes=[sigcb-backend-fgw-data-des], unattached volumes=[caixa-truststore-azure2024v4-acteste sigcb-backend-data-des sigcb-backend-fgw-data-des caixa-truststore-azure2025v1-acteste caixa-truststore-acteste-nprd kube-api-access-4229m caixa-truststore-azure certificados-caixa-completo-gcb2024]: timed out waiting for the condition
11m       Warning   FailedMount   pod/sigcb-backend-des-2077-bk49t   MountVolume.SetUp failed for volume "sigcb-backend-fgw-data-des" : mount failed: exit status 32
Mounting command: mount
Mounting arguments: -t nfs nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CESTI/SIGCB_DES_FGW /var/lib/kubelet/pods/f922daf2-4807-4862-b787-882462493912/volumes/kubernetes.io~nfs/sigcb-backend-fgw-data-des
Output: mount.nfs: access denied by server while mounting nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CESTI/SIGCB_DES_FGW
19m       Warning   FailedMount   pod/sigcb-backend-des-2077-bk49t   Unable to attach or mount volumes: unmounted volumes=[sigcb-backend-fgw-data-des], unattached volumes=[caixa-truststore-azure certificados-caixa-completo-gcb2024 caixa-truststore-azure2024v4-acteste sigcb-backend-data-des sigcb-backend-fgw-data-des caixa-truststore-azure2025v1-acteste caixa-truststore-acteste-nprd kube-api-access-4vcbp]: timed out waiting for the condition
10m       Warning   FailedMount   pod/sigcb-backend-des-2077-bk49t   Unable to attach or mount volumes: unmounted volumes=[sigcb-backend-fgw-data-des], unattached volumes=[sigcb-backend-data-des sigcb-backend-fgw-data-des caixa-truststore-azure2025v1-acteste caixa-truststore-acteste-nprd kube-api-access-4vcbp caixa-truststore-azure certificados-caixa-completo-gcb2024 caixa-truststore-azure2024v4-acteste]: timed out waiting for the condition
15m       Warning   FailedMount   pod/sigcb-backend-des-2077-bk49t   Unable to attach or mount volumes: unmounted volumes=[sigcb-backend-fgw-data-des], unattached volumes=[caixa-truststore-azure2024v4-acteste sigcb-backend-data-des sigcb-backend-fgw-data-des caixa-truststore-azure2025v1-acteste caixa-truststore-acteste-nprd kube-api-access-4vcbp caixa-truststore-azure certificados-caixa-completo-gcb2024]: timed out waiting for the condition
20s       Warning   FailedMount   pod/sigcb-backend-des-2078-ckdl8   MountVolume.SetUp failed for volume "sigcb-backend-fgw-data-des" : mount failed: exit status 32
Mounting command: mount
Mounting arguments: -t nfs nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CESTI/SIGCB_DES_FGW /var/lib/kubelet/pods/7d715e90-c9d7-4361-a7b6-d2ecc63c4c14/volumes/kubernetes.io~nfs/sigcb-backend-fgw-data-des
Output: mount.nfs: access denied by server while mounting nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CESTI/SIGCB_DES_FGW
6m19s     Warning   FailedMount   pod/sigcb-backend-des-2078-ckdl8   Unable to attach or mount volumes: unmounted volumes=[sigcb-backend-fgw-data-des], unattached volumes=[certificados-caixa-completo-gcb2024 caixa-truststore-azure2024v4-acteste sigcb-backend-data-des sigcb-backend-fgw-data-des caixa-truststore-azure2025v1-acteste caixa-truststore-acteste-nprd kube-api-access-bftvb caixa-truststore-azure]: timed out waiting for the condition
4m3s      Warning   FailedMount   pod/sigcb-backend-des-2078-ckdl8   Unable to attach or mount volumes: unmounted volumes=[sigcb-backend-fgw-data-des], unattached volumes=[sigcb-backend-fgw-data-des caixa-truststore-azure2025v1-acteste caixa-truststore-acteste-nprd kube-api-access-bftvb caixa-truststore-azure certificados-caixa-completo-gcb2024 caixa-truststore-azure2024v4-acteste sigcb-backend-data-des]: timed out waiting for the condition
107s      Warning   FailedMount   pod/sigcb-backend-des-2078-ckdl8   Unable to attach or mount volumes: unmounted volumes=[sigcb-backend-fgw-data-des], unattached volumes=[caixa-truststore-acteste-nprd kube-api-access-bftvb caixa-truststore-azure certificados-caixa-completo-gcb2024 caixa-truststore-azure2024v4-acteste sigcb-backend-data-des sigcb-backend-fgw-data-des caixa-truststore-azure2025v1-acteste]: timed out waiting for the condition
-sh-4.2$



<img width="1823" height="923" alt="image" src="https://github.com/user-attachments/assets/1f426efa-4ea8-4d04-a002-5cdce85f8545" />
