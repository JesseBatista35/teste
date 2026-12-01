O Grafana ainda funciona porque montou antes do registro sumir. Com isso o diagnóstico está completo.

1. Validar que o IP serve o export do registry

Como é NFS 4.1, o showmount pode não responder. O teste mais confiável é montar o export num nó:

bash
nslookup 10.122.39.140     # reverso: pode revelar se o servidor foi renomeado

oc debug node/cadnpcldlx171 -- chroot /host sh -c 'mkdir -p /tmp/t && mount -t nfs -o vers=4.1 10.122.39.140:/FS_REGISTRYCENTRALIZADO /tmp/t && ls /tmp/t | head && umount /tmp/t'

Se listar o conteúdo (normalmente a pasta docker), o storage está ok e o problema é só o DNS.

2. Correção definitiva: DNS

Peça ao time de DNS/AD para recriar o registro A h6005v020.ad.caixa → 10.122.39.140. Passe também a lista dos 4 PVs afetados, incluindo os de produção (ansible-producao, automacoes-producao, grafanaprdonline). Assim que o nome resolver, apague o pod do registry para ele montar de novo:

bash
oc delete pod -n openshift-image-registry -l docker-registry=default
