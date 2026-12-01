Identificar o egress
bash
# Egress IP do namespace (OpenShift SDN)
oc get netnamespace simov-tqs -o jsonpath='{.egressIPs}{"\n"}'

# Qual nó está segurando esse egress IP
oc get hostsubnet -o custom-columns=NODE:.metadata.name,IP:.hostIP,EGRESS:.egressIPs | grep -v '<none>'

# Em que nó o pod está rodando
oc get pod $P -n $NS -o wide

(Se o cluster usar OVN em vez de SDN, o primeiro comando volta vazio; aí use oc get egressip -o wide.)

Como decidir
Namespace sem egress IP: o tráfego sai com o IP do nó em que o pod estiver. A regra de firewall teria que cobrir a faixa dos workers, ou o namespace precisa ganhar um egress IP fixo (pedido para a infra OpenShift, o Fabio).
Com egress IP: teste a partir de outro namespace TQS que tenha egress no mesmo nó/faixa. Se lá também falhar para esse destino, é regra de firewall: abra egress IP → 10.116.93.230:21153 TCP no "Inclusão de Regras", aprovação Flávio/Reinaldo. Se em outros namespaces o tráfego para esse banco passar e só esse IP falhar, pode ser o caso do SIPDM (egress num nó problemático), e aí vai para o Fabio mover.
Veja também se o 10.116.93.230 fica no mesmo site do cluster TQS. No SIPDM faltava regra no túnel CTC ↔ Rio, além da regra comum.

Para o dev: o backend precisa tratar a falha de banco devolvendo erro com os headers de CORS (o UseCors antes do middleware de exceção). Assim o front mostra o erro real em vez de "CORS". Não é bloqueante, mas teria encurtado essa investigação.
