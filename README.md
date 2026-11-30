Erro ao tentar conectar no Azure Event Hub:

2026-11-27 17:46:25.794 ERROR [reactor.core.publisher.Operators] (reactor-executor-1) Operator called default onErrorDropped
reactor.core.Exceptions$ErrorCallbackNotImplemented: com.azure.core.amqp.exception.AmqpException: org.apache.qpid.proton.engine.Tra\
nsportException: connection aborted, errorContext[NAMESPACE: eh-credito-des-001.servicebus.windows.net. ERROR CONTEXT: N/A]
Caused by: com.azure.core.amqp.exception.AmqpException: org.apache.qpid.proton.engine.TransportException: connection aborted, error\
Context[NAMESPACE: eh-credito-des-001.servicebus.windows.net. ERROR CONTEXT: N/A]


esssa demanda é do nosso escopo

o cara so colcou  a sigrla do sistema no colocou o modulo


SIGPF

<img width="997" height="905" alt="image" src="https://github.com/user-attachments/assets/57dee197-2e0e-41f4-ae5b-a68c51ebe038" />


<img width="833" height="700" alt="image" src="https://github.com/user-attachments/assets/a60cbc22-0730-4391-9423-8694cf070db3" />


te m tdosos esse moduos na esterias como vamso adivinhar?


to achando que é esse sigpf-host


2026-06-29T13:48:23.8875064Z ##[section]Starting: Logs da Aplicação
2026-06-29T13:48:23.8878756Z ==============================================================================
2026-06-29T13:48:23.8878930Z Task         : Bash
2026-06-29T13:48:23.8879008Z Description  : Run a Bash script on macOS, Linux, or Windows
2026-06-29T13:48:23.8879070Z Version      : 3.227.0
2026-06-29T13:48:23.8879111Z Author       : Microsoft Corporation
2026-06-29T13:48:23.8879161Z Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/utility/bash
2026-06-29T13:48:23.8879261Z ==============================================================================
2026-06-29T13:48:24.0321702Z Generating script.
2026-06-29T13:48:24.0332768Z ========================== Starting Command Output ===========================
2026-06-29T13:48:24.0341449Z [command]/usr/bin/bash /opt/ads-agent/_work/_temp/70268a2c-a22f-4144-b515-620bb6767984.sh
2026-06-29T13:48:24.0391720Z + shopt -s expand_aliases
2026-06-29T13:48:24.0391902Z + [[ -n okd4_nprd ]]
2026-06-29T13:48:24.0392147Z + [[ okd4_nprd =~ ocp ]]
2026-06-29T13:48:24.0392374Z + [[ -n okd4_nprd ]]
2026-06-29T13:48:24.0392469Z + [[ okd4_nprd =~ okd4 ]]
2026-06-29T13:48:24.0392632Z + app=sigpf-host-des
2026-06-29T13:48:24.0392782Z + oc version
2026-06-29T13:48:24.1086562Z Client Version: v4.2.0-alpha.0-1394-g45460a5
2026-06-29T13:48:24.1086920Z Server Version: 4.12.0-0.okd-2023-04-16-041331
2026-06-29T13:48:24.1087143Z Kubernetes Version: v1.25.0-2824+27e744f55d2e99-dirty
2026-06-29T13:48:24.1114232Z ++ oc get pod -l name=sigpf-host-des -n sigpf-des -o 'jsonpath={range .items[*]}{.metadata.name}{"\n"}' --sort-by=.metadata.creationTimestamp
2026-06-29T13:48:24.1115308Z ++ tac
2026-06-29T13:48:24.1116796Z ++ grep -v '^$'
2026-06-29T13:48:24.1116925Z ++ head -n1
2026-06-29T13:48:24.1869029Z + last_pod=sigpf-host-des-42-qzflt
2026-06-29T13:48:24.1869273Z + echo 'Logs do POD: sigpf-host-des-42-qzflt'
2026-06-29T13:48:24.1869504Z + oc logs sigpf-host-des-42-qzflt -c sigpf-host-des -n sigpf-des
2026-06-29T13:48:24.1869703Z Logs do POD: sigpf-host-des-42-qzflt
2026-06-29T13:48:24.2674330Z [29/Jun/2026:10:47:51 -0300] 127.0.0.1 - - - _ to: -: GET /stub_status HTTP/1.1 upstream_response_time - msec 1782740871.214 request_time 0.000 200 97 - NGINX-Prometheus-Exporter/v -
2026-06-29T13:48:24.2674908Z [29/Jun/2026:10:48:08 -0300] 25.1.28.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1782740888.163 request_time 0.000 200 2125 - kube-probe/1.25 -
2026-06-29T13:48:24.2675289Z [29/Jun/2026:10:48:18 -0300] 25.1.28.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1782740898.163 request_time 0.000 200 2125 - kube-probe/1.25 -
2026-06-29T13:48:24.2675635Z [29/Jun/2026:10:48:18 -0300] 25.1.28.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1782740898.163 request_time 0.000 200 2125 - kube-probe/1.25 -
2026-06-29T13:48:24.2759594Z ##[section]Finishing: Logs da Aplicação


<img width="1664" height="836" alt="image" src="https://github.com/user-attachments/assets/00c1c029-efac-41f3-be16-35990bea3795" />

