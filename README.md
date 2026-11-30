oc get node ceadecldlx053.nprd.caixa -o jsonpath='{.metadata.annotations}' | tr ',' '\n' | grep -iE "ip|addr|cidr"
