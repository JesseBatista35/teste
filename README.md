<?xml version='1.0' encoding='UTF-8'?>

<server xmlns="urn:jboss:domain:5.0">
    <extensions>
        <extension module="org.jboss.as.clustering.infinispan"/>
        <extension module="org.jboss.as.clustering.jgroups"/>
        <extension module="org.jboss.as.connector"/>
        <extension module="org.jboss.as.deployment-scanner"/>
        <extension module="org.jboss.as.ee"/>
        <extension module="org.jboss.as.ejb3"/>
        <extension module="org.jboss.as.jaxrs"/>
        <extension module="org.jboss.as.jdr"/>
        <extension module="org.jboss.as.jmx"/>
        <extension module="org.jboss.as.jpa"/>
        <extension module="org.jboss.as.jsf"/>
        <extension module="org.jboss.as.jsr77"/>
        <extension module="org.jboss.as.logging"/>
        <extension module="org.jboss.as.mail"/>
        <extension module="org.jboss.as.modcluster"/>
        <extension module="org.jboss.as.naming"/>
        <extension module="org.jboss.as.pojo"/>
        <extension module="org.jboss.as.remoting"/>
        <extension module="org.jboss.as.sar"/>
        <extension module="org.jboss.as.security"/>
        <extension module="org.jboss.as.transactions"/>
        <extension module="org.jboss.as.webservices"/>
        <extension module="org.jboss.as.weld"/>
        <extension module="org.wildfly.extension.batch.jberet"/>
        <extension module="org.wildfly.extension.bean-validation"/>
        <extension module="org.wildfly.extension.clustering.singleton"/>
        <extension module="org.wildfly.extension.core-management"/>
        <!--extension module="org.wildfly.extension.elytron"/-->
        <extension module="org.wildfly.extension.io"/>
        <extension module="org.wildfly.extension.messaging-activemq"/>
        <extension module="org.wildfly.extension.request-controller"/>
        <extension module="org.wildfly.extension.security.manager"/>
        <extension module="org.wildfly.extension.undertow"/>
        <extension module="org.wildfly.iiop-openjdk"/>
    </extensions>
    <system-properties>
        <property name="CONNECTOR-FARM-HOST" value="__CONNECTOR-FARM-HOST__"/>
        <property name="CONNECTOR-FARM-PORT" value="__CONNECTOR-FARM-PORT__"/>
        <property name="java.net.preferIPv4Stack" value="true"/>
        <property name="org.apache.jasper.compiler.Parser.STRICT_QUOTE_ESCAPING" value="false"/>
        <property name="sinbc.wsmq.hostName" value="__SINBC_WSMQ_HOSTNAME__"/>
        <property name="sinbc.wsmq.transportType" value="__SINBC_WSMQ_TRANSPORTTYPE__"/>
        <property name="sinbc.wsmq.username" value="__SINBC_WSMQ_USERNAME__"/>
        <property name="sinbc.wsmq.queueManager" value="__SINBC_WSMQ_QUEUEMANAGER__"/>
        <property name="sinbc.wsmq.channel" value="__SINBC_WSMQ_CHANNEL__"/>
        <property name="sinbc.wsmq.destinationType" value="__SINBC_WSMQ_DESTINATIONTYPE__"/>
        <property name="sinbc.wsmq.mdb.rsp_monitoracao" value="__SINBC_WSMQ_RSPMONITORACAO__"/>
        <property name="siranpkg.properties.path" value="/opt/jboss/jboss-eap/standalone/configuration/properties"/>
        <property name="sinbc.wsmq.port" value="__SINBC_WSMQ_PORT__"/>
        <property name="siibc.wsmq.transportType" value="__SIIBC_WSMQ_TRANSPORTTYPE__"/>
        <property name="siibc.wsmq.username" value="__SIIBC_WSMQ_USERNAME__"/>
        <property name="siibc.wsmq.channel" value="__SIIBC_WSMQ_CHANNEL__"/>
        <property name="siibc.wsmq.destinationType" value="__SIIBC_WSMQ_DESTINATIONTYPE__"/>
        <property name="siibc.wsmq.registrato.destination" value="__SIIBC_WSMQ_REGISTRATO_DESTINATION__"/>
        <property name="siibc.wsmq.registrato.port" value="__SIIBC_WSMQ_REGISTRATO_PORT__"/>
        <property name="siibc.wsmq.hostName" value="__SIIBC_WSMQ_HOSTNAME__"/>
        <property name="siibc.wsmq.queueManager" value="__SIIBC_WSMQ_QUEUEMANAGER__"/>
        <property name="sinbc.appcode" value="__SINBC_APPCODE__"/>
                <property name="gerenciador.keycloak.client.id" value="__GERENCIADOR_CLIENT_ID__" />
                <property name="gerenciador.keycloak.client.secret" value="__GERENCIADOR_CLIENT_SECRET__" />
                <property name="sigcx.keycloak.client.id" value="__SIGCX_CLIENT_ID__" />
                <property name="sigcx.keycloak.client.secret" value="__SIGCX_CLIENT_SECRET__" />
                <property name="sinbc-ser.keycloak.client.id" value="__SINBC_SER_CLIENT_ID__"/>
                <property name="sinbc.portalapi.api.url" value="__SINBC_PORTALAPI_URL__" />
                <property name="sinbc.portalapi.apiKey" value="__SINBC_PORTALAPI_KEY__" />
                <property name="sinbc-ser.rest.url.keycloak" value="__SINBC_SER_KEYCLOAK_URL__"/>
                <property name="sinbc-ser.keycloak.client.secret" value="__SINBC_SER_KEYCLOAK_SECRET__"/>
                <property name="sinbc.siopi.api.url" value="__SINBC_SIOPI_URL__" />
                <property name="sinbc-ser-inter.keycloak.client.id" value="__SINBC_SER_INTER_CLIENT_ID__" />
                <property name="sinbc-ser-inter.rest.url.keycloak" value="__SINBC_SER_INTER_KEYCLOAK_URL__" />
                <property name="sinbc-ser-inter.keycloak.client.secret" value="__SINBC_SER_INTER_CLIENT_SECRET__" />                    
        <property name="sinbc.rest.url.keycloak" value="__SSO_URL__"/>
        <property name="sinbc.rest.url.contas" value="__CONTAS_URL__"/>
        <property name="javax.net.ssl.trustStore" value="/opt/jboss/jboss-eap/standalone/configuration/__sistema_nome__-__sistema_ambiente__-certchain.jks"/>
        <property name="sinbc.sibar.api.url" value="__SIBAR_URL__"/>
        <property name="sinbc.sibar.rest.auth.basic.password" value="${siibc.wsmq.username}"/>
        <property name="sinbc.sibar.rest.auth.basic.username" value="${siibc.wsmq.username}"/>
        <property name="sinbc.keycloak.client.secret" value="__SSO_SECRET__"/>
        <property name="sinbc.connector.mongodb.hostName" value="__SINBC_MONGO_URL__"/>
        <property name="sinbc.connector.mongodb.port" value="__SINBC_MONGO_PORT__"/>
        <property name="sinbc.connector.mongodb.db" value="__SINBC_MONGO_DB__"/>
        <property name="sinbc.log.mongodb.hostName" value="__SINBC_MONGO_LOG_HOSTNAME__"/>
        <property name="sinbc.log.mongodb.port" value="__SINBC_MONGO_LOG_PORT__"/>
        <property name="sinbc.log.mongodb.db" value="__SINBC_MONGO_LOG_DB__"/>
        <property name="sinbc.api.manager.url" value="__API_MANAGER_URL__"/>
        <property name="javax.net.ssl.trustStoreType" value="JKS"/>
        <property name="sinbc.keycloak.client.id" value="__SSO_CLIENT__"/>
                        
    </system-properties>
    <paths>
        <path name="log.sinbc-portalbanking.application" path="sinbc-portalbanking" relative-to="jboss.server.log.dir"/>
        <path name="log.sinbc-publicador.application" path="sinbc-publicador" relative-to="jboss.server.log.dir"/>
        <path name="log.sinbc.application" path="sinbc-app" relative-to="jboss.server.log.dir"/>
        <path name="log.siibc.application" path="siibc" relative-to="jboss.server.log.dir"/>
        <path name="log.siwin.application" path="siwin" relative-to="jboss.server.log.dir"/>
        <path name="log.cartaovirtual.application" path="cartaovirtual" relative-to="jboss.server.log.dir"/>
        <path name="log.simcv.application" path="simcv" relative-to="jboss.server.log.dir"/>
        <path name="log.jboss.application" path="sinbc" relative-to="jboss.server.log.dir"/>
        <path name="log.api.sinbc.application" path="sinbcapi" relative-to="jboss.server.log.dir"/>
        <path name="log.gerenciador.application" path="gerenciador" relative-to="jboss.server.log.dir"/>
        <path name="log.nbcapi01-msg-amig.application" path="nbcapi01-msg-amig" relative-to="jboss.server.log.dir"/>
        <path name="log.nbcapi01-trans-pre-cad.application" path="nbcapi01-trans-pre-cad" relative-to="jboss.server.log.dir"/>
        <path name="log.nbcapi01-dados-trans.application" path="nbcapi01-dados-trans" relative-to="jboss.server.log.dir"/>
    </paths>
    <management>
        <security-realms>
            <security-realm name="ManagementRealm">
                <authentication>
                    <local default-user="$local" skip-group-loading="true"/>
                    <properties path="mgmt-users.properties" relative-to="jboss.server.config.dir"/>
                </authentication>
                <authorization map-groups-to-roles="false">
                    <properties path="mgmt-groups.properties" relative-to="jboss.server.config.dir"/>
                </authorization>
            </security-realm>
            <security-realm name="ApplicationRealm">
                <server-identities>
                    <ssl>
                        <keystore path="application.keystore" relative-to="jboss.server.config.dir" keystore-password="password" alias="server" key-password="password" generate-self-signed-certificate-host="localhost"/>
                    </ssl>
                </server-identities>
                <authentication>
                    <local default-user="$local" allowed-users="*" skip-group-loading="true"/>
                    <properties path="application-users.properties" relative-to="jboss.server.config.dir"/>
                </authentication>
                <authorization>
                    <properties path="application-roles.properties" relative-to="jboss.server.config.dir"/>
                </authorization>
            </security-realm>
        </security-realms>
        <audit-log>
            <formatters>
                <json-formatter name="json-formatter"/>
            </formatters>
            <handlers>
                <file-handler name="file" formatter="json-formatter" path="audit-log.log" relative-to="jboss.server.data.dir"/>
            </handlers>
            <logger log-boot="true" log-read-only="false" enabled="false">
                <handlers>
                    <handler name="file"/>
                </handlers>
            </logger>
        </audit-log>
        <management-interfaces>
            <http-interface security-realm="ManagementRealm">
                <http-upgrade enabled="true"/>
                <socket-binding http="management-http"/>
            </http-interface>
        </management-interfaces>
        <access-control provider="simple">
            <role-mapping>
                <role name="SuperUser">
                    <include>
                        <user name="$local"/>
                    </include>
                </role>
            </role-mapping>
        </access-control>
    </management>
    <profile>
        <subsystem xmlns="urn:jboss:domain:logging:8.0">
            <periodic-rotating-file-handler name="FILE" autoflush="true">
                <formatter>
                    <named-formatter name="PATTERN"/>
                </formatter>
                <file relative-to="jboss.server.log.dir" path="server.log"/>
                <suffix value=".yyyy-MM-dd"/>
                <append value="true"/>
            </periodic-rotating-file-handler>
                <periodic-rotating-file-handler name="siibc" autoflush="true">
                    <level name="DEBUG"/>
                    <formatter>
                        <pattern-formatter pattern="%d{dd-MM-yyyy HH:mm:ss,SSS} %-5p [%c] (%t) %s%E%n"/>
                    </formatter>
                    <file relative-to="log.siibc.application" path="siibc-${jboss.server.name}.log"/>
                    <suffix value=".yyyy-MM-dd"/>
                    <append value="true"/>
                </periodic-rotating-file-handler>
                <periodic-rotating-file-handler name="siibc-server" autoflush="true">
                    <level name="DEBUG"/>
                    <formatter>
                        <pattern-formatter pattern="%d{dd-MM-yyyy HH:mm:ss,SSS} %-5p [%c] (%t) %s%E%n"/>
                    </formatter>
                    <file relative-to="log.siibc.application" path="siibc-server-${jboss.server.name}.log"/>
                    <suffix value=".yyyy-MM-dd"/>
                    <append value="true"/>
                </periodic-rotating-file-handler>
                <periodic-rotating-file-handler name="siwin" autoflush="true">
                    <level name="DEBUG"/>
                    <formatter>
                        <pattern-formatter pattern="%d{dd-MM-yyyy HH:mm:ss,SSS} %-5p [%c] (%t) %s%E%n"/>
                    </formatter>
                    <file relative-to="log.siwin.application" path="siwin-${jboss.server.name}.log"/>
                    <suffix value=".yyyy-MM-dd"/>
                    <append value="true"/>
                </periodic-rotating-file-handler>
                <periodic-rotating-file-handler name="integrador-server" autoflush="true">
                    <level name="DEBUG"/>
                    <formatter>
                        <pattern-formatter pattern="%d{dd-MM-yyyy HH:mm:ss,SSS} %-5p [%c] (%t) %s%E%n"/>
                    </formatter>
                    <file relative-to="log.sinbc.application" path="integrador-server-${jboss.server.name}.log"/>
                    <suffix value=".yyyy-MM-dd"/>
                    <append value="true"/>
                </periodic-rotating-file-handler>
                <periodic-rotating-file-handler name="modulo-convivencia" autoflush="true">
                    <level name="DEBUG"/>
                    <formatter>
                        <pattern-formatter pattern="%d{dd-MM-yyyy HH:mm:ss,SSS} %-5p [%c] (%t) %s%E%n"/>
                    </formatter>
                    <file relative-to="log.siibc.application" path="siibc-modulo-${jboss.server.name}.log"/>
                    <suffix value=".yyyy-MM-dd"/>
                    <append value="true"/>
                </periodic-rotating-file-handler>
                <periodic-rotating-file-handler name="cartaovirtual" autoflush="true">
                    <level name="DEBUG"/>
                    <formatter>
                        <pattern-formatter pattern="%d{dd-MM-yyyy HH:mm:ss,SSS} %-5p [%c] (%t) %s%E%n"/>
                    </formatter>
                    <file relative-to="log.cartaovirtual.application" path="faturacartao-${jboss.server.name}.log"/>
                    <suffix value=".yyyy-MM-dd"/>
                    <append value="true"/>
                </periodic-rotating-file-handler>
                <periodic-rotating-file-handler name="coreweb" autoflush="true">
                    <level name="DEBUG"/>
                    <formatter>
                        <pattern-formatter pattern="%d{dd-MM-yyyy HH:mm:ss,SSS} %-5p [%c] (%t) %s%E%n"/>
                    </formatter>
                    <file relative-to="log.sinbc.application" path="coreweb-${jboss.server.name}.log"/>
                    <suffix value=".yyyy-MM-dd"/>
                    <append value="true"/>
                </periodic-rotating-file-handler>
                <periodic-rotating-file-handler name="coreutil" autoflush="true">
                    <level name="DEBUG"/>
                    <formatter>
                        <pattern-formatter pattern="%d{dd-MM-yyyy HH:mm:ss,SSS} %-5p [%c] (%t) %s%E%n"/>
                    </formatter>
                    <file relative-to="log.sinbc.application" path="coreutil-${jboss.server.name}.log"/>
                    <suffix value=".yyyy-MM-dd"/>
                    <append value="true"/>
                </periodic-rotating-file-handler>
                <periodic-rotating-file-handler name="gerenciador" autoflush="true">
                    <level name="DEBUG"/>
                    <formatter>
                        <pattern-formatter pattern="%d{dd-MM-yyyy HH:mm:ss,SSS} %-5p [%c] (%t) %s%E%n"/>
                    </formatter>
                    <file relative-to="log.gerenciador.application" path="gerenciador-${jboss.server.name}.log"/>
                    <suffix value=".yyyy-MM-dd"/>
                    <append value="false"/>
                </periodic-rotating-file-handler>
                <periodic-rotating-file-handler name="components" autoflush="true">
                    <level name="DEBUG"/>
                    <formatter>
                        <pattern-formatter pattern="%d{dd-MM-yyyy HH:mm:ss,SSS} %-5p [%c] (%t) %s%E%n"/>
                    </formatter>
                    <file relative-to="log.sinbc.application" path="components-${jboss.server.name}.log"/>
                    <suffix value=".yyyy-MM-dd"/>
                    <append value="false"/>
                </periodic-rotating-file-handler>
                <periodic-rotating-file-handler name="ecobranca" autoflush="true">
                    <level name="DEBUG"/>
                    <formatter>
                        <pattern-formatter pattern="%d{dd-MM-yyyy HH:mm:ss,SSS} %-5p [%c] (%t) %s%E%n"/>
                    </formatter>
                    <file relative-to="log.sinbc.application" path="ecobranca-${jboss.server.name}.log"/>
                    <suffix value=".yyyy-MM-dd"/>
                    <append value="false"/>
                </periodic-rotating-file-handler>
                <periodic-rotating-file-handler name="gerenciamento" autoflush="true">
                    <level name="DEBUG"/>
                    <formatter>
                        <pattern-formatter pattern="%d{dd-MM-yyyy HH:mm:ss,SSS} %-5p [%c] (%t) %s%E%n"/>
                    </formatter>
                    <file relative-to="log.sinbc.application" path="gerenciamento-${jboss.server.name}.log"/>
                    <suffix value=".yyyy-MM-dd"/>
                    <append value="false"/>
                </periodic-rotating-file-handler>
                <periodic-rotating-file-handler name="girocaixa" autoflush="true">
                    <level name="DEBUG"/>
                    <formatter>
                        <pattern-formatter pattern="%d{dd-MM-yyyy HH:mm:ss,SSS} %-5p [%c] (%t) %s%E%n"/>
                    </formatter>
                    <file relative-to="log.sinbc.application" path="girocaixa-${jboss.server.name}.log"/>
                    <suffix value=".yyyy-MM-dd"/>
                    <append value="false"/>
                </periodic-rotating-file-handler>
                <periodic-rotating-file-handler name="login" autoflush="true">
                    <level name="DEBUG"/>
                    <formatter>
                        <pattern-formatter pattern="%d{dd-MM-yyyy HH:mm:ss,SSS} %-5p [%c] (%t) %s%E%n"/>
                    </formatter>
                    <file relative-to="log.sinbc.application" path="login-${jboss.server.name}.log"/>
                    <suffix value=".yyyy-MM-dd"/>
                    <append value="false"/>
                </periodic-rotating-file-handler>
                <periodic-rotating-file-handler name="minhaconta" autoflush="true">
                    <level name="DEBUG"/>
                    <formatter>
                        <pattern-formatter pattern="%d{dd-MM-yyyy HH:mm:ss,SSS} %-5p [%c] (%t) %s%E%n"/>
                    </formatter>
                    <file relative-to="log.sinbc.application" path="minhaconta-${jboss.server.name}.log"/>
                    <suffix value=".yyyy-MM-dd"/>
                    <append value="false"/>
                </periodic-rotating-file-handler>
                <periodic-rotating-file-handler name="monitoracao" autoflush="true">
                    <level name="DEBUG"/>
                    <formatter>
                        <pattern-formatter pattern="%d{dd-MM-yyyy HH:mm:ss,SSS} %-5p [%c] (%t) %s%E%n"/>
                    </formatter>
                    <file relative-to="log.sinbc.application" path="monitoracao-${jboss.server.name}.log"/>
                    <suffix value=".yyyy-MM-dd"/>
                    <append value="false"/>
                </periodic-rotating-file-handler>
                <periodic-rotating-file-handler name="pagtocb" autoflush="true">
                    <level name="DEBUG"/>
                    <formatter>
                        <pattern-formatter pattern="%d{dd-MM-yyyy HH:mm:ss,SSS} %-5p [%c] (%t) %s%E%n"/>
                    </formatter>
                    <file relative-to="log.sinbc.application" path="pagtocb-${jboss.server.name}.log"/>
                    <suffix value=".yyyy-MM-dd"/>
                    <append value="false"/>
                </periodic-rotating-file-handler>
                <periodic-rotating-file-handler name="portal" autoflush="true">
                    <level name="DEBUG"/>
                    <formatter>
                        <pattern-formatter pattern="%d{dd-MM-yyyy HH:mm:ss,SSS} %-5p [%c] (%t) %s%E%n"/>
                    </formatter>
                    <file relative-to="log.sinbc.application" path="portal-${jboss.server.name}.log"/>
                    <suffix value=".yyyy-MM-dd"/>
                    <append value="false"/>
                </periodic-rotating-file-handler>
                <periodic-rotating-file-handler name="transf" autoflush="true">
                    <level name="DEBUG"/>
                    <formatter>
                        <pattern-formatter pattern="%d{dd-MM-yyyy HH:mm:ss,SSS} %-5p [%c] (%t) %s%E%n"/>
                    </formatter>
                    <file relative-to="log.sinbc.application" path="transf-${jboss.server.name}.log"/>
                    <suffix value=".yyyy-MM-dd"/>
                    <append value="false"/>
                </periodic-rotating-file-handler>
                <periodic-rotating-file-handler name="cestaservicospj" autoflush="true">
                    <level name="DEBUG"/>
                    <formatter>
                        <pattern-formatter pattern="%d{dd-MM-yyyy HH:mm:ss,SSS} %-5p [%c] (%t) %s%E%n"/>
                    </formatter>
                    <file relative-to="log.sinbc.application" path="cestaservicospj-${jboss.server.name}.log"/>
                    <suffix value=".yyyy-MM-dd"/>
                    <append value="false"/>
                </periodic-rotating-file-handler>
                <periodic-rotating-file-handler name="cadastrotoken" autoflush="true">
                    <level name="DEBUG"/>
                    <formatter>
                        <pattern-formatter pattern="%d{dd-MM-yyyy HH:mm:ss,SSS} %-5p [%c] (%t) %s%E%n"/>
                    </formatter>
                    <file relative-to="log.sinbc.application" path="cadastrotoken-${jboss.server.name}.log"/>
                    <suffix value=".yyyy-MM-dd"/>
                    <append value="true"/>
                </periodic-rotating-file-handler>            
                <logger category="com.arjuna">
                    <level name="WARN"/>
                </logger>
                <logger category="org.apache.tomcat.util.modeler">
                    <level name="WARN"/>
                </logger>
                <logger category="org.jboss.as.config">
                    <level name="INFO"/>
                </logger>
                <logger category="sun.rmi">
                    <level name="WARN"/>
                </logger>
                <logger category="jacorb">
                    <level name="WARN"/>
                </logger>
                <logger category="jacorb.config">
                    <level name="ERROR"/>
                </logger>
                <logger category="br.gov.caixa.siibc" use-parent-handlers="false">
                    <level name="DEBUG"/>
                    <handlers>
                        <handler name="siibc"/>
                    </handlers>
                </logger>
                <logger category="br.gov.caixa.siibc.ejb" use-parent-handlers="false">
                    <level name="DEBUG"/>
                    <handlers>
                        <handler name="siibc-server"/>
                    </handlers>
                </logger>
                <logger category="br.gov.caixa.siwin" use-parent-handlers="false">
                    <level name="DEBUG"/>
                    <handlers>
                        <handler name="siwin"/>
                    </handlers>
                </logger>
                <logger category="br.gov.caixa.modulo" use-parent-handlers="false">
                    <level name="DEBUG"/>
                    <handlers>
                        <handler name="modulo-convivencia"/>
                    </handlers>
                </logger>
                <logger category="br.gov.caixa.integrator" use-parent-handlers="false">
                    <level name="DEBUG"/>
                    <handlers>
                        <handler name="integrador-server"/>
                    </handlers>
                </logger>
                <logger category="sevencom.cartao" use-parent-handlers="false">
                    <level name="DEBUG"/>
                    <handlers>
                        <handler name="cartaovirtual"/>
                    </handlers>
                </logger>
                <logger category="br.gov.caixa.coreweb" use-parent-handlers="false">
                    <level name="DEBUG"/>
                    <handlers>
                        <handler name="coreweb"/>
                    </handlers>
                </logger>
                <logger category="br.gov.caixa.coreutil" use-parent-handlers="false">
                    <level name="DEBUG"/>
                    <handlers>
                        <handler name="coreutil"/>
                    </handlers>
                </logger>
                <logger category="br.gov.caixa.gerenciador" use-parent-handlers="false">
                    <level name="DEBUG"/>
                    <handlers>
                        <handler name="gerenciador"/>
                    </handlers>
                </logger>
                <logger category="br.gov.caixa.cadastrotoken" use-parent-handlers="false">
                    <level name="DEBUG"/>
                    <handlers>
                        <handler name="cadastrotoken"/>
                    </handlers>
                </logger>
                <root-logger>
                    <level name="INFO"/>
                    <handlers>
                        <handler name="FILE"/>
                    </handlers>
                </root-logger>
                    <formatter name="PATTERN">
                        <pattern-formatter pattern="%d{yyyy-MM-dd HH:mm:ss,SSS} %-5p [%c] (%t) %s%E%n"/>
                    </formatter>
                    <formatter name="COLOR-PATTERN">
                        <pattern-formatter pattern="%K{level}%d{HH:mm:ss,SSS} %-5p [%c] (%t) %s%e%n"/>
                    </formatter>
                <logging-profiles>
                    <logging-profile name="sinbc-cestaservicospj-profile">
                        <periodic-rotating-file-handler name="cestaservicospj" autoflush="true">
                            <level name="DEBUG"/>
                            <formatter>
                                <pattern-formatter pattern="%d{dd-MM-yyyy HH:mm:ss,SSS} %-5p [%c] (%t) %s%E%n"/>
                            </formatter>
                            <file relative-to="log.sinbc.application" path="cestaservicospj-${jboss.server.name}.log"/>
                            <suffix value=".yyyy-MM-dd"/>
                            <append value="true"/>
                        </periodic-rotating-file-handler>
                        <root-logger>
                            <level name="ALL"/>
                            <handlers>
                                <handler name="cestaservicospj"/>
                            </handlers>
                        </root-logger>
                    </logging-profile>
                    <logging-profile name="sinbc-components-profile">
                        <periodic-rotating-file-handler name="components" autoflush="true">
                            <level name="DEBUG"/>
                            <formatter>
                                <pattern-formatter pattern="%d{dd-MM-yyyy HH:mm:ss,SSS} %-5p [%c] (%t) %s%E%n"/>
                            </formatter>
                            <file relative-to="log.sinbc.application" path="components-${jboss.server.name}.log"/>
                            <suffix value=".yyyy-MM-dd"/>
                            <append value="true"/>
                        </periodic-rotating-file-handler>
                        <root-logger>
                            <level name="ALL"/>
                            <handlers>
                                <handler name="components"/>
                            </handlers>
                        </root-logger>
                    </logging-profile>
                    <logging-profile name="sinbc-gerenciamento-profile">
                        <periodic-rotating-file-handler name="gerenciamento" autoflush="true">
                            <level name="DEBUG"/>
                            <formatter>
                                <pattern-formatter pattern="%d{dd-MM-yyyy HH:mm:ss,SSS} %-5p [%c] (%t) %s%E%n"/>
                            </formatter>
                            <file relative-to="log.sinbc.application" path="gerenciamento-${jboss.server.name}.log"/>
                            <suffix value=".yyyy-MM-dd"/>
                            <append value="true"/>
                        </periodic-rotating-file-handler>
                        <root-logger>
                            <level name="ALL"/>
                            <handlers>
                                <handler name="gerenciamento"/>
                            </handlers>
                        </root-logger>
                    </logging-profile>
                    <logging-profile name="sinbc-girocaixa-profile">
                        <periodic-rotating-file-handler name="girocaixa" autoflush="true">
                            <level name="DEBUG"/>
                            <formatter>
                                <pattern-formatter pattern="%d{dd-MM-yyyy HH:mm:ss,SSS} %-5p [%c] (%t) %s%E%n"/>
                            </formatter>
                            <file relative-to="log.sinbc.application" path="girocaixa-${jboss.server.name}.log"/>
                            <suffix value=".yyyy-MM-dd"/>
                            <append value="true"/>
                        </periodic-rotating-file-handler>
                        <root-logger>
                            <level name="ALL"/>
                            <handlers>
                                <handler name="girocaixa"/>
                            </handlers>
                        </root-logger>
                    </logging-profile>
                    <logging-profile name="sinbc-login-profile">
                        <periodic-rotating-file-handler name="login" autoflush="true">
                            <level name="DEBUG"/>
                            <formatter>
                                <pattern-formatter pattern="%d{dd-MM-yyyy HH:mm:ss,SSS} %-5p [%c] (%t) %s%E%n"/>
                            </formatter>
                            <file relative-to="log.sinbc.application" path="login-${jboss.server.name}.log"/>
                            <suffix value=".yyyy-MM-dd"/>
                            <append value="true"/>
                        </periodic-rotating-file-handler>
                        <root-logger>
                            <level name="ALL"/>
                            <handlers>
                                <handler name="login"/>
                            </handlers>
                        </root-logger>
                    </logging-profile>
                    <logging-profile name="sinbc-minhaconta-profile">
                        <periodic-rotating-file-handler name="minhaconta" autoflush="true">
                            <level name="DEBUG"/>
                            <formatter>
                                <pattern-formatter pattern="%d{dd-MM-yyyy HH:mm:ss,SSS} %-5p [%c] (%t) %s%E%n"/>
                            </formatter>
                            <file relative-to="log.sinbc.application" path="minhaconta-${jboss.server.name}.log"/>
                            <suffix value=".yyyy-MM-dd"/>
                            <append value="true"/>
                        </periodic-rotating-file-handler>
                        <root-logger>
                            <level name="ALL"/>
                            <handlers>
                                <handler name="minhaconta"/>
                            </handlers>
                        </root-logger>
                    </logging-profile>
                    <logging-profile name="sinbc-monitoracao-profile">
                        <periodic-rotating-file-handler name="monitoracao" autoflush="true">
                            <level name="DEBUG"/>
                            <formatter>
                                <pattern-formatter pattern="%d{dd-MM-yyyy HH:mm:ss,SSS} %-5p [%c] (%t) %s%E%n"/>
                            </formatter>
                            <file relative-to="log.sinbc.application" path="monitoracao-${jboss.server.name}.log"/>
                            <suffix value=".yyyy-MM-dd"/>
                            <append value="true"/>
                        </periodic-rotating-file-handler>
                        <root-logger>
                            <level name="ALL"/>
                            <handlers>
                                <handler name="monitoracao"/>
                            </handlers>
                        </root-logger>
                    </logging-profile>
                    <logging-profile name="sinbc-pagtocb-profile">
                        <periodic-rotating-file-handler name="pagtocb" autoflush="true">
                            <level name="DEBUG"/>
                            <formatter>
                                <pattern-formatter pattern="%d{dd-MM-yyyy HH:mm:ss,SSS} %-5p [%c] (%t) %s%E%n"/>
                            </formatter>
                            <file relative-to="log.sinbc.application" path="pagtocb-${jboss.server.name}.log"/>
                            <suffix value=".yyyy-MM-dd"/>
                            <append value="true"/>
                        </periodic-rotating-file-handler>
                        <root-logger>
                            <level name="ALL"/>
                            <handlers>
                                <handler name="pagtocb"/>
                            </handlers>
                        </root-logger>
                    </logging-profile>
                    <logging-profile name="sinbc-portal-profile">
                        <periodic-rotating-file-handler name="portal" autoflush="true">
                            <level name="DEBUG"/>
                            <formatter>
                                <pattern-formatter pattern="%d{dd-MM-yyyy HH:mm:ss,SSS} %-5p [%c] (%t) %s%E%n"/>
                            </formatter>
                            <file relative-to="log.sinbc.application" path="portal-${jboss.server.name}.log"/>
                            <suffix value=".yyyy-MM-dd"/>
                            <append value="true"/>
                        </periodic-rotating-file-handler>
                        <root-logger>
                            <level name="ALL"/>
                            <handlers>
                                <handler name="portal"/>
                            </handlers>
                        </root-logger>
                    </logging-profile>
                    <logging-profile name="sinbc-saldo-profile">
                        <periodic-rotating-file-handler name="saldo" autoflush="true">
                            <level name="DEBUG"/>
                            <formatter>
                                <pattern-formatter pattern="%d{dd-MM-yyyy HH:mm:ss,SSS} %-5p [%c] (%t) %s%E%n"/>
                            </formatter>
                            <file relative-to="log.sinbc.application" path="saldo-${jboss.server.name}.log"/>
                            <suffix value=".yyyy-MM-dd"/>
                            <append value="true"/>
                        </periodic-rotating-file-handler>
                        <root-logger>
                            <level name="ALL"/>
                            <handlers>
                                <handler name="saldo"/>
                            </handlers>
                        </root-logger>
                    </logging-profile>
                    <logging-profile name="sinbc-transf-profile">
                        <periodic-rotating-file-handler name="transf" autoflush="true">
                            <level name="DEBUG"/>
                            <formatter>
                                <pattern-formatter pattern="%d{dd-MM-yyyy HH:mm:ss,SSS} %-5p [%c] (%t) %s%E%n"/>
                            </formatter>
                            <file relative-to="log.sinbc.application" path="transf-${jboss.server.name}.log"/>
                            <suffix value=".yyyy-MM-dd"/>
                            <append value="true"/>
                        </periodic-rotating-file-handler>
                        <root-logger>
                            <level name="ALL"/>
                            <handlers>
                                <handler name="transf"/>
                            </handlers>
                        </root-logger>
                    </logging-profile>
                    <logging-profile name="sinbc-ecobranca-profile">
                        <periodic-rotating-file-handler name="ecobranca" autoflush="true">
                            <level name="DEBUG"/>
                            <formatter>
                                <pattern-formatter pattern="%d{dd-MM-yyyy HH:mm:ss,SSS} %-5p [%c] (%t) %s%E%n"/>
                            </formatter>
                            <file relative-to="log.sinbc.application" path="ecobranca-${jboss.server.name}.log"/>
                            <suffix value=".yyyy-MM-dd"/>
                            <append value="true"/>
                        </periodic-rotating-file-handler>
                        <root-logger>
                            <level name="ALL"/>
                            <handlers>
                                <handler name="ecobranca"/>
                            </handlers>
                        </root-logger>
                    </logging-profile>
                    <logging-profile name="sinbc-coreutil-profile">
                        <periodic-rotating-file-handler name="coreutil" autoflush="true">
                            <level name="DEBUG"/>
                            <formatter>
                                <pattern-formatter pattern="%d{dd-MM-yyyy HH:mm:ss,SSS} %-5p [%c] (%t) %s%E%n"/>
                            </formatter>
                            <file relative-to="log.sinbc.application" path="coreutil-${jboss.server.name}.log"/>
                            <suffix value=".yyyy-MM-dd"/>
                            <append value="true"/>
                        </periodic-rotating-file-handler>
                        <root-logger>
                            <level name="ALL"/>
                            <handlers>
                                <handler name="coreutil"/>
                            </handlers>
                        </root-logger>
                    </logging-profile>
                    <logging-profile name="sinbc-coreweb-profile">
                        <periodic-rotating-file-handler name="coreweb" autoflush="true">
                            <level name="DEBUG"/>
                            <formatter>
                                <pattern-formatter pattern="%d{dd-MM-yyyy HH:mm:ss,SSS} %-5p [%c] (%t) %s%E%n"/>
                            </formatter>
                            <file relative-to="log.sinbc.application" path="coreweb-${jboss.server.name}.log"/>
                            <suffix value=".yyyy-MM-dd"/>
                            <append value="true"/>
                        </periodic-rotating-file-handler>
                        <root-logger>
                            <level name="ALL"/>
                            <handlers>
                                <handler name="coreweb"/>
                            </handlers>
                        </root-logger>
                    </logging-profile>
                    <logging-profile name="sinbc-cambio-profile">
                        <periodic-rotating-file-handler name="cambio" autoflush="true">
                            <level name="DEBUG"/>
                            <formatter>
                                <pattern-formatter pattern="%d{dd-MM-yyyy HH:mm:ss,SSS} %-5p [%c] (%t) %s%E%n"/>
                            </formatter>
                            <file relative-to="log.sinbc.application" path="cambio-${jboss.server.name}.log"/>
                            <suffix value=".yyyy-MM-dd"/>
                            <append value="true"/>
                        </periodic-rotating-file-handler>
                        <root-logger>
                            <level name="ALL"/>
                            <handlers>
                                <handler name="cambio"/>
                            </handlers>
                        </root-logger>
                    </logging-profile>
                    <logging-profile name="sinbc-habitacao-profile">
                        <periodic-rotating-file-handler name="habitacao" autoflush="true">
                            <level name="DEBUG"/>
                            <formatter>
                                <pattern-formatter pattern="%d{dd-MM-yyyy HH:mm:ss,SSS} %-5p [%c] (%t) %s%E%n"/>
                            </formatter>
                            <file relative-to="log.sinbc.application" path="habitacao-${jboss.server.name}.log"/>
                            <suffix value=".yyyy-MM-dd"/>
                            <append value="true"/>
                        </periodic-rotating-file-handler>
                        <root-logger>
                            <level name="ALL"/>
                            <handlers>
                                <handler name="habitacao"/>
                            </handlers>
                        </root-logger>
                    </logging-profile>
                    <logging-profile name="sinbc-cartao-profile">
                        <periodic-rotating-file-handler name="cartao" autoflush="true">
                            <level name="DEBUG"/>
                            <formatter>
                                <pattern-formatter pattern="%d{dd-MM-yyyy HH:mm:ss,SSS} %-5p [%c] (%t) %s%E%n"/>
                            </formatter>
                            <file relative-to="log.sinbc.application" path="cartao-${jboss.server.name}.log"/>
                            <suffix value=".yyyy-MM-dd"/>
                            <append value="true"/>
                        </periodic-rotating-file-handler>
                        <root-logger>
                            <level name="ALL"/>
                            <handlers>
                                <handler name="cartao"/>
                            </handlers>
                        </root-logger>
                    </logging-profile>
                    <logging-profile name="sinbc-nova-procuracao-profile">
                        <periodic-rotating-file-handler name="nova-procuracao" autoflush="true">
                            <level name="DEBUG"/>
                            <formatter>
                                <pattern-formatter pattern="%d{dd-MM-yyyy HH:mm:ss,SSS} %-5p [%c] (%t) %s%E%n"/>
                            </formatter>
                            <file relative-to="log.sinbc.application" path="nova-procuracao-${jboss.server.name}.log"/>
                            <suffix value=".yyyy-MM-dd"/>
                            <append value="true"/>
                        </periodic-rotating-file-handler>
                        <root-logger>
                            <level name="ALL"/>
                            <handlers>
                                <handler name="nova-procuracao"/>
                            </handlers>
                        </root-logger>
                    </logging-profile>
                </logging-profiles>
        </subsystem>
        <subsystem xmlns="urn:jboss:domain:batch-jberet:2.0">
            <default-job-repository name="in-memory"/>
            <default-thread-pool name="batch"/>
            <job-repository name="in-memory">
                <in-memory/>
            </job-repository>
            <thread-pool name="batch">
                <max-threads count="10"/>
                <keepalive-time time="30" unit="seconds"/>
            </thread-pool>
        </subsystem>
        <subsystem xmlns="urn:jboss:domain:bean-validation:1.0"/>
        <subsystem xmlns="urn:jboss:domain:core-management:1.0"/>
        <subsystem xmlns="urn:jboss:domain:datasources:5.0">
            <datasources>
                <datasource jta="false" jndi-name="java:jboss/jdbc/__ORACLE_JNDI_SINBC04__" pool-name="__ORACLE_POOL_SINBC04__" enabled="true" use-ccm="false">
                    <connection-url>jdbc:oracle:thin:@(DESCRIPTION=(ADDRESS_LIST=(ADDRESS=(PROTOCOL=TCP)(HOST=__ORACLE_HOST_SINBC04__)(PORT=__ORACLE_PORT_SINBC04__)))(CONNECT_DATA=(SERVICE_NAME=__ORACLE_SERVICENAME_SINBC04__)))</connection-url>
                    <driver>oracle</driver>
                    <pool>
                        <min-pool-size>__ORACLE_MINPOOL_SINBC04__</min-pool-size>
                        <max-pool-size>__ORACLE_MAXPOOL_SINBC04__</max-pool-size>
                        <flush-strategy>FailingConnectionOnly</flush-strategy>
                    </pool>
                    <security>
                        <user-name>__ORACLE_USERNAME_SINBC04__</user-name>
                        <!--credential-reference store="DSKeystore" alias="__ORACLE_DSALIAS_SINBC04__"/-->
                        <password>nbcusr</password>
                    </security>
                    <validation>
                        <valid-connection-checker class-name="org.jboss.jca.adapters.jdbc.extensions.oracle.OracleValidConnectionChecker"/>
                        <validate-on-match>true</validate-on-match>
                        <background-validation>false</background-validation>
                        <exception-sorter class-name="org.jboss.jca.adapters.jdbc.extensions.oracle.OracleExceptionSorter"/>
                    </validation>
                    <timeout>
                        <idle-timeout-minutes>3</idle-timeout-minutes>
                    </timeout>
                    <statement>
                        <share-prepared-statements>false</share-prepared-statements>
                    </statement>
                </datasource>
                <datasource jta="true" jndi-name="java:jboss/jdbc/__ORACLE_JNDI_SIIBC04__" pool-name="__ORACLE_POOL_SIIBC04__" enabled="true" use-ccm="true">
                    <connection-url>jdbc:oracle:thin:@(DESCRIPTION=(ADDRESS_LIST=(ADDRESS=(PROTOCOL=TCP)(HOST=__ORACLE_HOST_SIIBC04__)(PORT=__ORACLE_PORT_SIIBC04__)))(CONNECT_DATA=(SERVICE_NAME=__ORACLE_SERVICENAME_SIIBC04__)))</connection-url>
                    <driver-class>oracle.jdbc.driver.OracleDriver</driver-class>
                    <driver>oracle</driver>
                    <pool>
                        <min-pool-size>__ORACLE_MINPOOL_SIIBC04__</min-pool-size>
                        <max-pool-size>__ORACLE_MAXPOOL_SIIBC04__</max-pool-size>
                    </pool>
                    <security>
                        <user-name>__ORACLE_USERNAME_SIIBC04__</user-name>
                        <!--credential-reference store="DSKeystore" alias="__ORACLE_DSALIAS_SIIBC04__"/-->
                        <password>8GtBp6VnedaZ</password>
                    </security>
                    <validation>
                        <valid-connection-checker class-name="org.jboss.jca.adapters.jdbc.extensions.oracle.OracleValidConnectionChecker"/>
                        <validate-on-match>true</validate-on-match>
                        <background-validation>false</background-validation>
                        <exception-sorter class-name="org.jboss.jca.adapters.jdbc.extensions.oracle.OracleExceptionSorter"/>
                    </validation>
                    <timeout>
                        <idle-timeout-minutes>3</idle-timeout-minutes>
                    </timeout>
                </datasource>
                <datasource jta="true" jndi-name="java:jboss/jdbc/__ORACLE_JNDI_SIWIN04__" pool-name="__ORACLE_POOL_SIWIN04__" enabled="true" use-ccm="true">
                    <connection-url>jdbc:oracle:thin:@(DESCRIPTION=(ADDRESS_LIST=(ADDRESS=(PROTOCOL=TCP)(HOST=__ORACLE_HOST_SIWIN04__)(PORT=__ORACLE_PORT_SIWIN04__)))(CONNECT_DATA=(SERVICE_NAME=__ORACLE_SERVICENAME_SIWIN04__)))</connection-url>
                    <driver-class>oracle.jdbc.driver.OracleDriver</driver-class>
                    <driver>oracle</driver>
                    <pool>
                        <min-pool-size>__ORACLE_MINPOOL_SIWIN04__</min-pool-size>
                        <max-pool-size>__ORACLE_MAXPOOL_SIWIN04__</max-pool-size>
                    </pool>
                    <security>
                        <user-name>__ORACLE_USERNAME_SIWIN04__</user-name>
                        <!--credential-reference store="DSKeystore" alias="__ORACLE_DSALIAS_SIWIN04__"/-->
                        <password>6Vd8kdMhnjmQ</password>
                    </security>
                    <validation>
                        <valid-connection-checker class-name="org.jboss.jca.adapters.jdbc.extensions.oracle.OracleValidConnectionChecker"/>
                        <validate-on-match>true</validate-on-match>
                        <background-validation>false</background-validation>
                        <exception-sorter class-name="org.jboss.jca.adapters.jdbc.extensions.oracle.OracleExceptionSorter"/>
                    </validation>
                    <timeout>
                        <idle-timeout-minutes>3</idle-timeout-minutes>
                    </timeout>
                </datasource>
                <drivers>
                    <driver name="oracle" module="com.oracle.ojdbc8"/>
                </drivers>
            </datasources>
        </subsystem>
        <subsystem xmlns="urn:jboss:domain:deployment-scanner:2.0">
            <deployment-scanner path="deployments" relative-to="jboss.server.base.dir" scan-interval="5000" runtime-failure-causes-rollback="${jboss.deployment.scanner.rollback.on.failure:false}"/>
        </subsystem>
        <subsystem xmlns="urn:jboss:domain:ee:4.0">
                <global-modules>
                    <module name="net.sf.jasperreports.fonts" slot="main"/>
                </global-modules>
            <spec-descriptor-property-replacement>true</spec-descriptor-property-replacement>
            <jboss-descriptor-property-replacement>true</jboss-descriptor-property-replacement>
            <concurrent>
                <context-services>
                    <context-service name="default" jndi-name="java:jboss/ee/concurrency/context/default" use-transaction-setup-provider="true"/>
                </context-services>
                <managed-thread-factories>
                    <managed-thread-factory name="default" jndi-name="java:jboss/ee/concurrency/factory/default" context-service="default"/>
                </managed-thread-factories>
                <managed-executor-services>
                    <managed-executor-service name="default" jndi-name="java:jboss/ee/concurrency/executor/default" context-service="default" hung-task-threshold="60000" keepalive-time="5000"/>
                </managed-executor-services>
                <managed-scheduled-executor-services>
                    <managed-scheduled-executor-service name="default" jndi-name="java:jboss/ee/concurrency/scheduler/default" context-service="default" hung-task-threshold="60000" keepalive-time="3000"/>
                </managed-scheduled-executor-services>
            </concurrent>
            <default-bindings context-service="java:jboss/ee/concurrency/context/default" jms-connection-factory="java:jboss/DefaultJMSConnectionFactory" managed-executor-service="java:jboss/ee/concurrency/executor/default" managed-scheduled-executor-service="java:jboss/ee/concurrency/scheduler/default" managed-thread-factory="java:jboss/ee/concurrency/factory/default"/>
        </subsystem>
        <subsystem xmlns="urn:jboss:domain:ejb3:5.0">
            <session-bean>
                <stateless>
                    <bean-instance-pool-ref pool-name="slsb-strict-max-pool"/>
                </stateless>
                <stateful default-access-timeout="5000" cache-ref="distributable" passivation-disabled-cache-ref="simple"/>
                <singleton default-access-timeout="5000"/>
            </session-bean>
            <mdb>
                <resource-adapter-ref resource-adapter-name="${ejb.resource-adapter-name:activemq-ra.rar}"/>
                <bean-instance-pool-ref pool-name="mdb-strict-max-pool"/>
            </mdb>
            <pools>
                <bean-instance-pools>
                    <strict-max-pool name="slsb-strict-max-pool" derive-size="from-worker-pools" instance-acquisition-timeout="5" instance-acquisition-timeout-unit="MINUTES"/>
                    <strict-max-pool name="mdb-strict-max-pool" derive-size="from-cpu-count" instance-acquisition-timeout="5" instance-acquisition-timeout-unit="MINUTES"/>
                </bean-instance-pools>
            </pools>
            <caches>
                <cache name="simple"/>
                <cache name="distributable" passivation-store-ref="infinispan" aliases="passivating clustered"/>
            </caches>
            <passivation-stores>
                <passivation-store name="infinispan" cache-container="ejb" max-size="10000"/>
            </passivation-stores>
            <async thread-pool-name="default"/>
            <timer-service thread-pool-name="default" default-data-store="default-file-store">
                <data-stores>
                    <file-data-store name="default-file-store" path="timer-service-data" relative-to="jboss.server.data.dir"/>
                </data-stores>
            </timer-service>
            <remote connector-ref="http-remoting-connector" thread-pool-name="default">
                <channel-creation-options>
                    <option name="READ_TIMEOUT" value="${prop.remoting-connector.read.timeout:20}" type="xnio"/>
                    <option name="MAX_OUTBOUND_MESSAGES" value="1234" type="remoting"/>
                </channel-creation-options>
            </remote>
            <thread-pools>
                <thread-pool name="default">
                    <max-threads count="10"/>
                    <keepalive-time time="100" unit="milliseconds"/>
                </thread-pool>
            </thread-pools>
            <iiop enable-by-default="false" use-qualified-name="false"/>
            <default-security-domain value="other"/>
            <default-missing-method-permissions-deny-access value="true"/>
            <statistics enabled="true"/>
            <log-system-exceptions value="true"/>
        </subsystem>
        <!--subsystem xmlns="urn:wildfly:elytron:1.2" final-providers="combined-providers" disallowed-providers="OracleUcrypto">
            <providers>
                <aggregate-providers name="combined-providers">
                    <providers name="elytron"/>
                    <providers name="openssl"/>
                </aggregate-providers>
                <provider-loader name="elytron" module="org.wildfly.security.elytron"/>
                <provider-loader name="openssl" module="org.wildfly.openssl"/>
            </providers>
            <audit-logging>
                <file-audit-log name="local-audit" path="audit.log" relative-to="jboss.server.log.dir" format="JSON"/>
            </audit-logging>
            <security-domains>
                <security-domain name="ApplicationDomain" default-realm="ApplicationRealm" permission-mapper="default-permission-mapper">
                    <realm name="ApplicationRealm" role-decoder="groups-to-roles"/>
                    <realm name="local"/>
                </security-domain>
                <security-domain name="ManagementDomain" default-realm="ManagementRealm" permission-mapper="default-permission-mapper">
                    <realm name="ManagementRealm" role-decoder="groups-to-roles"/>
                    <realm name="local" role-mapper="super-user-mapper"/>
                </security-domain>
            </security-domains>
            <security-realms>
                <identity-realm name="local" identity="$local"/>
                <properties-realm name="ApplicationRealm">
                    <users-properties path="application-users.properties" relative-to="jboss.server.config.dir" digest-realm-name="ApplicationRealm"/>
                    <groups-properties path="application-roles.properties" relative-to="jboss.server.config.dir"/>
                </properties-realm>
                <properties-realm name="ManagementRealm">
                    <users-properties path="mgmt-users.properties" relative-to="jboss.server.config.dir" digest-realm-name="ManagementRealm"/>
                    <groups-properties path="mgmt-groups.properties" relative-to="jboss.server.config.dir"/>
                </properties-realm>
            </security-realms>
            <mappers>
                <simple-permission-mapper name="default-permission-mapper" mapping-mode="first">
                    <permission-mapping>
                        <principal name="anonymous"/>
                        <permission class-name="org.wildfly.extension.batch.jberet.deployment.BatchPermission" module="org.wildfly.extension.batch.jberet" target-name="*"/>
                        <permission class-name="org.wildfly.transaction.client.RemoteTransactionPermission" module="org.wildfly.transaction.client"/>
                        <permission class-name="org.jboss.ejb.client.RemoteEJBPermission" module="org.jboss.ejb-client"/>
                    </permission-mapping>
                    <permission-mapping match-all="true">
                        <permission class-name="org.wildfly.security.auth.permission.LoginPermission"/>
                        <permission class-name="org.wildfly.extension.batch.jberet.deployment.BatchPermission" module="org.wildfly.extension.batch.jberet" target-name="*"/>
                        <permission class-name="org.wildfly.transaction.client.RemoteTransactionPermission" module="org.wildfly.transaction.client"/>
                        <permission class-name="org.jboss.ejb.client.RemoteEJBPermission" module="org.jboss.ejb-client"/>
                    </permission-mapping>
                </simple-permission-mapper>
                <constant-realm-mapper name="local" realm-name="local"/>
                <simple-role-decoder name="groups-to-roles" attribute="groups"/>
                <constant-role-mapper name="super-user-mapper">
                    <role name="SuperUser"/>
                </constant-role-mapper>
            </mappers>
            <http>
                <http-authentication-factory name="management-http-authentication" http-server-mechanism-factory="global" security-domain="ManagementDomain">
                    <mechanism-configuration>
                        <mechanism mechanism-name="DIGEST">
                            <mechanism-realm realm-name="ManagementRealm"/>
                        </mechanism>
                    </mechanism-configuration>
                </http-authentication-factory>
                <http-authentication-factory name="application-http-authentication" http-server-mechanism-factory="global" security-domain="ApplicationDomain">
                    <mechanism-configuration>
                        <mechanism mechanism-name="BASIC">
                            <mechanism-realm realm-name="Application Realm"/>
                        </mechanism>
                        <mechanism mechanism-name="FORM"/>
                    </mechanism-configuration>
                </http-authentication-factory>
                <provider-http-server-mechanism-factory name="global"/>
            </http>
            <sasl>
                <sasl-authentication-factory name="management-sasl-authentication" sasl-server-factory="configured" security-domain="ManagementDomain">
                    <mechanism-configuration>
                        <mechanism mechanism-name="JBOSS-LOCAL-USER" realm-mapper="local"/>
                        <mechanism mechanism-name="DIGEST-MD5">
                            <mechanism-realm realm-name="ManagementRealm"/>
                        </mechanism>
                    </mechanism-configuration>
                </sasl-authentication-factory>
                <sasl-authentication-factory name="application-sasl-authentication" sasl-server-factory="configured" security-domain="ApplicationDomain">
                    <mechanism-configuration>
                        <mechanism mechanism-name="JBOSS-LOCAL-USER" realm-mapper="local"/>
                        <mechanism mechanism-name="DIGEST-MD5">
                            <mechanism-realm realm-name="ApplicationRealm"/>
                        </mechanism>
                    </mechanism-configuration>
                </sasl-authentication-factory>
                <configurable-sasl-server-factory name="configured" sasl-server-factory="elytron">
                    <properties>
                        <property name="wildfly.sasl.local-user.default-user" value="$local"/>
                    </properties>
                </configurable-sasl-server-factory>
                <mechanism-provider-filtering-sasl-server-factory name="elytron" sasl-server-factory="global">
                    <filters>
                        <filter provider-name="WildFlyElytron"/>
                    </filters>
                </mechanism-provider-filtering-sasl-server-factory>
                <provider-sasl-server-factory name="global"/>
            </sasl>
            <credential-stores>
                <credential-store name="DSKeystore" modifiable="false" location="/opt/jboss/jboss-eap/standalone/configuration/__sistema_nome__-__sistema_ambiente__-DSKeystore.jceks" create="false">
                    <credential-reference clear-text="__DSKeystore_PASSWORD__"/>
                </credential-store>
                <credential-store name="CertKeystore" modifiable="false" location="/opt/jboss/jboss-eap/standalone/configuration/__sistema_nome__-__sistema_ambiente__-CertKeystore.jceks" create="false">
                    <credential-reference clear-text="__CertKeystore_PASSWORD__"/>
                </credential-store>
            </credential-stores>
        </subsystem-->
        <subsystem xmlns="urn:jboss:domain:io:2.0">
            <worker name="default"/>
            <buffer-pool name="default"/>
        </subsystem>
        <subsystem xmlns="urn:jboss:domain:infinispan:4.0">
            <cache-container name="server" aliases="singleton cluster" default-cache="default" module="org.wildfly.clustering.server">
                <transport lock-timeout="60000"/>
                <replicated-cache name="default">
                    <transaction mode="BATCH"/>
                </replicated-cache>
            </cache-container>
            <cache-container name="web" default-cache="dist" module="org.wildfly.clustering.web.infinispan">
                <transport lock-timeout="60000"/>
                <distributed-cache name="dist">
                    <locking isolation="REPEATABLE_READ"/>
                    <transaction mode="BATCH"/>
                    <file-store/>
                </distributed-cache>
            </cache-container>
            <cache-container name="ejb" aliases="sfsb" default-cache="dist" module="org.wildfly.clustering.ejb.infinispan">
                <transport lock-timeout="60000"/>
                <distributed-cache name="dist">
                    <locking isolation="REPEATABLE_READ"/>
                    <transaction mode="BATCH"/>
                    <file-store/>
                </distributed-cache>
            </cache-container>
            <cache-container name="hibernate" default-cache="local-query" module="org.hibernate.infinispan">
                <transport lock-timeout="60000"/>
                <local-cache name="local-query">
                    <eviction strategy="LRU" max-entries="10000"/>
                    <expiration max-idle="100000"/>
                </local-cache>
                <invalidation-cache name="entity">
                    <transaction mode="NON_XA"/>
                    <eviction strategy="LRU" max-entries="10000"/>
                    <expiration max-idle="100000"/>
                </invalidation-cache>
                <replicated-cache name="timestamps" mode="ASYNC"/>
            </cache-container>
        </subsystem>
        <subsystem xmlns="urn:jboss:domain:iiop-openjdk:2.0">
            <orb socket-binding="iiop"/>
            <initializers security="identity" transactions="spec"/>
            <security server-requires-ssl="false" client-requires-ssl="false"/>
        </subsystem>
        <subsystem xmlns="urn:jboss:domain:jaxrs:1.0"/>
        <subsystem xmlns="urn:jboss:domain:jca:5.0">
            <archive-validation enabled="true" fail-on-error="true" fail-on-warn="false"/>
            <bean-validation enabled="true"/>
            <default-workmanager>
                <short-running-threads>
                    <core-threads count="50"/>
                    <queue-length count="50"/>
                    <max-threads count="50"/>
                    <keepalive-time time="10" unit="seconds"/>
                </short-running-threads>
                <long-running-threads>
                    <core-threads count="50"/>
                    <queue-length count="50"/>
                    <max-threads count="50"/>
                    <keepalive-time time="10" unit="seconds"/>
                </long-running-threads>
            </default-workmanager>
            <cached-connection-manager/>
        </subsystem>
        <subsystem xmlns="urn:jboss:domain:jdr:1.0"/>
        <subsystem xmlns="urn:jboss:domain:jgroups:5.0">
            <channels default="ee">
                <channel name="ee" stack="tcp" cluster="ejb"/>
            </channels>
            <stacks>
                <stack name="udp">
                    <transport type="UDP" socket-binding="jgroups-udp"/>
                    <protocol type="PING"/>
                    <protocol type="MERGE3"/>
                    <protocol type="FD_SOCK"/>
                    <protocol type="FD_ALL"/>
                    <protocol type="VERIFY_SUSPECT"/>
                    <protocol type="pbcast.NAKACK2"/>
                    <protocol type="UNICAST3"/>
                    <protocol type="pbcast.STABLE"/>
                    <protocol type="pbcast.GMS"/>
                    <protocol type="UFC"/>
                    <protocol type="MFC"/>
                    <protocol type="FRAG2"/>
                </stack>
                <stack name="tcp">
                    <transport type="TCP" socket-binding="jgroups-tcp"/>
                    <protocol type="org.jgroups.protocols.TCPPING">
                        <!--property name="initial_hosts">
                            ${jboss.cluster.tcp.initial_hosts}
                        </property-->
                    </protocol>
                    <protocol type="MERGE3"/>
                    <protocol type="FD_SOCK"/>
                    <protocol type="FD_ALL"/>
                    <protocol type="VERIFY_SUSPECT"/>
                    <protocol type="pbcast.NAKACK2"/>
                    <protocol type="UNICAST3"/>
                    <protocol type="pbcast.STABLE"/>
                    <protocol type="pbcast.GMS"/>
                    <protocol type="MFC"/>
                    <protocol type="FRAG2"/>
                </stack>
            </stacks>
        </subsystem>
        <subsystem xmlns="urn:jboss:domain:jmx:1.3">
            <expose-resolved-model/>
            <expose-expression-model/>
            <remoting-connector/>
        </subsystem>
        <subsystem xmlns="urn:jboss:domain:jpa:1.1">
            <jpa default-datasource="" default-extended-persistence-inheritance="DEEP"/>
        </subsystem>
        <subsystem xmlns="urn:jboss:domain:jsf:1.0"/>
        <subsystem xmlns="urn:jboss:domain:jsr77:1.0"/>
        <subsystem xmlns="urn:jboss:domain:mail:3.0">
            <mail-session name="default" jndi-name="java:jboss/mail/Default">
                <smtp-server outbound-socket-binding-ref="mail-smtp"/>
            </mail-session>
        </subsystem>
        <subsystem xmlns="urn:jboss:domain:modcluster:3.0">
            <mod-cluster-config advertise-socket="modcluster" proxies="proxy1 proxy2" balancer="${jboss_modcluster_balancer:mybalancer}" load-balancing-group="${jboss_modcluster_balancer:mybalancer}" connector="ajp">
                <dynamic-load-provider>
                    <load-metric type="cpu"/>
                </dynamic-load-provider>
            </mod-cluster-config>
        </subsystem>
        <subsystem xmlns="urn:jboss:domain:naming:2.0">
            <bindings>
                <simple name="java:global/hotrod/server_list" value="__DATAGRID1_HOST__:__DATAGRID1_PORT__;__DATAGRID2_HOST__:__DATAGRID2_PORT__"/>
                <simple name="java:global/hotrod/connection_timeout" value="60000"/>
            </bindings>
            <remote-naming/>
        </subsystem>
        <subsystem xmlns="urn:jboss:domain:pojo:1.0"/>
        <subsystem xmlns="urn:jboss:domain:remoting:4.0">
            <endpoint/>
            <http-connector name="http-remoting-connector" connector-ref="default" security-realm="ApplicationRealm"/>
        </subsystem>
        <subsystem xmlns="urn:jboss:domain:resource-adapters:5.0">
            <resource-adapters>
                <resource-adapter id="wmq.jmsra.rar">
                    <archive>
                        wmq.jmsra.rar
                    </archive>
                    <transaction-support>NoTransaction</transaction-support>
                    <connection-definitions>
                        <connection-definition class-name="com.ibm.mq.connector.outbound.ManagedQueueConnectionFactoryImpl" jndi-name="java:jboss/jms/SinbcQueueConnectionFactory" enabled="true" pool-name="java:jboss/jms/SinbcQueueConnectionFactory">
                            <config-property name="channel">
                                __SINBC_WSMQ_CHANNEL__
                            </config-property>
                            <config-property name="hostName">
                                __SINBC_WSMQ_HOSTNAME__
                            </config-property>
                            <config-property name="transportType">
                                __SINBC_WSMQ_TRANSPORTTYPE__
                            </config-property>
                            <config-property name="queueManager">
                                __SINBC_WSMQ_QUEUEMANAGER__
                            </config-property>
                            <config-property name="userName">
                                __SINBC_WSMQ_USERNAME__
                            </config-property>
                            <config-property name="port">
                                __SINBC_WSMQ_PORT__
                            </config-property>
                            <pool>
                                <min-pool-size>__SINBC_WSMQ_MINPOOL__</min-pool-size>
                                <max-pool-size>__SINBC_WSMQ_MAXPOOL__</max-pool-size>
                            </pool>
                            <timeout>
                                <idle-timeout-minutes>3</idle-timeout-minutes>
                            </timeout>
                            <validation>
                                <validate-on-match>false</validate-on-match>
                            </validation>
                        </connection-definition>
                        <connection-definition class-name="com.ibm.mq.connector.outbound.ManagedQueueConnectionFactoryImpl" jndi-name="java:jboss/jms/SiibcQueueConnectionFactory" pool-name="java:jboss/jms/SiibcQueueConnectionFactory">
                            <config-property name="channel">
                                __SINBC_WSMQ_CHANNEL__
                            </config-property>
                            <config-property name="hostName">
                                __SINBC_WSMQ_HOSTNAME__
                            </config-property>
                            <config-property name="transportType">
                                __SINBC_WSMQ_TRANSPORTTYPE__
                            </config-property>
                            <config-property name="queueManager">
                                __SINBC_WSMQ_QUEUEMANAGER__
                            </config-property>
                            <config-property name="userName">
                                __SINBC_WSMQ_USERNAME__
                            </config-property>
                            <config-property name="port">
                                __SINBC_WSMQ_PORT__
                            </config-property>
                            <pool>
                                <min-pool-size>__SINBC_WSMQ_MINPOOL__</min-pool-size>
                                <max-pool-size>__SINBC_WSMQ_MAXPOOL__</max-pool-size>
                            </pool>
                            <timeout>
                                <idle-timeout-minutes>3</idle-timeout-minutes>
                            </timeout>
                            <validation>
                                <validate-on-match>false</validate-on-match>
                            </validation>
                        </connection-definition>
                    </connection-definitions>
                    <admin-objects>
                        <admin-object class-name="com.ibm.mq.connector.outbound.MQQueueProxy" jndi-name="java:jboss/jms/rsp_consulta_parm_jogos" enabled="true" use-java-context="false" pool-name="java:jboss/jms/rsp_consulta_parm_jogos">
                            <config-property name="baseQueueName">
                                SIBAR.RSP.CONSULTA_PARM_JOGOS
                            </config-property>
                            <config-property name="targetClient">
                                MQ
                            </config-property>
                        </admin-object>
                        <admin-object class-name="com.ibm.mq.connector.outbound.MQQueueProxy" jndi-name="java:jboss/jms/rsp_valida_permissao" enabled="true" use-java-context="false" pool-name="java:jboss/jms/rsp_valida_permissao">
                            <config-property name="baseQueueName">
                                SIBAR.RSP.VALIDA_PERMISSAO
                            </config-property>
                            <config-property name="targetClient">
                                MQ
                            </config-property>
                        </admin-object>
                        <admin-object class-name="com.ibm.mq.connector.outbound.MQQueueProxy" jndi-name="java:jboss/jms/req_consulta_pj" enabled="true" use-java-context="false" pool-name="java:jboss/jms/req_consulta_pj">
                            <config-property name="baseQueueName">
                                SIISO.REQ.CONSULTA_PJ
                            </config-property>
                            <config-property name="targetClient">
                                MQ
                            </config-property>
                        </admin-object>
                        <admin-object class-name="com.ibm.mq.connector.outbound.MQQueueProxy" jndi-name="java:jboss/jms/rsp_manutencao_endereco_fgts" enabled="true" use-java-context="false" pool-name="java:jboss/jms/rsp_manutencao_endereco_fgts">
                            <config-property name="baseQueueName">
                                SIBAR.RSP.MANUTENCAO_ENDERECO_FGTS
                            </config-property>
                            <config-property name="targetClient">
                                MQ
                            </config-property>
                        </admin-object>
                        <admin-object class-name="com.ibm.mq.connector.outbound.MQQueueProxy" jndi-name="java:jboss/jms/rsp_monitoracao" enabled="true" use-java-context="false" pool-name="java:jboss/jms/rsp_monitoracao">
                            <config-property name="baseQueueName">
                                ${sinbc.wsmq.mdb.rsp_monitoracao}
                            </config-property>
                            <config-property name="targetClient">
                                MQ
                            </config-property>
                        </admin-object>
                        <admin-object class-name="com.ibm.mq.connector.outbound.MQQueueProxy" jndi-name="java:jboss/jms/rsp_consulta_cpf" enabled="true" use-java-context="false" pool-name="java:jboss/jms/rsp_consulta_cpf">
                            <config-property name="baseQueueName">
                                SIBAR.RSP.CONSULTA_CPF
                            </config-property>
                            <config-property name="targetClient">
                                MQ
                            </config-property>
                        </admin-object>
                        <admin-object class-name="com.ibm.mq.connector.outbound.MQQueueProxy" jndi-name="java:jboss/jms/rsp_manutencao_cliente" enabled="true" use-java-context="false" pool-name="java:jboss/jms/rsp_manutencao_cliente">
                            <config-property name="baseQueueName">
                                SIBAR.RSP.MANUTENCAO_CLIENTE
                            </config-property>
                            <config-property name="targetClient">
                                MQ
                            </config-property>
                        </admin-object>
                        <admin-object class-name="com.ibm.mq.connector.outbound.MQQueueProxy" jndi-name="java:jboss/jms/req_servicos_simtx" enabled="true" use-java-context="false" pool-name="java:jboss/jms/req_servicos_simtx">
                            <config-property name="baseQueueName">
                                SIMTX.REQ.INTERNETBANKING
                            </config-property>
                            <config-property name="targetClient">
                                MQ
                            </config-property>
                        </admin-object>
                        <admin-object class-name="com.ibm.mq.connector.outbound.MQQueueProxy" jndi-name="java:jboss/jms/req_manutencao_cliente" enabled="true" use-java-context="false" pool-name="java:jboss/jms/req_manutencao_cliente">
                            <config-property name="baseQueueName">
                                SIBAR.REQ.MANUTENCAO_CLIENTE
                            </config-property>
                            <config-property name="targetClient">
                                MQ
                            </config-property>
                        </admin-object>
                        <admin-object class-name="com.ibm.mq.connector.outbound.MQQueueProxy" jndi-name="java:jboss/jms/req_consulta_parm_jogos" enabled="true" use-java-context="false" pool-name="java:jboss/jms/req_consulta_parm_jogos">
                            <config-property name="baseQueueName">
                                SIBAR.REQ.CONSULTA_PARM_JOGOS
                            </config-property>
                            <config-property name="targetClient">
                                MQ
                            </config-property>
                        </admin-object>
                        <admin-object class-name="com.ibm.mq.connector.outbound.MQQueueProxy" jndi-name="java:jboss/jms/rsp_servicos_barramento" enabled="true" use-java-context="false" pool-name="java:jboss/jms/rsp_servicos_barramento">
                            <config-property name="baseQueueName">
                                SIBAR.RSP.INTERNET_BANKING
                            </config-property>
                            <config-property name="targetClient">
                                MQ
                            </config-property>
                        </admin-object>
                        <admin-object class-name="com.ibm.mq.connector.outbound.MQQueueProxy" jndi-name="java:jboss/jms/rsp_manutencao_jogos" enabled="true" use-java-context="false" pool-name="java:jboss/jms/rsp_manutencao_jogos">
                            <config-property name="baseQueueName">
                                SIBAR.RSP.MANUTENCAO_JOGOS
                            </config-property>
                            <config-property name="targetClient">
                                MQ
                            </config-property>
                        </admin-object>
                        <admin-object class-name="com.ibm.mq.connector.outbound.MQQueueProxy" jndi-name="java:jboss/jms/req_consulta_fgts" enabled="true" use-java-context="false" pool-name="java:jboss/jms/req_consulta_fgts">
                            <config-property name="baseQueueName">
                                SIBAR.REQ.CONSULTA_FGTS
                            </config-property>
                            <config-property name="targetClient">
                                MQ
                            </config-property>
                        </admin-object>
                        <admin-object class-name="com.ibm.mq.connector.outbound.MQQueueProxy" jndi-name="java:jboss/jms/rsp_servicos_simtx" enabled="true" use-java-context="false" pool-name="java:jboss/jms/rsp_servicos_simtx">
                            <config-property name="baseQueueName">
                                SIMTX.RSP.INTERNETBANKING
                            </config-property>
                            <config-property name="targetClient">
                                MQ
                            </config-property>
                        </admin-object>
                        <admin-object class-name="com.ibm.mq.connector.outbound.MQQueueProxy" jndi-name="java:jboss/jms/rsp_siibc_caixa_seguros" enabled="true" use-java-context="false" pool-name="java:jboss/jms/rsp_siibc_caixa_seguros">
                            <config-property name="baseQueueName">
                                SIIBC.RSP.CAIXA_SEGUROS
                            </config-property>
                            <config-property name="targetClient">
                                MQ
                            </config-property>
                        </admin-object>
                        <admin-object class-name="com.ibm.mq.connector.outbound.MQQueueProxy" jndi-name="java:jboss/jms/rsp_SINCE_SIIBC_ENVIO_CONTRATO" enabled="true" use-java-context="false" pool-name="java:jboss/jms/rsp_SINCE_SIIBC_ENVIO_CONTRATO">
                            <config-property name="baseQueueName">
                                SINCE.RSP.SINCE.SIIBC.ENVIO_CONTRATO
                            </config-property>
                            <config-property name="targetClient">
                                MQ
                            </config-property>
                        </admin-object>
                        <admin-object class-name="com.ibm.mq.connector.outbound.MQQueueProxy" jndi-name="java:jboss/jms/req_valida_permissao" enabled="true" use-java-context="false" pool-name="java:jboss/jms/req_valida_permissao">
                            <config-property name="baseQueueName">
                                SIBAR.REQ.VALIDA_PERMISSAO
                            </config-property>
                            <config-property name="targetClient">
                                MQ
                            </config-property>
                        </admin-object>
                        <admin-object class-name="com.ibm.mq.connector.outbound.MQQueueProxy" jndi-name="java:jboss/jms/req_SIIBC_SINCE_REQUISICAO_CONTRATO" enabled="true" use-java-context="false" pool-name="java:jboss/jms/req_SIIBC_SINCE_REQUISICAO_CONTRATO">
                            <config-property name="baseQueueName">
                                SINCE.REQ.SIIBC.SINCE.REQUISICAO_CONTRATO
                            </config-property>
                            <config-property name="targetClient">
                                MQ
                            </config-property>
                        </admin-object>
                        <admin-object class-name="com.ibm.mq.connector.outbound.MQQueueProxy" jndi-name="java:jboss/jms/req_manutencao_conta" enabled="true" use-java-context="false" pool-name="java:jboss/jms/req_manutencao_conta">
                            <config-property name="baseQueueName">
                                SIBAR.REQ.MANUTENCAO_CONTA
                            </config-property>
                            <config-property name="targetClient">
                                MQ
                            </config-property>
                        </admin-object>
                        <admin-object class-name="com.ibm.mq.connector.outbound.MQQueueProxy" jndi-name="java:jboss/jms/rsp_consulta_conta" enabled="true" use-java-context="false" pool-name="java:jboss/jms/rsp_consulta_conta">
                            <config-property name="baseQueueName">
                                SIBAR.RSP.CONSULTA_CONTA
                            </config-property>
                            <config-property name="targetClient">
                                MQ
                            </config-property>
                        </admin-object>
                        <admin-object class-name="com.ibm.mq.connector.outbound.MQQueueProxy" jndi-name="java:jboss/jms/req_consulta_corporativa" enabled="true" use-java-context="false" pool-name="java:jboss/jms/req_consulta_corporativa">
                            <config-property name="baseQueueName">
                                SIICO.REQ.CONSULTA_CORPORATIVA
                            </config-property>
                            <config-property name="targetClient">
                                MQ
                            </config-property>
                        </admin-object>
                        <admin-object class-name="com.ibm.mq.connector.outbound.MQQueueProxy" jndi-name="java:jboss/jms/req_pj_manutencao_cadastral" enabled="true" use-java-context="false" pool-name="java:jboss/jms/req_pj_manutencao_cadastral">
                            <config-property name="baseQueueName">
                                SIISO.REQ.PJ_MANUTENCAO_CADASTRAL
                            </config-property>
                            <config-property name="targetClient">
                                MQ
                            </config-property>
                        </admin-object>
                        <admin-object class-name="com.ibm.mq.connector.outbound.MQQueueProxy" jndi-name="java:jboss/jms/rsp_consulta_conta_sid09" enabled="true" use-java-context="false" pool-name="java:jboss/jms/rsp_consulta_conta_sid09">
                            <config-property name="baseQueueName">
                                SIBAR.RSP.CONSULTA_CONTA_SID09
                            </config-property>
                            <config-property name="targetClient">
                                MQ
                            </config-property>
                        </admin-object>
                        <admin-object class-name="com.ibm.mq.connector.outbound.MQQueueProxy" jndi-name="java:jboss/jms/rsp_consulta_fgts" enabled="true" use-java-context="false" pool-name="java:jboss/jms/rsp_consulta_fgts">
                            <config-property name="baseQueueName">
                                SIBAR.RSP.CONSULTA_FGTS
                            </config-property>
                            <config-property name="targetClient">
                                MQ
                            </config-property>
                        </admin-object>
                        <admin-object class-name="com.ibm.mq.connector.outbound.MQQueueProxy" jndi-name="java:jboss/jms/rsp_consulta_cotacoes" enabled="true" use-java-context="false" pool-name="java:jboss/jms/rsp_consulta_cotacoes">
                            <config-property name="baseQueueName">
                                SIBAR.RSP.CONSULTA_COTACOES
                            </config-property>
                            <config-property name="targetClient">
                                MQ
                            </config-property>
                        </admin-object>
                        <admin-object class-name="com.ibm.mq.connector.outbound.MQQueueProxy" jndi-name="java:jboss/jms/req_consulta_conta_sid09" enabled="true" use-java-context="false" pool-name="java:jboss/jms/req_consulta_conta_sid09">
                            <config-property name="baseQueueName">
                                SIBAR.REQ.CONSULTA_CONTA_SID09
                            </config-property>
                            <config-property name="targetClient">
                                MQ
                            </config-property>
                        </admin-object>
                        <admin-object class-name="com.ibm.mq.connector.outbound.MQQueueProxy" jndi-name="java:jboss/jms/req_consulta_cotacoes" enabled="true" use-java-context="false" pool-name="java:jboss/jms/req_consulta_cotacoes">
                            <config-property name="baseQueueName">
                                SIBAR.REQ.CONSULTA_COTACOES
                            </config-property>
                            <config-property name="targetClient">
                                MQ
                            </config-property>
                        </admin-object>
                        <admin-object class-name="com.ibm.mq.connector.outbound.MQQueueProxy" jndi-name="java:jboss/jms/rsp_manutencao_conta" enabled="true" use-java-context="false" pool-name="java:jboss/jms/rsp_manutencao_conta">
                            <config-property name="baseQueueName">
                                SIBAR.RSP.MANUTENCAO_CONTA
                            </config-property>
                            <config-property name="targetClient">
                                MQ
                            </config-property>
                        </admin-object>
                        <admin-object class-name="com.ibm.mq.connector.outbound.MQQueueProxy" jndi-name="java:jboss/jms/rsp_consulta_pj" enabled="true" use-java-context="false" pool-name="java:jboss/jms/rsp_consulta_pj">
                            <config-property name="baseQueueName">
                                SIISO.RSP.CONSULTA_PJ
                            </config-property>
                            <config-property name="targetClient">
                                MQ
                            </config-property>
                        </admin-object>
                        <admin-object class-name="com.ibm.mq.connector.outbound.MQQueueProxy" jndi-name="java:jboss/jms/rsp_registrato" enabled="true" use-java-context="false" pool-name="java:jboss/jms/rsp_registrato">
                            <config-property name="baseQueueName">
                                SIIBC.RSP.REGISTRATO
                            </config-property>
                            <config-property name="targetClient">
                                MQ
                            </config-property>
                        </admin-object>
                        <admin-object class-name="com.ibm.mq.connector.outbound.MQQueueProxy" jndi-name="java:jboss/jms/req_consulta_conta" enabled="true" use-java-context="false" pool-name="java:jboss/jms/req_consulta_conta">
                            <config-property name="baseQueueName">
                                SIBAR.REQ.CONSULTA_CONTA
                            </config-property>
                            <config-property name="targetClient">
                                MQ
                            </config-property>
                        </admin-object>
                        <admin-object class-name="com.ibm.mq.connector.outbound.MQQueueProxy" jndi-name="java:jboss/jms/req_servicos_barramento" enabled="true" use-java-context="false" pool-name="java:jboss/jms/req_servicos_barramento">
                            <config-property name="baseQueueName">
                                SIBAR.REQ.INTERNET_BANKING
                            </config-property>
                            <config-property name="targetClient">
                                MQ
                            </config-property>
                        </admin-object>
                        <admin-object class-name="com.ibm.mq.connector.outbound.MQQueueProxy" jndi-name="java:jboss/jms/req_caixa_seguros" enabled="true" use-java-context="false" pool-name="java:jboss/jms/req_caixa_seguros">
                            <config-property name="baseQueueName">
                                SIBAR.REQ.CAIXA_SEGUROS
                            </config-property>
                            <config-property name="targetClient">
                                MQ
                            </config-property>
                        </admin-object>
                        <admin-object class-name="com.ibm.mq.connector.outbound.MQQueueProxy" jndi-name="java:jboss/jms/rsp_pj_manutencao_cadastral" enabled="true" use-java-context="false" pool-name="java:jboss/jms/rsp_pj_manutencao_cadastral">
                            <config-property name="baseQueueName">
                                SIISO.RSP.PJ_MANUTENCAO_CADASTRAL
                            </config-property>
                            <config-property name="targetClient">
                                MQ
                            </config-property>
                        </admin-object>
                        <admin-object class-name="com.ibm.mq.connector.outbound.MQQueueProxy" jndi-name="java:jboss/jms/req_consulta_cpf" enabled="true" use-java-context="false" pool-name="java:jboss/jms/req_consulta_cpf">
                            <config-property name="baseQueueName">
                                SIBAR.REQ.CONSULTA_CPF
                            </config-property>
                            <config-property name="targetClient">
                                MQ
                            </config-property>
                        </admin-object>
                        <admin-object class-name="com.ibm.mq.connector.outbound.MQQueueProxy" jndi-name="java:jboss/jms/rsp_consulta_corporativa" enabled="true" use-java-context="false" pool-name="java:jboss/jms/rsp_consulta_corporativa">
                            <config-property name="baseQueueName">
                                SIICO.RSP.CONSULTA_CORPORATIVA
                            </config-property>
                            <config-property name="targetClient">
                                MQ
                            </config-property>
                        </admin-object>
                        <admin-object class-name="com.ibm.mq.connector.outbound.MQQueueProxy" jndi-name="java:jboss/jms/req_manutencao_endereco_fgts" enabled="true" use-java-context="false" pool-name="java:jboss/jms/req_manutencao_endereco_fgts">
                            <config-property name="baseQueueName">
                                SIBAR.REQ.MANUTENCAO_ENDERECO_FGTS
                            </config-property>
                            <config-property name="targetClient">
                                MQ
                            </config-property>
                        </admin-object>
                        <admin-object class-name="com.ibm.mq.connector.outbound.MQQueueProxy" jndi-name="java:jboss/jms/req_manutencao_jogos" enabled="true" use-java-context="false" pool-name="java:jboss/jms/req_manutencao_jogos">
                            <config-property name="baseQueueName">
                                SIBAR.REQ.MANUTENCAO_JOGOS
                            </config-property>
                            <config-property name="targetClient">
                                MQ
                            </config-property>
                        </admin-object>
                    </admin-objects>
                </resource-adapter>
            </resource-adapters>
        </subsystem>
        <subsystem xmlns="urn:jboss:domain:request-controller:1.0"/>
        <subsystem xmlns="urn:jboss:domain:sar:1.0"/>
        <subsystem xmlns="urn:jboss:domain:security:2.0">
            <security-domains>
                <security-domain name="ldapRealm" cache-type="default">
                    <authentication>
                        <login-module code="org.jboss.security.auth.spi.LdapLoginModule" flag="required">
                            <module-option name="java.naming.factory.initial" value="com.sun.jndi.ldap.LdapCtxFactory"/>
                            <module-option name="java.naming.provider.url" value="__LDAP_HOST__"/>
                            <module-option name="java.naming.security.authentication" value="simple"/>
                            <module-option name="principalDNSuffix" value=",ou=people,o=caixa"/>
                            <module-option name="principalDNPrefix" value="uid="/>
                            <module-option name="rolesCtxDN" value="ou=Groups,o=caixa"/>
                            <module-option name="roleAttributeID" value="cn"/>
                            <module-option name="roleAttributeIsDN" value="false"/>
                            <module-option name="uidAttributeID" value="uniqueMember"/>
                            <module-option name="matchOnUserDN" value="true"/>
                        </login-module>
                    </authentication>
                </security-domain>
                <security-domain name="other" cache-type="default">
                    <authentication>
                        <login-module code="Remoting" flag="optional">
                            <module-option name="password-stacking" value="useFirstPass"/>
                        </login-module>
                        <login-module code="RealmDirect" flag="required">
                            <module-option name="password-stacking" value="useFirstPass"/>
                        </login-module>
                    </authentication>
                </security-domain>
                <security-domain name="jboss-web-policy" cache-type="default">
                    <authorization>
                        <policy-module code="Delegating" flag="required"/>
                    </authorization>
                </security-domain>
                <security-domain name="jboss-ejb-policy" cache-type="default">
                    <authorization>
                        <policy-module code="Delegating" flag="required"/>
                    </authorization>
                </security-domain>
                <security-domain name="jaspitest" cache-type="default">
                    <authentication-jaspi>
                        <login-module-stack name="dummy">
                            <login-module code="Dummy" flag="optional"/>
                        </login-module-stack>
                        <auth-module code="Dummy"/>
                    </authentication-jaspi>
                </security-domain>
            </security-domains>
        </subsystem>
        <subsystem xmlns="urn:jboss:domain:security-manager:1.0">
            <deployment-permissions>
                <maximum-set>
                    <permission class="java.security.AllPermission"/>
                </maximum-set>
            </deployment-permissions>
        </subsystem>
        <subsystem xmlns="urn:jboss:domain:singleton:1.0">
            <singleton-policies default="default">
                <singleton-policy name="default" cache-container="server">
                    <simple-election-policy/>
                </singleton-policy>
            </singleton-policies>
        </subsystem>
        <subsystem xmlns="urn:jboss:domain:transactions:4.0">
            <core-environment>
                <process-id>
                    <uuid/>
                </process-id>
            </core-environment>
            <recovery-environment socket-binding="txn-recovery-environment" status-socket-binding="txn-status-manager"/>
            <object-store path="tx-object-store" relative-to="jboss.server.data.dir"/>
        </subsystem>
        <subsystem xmlns="urn:jboss:domain:undertow:4.0" default-virtual-host="sinbc" instance-id="${jboss.server.name}">
            <buffer-cache name="default"/>
            <server name="default-server" default-host="sinbc">
                <ajp-listener name="ajp" socket-binding="ajp" record-request-start-time="true"/>
                <http-listener name="default" socket-binding="http" record-request-start-time="true" proxy-address-forwarding="true"/>
                <host name="sinbc" alias="sinbc" default-response-code="404" disable-console-redirect="false">
                    <access-log pattern="%h %v %u %t %r %b %s %D" directory="access" relative-to="jboss.server.log.dir"/>
                </host>
            </server>
            <servlet-container name="default">
                <jsp-config x-powered-by="false"/>
                <websockets/>
            </servlet-container>
        </subsystem>
        <subsystem xmlns="urn:jboss:domain:webservices:2.0">
            <wsdl-host>${jboss.bind.address:127.0.0.1}</wsdl-host>
            <endpoint-config name="Standard-Endpoint-Config"/>
            <endpoint-config name="Recording-Endpoint-Config">
                <pre-handler-chain name="recording-handlers" protocol-bindings="##SOAP11_HTTP ##SOAP11_HTTP_MTOM ##SOAP12_HTTP ##SOAP12_HTTP_MTOM">
                    <handler name="RecordingHandler" class="org.jboss.ws.common.invocation.RecordingServerHandler"/>
                </pre-handler-chain>
            </endpoint-config>
            <client-config name="Standard-Client-Config"/>
        </subsystem>
        <subsystem xmlns="urn:jboss:domain:weld:4.0"/>
    </profile>
    <interfaces>
        <interface name="management">
            <inet-address value="${jboss.bind.address.management:127.0.0.1}"/>
        </interface>
        <interface name="public">
            <inet-address value="${jboss.bind.address:127.0.0.1}"/>
        </interface>
        <interface name="private">
            <inet-address value="${jboss.bind.address.private:127.0.0.1}"/>
        </interface>
        <interface name="unsecure">
            <inet-address value="${jboss.bind.address.unsecure:127.0.0.1}"/>
        </interface>
    </interfaces>
    <socket-binding-group name="standard-sockets" default-interface="public" port-offset="${jboss.socket.binding.port-offset:0}">
        <socket-binding name="management-http" interface="management" port="${jboss.management.http.port:9990}"/>
        <socket-binding name="management-https" interface="management" port="${jboss.management.https.port:9993}"/>
        <socket-binding name="ajp" port="${jboss.ajp.port:8009}"/>
        <socket-binding name="http" port="${jboss.http.port:8080}"/>
        <socket-binding name="https" port="${jboss.https.port:8443}"/>
        <socket-binding name="iiop" interface="unsecure" port="3528"/>
        <socket-binding name="iiop-ssl" interface="unsecure" port="3529"/>
        <socket-binding name="jgroups-mping" interface="private" port="0" multicast-address="${jboss.default.multicast.address:230.0.0.4}" multicast-port="45700"/>
        <socket-binding name="jgroups-tcp" interface="private" port="7600"/>
        <socket-binding name="jgroups-udp" interface="private" port="55200" multicast-address="${jboss.default.multicast.address:230.0.0.4}" multicast-port="45688"/>
        <socket-binding name="modcluster" port="0" multicast-address="${jboss.modcluster.multicast.address:224.0.1.105}" multicast-port="23364"/>
        <socket-binding name="txn-recovery-environment" port="4712"/>
        <socket-binding name="txn-status-manager" port="4713"/>
        <outbound-socket-binding name="mail-smtp">
            <remote-destination host="localhost" port="25"/>
        </outbound-socket-binding>
        <outbound-socket-binding name="proxy1" fixed-source-port="false">
            <remote-destination host="${http.modcluster.proxy1:127.0.0.1}" port="6666"/>
        </outbound-socket-binding>
        <outbound-socket-binding name="proxy2" fixed-source-port="false">
            <remote-destination host="${http.modcluster.proxy2:127.0.0.2}" port="6666"/>
        </outbound-socket-binding>
    </socket-binding-group>
</server>
