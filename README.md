O módulo sispi-batch-resolve-pendencia-des (DES, namespace sispi-des, cluster pixnprd4) retornava HTTP 404 pela rota sispi-batch-resolve-pendencia-des.apps.pixnprd4.caixa.

Diagnóstico: a aplicação estava saudável. O pod (rollout #117) estava Ready e o health check interno (/q/health/ready) retornava 200. O 404 vinha do istio-ingressgateway, porque o Gateway gt-sispi-batch-resolve-pendencia-des existia sem nenhum VirtualService associado. Só existia o VirtualService do domínio custom (sispi-batch-resolve-pendencia.gestaospides.caixa), restrito ao path /q/health.

Solução: criado o VirtualService vs-sispi-batch-resolve-pendencia-des no padrão dos demais módulos do namespace. Ele está associado ao Gateway gt-sispi-batch-resolve-pendencia-des e aponta para o Service sispi-batch-resolve-pendencia-des na porta 8080.

Validação: após a correção, a rota passou a responder HTTP 200 em /q/health/ready via istio-ingressgateway.

Observação: o domínio custom sispi-batch-resolve-pendencia.gestaospides.caixa continua respondendo apenas em /q/health/*, conforme configuração existente.
