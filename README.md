oc rollout status dc/sineb-backend-des -n sineb-des
oc rollout status dc/sineb-frontend-des -n sineb-des
oc get pods -n sineb-des | grep -E 'sineb-(backend|frontend)-des'
