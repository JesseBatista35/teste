
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ P=simov-imoveiscaixa-backend-tqs-6-b2gff; NS=simov-tqs
-sh-4.2$ oc exec -n $NS $P -- bash -c 'timeout 5 bash -c "</dev/tcp/10.116.93.230/21153" && echo OK || echo FALHA'
FALHA
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc exec -n $NS $P -- curl -sv --connect-timeout 5 telnet://10.116.93.230:21153 </dev/null
* Rebuilt URL to: telnet://10.116.93.230:21153/
*   Trying 10.116.93.230...
* TCP_NODELAY set
* Connection timed out after 5000 milliseconds
* Closing connection 0
command terminated with exit code 28
-sh-4.2$ oc exec -n $NS $P -- env | grep -iE 'movdb|server=|connection|data source|ASPNETCORE'
DB_CATALOG=MOVDB004
DB_SERVER=10.116.93.230,21153
DB_USER_ID=SMOVDB01
ASPNETCORE_URLS=http://*:8080
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc exec -n $NS $P -- sh -c 'grep -rilE "movdb003|server=" /opt/app-root/app /opt/app-root/src 2>/dev/null'
/opt/app-root/app/Microsoft.Data.SqlClient.dll
/opt/app-root/app/Swashbuckle.AspNetCore.SwaggerUI.dll
/opt/app-root/app/cs/Microsoft.Data.SqlClient.resources.dll
/opt/app-root/app/de/Microsoft.Data.SqlClient.resources.dll
/opt/app-root/app/es/Microsoft.Data.SqlClient.resources.dll
/opt/app-root/app/fr/Microsoft.Data.SqlClient.resources.dll
/opt/app-root/app/it/Microsoft.Data.SqlClient.resources.dll
/opt/app-root/app/ja/Microsoft.Data.SqlClient.resources.dll
/opt/app-root/app/ko/Microsoft.Data.SqlClient.resources.dll
/opt/app-root/app/pl/Microsoft.Data.SqlClient.resources.dll
/opt/app-root/app/pt-BR/Microsoft.Data.SqlClient.resources.dll
/opt/app-root/app/ru/Microsoft.Data.SqlClient.resources.dll
/opt/app-root/app/runtimes/unix/lib/net8.0/Microsoft.Data.SqlClient.dll
/opt/app-root/app/runtimes/win/lib/net8.0/Microsoft.Data.SqlClient.dll
/opt/app-root/app/tr/Microsoft.Data.SqlClient.resources.dll
/opt/app-root/app/zh-Hans/Microsoft.Data.SqlClient.resources.dll
/opt/app-root/app/zh-Hant/Microsoft.Data.SqlClient.resources.dll
command terminated with exit code 2
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc get dc simov-imoveiscaixa-backend-tqs -n $NS -o yaml | grep -iE -A3 'movdb|connection|secretKeyRef|configMapKeyRef|envFrom'
                      f:secretKeyRef: {}
                  k:{"name":"DB_POOL_SIZE"}:
                    .: {}
                    f:name: {}
--
                      f:secretKeyRef: {}
                  k:{"name":"SIMOV_CLIENT_ID"}:
                    .: {}
                    f:name: {}
--
          value: MOVDB004
        - name: DB_POOL_SIZE
          value: "20"
        - name: DB_SERVER
--
          value: SMOVDB01
        - name: ELASTIC_APM_ENVIRONMENT
          value: tqs
        - name: ELASTIC_APM_GLOBAL_LABELS
--
            secretKeyRef:
              key: DB_PASSWORD
              name: simov-imoveiscaixa-backend-tqs
        - name: SIMOV_APIKEY
--
            secretKeyRef:
              key: SIMOV_APIKEY
              name: simov-imoveiscaixa-backend-tqs
        image: default-route-openshift-image-registry.apps.produtos4.caixa/build-images-ads/simov-imoveiscaixa-backend:1.11.0.3
-sh-4.2$
