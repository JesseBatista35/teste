Comparar o DC de DES com o de TQS no cluster. Se o Roger mexeu direto no OpenShift, a diferença aparece aqui:
bash
for ns_app in "sipii-des sipii-jboss-internet-novo-des" "sipii-tqs sipii-jboss-internet-novo-tqs"; do
  set -- $ns_app
  echo "=== $1 ==="
  oc get dc "$2" -n "$1" -o jsonpath='{.spec.template.spec.containers[0].readinessProbe}{"\n"}{.spec.template.spec.containers[0].livenessProbe}{"\n"}{.spec.template.spec.containers[0].resources}{"\n"}{.spec.template.spec.volumes}{"\n"}'
  oc rollout history dc/"$2" -n "$1" | tail -5
done

Compare probes (path, porta, initialDelaySeconds), resources (CPU e memória), volumes e secrets.

Diagnóstico direto em TQS (rodar agora)
bash
NS=sipii-tqs; APP=sipii-jboss-internet-novo-tqs
oc get pods -n $NS -l name=$APP -o wide
POD=$(oc get pod -n $NS -l name=$APP --sort-by=.metadata.creationTimestamp -o name | tail -1)
oc describe $POD -n $NS | sed -n '/Events:/,$p'
oc get events -n $NS --sort-by=.lastTimestamp | tail -30
oc logs $POD -c $APP -n $NS --tail=200

O que olhar nos Events e o que cada caso indica:

Evento	Causa provável
Readiness probe failed	A probe está diferente da de DES, ou o JBoss em TQS demora mais (menos CPU, erro no datasource)
FailedMount	NFS ou secret de TQS faltando
FailedScheduling / exceeded quota	Falta cota no namespace sipii-tqs
ErrImagePull / ImagePullBackOff	Tag ou imagem errada para TQS
Pod em Init: travado	Container de init (por exemplo BeyondTrust) sem acesso

Se o oc logs mostrar o JBoss com WFLYSRV0025 ... started e mesmo assim o pod não ficar Ready, o problema está na probe. Aí é muito provável que o Roger tenha ajustado a probe ou o timeout em DES. Copie o mesmo ajuste para TQS, seja no DC, seja na task da release que aplica o template.

Se você colar a saída do describe e dos events, eu aponto a causa exata.
