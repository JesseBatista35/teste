
[root@caddeapllx2854 ~]#
[root@caddeapllx2854 ~]#
[root@caddeapllx2854 ~]# tail -15 /opt/jboss-eap/bin/standalone.conf

# Uncomment this in order to be able to run WildFly on FreeBSD
# when you get "epoll_create function not implemented" message in dmesg output
#JAVA_OPTS="$JAVA_OPTS -Djava.nio.channels.spi.SelectorProvider=sun.nio.ch.PollSelectorProvider"

# enable garbage collection logging if not set in environment differently
if [ "x$GC_LOG" = "x" ]; then
   GC_LOG="true"
else
   echo "GC_LOG set in environment to $GC_LOG"
fi

# SIGSJ - lib nativa SenhasSIIBC (criptografia SIPER/SIROT)
# Necessario para o login do SIGSJ-internet carregar a libSenhasSIIBC.so em /apl/sigsj/lib
JAVA_OPTS="$JAVA_OPTS -Djava.library.path=/apl/sigsj/lib"[root@caddeapllx2854 ~]#
[root@caddeapllx2854 ~]#
[root@caddeapllx2854 ~]#
[root@caddeapllx2854 ~]#
[root@caddeapllx2854 ~]# systemctl list-units --type=service | grep -i jboss
  jboss-eap-standalone.service       loaded active running JBoss EAP Systemctl - STANDALONE
[root@caddeapllx2854 ~]#
[root@caddeapllx2854 ~]#
[root@caddeapllx2854 ~]#
[root@caddeapllx2854 ~]#
[root@caddeapllx2854 ~]# systemctl restart jboss-eap-standalone
[root@caddeapllx2854 ~]# ps -ef | grep java | grep -i jboss | grep -o "file.encoding=[^ ]*"
[root@caddeapllx2854 ~]#
[root@caddeapllx2854 ~]#
[root@caddeapllx2854 ~]#
