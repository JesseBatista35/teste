Ver o motivo exato

bash
oc get pod sitch-jsf-backend-des-132-tqtj6 -n sitch-des -o wide
oc get events -n sitch-des --sort-by=.lastTimestamp | grep -i -E "pull|image" | tail -10
oc get dc sitch-jsf-backend-des -n sitch-des -o jsonpath='{.spec.template.spec.containers[0].image}{"\n"}'

Use get events em vez de describe, porque o describe dá aquele erro com o seu oc 3.11.

Como ler a mensagem do evento:

manifest unknown / not found: a tag 1.0.0.0 não existe mais no build-images-ads, foi limpa. Só resolve com deploy novo pela release, que publica a imagem atual.
unauthorized / authentication required: o pull secret do namespace para o registry do produtos4 expirou ou está errado.
timeout / no route / x509: problema de acesso desse nó ao registry.

Para não ficar com um deploy pendurado agora

bash
oc rollout cancel dc/sitch-jsf-backend-des -n sitch-des

Isso mantém o 131 rodando. O volume /sitch continua gravado no DC e entra no próximo rollout que funcionar.

Se o motivo for a tag sumida, o caminho natural é rodar a release do SITCH em DES. Antes, confira se a release reaplica o DC: se reaplicar, o volume /sitch precisa estar na release, senão ela apaga o volume na mesma hora.

Cole aqui a linha do evento que eu te digo qual dos três casos é.
