
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]# rm -rf /root/ojscb6-bkp/ /opt/jboss-eap/modules/com/ibm/
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]# curl -m 10 -s -o /dev/null -w "%{http_code}\n" http://10.122.154.12/deploy/node_exporter
000
[root@caddeapllx2898 p585600]# nc -zv -w 5 10.122.154.12 80
bash: nc: comando não encontrado
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]# timeout 5 bash -c '</dev/tcp/10.122.154.12/80' && echo ABERTA || echo BLOQUEADA
BLOQUEADA
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]# curl -m 10 -s -o /dev/null -w "%{http_code}\n" http://10.122.154.12/deploy/node_exporter
000
[root@caddeapllx2898 p585600]#
