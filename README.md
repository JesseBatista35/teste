1. Ver os 4 recursos de fato:

bash
az graph query -q "Resources | where properties contains '10.245.112.6' | project name, type, resourceGroup, subscriptionId" --query "data" -o table

2. Listar AKS em todas as assinaturas de uma vez (também pelo Resource Graph, então não precisa trocar de assinatura):

bash
az graph query -q "Resources | where type =~ 'microsoft.containerservice/managedclusters' | project name, resourceGroup, subscriptionId, location" --first 200 --query "data" -o table

3. Ver quais assinaturas você enxerga:

bash
az account list --query "[].{nome:name, id:id, ativa:isDefault}" -o table

O resultado do passo 1 é o mais importante. Pelo nome e tipo dos recursos (Load Balancer interno do AKS, App Gateway, Private Endpoint etc.) dá para ver qual cluster e qual entrada atendem o 10.245.112.6. Daí a gente fecha o command invoke com o RG e o nome certos. Me cola as três saídas.
