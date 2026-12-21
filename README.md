mkdir -p /mnt/teste_siopi
mount -t nfs nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CETAD/SIOPI /mnt/teste_siopi && ls /mnt/teste_siopi | head
umount /mnt/teste_siopi
