
      1 sismn-tqs
      1 sivgl-des
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ for ns in sicow-des sigfa-des sigpf-tqs; do echo "== $ns"; oc get events -n $ns --field-selector reason=FailedMount -o custom-columns=LAST:.lastTimestamp,MSG:.message --no-headers | grep -A3 nfsctcnprd | grep -E "Z |Output"; done
== sicow-des
Output: mount.nfs: Connection timed out
2026-11-30T16:04:41Z   Unable to attach or mount volumes: unmounted volumes=[sicow-imp-okd-data-des], unattached volumes=[sicow-imp-okd-data-des caixa-truststore-acteste-nprd-jks caixa-truststore-acteste-nprd-sicow-jks jboss-config-sicow-imp-okd java-config-sicow-imp-okd kube-api-access-v5xqm]: timed out waiting for the condition
Output: mount.nfs: Connection timed out
2026-11-30T16:48:14Z   Unable to attach or mount volumes: unmounted volumes=[sicow-nia-job-data-des], unattached volumes=[jboss-config-sicow-nia-job java-config-sicow-nia-job kube-api-access-znqlx sicow-nia-job-data-des]: timed out waiting for the condition
Output: mount.nfs: No route to host
2026-11-30T15:32:49Z   Unable to attach or mount volumes: unmounted volumes=[sicow-seg-job-data-des], unattached volumes=[kube-api-access-cj95h sicow-seg-job-data-des jboss-config-sicow-seg-job java-config-sicow-seg-job]: timed out waiting for the condition
== sigfa-des
Output: mount.nfs: Connection timed out
2026-11-30T17:17:34Z   MountVolume.SetUp failed for volume "sigfa-batch-processamento-fgw-des-pv" : mount failed: exit status 32
Output: mount.nfs: access denied by server while mounting nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CESTI/SIGFA_DES_FGW
2026-11-30T16:37:26Z   Unable to attach or mount volumes: unmounted volumes=[sigfa-batch-processamento-fgw-des-pvc], unattached volumes=[caixa-truststore-azure caixa-truststore-azure2024 sigfa-batch-processamento-fgw-des-pvc sigfa-batch-processamento-data-des caixa-truststore-acteste-nprd secrets kube-api-access-jmb9p script-bt-volume]: timed out waiting for the condition
2026-11-30T17:11:20Z   Unable to attach or mount volumes: unmounted volumes=[sigfa-batch-processamento-fgw-des-pvc], unattached volumes=[sigfa-batch-processamento-data-des caixa-truststore-acteste-nprd secrets kube-api-access-jmb9p script-bt-volume caixa-truststore-azure caixa-truststore-azure2024 sigfa-batch-processamento-fgw-des-pvc]: timed out waiting for the condition
== sigpf-tqs
Output: mount.nfs: No route to host
2026-11-30T17:09:09Z   Unable to attach or mount volumes: unmounted volumes=[sigpf-servicos-data-tqs], unattached volumes=[sigpf-servicos-data-tqs caixa-truststore-acteste-nprd secrets kube-api-access-mhntt script-bt-volume]: timed out waiting for the condition
-sh-4.2$
