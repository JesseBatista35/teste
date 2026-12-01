
bash
oc rollout latest dc/sitch-jsf-backend-des -n sitch-des
oc get pods -n sitch-des -w

Quando o -133-xxxx (ou o número que vier) ficar 1/1, valide:

bash
POD=$(oc get pods -n sitch-des --no-headers | grep sitch-jsf-backend-des | grep -v deploy | grep Running | awk '{print $1}' | tail -1)
echo $POD
oc rsh -n sitch-des $POD sh -c 'df -h /sitch /sistemas/SITCH; touch /sitch/teste_esteira && echo ESCRITA OK && rm -f /sitch/teste_esteira'

O resultado esperado:

/sitch aparece como nprdnfs01.ad.caixa:/fs_sitch com 50G, e a escrita dá ESCRITA OK;
/sistemas/SITCH continua no caminho do SIACB, como antes.

Se der ImagePullBackOff de novo, puxe o evento com oc get events -n sitch-des | grep -i pull para ver se voltou o 503 ou se é outro erro. Com o pod novo validado, me mande a saída que eu redijo o texto de encerramento da WO.


