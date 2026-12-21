
[p585600@caddeapllx1908 ~]$
[p585600@caddeapllx1908 ~]$ LOGDIR=/logs/jboss/jboss-eap/standalone/sisaq-web
ls -ltr $LOGDIR/
sudo tar czf /tmp/sisaq-web_server_log_$(date +%Y%m%d).tar.gz -C $LOGDIR server.log
sudo chmod 644 /tmp/sisaq-web_server_log_$(date +%Y%m%d).tar.gz
ls -lh /tmp/sisaq-web_server_log_*.tar.gz
total 244
-rw-r--r-- 1 jboss jboss     0 dez  8 11:16 audit.log
-rw-r--r-- 1 root  root   3341 dez  9 15:40 server.log.2026-12-08.gz
-rw-r--r-- 1 jboss jboss  8091 dez  9 15:46 server.log.2026-12-09.gz
-rw-r--r-- 1 jboss jboss 47537 dez 11 15:55 server.log.2026-12-11.gz
-rw-r--r-- 1 root  root   3340 dez 16 14:25 server.log.2026-12-14.gz
-rw-r--r-- 1 root  root   3342 dez 18 15:15 server.log.2026-12-16.gz
-rw-r--r-- 1 jboss jboss 43280 dez 18 15:21 backupgc.log.current
-rw-r--r-- 1 jboss jboss 42039 dez 18 15:21 server.log
-rw-r--r-- 1 root  root  32276 dez 18 15:21 console-stdout.log
-rw-r--r-- 1 jboss jboss 55388 dez 21 10:10 gc.log.0.current

Presumimos que você recebeu as instruções de sempre do administrador
de sistema local. Basicamente, resume-se a estas três coisas:

    #1) Respeite a privacidade dos outros.
    #2) Pense antes de digitar.
    #3) Com grandes poderes vêm grandes responsabilidades.

Por motivos de segurança, a senha que você digitar não será visível.

[sudo] senha para p585600:
-rw-r--r-- 1 root root 8,1K dez 21 15:35 /tmp/sisaq-web_server_log_20261221.tar.gz
[p585600@caddeapllx1908 ~]$
[p585600@caddeapllx1908 ~]$
[p585600@caddeapllx1908 ~]$
[p585600@caddeapllx1908 ~]$ scp p585600@caddeapllx1908.agil.nprd.caixa.gov.br:/tmp/sisaq-web_server_log_*.tar.gz .
The authenticity of host 'caddeapllx1908.agil.nprd.caixa.gov.br (10.116.198.172)' can't be established.
ED25519 key fingerprint is SHA256:W2i1ehqs2O9wR3yyq7zPiGm3LWI5hcvo2xnChU3ovTA.
This key is not known by any other names.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added 'caddeapllx1908.agil.nprd.caixa.gov.br' (ED25519) to the list of known hosts.
p585600@caddeapllx1908.agil.nprd.caixa.gov.br's password:
sisaq-web_server_log_20261221.tar.gz                                                                                                                                              100% 8235    22.4MB/s   00:00
[p585600@caddeapllx1908 ~]$
[p585600@caddeapllx1908 ~]$
[p585600@caddeapllx1908 ~]$
