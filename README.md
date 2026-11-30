
[root@caddeapllx2898 deployments]#
[root@caddeapllx2898 deployments]# hostname -I
10.116.202.84
[root@caddeapllx2898 deployments]#
[root@caddeapllx2898 deployments]#
[root@caddeapllx2898 deployments]#
[root@caddeapllx2898 deployments]# ls -la --time-style=full-iso /opt/jboss-eap/standalone/configuration/standalone-full-ha.xml
-rw-r--r-- 1 jboss jboss 37803 2026-11-30 14:50:54.289669119 -0300 /opt/jboss-eap/standalone/configuration/standalone-full-ha.xml
[root@caddeapllx2898 deployments]#
[root@caddeapllx2898 deployments]#
[root@caddeapllx2898 deployments]#
[root@caddeapllx2898 deployments]# grep -c -E "OracleSirtaDS|jaas-sirta|SidConnectionFactory" /opt/jboss-eap/standalone/configuration/standalone-full-ha.xml
0
[root@caddeapllx2898 deployments]#
[root@caddeapllx2898 deployments]#
[root@caddeapllx2898 deployments]#
[root@caddeapllx2898 deployments]# ps -o lstart= -p $(pgrep -f jboss-modules.jar)
Mon Nov 30 14:32:17 2026
[root@caddeapllx2898 deployments]#
[root@caddeapllx2898 deployments]#
[root@caddeapllx2898 deployments]#
[root@caddeapllx2898 deployments]#
