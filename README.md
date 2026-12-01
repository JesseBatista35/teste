
-sh-4.2$ oc get pv sitch-jsf-backend-data-des -o jsonpath='{.spec.nfs}{"\n"}{.spec.mountOptions}{"\n"}'
map[server:nfsctcnprd.ctc.caixa path:/ifs/CADSVISISD4/SERVIDORES/CEPTISP/SIACB]

-sh-4.2$
-sh-4.2$
-sh-4.2$ oc get pv sitch-jsf-backend-data-tqs -o jsonpath='{.spec.nfs}{"\n"}{.spec.mountOptions}{"\n"}'
map[server:nfsctcnprd.ctc.caixa path:/ifs/CADSVISISD4/SERVIDORES/CESTI/SITCH_TQS_FGW]

-sh-4.2$ oc get dc sitch-jsf-backend-des -n sitch-des -o jsonpath='{.spec.template.spec.volumes}{"\n"}{.spec.template.spec.containers[*].volumeMounts}{"\n"}'
[map[name:accaixa-v4 secret:map[secretName:accaixa-v4 defaultMode:420]] map[name:sitch-jsf-backend-data-des persistentVolumeClaim:map[claimName:sitch-jsf-backend-data-des]] map[name:jboss-config-sitch-jsf-backend configMap:map[name:jboss-config-sitch-jsf-backend defaultMode:420]] map[name:java-config-sitch-jsf-backend configMap:map[name:java-config-sitch-jsf-backend defaultMode:420]]]
[map[name:accaixa-v4 mountPath:/opt/jboss/standalone/configuration/caixa-truststore-acteste-nprd.jks subPath:caixa-truststore-acteste-nprd.jks] map[name:sitch-jsf-backend-data-des mountPath:/sistemas/SITCH] map[name:jboss-config-sitch-jsf-backend mountPath:/tmp/standalone-okd.xml subPath:standalone-okd.xml] map[name:java-config-sitch-jsf-backend mountPath:/opt/jboss/bin/standalone.conf subPath:standalone.conf]]
-sh-4.2$ oc get pods -n sitch-des | grep jsf
sitch-jsf-backend-des-130-deploy   0/1       Completed   0             39d
sitch-jsf-backend-des-131-989nk    1/1       Running     1 (39d ago)   39d
sitch-jsf-backend-des-131-deploy   0/1       Completed   0             39d
-sh-4.2$ oc rsh -n sitch-des <pod> sh -c 'df -h | grep -i -E "sitch|nfs"; ls -la <mountPath>'
-sh: pod: Arquivo ou diretório não encontrado
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc get pods
NAME                               READY     STATUS      RESTARTS      AGE
sitch-jsf-backend-des-130-deploy   0/1       Completed   0             39d
sitch-jsf-backend-des-131-989nk    1/1       Running     1 (39d ago)   39d
sitch-jsf-backend-des-131-deploy   0/1       Completed   0             39d
-sh-4.2$ oc rsh -n sitch-des sitch-jsf-backend-des-131-deploy sh -c 'df -h | grep -i -E "sitch|nfs"; ls -la <mountPath>'
error: cannot exec into a container in a completed pod; current phase is Succeeded
-sh-4.2$
