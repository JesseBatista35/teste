Checking deployment config triggers and rolling out manually.

Não subiu pod novo porque o DC provavelmente não tem o trigger de ConfigChange, ou está pausado. Isso é comum quando quem faz o deploy é a release. O volume foi gravado no DC, só falta disparar o rollout.

bash
# 1. Confirmar que o volume entrou e ver triggers/pausa
oc get dc sitch-jsf-backend-des -n sitch-des -o jsonpath='{.spec.paused}{"\n"}{.spec.triggers}{"\n"}'
oc set volume dc/sitch-jsf-backend-des -n sitch-des

# 2. Disparar o rollout
oc rollout latest dc/sitch-jsf-backend-des -n sitch-des
Se o primeiro comando mostrar true (DC pausado), rode oc rollout resume dc/sitch-jsf-backend-des -n sitch-des antes do rollout latest.
O oc set volume sem --add lista os volumes. O sitch-jsf-backend-siccp-des → /sitch tem que aparecer ali.

Depois acompanhe e valide:

bash
oc get pods -n sitch-des -w
# quando o -132-xxxx estiver 1/1:
POD=$(oc get pods -n sitch-des --no-headers | awk '/sitch-jsf-backend-des-132-/ && !/deploy/ {print $1}')
oc rsh -n sitch-des $POD sh -c 'df -h /sitch /sistemas/SITCH; touch /sitch/teste_esteira && echo ESCRITA OK && rm -f /sitch/teste_esteira'

Se o DC não tiver trigger de ConfigChange, quase certamente é a release que aplica o DC. Isso reforça o ponto de incluir o volume /sitch na release, senão o próximo deploy remove o volume.
