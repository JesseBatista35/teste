Pessoal, para conhecimento:

As releases da esteira-jboss-vm-v2 estavam falhando no step "Configurando Stack de Monitoração" (timeout ao baixar o node_exporter de http://10.122.154.12/deploy/node_exporter). Isso afetava SIGSJ, SIRTA, SIOPI e os demais sistemas legados.

Causa: a placa de rede da VM CBRSVAPRLX017 (10.122.154.12), que distribui o node_exporter, estava desconectada no vCenter.

Correção: a placa de rede foi reconectada. Testamos de novo e o acesso voltou (porta 80 aberta, HTTP 200). A release SIRTA-legado-esteira-51 rodou com sucesso, inclusive o step de monitoração.

👉 Se chegar demanda com erro no step "Configurando Stack de Monitoração", basta rodar a release novamente. O problema já está resolvido.
