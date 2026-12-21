cat <<'EOF' > vs-sispi-batch-resolve-pendencia-des.yaml
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: vs-sispi-batch-resolve-pendencia-des
  namespace: sispi-des
  labels:
    app: sispi-batch-resolve-pendencia-des
    application: sispi-batch-resolve-pendencia-des
    template: service-mesh-vs-release
spec:
  gateways:
  - gt-sispi-batch-resolve-pendencia-des
  hosts:
  - '*'
  http:
  - route:
    - destination:
        host: sispi-batch-resolve-pendencia-des.sispi-des.svc.cluster.local
        port:
          number: 8080
EOF

oc auth can-i create virtualservices -n sispi-des
oc apply -f vs-sispi-batch-resolve-pendencia-des.yaml --dry-run=server
oc apply -f vs-sispi-batch-resolve-pendencia-des.yaml

sleep 5
curl -ks -o /dev/null -D - https://sispi-batch-resolve-pendencia-des.apps.pixnprd4.caixa/q/health/ready | egrep -i '^HTTP|x-envoy'
