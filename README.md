Da própria VM, com oc logado no cluster:

bash
P=simov-imoveiscaixa-backend-tqs-6-b2gff; NS=simov-tqs

# 1) Conectividade ao MOVDB004 a partir do pod
oc exec -n $NS $P -- bash -c 'timeout 5 bash -c "</dev/tcp/10.116.93.230/21153" && echo OK || echo FALHA'

Se a imagem não tiver bash, use:

bash
oc exec -n $NS $P -- curl -sv --connect-timeout 5 telnet://10.116.93.230:21153 </dev/null

(Connected to = OK; timeout = bloqueado)

bash
# 2) Variáveis de conexão do container
oc exec -n $NS $P -- env | grep -iE 'movdb|server=|connection|data source|ASPNETCORE'

# 3) appsettings dentro do container (app .NET S2I fica em /opt/app-root/app)
oc exec -n $NS $P -- sh -c 'grep -rilE "movdb003|server=" /opt/app-root/app /opt/app-root/src 2>/dev/null'

# 4) O que vem do DeploymentConfig (env, secrets e configmaps montados)
oc get dc simov-imoveiscaixa-backend-tqs -n $NS -o yaml | grep -iE -A3 'movdb|connection|secretKeyRef|configMapKeyRef|envFrom'

Também dá para usar a aba Terminal do pod no console do OKD. Ela já abre dentro do container, e lá servem os comandos originais.

Com a saída do 1 e do 2/3 a gente sabe se é bloqueio de egress do simov-tqs ou se a string do movdb003 aponta para outro host.
