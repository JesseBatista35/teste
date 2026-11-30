az login
az account set --subscription c1cc33e3-506b-4e6b-bba9-d51fe3a3d799
az aks get-credentials -g rg-pla-nprd -n aks-pla-nprd
kubelogin convert-kubeconfig -l azurecli
kubectl get ingress -A | grep -i gestao-canais

<img width="730" height="887" alt="image" src="https://github.com/user-attachments/assets/eca3cecc-0ce5-4a6a-98ef-d81e02170d5d" />



<img width="730" height="887" alt="image" src="https://github.com/user-attachments/assets/7bb4f9a7-a591-4aa4-b1fe-dfcb1277def0" />


cara nao tenh oacesso acho que essa demanda tem que ir para o time de nuvem
