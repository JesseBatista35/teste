Problema: Falha na release do SIGAQ-api-gestao-documental (DES, OKD4 NPRD, namespace sigaq-des). A task "Criando nova APP" falhava e, após correção, a task "Verificando Status do Deployment" expirava por timeout. Desde a revisão 61 do DeploymentConfig (aprox. 6 dias), nenhum deploy era concluído e a aplicação permanecia na versão 0.0.0.66-SNAPSHOT.

Causa:
1. A variável KIND_DEPLOY não estava definida na release, gerando erro no script da task "Criando nova APP" (resource type vazio no comando oc).
2. O DeploymentConfig sigaq-api-gestao-documental-des estava com request de CPU de 30m. O LimitRange do namespace sigaq-des exige mínimo de 200m de CPU por pod/container, então o OpenShift recusava a criação dos pods ("minimum cpu usage per Container is 200m, but request is 30m"). Os deploys 61 a 67 falharam por esse motivo.

Solução:
1. Criada a variável KIND_DEPLOY=deploymentconfig na release (stage EC DES).
2. Ajustado o request de CPU do DC para 200m, conforme o mínimo do LimitRange (limit mantido em 500m).
3. Executado novo rollout manual (revisão 68) e, em seguida, novo deploy pela esteira (revisão 69), ambos concluídos com sucesso.

Validação: release executada com sucesso ponta a ponta. Pod sigaq-api-gestao-documental-des-69 em execução (1/1 Ready), imagem 0.0.0.71-SNAPSHOT, health checks /healthz e /livez respondendo HTTP 200.

Observação ao time de desenvolvimento: a aplicação está configurada com 256Mi de memória (request e limit), que é o mínimo permitido no namespace. O pod da versão anterior registrou 27 reinícios. Caso a nova versão apresente reinícios por falta de memória (OOMKilled), recomenda-se aumentar o limit de memória (ex.: 512Mi). Recomenda-se também não reduzir o request de CPU abaixo de 200m, para não violar o LimitRange do namespace.
