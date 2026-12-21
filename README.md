omo saber quem respondeu o 404

bash
curl -kv https://sispi-batch-resolve-pendencia-des.apps.pixnprd4.caixa/q/health/ready
curl -kv https://sispi-batch-resolve-pendencia-des.apps.pixnprd4.caixa/
Health responde 200: a rota está certa e o 404 da raiz é da aplicação. Não há o que abrir.
404 com corpo vazio e server: istio-envoy, sem x-envoy-upstream-service-time: o Envoy não achou VirtualService para o host. Aí faz sentido mandar a mensagem.
404 com corpo JSON de problem-details (a extensão problem-details está instalada) ou com x-envoy-upstream-service-time: chegou no pod, e o 404 é da aplicação.

Para eliminar a rede, dá para testar de dentro do pod:

bash
oc exec -n sispi-des sispi-batch-resolve-pendencia-des-117-t5nb7 -- curl -s -o /dev/null -w '%{http_code}\n' localhost:8080/q/health/ready

Outro ponto do mesmo cluster: no sispi-med-gestao (out/2026), Routes manuais no sispi-des disputavam o host com as do Istio. A solução foi removê-las. Então confira se não sobrou uma Route desse módulo no sispi-des:

bash
oc get route -n sispi-des | grep resolve-pendencia

Se o teste der istio-envoy sem upstream, a sua mensagem já está boa. Eu só acrescentaria o resultado do curl -v (status e headers) e o health check interno do pod. Isso mostra para o time que a aplicação responde e que o problema está na malha.
