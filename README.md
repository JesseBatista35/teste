-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc get pvc -n sigcb-des
NAME                         STATUS    VOLUME                       CAPACITY   ACCESS MODES   STORAGECLASS      AGE
sigcb-backend-data-des       Bound     sigcb-backend-data-des       10Gi       RWX                              641d
sigcb-backend-fgw-data-des   Bound     sigcb-backend-fgw-data-des   5Gi        RWX            rook-ceph-block   282d
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc get pv <pv-do-fgw> -o yaml | grep -A3 nfs
-sh: pv-do-fgw: Arquivo ou diretório não encontrado
-sh-4.2$ oc get pv sigcb-backend-fgw-data-des -o yaml | grep -A3 nfs
        f:nfs:
          .: {}
          f:path: {}
          f:server: {}
--
  nfs:
    path: /ifs/CADSVISISD4/SERVIDORES/CESTI/SIGCB_DES_FGW
    server: nfsctcnprd.ctc.caixa
  persistentVolumeReclaimPolicy: Retain
  volumeMode: Filesystem
status:
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc debug node/ceadecldlx053.nprd.caixa
error: cannot debug ceadecldlx053.nprd.caixa: unable to extract pod template from type *v1.Node
-sh-4.2$
-sh-4.2$
-sh-4.2$ chroot /host
chroot: não foi possível mudar o diretório raiz para /host: Arquivo ou diretório não encontrado
-sh-4.2$ showmount -e nfsctcnprd.ctc.caixa | grep -i sigcb
^C

^C

^C


^C
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ mkdir -p /tmp/t && mount -t nfs nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CESTI/SIGCB_DES_FGW /tmp/t; umount /tmp/t
mount: only root can use "--types" option
umount: /tmp/t: umount failed: Operação não permitida
-sh-4.2$
