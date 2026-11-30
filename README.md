
[root@caddeapllx2898 p585600]# ls -la /opt/jboss-eap/standalone/deployments/
total 90964
drwxrwxr-x 2 jboss jboss       55 nov 30 15:32 .
drwxrwxr-x 8 jboss jboss       91 nov 25 14:27 ..
-rwxrw-rw- 1 jboss jboss 93140146 nov 30 15:32 sirta-ear.ear
-rw-r--r-- 1 jboss jboss     3836 nov 30 15:32 sirta-ear.ear.failed
[root@caddeapllx2898 p585600]# ls -la --time-style=full-iso /opt/jboss-eap/standalone/configuration/standalone-full-ha.xml
-rwxrwxr-x 1 jboss jboss 37803 2026-11-25 14:27:37.000000000 -0300 /opt/jboss-eap/standalone/configuration/standalone-full-ha.xml
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]# ls -la --time-style=full-iso /opt/jboss-eap/standalone/configuration/standalone-full-ha.xml
-rwxrwxr-x 1 jboss jboss 37803 2026-11-25 14:27:37.000000000 -0300 /opt/jboss-eap/standalone/configuration/standalone-full-ha.xml
[root@caddeapllx2898 p585600]# grep -c -E "OracleSirtaDS|jaas-sirta|SidConnectionFactory" /opt/jboss-eap/standalone/configuration/standalone-full-ha.xml
0
[root@caddeapllx2898 p585600]#
