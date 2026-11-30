Para descobrir em qual objeto está:

bash
for o in $(oc get deploy,dc,cm,secret -n sigpf-des -o name); do
  oc get $o -n sigpf-des -o yaml | grep -qi "eh-credito\|servicebus" && echo "$o"
done

Para ver a linha com contexto:

bash
oc get deploy,dc,cm -n sigpf-des -o yaml | grep -i -B3 -A3 "eh-credito\|servicebus"

Se aparecer só um secret, o match veio de um valor em texto, como uma annotation ou o last-applied-configuration, já que o conteúdo do data vem em base64 e o grep não acharia. Daí você descobre qual deployment monta esse secret.

Com o objeto em mãos, você já sabe qual é o módulo e pode testar a porta 5671 de dentro do pod. Se preferir manter a pendência mesmo assim, ela continua válida. Só troque o pedido do módulo pelo de detalhes do erro, como data/hora e mudanças recentes.
