
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]# grep -n "<driver" /opt/jboss-eap/standalone/configuration/standalone-full-ha.xml
229:          <driver>h2</driver>
237:          <driver-class>oracle.jdbc.OracleDriver</driver-class>
238:          <driver>oracle</driver>
253:        <drivers>
254:          <driver name="oracle" module="com.oracle.jdbc">
255:              <driver-class>oracle.jdbc.driver.OracleDriver</driver-class>
258:          <driver name="h2" module="com.h2database.h2">
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]# /opt/jboss-eap/bin/jboss-cli.sh -c --controller=localhost:9990 --commands="deployment-info,/subsystem=datasources/data-source=SirtaDS-Des:test-connection-in-pool"
NAME          RUNTIME-NAME  PERSISTENT ENABLED STATUS
sirta-ear.ear sirta-ear.ear false      true    OK
wmq.jmsra.rar wmq.jmsra.rar false      true    OK
{
    "outcome" => "success",
    "result" => [true]
}
[root@caddeapllx2898 p585600]# curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8080/sirta-web/
200
[root@caddeapllx2
