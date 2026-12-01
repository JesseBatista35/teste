curl -m 10 -s -o /dev/null -w "%{http_code}\n" http://10.122.154.12/deploy/node_exporter
nc -zv -w 5 10.122.154.12 80
