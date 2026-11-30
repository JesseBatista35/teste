Skip to main content
projetos
/
Caixa
/
Repos
/
Files
/

SIRTA-config
Search








SIRTA-config

configuration
vault-des
VAULT.dat
vaultcaixa.keystore
vault-prd
saida.txt
VAULT.dat
vaultcaixa.keystore
jboss-custom.cli
jboss-deployments
jboss-modules-custom
README.md
standalone-full-ha.xml
standalone.conf
vhost.conf

SIRTA_EAP74-VM

/
jboss-deployments
jboss-deployments

Edit

Contents
History
Compare
Blame

123
group_id:artifact_id:version:extension
com.ibm.mq:wmq.jmsra:9.9:rar
oracle:ojdbc:6:jar
Showing 11 items.

Finished loading items

Expanded

Searching...

Showing 9 filtered items.

Showing 9 filtered items.

Collapsed




esse estrutra da config ta cerrra?



[root@caddeapllx2898 deployments]#
[root@caddeapllx2898 deployments]#
[root@caddeapllx2898 deployments]#
[root@caddeapllx2898 deployments]# cd /opt/jboss-eap/standalone/configuration/
[root@caddeapllx2898 configuration]#
[root@caddeapllx2898 configuration]#
[root@caddeapllx2898 configuration]#
[root@caddeapllx2898 configuration]# grep -c -E "OracleSirtaDS|jaas-sirta|SidConnectionFactory|wmq" standalone-full-ha.xml
0
[root@caddeapllx2898 configuration]#
[root@caddeapllx2898 configuration]#
[root@caddeapllx2898 configuration]# ls -la standalone_xml_history/ ; ls -la *.cli *.properties 2>/dev/null
total 224
drwxrwxr-x 4 jboss jboss  4096 nov 30 14:50 .
drwxrwxr-x 3 jboss jboss  4096 nov 30 14:52 ..
drwxrwxr-x 2 jboss jboss    39 nov 30 14:50 current
drwxrwxr-x 2 jboss jboss     6 nov 25 14:27 snapshot
-rwxrwxr-x 1 jboss jboss 29987 nov 25 14:27 standalone.boot.xml
-rwxrwxr-x 1 jboss jboss 37803 nov 25 14:27 standalone-full-ha.boot.xml
-rwxrwxr-x 1 jboss jboss 37803 nov 25 14:27 standalone-full-ha.initial.xml
-rw-r--r-- 1 jboss jboss 37803 nov 30 14:50 standalone-full-ha.last.xml
-rwxrwxr-x 1 jboss jboss 29987 nov 25 14:27 standalone.initial.xml
-rwxrwxr-x 1 jboss jboss 29987 nov 25 14:27 standalone.last.xml
-rwxrwxr-x 1 jboss jboss  711 nov 25 14:27  application-roles.properties
-rwxrwxr-x 1 jboss jboss  935 nov 25 14:27  application-users.properties
-rwxrwxr-x 1 jboss jboss 1510 nov 30 14:32  logging.properties
-rwxrwxr-x 1 jboss jboss  669 nov 25 14:27  mgmt-groups.properties
-rwxrwxr-x 1 jboss jboss 1111 nov 25 14:27  mgmt-users.properties
[root@caddeapllx2898 configuration]#
[root@caddeapllx2898 configuration]#
[root@caddeapllx2898 configuration]#
[root@caddeapllx2898 configuration]#
[root@caddeapllx2898 configuration]# mkdir -p /opt/jboss-eap/modules/com/oracle/main
[root@caddeapllx2898 configuration]#
[root@caddeapllx2898 configuration]#
[root@caddeapllx2898 configuration]# cp /opt/jboss-eap/modules/system/layers/base/oracle/main/* /opt/jboss-eap/modules/com/oracle/main/
[root@caddeapllx2898 configuration]# chown -R jboss:jboss /opt/jboss-eap/modules/com
[root@caddeapllx2898 configuration]#
[root@caddeapllx2898 configuration]#
[root@caddeapllx2898 configuration]#
[root@caddeapllx2898 configuration]# cp wmq.jmsra-9.9.rar /opt/jboss-eap/standalone/deployments/wmq.jmsra.rar
cp: não foi possível obter estado de 'wmq.jmsra-9.9.rar': Arquivo ou diretório inexistente
[root@caddeapllx2898 configuration]#
[root@caddeapllx2898 configuration]#
[root@caddeapllx2898 configuration]# chown jboss:jboss /opt/jboss-eap/standalone/deployments/wmq.jmsra.rar
chown: não foi possível acessar '/opt/jboss-eap/standalone/deployments/wmq.jmsra.rar': Arquivo ou diretório inexistente
[root@caddeapllx2898 configuration]#

