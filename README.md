# 1. Comparar os dois PVs (data x fgw): server, path, quem criou
oc get pvc -n sigcb-des
oc get pv <pv-do-fgw> -o yaml | grep -A3 nfs
oc get pv <pv-do-data> -o yaml | grep -A3 nfs

# 2. Ver o que o Isilon exporta e para quem, a partir do próprio worker
oc debug node/ceadecldlx053.nprd.caixa
chroot /host
showmount -e nfsctcnprd.ctc.caixa | grep -i sigcb

# 3. Testar o mount na mão (confirma se é o IP do nó)
mkdir -p /tmp/t && mount -t nfs nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CESTI/SIGCB_DES_FGW /tmp/t; umount /tmp/t
