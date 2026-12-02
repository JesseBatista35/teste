
-sh-4.1$
-sh-4.1$
-sh-4.1$
-sh-4.1$ sudo su - jboss
[sudo] password for p585600:
[jboss@sbrdeapllx0001 ~]$
[jboss@sbrdeapllx0001 ~]$
[jboss@sbrdeapllx0001 ~]$
[jboss@sbrdeapllx0001 ~]$
[jboss@sbrdeapllx0001 ~]$ cd $JBOSS_HOME/domain/configuration
-bash: cd: /domain/configuration: No such file or directory
[jboss@sbrdeapllx0001 ~]$
[jboss@sbrdeapllx0001 ~]$
[jboss@sbrdeapllx0001 ~]$ grep -A2 '<domain-controller>' host*.xml
grep: host*.xml: No such file or directory
[jboss@sbrdeapllx0001 ~]$
[jboss@sbrdeapllx0001 ~]$
[jboss@sbrdeapllx0001 ~]$
[jboss@sbrdeapllx0001 ~]$
[jboss@sbrdeapllx0001 ~]$ grep -n 'SICCR_PJ_TESTE_MOCK_RETORNO_SICLI\|SICCR_PJ_IS_SICLI_REST_MOCK' domain.xml
[jboss@sbrdeapllx0001 ~]$
[jboss@sbrdeapllx0001 ~]$
[jboss@sbrdeapllx0001 ~]$
[jboss@sbrdeapllx0001 ~]$ awk '/<server-group name=/{sg=$0} /SICCR_PJ_(TESTE_MOCK_RETORNO_SICLI|IS_SICLI_REST_MOCK)/{print NR": "sg; print "    "$0}' domain.xml
[jboss@sbrdeapllx0001 ~]$
[jboss@sbrdeapllx0001 ~]$
[jboss@sbrdeapllx0001 ~]$
[jboss@sbrdeapllx0001 ~]$
[jboss@sbrdeapllx0001 ~]$




