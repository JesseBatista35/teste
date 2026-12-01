Olá, pessoal!

As releases dos sistemas legados na esteira-jboss-vm-v2 estão falhando na task "Configurando Stack de Monitoração". Até agora identificamos SIGSJ, SIRTA e SIOPI, e provavelmente o problema atinge todos os sistemas que usam essa esteira.

Erro (task node_exporter : Copia o Node Exporter para o servidor):

url: http://10.122.154.12/deploy/node_exporter
Request failed: <urlopen error timed out>

Testes realizados: as VMs não conseguem conectar no servidor de distribuição na porta 80.

VM	Teste TCP 10.122.154.12:80	HTTP /deploy/node_exporter
caddeapllx2898 (SIRTA – 10.116.202.84)	BLOQUEADA	000 (timeout)
caddeapllx955 (SIGCX)	BLOQUEADA	000 (timeout)

Comandos usados:

bash
timeout 5 bash -c '</dev/tcp/10.122.154.12/80' && echo ABERTA || echo BLOQUEADA
curl -m 10 -s -o /dev/null -w "%{http_code}\n" http://10.122.154.12/deploy/node_exporter

Como o bloqueio aparece em VMs de sistemas diferentes, o problema parece geral: indisponibilidade do servidor 10.122.154.12, mudança de endereço do repositório de distribuição ou regra de rede.

Pedido: verificar a disponibilidade do servidor 10.122.154.12 (/deploy/node_exporter) e, se ele foi migrado ou desativado, informar o novo endereço para ajustarmos a esteira. Ou então liberar o acesso a partir das sub-redes das VMs de DES.

As aplicações estão funcionando; o impacto é só a falha da task de monitoração e a falta de métricas (node_exporter/Prometheus) nas VMs novas.

Fico à disposição para mais testes.

Obrigado!
Jessé Batista – CESTI / Esteiras DES/TQS NPRD
