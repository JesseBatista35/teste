Pablo, resumo do que identificamos:

Firewall: resolvido. A regra de DES (99038) e a de TQS foram aplicadas. A regra antiga de DES tinha sido criada com o IP da rota do cluster (10.116.180.64) e não com o IP de saída dos pods (egress IP do namespace: 10.116.222.85 em DES e 10.116.222.238 em TQS). Com a regra corrigida, a porta 443 do des.sigoc.caixa abre dos pods de DES e de TQS (testei hoje, 11:05 e 11:08), e a conexão e o TLS levam cerca de 20 ms.

O erro agora é do SIGOC, e não da rede nem da aplicação. Do pod, o des.sigoc.caixa responde 404 em /sigoc-web/, /sigoc-web/rest/ e /sigoc-web/principal/index.cef, ou seja, o serviço não está disponível. No servidor do SIGOC o sigoc-ear.ear está desabilitado no JBoss, e o log mostra erros de conexão com o banco SIICO (siico-ds). Isso explica o 404 que você viu no navegador e por que nem o Swagger abre.

O timeout de 10 s no log da API: é compatível com o SIGOC lento ou fora do ar. Do pod, o curl hoje responde em 22 ms com 404, então não é a rede.

O que falta: o time do SIGOC reabilitar o serviço e resolver a conexão com o banco. Isso é com eles, e eu não vou abrir nada por lá. Quando o SIGOC voltar, chame a API de novo em DES e em TQS e me avise. Se, com o SIGOC no ar, ainda aparecer TimedOut na aplicação, me mande o log e eu olho a configuração de proxy do pod.

Também vale saber que o TQS continua apontando para o des.sigoc.caixa, então ele depende do mesmo ajuste do SIGOC.
