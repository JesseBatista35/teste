jesse [ ~ ]$ az aks command invoke -g rg-pla-nprd -n aks-pla-nprd --no-wait \
  --command "kubectl get ingress,svc,pods -A -o wide | grep -i gestao-canais"
command id: bd206bd0df9c41129277b81de4cf58eb, started at: None, status: Failed
Please use command "az aks command result -g rg-pla-nprd -n aks-pla-nprd -i bd206bd0df9c41129277b81de4cf58eb" to get the future execution result
jesse [ ~ ]$ az aks command invoke -g rg-pla-nprd -n aks-pla-nprd --no-wait \
> --command "kubectl get ingress,svc,pods -A -o wide | grep -i gestao-canais"
command id: f8b46667ca1a4c718694be70d6e2528a, started at: None, status: Failed
Please use command "az aks command result -g rg-pla-nprd -n aks-pla-nprd -i f8b46667ca1a4c718694be70d6e2528a" to get the future execution result
jesse [ ~ ]$ az aks show -g rg-pla-nprd -n aks-pla-nprd --query "{privado:apiServerAccessProfile.enablePrivateCluster, ips:apiServerAccessProfile.authorizedIpRanges, fqdn:fqdn}" -o json
{
  "fqdn": "dns-aks-pla-nprd-vwrcoc90.hcp.brazilsouth.azmk8s.io",
  "ips": null,
  "privado": true
}
jesse [ ~ ]$ 
