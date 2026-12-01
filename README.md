
[root@caddeapllx2898 p585600]# ls -la /opt/jboss-eap/modules/com/oracle/jdbc/main/
total 3948
drwxr-xr-x 2 root root      51 dez  1 09:59 .
drwxr-xr-x 3 root root      18 dez  1 09:59 ..
-rw-r--r-- 1 root root     318 dez  1 09:59 module.xml
-rw-r--r-- 1 root root 4036257 dez  1 09:59 ojdbc8-12.2.0.1.jar
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]# cat /opt/jboss-eap/modules/com/oracle/jdbc/main/module.xml
<?xml version='1.0' encoding='UTF-8'?>

<module xmlns="urn:jboss:module:1.1" name="com.oracle.jdbc">

    <resources>
        <resource-root path="ojdbc8-12.2.0.1.jar"/>
    </resources>

    <dependencies>
        <module name="javax.api"/>
        <module name="javax.transaction.api"/>
    </dependencies>
</module>[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#




[root@caddeapllx2898 p585600]# ls -la /opt/jboss-eap/modules/com/oracle/jdbc/main/
total 3948
drwxr-xr-x 2 root root      51 dez  1 09:59 .
drwxr-xr-x 3 root root      18 dez  1 09:59 ..
-rw-r--r-- 1 root root     318 dez  1 09:59 module.xml
-rw-r--r-- 1 root root 4036257 dez  1 09:59 ojdbc8-12.2.0.1.jar
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]# cat /opt/jboss-eap/modules/com/oracle/jdbc/main/module.xml
<?xml version='1.0' encoding='UTF-8'?>

<module xmlns="urn:jboss:module:1.1" name="com.oracle.jdbc">

    <resources>
        <resource-root path="ojdbc8-12.2.0.1.jar"/>
    </resources>

    <dependencies>
        <module name="javax.api"/>
        <module name="javax.transaction.api"/>
    </dependencies>
</module>[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#
