dúvida:

1. Quais tabelas têm dados no workspace:

kusto
union withsource=Tabela *
| where TimeGenerated > ago(1h)
| summarize Registros = count() by Tabela
| order by Registros desc

2. Se aparecer KubePodInventory, quais namespaces ela cobre:

kusto
KubePodInventory
| where TimeGenerated > ago(1h)
| summarize count() by Namespace
| order by Namespace asc

Como interpretar:

A 1ª consulta voltou vazia: sua conta não lê os dados desse workspace (ou nada é coletado nele). Não tem mais o que fazer por aqui.
Aparece ContainerLog em vez de ContainerLogV2: o cluster está no schema antigo. Me avisa que eu adapto as consultas.
Aparecem tabelas Kube* mas a 2ª consulta não mostra o namespace do siiga nem o aks-istio-ingress: esse workspace não recebe os dados desse cluster, ou o namespace está excluído da coleta.

Se não sair nada útil, mande o encaminhamento ao time de Nuvem como está. O diagnóstico já está sólido: pod de DES saudável sem tráfego, mesmo LB do TQS (que funciona), Istio no aks-pla-nprd.
