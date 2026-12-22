modulo SIOPI-Intranet esta com erro no deploy config no jboss 

https://devops.caixa/Legado/SIOPI/_releaseProgress?_a=release-environment-logs&releaseId=10820&environmentId=109675

2026-12-21T12:08:33.4965982Z fatal: [caddeapllx2746.agil.nprd.caixa.gov.br]: FAILED! => {"changed": true, "cmd": ["python", "/opt/ads-agent/_work/r18636/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py", "montagem"], "delta": "0:00:00.379432", "end": "2026-12-21 09:08:33.479267", "msg": "non-zero return code", "rc": 1, "start": "2026-12-21 09:08:33.099835", "stderr": "Traceback (most recent call last):\n  File \"/opt/ads-agent/_work/r18636/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 665, in <module>\n    mount(nfs_endpoints,nfs_mount_points)\n  File \"/opt/ads-agent/_work/r18636/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 528, in mount\n    configuracao_nfs, nfs_id = getConfiguracao(zona, endpoint)\n  File \"/opt/ads-agent/_work/r18636/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 584, in getConfiguracao\n    nfs_export_id = getExportId(zone,path)\n  File \"/opt/ads-agent/_work/r18636/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 581, in getExportId\n    return api_response_id.exports[0].id\nUnboundLocalError: local variable 'api_response_id' referenced before assignment", "stderr_lines": ["Traceback (most recent call last):", "  File \"/opt/ads-agent/_work/r18636/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 665, in <module>", "    mount(nfs_endpoints,nfs_mount_points)", "  File \"/opt/ads-agent/_work/r18636/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 528, in mount", "    configuracao_nfs, nfs_id = getConfiguracao(zona, endpoint)", "  File \"/opt/ads-agent/_work/r18636/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 584, in getConfiguracao", "    nfs_export_id = getExportId(zone,path)", "  File \"/opt/ads-agent/_work/r18636/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 581, in getExportId", "    return api_response_id.exports[0].id", "UnboundLocalError: local variable 'api_response_id' referenced before assignment"], "stdout": "[{u'NFS_MOUNT_POINT_ISILON': u'/opt/sistemas', u'NFS_ENDPOINT_ISILON': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CETAD/SIOPI'}]\nNome                                Endpoint                            Mountpoint                          Tipo                                Ip                                  Ambiente                           \n------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------\nnfsctcnprd.ctc.caixa                /ifs/CADSVISISD4/SERVIDORES/CETAD/SIOPI /opt/sistemas                       ISILON                              nfsctcnprd.ctc.caixa                des                                \nException when callin ProtocolsApi->list_nfs_exports: (401)\nReason: Unauthorized\nHTTP response headers: HTTPHeaderDict({'Date': 'Mon, 21 Dec 2026 12:08:33 GMT', 'X-Frame-Options': 'sameorigin', 'Content-Type': 'application/json', 'Content-Length': '49', 'Server': 'Apache'})\nHTTP response body: {\"message\":\"Username or password is incorrect.\"}", "stdout_lines": ["[{u'NFS_MOUNT_POINT_ISILON': u'/opt/sistemas', u'NFS_ENDPOINT_ISILON': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CETAD/SIOPI'}]", "Nome                                Endpoint                            Mountpoint                          Tipo                                Ip                                  Ambiente                           ", "------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------", "nfsctcnprd.ctc.caixa                /ifs/CADSVISISD4/SERVIDORES/CETAD/SIOPI /opt/sistemas                       ISILON                              nfsctcnprd.ctc.caixa                des                                ", "Exception when callin ProtocolsApi->list_nfs_exports: (401)", "Reason: Unauthorized", "HTTP response headers: HTTPHeaderDict({'Date': 'Mon, 21 Dec 2026 12:08:33 GMT', 'X-Frame-Options': 'sameorigin', 'Content-Type': 'application/json', 'Content-Length': '49', 'Server': 'Apache'})", "HTTP response body: {\"message\":\"Username or password is incorrect.\"}"]}




2026-12-21T12:08:27.6223844Z ##[section]Starting: Deploy Config no JBOSS
2026-12-21T12:08:27.6227747Z ==============================================================================
2026-12-21T12:08:27.6227846Z Task         : Bash
2026-12-21T12:08:27.6227899Z Description  : Run a Bash script on macOS, Linux, or Windows
2026-12-21T12:08:27.6227968Z Version      : 3.227.0
2026-12-21T12:08:27.6228025Z Author       : Microsoft Corporation
2026-12-21T12:08:27.6228083Z Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/utility/bash
2026-12-21T12:08:27.6228168Z ==============================================================================
2026-12-21T12:08:27.7524247Z Generating script.
2026-12-21T12:08:27.7537230Z ========================== Starting Command Output ===========================
2026-12-21T12:08:27.7545585Z [command]/bin/bash /opt/ads-agent/_work/_temp/9002a14e-f935-4d66-9bb8-9607c64dcf73.sh
2026-12-21T12:08:27.7656491Z /opt/ads-agent/_work/_temp/9002a14e-f935-4d66-9bb8-9607c64dcf73.sh: line 2: quantidade_vm: comando não encontrado
2026-12-21T12:08:27.7679008Z /opt/ads-agent/_work/_temp/9002a14e-f935-4d66-9bb8-9607c64dcf73.sh: line 2: USE_WMQ: comando não encontrado
2026-12-21T12:08:30.1279420Z 
2026-12-21T12:08:30.1279991Z PLAY [local] *******************************************************************
2026-12-21T12:08:30.1827478Z 
2026-12-21T12:08:30.1827997Z PLAY [Configurando o DNS] ******************************************************
2026-12-21T12:08:30.3707127Z 
2026-12-21T12:08:30.3707686Z PLAY [local] *******************************************************************
2026-12-21T12:08:30.3743594Z 
2026-12-21T12:08:30.3744109Z PLAY [Verificando serviços] ****************************************************
2026-12-21T12:08:30.3837599Z 
2026-12-21T12:08:30.3838259Z PLAY [Configuração LDAP] *******************************************************
2026-12-21T12:08:30.3866492Z [WARNING]: Found variable using reserved name: when
2026-12-21T12:08:30.3881740Z 
2026-12-21T12:08:30.3882051Z PLAY [jboss] *******************************************************************
2026-12-21T12:08:30.3957872Z 
2026-12-21T12:08:30.3958380Z PLAY [Stack Jboss] *************************************************************
2026-12-21T12:08:30.4202977Z Monday 21 December 2026  09:08:30 -0300 (0:00:00.355)       0:00:00.355 ******* 
2026-12-21T12:08:30.9594768Z 
2026-12-21T12:08:30.9595623Z TASK [Verifica ser o Jboss já foi instalado] ***********************************
2026-12-21T12:08:30.9596019Z [DEPRECATION WARNING]: Distribution rhel 9.9 on host 
2026-12-21T12:08:30.9596384Z caddeapllx2746.agil.nprd.caixa.gov.br should use /usr/libexec/platform-python, 
2026-12-21T12:08:30.9597171Z but is using /usr/bin/python for backward compatibility with prior Ansible 
2026-12-21T12:08:30.9597355Z releases. A future Ansible release will default to using the discovered 
2026-12-21T12:08:30.9597534Z platform python for this host. See https://docs.ansible.com/ansible/2.9/referen
2026-12-21T12:08:30.9597717Z ce_appendices/interpreter_discovery.html for more information. This feature 
2026-12-21T12:08:30.9597896Z will be removed in version 2.12. Deprecation warnings can be disabled by 
2026-12-21T12:08:30.9598056Z setting deprecation_warnings=False in ansible.cfg.
2026-12-21T12:08:30.9600182Z ok: [caddeapllx2746.agil.nprd.caixa.gov.br]
2026-12-21T12:08:30.9626193Z 
2026-12-21T12:08:30.9626606Z PLAY [jboss] *******************************************************************
2026-12-21T12:08:30.9711006Z Monday 21 December 2026  09:08:30 -0300 (0:00:00.551)       0:00:00.906 ******* 
2026-12-21T12:08:31.3974402Z 
2026-12-21T12:08:31.3975111Z TASK [Verifica se o arquivo nfs_config.json existe] ****************************
2026-12-21T12:08:31.3975864Z ok: [caddeapllx2746.agil.nprd.caixa.gov.br]
2026-12-21T12:08:31.4026837Z Monday 21 December 2026  09:08:31 -0300 (0:00:00.431)       0:00:01.338 ******* 
2026-12-21T12:08:31.9490308Z 
2026-12-21T12:08:31.9491017Z TASK [nfs : Remover arquivo exportado de volumes NFS stale] ********************
2026-12-21T12:08:31.9491709Z ok: [caddeapllx2746.agil.nprd.caixa.gov.br]
2026-12-21T12:08:31.9522673Z Monday 21 December 2026  09:08:31 -0300 (0:00:00.549)       0:00:01.887 ******* 
2026-12-21T12:08:32.0009531Z included: /opt/ads-agent/_work/r18636/a/esteira-jboss-vm-v2/roles/nfs/tasks/get_nfs.yml for caddeapllx2746.agil.nprd.caixa.gov.br
2026-12-21T12:08:32.0073902Z Monday 21 December 2026  09:08:32 -0300 (0:00:00.054)       0:00:01.942 ******* 
2026-12-21T12:08:32.0673694Z 
2026-12-21T12:08:32.0674562Z TASK [nfs : Criar variáveis] ***************************************************
2026-12-21T12:08:32.0677491Z ok: [caddeapllx2746.agil.nprd.caixa.gov.br]
2026-12-21T12:08:32.0715572Z Monday 21 December 2026  09:08:32 -0300 (0:00:00.064)       0:00:02.007 ******* 
2026-12-21T12:08:32.5805014Z 
2026-12-21T12:08:32.5806240Z TASK [nfs : Coletar variáveis de ambiente] *************************************
2026-12-21T12:08:32.5806497Z ok: [caddeapllx2746.agil.nprd.caixa.gov.br]
2026-12-21T12:08:32.5836252Z Monday 21 December 2026  09:08:32 -0300 (0:00:00.511)       0:00:02.519 ******* 
2026-12-21T12:08:32.6288041Z Monday 21 December 2026  09:08:32 -0300 (0:00:00.044)       0:00:02.564 ******* 
2026-12-21T12:08:32.6884540Z 
2026-12-21T12:08:32.6885292Z TASK [nfs : Criar variáveis] ***************************************************
2026-12-21T12:08:32.6885475Z ok: [caddeapllx2746.agil.nprd.caixa.gov.br]
2026-12-21T12:08:32.6931904Z Monday 21 December 2026  09:08:32 -0300 (0:00:00.064)       0:00:02.628 ******* 
2026-12-21T12:08:33.4958387Z 
2026-12-21T12:08:33.4958931Z TASK [nfs : execute montagem script] *******************************************
2026-12-21T12:08:33.4965982Z fatal: [caddeapllx2746.agil.nprd.caixa.gov.br]: FAILED! => {"changed": true, "cmd": ["python", "/opt/ads-agent/_work/r18636/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py", "montagem"], "delta": "0:00:00.379432", "end": "2026-12-21 09:08:33.479267", "msg": "non-zero return code", "rc": 1, "start": "2026-12-21 09:08:33.099835", "stderr": "Traceback (most recent call last):\n  File \"/opt/ads-agent/_work/r18636/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 665, in <module>\n    mount(nfs_endpoints,nfs_mount_points)\n  File \"/opt/ads-agent/_work/r18636/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 528, in mount\n    configuracao_nfs, nfs_id = getConfiguracao(zona, endpoint)\n  File \"/opt/ads-agent/_work/r18636/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 584, in getConfiguracao\n    nfs_export_id = getExportId(zone,path)\n  File \"/opt/ads-agent/_work/r18636/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 581, in getExportId\n    return api_response_id.exports[0].id\nUnboundLocalError: local variable 'api_response_id' referenced before assignment", "stderr_lines": ["Traceback (most recent call last):", "  File \"/opt/ads-agent/_work/r18636/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 665, in <module>", "    mount(nfs_endpoints,nfs_mount_points)", "  File \"/opt/ads-agent/_work/r18636/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 528, in mount", "    configuracao_nfs, nfs_id = getConfiguracao(zona, endpoint)", "  File \"/opt/ads-agent/_work/r18636/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 584, in getConfiguracao", "    nfs_export_id = getExportId(zone,path)", "  File \"/opt/ads-agent/_work/r18636/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 581, in getExportId", "    return api_response_id.exports[0].id", "UnboundLocalError: local variable 'api_response_id' referenced before assignment"], "stdout": "[{u'NFS_MOUNT_POINT_ISILON': u'/opt/sistemas', u'NFS_ENDPOINT_ISILON': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CETAD/SIOPI'}]\nNome                                Endpoint                            Mountpoint                          Tipo                                Ip                                  Ambiente                           \n------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------\nnfsctcnprd.ctc.caixa                /ifs/CADSVISISD4/SERVIDORES/CETAD/SIOPI /opt/sistemas                       ISILON                              nfsctcnprd.ctc.caixa                des                                \nException when callin ProtocolsApi->list_nfs_exports: (401)\nReason: Unauthorized\nHTTP response headers: HTTPHeaderDict({'Date': 'Mon, 21 Dec 2026 12:08:33 GMT', 'X-Frame-Options': 'sameorigin', 'Content-Type': 'application/json', 'Content-Length': '49', 'Server': 'Apache'})\nHTTP response body: {\"message\":\"Username or password is incorrect.\"}", "stdout_lines": ["[{u'NFS_MOUNT_POINT_ISILON': u'/opt/sistemas', u'NFS_ENDPOINT_ISILON': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CETAD/SIOPI'}]", "Nome                                Endpoint                            Mountpoint                          Tipo                                Ip                                  Ambiente                           ", "------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------", "nfsctcnprd.ctc.caixa                /ifs/CADSVISISD4/SERVIDORES/CETAD/SIOPI /opt/sistemas                       ISILON                              nfsctcnprd.ctc.caixa                des                                ", "Exception when callin ProtocolsApi->list_nfs_exports: (401)", "Reason: Unauthorized", "HTTP response headers: HTTPHeaderDict({'Date': 'Mon, 21 Dec 2026 12:08:33 GMT', 'X-Frame-Options': 'sameorigin', 'Content-Type': 'application/json', 'Content-Length': '49', 'Server': 'Apache'})", "HTTP response body: {\"message\":\"Username or password is incorrect.\"}"]}
2026-12-21T12:08:33.4974018Z 
2026-12-21T12:08:33.4974199Z PLAY RECAP *********************************************************************
2026-12-21T12:08:33.4975009Z caddeapllx2746.agil.nprd.caixa.gov.br : ok=7    changed=0    unreachable=0    failed=1    skipped=1    rescued=0    ignored=0   
2026-12-21T12:08:33.4975181Z 
2026-12-21T12:08:33.4975754Z Monday 21 December 2026  09:08:33 -0300 (0:00:00.804)       0:00:03.433 ******* 
2026-12-21T12:08:33.4975948Z =============================================================================== 
2026-12-21T12:08:33.4976405Z nfs : execute montagem script ------------------------------------------- 0.80s
2026-12-21T12:08:33.4976872Z Verifica ser o Jboss já foi instalado ----------------------------------- 0.55s
2026-12-21T12:08:33.4977135Z nfs : Remover arquivo exportado de volumes NFS stale -------------------- 0.55s
2026-12-21T12:08:33.4977451Z nfs : Coletar variáveis de ambiente ------------------------------------- 0.51s
2026-12-21T12:08:33.4977694Z Verifica se o arquivo nfs_config.json existe ---------------------------- 0.43s
2026-12-21T12:08:33.4977926Z nfs : Criar variáveis --------------------------------------------------- 0.06s
2026-12-21T12:08:33.4978154Z nfs : Criar variáveis --------------------------------------------------- 0.06s
2026-12-21T12:08:33.4978394Z nfs : include_tasks ----------------------------------------------------- 0.06s
2026-12-21T12:08:33.4978621Z nfs : Exibir resultado em JSON ------------------------------------------ 0.04s
2026-12-21T12:08:33.4978783Z Playbook run took 0 days, 0 hours, 0 minutes, 3 seconds
2026-12-21T12:08:33.5617342Z ##[error]Bash exited with code '2'.
2026-12-21T12:08:33.5633409Z ##[section]Finishing: Deploy Config no JBOSS




nao sei que ero era esse chamdno é de ontem hoje ja rodou com uscesso em TGE

ME AJDUA COM A NOTA PRAA FEHCAR A DEMANDA
