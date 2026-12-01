
[p585600@caddeapllx955 ~]$
[p585600@caddeapllx955 ~]$ timeout 5 bash -c '</dev/tcp/10.122.154.12/80' && echo ABERTA || echo BLOQUEADA
BLOQUEADA
[p585600@caddeapllx955 ~]$ curl -m 10 -s -o /dev/null -w "%{http_code}\n" http://10.122.154.12/deploy/node_exporter
000
[p585600@caddeapllx955 ~]$
