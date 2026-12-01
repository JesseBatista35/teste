oc set volume dc/sitch-jsf-backend-des -n sitch-des
oc get pvc,pv -n sitch-des | grep -i sitch
POD=$(oc get pods -n sitch-des --no-headers | grep sitch-jsf-backend-des | grep -v deploy | grep Running | awk '{print $1}' | tail -1)
oc rsh -n sitch-des $POD df -h /sitch /sistemas/SITCH
