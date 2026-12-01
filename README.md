O erro no --sort-by também é do oc antigo. Pegue os eventos sem ordenar. O pod já foi apagado, mas os eventos ficam por cerca de 1h:

bash
oc get events -n sitch-des | grep -i -E "pull|image|tqtj6"

Se não aparecer nada, reproduza o erro com um pod de teste preso no mesmo nó 019, sem volume nenhum:

bash
cat <<EOF | oc apply -f -
apiVersion: v1
kind: Pod
metadata: {name: teste-pull-sitch, namespace: sitch-des}
spec:
  nodeName: ceadecldlx019.nprd.caixa
  restartPolicy: Never
  containers:
  - name: t
    image: default-route-openshift-image-registry.apps.produtos4.caixa/build-images-ads/sitch-jsf-backend:1.0.0.0
    imagePullPolicy: Always
    command: [sh, -c, 'echo OK']
EOF
sleep 20
oc get pod teste-pull-sitch -n sitch-des -o jsonpath='{.status.containerStatuses[0].state.waiting.message}{"\n"}'
oc delete pod teste-pull-sitch -n sitch-des

Aproveite e veja se o pull secret do namespace aponta para o produtos4:

bash
oc get sa default -n sitch-des -o jsonpath='{.imagePullSecrets}{"\n"}'
oc get secret -n sitch-des | grep -i -E "dockercfg|pull|produtos4"

A mensagem do pull é o que decide o caminho:

manifest unknown / not found: a tag 1.0.0.0 foi limpa do build-images-ads. Aí é preciso rodar a release, com o volume /sitch incluído nela.
unauthorized: o namespace não tem pull secret válido para o produtos4. Basta criar ou renovar o secret e repetir o oc rollout latest.
