Demanda: Erro ao subir a release 4.37.0.4 do SIOPI-relatorio (OPI-relatório) no ambiente EC-DES1.

Causa: Em 18/12/2026, a task "Deploy Config no JBOSS" falhou na validação de conectividade com o servidor NFS (nfsctcnprd.ctc.caixa, porta TCP/2049), por timeout a partir do servidor caddeapllx2770. Como o NFS é montado antes da instalação, o JBoss não chegou a ser configurado.

Análise e ação:

A rede de backup do caddeapllx2770 está correta (ens224 com IP 192.168.236.242/19).
A conectividade TCP/2049 e a montagem manual do export /ifs/CADSVISISD4/SERVIDORES/CETAD/SIOPI funcionaram normalmente. A falha do dia 18/12 foi uma indisponibilidade passageira do NFS.
O stage EC-DES1 foi reexecutado em 21/12/2026.

Resultado:

A task "Deploy Config no JBOSS" foi concluída com sucesso. O NFS está montado em /opt/sistemas.
O JBoss EAP 7.4.18 subiu sem falhas (WFLYSRV0025).
Os pacotes opi-relatorio.war, framework.jar e wmq.jmsra.rar foram implantados.
A aplicação responde HTTP 200 em /opi-relatorio/.

Observações:

A task "Configurando Stack de Monitoração" falhou por token inválido no login do OKD (api.produtos4.caixa). É um problema geral da esteira, ligado ao incidente de segurança em andamento. Não impede o funcionamento da aplicação e segue tratado à parte.
No server.log aparecem mensagens de erro do resource adapter do IBM MQ (AccessDeniedException: mqjms.log.0.lck). Elas não afetam a aplicação. O ajuste é do time de desenvolvimento, no standalone.conf do repositório SIOPI-relatorio-config: incluir -Dcom.ibm.msg.client.commonservices.log.outputName=/logs/jboss/jboss-eap/standalone/siopi-relatorio-des1/mqjms.log.
Recomenda-se ao time de desenvolvimento definir as variáveis quantidade_vm e USE_WMQ no escopo EC-DES1 da release, que hoje não estão definidas.

Demanda encerrada.
