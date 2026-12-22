Situação: Resolvido.

A release SIIFX-batch-1251, stage EC DES (VMs caddeapllx1214 e caddeapllx2798), foi executada com sucesso em 22/12/2026 às 11:17. Todas as etapas concluíram sem erro, incluindo Configura Control-M (montagem dos NFS e configuração do Control-M), Arquivos de Configuração e Deploy Pacote.

Causa raiz:
O cluster Isilon nfsctcnprd.ctc.caixa (zona CADSVISISD4) perdeu a integração com o domínio corp.caixa.gov.br. Com isso, a API do Isilon passou a recusar a conta de serviço da esteira (s736651) com 401 – "Username or password is incorrect", e a esteira-jboss-vm-v2 não conseguia consultar os exports para montar os NFS. A falha ocorria desde 18/12. A conta e a credencial estavam corretas no AD e na esteira.

Solução:
O time de Storage (Júlio Cezar Peres Teixeira) fez a reinserção do Isilon no domínio. Depois disso, a release foi reexecutada e os NFS abaixo foram montados normalmente:

/ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH → /SIIFX
/ifs/CADSVISISD4/SERVIDORES/CEPTISP/SIISF → /SIIFX_SIISF
/ifs/CADSVISISD4/SERVIDORES/CEPTIRJ/NPRD/B2B/SIIFX → /SIIFX_B2B
/ifs/CADSVISISD4/SERVIDORES/CETAD/SIGMS_ESTEIRA → /SIIFX_SIGMS

Observação: a correção foi no cluster Isilon. Ela também normaliza outras aplicações da esteira que montam NFS Isilon e estavam afetadas desde 18/12.
