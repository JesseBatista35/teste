oc get pod sitch-jsf-backend-des-131-989nk -n sitch-des -o wide   # pega o NODE

oc debug node/<NODE>
chroot /host
getent hosts nprdnfs01.ad.caixa                 # IP do servidor
ip route get <IP_do_nprdnfs01>                  # mostra o "src": é o IP que o storage vai ver
ip -4 a | grep -E "10\.188|192\.168"

mkdir -p /tmp/teste_sitch
mount -t nfs -o nfsvers=3 nprdnfs01.ad.caixa:/fs_sitch /tmp/teste_sitch && \
  ls -la /tmp/teste_sitch && \
  touch /tmp/teste_sitch/teste_esteira && ls -ln /tmp/teste_sitch && rm -f /tmp/teste_sitch/teste_esteira
umount /tmp/teste_sitch; rmdir /tmp/teste_sitch
exit; exit
