1. Ver o erro real (mais rápido)

O deployment-scanner grava o motivo num arquivo .failed:

bash
cd /opt/jboss-eap/standalone/deployments/
ls -la
cat sirta-ear.ear.failed

Se não tiver .failed, veja no log:

bash
grep -n -E "ERROR|WFLYCTL0412|WFLYCTL0180|JBAS014775|missing|MSC000001" \
  /logs/jboss/jboss-eap/standalone/sirta-legado-esteira/server.log | tail -40
2. Confirmar as dependências
bash
# RAR do IBM MQ está deployado?
ls -la /opt/jboss-eap/standalone/deployments/ | grep -i -E "wmq|rar"

# Driver Oracle existe como módulo?
find /opt/jboss-eap/modules -iname "*ojdbc*"
find /opt/jboss-eap/modules -path "*oracle*" -name module.xml -exec cat {} \;
3. Como ler o resultado
Erro citando wmq.jmsra, resource-adapter ou jms/...: falta o wmq.jmsra.rar em deployments/. Coloque o RAR lá (com o nome que o standalone-full-ha.xml espera em <archive>) e confira se o .deployed aparece.
Erro citando jboss.jdbc-driver.oracle ou java:/jdbc/...: falta o módulo do ojdbc, ou o module.xml está com nome errado. Coloque o ojdbc6.jar e o module.xml em modules/com/oracle/main/ (ou no caminho que o driver do datasource referencia).
Para checar via CLI:
bash
/opt/jboss-eap/bin/jboss-cli.sh -c --controller=localhost:9990 \
  --commands="/subsystem=resource-adapters:read-resource(recursive=true),/subsystem=datasources:read-resource(recursive=true)"
4. Redeploy depois de corrigir
bash
cd /opt/jboss-eap/standalone/deployments/
rm -f sirta-ear.ear.failed
touch sirta-ear.ear.dodeploy
tail -f /logs/jboss/jboss-eap/standalone/sirta-legado-esteira/server.log

Também pode ser coisa da esteira: no log, os plays "Copiando deployments adicionais" e "Copiando modules adicionais" passaram vazios. Nesse job isso é normal, porque ele roda só com a tag check_deployments. Mas se o RAR ou o ojdbc estiverem faltando no servidor, vale ver se essas dependências estão declaradas no repositório de config do SIRTA para a esteira copiar na próxima release. Senão a correção manual se perde no próximo deploy.

Me cola a saída do .failed (ou do grep) que eu te digo o ajuste exato.
