Nota de andamento – REQ000147431836 (SIIFX-BATCH – DES)

A release SIIFX-batch (stage EC DES, VMs caddeapllx1214 e caddeapllx2798) está falhando na task Configura Control-M, na etapa de montagem do NFS da esteira-jboss-vm-v2 (nfs.py montagem).

Causa identificada:
A API do Isilon nfsctcnprd.ctc.caixa (zona CADSVISISD4) retorna 401 Unauthorized – "Username or password is incorrect" para a conta de serviço s736651@corp.caixa.gov.br, usada pela esteira para consultar os exports. Por isso a esteira não chega a montar os NFS.

Verificações realizadas:

O erro não é das VMs nem da aplicação: a última execução com sucesso foi em 16/12, nas mesmas duas VMs, com montagem dos 4 NFS. Falha desde 18/12.
A credencial da esteira (grupo de variáveis Compartilhamentos) não sofre alteração desde 2020.
No AD, a conta s736651 está ativa, sem bloqueio, com senha de 2020 que não expira.
Conclusão: a credencial chega correta, mas o cluster Isilon não está validando a conta no domínio.

Encaminhamento:
O time de Storage (Júlio Cezar Peres Teixeira) está verificando a autenticação do Isilon em sala própria, inclusive alternativa de acesso por outro domínio. Os paths, FQDN e versão do NFS já foram repassados a ele:

nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH
nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTISP/SIISF
nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIRJ/NPRD/B2B/SIIFX
nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CETAD/SIGMS_ESTEIRA
NFS v4.0

Próximo passo: assim que o Storage normalizar a autenticação, reexecuto a release do SIIFX-batch em DES e confirmo a montagem e a configuração do Control-M.

Vinculado ao INC00303787.
