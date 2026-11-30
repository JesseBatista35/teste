for p in $(oc get pods -n sigpf-des -o name); do
  oc logs $p -n sigpf-des --all-containers --since=96h 2>/dev/null | grep -q "eh-credito" && echo "$p"
done
