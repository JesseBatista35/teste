
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc logs <pod-transferegov-backend> -n sidcx-des | grep -E "ORA-|health|started in" | tail -10
-sh: pod-transferegov-backend: Arquivo ou diretório não encontrado
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc get pods
NAME                                           READY     STATUS      RESTARTS   AGE
sidcx-backend-quarkus-des-450-deploy           0/1       Completed   0          5d2h
sidcx-backend-quarkus-des-451-deploy           0/1       Completed   0          3h21m
sidcx-backend-quarkus-des-451-dnxss            0/1       Running     0          140m
sidcx-backend-quarkus-des-456-deploy           0/1       Error       0          139m
sidcx-backend-quarkus-des-458-deploy           0/1       Error       0          68m
sidcx-backend-remanejamento-des-2-deploy       0/1       Completed   0          11d
sidcx-backend-remanejamento-des-3-deploy       0/1       Completed   0          11d
sidcx-backend-remanejamento-des-3-vjc6p        1/1       Running     0          11d
sidcx-frontend-des-775-deploy                  0/1       Completed   0          141m
sidcx-frontend-des-776-deploy                  0/1       Completed   0          67m
sidcx-frontend-des-776-mhb8j                   2/2       Running     0          67m
sidcx-host-des-10-58wj7                        2/2       Running     0          11d
sidcx-host-des-10-deploy                       0/1       Completed   0          11d
sidcx-host-des-9-deploy                        0/1       Completed   0          17d
sidcx-mf-remanejamento-des-1-deploy            0/1       Completed   0          11d
sidcx-mf-remanejamento-des-1-lscx4             2/2       Running     0          11d
sidcx-transferegov-api-des-315-deploy          0/1       Completed   0          18d
sidcx-transferegov-api-des-316-deploy          0/1       Completed   0          18d
sidcx-transferegov-api-des-316-z5txk           1/1       Running     0          18d
sidcx-transferegov-backend-des-110-deploy      0/1       Completed   0          13d
sidcx-transferegov-backend-des-111-7p8v7       0/1       Running     0          13d
sidcx-transferegov-backend-des-111-deploy      0/1       Completed   0          13d
sidcx-transferegov-microfront-des-112-deploy   0/1       Completed   0          13d
sidcx-transferegov-microfront-des-113-9kj92    2/2       Running     0          13d
sidcx-transferegov-microfront-des-113-deploy   0/1       Completed   0          13d
sidcx-zosconnproxy-des-2-deploy                0/1       Completed   0          104d
sidcx-zosconnproxy-des-3-8bl25                 2/2       Running     0          104d
sidcx-zosconnproxy-des-3-deploy                0/1       Completed   0          104d
-sh-4.2$
