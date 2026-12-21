oc get virtualservice vs-sispi-batch-resolve-pendencia-des -n sispi-des \
  -o jsonpath='{.metadata.creationTimestamp}{"\n"}{range .metadata.managedFields[*]}{.manager}{" "}{.time}{"\n"}{end}'
