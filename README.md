Projeto: SISAG-provisionamento-saque-backend
Ambiente: DES

Problema: falha na task "Criando nova APP" da release, pois a variável KIND_DEPLOY (valor deploymentconfig) não estava disponível na library OKD-4-NPRD.

Solução: realizado o ajuste na library OKD-4-NPRD, com a variável KIND_DEPLOY = deploymentconfig disponível para a esteira.

Validação: release SISAG-provisionamento-saque-backend-20261221.1042-1.3.0.1-SNAPSHOT(2) executada em 21/12/2026, às 11:01, com sucesso no stage EC DES. As tasks "Criando nova APP" e "Verificando Status do Deployment" foram concluídas sem erro.

Observação: a variável KIND_DEPLOY adicionada temporariamente na library do projeto pode ser removida, pois o valor passa a ser fornecido pela library OKD-4-NPRD.

Demanda atendida e encerrada.
