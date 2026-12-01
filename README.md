
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc whoami --show-server
https://api.nprd.caixa:6443
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc debug node/ceadecldlx021.nprd.caixa -- chroot /host bash -c '
> echo "== rota até o nprdnfs01 =="; ip route get 10.188.5.88
> echo "== IPs do nó =="; ip -4 -o a | awk "{print \$2, \$4}"
> echo "== showmount =="; showmount -e nprdnfs01.ad.caixa 2>&1 | grep -i -E "sitch|Export|denied|error"
> echo "== teste de mount =="
> mkdir -p /tmp/teste_sitch
> if mount -t nfs -o nfsvers=3 nprdnfs01.ad.caixa:/fs_sitch /tmp/teste_sitch; then
>   ls -lan /tmp/teste_sitch
>   touch /tmp/teste_sitch/teste_esteira && echo "ESCRITA OK" && rm -f /tmp/teste_sitch/teste_esteira
>   umount /tmp/teste_sitch
> fi
> rmdir /tmp/teste_sitch
> '
error: cannot debug ceadecldlx021.nprd.caixa: unable to extract pod template from type *v1.Node
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
