2026-11-30T11:39:28.7694587Z ##[section]Starting: Logs da Aplicação
2026-11-30T11:39:28.7698002Z ==============================================================================
2026-11-30T11:39:28.7698080Z Task         : Bash
2026-11-30T11:39:28.7698121Z Description  : Run a Bash script on macOS, Linux, or Windows
2026-11-30T11:39:28.7698193Z Version      : 3.227.0
2026-11-30T11:39:28.7698234Z Author       : Microsoft Corporation
2026-11-30T11:39:28.7698286Z Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/utility/bash
2026-11-30T11:39:28.7698365Z ==============================================================================
2026-11-30T11:39:29.6784775Z Generating script.
2026-11-30T11:39:29.6799574Z ========================== Starting Command Output ===========================
2026-11-30T11:39:29.6806881Z [command]/bin/bash /opt/ads-agent/_work/_temp/24db4b71-a79d-41c4-a8fc-3586eafe3481.sh
2026-11-30T11:39:29.6872401Z + shopt -s expand_aliases
2026-11-30T11:39:29.6872564Z + [[ -n okd4_nprd ]]
2026-11-30T11:39:29.6872739Z + [[ okd4_nprd =~ ocp ]]
2026-11-30T11:39:29.6872875Z + [[ -n okd4_nprd ]]
2026-11-30T11:39:29.6873235Z + [[ okd4_nprd =~ (okd4|openshift) ]]
2026-11-30T11:39:29.6873397Z + app=sidcx-backend-quarkus-des
2026-11-30T11:39:29.6873508Z + oc version
2026-11-30T11:39:29.8297430Z oc v3.11.0+0cbc58b
2026-11-30T11:39:29.8297648Z kubernetes v1.11.0+d4cacc0
2026-11-30T11:39:29.8297954Z features: Basic-Auth GSSAPI Kerberos SPNEGO
2026-11-30T11:39:34.8388727Z 
2026-11-30T11:39:34.8389773Z Server https://api.nprd.caixa:6443
2026-11-30T11:39:34.8390121Z kubernetes v1.25.0-2824+27e744f55d2e99-dirty
2026-11-30T11:39:34.8426663Z ++ oc get pod -l name=sidcx-backend-quarkus-des -n sidcx-des -o 'jsonpath={range .items[*]}{.metadata.name}{"\n"}' --sort-by=.metadata.creationTimestamp
2026-11-30T11:39:34.8430039Z ++ tac
2026-11-30T11:39:34.8430676Z ++ grep -v '^$'
2026-11-30T11:39:34.8430855Z ++ head -n1
2026-11-30T11:39:35.8534067Z + last_pod=sidcx-backend-quarkus-des-455-7wd45
2026-11-30T11:39:35.8534705Z + echo 'Logs do POD: sidcx-backend-quarkus-des-455-7wd45'
2026-11-30T11:39:35.8535500Z + oc logs sidcx-backend-quarkus-des-455-7wd45 -c sidcx-backend-quarkus-des -n sidcx-des
2026-11-30T11:39:35.8535787Z Logs do POD: sidcx-backend-quarkus-des-455-7wd45
2026-11-30T11:39:36.1875729Z exec java -Dquarkus.http.host=0.0.0.0 -Dquarkus.http.port=8080 -Djava.util.logging.manager=org.jboss.logmanager.LogManager -Djavax.net.ssl.trustStore=/deployments/caixa-truststore-acteste-nprd.jks -javaagent:/deployments/lib/main/com.microsoft.azure.applicationinsights-agent-3.5.2.jar -Dhttps.proxyHost=proxydes.caixa -Dhttps.proxyPort=80 -Dhttp.nonProxyHosts=*.caixa|*.caixa.gov.br|10.0.0.0/8 -XX:+ExitOnOutOfMemoryError -cp . -jar /deployments/quarkus-run.jar
2026-11-30T11:39:36.1876316Z OpenJDK 64-Bit Server VM warning: Sharing is only supported for boot loader classes because bootstrap classpath has been appended
2026-11-30T11:39:36.1877429Z 2026-11-30 08:39:34.810-03:00 WARN  c.a.c.h.netty.implementation.Utility - The following Netty dependencies have versions that do not match the versions specified in the azure-core-http-netty pom.xml file. This may result in unexpected behavior. If your application runs without issue this message can be ignored, otherwise please update the Netty dependencies to match the versions specified in the pom.xml file. Versions found in runtime: 'io.netty:netty-common' version not found (expected: 4.1.101.Final),'io.netty:netty-handler' version not found (expected: 4.1.101.Final),'io.netty:netty-handler-proxy' version not found (expected: 4.1.101.Final),'io.netty:netty-buffer' version not found (expected: 4.1.101.Final),'io.netty:netty-codec' version not found (expected: 4.1.101.Final),'io.netty:netty-codec-http' version not found (expected: 4.1.101.Final),'io.netty:netty-codec-http2' version not found (expected: 4.1.101.Final)
2026-11-30T11:39:36.1967487Z ##[section]Finishing: Logs da Aplicação
