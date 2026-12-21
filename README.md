O arquivo foi gerado, mas há dois problemas.

1. O scp rodou dentro da própria VM. O prompt ainda mostra caddeapllx1908, então o arquivo só foi copiado para a sua home nessa VM. Saia e copie de novo a partir do cadsvitrlx100:

bash
exit
scp p585600@caddeapllx1908.agil.nprd.caixa.gov.br:/tmp/sisaq-web_server_log_20261221.tar.gz .

2. Esse log não tem nada de hoje. O server.log e o console-stdout.log foram modificados pela última vez em 18/12 às 15:21, que é a hora em que o JBoss subiu. Desde então nada foi gravado. Também não existem os arquivos rotacionados de 19 e 20/12. O gc.log foi atualizado hoje às 10:10, então a JVM está viva, mas a aplicação não registra nada há três dias. Provavelmente é esse o "problema no ambiente" que o solicitante quer investigar.

Antes de entregar, confira o estado da aplicação:

bash
tail -50 /logs/jboss/jboss-eap/standalone/sisaq-web/server.log
ls -l /opt/jboss-eap/standalone/deployments/        # procure .deployed / .failed / .undeployed
curl -sI http://localhost:8080/                      # ajuste o contexto do sisaq-web
sudo grep -iE 'handler|FILE' /opt/jboss-eap/standalone/configuration/logging.properties | head

O que olhar:

No fim do server.log: se a subida terminou com started (with errors), se houve WFLYCTL0013 ou se algum deploy falhou.
Na pasta deployments: se tem .failed ou se não tem nenhum .deployed. Nesses casos a aplicação nem está publicada, e o log parado faz sentido.
No curl: se der 200 ou 302, a aplicação responde, mas ninguém está acessando ou ela loga em outro lugar.

Para entregar o histórico completo, empacote todos os arquivos:

bash
sudo tar czf /tmp/sisaq-web_logs_$(date +%Y%m%d).tar.gz -C /logs/jboss/jboss-eap/standalone/sisaq-web server.log server.log.*.gz console-stdout.log

Me mande o fim do server.log e a listagem de deployments para eu ver o que aconteceu no dia 18.
