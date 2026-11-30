# Em qual nó cada pod que falhou caiu, e com qual erro
oc get events -n sigcb-des --field-selector reason=FailedMount \
  -o custom-columns=POD:.involvedObject.name,NODE:.source.host,MSG:.message | cut -c1-220

# IPs dos workers (o que funciona e os que falham)
oc get nodes -o wide | grep -E "ceadecldlx(047|053)"

# IPs que o SmartConnect devolve (rode várias vezes)
for i in 1 2 3 4 5 6; do nslookup nfsctcnprd.ctc.caixa | grep -A1 Name | grep Address; done
