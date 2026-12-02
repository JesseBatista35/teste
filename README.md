
p585600@cadtqapllx046:~$ sudo su
Sorry, user p585600 is not allowed to execute '/bin/su' as root on cadtqapllx046.corp.caixa.gov.br.
p585600@cadtqapllx046:~$ curl -s -o /dev/null -w '%{http_code}\n' http://localhost:8080/sigoc-web/
curl: /opt/postgres/9.1/lib/libsasl2.so.2: no version information available (required by /usr/lib/x86_64-linux-gnu/libldap_r-2.4.so.2)
404
p585600@cadtqapllx046:~$ sudo grep -n -A6 '<deployments>' /opt/jboss/jboss/standalone/configuration/standalone.xml
510:    <deployments>
511-        <deployment name="postgresql-42.2.6.jar" runtime-name="postgresql-42.2.6.jar">
512-            <content sha1="58586d617d57746853fc0b8f37c83a8384fcd0ca"/>
513-        </deployment>
514-        <deployment name="sigoc-ear.ear" runtime-name="sigoc-ear.ear" enabled="false">
515-            <content sha1="0a15224ad27ff2f2889d74aeba5ee6c20a19b7ae"/>
516-        </deployment>
p585600@cadtqapllx046:~$ sudo grep -iE 'sigoc|undeploy|deploy' /opt/jboss/jboss/standalone/log/server.log.2026-12-01 | tail -30
13:20:25,154 INFO  [org.jboss.as.ejb3] (EJB default - 5) JBAS014121: Timer: [id=c1a3d2c6-d33c-4013-8078-862b0363a8fa timedObjectId=sigoc-ear.sigoc-ejb.GeraDadosRelatorioUsuarioSiscpVsPrestador auto-timer?:true persistent?:false timerService=org.jboss.as.ejb3.timerservice.TimerServiceImpl@473ca95 initialExpiration=null intervalDuration(in milli sec)=0 nextExpiration=Wed Dec 02 14:17:00 BRT 2026 timerState=IN_TIMEOUT info=null] will be retried
13:20:25,154 INFO  [org.jboss.as.ejb3] (EJB default - 5) JBAS014123: Retrying timeout for timer: [id=c1a3d2c6-d33c-4013-8078-862b0363a8fa timedObjectId=sigoc-ear.sigoc-ejb.GeraDadosRelatorioUsuarioSiscpVsPrestador auto-timer?:true persistent?:false timerService=org.jboss.as.ejb3.timerservice.TimerServiceImpl@473ca95 initialExpiration=null intervalDuration(in milli sec)=0 nextExpiration=Wed Dec 02 14:17:00 BRT 2026 timerState=IN_TIMEOUT info=null]
13:20:25,154 INFO  [br.gov.caixa.sistemas.sigoc.util.GeraDadosRelatorioUsuarioSiscpVsPrestador] (EJB default - 5) =============== Gerando os dados do relatório Prestadores SIICO vs SIGOC -  INICIO
13:20:25,174 INFO  [br.gov.caixa.sistemas.sigoc.util.GeraDadosRelatorioUsuarioSiscpVsPrestador] (EJB default - 5) Registros excluidos: 0
        at br.gov.caixa.sistemas.sigoc.util.GeraDadosRelatorioUsuarioSiscpVsPrestador.copiaDadosSiscp(GeraDadosRelatorioUsuarioSiscpVsPrestador.java:67) [sigoc-ejb.jar:]
        at br.gov.caixa.sistemas.sigoc.util.GeraDadosRelatorioUsuarioSiscpVsPrestador.executaRotina(GeraDadosRelatorioUsuarioSiscpVsPrestador.java:54) [sigoc-ejb.jar:]
13:20:35,187 ERROR [br.gov.caixa.sistemas.sigoc.util.GeraDadosRelatorioUsuarioSiscpVsPrestador] (EJB default - 5) Erro ao copiar dados da scpsm001.scptb001_prestador: java.sql.SQLException: javax.resource.ResourceException: IJ000453: Unable to get managed connection for java:jboss/datasources/siico-ds
        at br.gov.caixa.sistemas.sigoc.util.GeraDadosRelatorioUsuarioSiscpVsPrestador.copiaDadosSiscp(GeraDadosRelatorioUsuarioSiscpVsPrestador.java:67) [sigoc-ejb.jar:]
        at br.gov.caixa.sistemas.sigoc.util.GeraDadosRelatorioUsuarioSiscpVsPrestador.executaRotina(GeraDadosRelatorioUsuarioSiscpVsPrestador.java:54) [sigoc-ejb.jar:]
13:26:38,818 INFO  [br.gov.caixa.sistemas.sigoc.util.GeraDadosRelatorioUsuarioSiscpVsPrestador] (EJB default - 5) Total Registros atualizados com informações do SIGOC: 52974
        at br.gov.caixa.sistemas.sigoc.repository.UnidadeSiicoDAO.buscarUnidadesRelPrestadoresPorNuUnidades(UnidadeSiicoDAO.java:492) [sigoc-ejb.jar:]
        at org.jboss.as.ejb3.deployment.processors.StartupAwaitInterceptor.processInvocation(StartupAwaitInterceptor.java:22) [jboss-as-ejb3-7.5.24.Final-redhat-00001.jar:7.5.24.Final-redhat-00001]
        at br.gov.caixa.sistemas.sigoc.repository.UnidadeSiicoDAO$$$view34.buscarUnidadesRelPrestadoresPorNuUnidades(Unknown Source) [sigoc-ejb.jar:]
        at br.gov.caixa.sistemas.sigoc.service.UnidadeSiicoService.buscarUnidadesRelPrestadoresPorNuUnidades(UnidadeSiicoService.java:66) [sigoc-ejb.jar:]
        at br.gov.caixa.sistemas.sigoc.util.GeraDadosRelatorioUsuarioSiscpVsPrestador.preencheDadosUnidades(GeraDadosRelatorioUsuarioSiscpVsPrestador.java:161) [sigoc-ejb.jar:]
        at br.gov.caixa.sistemas.sigoc.util.GeraDadosRelatorioUsuarioSiscpVsPrestador.executaRotina(GeraDadosRelatorioUsuarioSiscpVsPrestador.java:56) [sigoc-ejb.jar:]
13:26:48,900 ERROR [org.jboss.as.ejb3.invocation] (EJB default - 5) JBAS014134: EJB Invocation failed on component UnidadeSiicoDAO for method public java.util.List br.gov.caixa.sistemas.sigoc.repository.UnidadeSiicoDAO.buscarUnidadesRelPrestadoresPorNuUnidades(java.util.List): javax.ejb.EJBException: javax.persistence.PersistenceException: org.hibernate.exception.GenericJDBCException: Could not open connection
        at org.jboss.as.ejb3.deployment.processors.StartupAwaitInterceptor.processInvocation(StartupAwaitInterceptor.java:22) [jboss-as-ejb3-7.5.24.Final-redhat-00001.jar:7.5.24.Final-redhat-00001]
        at br.gov.caixa.sistemas.sigoc.repository.UnidadeSiicoDAO$$$view34.buscarUnidadesRelPrestadoresPorNuUnidades(Unknown Source) [sigoc-ejb.jar:]
        at br.gov.caixa.sistemas.sigoc.service.UnidadeSiicoService.buscarUnidadesRelPrestadoresPorNuUnidades(UnidadeSiicoService.java:66) [sigoc-ejb.jar:]
        at br.gov.caixa.sistemas.sigoc.util.GeraDadosRelatorioUsuarioSiscpVsPrestador.preencheDadosUnidades(GeraDadosRelatorioUsuarioSiscpVsPrestador.java:161) [sigoc-ejb.jar:]
        at br.gov.caixa.sistemas.sigoc.util.GeraDadosRelatorioUsuarioSiscpVsPrestador.executaRotina(GeraDadosRelatorioUsuarioSiscpVsPrestador.java:56) [sigoc-ejb.jar:]
        at br.gov.caixa.sistemas.sigoc.repository.UnidadeSiicoDAO.buscarUnidadesRelPrestadoresPorNuUnidades(UnidadeSiicoDAO.java:492) [sigoc-ejb.jar:]
13:26:48,905 ERROR [org.jboss.as.ejb3] (EJB default - 5) JBAS014122: Error during retrying timeout for timer: [id=c1a3d2c6-d33c-4013-8078-862b0363a8fa timedObjectId=sigoc-ear.sigoc-ejb.GeraDadosRelatorioUsuarioSiscpVsPrestador auto-timer?:true persistent?:false timerService=org.jboss.as.ejb3.timerservice.TimerServiceImpl@473ca95 initialExpiration=null intervalDuration(in milli sec)=0 nextExpiration=Wed Dec 02 14:17:00 BRT 2026 timerState=RETRY_TIMEOUT info=null]: javax.ejb.EJBException: javax.persistence.PersistenceException: org.hibernate.exception.GenericJDBCException: Could not open connection
        at org.jboss.as.ejb3.deployment.processors.StartupAwaitInterceptor.processInvocation(StartupAwaitInterceptor.java:22) [jboss-as-ejb3-7.5.24.Final-redhat-00001.jar:7.5.24.Final-redhat-00001]
        at br.gov.caixa.sistemas.sigoc.repository.UnidadeSiicoDAO$$$view34.buscarUnidadesRelPrestadoresPorNuUnidades(Unknown Source)
        at br.gov.caixa.sistemas.sigoc.service.UnidadeSiicoService.buscarUnidadesRelPrestadoresPorNuUnidades(UnidadeSiicoService.java:66)
        at br.gov.caixa.sistemas.sigoc.util.GeraDadosRelatorioUsuarioSiscpVsPrestador.preencheDadosUnidades(GeraDadosRelatorioUsuarioSiscpVsPrestador.java:161)
        at br.gov.caixa.sistemas.sigoc.util.GeraDadosRelatorioUsuarioSiscpVsPrestador.executaRotina(GeraDadosRelatorioUsuarioSiscpVsPrestador.java:56)
        at br.gov.caixa.sistemas.sigoc.repository.UnidadeSiicoDAO.buscarUnidadesRelPrestadoresPorNuUnidades(UnidadeSiicoDAO.java:492)
p585600@cadtqapllx046:~$
