1. Veja o histórico e o deployer pod

bash
oc get rc -n sidis-des | grep sidis-internet-backend-des
oc get pods -n sidis-des | grep 337
oc logs sidis-internet-backend-des-337-deploy -n sidis-des   # se o pod deployer ainda existir
oc describe rc sidis-internet-backend-des-337 -n sidis-des

2. Veja quais init containers o DC tem hoje

bash
oc get dc sidis-internet-backend-des -n sidis-des -o jsonpath='{range .spec.template.spec.initContainers[*]}{.name}{"\t"}{.image}{"\n"}{end}'

Se aparecer algum init que não existia no RC 333, ele é o principal suspeito. Para comparar com o 333:

bash
oc get rc sidis-internet-backend-des-333 -n sidis-des -o jsonpath='{.spec.template.spec.initContainers[*].name}'

3. A forma mais garantida: pegar a falha ao vivo

Rode a release de novo (ou oc rollout latest dc/sidis-internet-backend-des -n sidis-des). Num segundo terminal, acompanhe:

bash
oc get pods -n sidis-des -w

Assim que o pod novo aparecer em Init:0/N ou PodInitializing, troque <pod> pelo nome dele e rode:

bash
oc describe pod <pod> -n sidis-des | sed -n '/Init Containers/,/Containers:/p;/Events/,$p'
oc logs <pod> -c <nome-do-init> -n sidis-des

Aí aparece qual init container travou e por quê: timeout no BeyondTrust, FailedMount ou pull de imagem.
