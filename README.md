Solicitando um Cloud Shell.Succeeded. 
Connecting terminal...

Welcome to Azure Cloud Shell

Type "az" to use Azure CLI
Type "help" to learn about Cloud Shell

Your Cloud Shell session will be ephemeral so no files or system changes will persist beyond your current session.
jesse [ ~ ]$ az graph query -q "Resources | where properties contains '10.245.112.6' | project name, type, resourceGroup, subscriptionId" -o table
Preview version of extension is disabled by default for extension installation, enabled for modules without stable versions. 
Please run 'az config set extension.dynamic_install_allow_preview=true or false' to config it specifically. 
The command requires the extension resource-graph. Do you want to install it now? The command will continue to run after the extension is installed. (Y/n): y
Run 'az config set extension.use_dynamic_install=yes_without_prompt' to allow installing extensions without prompt.
Count    Total_records
-------  ---------------
4        4
jesse [ ~ ]$ az aks list --query "[].{nome:name, rg:resourceGroup, privado:apiServerAccessProfile.enablePrivateCluster}" -o table

jesse [ ~ ]$ az aks command invoke -g RG -n AKS --command "kubectl get ingress,svc,pods -A -o wide | grep -i gestao-canais"
(ResourceGroupNotFound) Resource group 'RG' could not be found.
Code: ResourceGroupNotFound
Message: Resource group 'RG' could not be found.
jesse [ ~ ]$ az aks command invoke -g RG -n AKS --command "kubectl get virtualservice,gateway -A | grep -i gestao-canais"
(ResourceGroupNotFound) Resource group 'RG' could not be found.
Code: ResourceGroupNotFound
Message: Resource group 'RG' could not be found.
jesse [ ~ ]$ 
