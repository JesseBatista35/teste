1. Validar a rede de backup

bash
hostname -f
ip -br a
ip route get $(getent hosts hypernprd12.ad.caixa | awk '{print $1; exit}')
timeout 5 bash -c '</dev/tcp/hypernprd12.ad.caixa/2049' && echo OK || echo FALHOU
showmount -e hypernprd12.ad.caixa | grep sigov

A rota precisa sair pela interface de backup (normalmente a ens224), com origem .233 ou .245.

Se falhar, compare com o caso do SICCV-batch, que usa o mesmo hypernprd12. Lá foi preciso:

máscara /16 na ens224;
port group tn-BACKUP|BACKUP-NPRD-ap|BACKUP-NPRD-ep no vCenter, no lugar do VL3697.

2. Montar

Antes, veja se /sigov já existe com conteúdo, pois a montagem o esconderia:

bash
ls -la /sigov; grep sigov /etc/fstab

Se estiver livre:

bash
mkdir -p /sigov
cp -p /etc/fstab /etc/fstab.bkp_$(date +%F)
echo 'hypernprd12.ad.caixa:/fs_sigov /sigov nfs defaults,_netdev 0 0' >> /etc/fstab
mount /sigov

3. Permissão e teste

Usei jboss como no SIEXC. Confirme se o batch roda com esse usuário:

bash
chown jboss:jboss /sigov && chmod 770 /sigov
df -hT /sigov
sudo -u jboss sh -c 'touch /sigov/teste && ls -l /sigov/teste && rm /sigov/teste'
access denied: o IP de origem não é um dos liberados.
Dono aparece como nobody: desmonte e use vers=3 nas opções do fstab.

4. Persistir na esteira

No grupo de variáveis do sigov-batch DES, inclua as variáveis NFS. Use o grupo SICCV-batch-tqs como modelo (NFS_*_VM), com o endpoint hypernprd12.ad.caixa:/fs_sigov e o ponto de montagem /sigov.
Se precisar trocar o port group, inclua também as variáveis dele na release, no escopo EC DES. Sem isso, o Terraform reverte a troca.
Rode a release e confira se /sigov continua montado.

Me mande a saída do passo 1 que eu confirmo o IP e a rota antes de você montar.
