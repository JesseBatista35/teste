
drwxr-xr-x 3 root root 18 2026-11-30 17:19:52.142224230 -0300 .
drwxr-xr-x 3 root root 16 2026-11-30 17:19:52.142224230 -0300 ..
drwxr-xr-x 2 root root 53 2026-11-30 17:19:52.154224078 -0300 main

/opt/jboss-eap/modules/com/ibm/mq/main:
total 16780
drwxr-xr-x 2 root root       53 2026-11-30 17:19:52.154224078 -0300 .
drwxr-xr-x 3 root root       18 2026-11-30 17:19:52.142224230 -0300 ..
-rw-r--r-- 1 root root      193 2026-11-30 17:19:52.163223964 -0300 module.xml
-rw-r--r-- 1 root root 17178492 2026-11-30 17:19:52.154224078 -0300 wmq.jmsra-9.4.1.0.rar

/opt/jboss-eap/modules/com/oracle:
total 0
drwxr-xr-x 2 jboss jboss  6 2026-12-01 09:36:48.548443452 -0300 .
drwxr-xr-x 4 jboss jboss 31 2026-11-30 17:19:52.142224230 -0300 ..
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]# find /opt/jboss-eap/modules/com -name module.xml -exec echo "== {}" \; -exec cat {} \;
== /opt/jboss-eap/modules/com/ibm/mq/main/module.xml
<?xml version='1.0' encoding='UTF-8'?>

<module xmlns="urn:jboss:module:1.1" name="com.ibm.mq">

    <resources>
        <resource-root path="wmq.jmsra-9.4.1.0.rar"/>
    </resources>
</module>[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#
