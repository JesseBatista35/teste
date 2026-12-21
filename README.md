
-rw-r--r-- 1 jboss jboss       13 dez 21 14:40 framework.jar.deployed
-rwxrw-rw- 1 jboss jboss 18236944 dez 21 14:40 opi-relatorio.war
-rw-r--r-- 1 jboss jboss       17 dez 21 14:40 opi-relatorio.war.deployed
-rwxrwxr-x 1 jboss jboss     8888 jun 23  2021 README.txt
-rw-r--r-- 1 jboss jboss 20404161 dez 21 14:40 wmq.jmsra.rar
-rw-r--r-- 1 jboss jboss       13 dez 21 14:40 wmq.jmsra.rar.deployed
[root@caddeapllx2770 p585600]# grep ' ERROR ' $LOG | cut -c1-250 | sort -k5 | uniq -c -f4 | head -n 20
curl -s -o /dev/null -w '%{http_code}\n' http://localhost:8080/opi-relatorio/
      2 2026-12-21 14:41:08,481 ERROR [stderr] (MSC service thread 1-1)
      1 2026-12-21 14:41:08,481 ERROR [stderr] (MSC service thread 1-1) --------------------------------------------------------------------
      1 2026-12-21 14:41:08,481 ERROR [stderr] (MSC service thread 1-1) 21 de dezembro de 2026 14:41:08 BRT[MSC service thread 1-1] ResourceAdapterImpl
      1 2026-12-21 14:41:08,481 ERROR [stderr] (MSC service thread 1-1) AÇÃO:
      1 2026-12-21 14:41:08,461 ERROR [stderr] (MSC service thread 1-1) Could not initialize log file, java.nio.file.AccessDeniedException: mqjms.log.0.lck
      1 2026-12-21 14:41:08,481 ERROR [stderr] (MSC service thread 1-1) EXPLICAÇÃO:
      2 2026-12-21 14:41:08,481 ERROR [stderr] (MSC service thread 1-1) null
      1 2026-12-21 14:41:08,481 ERROR [stderr] (MSC service thread 1-1) Sistema de mensagens do WMQ: '9.3.3.0-p933-L230531'.
      2 2026-12-21 14:40:50,154 ERROR [stderr] (MSC service thread 1-4)
      1 2026-12-21 14:40:50,155 ERROR [stderr] (MSC service thread 1-4) --------------------------------------------------------------------
      1 2026-12-21 14:40:50,154 ERROR [stderr] (MSC service thread 1-4) 21 de dezembro de 2026 14:40:50 BRT[MSC service thread 1-4] ResourceAdapterImpl
      1 2026-12-21 14:40:50,155 ERROR [stderr] (MSC service thread 1-4) AÇÃO:
      1 2026-12-21 14:40:50,149 ERROR [stderr] (MSC service thread 1-4) Could not initialize log file, java.nio.file.AccessDeniedException: mqjms.log.0.lck
      1 2026-12-21 14:40:50,155 ERROR [stderr] (MSC service thread 1-4) EXPLICAÇÃO:
      2 2026-12-21 14:40:50,155 ERROR [stderr] (MSC service thread 1-4) null
      1 2026-12-21 14:40:50,154 ERROR [stderr] (MSC service thread 1-4) Sistema de mensagens do WMQ: '9.3.3.0-p933-L230531'.
200
[root@caddeapllx2770 p585600]#
