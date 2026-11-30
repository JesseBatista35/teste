az aks command result -g rg-pla-nprd -n aks-pla-nprd -i f8b46667ca1a4c718694be70d6e2528a
az aks show -g rg-pla-nprd -n aks-pla-nprd --query "apiServerAccessProfile.disableRunCommand" -o tsv
