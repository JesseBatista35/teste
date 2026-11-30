Liberar acesso da aplicação de serviços do sistema SIGPF (OpenShift não produção, ambiente de desenvolvimento, IP de saída 10.116.220.194) ao Azure Event Hub eh-credito-des-001 (Private Endpoint 10.245.230.156), porta TCP 5671. A conexão está sendo bloqueada e impede o consumo de eventos pela aplicação. Já existe regra equivalente para o Event Hub compartilhado (10.245.148.4:5671), que funciona normalmente


Origem
Campo	Valor
IP	10.116.220.194 (egress IP do namespace sigpf-des no OKD4 NPRD)
Destino
Campo	Valor
IP	10.245.230.156 (eh-credito-des-001.privatelink.servicebus.windows.net)
Porta	5671
Protocolo	TCP
