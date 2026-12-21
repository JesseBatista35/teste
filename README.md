oc patch quota quota-resources -n sineb-des --type=merge -p '{"spec":{"hard":{"pods":"16"}}}'


oc get quota quota-resources -n sineb-des



oc rollout history dc/sineb-frontend-des -n sineb-des | tail -3
oc rollout latest dc/sineb-backend-des -n sineb-des
oc rollout latest dc/sineb-frontend-des -n sineb-des
