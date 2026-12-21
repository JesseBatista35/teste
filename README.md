Release SIGSJ-alvara (DES) - releaseId 575716

Problema:
A task "Criando nova APP" da release falhava com:
  "KIND_DEPLOY: comando não encontrado"
  "error: the server doesn't have a resource type """

Causa:
A variável KIND_DEPLOY, usada pelo script da task para definir o tipo de
recurso do deploy no OKD4, não estava definida nas variáveis da release.
Sem ela, o Azure DevOps não substituía $(KIND_DEPLOY) e o bash tentava
executá-la como comando. O comando "oc" recebia então um tipo de recurso
vazio e falhava.

Solução:
Incluída a variável KIND_DEPLOY = deploymentconfig nas variáveis da
release do SIGSJ-alvara.

Validação:
Novo deploy executado com sucesso em DES (namespace sigsj-des). O pod
sigsj-alvara-des-797-8rps7 subiu com a versão 3.0.9.101 (Quarkus 3.40.2),
escutando na porta 8080, com profile prod ativo.

Observação:
O mesmo erro aparece na release de outro projeto (releaseId 575703), o que
indica que outras releases baseadas no mesmo template podem estar sem a
variável KIND_DEPLOY. A correção é a mesma: incluir a variável com o tipo
de recurso usado pela aplicação (deploymentconfig ou deployment).
Os WARNs no log da aplicação (anotações depreciadas,
