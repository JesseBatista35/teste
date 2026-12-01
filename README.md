2026-11-25T20:26:30.6090136Z ##[section]Starting: Logs da Aplicação
2026-11-25T20:26:30.6094371Z ==============================================================================
2026-11-25T20:26:30.6094603Z Task         : Bash
2026-11-25T20:26:30.6094648Z Description  : Run a Bash script on macOS, Linux, or Windows
2026-11-25T20:26:30.6094712Z Version      : 3.227.0
2026-11-25T20:26:30.6094769Z Author       : Microsoft Corporation
2026-11-25T20:26:30.6094820Z Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/utility/bash
2026-11-25T20:26:30.6094888Z ==============================================================================
2026-11-25T20:26:31.4077906Z Generating script.
2026-11-25T20:26:31.4089540Z ========================== Starting Command Output ===========================
2026-11-25T20:26:31.4097553Z [command]/bin/bash /opt/ads-agent/_work/_temp/d6a811d3-03cd-4b7a-8bf5-25b546e7ca0f.sh
2026-11-25T20:26:31.4152927Z + shopt -s expand_aliases
2026-11-25T20:26:31.4154302Z + [[ -n okd4_nprd ]]
2026-11-25T20:26:31.4154810Z + [[ okd4_nprd =~ ocp ]]
2026-11-25T20:26:31.4155200Z + [[ -n okd4_nprd ]]
2026-11-25T20:26:31.4155334Z + [[ okd4_nprd =~ (okd4|openshift|apl4) ]]
2026-11-25T20:26:31.4155838Z + app=simov-imoveiscaixa-backend-tqs
2026-11-25T20:26:31.4155973Z + oc version
2026-11-25T20:26:31.5053292Z Client Version: v4.2.0-alpha.0-1650-g31aa3e8
2026-11-25T20:26:31.5053544Z Kustomize Version: v4.5.7
2026-11-25T20:26:31.5053722Z Server Version: 4.12.0-0.okd-2023-04-16-041331
2026-11-25T20:26:31.5053915Z Kubernetes Version: v1.25.0-2824+27e744f55d2e99-dirty
2026-11-25T20:26:31.5092137Z ++ oc get pod -l name=simov-imoveiscaixa-backend-tqs -n simov-tqs -o 'jsonpath={range .items[*]}{.metadata.name}{"\n"}' --sort-by=.metadata.creationTimestamp
2026-11-25T20:26:31.5092599Z ++ tac
2026-11-25T20:26:31.5095427Z ++ grep -v '^$'
2026-11-25T20:26:31.5095601Z ++ head -n1
2026-11-25T20:26:31.6397807Z + last_pod=simov-imoveiscaixa-backend-tqs-6-b2gff
2026-11-25T20:26:31.6398155Z + echo 'Logs do POD: simov-imoveiscaixa-backend-tqs-6-b2gff'
2026-11-25T20:26:31.6398437Z + oc logs simov-imoveiscaixa-backend-tqs-6-b2gff -c simov-imoveiscaixa-backend-tqs -n simov-tqs
2026-11-25T20:26:31.6398640Z Logs do POD: simov-imoveiscaixa-backend-tqs-6-b2gff
2026-11-25T20:26:31.7450089Z ---> Running application ...
2026-11-25T20:26:31.7450354Z ENV..: TQS
2026-11-25T20:26:31.7450517Z URL..: Server=10.116.93.230,21153; Initial Catalog=MOVDB004; User ID=SMOVDB01; Password=;TrustServerCertificate=True;
2026-11-25T20:26:31.7451088Z 2026-11-25 20:26:00.159 warn: Microsoft.AspNetCore.DataProtection.Repositories.FileSystemXmlRepository[60] Storing keys in a directory '/opt/app-root/.aspnet/DataProtection-Keys' that may not be persisted outside of the container. Protected data will be unavailable when container is destroyed. For more information go to https://aka.ms/aspnet/dataprotectionwarning
2026-11-25T20:26:31.7451770Z 2026-11-25 20:26:00.244 warn: Microsoft.AspNetCore.DataProtection.KeyManagement.XmlKeyManager[35] No XML encryptor configured. Key {6b7a940f-86b4-4807-bbf1-dc510a78592f} may be persisted to storage in unencrypted form.
2026-11-25T20:26:31.7545773Z ##[section]Finishing: Logs da Aplicação


OKD


Jesse Mouta Pereira Batista

Administrator
Home
Overview
Projects
Search
API Explorer
Events
Operators
Workloads
Pods
Deployments
DeploymentConfigs
StatefulSets
Secrets
ConfigMaps
CronJobs
Jobs
DaemonSets
ReplicaSets
ReplicationControllers
HorizontalPodAutoscalers
PodDisruptionBudgets
Networking
Services
Routes
Ingresses
NetworkPolicies
Storage
Builds
Observe
Compute
User Management
Administration

Project: simov-tqs
Pods
Pod details
Pod
P
simov-imoveiscaixa-backend-tqs-6-b2gff
Running

Actions
Details
Metrics
YAML
Environment
Logs
Events
Terminal
Warning alert:Some lines have been abridged because they are exceptionally long.
To view unabridged log content, you can either open the raw file in another window or download it.
Log stream paused.

Container
C
simov-imoveiscaixa-backend-tqs

Current log
Search

Wrap lines
|
Raw
|
Download
|
6 lines
---> Running application ...
ENV..: TQS
URL..: Server=10.116.93.230,21153; Initial Catalog=MOVDB004; User ID=SMOVDB01; Password=;TrustServerCertificate=True;
2026-11-25 20:26:00.159 warn: Microsoft.AspNetCore.DataProtection.Repositories.FileSystemXmlRepository[60] Storing keys in a directory '/opt/app-root/.aspnet/DataProtection-Keys' that may not be persisted outside of the container. Protected data will be unavailable when container is destroyed. For more information go to https://aka.ms/aspnet/dataprotectionwarning
2026-11-25 20:26:00.244 warn: Microsoft.AspNetCore.DataProtection.KeyManagement.XmlKeyManager[35] No XML encryptor configured. Key {6b7a940f-86b4-4807-bbf1-dc510a78592f} may be persisted to storage in unencrypted form.
2026-12-01 17:51:06.109 fail: Microsoft.Extensions.Diagnostics.HealthChecks.DefaultHealthCheckService[103] Health check movdb003.movtb006.evento-check with status Unhealthy completed after 15144.3001ms with message '(null)' Microsoft.Data.SqlClient.SqlException (0x80131904): A network-related or instance-specific error occurred while establishing a connection to SQL Server. The server was not found or was not accessible. Verify that the instance name is correct and that SQL Server is configured to allow remote connections. (provider: TCP Provider, error: 40 - Could not open a connection to SQL Server) at Microsoft.Data.SqlClient.SqlInternalConnection.OnError(SqlException exception, Boolean breakConnection, Action`1 wrapCloseInAction) at Microsoft.Data.SqlClient.TdsParser.ThrowExceptionAndWarning(TdsParserStateObject stateObj, SqlCommand command, Boolean callerHasConnectionLock, Boolean asyncClose) at Microsoft.Data.SqlClient.TdsParser.Connect(ServerInfo serverInfo, SqlInternalConnectionTds connHan...
