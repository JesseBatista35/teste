Assunto: Falha na montagem de NFS (nfsctcnprd.ctc.caixa / CADSVISISD4) nos workers do OKD4 NPRD – DES e TQS

Prezados,

Desde aproximadamente 12h30 de hoje (30/11/2026), os workers do cluster OKD4 NPRD estão falhando ao montar volumes NFS do servidor nfsctcnprd.ctc.caixa (resolve para 192.168.224.104), exports em /ifs/CADSVISISD4/SERVIDORES/....

O erro varia conforme o worker e o export:

mount.nfs: access denied by server
mount.nfs: Connection timed out
mount.nfs: No route to host

Exemplos:

/ifs/CADSVISISD4/SERVIDORES/CESTI/SIGCB_DES_FGW: negado no worker ceadecldlx053 (10.116.208.73); monta normalmente no ceadecldlx047 (10.116.208.67)
/ifs/CADSVISISD4/SERVIDORES/CESTI/SIGCB: negado no ceadecldlx076; timeout no ceadecldlx083
/ifs/CADSVISISD4/SERVIDORES/CESTI/SIGFA_DES_FGW: access denied
Volumes dos namespaces sicow-des e sigpf-tqs: No route to host

Namespaces afetados (DES e TQS): sigcb, sicow, sigfa, sigpf, siapf, siapo, sidro, siipc, siptn, sired, sirft, sirmc, sismn, sivgl e sample. Os volumes já existiam e funcionavam; não houve alteração nos PVs.

Solicitamos:

Verificar a saúde do cluster Isilon CADSVISISD4 e do pool SmartConnect / IP 192.168.224.104
Verificar se houve alteração de exports, clients ou access zone, e garantir a liberação de todos os workers do OKD4 NPRD
Caso o lado do storage esteja normal, apoiar o encaminhamento à equipe de Redes, já que também ocorre No route to host

Fico à disposição para testes.

Jessé Batista – CESTI / Esteiras DevOps DES/TQS
