O seu oc é antigo (v4.2) e não aceita o prefixo pod/ no exec. Passe só o nome do pod:

bash
oc exec sigpf-servicos-des-1023-bnxd2 -n sigpf-des -- bash -c 'for h in eh-credito-des-001 eh-compartilhado-des; do for p in 5671 443; do timeout 5 bash -c "</dev/tcp/$h.servicebus.windows.net/$p" 2>/dev/null && echo "$h:$p OK" || echo "$h:$p FALHA"; done; done'

O pod tem 13 restarts, o último há 24h. Isso explica por que o grep nos logs não achou o erro: cada restart zera o log atual. Vale olhar o log do container anterior para ver o que derrubou o pod:

bash
oc logs sigpf-servicos-des-1023-bnxd2 -n sigpf-des --previous | grep -i -B2 -A5 "amqp\|eh-credito\|OutOfMemory\|Exception" | tail -60

A JVM sobe com -XX:+ExitOnOutOfMemoryError e limite de 2 GB. Se aparecer OutOfMemory, os restarts são outro problema, separado do Event Hub. Se aparecer o AmqpException, é o mesmo erro do chamado se repetindo.
