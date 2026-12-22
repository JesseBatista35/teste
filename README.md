
-sh-4.2$
-sh-4.2$ NS=siacc-des
-sh-4.2$
-sh-4.2$ oc get dc,deploy,pods -n $NS | grep -i pix
deploymentconfig.apps.openshift.io/siacc-api-pix-des                                    249        1         1
deploymentconfig.apps.openshift.io/siacc-pixautomatico-api-controle-requisicoes-des     305        1         1
deploymentconfig.apps.openshift.io/siacc-pixautomatico-api-convenio-des                 426        1         1
deploymentconfig.apps.openshift.io/siacc-pixautomatico-api-externo-des                  20         0         0
deploymentconfig.apps.openshift.io/siacc-pixautomatico-api-gestao-agendas-des           6          0         0
deploymentconfig.apps.openshift.io/siacc-pixautomatico-api-mensageria-des               12         1         1
deploymentconfig.apps.openshift.io/siacc-pixautomatico-api-pagamento-des                56         0         0
deploymentconfig.apps.openshift.io/siacc-pixautomatico-api-parametros-des               209        1         0
deploymentconfig.apps.openshift.io/siacc-pixautomatico-api-relatorios-financeiros-des   128        1         1
deploymentconfig.apps.openshift.io/siacc-pixautomatico-api-simulador-des                361        1         1
deploymentconfig.apps.openshift.io/siacc-pixautomatico-api-webhook-des                  135        1         1
deploymentconfig.apps.openshift.io/siacc-pixautomatico-auditoria-des                    98         1         1
deploymentconfig.apps.openshift.io/siacc-pixautomatico-batch-auditoria-des              106        1         1
deploymentconfig.apps.openshift.io/siacc-pixautomatico-batch-manutencao-des             110        1         1
deploymentconfig.apps.openshift.io/siacc-pixautomatico-batch-pagamento-des              204        1         0
deploymentconfig.apps.openshift.io/siacc-pixautomatico-batch-remessa-des                224        1         0
deploymentconfig.apps.openshift.io/siacc-pixautomatico-batch-repasse-des                171        1         1
deploymentconfig.apps.openshift.io/siacc-pixautomatico-callback-svc-des                 6          1         1
deploymentconfig.apps.openshift.io/siacc-pixautomatico-frontend-convenios-des           11         0         0
deploymentconfig.apps.openshift.io/siacc-pixautomatico-frontend-des                     530        1         1
deploymentconfig.apps.openshift.io/siacc-pixautomatico-frontend-simulador-des           5          0         0
deploymentconfig.apps.openshift.io/siacc-pixautomatico-suporte-des                      0          1         0
deploymentconfig.apps.openshift.io/siacc-pixautomatico-template-des                     34         0         0


pod/siacc-api-pix-des-248-deploy                                    0/1       Completed   0                 21h
pod/siacc-api-pix-des-249-deploy                                    0/1       Completed   0                 20h
pod/siacc-api-pix-des-249-jxpjd                                     1/1       Running     0                 20h
pod/siacc-pixautomatico-api-controle-requisicoes-des-304-deploy     0/1       Completed   0                 15d
pod/siacc-pixautomatico-api-controle-requisicoes-des-305-deploy     0/1       Completed   0                 5d22h
pod/siacc-pixautomatico-api-controle-requisicoes-des-305-f2kfx      1/1       Running     0                 5d22h
pod/siacc-pixautomatico-api-convenio-des-425-deploy                 0/1       Completed   0                 109d
pod/siacc-pixautomatico-api-convenio-des-426-deploy                 0/1       Completed   0                 109d
pod/siacc-pixautomatico-api-convenio-des-426-qmd84                  1/1       Running     0                 39d
pod/siacc-pixautomatico-api-mensageria-des-12-f4qmk                 1/1       Running     1 (32d ago)       276d
pod/siacc-pixautomatico-api-parametros-des-208-dm5q6                1/1       Running     1 (12d ago)       251d
pod/siacc-pixautomatico-api-parametros-des-209-deploy               0/1       Error       0                 5d22h
pod/siacc-pixautomatico-api-relatorios-financeiros-des-127-deploy   0/1       Completed   0                 29d
pod/siacc-pixautomatico-api-relatorios-financeiros-des-128-8nrh9    1/1       Running     4 (7d3h ago)      18d
pod/siacc-pixautomatico-api-relatorios-financeiros-des-128-deploy   0/1       Completed   0                 18d
pod/siacc-pixautomatico-api-simulador-des-360-deploy                0/1       Completed   0                 90d
pod/siacc-pixautomatico-api-simulador-des-361-deploy                0/1       Completed   0                 19d
pod/siacc-pixautomatico-api-simulador-des-361-kh4rx                 1/1       Running     0                 19d
pod/siacc-pixautomatico-api-webhook-des-135-5kn88                   1/1       Running     0                 41d
pod/siacc-pixautomatico-api-webhook-des-135-deploy                  0/1       Completed   0                 41d
pod/siacc-pixautomatico-auditoria-des-98-j29vq                      1/1       Running     0                 84d
pod/siacc-pixautomatico-batch-auditoria-des-106-deploy              0/1       Completed   0                 227d
pod/siacc-pixautomatico-batch-auditoria-des-106-dwz2w               1/1       Running     2 (221d ago)      227d
pod/siacc-pixautomatico-batch-manutencao-des-109-deploy             0/1       Completed   0                 132d
pod/siacc-pixautomatico-batch-manutencao-des-110-4svrv              1/1       Running     59 (2d14h ago)    21d
pod/siacc-pixautomatico-batch-manutencao-des-110-deploy             0/1       Completed   0                 130d
pod/siacc-pixautomatico-batch-pagamento-des-195-deploy              0/1       Error       0                 4d20h
pod/siacc-pixautomatico-batch-pagamento-des-196-4vhgg               1/1       Running     0                 4d4h
pod/siacc-pixautomatico-batch-pagamento-des-196-deploy              0/1       Completed   0                 4d4h
pod/siacc-pixautomatico-batch-pagamento-des-198-deploy              0/1       Error       0                 4d
pod/siacc-pixautomatico-batch-pagamento-des-199-deploy              0/1       Error       0                 4d
pod/siacc-pixautomatico-batch-pagamento-des-202-deploy              0/1       Error       0                 3d23h
pod/siacc-pixautomatico-batch-pagamento-des-204-deploy              0/1       Error       0                 3d23h
pod/siacc-pixautomatico-batch-remessa-des-219-deploy                0/1       Error       0                 4d20h
pod/siacc-pixautomatico-batch-remessa-des-220-deploy                0/1       Completed   0                 4d4h
pod/siacc-pixautomatico-batch-remessa-des-220-rnklg                 1/1       Running     0                 4d4h
pod/siacc-pixautomatico-batch-remessa-des-221-deploy                0/1       Error       0                 5h44m
pod/siacc-pixautomatico-batch-remessa-des-222-deploy                0/1       Error       0                 5h27m
pod/siacc-pixautomatico-batch-remessa-des-223-deploy                0/1       Error       0                 5h7m
pod/siacc-pixautomatico-batch-remessa-des-224-deploy                0/1       Error       0                 3h9m
pod/siacc-pixautomatico-batch-repasse-des-170-deploy                0/1       Completed   0                 54d
pod/siacc-pixautomatico-batch-repasse-des-171-deploy                0/1       Completed   0                 54d
pod/siacc-pixautomatico-batch-repasse-des-171-jprqd                 1/1       Running     0                 54d
pod/siacc-pixautomatico-callback-svc-des-5-deploy                   0/1       Completed   0                 7d21h
pod/siacc-pixautomatico-callback-svc-des-6-deploy                   0/1       Completed   0                 7d20h
pod/siacc-pixautomatico-callback-svc-des-6-kcmm9                    1/1       Running     0                 7d20h
pod/siacc-pixautomatico-frontend-des-529-deploy                     0/1       Completed   0                 4d22h
pod/siacc-pixautomatico-frontend-des-530-deploy                     0/1       Completed   0                 4d1h
pod/siacc-pixautomatico-frontend-des-530-xrwk6                      2/2       Running     0                 4d1h
-sh-4.2$ oc get route -n $NS | grep -i pix
siacc-api-pix-des                                    siacc-api-pix-des.apps.nprd.caixa                                              siacc-api-pix-des                                    web       edge/Redirect   None
siacc-pixautomatico-api-controle-requisicoes-des     siacc-pixautomatico-api-controle-requisicoes-des.apps.nprd.caixa               siacc-pixautomatico-api-controle-requisicoes-des     web       edge/Redirect   None
siacc-pixautomatico-api-convenio-des                 siacc-pixautomatico-api-convenio-des.apps.nprd.caixa                           siacc-pixautomatico-api-convenio-des                 web       edge/Redirect   None
siacc-pixautomatico-api-externo-des                  siacc-pixautomatico-api-externo-des.apps.nprd.caixa                            siacc-pixautomatico-api-externo-des                  web       edge/Redirect   None
siacc-pixautomatico-api-gestao-agendas-des           siacc-pixautomatico-api-gestao-agendas-des.apps.nprd.caixa                     siacc-pixautomatico-api-gestao-agendas-des           web       edge/Redirect   None
siacc-pixautomatico-api-mensageria-des               siacc-pixautomatico-api-mensageria-des.apps.nprd.caixa                         siacc-pixautomatico-api-mensageria-des               web       edge/Redirect   None
siacc-pixautomatico-api-pagamento-des                siacc-pixautomatico-api-pagamento-des.apps.nprd.caixa                          siacc-pixautomatico-api-pagamento-des                web       edge/Redirect   None
siacc-pixautomatico-api-parametros-des               siacc-pixautomatico-api-parametros-des.apps.nprd.caixa                         siacc-pixautomatico-api-parametros-des               web       edge/Redirect   None
siacc-pixautomatico-api-relatorios-financeiros-des   siacc-pixautomatico-api-relatorios-financeiros-des.apps.nprd.caixa             siacc-pixautomatico-api-relatorios-financeiros-des   web       edge/Redirect   None
siacc-pixautomatico-api-simulador-des                siacc-pixautomatico-api-simulador-des.apps.nprd.caixa                          siacc-pixautomatico-api-simulador-des                web       edge/Redirect   None
siacc-pixautomatico-api-webhook-des                  siacc-pixautomatico-api-webhook-des.apps.nprd.caixa                            siacc-pixautomatico-api-webhook-des                  web       edge/Redirect   None
siacc-pixautomatico-auditoria-des                    siacc-pixautomatico-auditoria-des.apps.nprd.caixa                              siacc-pixautomatico-auditoria-des                    web       edge/Redirect   None
siacc-pixautomatico-batch-auditoria-des              siacc-pixautomatico-batch-auditoria-des.apps.nprd.caixa                        siacc-pixautomatico-batch-auditoria-des              web       edge/Redirect   None
siacc-pixautomatico-batch-manutencao-des             siacc-pixautomatico-batch-manutencao-des.apps.nprd.caixa                       siacc-pixautomatico-batch-manutencao-des             web       edge/Redirect   None
siacc-pixautomatico-batch-pagamento-des              siacc-pixautomatico-batch-pagamento-des.apps.nprd.caixa                        siacc-pixautomatico-batch-pagamento-des              web       edge/Redirect   None
siacc-pixautomatico-batch-remessa-des                siacc-pixautomatico-batch-remessa-des.apps.nprd.caixa                          siacc-pixautomatico-batch-remessa-des                web       edge/Redirect   None
siacc-pixautomatico-batch-repasse-des                siacc-pixautomatico-batch-repasse-des.apps.nprd.caixa                          siacc-pixautomatico-batch-repasse-des                web       edge/Redirect   None
siacc-pixautomatico-callback-svc-des                 siacc-pixautomatico-callback-svc-des.apps.nprd.caixa                           siacc-pixautomatico-callback-svc-des                 web       edge/Redirect   None
siacc-pixautomatico-frontend-convenios-des           siacc-pixautomatico-frontend-convenios-des.apps.nprd.caixa                     siacc-pixautomatico-frontend-convenios-des           web       edge/Redirect   None
siacc-pixautomatico-frontend-des                     siacc-pixautomatico-frontend-des.apps.nprd.caixa                               siacc-pixautomatico-frontend-des                     web       edge/Redirect   None
siacc-pixautomatico-frontend-simulador-des           siacc-pixautomatico-frontend-simulador-des.apps.nprd.caixa                     siacc-pixautomatico-frontend-simulador-des           web       edge/Redirect   None
siacc-pixautomatico-suporte-des                      siacc-pixautomatico-suporte-des.apps.nprd.caixa                                siacc-pixautomatico-suporte-des                      web       edge/Redirect   None
siacc-pixautomatico-template-des                     siacc-pixautomatico-template-des.apps.nprd.caixa                               siacc-pixautomatico-template-des                     web       edge/Redirect   None
-sh-4.2$ oc get secret,cm -n $NS | grep -iE 'pix|mq|key|trust|cert'
secret/bt-client-secret-siacc-api-pix-des                                    Opaque                                2         503d
secret/bt-client-secret-siacc-pixautomatico-api-controle-requisicoes-des     Opaque                                2         509d
secret/bt-client-secret-siacc-pixautomatico-api-convenio-des                 Opaque                                2         509d
secret/bt-client-secret-siacc-pixautomatico-api-mensageria-des               Opaque                                2         319d
secret/bt-client-secret-siacc-pixautomatico-api-pagamento-des                Opaque                                2         508d
secret/bt-client-secret-siacc-pixautomatico-api-parametros-des               Opaque                                2         510d
secret/bt-client-secret-siacc-pixautomatico-api-relatorios-financeiros-des   Opaque                                2         509d
secret/bt-client-secret-siacc-pixautomatico-api-simulador-des                Opaque                                2         508d
secret/bt-client-secret-siacc-pixautomatico-api-webhook-des                  Opaque                                2         508d
secret/bt-client-secret-siacc-pixautomatico-auditoria-des                    Opaque                                2         509d
secret/bt-client-secret-siacc-pixautomatico-batch-auditoria-des              Opaque                                2         507d
secret/bt-client-secret-siacc-pixautomatico-batch-manutencao-des             Opaque                                2         498d
secret/bt-client-secret-siacc-pixautomatico-batch-pagamento-des              Opaque                                2         509d
secret/bt-client-secret-siacc-pixautomatico-batch-remessa-des                Opaque                                2         411d
secret/bt-client-secret-siacc-pixautomatico-batch-repasse-des                Opaque                                2         510d
secret/bt-client-secret-siacc-pixautomatico-callback-svc-des                 Opaque                                2         7d22h
secret/caixa-truststore-acteste-nprd                                         Opaque                                1         3h9m
secret/caixa-truststore-acteste-nprd-jks                                     Opaque                                1         47d
secret/caixa-truststore-azure                                                Opaque                                1         2y165d
secret/caixa-truststore-azure2023                                            Opaque                                1         3y42d
secret/dskeystore-okd-acc-des-jceks                                          Opaque                                1         47d
secret/siacc-api-pix-des                                                     Opaque                                1         20h
secret/siacc-caixa-truststore-acteste-nprd                                   Opaque                                1         41d
secret/siacc-pixaut-api-webhook                                              Opaque                                1         41d
secret/siacc-pixautomatico-api-controle-requisicoes-des                      Opaque                                0         48d
secret/siacc-pixautomatico-api-convenio-des                                  Opaque                                0         109d
secret/siacc-pixautomatico-api-externo-des                                   Opaque                                0         2y191d
secret/siacc-pixautomatico-api-gestao-agendas-des                            Opaque                                1         2y54d
secret/siacc-pixautomatico-api-mensageria-des                                Opaque                                0         276d
secret/siacc-pixautomatico-api-pagamento-des                                 Opaque                                1         502d
secret/siacc-pixautomatico-api-parametros-des                                Opaque                                0         251d
secret/siacc-pixautomatico-api-relatorios-financeiros-des                    Opaque                                0         18d
secret/siacc-pixautomatico-api-simulador-des                                 Opaque                                0         19d
secret/siacc-pixautomatico-api-webhook-des                                   Opaque                                0         41d
secret/siacc-pixautomatico-auditoria-des                                     Opaque                                0         84d
secret/siacc-pixautomatico-batch-auditoria-des                               Opaque                                0         227d
secret/siacc-pixautomatico-batch-manutencao-des                              Opaque                                0         130d
secret/siacc-pixautomatico-batch-pagamento-des                               Opaque                                0         3d22h
secret/siacc-pixautomatico-batch-remessa-des                                 Opaque                                0         3h9m
secret/siacc-pixautomatico-batch-repasse-des                                 Opaque                                0         54d
secret/siacc-pixautomatico-callback-svc-des                                  Opaque                                0         7d20h
secret/siacc-pixautomatico-suporte-des                                       Opaque                                0         108d
secret/siacc-pixautomatico-template-des                                      Opaque                                0         2y181d

configmap/nginx-conf-d-siacc-pixautomatico-frontend                            1         4d1h
configmap/nginx-conf-d-siacc-pixautomatico-frontend-convenios                  1         2y221d
configmap/nginx-conf-d-siacc-pixautomatico-frontend-simulador                  1         2y229d
configmap/siacc-api-pix-des-script-bt-check                                    1         503d
configmap/siacc-pixautomatico-api-controle-requisicoes-des-script-bt-check     1         426d
configmap/siacc-pixautomatico-api-convenio-des-script-bt-check                 1         498d
configmap/siacc-pixautomatico-api-mensageria-des-script-bt-check               1         319d
configmap/siacc-pixautomatico-api-pagamento-des-script-bt-check                1         502d
configmap/siacc-pixautomatico-api-parametros-des-script-bt-check               1         502d
configmap/siacc-pixautomatico-api-relatorios-financeiros-des-script-bt-check   1         498d
configmap/siacc-pixautomatico-api-simulador-des-script-bt-check                1         498d
configmap/siacc-pixautomatico-api-webhook-des-script-bt-check                  1         508d
configmap/siacc-pixautomatico-auditoria-des-script-bt-check                    1         503d
configmap/siacc-pixautomatico-batch-auditoria-des-script-bt-check              1         507d
configmap/siacc-pixautomatico-batch-manutencao-des-script-bt-check             1         498d
configmap/siacc-pixautomatico-batch-pagamento-des-script-bt-check              1         507d
configmap/siacc-pixautomatico-batch-remessa-des-script-bt-check                1         411d
configmap/siacc-pixautomatico-batch-repasse-des-script-bt-check                1         473d
configmap/siacc-pixautomatico-callback-svc-des-script-bt-check                 1         7d22h
-sh-4.2$
-sh-4.2$
