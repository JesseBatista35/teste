1. Descobrir quem é o 10.245.112.6 (se é LoadBalancer do ingress, App Gateway ou outra coisa):

bash
az graph query -q "Resources | where properties contains '10.245.112.6' | project name, type, resourceGroup, subscriptionId" -o table

Se pedir para instalar a extensão resource-graph, aceite. Se não retornar nada, rode az account list -o table e repita com --subscriptions <id> em cada assinatura NPRD.

2. Achar o AKS de DES onde a app roda:

bash
az aks list --query "[].{nome:name, rg:resourceGroup, privado:apiServerAccessProfile.enablePrivateCluster}" -o table

3. Rodar o kubectl dentro do cluster. Troque RG e AKS pelos valores da etapa 2:

bash
az aks command invoke -g RG -n AKS --command "kubectl get ingress,svc,pods -A -o wide | grep -i gestao-canais"
az aks command invoke -g RG -n AKS --command "kubectl get virtualservice,gateway -A | grep -i gestao-canais"

Com o namespace em mãos, puxe o host configurado:

bash
az aks command invoke -g RG -n AKS --command "kubectl -n NAMESPACE get ingress -o yaml"

No YAML, o que interessa é:

spec.rules[].host: precisa ser siiga-frontend-gestao-canais.des.caixa, sem "mfe";
ingressClassName;
tls.secretName;
status.loadBalancer.ingress[].ip: precisa ser 10.245.112.6.

Se o IP do status for diferente de 10.245.112.6, ou se o host estiver com "mfe", achamos a causa. Faça a mesma consulta no AKS de TQS para comparar.

Se o command invoke der erro de permissão, sua conta não tem acesso a esse cluster. Aí a alternativa é ver o recurso Ingress pela UI do ArgoCD.
