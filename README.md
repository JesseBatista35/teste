Você colou os comandos do Cloud Shell no editor de Logs do portal, que só entende KQL. Como você já está dentro do Logs, apague tudo e cole só a consulta abaixo:

kusto
ContainerLogV2
| where TimeGenerated > ago(3h)
| where PodNamespace startswith "aks-istio"
| where LogMessage has "gestao-canais"
| project TimeGenerated, PodName, LogMessage
| order by TimeGenerated desc
| take 50

Clique em Executar. Depois apague e rode esta:

kusto
KubePodInventory
| where TimeGenerated > ago(1h)
| where Name has "gestao-canais"
| summarize arg_max(TimeGenerated, *) by Name
| project Namespace, Name, PodStatus, PodIp, ServiceName

Se a primeira voltar vazia, rode esta para ver o que o gateway do Istio está registrando:

kusto
ContainerLogV2
| where TimeGenerated > ago(1h)
| where PodNamespace startswith "aks-istio"
| project TimeGenerated, PodNamespace, PodName, LogMessage
| take 20

Manda os resultados (pode ser print).
