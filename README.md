Texto para a W.O.:

Prezados,

A falha na implantação do SIGPD-frontend-okd4 em TQS foi corrigida, e a versão 3.8.0.13 foi implantada com sucesso.

Causa: o container sigpd-frontend-tqs estava configurado com request de CPU de 30m, abaixo do mínimo de 200m por container exigido no namespace sigpd-tqs. Por isso, o OpenShift recusava a criação do novo pod. O pod anterior permanecia ativo porque só é finalizado depois que o novo fica disponível; portanto, não havia falha no comando de finalização.

Correção: o request de CPU foi ajustado para 200m no DeploymentConfig sigpd-frontend-tqs, e o stage EC TQS foi executado novamente.

Validação: a release SIGPD-frontend-3.8.0.13(6) foi concluída com sucesso em 21/12/2026. O novo pod está em execução, com 2/2 containers prontos e sem reinicializações.

Ponto de atenção para a equipe de desenvolvimento: em TQS, a variável KEYCLOAK_SSO_API está apontando para o SSO de DES (https://login.des.caixa/auth). Pedimos que confirmem se essa configuração é intencional. Caso não seja, o valor deve ser ajustado no grupo de variáveis SIGPD-FRONTEND-TQS, com nova execução da release.

Pedimos, por gentileza, que validem o acesso à aplicação. Com isso, encaminhamos a demanda para encerramento.

Atenciosamente,
Jessé Batista
