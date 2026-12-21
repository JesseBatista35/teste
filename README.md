<img width="1624" height="892" alt="image" src="https://github.com/user-attachments/assets/47561dc6-6490-4685-b86a-0277cb25df35" />



2026-12-21T13:06:51.3244310Z ##[section]Starting: Configura Control-M
2026-12-21T13:06:51.3248508Z ==============================================================================
2026-12-21T13:06:51.3248606Z Task         : Bash
2026-12-21T13:06:51.3248669Z Description  : Run a Bash script on macOS, Linux, or Windows
2026-12-21T13:06:51.3248741Z Version      : 3.227.0
2026-12-21T13:06:51.3248808Z Author       : Microsoft Corporation
2026-12-21T13:06:51.3248867Z Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/utility/bash
2026-12-21T13:06:51.3248946Z ==============================================================================
2026-12-21T13:06:51.4536981Z Generating script.
2026-12-21T13:06:51.4550340Z ========================== Starting Command Output ===========================
2026-12-21T13:06:51.4559347Z [command]/bin/bash /opt/ads-agent/_work/_temp/5b315b4f-bc87-4f91-b20a-4b11d28d4bae.sh
2026-12-21T13:06:53.8815269Z 
2026-12-21T13:06:53.8816003Z PLAY [local] *******************************************************************
2026-12-21T13:06:53.9371062Z 
2026-12-21T13:06:53.9371645Z PLAY [Configurando o DNS] ******************************************************
2026-12-21T13:06:54.1504517Z 
2026-12-21T13:06:54.1504998Z PLAY [local] *******************************************************************
2026-12-21T13:06:54.1542110Z 
2026-12-21T13:06:54.1542922Z PLAY [Verificando serviços] ****************************************************
2026-12-21T13:06:54.1645476Z 
2026-12-21T13:06:54.1646035Z PLAY [Configuração LDAP] *******************************************************
2026-12-21T13:06:54.1680080Z [WARNING]: Found variable using reserved name: when
2026-12-21T13:06:54.1697296Z 
2026-12-21T13:06:54.1697708Z PLAY [jboss] *******************************************************************
2026-12-21T13:06:54.1779433Z 
2026-12-21T13:06:54.1779697Z PLAY [Stack Jboss] *************************************************************
2026-12-21T13:06:54.1808105Z 
2026-12-21T13:06:54.1808324Z PLAY [jboss] *******************************************************************
2026-12-21T13:06:54.1862324Z 
2026-12-21T13:06:54.1862985Z PLAY [jboss] *******************************************************************
2026-12-21T13:06:54.2160308Z Monday 21 December 2026  10:06:54 -0300 (0:00:00.394)       0:00:00.394 ******* 
2026-12-21T13:06:54.7783685Z 
2026-12-21T13:06:54.7784271Z TASK [Verifica se o arquivo nfs_config.json existe] ****************************
2026-12-21T13:06:54.7784470Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-21T13:06:54.7907804Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-21T13:06:54.7961352Z Monday 21 December 2026  10:06:54 -0300 (0:00:00.580)       0:00:00.974 ******* 
2026-12-21T13:06:55.3625754Z 
2026-12-21T13:06:55.3626494Z TASK [nfs : Remover arquivo exportado de volumes NFS stale] ********************
2026-12-21T13:06:55.3626771Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-21T13:06:55.3630604Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-21T13:06:55.3665336Z Monday 21 December 2026  10:06:55 -0300 (0:00:00.570)       0:00:01.545 ******* 
2026-12-21T13:06:55.4234492Z included: /opt/ads-agent/_work/r20103/a/esteira-jboss-vm-v2/roles/nfs/tasks/get_nfs.yml for caddeapllx1214.agil.nprd.caixa.gov.br, caddeapllx2798.agil.nprd.caixa.gov.br
2026-12-21T13:06:55.4302102Z Monday 21 December 2026  10:06:55 -0300 (0:00:00.063)       0:00:01.608 ******* 
2026-12-21T13:06:55.4891044Z 
2026-12-21T13:06:55.4891663Z TASK [nfs : Criar variáveis] ***************************************************
2026-12-21T13:06:55.4891859Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-21T13:06:55.4964586Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-21T13:06:55.5017666Z Monday 21 December 2026  10:06:55 -0300 (0:00:00.071)       0:00:01.680 ******* 
2026-12-21T13:06:56.0594764Z 
2026-12-21T13:06:56.0595762Z TASK [nfs : Coletar variáveis de ambiente] *************************************
2026-12-21T13:06:56.0596074Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-21T13:06:56.0602221Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-21T13:06:56.0642526Z Monday 21 December 2026  10:06:56 -0300 (0:00:00.562)       0:00:02.242 ******* 
2026-12-21T13:06:56.1152549Z Monday 21 December 2026  10:06:56 -0300 (0:00:00.050)       0:00:02.293 ******* 
2026-12-21T13:06:56.1839756Z 
2026-12-21T13:06:56.1840558Z TASK [nfs : Criar variáveis] ***************************************************
2026-12-21T13:06:56.1840768Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-21T13:06:56.1854404Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-21T13:06:56.1908785Z Monday 21 December 2026  10:06:56 -0300 (0:00:00.075)       0:00:02.369 ******* 
2026-12-21T13:06:57.1072326Z 
2026-12-21T13:06:57.1073097Z TASK [nfs : execute montagem script] *******************************************
2026-12-21T13:06:57.1082002Z fatal: [caddeapllx1214.agil.nprd.caixa.gov.br]: FAILED! => {"changed": true, "cmd": ["python", "/opt/ads-agent/_work/r20103/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py", "montagem"], "delta": "0:00:00.448039", "end": "2026-12-21 10:06:57.087786", "msg": "non-zero return code", "rc": 1, "start": "2026-12-21 10:06:56.639747", "stderr": "Traceback (most recent call last):\n  File \"/opt/ads-agent/_work/r20103/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 665, in <module>\n    mount(nfs_endpoints,nfs_mount_points)\n  File \"/opt/ads-agent/_work/r20103/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 528, in mount\n    configuracao_nfs, nfs_id = getConfiguracao(zona, endpoint)\n  File \"/opt/ads-agent/_work/r20103/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 584, in getConfiguracao\n    nfs_export_id = getExportId(zone,path)\n  File \"/opt/ads-agent/_work/r20103/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 581, in getExportId\n    return api_response_id.exports[0].id\nUnboundLocalError: local variable 'api_response_id' referenced before assignment", "stderr_lines": ["Traceback (most recent call last):", "  File \"/opt/ads-agent/_work/r20103/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 665, in <module>", "    mount(nfs_endpoints,nfs_mount_points)", "  File \"/opt/ads-agent/_work/r20103/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 528, in mount", "    configuracao_nfs, nfs_id = getConfiguracao(zona, endpoint)", "  File \"/opt/ads-agent/_work/r20103/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 584, in getConfiguracao", "    nfs_export_id = getExportId(zone,path)", "  File \"/opt/ads-agent/_work/r20103/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 581, in getExportId", "    return api_response_id.exports[0].id", "UnboundLocalError: local variable 'api_response_id' referenced before assignment"], "stdout": "[{u'NFS_MOUNT_POINT_ISILON': u'/SIIFX', u'NFS_ENDPOINT_ISILON': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH'}, {u'NFS_MOUNT_POINT_ISILON_3': u'/SIIFX_SIISF', u'NFS_ENDPOINT_ISILON_3': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTISP/SIISF'}, {u'NFS_MOUNT_POINT_ISILON_2': u'/SIIFX_B2B', u'NFS_ENDPOINT_ISILON_2': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIRJ/NPRD/B2B/SIIFX'}, {u'NFS_ENDPOINT_ISILON_4': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CETAD/SIGMS_ESTEIRA', u'NFS_MOUNT_POINT_ISILON_4': u'/SIIFX_SIGMS'}]\nNome                                Endpoint                            Mountpoint                          Tipo                                Ip                                  Ambiente                           \n------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------\nnfsctcnprd.ctc.caixa                /ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH /SIIFX                              ISILON                              nfsctcnprd.ctc.caixa                des                                \nException when callin ProtocolsApi->list_nfs_exports: (401)\nReason: Unauthorized\nHTTP response headers: HTTPHeaderDict({'Date': 'Mon, 21 Dec 2026 13:06:56 GMT', 'X-Frame-Options': 'sameorigin', 'Content-Type': 'application/json', 'Content-Length': '49', 'Server': 'Apache'})\nHTTP response body: {\"message\":\"Username or password is incorrect.\"}", "stdout_lines": ["[{u'NFS_MOUNT_POINT_ISILON': u'/SIIFX', u'NFS_ENDPOINT_ISILON': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH'}, {u'NFS_MOUNT_POINT_ISILON_3': u'/SIIFX_SIISF', u'NFS_ENDPOINT_ISILON_3': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTISP/SIISF'}, {u'NFS_MOUNT_POINT_ISILON_2': u'/SIIFX_B2B', u'NFS_ENDPOINT_ISILON_2': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIRJ/NPRD/B2B/SIIFX'}, {u'NFS_ENDPOINT_ISILON_4': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CETAD/SIGMS_ESTEIRA', u'NFS_MOUNT_POINT_ISILON_4': u'/SIIFX_SIGMS'}]", "Nome                                Endpoint                            Mountpoint                          Tipo                                Ip                                  Ambiente                           ", "------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------", "nfsctcnprd.ctc.caixa                /ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH /SIIFX                              ISILON                              nfsctcnprd.ctc.caixa                des                                ", "Exception when callin ProtocolsApi->list_nfs_exports: (401)", "Reason: Unauthorized", "HTTP response headers: HTTPHeaderDict({'Date': 'Mon, 21 Dec 2026 13:06:56 GMT', 'X-Frame-Options': 'sameorigin', 'Content-Type': 'application/json', 'Content-Length': '49', 'Server': 'Apache'})", "HTTP response body: {\"message\":\"Username or password is incorrect.\"}"]}
2026-12-21T13:06:57.1707986Z fatal: [caddeapllx2798.agil.nprd.caixa.gov.br]: FAILED! => {"changed": true, "cmd": ["python", "/opt/ads-agent/_work/r20103/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py", "montagem"], "delta": "0:00:00.510193", "end": "2026-12-21 10:06:57.149669", "msg": "non-zero return code", "rc": 1, "start": "2026-12-21 10:06:56.639476", "stderr": "Traceback (most recent call last):\n  File \"/opt/ads-agent/_work/r20103/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 665, in <module>\n    mount(nfs_endpoints,nfs_mount_points)\n  File \"/opt/ads-agent/_work/r20103/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 528, in mount\n    configuracao_nfs, nfs_id = getConfiguracao(zona, endpoint)\n  File \"/opt/ads-agent/_work/r20103/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 584, in getConfiguracao\n    nfs_export_id = getExportId(zone,path)\n  File \"/opt/ads-agent/_work/r20103/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 581, in getExportId\n    return api_response_id.exports[0].id\nUnboundLocalError: local variable 'api_response_id' referenced before assignment", "stderr_lines": ["Traceback (most recent call last):", "  File \"/opt/ads-agent/_work/r20103/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 665, in <module>", "    mount(nfs_endpoints,nfs_mount_points)", "  File \"/opt/ads-agent/_work/r20103/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 528, in mount", "    configuracao_nfs, nfs_id = getConfiguracao(zona, endpoint)", "  File \"/opt/ads-agent/_work/r20103/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 584, in getConfiguracao", "    nfs_export_id = getExportId(zone,path)", "  File \"/opt/ads-agent/_work/r20103/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 581, in getExportId", "    return api_response_id.exports[0].id", "UnboundLocalError: local variable 'api_response_id' referenced before assignment"], "stdout": "[{u'NFS_MOUNT_POINT_ISILON': u'/SIIFX', u'NFS_ENDPOINT_ISILON': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH'}, {u'NFS_MOUNT_POINT_ISILON_3': u'/SIIFX_SIISF', u'NFS_ENDPOINT_ISILON_3': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTISP/SIISF'}, {u'NFS_MOUNT_POINT_ISILON_2': u'/SIIFX_B2B', u'NFS_ENDPOINT_ISILON_2': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIRJ/NPRD/B2B/SIIFX'}, {u'NFS_ENDPOINT_ISILON_4': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CETAD/SIGMS_ESTEIRA', u'NFS_MOUNT_POINT_ISILON_4': u'/SIIFX_SIGMS'}]\nNome                                Endpoint                            Mountpoint                          Tipo                                Ip                                  Ambiente                           \n------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------\nnfsctcnprd.ctc.caixa                /ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH /SIIFX                              ISILON                              nfsctcnprd.ctc.caixa                des                                \nException when callin ProtocolsApi->list_nfs_exports: (401)\nReason: Unauthorized\nHTTP response headers: HTTPHeaderDict({'Date': 'Mon, 21 Dec 2026 13:06:57 GMT', 'X-Frame-Options': 'sameorigin', 'Content-Type': 'application/json', 'Content-Length': '49', 'Server': 'Apache'})\nHTTP response body: {\"message\":\"Username or password is incorrect.\"}", "stdout_lines": ["[{u'NFS_MOUNT_POINT_ISILON': u'/SIIFX', u'NFS_ENDPOINT_ISILON': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH'}, {u'NFS_MOUNT_POINT_ISILON_3': u'/SIIFX_SIISF', u'NFS_ENDPOINT_ISILON_3': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTISP/SIISF'}, {u'NFS_MOUNT_POINT_ISILON_2': u'/SIIFX_B2B', u'NFS_ENDPOINT_ISILON_2': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIRJ/NPRD/B2B/SIIFX'}, {u'NFS_ENDPOINT_ISILON_4': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CETAD/SIGMS_ESTEIRA', u'NFS_MOUNT_POINT_ISILON_4': u'/SIIFX_SIGMS'}]", "Nome                                Endpoint                            Mountpoint                          Tipo                                Ip                                  Ambiente                           ", "------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------", "nfsctcnprd.ctc.caixa                /ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH /SIIFX                              ISILON                              nfsctcnprd.ctc.caixa                des                                ", "Exception when callin ProtocolsApi->list_nfs_exports: (401)", "Reason: Unauthorized", "HTTP response headers: HTTPHeaderDict({'Date': 'Mon, 21 Dec 2026 13:06:57 GMT', 'X-Frame-Options': 'sameorigin', 'Content-Type': 'application/json', 'Content-Length': '49', 'Server': 'Apache'})", "HTTP response body: {\"message\":\"Username or password is incorrect.\"}"]}
2026-12-21T13:06:57.1713463Z 
2026-12-21T13:06:57.1713661Z PLAY RECAP *********************************************************************
2026-12-21T13:06:57.1714247Z caddeapllx1214.agil.nprd.caixa.gov.br : ok=6    changed=0    unreachable=0    failed=1    skipped=1    rescued=0    ignored=0   
2026-12-21T13:06:57.1715702Z caddeapllx2798.agil.nprd.caixa.gov.br : ok=6    changed=0    unreachable=0    failed=1    skipped=1    rescued=0    ignored=0   
2026-12-21T13:06:57.1715841Z 
2026-12-21T13:06:57.1716193Z Monday 21 December 2026  10:06:57 -0300 (0:00:00.980)       0:00:03.350 ******* 
2026-12-21T13:06:57.1716396Z =============================================================================== 
2026-12-21T13:06:57.1716701Z nfs : execute montagem script ------------------------------------------- 0.98s
2026-12-21T13:06:57.1717262Z Verifica se o arquivo nfs_config.json existe ---------------------------- 0.58s
2026-12-21T13:06:57.1717544Z nfs : Remover arquivo exportado de volumes NFS stale -------------------- 0.57s
2026-12-21T13:06:57.1718352Z nfs : Coletar variáveis de ambiente ------------------------------------- 0.56s
2026-12-21T13:06:57.1718766Z nfs : Criar variáveis --------------------------------------------------- 0.08s
2026-12-21T13:06:57.1719461Z nfs : Criar variáveis --------------------------------------------------- 0.07s
2026-12-21T13:06:57.1719828Z nfs : include_tasks ----------------------------------------------------- 0.06s
2026-12-21T13:06:57.1720313Z nfs : Exibir resultado em JSON ------------------------------------------ 0.05s
2026-12-21T13:06:57.1720565Z Playbook run took 0 days, 0 hours, 0 minutes, 3 seconds
2026-12-21T13:06:57.2445327Z ##[error]Bash exited with code '2'.
2026-12-21T13:06:57.2462874Z ##[warning]RetryHelper encountered task failure, will retry (attempt #: 1 out of 2) after 1000 ms
2026-12-21T13:06:58.3531592Z Generating script.
2026-12-21T13:06:58.3550931Z ========================== Starting Command Output ===========================
2026-12-21T13:06:58.3562389Z [command]/bin/bash /opt/ads-agent/_work/_temp/ff65d06d-7219-4f06-97d5-a7d9479294f5.sh
2026-12-21T13:07:00.8162322Z 
2026-12-21T13:07:00.8162933Z PLAY [local] *******************************************************************
2026-12-21T13:07:00.8708925Z 
2026-12-21T13:07:00.8709502Z PLAY [Configurando o DNS] ******************************************************
2026-12-21T13:07:01.0776019Z 
2026-12-21T13:07:01.0776581Z PLAY [local] *******************************************************************
2026-12-21T13:07:01.0814803Z 
2026-12-21T13:07:01.0815654Z PLAY [Verificando serviços] ****************************************************
2026-12-21T13:07:01.0928682Z 
2026-12-21T13:07:01.0929235Z PLAY [Configuração LDAP] *******************************************************
2026-12-21T13:07:01.0976033Z [WARNING]: Found variable using reserved name: when
2026-12-21T13:07:01.0992923Z 
2026-12-21T13:07:01.0993126Z PLAY [jboss] *******************************************************************
2026-12-21T13:07:01.1077428Z 
2026-12-21T13:07:01.1078019Z PLAY [Stack Jboss] *************************************************************
2026-12-21T13:07:01.1106642Z 
2026-12-21T13:07:01.1106977Z PLAY [jboss] *******************************************************************
2026-12-21T13:07:01.1162848Z 
2026-12-21T13:07:01.1163582Z PLAY [jboss] *******************************************************************
2026-12-21T13:07:01.1465680Z Monday 21 December 2026  10:07:01 -0300 (0:00:00.390)       0:00:00.390 ******* 
2026-12-21T13:07:01.7312708Z 
2026-12-21T13:07:01.7313333Z TASK [Verifica se o arquivo nfs_config.json existe] ****************************
2026-12-21T13:07:01.7313547Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-21T13:07:01.7321187Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-21T13:07:01.7376742Z Monday 21 December 2026  10:07:01 -0300 (0:00:00.591)       0:00:00.981 ******* 
2026-12-21T13:07:02.3177585Z 
2026-12-21T13:07:02.3178570Z TASK [nfs : Remover arquivo exportado de volumes NFS stale] ********************
2026-12-21T13:07:02.3179575Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-21T13:07:02.3206874Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-21T13:07:02.3241863Z Monday 21 December 2026  10:07:02 -0300 (0:00:00.586)       0:00:01.568 ******* 
2026-12-21T13:07:02.3805830Z included: /opt/ads-agent/_work/r20103/a/esteira-jboss-vm-v2/roles/nfs/tasks/get_nfs.yml for caddeapllx1214.agil.nprd.caixa.gov.br, caddeapllx2798.agil.nprd.caixa.gov.br
2026-12-21T13:07:02.3871334Z Monday 21 December 2026  10:07:02 -0300 (0:00:00.063)       0:00:01.631 ******* 
2026-12-21T13:07:02.4466795Z 
2026-12-21T13:07:02.4468208Z TASK [nfs : Criar variáveis] ***************************************************
2026-12-21T13:07:02.4468440Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-21T13:07:02.4539627Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-21T13:07:02.4594256Z Monday 21 December 2026  10:07:02 -0300 (0:00:00.072)       0:00:01.703 ******* 
2026-12-21T13:07:03.0155018Z 
2026-12-21T13:07:03.0156295Z TASK [nfs : Coletar variáveis de ambiente] *************************************
2026-12-21T13:07:03.0156534Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-21T13:07:03.0240740Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-21T13:07:03.0278307Z Monday 21 December 2026  10:07:03 -0300 (0:00:00.568)       0:00:02.272 ******* 
2026-12-21T13:07:03.0965540Z Monday 21 December 2026  10:07:03 -0300 (0:00:00.068)       0:00:02.340 ******* 
2026-12-21T13:07:03.1586759Z 
2026-12-21T13:07:03.1587969Z TASK [nfs : Criar variáveis] ***************************************************
2026-12-21T13:07:03.1588206Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-21T13:07:03.1927344Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-21T13:07:03.1986479Z Monday 21 December 2026  10:07:03 -0300 (0:00:00.102)       0:00:02.442 ******* 
2026-12-21T13:07:04.1566120Z 
2026-12-21T13:07:04.1566720Z TASK [nfs : execute montagem script] *******************************************
2026-12-21T13:07:04.1574999Z fatal: [caddeapllx1214.agil.nprd.caixa.gov.br]: FAILED! => {"changed": true, "cmd": ["python", "/opt/ads-agent/_work/r20103/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py", "montagem"], "delta": "0:00:00.480296", "end": "2026-12-21 10:07:04.135520", "msg": "non-zero return code", "rc": 1, "start": "2026-12-21 10:07:03.655224", "stderr": "Traceback (most recent call last):\n  File \"/opt/ads-agent/_work/r20103/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 665, in <module>\n    mount(nfs_endpoints,nfs_mount_points)\n  File \"/opt/ads-agent/_work/r20103/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 528, in mount\n    configuracao_nfs, nfs_id = getConfiguracao(zona, endpoint)\n  File \"/opt/ads-agent/_work/r20103/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 584, in getConfiguracao\n    nfs_export_id = getExportId(zone,path)\n  File \"/opt/ads-agent/_work/r20103/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 581, in getExportId\n    return api_response_id.exports[0].id\nUnboundLocalError: local variable 'api_response_id' referenced before assignment", "stderr_lines": ["Traceback (most recent call last):", "  File \"/opt/ads-agent/_work/r20103/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 665, in <module>", "    mount(nfs_endpoints,nfs_mount_points)", "  File \"/opt/ads-agent/_work/r20103/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 528, in mount", "    configuracao_nfs, nfs_id = getConfiguracao(zona, endpoint)", "  File \"/opt/ads-agent/_work/r20103/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 584, in getConfiguracao", "    nfs_export_id = getExportId(zone,path)", "  File \"/opt/ads-agent/_work/r20103/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 581, in getExportId", "    return api_response_id.exports[0].id", "UnboundLocalError: local variable 'api_response_id' referenced before assignment"], "stdout": "[{u'NFS_MOUNT_POINT_ISILON': u'/SIIFX', u'NFS_ENDPOINT_ISILON': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH'}, {u'NFS_MOUNT_POINT_ISILON_3': u'/SIIFX_SIISF', u'NFS_ENDPOINT_ISILON_3': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTISP/SIISF'}, {u'NFS_MOUNT_POINT_ISILON_2': u'/SIIFX_B2B', u'NFS_ENDPOINT_ISILON_2': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIRJ/NPRD/B2B/SIIFX'}, {u'NFS_ENDPOINT_ISILON_4': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CETAD/SIGMS_ESTEIRA', u'NFS_MOUNT_POINT_ISILON_4': u'/SIIFX_SIGMS'}]\nNome                                Endpoint                            Mountpoint                          Tipo                                Ip                                  Ambiente                           \n------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------\nnfsctcnprd.ctc.caixa                /ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH /SIIFX                              ISILON                              nfsctcnprd.ctc.caixa                des                                \nException when callin ProtocolsApi->list_nfs_exports: (401)\nReason: Unauthorized\nHTTP response headers: HTTPHeaderDict({'Date': 'Mon, 21 Dec 2026 13:07:03 GMT', 'X-Frame-Options': 'sameorigin', 'Content-Type': 'application/json', 'Content-Length': '49', 'Server': 'Apache'})\nHTTP response body: {\"message\":\"Username or password is incorrect.\"}", "stdout_lines": ["[{u'NFS_MOUNT_POINT_ISILON': u'/SIIFX', u'NFS_ENDPOINT_ISILON': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH'}, {u'NFS_MOUNT_POINT_ISILON_3': u'/SIIFX_SIISF', u'NFS_ENDPOINT_ISILON_3': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTISP/SIISF'}, {u'NFS_MOUNT_POINT_ISILON_2': u'/SIIFX_B2B', u'NFS_ENDPOINT_ISILON_2': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIRJ/NPRD/B2B/SIIFX'}, {u'NFS_ENDPOINT_ISILON_4': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CETAD/SIGMS_ESTEIRA', u'NFS_MOUNT_POINT_ISILON_4': u'/SIIFX_SIGMS'}]", "Nome                                Endpoint                            Mountpoint                          Tipo                                Ip                                  Ambiente                           ", "------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------", "nfsctcnprd.ctc.caixa                /ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH /SIIFX                              ISILON                              nfsctcnprd.ctc.caixa                des                                ", "Exception when callin ProtocolsApi->list_nfs_exports: (401)", "Reason: Unauthorized", "HTTP response headers: HTTPHeaderDict({'Date': 'Mon, 21 Dec 2026 13:07:03 GMT', 'X-Frame-Options': 'sameorigin', 'Content-Type': 'application/json', 'Content-Length': '49', 'Server': 'Apache'})", "HTTP response body: {\"message\":\"Username or password is incorrect.\"}"]}
2026-12-21T13:07:04.1588964Z fatal: [caddeapllx2798.agil.nprd.caixa.gov.br]: FAILED! => {"changed": true, "cmd": ["python", "/opt/ads-agent/_work/r20103/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py", "montagem"], "delta": "0:00:00.482058", "end": "2026-12-21 10:07:04.138720", "msg": "non-zero return code", "rc": 1, "start": "2026-12-21 10:07:03.656662", "stderr": "Traceback (most recent call last):\n  File \"/opt/ads-agent/_work/r20103/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 665, in <module>\n    mount(nfs_endpoints,nfs_mount_points)\n  File \"/opt/ads-agent/_work/r20103/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 528, in mount\n    configuracao_nfs, nfs_id = getConfiguracao(zona, endpoint)\n  File \"/opt/ads-agent/_work/r20103/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 584, in getConfiguracao\n    nfs_export_id = getExportId(zone,path)\n  File \"/opt/ads-agent/_work/r20103/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 581, in getExportId\n    return api_response_id.exports[0].id\nUnboundLocalError: local variable 'api_response_id' referenced before assignment", "stderr_lines": ["Traceback (most recent call last):", "  File \"/opt/ads-agent/_work/r20103/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 665, in <module>", "    mount(nfs_endpoints,nfs_mount_points)", "  File \"/opt/ads-agent/_work/r20103/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 528, in mount", "    configuracao_nfs, nfs_id = getConfiguracao(zona, endpoint)", "  File \"/opt/ads-agent/_work/r20103/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 584, in getConfiguracao", "    nfs_export_id = getExportId(zone,path)", "  File \"/opt/ads-agent/_work/r20103/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 581, in getExportId", "    return api_response_id.exports[0].id", "UnboundLocalError: local variable 'api_response_id' referenced before assignment"], "stdout": "[{u'NFS_MOUNT_POINT_ISILON': u'/SIIFX', u'NFS_ENDPOINT_ISILON': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH'}, {u'NFS_MOUNT_POINT_ISILON_3': u'/SIIFX_SIISF', u'NFS_ENDPOINT_ISILON_3': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTISP/SIISF'}, {u'NFS_MOUNT_POINT_ISILON_2': u'/SIIFX_B2B', u'NFS_ENDPOINT_ISILON_2': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIRJ/NPRD/B2B/SIIFX'}, {u'NFS_ENDPOINT_ISILON_4': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CETAD/SIGMS_ESTEIRA', u'NFS_MOUNT_POINT_ISILON_4': u'/SIIFX_SIGMS'}]\nNome                                Endpoint                            Mountpoint                          Tipo                                Ip                                  Ambiente                           \n------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------\nnfsctcnprd.ctc.caixa                /ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH /SIIFX                              ISILON                              nfsctcnprd.ctc.caixa                des                                \nException when callin ProtocolsApi->list_nfs_exports: (401)\nReason: Unauthorized\nHTTP response headers: HTTPHeaderDict({'Date': 'Mon, 21 Dec 2026 13:07:03 GMT', 'X-Frame-Options': 'sameorigin', 'Content-Type': 'application/json', 'Content-Length': '49', 'Server': 'Apache'})\nHTTP response body: {\"message\":\"Username or password is incorrect.\"}", "stdout_lines": ["[{u'NFS_MOUNT_POINT_ISILON': u'/SIIFX', u'NFS_ENDPOINT_ISILON': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH'}, {u'NFS_MOUNT_POINT_ISILON_3': u'/SIIFX_SIISF', u'NFS_ENDPOINT_ISILON_3': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTISP/SIISF'}, {u'NFS_MOUNT_POINT_ISILON_2': u'/SIIFX_B2B', u'NFS_ENDPOINT_ISILON_2': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIRJ/NPRD/B2B/SIIFX'}, {u'NFS_ENDPOINT_ISILON_4': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CETAD/SIGMS_ESTEIRA', u'NFS_MOUNT_POINT_ISILON_4': u'/SIIFX_SIGMS'}]", "Nome                                Endpoint                            Mountpoint                          Tipo                                Ip                                  Ambiente                           ", "------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------", "nfsctcnprd.ctc.caixa                /ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH /SIIFX                              ISILON                              nfsctcnprd.ctc.caixa                des                                ", "Exception when callin ProtocolsApi->list_nfs_exports: (401)", "Reason: Unauthorized", "HTTP response headers: HTTPHeaderDict({'Date': 'Mon, 21 Dec 2026 13:07:03 GMT', 'X-Frame-Options': 'sameorigin', 'Content-Type': 'application/json', 'Content-Length': '49', 'Server': 'Apache'})", "HTTP response body: {\"message\":\"Username or password is incorrect.\"}"]}
2026-12-21T13:07:04.1598241Z 
2026-12-21T13:07:04.1598427Z PLAY RECAP *********************************************************************
2026-12-21T13:07:04.1599148Z caddeapllx1214.agil.nprd.caixa.gov.br : ok=6    changed=0    unreachable=0    failed=1    skipped=1    rescued=0    ignored=0   
2026-12-21T13:07:04.1599651Z caddeapllx2798.agil.nprd.caixa.gov.br : ok=6    changed=0    unreachable=0    failed=1    skipped=1    rescued=0    ignored=0   
2026-12-21T13:07:04.1599907Z 
2026-12-21T13:07:04.1600451Z Monday 21 December 2026  10:07:04 -0300 (0:00:00.961)       0:00:03.404 ******* 
2026-12-21T13:07:04.1600853Z =============================================================================== 
2026-12-21T13:07:04.1601303Z nfs : execute montagem script ------------------------------------------- 0.96s
2026-12-21T13:07:04.1601622Z Verifica se o arquivo nfs_config.json existe ---------------------------- 0.59s
2026-12-21T13:07:04.1602053Z nfs : Remover arquivo exportado de volumes NFS stale -------------------- 0.59s
2026-12-21T13:07:04.1602331Z nfs : Coletar variáveis de ambiente ------------------------------------- 0.57s
2026-12-21T13:07:04.1602590Z nfs : Criar variáveis --------------------------------------------------- 0.10s
2026-12-21T13:07:04.1603111Z nfs : Criar variáveis --------------------------------------------------- 0.07s
2026-12-21T13:07:04.1603359Z nfs : Exibir resultado em JSON ------------------------------------------ 0.07s
2026-12-21T13:07:04.1603609Z nfs : include_tasks ----------------------------------------------------- 0.06s
2026-12-21T13:07:04.1603797Z Playbook run took 0 days, 0 hours, 0 minutes, 3 seconds
2026-12-21T13:07:04.2342544Z ##[error]Bash exited with code '2'.
2026-12-21T13:07:04.2388915Z ##[warning]RetryHelper encountered task failure, will retry (attempt #: 2 out of 2) after 4000 ms
2026-12-21T13:07:08.3351152Z Generating script.
2026-12-21T13:07:08.3364263Z ========================== Starting Command Output ===========================
2026-12-21T13:07:08.3372716Z [command]/bin/bash /opt/ads-agent/_work/_temp/90761629-b268-4ae1-b338-38a9e005470c.sh
2026-12-21T13:07:10.7938661Z 
2026-12-21T13:07:10.7939292Z PLAY [local] *******************************************************************
2026-12-21T13:07:10.8496873Z 
2026-12-21T13:07:10.8497471Z PLAY [Configurando o DNS] ******************************************************
2026-12-21T13:07:11.0730002Z 
2026-12-21T13:07:11.0731025Z PLAY [local] *******************************************************************
2026-12-21T13:07:11.0779921Z 
2026-12-21T13:07:11.0780483Z PLAY [Verificando serviços] ****************************************************
2026-12-21T13:07:11.0885980Z 
2026-12-21T13:07:11.0886780Z PLAY [Configuração LDAP] *******************************************************
2026-12-21T13:07:11.0919934Z [WARNING]: Found variable using reserved name: when
2026-12-21T13:07:11.0937007Z 
2026-12-21T13:07:11.0937356Z PLAY [jboss] *******************************************************************
2026-12-21T13:07:11.1019276Z 
2026-12-21T13:07:11.1019663Z PLAY [Stack Jboss] *************************************************************
2026-12-21T13:07:11.1047582Z 
2026-12-21T13:07:11.1047751Z PLAY [jboss] *******************************************************************
2026-12-21T13:07:11.1103928Z 
2026-12-21T13:07:11.1104314Z PLAY [jboss] *******************************************************************
2026-12-21T13:07:11.1407275Z Monday 21 December 2026  10:07:11 -0300 (0:00:00.408)       0:00:00.408 ******* 
2026-12-21T13:07:11.7244881Z 
2026-12-21T13:07:11.7245454Z TASK [Verifica se o arquivo nfs_config.json existe] ****************************
2026-12-21T13:07:11.7245647Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-21T13:07:11.7412228Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-21T13:07:11.7486388Z Monday 21 December 2026  10:07:11 -0300 (0:00:00.608)       0:00:01.016 ******* 
2026-12-21T13:07:12.3273097Z 
2026-12-21T13:07:12.3273743Z TASK [nfs : Remover arquivo exportado de volumes NFS stale] ********************
2026-12-21T13:07:12.3273957Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-21T13:07:12.3540760Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-21T13:07:12.3576358Z Monday 21 December 2026  10:07:12 -0300 (0:00:00.608)       0:00:01.625 ******* 
2026-12-21T13:07:12.4169516Z included: /opt/ads-agent/_work/r20103/a/esteira-jboss-vm-v2/roles/nfs/tasks/get_nfs.yml for caddeapllx1214.agil.nprd.caixa.gov.br, caddeapllx2798.agil.nprd.caixa.gov.br
2026-12-21T13:07:12.4235696Z Monday 21 December 2026  10:07:12 -0300 (0:00:00.065)       0:00:01.691 ******* 
2026-12-21T13:07:12.4837118Z 
2026-12-21T13:07:12.4838059Z TASK [nfs : Criar variáveis] ***************************************************
2026-12-21T13:07:12.4838286Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-21T13:07:12.4896932Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-21T13:07:12.4950931Z Monday 21 December 2026  10:07:12 -0300 (0:00:00.071)       0:00:01.762 ******* 
2026-12-21T13:07:13.0497903Z 
2026-12-21T13:07:13.0498692Z TASK [nfs : Coletar variáveis de ambiente] *************************************
2026-12-21T13:07:13.0501823Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-21T13:07:13.0529120Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-21T13:07:13.0568025Z Monday 21 December 2026  10:07:13 -0300 (0:00:00.561)       0:00:02.324 ******* 
2026-12-21T13:07:13.1102027Z Monday 21 December 2026  10:07:13 -0300 (0:00:00.053)       0:00:02.377 ******* 
2026-12-21T13:07:13.1735343Z 
2026-12-21T13:07:13.1736157Z TASK [nfs : Criar variáveis] ***************************************************
2026-12-21T13:07:13.1736349Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-21T13:07:13.1799189Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-21T13:07:13.1857035Z Monday 21 December 2026  10:07:13 -0300 (0:00:00.075)       0:00:02.453 ******* 
2026-12-21T13:07:14.1282124Z 
2026-12-21T13:07:14.1282681Z TASK [nfs : execute montagem script] *******************************************
2026-12-21T13:07:14.1290564Z fatal: [caddeapllx2798.agil.nprd.caixa.gov.br]: FAILED! => {"changed": true, "cmd": ["python", "/opt/ads-agent/_work/r20103/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py", "montagem"], "delta": "0:00:00.473245", "end": "2026-12-21 10:07:14.109420", "msg": "non-zero return code", "rc": 1, "start": "2026-12-21 10:07:13.636175", "stderr": "Traceback (most recent call last):\n  File \"/opt/ads-agent/_work/r20103/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 665, in <module>\n    mount(nfs_endpoints,nfs_mount_points)\n  File \"/opt/ads-agent/_work/r20103/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 528, in mount\n    configuracao_nfs, nfs_id = getConfiguracao(zona, endpoint)\n  File \"/opt/ads-agent/_work/r20103/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 584, in getConfiguracao\n    nfs_export_id = getExportId(zone,path)\n  File \"/opt/ads-agent/_work/r20103/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 581, in getExportId\n    return api_response_id.exports[0].id\nUnboundLocalError: local variable 'api_response_id' referenced before assignment", "stderr_lines": ["Traceback (most recent call last):", "  File \"/opt/ads-agent/_work/r20103/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 665, in <module>", "    mount(nfs_endpoints,nfs_mount_points)", "  File \"/opt/ads-agent/_work/r20103/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 528, in mount", "    configuracao_nfs, nfs_id = getConfiguracao(zona, endpoint)", "  File \"/opt/ads-agent/_work/r20103/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 584, in getConfiguracao", "    nfs_export_id = getExportId(zone,path)", "  File \"/opt/ads-agent/_work/r20103/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 581, in getExportId", "    return api_response_id.exports[0].id", "UnboundLocalError: local variable 'api_response_id' referenced before assignment"], "stdout": "[{u'NFS_MOUNT_POINT_ISILON': u'/SIIFX', u'NFS_ENDPOINT_ISILON': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH'}, {u'NFS_MOUNT_POINT_ISILON_3': u'/SIIFX_SIISF', u'NFS_ENDPOINT_ISILON_3': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTISP/SIISF'}, {u'NFS_MOUNT_POINT_ISILON_2': u'/SIIFX_B2B', u'NFS_ENDPOINT_ISILON_2': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIRJ/NPRD/B2B/SIIFX'}, {u'NFS_ENDPOINT_ISILON_4': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CETAD/SIGMS_ESTEIRA', u'NFS_MOUNT_POINT_ISILON_4': u'/SIIFX_SIGMS'}]\nNome                                Endpoint                            Mountpoint                          Tipo                                Ip                                  Ambiente                           \n------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------\nnfsctcnprd.ctc.caixa                /ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH /SIIFX                              ISILON                              nfsctcnprd.ctc.caixa                des                                \nException when callin ProtocolsApi->list_nfs_exports: (401)\nReason: Unauthorized\nHTTP response headers: HTTPHeaderDict({'Date': 'Mon, 21 Dec 2026 13:07:13 GMT', 'X-Frame-Options': 'sameorigin', 'Content-Type': 'application/json', 'Content-Length': '49', 'Server': 'Apache'})\nHTTP response body: {\"message\":\"Username or password is incorrect.\"}", "stdout_lines": ["[{u'NFS_MOUNT_POINT_ISILON': u'/SIIFX', u'NFS_ENDPOINT_ISILON': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH'}, {u'NFS_MOUNT_POINT_ISILON_3': u'/SIIFX_SIISF', u'NFS_ENDPOINT_ISILON_3': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTISP/SIISF'}, {u'NFS_MOUNT_POINT_ISILON_2': u'/SIIFX_B2B', u'NFS_ENDPOINT_ISILON_2': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIRJ/NPRD/B2B/SIIFX'}, {u'NFS_ENDPOINT_ISILON_4': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CETAD/SIGMS_ESTEIRA', u'NFS_MOUNT_POINT_ISILON_4': u'/SIIFX_SIGMS'}]", "Nome                                Endpoint                            Mountpoint                          Tipo                                Ip                                  Ambiente                           ", "------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------", "nfsctcnprd.ctc.caixa                /ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH /SIIFX                              ISILON                              nfsctcnprd.ctc.caixa                des                                ", "Exception when callin ProtocolsApi->list_nfs_exports: (401)", "Reason: Unauthorized", "HTTP response headers: HTTPHeaderDict({'Date': 'Mon, 21 Dec 2026 13:07:13 GMT', 'X-Frame-Options': 'sameorigin', 'Content-Type': 'application/json', 'Content-Length': '49', 'Server': 'Apache'})", "HTTP response body: {\"message\":\"Username or password is incorrect.\"}"]}
2026-12-21T13:07:14.1352383Z fatal: [caddeapllx1214.agil.nprd.caixa.gov.br]: FAILED! => {"changed": true, "cmd": ["python", "/opt/ads-agent/_work/r20103/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py", "montagem"], "delta": "0:00:00.476476", "end": "2026-12-21 10:07:14.116472", "msg": "non-zero return code", "rc": 1, "start": "2026-12-21 10:07:13.639996", "stderr": "Traceback (most recent call last):\n  File \"/opt/ads-agent/_work/r20103/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 665, in <module>\n    mount(nfs_endpoints,nfs_mount_points)\n  File \"/opt/ads-agent/_work/r20103/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 528, in mount\n    configuracao_nfs, nfs_id = getConfiguracao(zona, endpoint)\n  File \"/opt/ads-agent/_work/r20103/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 584, in getConfiguracao\n    nfs_export_id = getExportId(zone,path)\n  File \"/opt/ads-agent/_work/r20103/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 581, in getExportId\n    return api_response_id.exports[0].id\nUnboundLocalError: local variable 'api_response_id' referenced before assignment", "stderr_lines": ["Traceback (most recent call last):", "  File \"/opt/ads-agent/_work/r20103/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 665, in <module>", "    mount(nfs_endpoints,nfs_mount_points)", "  File \"/opt/ads-agent/_work/r20103/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 528, in mount", "    configuracao_nfs, nfs_id = getConfiguracao(zona, endpoint)", "  File \"/opt/ads-agent/_work/r20103/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 584, in getConfiguracao", "    nfs_export_id = getExportId(zone,path)", "  File \"/opt/ads-agent/_work/r20103/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 581, in getExportId", "    return api_response_id.exports[0].id", "UnboundLocalError: local variable 'api_response_id' referenced before assignment"], "stdout": "[{u'NFS_MOUNT_POINT_ISILON': u'/SIIFX', u'NFS_ENDPOINT_ISILON': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH'}, {u'NFS_MOUNT_POINT_ISILON_3': u'/SIIFX_SIISF', u'NFS_ENDPOINT_ISILON_3': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTISP/SIISF'}, {u'NFS_MOUNT_POINT_ISILON_2': u'/SIIFX_B2B', u'NFS_ENDPOINT_ISILON_2': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIRJ/NPRD/B2B/SIIFX'}, {u'NFS_ENDPOINT_ISILON_4': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CETAD/SIGMS_ESTEIRA', u'NFS_MOUNT_POINT_ISILON_4': u'/SIIFX_SIGMS'}]\nNome                                Endpoint                            Mountpoint                          Tipo                                Ip                                  Ambiente                           \n------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------\nnfsctcnprd.ctc.caixa                /ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH /SIIFX                              ISILON                              nfsctcnprd.ctc.caixa                des                                \nException when callin ProtocolsApi->list_nfs_exports: (401)\nReason: Unauthorized\nHTTP response headers: HTTPHeaderDict({'Date': 'Mon, 21 Dec 2026 13:07:13 GMT', 'X-Frame-Options': 'sameorigin', 'Content-Type': 'application/json', 'Content-Length': '49', 'Server': 'Apache'})\nHTTP response body: {\"message\":\"Username or password is incorrect.\"}", "stdout_lines": ["[{u'NFS_MOUNT_POINT_ISILON': u'/SIIFX', u'NFS_ENDPOINT_ISILON': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH'}, {u'NFS_MOUNT_POINT_ISILON_3': u'/SIIFX_SIISF', u'NFS_ENDPOINT_ISILON_3': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTISP/SIISF'}, {u'NFS_MOUNT_POINT_ISILON_2': u'/SIIFX_B2B', u'NFS_ENDPOINT_ISILON_2': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIRJ/NPRD/B2B/SIIFX'}, {u'NFS_ENDPOINT_ISILON_4': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CETAD/SIGMS_ESTEIRA', u'NFS_MOUNT_POINT_ISILON_4': u'/SIIFX_SIGMS'}]", "Nome                                Endpoint                            Mountpoint                          Tipo                                Ip                                  Ambiente                           ", "------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------", "nfsctcnprd.ctc.caixa                /ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH /SIIFX                              ISILON                              nfsctcnprd.ctc.caixa                des                                ", "Exception when callin ProtocolsApi->list_nfs_exports: (401)", "Reason: Unauthorized", "HTTP response headers: HTTPHeaderDict({'Date': 'Mon, 21 Dec 2026 13:07:13 GMT', 'X-Frame-Options': 'sameorigin', 'Content-Type': 'application/json', 'Content-Length': '49', 'Server': 'Apache'})", "HTTP response body: {\"message\":\"Username or password is incorrect.\"}"]}
2026-12-21T13:07:14.1356603Z 
2026-12-21T13:07:14.1356904Z PLAY RECAP *********************************************************************
2026-12-21T13:07:14.1357232Z caddeapllx1214.agil.nprd.caixa.gov.br : ok=6    changed=0    unreachable=0    failed=1    skipped=1    rescued=0    ignored=0   
2026-12-21T13:07:14.1357567Z caddeapllx2798.agil.nprd.caixa.gov.br : ok=6    changed=0    unreachable=0    failed=1    skipped=1    rescued=0    ignored=0   
2026-12-21T13:07:14.1357752Z 
2026-12-21T13:07:14.1358163Z Monday 21 December 2026  10:07:14 -0300 (0:00:00.950)       0:00:03.403 ******* 
2026-12-21T13:07:14.1358471Z =============================================================================== 
2026-12-21T13:07:14.1358826Z nfs : execute montagem script ------------------------------------------- 0.95s
2026-12-21T13:07:14.1359275Z nfs : Remover arquivo exportado de volumes NFS stale -------------------- 0.61s
2026-12-21T13:07:14.1359722Z Verifica se o arquivo nfs_config.json existe ---------------------------- 0.61s
2026-12-21T13:07:14.1360216Z nfs : Coletar variáveis de ambiente ------------------------------------- 0.56s
2026-12-21T13:07:14.1360600Z nfs : Criar variáveis --------------------------------------------------- 0.08s
2026-12-21T13:07:14.1360956Z nfs : Criar variáveis --------------------------------------------------- 0.07s
2026-12-21T13:07:14.1361523Z nfs : include_tasks ----------------------------------------------------- 0.07s
2026-12-21T13:07:14.1361822Z nfs : Exibir resultado em JSON ------------------------------------------ 0.05s
2026-12-21T13:07:14.1362235Z Playbook run took 0 days, 0 hours, 0 minutes, 3 seconds
2026-12-21T13:07:14.2060845Z ##[error]Bash exited with code '2'.
2026-12-21T13:07:14.2101232Z ##[section]Finishing: Configura Control-M


Skip to main content
projetos
/
Caixa
/
Pipelines
/
Releases
/
SIIFX-batch
/
SIIFX-batch-1247
Search








SIIFX-batch

SIIFX-batch-1247


EC DES

Failed


Pipeline

Tasks

Variables

Logs

Tests
Agent job
Started: 21/12/2026, 09:38:58
Pool:
Release-Linux
·
Agent: cadsvaprlx068.intra.caixa.gov.br

28m 15s

Initialize job
·
succeeded
<1s

Pre-job: Download secure file
·
succeeded
<1s

Download Artifacts
·
succeeded
1 warning
2s

Exportando as variáveis do arquivo Trust Store
·
succeeded
<1s

Recupera VEC
·
succeeded
1s

VEC - Aferição
·
succeeded
<1s

Exportar variáveis NFS
·
succeeded
<1s

Exportar variáveis Infrafácil
·
succeeded
<1s

Alocando o IP (AlocaIP e Infradevops)
·
succeeded
15s

Install Terraform 1.3.5
·
succeeded
<1s

Exporta as variáveis para o Terraform
·
succeeded
<1s

Replace tokens in **/*.tfvars.json **/*.tf
·
succeeded
<1s

Remove caracteres
·
succeeded
<1s

Terraform init
·
succeeded
9s

Terraform validate
·
succeeded
1s

Terraform workspace
·
succeeded
1s

Terraform destroy
·
succeeded
<1s

Terraform apply
·
succeeded

21m 55s

Definir size como executado
·
succeeded
5m 5s

Cadastrar Servidor no Satellite
·
succeeded
11s

Valida Variáveis Obrigatórias
·
succeeded
<1s

Recuperando URL Pacote Nexus
·
succeeded
1s

Recupera Pacote
·
succeeded
1s

Recuperando nome do repositório
·
succeeded
1s

Convertendo Minúsculo e Definindo nome do Projeto/Repositório
·
succeeded
<1s

Corrigindo Codificação Arquivos dos2unix
·
succeeded
<1s

Alterando Valores placeholders nos arquivos de config
·
succeeded
<1s

Configura Control-M
·
3 errors
2 warnings
22s
Bash exited with code '2'.
Bash exited with code '2'.
Bash exited with code '2'.

Arquivos de Configuração
·
skipped


Deploy Pacote
·
skipped


Secure Files
·
skipped


Finalize Job
·
succeeded
<1s
View detailed logs
Select a release pipeline to view its releases

No pipelines match your search

Select a release pipeline to view its releases

1 pipelines found

Row 2

Showing filters 1 through 2

Showing filters 1 through 2

Showing filters 1 through 2

Expanded

Collapsed

Expanded

Collapsed

No pipelines match your search

Select a release pipeline to view its releases

4 pipelines found

Row 2

Row 2

Row 9

Row 2

Row 3


