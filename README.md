$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ D=simov-imoveiscaixa-backend-des-334-djgpn
-sh-4.2$ oc exec -n simov-des $D -- env | grep -E 'DB_SERVER|DB_CATALOG|DB_USER_ID'
DB_SERVER=10.116.93.230,21153
DB_CATALOG=MOVDB004
DB_USER_ID=SMOVDB01
-sh-4.2$ oc exec -n simov-des $D -- curl -sv --connect-timeout 5 telnet://10.116.93.230:21153 </dev/null
* Rebuilt URL to: telnet://10.116.93.230:21153/
*   Trying 10.116.93.230...
* TCP_NODELAY set
* Connected to 10.116.93.230 (10.116.93.230) port 21153 (#0)

