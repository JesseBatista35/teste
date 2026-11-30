az login
az account set --subscription c1cc33e3-506b-4e6b-bba9-d51fe3a3d799
az aks get-credentials -g rg-pla-nprd -n aks-pla-nprd
kubelogin convert-kubeconfig -l azurecli
kubectl get ingress -A | grep -i gestao-canais
