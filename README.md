}
jesse [ ~ ]$ az aks command result -g rg-pla-nprd -n aks-pla-nprd -i f8b46667ca1a4c718694be70d6e2528a
command failed with reason: Unschedulable - 0/9 nodes are available: 9 node(s) had untolerated taint(s). no new claims to deallocate, preemption: 0/9 nodes are available: 9 Preemption is not helpful for scheduling.
jesse [ ~ ]$ az aks show -g rg-pla-nprd -n aks-pla-nprd --query "apiServerAccessProfile.disableRunCommand" -o tsv
jesse [ ~ ]$ 
