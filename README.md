
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc get pdos -n sigaq-des | grep sigaq-api-gestao-documental
error: the server doesn't have a resource type "pdos"
-sh-4.2$ oc get pods -n sigaq-des | grep sigaq-api-gestao-documental
sigaq-api-gestao-documental-des-59-deploy   0/1       Completed   0               10d
sigaq-api-gestao-documental-des-60-deploy   0/1       Completed   0               10d
sigaq-api-gestao-documental-des-60-tsrtl    1/1       Running     27 (3d3h ago)   3d5h
sigaq-api-gestao-documental-des-61-deploy   0/1       Error       0               5d21h
sigaq-api-gestao-documental-des-62-deploy   0/1       Error       0               5d21h
sigaq-api-gestao-documental-des-63-deploy   0/1       Error       0               5d2h
sigaq-api-gestao-documental-des-64-deploy   0/1       Error       0               5d
sigaq-api-gestao-documental-des-65-deploy   0/1       Error       0               81m
sigaq-api-gestao-documental-des-66-deploy   0/1       Error       0               64m
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc get events -n sigaq-des --sort-by=.lastTimestamp | tail -30
F1221 12:16:32.782787   19961 sorter.go:306] Field {.lastTimestamp} in *unstructured.Unstructured is an unsortable type: interface, err: unsortable type: <nil>
-sh-4.2$

