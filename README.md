
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc get virtualservice vs-sispi-batch-resolve-pendencia-des -n sispi-des \
>   -o jsonpath='{.metadata.creationTimestamp}{"\n"}{range .metadata.managedFields[*]}{.manager}{" "}{.time}{"\n"}{end}'
2026-12-21T18:12:25Z
oc 2026-12-21T18:12:24Z
-sh-4.2$
-sh-4.2$
-sh-4.2$
