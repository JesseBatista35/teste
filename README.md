az account set --subscription c1cc33e3-506b-4e6b-bba9-d51fe3a3d799

# Pega o ID do workspace
WS=$(az graph query -q "Resources | where type =~ 'microsoft.operationalinsights/workspaces' and name =~ 'law-pla-nprd' | project id" --query "data[0].id" -o tsv)
WSID=$(az monitor log-analytics workspace show --ids "$WS" --query customerId -o tsv)
echo $WSID

# Consulta 1: o que o gateway do Istio registra para gestao-canais
az monitor log-analytics query -w "$WSID" -o table --analytics-query '
ContainerLogV2
| where TimeGenerated > ago(3h)
| where PodNamespace startswith "aks-istio"
| where LogMessage has "gestao-canais"
| project TimeGenerated, PodName, LogMessage
| order by TimeGenerated desc
| take 50'

# Consulta 2: pods e services do gestao-canais
az monitor log-analytics query -w "$WSID" -o table --analytics-query '
KubePodInventory
| where TimeGenerated > ago(1h)
| where Name has "gestao-canais"
| summarize arg_max(TimeGenerated, *) by Name
| project Namespace, Name, PodStatus, PodIp, ServiceName'



<img width="1597" height="701" alt="image" src="https://github.com/user-attachments/assets/e19c3050-d702-4df4-8164-f3c41765ba03" />
