oc describe rc sigpd-frontend-tqs-86 -n sigpd-tqs
oc get events -n sigpd-tqs --sort-by=.lastTimestamp | grep -iE "FailedCreate|quota|forbidden"
oc describe quota -n sigpd-tqs
oc describe limitrange -n sigpd-tqs
oc get pods -n sigpd-tqs
