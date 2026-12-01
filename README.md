
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]# /opt/jboss-eap/bin/jboss-cli.sh -c --controller=localhost:9990 --commands="/subsystem=datasources:installed-drivers-list,deployment-info,/subsystem=datasources/data-source=SirtaDS-Des:test-connection-in-pool"
{
    "outcome" => "success",
    "result" => [
        {
            "driver-name" => "h2",
            "deployment-name" => undefined,
            "driver-module-name" => "com.h2database.h2",
            "module-slot" => "main",
            "driver-datasource-class-name" => "",
            "driver-xa-datasource-class-name" => "org.h2.jdbcx.JdbcDataSource",
            "datasource-class-info" => [{"org.h2.jdbcx.JdbcDataSource" => {
                "URL" => "java.lang.String",
                "description" => "java.lang.String",
                "loginTimeout" => "int",
                "password" => "java.lang.String",
                "url" => "java.lang.String",
                "user" => "java.lang.String"
            }}],
            "driver-class-name" => "org.h2.Driver",
            "driver-major-version" => 1,
            "driver-minor-version" => 4,
            "jdbc-compliant" => true
        },
        {
            "driver-name" => "oracle",
            "deployment-name" => undefined,
            "driver-module-name" => "com.oracle.jdbc",
            "module-slot" => "main",
            "driver-datasource-class-name" => "",
            "driver-xa-datasource-class-name" => "oracle.jdbc.xa.client.OracleXADataSource",
            "datasource-class-info" => [{"oracle.jdbc.xa.client.OracleXADataSource" => {
                "URL" => "java.lang.String",
                "connectionCacheName" => "java.lang.String",
                "connectionCacheProperties" => "java.util.Properties",
                "connectionCachingEnabled" => "boolean",
                "connectionProperties" => "java.util.Properties",
                "dataSourceName" => "java.lang.String",
                "databaseName" => "java.lang.String",
                "description" => "java.lang.String",
                "driverType" => "java.lang.String",
                "explicitCachingEnabled" => "boolean",
                "fastConnectionFailoverEnabled" => "boolean",
                "implicitCachingEnabled" => "boolean",
                "loginTimeout" => "int",
                "maxStatements" => "int",
                "nativeXA" => "boolean",
                "networkProtocol" => "java.lang.String",
                "oNSConfiguration" => "java.lang.String",
                "password" => "java.lang.String",
                "portNumber" => "int",
                "roleName" => "java.lang.String",
                "serverName" => "java.lang.String",
                "serviceName" => "java.lang.String",
                "tNSEntryName" => "java.lang.String",
                "user" => "java.lang.String"
            }}],
            "driver-class-name" => "oracle.jdbc.driver.OracleDriver",
            "driver-major-version" => 12,
            "driver-minor-version" => 2,
            "jdbc-compliant" => true
        }
    ]
}
NAME          RUNTIME-NAME  PERSISTENT ENABLED STATUS
sirta-ear.ear sirta-ear.ear false      true    FAILED
wmq.jmsra.rar wmq.jmsra.rar false      true    OK
{
    "outcome" => "failed",
    "failure-description" => "WFLYJCA0040: falha ao invocar a operação: WFLYJCA0042: falha ao coincidir o pool. Verifique o JndiName: java:/jdbc/OracleSirtaDS",
    "rolled-back" => true
}
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]# curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8080/sirta-web/
404
