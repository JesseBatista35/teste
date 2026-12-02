Item 1 – Pipeline SIACG-agenda-gde: atendido. Na task Java-Build-Multi-Modules, a variável JAVA_VERSION foi alterada de open-jdk-11 para jdk-21.0.1. A build 20261201.3 foi executada com sucesso.

Item 2 – Release SIACG-agenda-gde (OKD4 → VM Spring Boot, com NFS e Control-M): não foi possível atender nesta requisição. Ainda não existe library de variáveis do SIACG-agenda-gde; as que existem hoje pertencem aos módulos SIACG-agenda e SIACG-agenda2. Por se tratar de uma atuação distinta, que depende desses insumos, pedimos a abertura de uma nova requisição informando:

a criação da library SIACG-AGENDA-GDE-DES (e da TQS, se for o caso);
a VM de destino em DES (nova ou compartilhada com outro módulo do SIACG);
os dados do NFS (export e ponto de montagem) e do agente/servidor Control-M;
se o EC TQS também deve migrar para VM.

Recebidos esses insumos, a release será ajustada para o template VM Spring Boot, com as tasks de NFS e Control-M.
