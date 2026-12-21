
[root@caddeapllx2770 p585600]#
[root@caddeapllx2770 p585600]#
[root@caddeapllx2770 p585600]#
[root@caddeapllx2770 p585600]#
[root@caddeapllx2770 p585600]#
[root@caddeapllx2770 p585600]#
[root@caddeapllx2770 p585600]#
[root@caddeapllx2770 p585600]#
[root@caddeapllx2770 p585600]# LOG=/logs/jboss/jboss-eap/standalone/siopi-relatorio-des1/server.log
[root@caddeapllx2770 p585600]# grep -E 'WFLYSRV0025|WFLYSRV0026' $LOG | tail -n 2
grep -E 'WFLYSRV0010|WFLYSRV0016|WFLYCTL0013|WFLYCTL0186' $LOG | tail -n 20
grep -c ' ERROR ' $LOG
ls -l /opt/jboss-eap/standalone/deployments/
2026-12-21 14:40:50,328 INFO  [org.jboss.as] (Controller Boot Thread) WFLYSRV0025: JBoss EAP 7.4.18.GA (WildFly Core 15.0.37.Final-redhat-00001) iniciado em 7715ms - Iniciado(s) 582 de serviços 782 (os serviços 359 estão lentos, passivos ou sob demanda)
2026-12-21 14:41:11,081 INFO  [org.jboss.as] (Controller Boot Thread) WFLYSRV0025: JBoss EAP 7.4.18.GA (WildFly Core 15.0.37.Final-redhat-00001) iniciado em 9741ms - Iniciado(s) 1108 de serviços 1308 (os serviços 363 estão lentos, passivos ou sob demanda)
2026-12-21 14:40:50,272 INFO  [org.jboss.as.server] (ServerService Thread Pool -- 44) WFLYSRV0010: "framework.jar" foi implantado (runtime-name: "framework.jar")
2026-12-21 14:40:50,272 INFO  [org.jboss.as.server] (ServerService Thread Pool -- 44) WFLYSRV0010: "wmq.jmsra.rar" foi implantado (runtime-name: "wmq.jmsra.rar")
2026-12-21 14:41:11,021 INFO  [org.jboss.as.server] (ServerService Thread Pool -- 44) WFLYSRV0010: "framework.jar" foi implantado (runtime-name: "framework.jar")
2026-12-21 14:41:11,021 INFO  [org.jboss.as.server] (ServerService Thread Pool -- 44) WFLYSRV0010: "wmq.jmsra.rar" foi implantado (runtime-name: "wmq.jmsra.rar")
2026-12-21 14:41:11,021 INFO  [org.jboss.as.server] (ServerService Thread Pool -- 44) WFLYSRV0010: "opi-relatorio.war" foi implantado (runtime-name: "opi-relatorio.war")
20
total 37828
-rw-r--r-- 1 jboss jboss    63527 dez 21 14:40 framework.jar
-rw-r--r-- 1 jboss jboss       13 dez 21 14:40 framework.jar.deployed
-rwxrw-rw- 1 jboss jboss 18236944 dez 21 14:40 opi-relatorio.war
-rw-r--r-- 1 jboss jboss       17 dez 21 14:40 opi-relatorio.war.deployed
-rwxrwxr-x 1 jboss jboss     8888 jun 23  2021 README.txt
-rw-r--r-- 1 jboss jboss 20404161 dez 21 14:40 wmq.jmsra.rar
-rw-r--r-- 1 jboss jboss       13 dez 21 14:40 wmq.jmsra.rar.deployed
[root@caddeapllx2770 p585600]#
