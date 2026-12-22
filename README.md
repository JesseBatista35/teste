1. No cluster OKD4

Confirme o nome e o namespace:

bash
oc get dc,deploy -A | grep -i siacc

Com eles em mãos (troque dc por deploy se for Deployment):

bash
NS=<namespace>
APP=<nome-da-app>

oc get pods -n $NS | grep -i $APP
oc set volume dc/$APP -n $NS
oc set env dc/$APP -n $NS --list | grep -iE 'mq|key|trust|ssl|cert' | sed -E '/pass|senha|pwd|secret/I s/=.*/=***/'
oc get secret -n $NS
