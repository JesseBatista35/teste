-sh-4.2$ oc project sidcx-des
Now using project "sidcx-des" on server "https://api.nprd.caixa:6443".
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc get rc sidcx-backend-quarkus-des-451 -n sidcx-des -o jsonpath='{.spec.template.spec.containers[0].image}{"\n"}'
default-route-openshift-image-registry.apps.produtos4.caixa/build-images-ads/sidcx-backend:1.9.3.000
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc logs sidcx-backend-quarkus-des-451-dnxss -n sidcx-des | grep -E "ORA-|health|started in" | head -20
2026-11-30 08:41:43,435 INFO  [ora.jdbc] (agroal-11) throwing: java.sql.SQLRecoverableException: ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30 08:41:44,048 WARN  [io.agr.pool] (agroal-11) Datasource '<default>': ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30 08:41:47,048 INFO  [io.quarkus] (main) sidcx-backend 1.9.3.000 on JVM (powered by Quarkus 3.14.1) started in 19.007s. Listening on: http://0.0.0.0:8080
2026-11-30 08:41:47,049 INFO  [io.quarkus] (main) Installed features: [agroal, cdi, cxf, cxf-rt-features-metrics, cxf-rt-transports-http-hc5, hibernate-orm, hibernate-orm-panache, hibernate-validator, jdbc-oracle, logging-gelf, narayana-jta, oidc, resteasy, resteasy-jackson, resteasy-jsonb, resteasy-multipart, security, smallrye-context-propagation, smallrye-fault-tolerance, smallrye-health, smallrye-metrics, smallrye-openapi, swagger-ui, vertx]
2026-11-30 08:41:57,435 INFO  [ora.jdbc] (agroal-11) throwing: java.sql.SQLRecoverableException: ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30 08:41:58,355 WARN  [io.agr.pool] (agroal-11) Datasource '<default>': ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30 08:41:58,356 INFO  [io.sma.health] (vert.x-eventloop-thread-0) SRHCK01001: Reporting health down status: {"status":"DOWN","checks":[{"name":"Database connections health check","status":"DOWN","data":{"<default>":"Unable to execute the validation check for the default DataSource: Acquisition timeout while waiting for new connection"}}]}
2026-11-30 08:42:08,069 INFO  [io.sma.health] (vert.x-eventloop-thread-0) SRHCK01001: Reporting health down status: {"status":"DOWN","checks":[{"name":"Database connections health check","status":"DOWN","data":{"<default>":"Unable to execute the validation check for the default DataSource: Acquisition timeout while waiting for new connection"}}]}
2026-11-30 08:42:07,435 INFO  [ora.jdbc] (agroal-11) throwing: java.sql.SQLRecoverableException: ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30 08:42:08,071 WARN  [io.agr.pool] (agroal-11) Datasource '<default>': ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30 08:42:18,070 INFO  [io.sma.health] (vert.x-eventloop-thread-0) SRHCK01001: Reporting health down status: {"status":"DOWN","checks":[{"name":"Database connections health check","status":"DOWN","data":{"<default>":"Unable to execute the validation check for the default DataSource: Acquisition timeout while waiting for new connection"}}]}
2026-11-30 08:42:17,435 INFO  [ora.jdbc] (agroal-11) throwing: java.sql.SQLRecoverableException: ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30 08:42:18,071 WARN  [io.agr.pool] (agroal-11) Datasource '<default>': ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30 08:42:28,069 INFO  [io.sma.health] (vert.x-eventloop-thread-1) SRHCK01001: Reporting health down status: {"status":"DOWN","checks":[{"name":"Database connections health check","status":"DOWN","data":{"<default>":"Unable to execute the validation check for the default DataSource: Acquisition timeout while waiting for new connection"}}]}
2026-11-30 08:42:27,435 INFO  [ora.jdbc] (agroal-11) throwing: java.sql.SQLRecoverableException: ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30 08:42:28,071 WARN  [io.agr.pool] (agroal-11) Datasource '<default>': ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30 08:42:37,907 INFO  [io.sma.health] (vert.x-eventloop-thread-1) SRHCK01001: Reporting health down status: {"status":"DOWN","checks":[{"name":"Database connections health check","status":"DOWN","data":{"<default>":"Unable to execute the validation check for the default DataSource: Acquisition timeout while waiting for new connection"}}]}
2026-11-30 08:42:37,435 INFO  [ora.jdbc] (agroal-11) throwing: java.sql.SQLRecoverableException: ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30 08:42:37,909 WARN  [io.agr.pool] (agroal-11) Datasource '<default>': ORA-17002: I/O error: Socket read interrupted, Authentication lapse 0 ms.
2026-11-30 08:42:37,439 INFO  [ora.jdbc] (agroal-11) throwing: java.sql.SQLRecoverableException: ORA-17002: I/O error: , Authentication lapse 0 ms.
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc rsh -n sidcx-des sidcx-backend-quarkus-des-451-dnxss \
>  bash -c 'for ip in 10.116.101.25 10.116.101.26 10.116.101.27; do timeout 5 bash -c "</dev/tcp/$ip/1521" && echo "$ip OK" || echo "$ip FALHOU"; done'
10.116.101.25 OK
10.116.101.26 OK
10.116.101.27 OK
-sh-4.2$
