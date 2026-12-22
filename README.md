bash
oc scale dc/sideo-backend-des5-des dc/sideo-frontend-des4-des dc/sideo-frontend-des5-des --replicas=1 -n sideo-des
sleep 90
oc get pods -n sideo-des | grep -E 'des4|des5' | grep -v deploy
