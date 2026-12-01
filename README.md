SIRTA (sirta-legado-esteira): status DES, 01/12

Situação atual: ✅ no ar em DES (caddeapllx2898 / 10.116.202.84), subindo 100% pela esteira, sem nenhum ajuste manual no servidor.

sirta-ear.ear e wmq.jmsra.rar: OK
Datasource OracleSirtaDS: conectando no Oracle de DES
sirta-web respondendo 200

O que foi ajustado:

Repositório de config: criado o SIRTA-legado-esteira-config na estrutura padrão da esteira v2 (jboss/ + httpd/). Antes a esteira não achava os arquivos e subia o JBoss com o config padrão (sem datasource, MQ e segurança).
Release: corrigido o alias do artifact de config e incluídas as variáveis que faltavam (SIRTA.ISSUER, USE_WMQ).
standalone-full-ha.xml:
Driver Oracle passou a ser módulo (oracle → com.oracle.jdbc).
HTTPS do JBoss com certificado autoassinado (o acesso é via Apache/AJP).
Artemis sem dependência de senha por variável de ambiente.
Driver Oracle via esteira: ojdbc8 12.2.0.1 entregue pelo jboss-modules-custom, e o módulo criado pelo jboss-custom.cli (module add com verificação de existência). Assim funciona também em VM nova (TQS/HMP/PRD).
jboss-deployments: fica só o RAR do IBM MQ (wmq.jmsra 9.9).
Servidor: removidos todos os ajustes manuais feitos durante o diagnóstico.

Pendências (não bloqueiam o DES):

Truststore: o javax.net.ssl.trustStore no XML aponta para o caminho do servidor antigo (/opt/jboss/jboss-eap/...). Pode gerar PKIX nas chamadas HTTPS; precisa ajustar.
Stack de Monitoração: a task falha porque as VMs da esteira em DES não acessam 10.122.154.12:80 (node_exporter). Testado no SIRTA e no SIGCX: problema geral, a ser encaminhado ao time da esteira/monitoração.
Release: variável quantidade_vm inexistente; task "Cadastrar Servidor no Satellite" com erro.
Segurança: variáveis sensíveis do grupo SIRTA-des em texto aberto, que precisam ser marcadas como secret.
Limpeza: remover a pasta configuration/ e os arquivos antigos da raiz do repositório de config.
