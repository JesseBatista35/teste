# 1. DNS: para onde cada nome aponta, comparado com o TQS
nslookup siiga-frontend-gestao-canais.des.caixa
nslookup siiga-frontend-mfe-gestao-canais.des.caixa
nslookup siiga-frontend-gestao-canais.tqs.caixa

# 2. O que está publicado no cluster DES (namespace da app)
kubectl -n <ns> get ingress,virtualservice,gateway,svc,endpoints -o wide
kubectl -n <ns> get ingress -o yaml | grep -iE 'host|ingressClass|secretName'

# 3. Teste direto no ingress, isolando DNS/VIP
curl -vk https://<IP_ingress_LB>/ -H 'Host: siiga-frontend-gestao-canais.des.caixa'
curl -vk https://<IP_ingress_LB>/ -H 'Host: siiga-frontend-mfe-gestao-canais.des.caixa'

# 4. Teste do Service por dentro (descarta app/svc)
kubectl -n <ns> run tmp --rm -it --image=curlimages/curl -- curl -sI http://<svc>:<porta>/

# 5. Logs do ingress controller filtrando o host
kubectl -n <ns-ingress> logs deploy/<ingress-controller> --since=1h | grep -i gestao-canais
