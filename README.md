
-sh-4.2$
-sh-4.2$ oc get pod sitch-jsf-backend-des-131-989nk -n sitch-des -o wide   # pega o NODE
NAME                              READY     STATUS    RESTARTS      AGE       IP          NODE                       NOMINATED NODE   READINESS GATES
sitch-jsf-backend-des-131-989nk   1/1       Running   1 (39d ago)   39d       25.3.9.87   ceadecldlx021.nprd.caixa   <none>           <none>
-sh-4.2$
-sh-4.2$ oc debug node/<NODE>
-sh: erro de sintaxe próximo do `token' não esperado `newline'
-sh-4.2$ chroot /host
chroot: não foi possível mudar o diretório raiz para /host: Arquivo ou diretório não encontrado
-sh-4.2$ getent hosts nprdnfs01.ad.caixa                 # IP do servidor
10.188.5.88     nprdnfs01.ad.caixa
-sh-4.2$ ip route get <IP_do_nprdnfs01>                  # mostra o "src": é o IP que o storage vai ver
-sh: erro de sintaxe próximo do `token' não esperado `newline'
-sh-4.2$ ip -4 a | grep -E "10\.188|192\.168"
-sh-4.2$
-sh-4.2$ mkdir -p /tmp/teste_sitch
-sh-4.2$ mount -t nfs -o nfsvers=3 nprdnfs01.ad.caixa:/fs_sitch /tmp/teste_sitch && \
>   ls -la /tmp/teste_sitch && \
>   touch /tmp/teste_sitch/teste_esteira && ls -ln /tmp/teste_sitch && rm -f /tmp/teste_sitch/teste_esteira
mount: only root can use "--options" option
-sh-4.2$ umount /tmp/teste_sitch; rmdir /tmp/teste_sitch
umount: /tmp/teste_sitch: umount failed: Operação não permitida
-sh-4.2$ exit; exit
logout
Connection to 10.122.155.62 closed.
[p585600@cadsvitrlx100 ~]$
[p585600@cadsvitrlx100 ~]$
[p585600@cadsvitrlx100 ~]$
[p585600@cadsvitrlx100 ~]$
