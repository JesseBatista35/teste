Esse Operation returned an invalid status 'OK' é um bug conhecido do az aks command invoke em algumas versões do CLI. O comando chega a rodar, mas o CLI se perde ao buscar o resultado. O contorno é disparar com --no-wait e buscar o resultado depois:

bash
az aks command invoke -g rg-pla-nprd -n aks-pla-nprd --no-wait \
  --command "kubectl get ingress,svc,pods -A -o wide | grep -i gestao-canais"

A saída mostra um command-id (ou um comando az aks command result ... já pronto). Aí:

bash
az aks command result -g rg-pla-nprd -n aks-pla-nprd --command-id ID_RETORNADO

Se o resultado vier com provisioningState: Running, espere alguns segundos e repita.

Se mesmo assim não sair nada, teste se o API server do cluster é alcançável direto do Cloud Shell:

bash
az aks show -g rg-pla-nprd -n aks-pla-nprd --query "{privado:apiServerAccessProfile.enablePrivateCluster, ips:apiServerAccessProfile.authorizedIpRanges, fqdn:fqdn}" -o json
Se privado for false e ips vier vazio: dá para usar o kubectl normal com az aks get-credentials -g rg-pla-nprd -n aks-pla-nprd e depois kubelogin convert-kubeconfig -l azurecli.
Se for privado: fica só o command invoke. Se o contorno com --no-wait também não funcionar, o caminho vira a UI do ArgoCD, olhando o recurso Ingress da app de DES contra o de TQS.


