Pablo e Livia, a regra de DES foi aplicada (CHG00022109, concluída em 25/11). Testei do pod do SIPGC em DES hoje às 11:05 e a porta 443 do des.sigoc.caixa abre. Podem testar a chamada ao SIGOC pela aplicação e me avisar se funcionou ou o erro que voltar. Se der erro de certificado ou resposta, me mandem o log. A regra de TQS ainda está pendente, e aviso quando sair.

TQS

O pedido de TQS (990066, que pode ser 99066) é o que falta. Confira no sistema se foi aprovado e se já tem CHG. Se estiver parado em aprovação, cobre o Flávio e o Rafael. Quando for aplicado, rode o teste no pod de TQS:

bash
POD=$(oc get pods -n sipgc-tqs --no-headers | grep informacoes | grep Running | awk '{print $1}' | head -1); date; oc exec -it $POD -n sipgc-tqs -- bash -c "timeout 5 bash -c '</dev/tcp/des.sigoc.caixa/443' && echo ABERTA || echo SEM CONEXAO"

Quando o Pablo responder sobre o teste da API, me conte.
