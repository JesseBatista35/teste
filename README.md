oc get pods -n sitch-des -o wide
oc rsh -n sitch-des sitch-jsf-backend-des-134-hhkxq df -h /sitch /sistemas/SITCH

Se o rsh falhar de novo, veja se o pod está reiniciando:

bash
oc get pod sitch-jsf-backend-des-134-hhkxq -n sitch-des
oc logs sitch-jsf-backend-des-134-hhkxq -n sitch-des --tail=30
