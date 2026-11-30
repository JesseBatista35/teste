
-sh-4.2$
-sh-4.2$ oc get events -n sigcb-des --field-selector reason=FailedMount \
>  -o custom-columns=POD:.involvedObject.name,NODE:.source.host,MSG:.message | cut -c1-220
POD                            NODE                       MSG
sigcb-backend-des-2072-cxhpd   ceadecldlx076.nprd.caixa   Unable to attach or mount volumes: unmounted volumes=[sigcb-backend-data-des], unattached volumes=[kube-api-access-jg92z caixa-truststore-azure certificados-caixa
sigcb-backend-des-2073-r2lsq   ceadecldlx083.nprd.caixa   Unable to attach or mount volumes: unmounted volumes=[sigcb-backend-fgw-data-des sigcb-backend-data-des], unattached volumes=[sigcb-backend-fgw-data-des caixa-tru
sigcb-backend-des-2073-r2lsq   ceadecldlx083.nprd.caixa   MountVolume.SetUp failed for volume "sigcb-backend-data-des" : mount failed: exit status 32
Mounting command: mount
Mounting arguments: -t nfs nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CESTI/SIGCB /var/lib/kubelet/pods/878f3494-79e8-48de-8c09-3d390a74412a/volumes/kubernetes.io~nfs/sigcb-backend-data-des
Output: mount.nfs: Connection timed out

sigcb-backend-des-2073-r2lsq   ceadecldlx083.nprd.caixa   MountVolume.SetUp failed for volume "sigcb-backend-fgw-data-des" : mount failed: exit status 32
Mounting command: mount
Mounting arguments: -t nfs nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CESTI/SIGCB_DES_FGW /var/lib/kubelet/pods/878f3494-79e8-48de-8c09-3d390a74412a/volumes/kubernetes.io~nfs/sigcb-backend-fgw-data-des
Output: mount.nfs: Connection timed out

sigcb-backend-des-2073-r2lsq   ceadecldlx083.nprd.caixa   Unable to attach or mount volumes: unmounted volumes=[sigcb-backend-data-des sigcb-backend-fgw-data-des], unattached volumes=[caixa-truststore-azure certificados-
sigcb-backend-des-2073-r2lsq   ceadecldlx083.nprd.caixa   Unable to attach or mount volumes: unmounted volumes=[sigcb-backend-data-des sigcb-backend-fgw-data-des], unattached volumes=[kube-api-access-7rnsq caixa-truststo
sigcb-backend-des-2075-tqhjw   ceadecldlx084.nprd.caixa   MountVolume.SetUp failed for volume "sigcb-backend-fgw-data-des" : mount failed: exit status 32
Mounting command: mount
Mounting arguments: -t nfs nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CESTI/SIGCB_DES_FGW /var/lib/kubelet/pods/fd1bfdd6-c35e-4aa9-a0c3-9b1f551ab3f4/volumes/kubernetes.io~nfs/sigcb-backend-fgw-data-des
Output: mount.nfs: access denied by server while mounting nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CESTI/SIGCB_DES_FGW

sigcb-backend-des-2075-tqhjw   ceadecldlx084.nprd.caixa   Unable to attach or mount volumes: unmounted volumes=[sigcb-backend-fgw-data-des], unattached volumes=[kube-api-access-vmlcd caixa-truststore-azure certificados-c
sigcb-backend-des-2075-tqhjw   ceadecldlx084.nprd.caixa   Unable to attach or mount volumes: unmounted volumes=[sigcb-backend-fgw-data-des], unattached volumes=[sigcb-backend-fgw-data-des caixa-truststore-azure2025v1-act
sigcb-backend-des-2075-tqhjw   ceadecldlx084.nprd.caixa   Unable to attach or mount volumes: unmounted volumes=[sigcb-backend-fgw-data-des], unattached volumes=[caixa-truststore-azure2024v4-acteste sigcb-backend-data-des
sigcb-backend-des-2075-tqhjw   ceadecldlx084.nprd.caixa   Unable to attach or mount volumes: unmounted volumes=[sigcb-backend-fgw-data-des], unattached volumes=[caixa-truststore-azure certificados-caixa-completo-gcb2024
sigcb-backend-des-2076-sxsq2   ceadecldlx053.nprd.caixa   MountVolume.SetUp failed for volume "sigcb-backend-fgw-data-des" : mount failed: exit status 32
Mounting command: mount
Mounting arguments: -t nfs nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CESTI/SIGCB_DES_FGW /var/lib/kubelet/pods/1ac3e6e1-9b37-41ee-b227-757b6beca79d/volumes/kubernetes.io~nfs/sigcb-backend-fgw-data-des
Output: mount.nfs: access denied by server while mounting nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CESTI/SIGCB_DES_FGW

sigcb-backend-des-2076-sxsq2   ceadecldlx053.nprd.caixa   Unable to attach or mount volumes: unmounted volumes=[sigcb-backend-fgw-data-des], unattached volumes=[sigcb-backend-fgw-data-des caixa-truststore-azure2025v1-act
sigcb-backend-des-2076-sxsq2   ceadecldlx053.nprd.caixa   Unable to attach or mount volumes: unmounted volumes=[sigcb-backend-fgw-data-des], unattached volumes=[kube-api-access-4229m caixa-truststore-azure certificados-c
sigcb-backend-des-2076-sxsq2   ceadecldlx053.nprd.caixa   Unable to attach or mount volumes: unmounted volumes=[sigcb-backend-fgw-data-des], unattached volumes=[caixa-truststore-azure2024v4-acteste sigcb-backend-data-des
sigcb-backend-des-2077-bk49t   ceadecldlx053.nprd.caixa   MountVolume.SetUp failed for volume "sigcb-backend-fgw-data-des" : mount failed: exit status 32
Mounting command: mount
Mounting arguments: -t nfs nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CESTI/SIGCB_DES_FGW /var/lib/kubelet/pods/f922daf2-4807-4862-b787-882462493912/volumes/kubernetes.io~nfs/sigcb-backend-fgw-data-des
Output: mount.nfs: access denied by server while mounting nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CESTI/SIGCB_DES_FGW

sigcb-backend-des-2077-bk49t   ceadecldlx053.nprd.caixa   Unable to attach or mount volumes: unmounted volumes=[sigcb-backend-fgw-data-des], unattached volumes=[caixa-truststore-azure certificados-caixa-completo-gcb2024
sigcb-backend-des-2077-bk49t   ceadecldlx053.nprd.caixa   Unable to attach or mount volumes: unmounted volumes=[sigcb-backend-fgw-data-des], unattached volumes=[sigcb-backend-data-des sigcb-backend-fgw-data-des caixa-tru
sigcb-backend-des-2077-bk49t   ceadecldlx053.nprd.caixa   Unable to attach or mount volumes: unmounted volumes=[sigcb-backend-fgw-data-des], unattached volumes=[caixa-truststore-azure2024v4-acteste sigcb-backend-data-des
sigcb-backend-des-2078-ckdl8   ceadecldlx053.nprd.caixa   MountVolume.SetUp failed for volume "sigcb-backend-fgw-data-des" : mount failed: exit status 32
Mounting command: mount
Mounting arguments: -t nfs nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CESTI/SIGCB_DES_FGW /var/lib/kubelet/pods/7d715e90-c9d7-4361-a7b6-d2ecc63c4c14/volumes/kubernetes.io~nfs/sigcb-backend-fgw-data-des
Output: mount.nfs: access denied by server while mounting nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CESTI/SIGCB_DES_FGW

sigcb-backend-des-2078-ckdl8   ceadecldlx053.nprd.caixa   Unable to attach or mount volumes: unmounted volumes=[sigcb-backend-fgw-data-des], unattached volumes=[certificados-caixa-completo-gcb2024 caixa-truststore-azure2
sigcb-backend-des-2078-ckdl8   ceadecldlx053.nprd.caixa   Unable to attach or mount volumes: unmounted volumes=[sigcb-backend-fgw-data-des], unattached volumes=[sigcb-backend-fgw-data-des caixa-truststore-azure2025v1-act
sigcb-backend-des-2078-ckdl8   ceadecldlx053.nprd.caixa   Unable to attach or mount volumes: unmounted volumes=[sigcb-backend-fgw-data-des], unattached volumes=[caixa-truststore-acteste-nprd kube-api-access-bftvb caixa-t
sigcb-backend-des-2078-ckdl8   ceadecldlx053.nprd.caixa   Unable to attach or mount volumes: unmounted volumes=[sigcb-backend-fgw-data-des], unattached volumes=[sigcb-backend-data-des sigcb-backend-fgw-data-des caixa-tru
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc get nodes -o wide | grep -E "ceadecldlx(047|053)"
ceadecldlx047.nprd.caixa   Ready                      worker       3y11d     v1.25.8+27e744f   10.116.208.67    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
ceadecldlx053.nprd.caixa   Ready                      worker       2y141d    v1.25.8+27e744f   10.116.208.73    <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ for i in 1 2 3 4 5 6; do nslookup nfsctcnprd.ctc.caixa | grep -A1 Name | grep Address; done
Address: 192.168.224.104
Address: 192.168.224.104
Address: 192.168.224.104
Address: 192.168.224.104
Address: 192.168.224.104
Address: 192.168.224.104
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
