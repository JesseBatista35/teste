1. Ver o que atende na 443 e se o serviço está de pé

bash
ss -lntp | grep -E ':(80|443|1936|9000)\b'
systemctl status haproxy --no-pager    # ou nginx, conforme o passo acima
journalctl -u haproxy --since "2 hours ago" --no-pager | tail -50

2. Descobrir quem gera o 503 pelo corpo da resposta

bash
curl -k -s https://default-route-openshift-image-registry.apps.produtos4.caixa/v2/ | head -20
Se vier No server is available to handle this request, o 503 é do HAProxy desta VM: nenhum router de backend está saudável. Siga para o passo 3.
Se vier a página Application is not available do OpenShift, o LB está ok e o router não encontrou endpoint para a rota do registry. Siga para o passo 4.

3. Se o 503 for do LB: ver o estado dos backends

bash
grep -nE 'frontend|backend|server|bind|check' /etc/haproxy/haproxy.cfg
# status dos backends (se o socket de stats estiver configurado)
echo "show stat" | socat stdio /var/lib/haproxy/stats | cut -d, -f1,2,18,19 | column -s, -t
# testar cada nó de router/infra direto, pulando o LB
curl -k -s -o /dev/null -w "%{http_code}\n" --resolve default-route-openshift-image-registry.apps.produtos4.caixa:443:<IP_NO_INFRA> https://default-route-openshift-image-registry.apps.produtos4.caixa/v2/
nc -zv <IP_NO_INFRA> 443

Se todos os servers estiverem DOWN e o nc falhar, o problema está nos nós infra ou nos pods do router, não no registry.

4. Se o 503 for do router: verificar o registry no cluster

bash
oc get co image-registry ingress
oc get pods -n openshift-image-registry -o wide
oc get pods -n openshift-ingress -o wide
oc get route default-route -n openshift-image-registry
oc get endpoints image-registry -n openshift-image-registry
oc logs -n openshift-image-registry deploy/image-registry --tail=50

Um endpoint vazio ou um pod do registry fora de Running explica o 503. Nesse caso, olhe também o storage do registry (oc get pvc -n openshift-image-registry), porque se o PV/NFS estiver com problema o pod não sobe.

Por que isso derruba o sitch-jsf-backend: o ImagePullBackOff vem do cluster de DES puxando a imagem build-images-ads/sitch-jsf-backend:1.0.0.0 do produtos4 pela rota externa. Com a rota em 503, qualquer aplicação que dependa de imagem do build-images-ads deve falhar igual, então provavelmente é um incidente geral, não algo do SITCH. Vale comparar com outro namespace que tenha feito deploy recente para confirmar.

Me cola a saída dos passos 1 e 2 que eu te digo para qual lado seguir.
