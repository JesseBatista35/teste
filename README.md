Para confirmar:

bash
oc logs sidcx-transferegov-backend-des-111-7p8v7 -n sidcx-des | grep -E "ORA-|health|started in" | tail -10
oc logs sidcx-transferegov-api-des-316-z5txk -n sidcx-des | grep -E "ORA-" | tail -5
oc logs sidcx-backend-remanejamento-des-3-vjc6p -n sidcx-des | grep -E "ORA-|health" | tail -5

Se o transferegov-backend mostrar o mesmo ORA-17002 Socket read interrupted, o caso está fechado como problema do lado do banco ou de rede. Aí é levar para a DBA e para Redes com estes dados:

Origem: namespace sidcx-des, OKD4 NPRD (egress IP do namespace)
Destino: cnpexdadvm01-scan8.extra.caixa.gov.br:1521, service ORAD01BC (IPs .25/.26/.27)
Sintoma: o TCP conecta, o pacote de CONNECT do SQL*Net é enviado e o listener não responde em 5s
Início: entre 16/11 à tarde e 17/11, e afeta mais de um app
Pedido: verificar o listener.log do SCAN para o egress do OKD, ver se houve mudança no cluster cnpexdadvm01 ou no firewall/IPS nesse período, e checar se existe limite de sessões/processos no ORAD01BC. Se o banco atinge o limite de processes, o listener pode demorar ou travar ao aceitar conexões novas.

Um detalhe que não fecha: o 451-deploy aparece como Completed há 3h21m (por volta de 07:40). Isso sugere que, naquele momento, um pod do 451 chegou a ficar Ready. Se for isso, o problema é intermitente, e isso também vale informar à DBA. O pod atual (dnxss, 08:41) é um pod recriado depois que o rollout 456 falhou.
