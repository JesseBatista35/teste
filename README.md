# 1. o nome resolve aqui e no nó?
getent hosts h6005v020.ad.caixa ; nslookup h6005v020.ad.caixa
oc debug node/cadnpcldlx1180 -- chroot /host sh -c 'cat /etc/resolv.conf; getent hosts h6005v020.ad.caixa'

# 2. outros PVs dependem do mesmo servidor? (estão em risco no próximo restart)
oc get pv -o custom-columns=NAME:.metadata.name,SERVER:.spec.nfs.server,PATH:.spec.nfs.path | grep -i h6005

# 3. tentar achar o IP (algum nó ainda com mount antigo, ou outro domínio)
nslookup h6005v020
nslookup h6005v020.corp.caixa.gov.br
