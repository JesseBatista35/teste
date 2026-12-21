getent hosts nfsctcnprd.ctc.caixa          # qual IP o nome resolve
ip -br a                                   # ens224 existe? tem IP na 192.168.224.0/19?
ip route get <IP_do_nfsctcnprd>            # sai pela ens224 ou pela rede de serviço?
timeout 5 bash -c '</dev/tcp/nfsctcnprd.ctc.caixa/2049' && echo OK || echo FALHA
