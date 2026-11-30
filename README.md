az account set --subscription c1cc33e3-506b-4e6b-bba9-d51fe3a3d799

# Ingress, svc e pods do gestao-canais (DES e TQS juntos, para comparar)
az aks command invoke -g rg-pla-nprd -n aks-pla-nprd --command "kubectl get ingress,svc,pods -A -o wide | grep -i gestao-canais"

# Se usar Istio em vez de Ingress
az aks command invoke -g rg-pla-nprd -n aks-pla-nprd --command "kubectl get virtualservice,gateway -A | grep -i gestao-canais"

# Qual controller está atrás do 10.245.112.6
az aks command invoke -g rg-pla-nprd -n aks-pla-nprd --command "kubectl get svc -A | grep 10.245.112.6"
