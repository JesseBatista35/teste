À CAIXA,

Segue em anexo o log do servidor (server.log) do módulo SISAQ-web, ambiente DES, coletado na VM caddeapllx1908.agil.nprd.caixa.gov.br (10.116.198.172), diretório /logs/jboss/jboss-eap/standalone/sisaq-web.

Informamos que o último registro do server.log é de 18/12/2026 às 15:21, horário da última inicialização do JBoss. Desde então não há novos registros porque a aplicação não está publicada: o deploy do sisaq-ear.ear falha na inicialização do servidor (arquivo sisaq-ear.ear.failed em /opt/jboss-eap/standalone/deployments).

Na análise do log identificamos o seguinte erro, que se repete em todas as inicializações desde 11/12/2026:

  WFLYSRV0153: Falha ao processar a fase DEPENDENCIES de subdeployment "sisaq-web-1.27.0-SNAPSHOT.war"
  Caused by: java.lang.RuntimeException: Legacy WildFly security layer is no longer supported by the Keycloak WildFly adapter

Causa: o sisaq-web utiliza autenticação KEYCLOAK (web.xml) com o security-domain "sisaqSecurityDomain" (jboss-web.xml). Esse domain não está mapeado para o Elytron (application-security-domain nos subsystems undertow e ejb3) no standalone-full-ha.xml. Por isso o JBoss tenta usar a camada de segurança legada, que não é suportada pelo adapter Keycloak instalado no servidor, e o deploy falha.

Recomendamos que a equipe de desenvolvimento avalie o mapeamento do "sisaqSecurityDomain" para o Elytron na configuração da aplicação, observando que, com o Elytron, os perfis de acesso passam a ser obtidos do token do Keycloak. Caso seja necessário apoio da Esteira DevOps na configuração, solicitamos a abertura de nova demanda específica.

Diante do atendimento da solicitação, esta W.O. será encerrada.

Atenciosamente,
Jessé Batista
Analista
CTIS / CESTI Esteira DEVOPS DES TQS NPRD
