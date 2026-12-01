
[root@caddeapllx2854 ~]#
[root@caddeapllx2854 ~]# vi /opt/jboss-eap/bin/standalone.conf
[root@caddeapllx2854 ~]#
[root@caddeapllx2854 ~]#
[root@caddeapllx2854 ~]#
[root@caddeapllx2854 ~]#
[root@caddeapllx2854 ~]#
[root@caddeapllx2854 ~]# tail -3 /opt/jboss-eap/bin/standalone.conf
# Necessario para o login do SIGSJ-internet carregar a libSenhasSIIBC.so em /apl/sigsj/lib
JAVA_OPTS="$JAVA_OPTS -Djava.library.path=/apl/sigsj/lib"
JAVA_OPTS="$JAVA_OPTS -Dfile.encoding=ISO-8859-1 -Dsun.jnu.encoding=ISO-8859-1"
[root@caddeapllx2854 ~]#
[root@caddeapllx2854 ~]#
[root@caddeapllx2854 ~]#
[root@caddeapllx2854 ~]# systemctl restart jboss-eap-standalone
[root@caddeapllx2854 ~]# ps -ef | grep java | grep -i jboss | grep -o "file.encoding=[^ ]*"
file.encoding=ISO-8859-1
[root@caddeapllx2854 ~]#
[root@caddeapllx2854 ~]#
[root@caddeapllx2854 ~]#
