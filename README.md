Confirmar em 30 segundos
bash
cd /opt/jboss-eap/standalone/configuration/
grep -c -E "OracleSirtaDS|jaas-sirta|SidConnectionFactory|wmq" standalone-full-ha.xml
ls -la standalone_xml_history/ ; ls -la *.cli *.properties 2>/dev/null

Se o grep der 0, está confirmado.

Como resolver

Caminho certo: a configuração tem que vir do repositório de config do SIRTA, aplicada pela esteira. Verifique:

Se o repositório de config do sirta-legado-esteira tem o datasource, o security domain e o MQ declarados (CLI ou standalone), e se o RAR e o ojdbc estão na lista de deployments/modules adicionais. A lista wmq.jmsra:9.9:rar + ojdbc que você colou parece ser exatamente isso.
Se a release rodou completa. O job que falhou foi só a tag check_deployments; as etapas de configuração e cópia precisam ter rodado antes.

Paliativo manual, se precisar subir hoje. Os valores reais (URL do banco, usuário/senha, host/canal/queue manager do MQ, login-module do JAAS) precisam vir da configuração antiga do SIRTA no 6.4 ou do repositório de config. Não dá para inventar esses valores. O esqueleto:

bash
# 1) Corrigir o módulo Oracle
mkdir -p /opt/jboss-eap/modules/com/oracle/main
cp /opt/jboss-eap/modules/system/layers/base/oracle/main/* /opt/jboss-eap/modules/com/oracle/main/
chown -R jboss:jboss /opt/jboss-eap/modules/com

# 2) Colocar o RAR do MQ
cp wmq.jmsra-9.9.rar /opt/jboss-eap/standalone/deployments/wmq.jmsra.rar
chown jboss:jboss /opt/jboss-eap/standalone/deployments/wmq.jmsra.rar
# 3) No jboss-cli (-c --controller=localhost:9990)
/subsystem=datasources/jdbc-driver=oracle:add(driver-name=oracle,driver-module-name=com.oracle,driver-xa-datasource-class-name=oracle.jdbc.xa.client.OracleXADataSource)
data-source add --name=OracleSirtaDS --jndi-name=java:/jdbc/OracleSirtaDS --driver-name=oracle --connection-url=<URL> --user-name=<USER> --password=<SENHA>
/subsystem=security/security-domain=jaas-sirta:add(cache-type=default)
# + login-module do jaas-sirta (copiar do standalone antigo do 6.4)
# + resource-adapter wmq.jmsra.rar com as 3 connection-definitions e as 5 admin-objects (filas)
reload

O resource adapter do MQ é o bloco mais longo. Se você achar o standalone antigo do SIRTA (6.4) ou o arquivo de config da esteira, me cola os trechos de <datasource>, <security-domain name="jaas-sirta"> e <resource-adapter>. Eu converto direto para CLI do 7.4.
