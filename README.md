Prezados,

Verificada a falha na release 10820 do módulo SIOPI-Intranet, ocorrida em 21/12/2026 às 09:08, na task "Deploy Config no JBOSS" (servidor caddeapllx2746).

A falha ocorreu na etapa de montagem do NFS (nfs : execute montagem script). A API do storage Isilon recusou a autenticação da esteira (HTTP 401 - Unauthorized, "Username or password is incorrect"). Com isso, não foi possível consultar o export nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CETAD/SIOPI, a ser montado em /opt/sistemas, e o deploy foi interrompido. O log não indica erro na aplicação ou na configuração do JBoss.

Em 22/12/2026, a esteira foi executada novamente e concluída com sucesso em TGE, sem recorrência do erro.

Diante da normalização, a demanda está sendo encerrada. Em caso de nova ocorrência, favor abrir novo chamado informando o link da release e o log da execução.

Atenciosamente,
Jessé Batista
Esteiras DevOps - CTIS/CESTI
