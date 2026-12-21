Tá, eu tô vendo o chat sim, pode ir, pode colocar na minha filha, eu dou uma olhada. É, vocês tem alguma prioridade? Qual que quer pegar primeiro, Rodrigo?
Patricia Vourakis Barbosa Braga
15:46
That's you.
Rodrigo Neres da Silva
15:46
É, então é porque uma depende da outra, né? Teria que ser o batch e a API, né? Os 2 aí são os principais para a gente poder dar vazão aqui para os testes.
Jesse Mouta Pereira Batista
15:46
Beleza.
Beleza, deixa eu pegar aqui no batch aqui então.
Rodrigo Neres da Silva
15:46
Porque sem o batch e sem a API não tem como.
Jesse Mouta Pereira Batista
15:46
Beleza.
Patricia Vourakis Barbosa Braga
15:46
Jorge, se você precisar voltar para lá, para sua outra sala, pode voltar, tá?
Jorge Milis de Almeida Junior
15:46
So what?
Perfect.
Está joia, só passar para o Jessé aqui. Jessé, essa do Beth, eu até cheguei ver hoje de manhã, assim que eu cheguei, ela estava dando um erro de permissionamento lá na montagem do NFS. Algum dos NFSs deles, que acho que eles usam 4 NFS.
Jesse Mouta Pereira Batista
15:47
Dear.
Hello.
Mhm.
Jorge Milis de Almeida Junior
15:47
E aí, em algum dos NFS, ele está dando erro. E outra coisa que eu peguei de estranho nessa nesse nessa nessa Line aí, é porque ela está com 2 máquinas para o desenvolvimento. Não sei porque que foi criado 2 máquinas para o desenvolvimento.
Jesse Mouta Pereira Batista
15:47
Eu acabei de ver isso mesmo aqui é a 1214 e a 2798.
Jorge Milis de Almeida Junior
15:47
Pois é.
Pois é eu também não sei porque que existe duas máquinas para esse cara não então assim ele é fugiu do padrão então pode ser que uma das máquinas esteja sem permissão ou sem o IP de backup E aí tá quebrando o pipeline entendeu é só para você passar uma linha de raciocínio aí
Jesse Mouta Pereira Batista
15:47
Provável, deixa.
Ah não, show de bola. Valeu Jorge, beleza, muito obrigado.
Jorge Milis de Almeida Junior
15:47
qualquer coisa manda mensagem que a gente vai apoiando na medida do possível
Jesse Mouta Pereira Batista
15:48
Beleza, valeu, valeu.
Jorge Milis de Almeida Junior
15:48
Well, you can.
Jesse Mouta Pereira Batista
15:48
Deixa eu dar uma olhada aqui quando ela passou aqui se ela já tinha essas duas VMs.
Cadê? Cadê? É, já tinha.
Deixa eu ver aqui.



2026-12-21T14:31:47.4659384Z ##[section]Starting: Configura Control-M
2026-12-21T14:31:47.4662995Z ==============================================================================
2026-12-21T14:31:47.4663083Z Task         : Bash
2026-12-21T14:31:47.4663145Z Description  : Run a Bash script on macOS, Linux, or Windows
2026-12-21T14:31:47.4663218Z Version      : 3.227.0
2026-12-21T14:31:47.4663273Z Author       : Microsoft Corporation
2026-12-21T14:31:47.4663340Z Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/utility/bash
2026-12-21T14:31:47.4663424Z ==============================================================================
2026-12-21T14:31:47.6135740Z Generating script.
2026-12-21T14:31:47.6153951Z ========================== Starting Command Output ===========================
2026-12-21T14:31:47.6166089Z [command]/bin/bash /opt/ads-agent/_work/_temp/565971af-53a6-4637-92b1-aaf62c5c1bb5.sh
2026-12-21T14:31:50.1388854Z 
2026-12-21T14:31:50.1389452Z PLAY [local] *******************************************************************
2026-12-21T14:31:50.2006285Z 
2026-12-21T14:31:50.2007502Z PLAY [Configurando o DNS] ******************************************************
2026-12-21T14:31:50.4085225Z 
2026-12-21T14:31:50.4086370Z PLAY [local] *******************************************************************
2026-12-21T14:31:50.4119141Z 
2026-12-21T14:31:50.4120076Z PLAY [Verificando serviços] ****************************************************
2026-12-21T14:31:50.4212571Z 
2026-12-21T14:31:50.4213287Z PLAY [Configuração LDAP] *******************************************************
2026-12-21T14:31:50.4245076Z [WARNING]: Found variable using reserved name: when
2026-12-21T14:31:50.4259988Z 
2026-12-21T14:31:50.4260335Z PLAY [jboss] *******************************************************************
2026-12-21T14:31:50.4341238Z 
2026-12-21T14:31:50.4341526Z PLAY [Stack Jboss] *************************************************************
2026-12-21T14:31:50.4375757Z 
2026-12-21T14:31:50.4376263Z PLAY [jboss] *******************************************************************
2026-12-21T14:31:50.4436908Z 
2026-12-21T14:31:50.4437347Z PLAY [jboss] *******************************************************************
2026-12-21T14:31:50.4738685Z Monday 21 December 2026  11:31:50 -0300 (0:00:00.402)       0:00:00.402 ******* 
2026-12-21T14:31:51.0673220Z 
2026-12-21T14:31:51.0675030Z TASK [Verifica se o arquivo nfs_config.json existe] ****************************
2026-12-21T14:31:51.0676044Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-21T14:31:51.0873646Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-21T14:31:51.0931407Z Monday 21 December 2026  11:31:51 -0300 (0:00:00.619)       0:00:01.021 ******* 
2026-12-21T14:31:51.6801154Z 
2026-12-21T14:31:51.6802094Z TASK [nfs : Remover arquivo exportado de volumes NFS stale] ********************
2026-12-21T14:31:51.6802592Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-21T14:31:51.7024766Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-21T14:31:51.7052937Z Monday 21 December 2026  11:31:51 -0300 (0:00:00.612)       0:00:01.634 ******* 
2026-12-21T14:31:51.7600293Z included: /opt/ads-agent/_work/r12883/a/esteira-jboss-vm-v2/roles/nfs/tasks/get_nfs.yml for caddeapllx1214.agil.nprd.caixa.gov.br, caddeapllx2798.agil.nprd.caixa.gov.br
2026-12-21T14:31:51.7668159Z Monday 21 December 2026  11:31:51 -0300 (0:00:00.061)       0:00:01.695 ******* 
2026-12-21T14:31:51.8273159Z 
2026-12-21T14:31:51.8274323Z TASK [nfs : Criar variáveis] ***************************************************
2026-12-21T14:31:51.8274558Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-21T14:31:51.8326306Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-21T14:31:51.8371618Z Monday 21 December 2026  11:31:51 -0300 (0:00:00.070)       0:00:01.765 ******* 
2026-12-21T14:31:52.4256547Z 
2026-12-21T14:31:52.4258121Z TASK [nfs : Coletar variáveis de ambiente] *************************************
2026-12-21T14:31:52.4258422Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-21T14:31:52.4266401Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-21T14:31:52.4302974Z Monday 21 December 2026  11:31:52 -0300 (0:00:00.593)       0:00:02.359 ******* 
2026-12-21T14:31:52.4792476Z Monday 21 December 2026  11:31:52 -0300 (0:00:00.048)       0:00:02.408 ******* 
2026-12-21T14:31:52.5399167Z 
2026-12-21T14:31:52.5399943Z TASK [nfs : Criar variáveis] ***************************************************
2026-12-21T14:31:52.5400133Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-21T14:31:52.5452780Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-21T14:31:52.5501412Z Monday 21 December 2026  11:31:52 -0300 (0:00:00.070)       0:00:02.478 ******* 
2026-12-21T14:31:53.4718737Z 
2026-12-21T14:31:53.4720198Z TASK [nfs : execute montagem script] *******************************************
2026-12-21T14:31:53.4726933Z fatal: [caddeapllx1214.agil.nprd.caixa.gov.br]: FAILED! => {"changed": true, "cmd": ["python", "/opt/ads-agent/_work/r12883/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py", "montagem"], "delta": "0:00:00.435559", "end": "2026-12-21 11:31:53.455492", "msg": "non-zero return code", "rc": 1, "start": "2026-12-21 11:31:53.019933", "stderr": "Traceback (most recent call last):\n  File \"/opt/ads-agent/_work/r12883/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 665, in <module>\n    mount(nfs_endpoints,nfs_mount_points)\n  File \"/opt/ads-agent/_work/r12883/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 528, in mount\n    configuracao_nfs, nfs_id = getConfiguracao(zona, endpoint)\n  File \"/opt/ads-agent/_work/r12883/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 584, in getConfiguracao\n    nfs_export_id = getExportId(zone,path)\n  File \"/opt/ads-agent/_work/r12883/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 581, in getExportId\n    return api_response_id.exports[0].id\nUnboundLocalError: local variable 'api_response_id' referenced before assignment", "stderr_lines": ["Traceback (most recent call last):", "  File \"/opt/ads-agent/_work/r12883/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 665, in <module>", "    mount(nfs_endpoints,nfs_mount_points)", "  File \"/opt/ads-agent/_work/r12883/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 528, in mount", "    configuracao_nfs, nfs_id = getConfiguracao(zona, endpoint)", "  File \"/opt/ads-agent/_work/r12883/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 584, in getConfiguracao", "    nfs_export_id = getExportId(zone,path)", "  File \"/opt/ads-agent/_work/r12883/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 581, in getExportId", "    return api_response_id.exports[0].id", "UnboundLocalError: local variable 'api_response_id' referenced before assignment"], "stdout": "[{u'NFS_MOUNT_POINT_ISILON': u'/SIIFX', u'NFS_ENDPOINT_ISILON': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH'}, {u'NFS_MOUNT_POINT_ISILON_3': u'/SIIFX_SIISF', u'NFS_ENDPOINT_ISILON_3': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTISP/SIISF'}, {u'NFS_MOUNT_POINT_ISILON_2': u'/SIIFX_B2B', u'NFS_ENDPOINT_ISILON_2': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIRJ/NPRD/B2B/SIIFX'}, {u'NFS_ENDPOINT_ISILON_4': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CETAD/SIGMS_ESTEIRA', u'NFS_MOUNT_POINT_ISILON_4': u'/SIIFX_SIGMS'}]\nNome                                Endpoint                            Mountpoint                          Tipo                                Ip                                  Ambiente                           \n------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------\nnfsctcnprd.ctc.caixa                /ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH /SIIFX                              ISILON                              nfsctcnprd.ctc.caixa                des                                \nException when callin ProtocolsApi->list_nfs_exports: (401)\nReason: Unauthorized\nHTTP response headers: HTTPHeaderDict({'Date': 'Mon, 21 Dec 2026 14:31:53 GMT', 'X-Frame-Options': 'sameorigin', 'Content-Type': 'application/json', 'Content-Length': '49', 'Server': 'Apache'})\nHTTP response body: {\"message\":\"Username or password is incorrect.\"}", "stdout_lines": ["[{u'NFS_MOUNT_POINT_ISILON': u'/SIIFX', u'NFS_ENDPOINT_ISILON': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH'}, {u'NFS_MOUNT_POINT_ISILON_3': u'/SIIFX_SIISF', u'NFS_ENDPOINT_ISILON_3': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTISP/SIISF'}, {u'NFS_MOUNT_POINT_ISILON_2': u'/SIIFX_B2B', u'NFS_ENDPOINT_ISILON_2': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIRJ/NPRD/B2B/SIIFX'}, {u'NFS_ENDPOINT_ISILON_4': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CETAD/SIGMS_ESTEIRA', u'NFS_MOUNT_POINT_ISILON_4': u'/SIIFX_SIGMS'}]", "Nome                                Endpoint                            Mountpoint                          Tipo                                Ip                                  Ambiente                           ", "------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------", "nfsctcnprd.ctc.caixa                /ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH /SIIFX                              ISILON                              nfsctcnprd.ctc.caixa                des                                ", "Exception when callin ProtocolsApi->list_nfs_exports: (401)", "Reason: Unauthorized", "HTTP response headers: HTTPHeaderDict({'Date': 'Mon, 21 Dec 2026 14:31:53 GMT', 'X-Frame-Options': 'sameorigin', 'Content-Type': 'application/json', 'Content-Length': '49', 'Server': 'Apache'})", "HTTP response body: {\"message\":\"Username or password is incorrect.\"}"]}
2026-12-21T14:31:53.5140247Z fatal: [caddeapllx2798.agil.nprd.caixa.gov.br]: FAILED! => {"changed": true, "cmd": ["python", "/opt/ads-agent/_work/r12883/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py", "montagem"], "delta": "0:00:00.486831", "end": "2026-12-21 11:31:53.497132", "msg": "non-zero return code", "rc": 1, "start": "2026-12-21 11:31:53.010301", "stderr": "Traceback (most recent call last):\n  File \"/opt/ads-agent/_work/r12883/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 665, in <module>\n    mount(nfs_endpoints,nfs_mount_points)\n  File \"/opt/ads-agent/_work/r12883/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 528, in mount\n    configuracao_nfs, nfs_id = getConfiguracao(zona, endpoint)\n  File \"/opt/ads-agent/_work/r12883/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 584, in getConfiguracao\n    nfs_export_id = getExportId(zone,path)\n  File \"/opt/ads-agent/_work/r12883/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 581, in getExportId\n    return api_response_id.exports[0].id\nUnboundLocalError: local variable 'api_response_id' referenced before assignment", "stderr_lines": ["Traceback (most recent call last):", "  File \"/opt/ads-agent/_work/r12883/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 665, in <module>", "    mount(nfs_endpoints,nfs_mount_points)", "  File \"/opt/ads-agent/_work/r12883/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 528, in mount", "    configuracao_nfs, nfs_id = getConfiguracao(zona, endpoint)", "  File \"/opt/ads-agent/_work/r12883/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 584, in getConfiguracao", "    nfs_export_id = getExportId(zone,path)", "  File \"/opt/ads-agent/_work/r12883/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 581, in getExportId", "    return api_response_id.exports[0].id", "UnboundLocalError: local variable 'api_response_id' referenced before assignment"], "stdout": "[{u'NFS_MOUNT_POINT_ISILON': u'/SIIFX', u'NFS_ENDPOINT_ISILON': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH'}, {u'NFS_MOUNT_POINT_ISILON_3': u'/SIIFX_SIISF', u'NFS_ENDPOINT_ISILON_3': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTISP/SIISF'}, {u'NFS_MOUNT_POINT_ISILON_2': u'/SIIFX_B2B', u'NFS_ENDPOINT_ISILON_2': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIRJ/NPRD/B2B/SIIFX'}, {u'NFS_ENDPOINT_ISILON_4': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CETAD/SIGMS_ESTEIRA', u'NFS_MOUNT_POINT_ISILON_4': u'/SIIFX_SIGMS'}]\nNome                                Endpoint                            Mountpoint                          Tipo                                Ip                                  Ambiente                           \n------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------\nnfsctcnprd.ctc.caixa                /ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH /SIIFX                              ISILON                              nfsctcnprd.ctc.caixa                des                                \nException when callin ProtocolsApi->list_nfs_exports: (401)\nReason: Unauthorized\nHTTP response headers: HTTPHeaderDict({'Date': 'Mon, 21 Dec 2026 14:31:53 GMT', 'X-Frame-Options': 'sameorigin', 'Content-Type': 'application/json', 'Content-Length': '49', 'Server': 'Apache'})\nHTTP response body: {\"message\":\"Username or password is incorrect.\"}", "stdout_lines": ["[{u'NFS_MOUNT_POINT_ISILON': u'/SIIFX', u'NFS_ENDPOINT_ISILON': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH'}, {u'NFS_MOUNT_POINT_ISILON_3': u'/SIIFX_SIISF', u'NFS_ENDPOINT_ISILON_3': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTISP/SIISF'}, {u'NFS_MOUNT_POINT_ISILON_2': u'/SIIFX_B2B', u'NFS_ENDPOINT_ISILON_2': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIRJ/NPRD/B2B/SIIFX'}, {u'NFS_ENDPOINT_ISILON_4': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CETAD/SIGMS_ESTEIRA', u'NFS_MOUNT_POINT_ISILON_4': u'/SIIFX_SIGMS'}]", "Nome                                Endpoint                            Mountpoint                          Tipo                                Ip                                  Ambiente                           ", "------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------", "nfsctcnprd.ctc.caixa                /ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH /SIIFX                              ISILON                              nfsctcnprd.ctc.caixa                des                                ", "Exception when callin ProtocolsApi->list_nfs_exports: (401)", "Reason: Unauthorized", "HTTP response headers: HTTPHeaderDict({'Date': 'Mon, 21 Dec 2026 14:31:53 GMT', 'X-Frame-Options': 'sameorigin', 'Content-Type': 'application/json', 'Content-Length': '49', 'Server': 'Apache'})", "HTTP response body: {\"message\":\"Username or password is incorrect.\"}"]}
2026-12-21T14:31:53.5147383Z 
2026-12-21T14:31:53.5147929Z PLAY RECAP *********************************************************************
2026-12-21T14:31:53.5148404Z caddeapllx1214.agil.nprd.caixa.gov.br : ok=6    changed=0    unreachable=0    failed=1    skipped=1    rescued=0    ignored=0   
2026-12-21T14:31:53.5149314Z caddeapllx2798.agil.nprd.caixa.gov.br : ok=6    changed=0    unreachable=0    failed=1    skipped=1    rescued=0    ignored=0   
2026-12-21T14:31:53.5149588Z 
2026-12-21T14:31:53.5150300Z Monday 21 December 2026  11:31:53 -0300 (0:00:00.965)       0:00:03.444 ******* 
2026-12-21T14:31:53.5150518Z =============================================================================== 
2026-12-21T14:31:53.5150781Z nfs : execute montagem script ------------------------------------------- 0.97s
2026-12-21T14:31:53.5151038Z Verifica se o arquivo nfs_config.json existe ---------------------------- 0.62s
2026-12-21T14:31:53.5151307Z nfs : Remover arquivo exportado de volumes NFS stale -------------------- 0.61s
2026-12-21T14:31:53.5151650Z nfs : Coletar variáveis de ambiente ------------------------------------- 0.59s
2026-12-21T14:31:53.5151926Z nfs : Criar variáveis --------------------------------------------------- 0.07s
2026-12-21T14:31:53.5152337Z nfs : Criar variáveis --------------------------------------------------- 0.07s
2026-12-21T14:31:53.5152616Z nfs : include_tasks ----------------------------------------------------- 0.06s
2026-12-21T14:31:53.5152862Z nfs : Exibir resultado em JSON ------------------------------------------ 0.05s
2026-12-21T14:31:53.5153041Z Playbook run took 0 days, 0 hours, 0 minutes, 3 seconds
2026-12-21T14:31:53.5832619Z ##[error]Bash exited with code '2'.
2026-12-21T14:31:53.5842493Z ##[warning]RetryHelper encountered task failure, will retry (attempt #: 1 out of 2) after 1000 ms
2026-12-21T14:31:54.7173739Z Generating script.
2026-12-21T14:31:54.7193336Z ========================== Starting Command Output ===========================
2026-12-21T14:31:54.7205597Z [command]/bin/bash /opt/ads-agent/_work/_temp/abdedadb-01ac-4be6-80ca-b91bad16bb21.sh
2026-12-21T14:31:57.1460728Z 
2026-12-21T14:31:57.1461975Z PLAY [local] *******************************************************************
2026-12-21T14:31:57.2055830Z 
2026-12-21T14:31:57.2056403Z PLAY [Configurando o DNS] ******************************************************
2026-12-21T14:31:57.4096912Z 
2026-12-21T14:31:57.4097587Z PLAY [local] *******************************************************************
2026-12-21T14:31:57.4133797Z 
2026-12-21T14:31:57.4134830Z PLAY [Verificando serviços] ****************************************************
2026-12-21T14:31:57.4227987Z 
2026-12-21T14:31:57.4228708Z PLAY [Configuração LDAP] *******************************************************
2026-12-21T14:31:57.4262406Z [WARNING]: Found variable using reserved name: when
2026-12-21T14:31:57.4279823Z 
2026-12-21T14:31:57.4280589Z PLAY [jboss] *******************************************************************
2026-12-21T14:31:57.4364741Z 
2026-12-21T14:31:57.4365799Z PLAY [Stack Jboss] *************************************************************
2026-12-21T14:31:57.4392652Z 
2026-12-21T14:31:57.4393086Z PLAY [jboss] *******************************************************************
2026-12-21T14:31:57.4452669Z 
2026-12-21T14:31:57.4453155Z PLAY [jboss] *******************************************************************
2026-12-21T14:31:57.4740340Z Monday 21 December 2026  11:31:57 -0300 (0:00:00.390)       0:00:00.390 ******* 
2026-12-21T14:31:58.0500014Z 
2026-12-21T14:31:58.0508804Z TASK [Verifica se o arquivo nfs_config.json existe] ****************************
2026-12-21T14:31:58.0509277Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-21T14:31:58.0513188Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-21T14:31:58.0566645Z Monday 21 December 2026  11:31:58 -0300 (0:00:00.582)       0:00:00.973 ******* 
2026-12-21T14:31:58.6271740Z 
2026-12-21T14:31:58.6272684Z TASK [nfs : Remover arquivo exportado de volumes NFS stale] ********************
2026-12-21T14:31:58.6272992Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-21T14:31:58.6318662Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-21T14:31:58.6346937Z Monday 21 December 2026  11:31:58 -0300 (0:00:00.578)       0:00:01.551 ******* 
2026-12-21T14:31:58.7051573Z included: /opt/ads-agent/_work/r12883/a/esteira-jboss-vm-v2/roles/nfs/tasks/get_nfs.yml for caddeapllx1214.agil.nprd.caixa.gov.br, caddeapllx2798.agil.nprd.caixa.gov.br
2026-12-21T14:31:58.7156661Z Monday 21 December 2026  11:31:58 -0300 (0:00:00.080)       0:00:01.632 ******* 
2026-12-21T14:31:58.7759966Z 
2026-12-21T14:31:58.7760847Z TASK [nfs : Criar variáveis] ***************************************************
2026-12-21T14:31:58.7761052Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-21T14:31:58.7836306Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-21T14:31:58.7884527Z Monday 21 December 2026  11:31:58 -0300 (0:00:00.072)       0:00:01.705 ******* 
2026-12-21T14:31:59.3722866Z 
2026-12-21T14:31:59.3723645Z TASK [nfs : Coletar variáveis de ambiente] *************************************
2026-12-21T14:31:59.3723841Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-21T14:31:59.3768930Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-21T14:31:59.3810025Z Monday 21 December 2026  11:31:59 -0300 (0:00:00.592)       0:00:02.297 ******* 
2026-12-21T14:31:59.4481263Z Monday 21 December 2026  11:31:59 -0300 (0:00:00.066)       0:00:02.364 ******* 
2026-12-21T14:31:59.5071896Z 
2026-12-21T14:31:59.5073026Z TASK [nfs : Criar variáveis] ***************************************************
2026-12-21T14:31:59.5073266Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-21T14:31:59.5123443Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-21T14:31:59.5175021Z Monday 21 December 2026  11:31:59 -0300 (0:00:00.069)       0:00:02.434 ******* 
2026-12-21T14:32:00.3570507Z 
2026-12-21T14:32:00.3571251Z TASK [nfs : execute montagem script] *******************************************
2026-12-21T14:32:00.3576914Z fatal: [caddeapllx2798.agil.nprd.caixa.gov.br]: FAILED! => {"changed": true, "cmd": ["python", "/opt/ads-agent/_work/r12883/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py", "montagem"], "delta": "0:00:00.381762", "end": "2026-12-21 11:32:00.339606", "msg": "non-zero return code", "rc": 1, "start": "2026-12-21 11:31:59.957844", "stderr": "Traceback (most recent call last):\n  File \"/opt/ads-agent/_work/r12883/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 665, in <module>\n    mount(nfs_endpoints,nfs_mount_points)\n  File \"/opt/ads-agent/_work/r12883/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 528, in mount\n    configuracao_nfs, nfs_id = getConfiguracao(zona, endpoint)\n  File \"/opt/ads-agent/_work/r12883/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 584, in getConfiguracao\n    nfs_export_id = getExportId(zone,path)\n  File \"/opt/ads-agent/_work/r12883/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 581, in getExportId\n    return api_response_id.exports[0].id\nUnboundLocalError: local variable 'api_response_id' referenced before assignment", "stderr_lines": ["Traceback (most recent call last):", "  File \"/opt/ads-agent/_work/r12883/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 665, in <module>", "    mount(nfs_endpoints,nfs_mount_points)", "  File \"/opt/ads-agent/_work/r12883/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 528, in mount", "    configuracao_nfs, nfs_id = getConfiguracao(zona, endpoint)", "  File \"/opt/ads-agent/_work/r12883/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 584, in getConfiguracao", "    nfs_export_id = getExportId(zone,path)", "  File \"/opt/ads-agent/_work/r12883/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 581, in getExportId", "    return api_response_id.exports[0].id", "UnboundLocalError: local variable 'api_response_id' referenced before assignment"], "stdout": "[{u'NFS_MOUNT_POINT_ISILON': u'/SIIFX', u'NFS_ENDPOINT_ISILON': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH'}, {u'NFS_MOUNT_POINT_ISILON_3': u'/SIIFX_SIISF', u'NFS_ENDPOINT_ISILON_3': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTISP/SIISF'}, {u'NFS_MOUNT_POINT_ISILON_2': u'/SIIFX_B2B', u'NFS_ENDPOINT_ISILON_2': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIRJ/NPRD/B2B/SIIFX'}, {u'NFS_ENDPOINT_ISILON_4': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CETAD/SIGMS_ESTEIRA', u'NFS_MOUNT_POINT_ISILON_4': u'/SIIFX_SIGMS'}]\nNome                                Endpoint                            Mountpoint                          Tipo                                Ip                                  Ambiente                           \n------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------\nnfsctcnprd.ctc.caixa                /ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH /SIIFX                              ISILON                              nfsctcnprd.ctc.caixa                des                                \nException when callin ProtocolsApi->list_nfs_exports: (401)\nReason: Unauthorized\nHTTP response headers: HTTPHeaderDict({'Date': 'Mon, 21 Dec 2026 14:32:00 GMT', 'X-Frame-Options': 'sameorigin', 'Content-Type': 'application/json', 'Content-Length': '49', 'Server': 'Apache'})\nHTTP response body: {\"message\":\"Username or password is incorrect.\"}", "stdout_lines": ["[{u'NFS_MOUNT_POINT_ISILON': u'/SIIFX', u'NFS_ENDPOINT_ISILON': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH'}, {u'NFS_MOUNT_POINT_ISILON_3': u'/SIIFX_SIISF', u'NFS_ENDPOINT_ISILON_3': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTISP/SIISF'}, {u'NFS_MOUNT_POINT_ISILON_2': u'/SIIFX_B2B', u'NFS_ENDPOINT_ISILON_2': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIRJ/NPRD/B2B/SIIFX'}, {u'NFS_ENDPOINT_ISILON_4': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CETAD/SIGMS_ESTEIRA', u'NFS_MOUNT_POINT_ISILON_4': u'/SIIFX_SIGMS'}]", "Nome                                Endpoint                            Mountpoint                          Tipo                                Ip                                  Ambiente                           ", "------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------", "nfsctcnprd.ctc.caixa                /ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH /SIIFX                              ISILON                              nfsctcnprd.ctc.caixa                des                                ", "Exception when callin ProtocolsApi->list_nfs_exports: (401)", "Reason: Unauthorized", "HTTP response headers: HTTPHeaderDict({'Date': 'Mon, 21 Dec 2026 14:32:00 GMT', 'X-Frame-Options': 'sameorigin', 'Content-Type': 'application/json', 'Content-Length': '49', 'Server': 'Apache'})", "HTTP response body: {\"message\":\"Username or password is incorrect.\"}"]}
2026-12-21T14:32:00.3584637Z fatal: [caddeapllx1214.agil.nprd.caixa.gov.br]: FAILED! => {"changed": true, "cmd": ["python", "/opt/ads-agent/_work/r12883/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py", "montagem"], "delta": "0:00:00.381124", "end": "2026-12-21 11:32:00.340449", "msg": "non-zero return code", "rc": 1, "start": "2026-12-21 11:31:59.959325", "stderr": "Traceback (most recent call last):\n  File \"/opt/ads-agent/_work/r12883/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 665, in <module>\n    mount(nfs_endpoints,nfs_mount_points)\n  File \"/opt/ads-agent/_work/r12883/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 528, in mount\n    configuracao_nfs, nfs_id = getConfiguracao(zona, endpoint)\n  File \"/opt/ads-agent/_work/r12883/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 584, in getConfiguracao\n    nfs_export_id = getExportId(zone,path)\n  File \"/opt/ads-agent/_work/r12883/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 581, in getExportId\n    return api_response_id.exports[0].id\nUnboundLocalError: local variable 'api_response_id' referenced before assignment", "stderr_lines": ["Traceback (most recent call last):", "  File \"/opt/ads-agent/_work/r12883/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 665, in <module>", "    mount(nfs_endpoints,nfs_mount_points)", "  File \"/opt/ads-agent/_work/r12883/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 528, in mount", "    configuracao_nfs, nfs_id = getConfiguracao(zona, endpoint)", "  File \"/opt/ads-agent/_work/r12883/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 584, in getConfiguracao", "    nfs_export_id = getExportId(zone,path)", "  File \"/opt/ads-agent/_work/r12883/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 581, in getExportId", "    return api_response_id.exports[0].id", "UnboundLocalError: local variable 'api_response_id' referenced before assignment"], "stdout": "[{u'NFS_MOUNT_POINT_ISILON': u'/SIIFX', u'NFS_ENDPOINT_ISILON': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH'}, {u'NFS_MOUNT_POINT_ISILON_3': u'/SIIFX_SIISF', u'NFS_ENDPOINT_ISILON_3': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTISP/SIISF'}, {u'NFS_MOUNT_POINT_ISILON_2': u'/SIIFX_B2B', u'NFS_ENDPOINT_ISILON_2': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIRJ/NPRD/B2B/SIIFX'}, {u'NFS_ENDPOINT_ISILON_4': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CETAD/SIGMS_ESTEIRA', u'NFS_MOUNT_POINT_ISILON_4': u'/SIIFX_SIGMS'}]\nNome                                Endpoint                            Mountpoint                          Tipo                                Ip                                  Ambiente                           \n------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------\nnfsctcnprd.ctc.caixa                /ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH /SIIFX                              ISILON                              nfsctcnprd.ctc.caixa                des                                \nException when callin ProtocolsApi->list_nfs_exports: (401)\nReason: Unauthorized\nHTTP response headers: HTTPHeaderDict({'Date': 'Mon, 21 Dec 2026 14:32:00 GMT', 'X-Frame-Options': 'sameorigin', 'Content-Type': 'application/json', 'Content-Length': '49', 'Server': 'Apache'})\nHTTP response body: {\"message\":\"Username or password is incorrect.\"}", "stdout_lines": ["[{u'NFS_MOUNT_POINT_ISILON': u'/SIIFX', u'NFS_ENDPOINT_ISILON': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH'}, {u'NFS_MOUNT_POINT_ISILON_3': u'/SIIFX_SIISF', u'NFS_ENDPOINT_ISILON_3': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTISP/SIISF'}, {u'NFS_MOUNT_POINT_ISILON_2': u'/SIIFX_B2B', u'NFS_ENDPOINT_ISILON_2': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIRJ/NPRD/B2B/SIIFX'}, {u'NFS_ENDPOINT_ISILON_4': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CETAD/SIGMS_ESTEIRA', u'NFS_MOUNT_POINT_ISILON_4': u'/SIIFX_SIGMS'}]", "Nome                                Endpoint                            Mountpoint                          Tipo                                Ip                                  Ambiente                           ", "------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------", "nfsctcnprd.ctc.caixa                /ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH /SIIFX                              ISILON                              nfsctcnprd.ctc.caixa                des                                ", "Exception when callin ProtocolsApi->list_nfs_exports: (401)", "Reason: Unauthorized", "HTTP response headers: HTTPHeaderDict({'Date': 'Mon, 21 Dec 2026 14:32:00 GMT', 'X-Frame-Options': 'sameorigin', 'Content-Type': 'application/json', 'Content-Length': '49', 'Server': 'Apache'})", "HTTP response body: {\"message\":\"Username or password is incorrect.\"}"]}
2026-12-21T14:32:00.3589615Z 
2026-12-21T14:32:00.3590289Z PLAY RECAP *********************************************************************
2026-12-21T14:32:00.3590553Z caddeapllx1214.agil.nprd.caixa.gov.br : ok=6    changed=0    unreachable=0    failed=1    skipped=1    rescued=0    ignored=0   
2026-12-21T14:32:00.3590801Z caddeapllx2798.agil.nprd.caixa.gov.br : ok=6    changed=0    unreachable=0    failed=1    skipped=1    rescued=0    ignored=0   
2026-12-21T14:32:00.3590911Z 
2026-12-21T14:32:00.3591482Z Monday 21 December 2026  11:32:00 -0300 (0:00:00.841)       0:00:03.276 ******* 
2026-12-21T14:32:00.3591692Z =============================================================================== 
2026-12-21T14:32:00.3592057Z nfs : execute montagem script ------------------------------------------- 0.84s
2026-12-21T14:32:00.3592320Z nfs : Coletar variáveis de ambiente ------------------------------------- 0.59s
2026-12-21T14:32:00.3592582Z Verifica se o arquivo nfs_config.json existe ---------------------------- 0.58s
2026-12-21T14:32:00.3592855Z nfs : Remover arquivo exportado de volumes NFS stale -------------------- 0.58s
2026-12-21T14:32:00.3593098Z nfs : include_tasks ----------------------------------------------------- 0.08s
2026-12-21T14:32:00.3593584Z nfs : Criar variáveis --------------------------------------------------- 0.07s
2026-12-21T14:32:00.3593826Z nfs : Criar variáveis --------------------------------------------------- 0.07s
2026-12-21T14:32:00.3594151Z nfs : Exibir resultado em JSON ------------------------------------------ 0.07s
2026-12-21T14:32:00.3594346Z Playbook run took 0 days, 0 hours, 0 minutes, 3 seconds
2026-12-21T14:32:00.4292521Z ##[error]Bash exited with code '2'.
2026-12-21T14:32:00.4331877Z ##[warning]RetryHelper encountered task failure, will retry (attempt #: 2 out of 2) after 4000 ms
2026-12-21T14:32:04.5314469Z Generating script.
2026-12-21T14:32:04.5329542Z ========================== Starting Command Output ===========================
2026-12-21T14:32:04.5336520Z [command]/bin/bash /opt/ads-agent/_work/_temp/cb5342f9-5f92-42d8-8f97-4002f716590b.sh
2026-12-21T14:32:07.0754439Z 
2026-12-21T14:32:07.0755056Z PLAY [local] *******************************************************************
2026-12-21T14:32:07.1361110Z 
2026-12-21T14:32:07.1361697Z PLAY [Configurando o DNS] ******************************************************
2026-12-21T14:32:07.3994606Z 
2026-12-21T14:32:07.3995192Z PLAY [local] *******************************************************************
2026-12-21T14:32:07.4038427Z 
2026-12-21T14:32:07.4039355Z PLAY [Verificando serviços] ****************************************************
2026-12-21T14:32:07.4149144Z 
2026-12-21T14:32:07.4150639Z PLAY [Configuração LDAP] *******************************************************
2026-12-21T14:32:07.4183789Z [WARNING]: Found variable using reserved name: when
2026-12-21T14:32:07.4199097Z 
2026-12-21T14:32:07.4200292Z PLAY [jboss] *******************************************************************
2026-12-21T14:32:07.4287643Z 
2026-12-21T14:32:07.4288690Z PLAY [Stack Jboss] *************************************************************
2026-12-21T14:32:07.4324109Z 
2026-12-21T14:32:07.4324854Z PLAY [jboss] *******************************************************************
2026-12-21T14:32:07.4376451Z 
2026-12-21T14:32:07.4377007Z PLAY [jboss] *******************************************************************
2026-12-21T14:32:07.4678658Z Monday 21 December 2026  11:32:07 -0300 (0:00:00.457)       0:00:00.457 ******* 
2026-12-21T14:32:08.0495263Z 
2026-12-21T14:32:08.0495947Z TASK [Verifica se o arquivo nfs_config.json existe] ****************************
2026-12-21T14:32:08.0496199Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-21T14:32:08.0510800Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-21T14:32:08.0577462Z Monday 21 December 2026  11:32:08 -0300 (0:00:00.590)       0:00:01.047 ******* 
2026-12-21T14:32:08.7433365Z 
2026-12-21T14:32:08.7433957Z TASK [nfs : Remover arquivo exportado de volumes NFS stale] ********************
2026-12-21T14:32:08.7434183Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-21T14:32:08.7626333Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-21T14:32:08.7654744Z Monday 21 December 2026  11:32:08 -0300 (0:00:00.707)       0:00:01.754 ******* 
2026-12-21T14:32:08.8223458Z included: /opt/ads-agent/_work/r12883/a/esteira-jboss-vm-v2/roles/nfs/tasks/get_nfs.yml for caddeapllx1214.agil.nprd.caixa.gov.br, caddeapllx2798.agil.nprd.caixa.gov.br
2026-12-21T14:32:08.8293759Z Monday 21 December 2026  11:32:08 -0300 (0:00:00.063)       0:00:01.818 ******* 
2026-12-21T14:32:08.8921952Z 
2026-12-21T14:32:08.8922706Z TASK [nfs : Criar variáveis] ***************************************************
2026-12-21T14:32:08.8922908Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-21T14:32:08.8958602Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-21T14:32:08.9004177Z Monday 21 December 2026  11:32:08 -0300 (0:00:00.071)       0:00:01.889 ******* 
2026-12-21T14:32:09.4946900Z 
2026-12-21T14:32:09.4949004Z TASK [nfs : Coletar variáveis de ambiente] *************************************
2026-12-21T14:32:09.4949202Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-21T14:32:09.4952259Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-21T14:32:09.4989482Z Monday 21 December 2026  11:32:09 -0300 (0:00:00.598)       0:00:02.488 ******* 
2026-12-21T14:32:09.5648822Z Monday 21 December 2026  11:32:09 -0300 (0:00:00.065)       0:00:02.554 ******* 
2026-12-21T14:32:09.6290521Z 
2026-12-21T14:32:09.6291517Z TASK [nfs : Criar variáveis] ***************************************************
2026-12-21T14:32:09.6291843Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-21T14:32:09.6368742Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-21T14:32:09.6418421Z Monday 21 December 2026  11:32:09 -0300 (0:00:00.077)       0:00:02.631 ******* 
2026-12-21T14:32:10.5893933Z 
2026-12-21T14:32:10.5894532Z TASK [nfs : execute montagem script] *******************************************
2026-12-21T14:32:10.5903154Z fatal: [caddeapllx1214.agil.nprd.caixa.gov.br]: FAILED! => {"changed": true, "cmd": ["python", "/opt/ads-agent/_work/r12883/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py", "montagem"], "delta": "0:00:00.439992", "end": "2026-12-21 11:32:10.573309", "msg": "non-zero return code", "rc": 1, "start": "2026-12-21 11:32:10.133317", "stderr": "Traceback (most recent call last):\n  File \"/opt/ads-agent/_work/r12883/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 665, in <module>\n    mount(nfs_endpoints,nfs_mount_points)\n  File \"/opt/ads-agent/_work/r12883/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 528, in mount\n    configuracao_nfs, nfs_id = getConfiguracao(zona, endpoint)\n  File \"/opt/ads-agent/_work/r12883/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 584, in getConfiguracao\n    nfs_export_id = getExportId(zone,path)\n  File \"/opt/ads-agent/_work/r12883/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 581, in getExportId\n    return api_response_id.exports[0].id\nUnboundLocalError: local variable 'api_response_id' referenced before assignment", "stderr_lines": ["Traceback (most recent call last):", "  File \"/opt/ads-agent/_work/r12883/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 665, in <module>", "    mount(nfs_endpoints,nfs_mount_points)", "  File \"/opt/ads-agent/_work/r12883/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 528, in mount", "    configuracao_nfs, nfs_id = getConfiguracao(zona, endpoint)", "  File \"/opt/ads-agent/_work/r12883/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 584, in getConfiguracao", "    nfs_export_id = getExportId(zone,path)", "  File \"/opt/ads-agent/_work/r12883/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 581, in getExportId", "    return api_response_id.exports[0].id", "UnboundLocalError: local variable 'api_response_id' referenced before assignment"], "stdout": "[{u'NFS_MOUNT_POINT_ISILON': u'/SIIFX', u'NFS_ENDPOINT_ISILON': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH'}, {u'NFS_MOUNT_POINT_ISILON_3': u'/SIIFX_SIISF', u'NFS_ENDPOINT_ISILON_3': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTISP/SIISF'}, {u'NFS_MOUNT_POINT_ISILON_2': u'/SIIFX_B2B', u'NFS_ENDPOINT_ISILON_2': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIRJ/NPRD/B2B/SIIFX'}, {u'NFS_ENDPOINT_ISILON_4': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CETAD/SIGMS_ESTEIRA', u'NFS_MOUNT_POINT_ISILON_4': u'/SIIFX_SIGMS'}]\nNome                                Endpoint                            Mountpoint                          Tipo                                Ip                                  Ambiente                           \n------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------\nnfsctcnprd.ctc.caixa                /ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH /SIIFX                              ISILON                              nfsctcnprd.ctc.caixa                des                                \nException when callin ProtocolsApi->list_nfs_exports: (401)\nReason: Unauthorized\nHTTP response headers: HTTPHeaderDict({'Date': 'Mon, 21 Dec 2026 14:32:10 GMT', 'X-Frame-Options': 'sameorigin', 'Content-Type': 'application/json', 'Content-Length': '49', 'Server': 'Apache'})\nHTTP response body: {\"message\":\"Username or password is incorrect.\"}", "stdout_lines": ["[{u'NFS_MOUNT_POINT_ISILON': u'/SIIFX', u'NFS_ENDPOINT_ISILON': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH'}, {u'NFS_MOUNT_POINT_ISILON_3': u'/SIIFX_SIISF', u'NFS_ENDPOINT_ISILON_3': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTISP/SIISF'}, {u'NFS_MOUNT_POINT_ISILON_2': u'/SIIFX_B2B', u'NFS_ENDPOINT_ISILON_2': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIRJ/NPRD/B2B/SIIFX'}, {u'NFS_ENDPOINT_ISILON_4': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CETAD/SIGMS_ESTEIRA', u'NFS_MOUNT_POINT_ISILON_4': u'/SIIFX_SIGMS'}]", "Nome                                Endpoint                            Mountpoint                          Tipo                                Ip                                  Ambiente                           ", "------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------", "nfsctcnprd.ctc.caixa                /ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH /SIIFX                              ISILON                              nfsctcnprd.ctc.caixa                des                                ", "Exception when callin ProtocolsApi->list_nfs_exports: (401)", "Reason: Unauthorized", "HTTP response headers: HTTPHeaderDict({'Date': 'Mon, 21 Dec 2026 14:32:10 GMT', 'X-Frame-Options': 'sameorigin', 'Content-Type': 'application/json', 'Content-Length': '49', 'Server': 'Apache'})", "HTTP response body: {\"message\":\"Username or password is incorrect.\"}"]}
2026-12-21T14:32:10.5968371Z fatal: [caddeapllx2798.agil.nprd.caixa.gov.br]: FAILED! => {"changed": true, "cmd": ["python", "/opt/ads-agent/_work/r12883/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py", "montagem"], "delta": "0:00:00.438512", "end": "2026-12-21 11:32:10.579679", "msg": "non-zero return code", "rc": 1, "start": "2026-12-21 11:32:10.141167", "stderr": "Traceback (most recent call last):\n  File \"/opt/ads-agent/_work/r12883/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 665, in <module>\n    mount(nfs_endpoints,nfs_mount_points)\n  File \"/opt/ads-agent/_work/r12883/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 528, in mount\n    configuracao_nfs, nfs_id = getConfiguracao(zona, endpoint)\n  File \"/opt/ads-agent/_work/r12883/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 584, in getConfiguracao\n    nfs_export_id = getExportId(zone,path)\n  File \"/opt/ads-agent/_work/r12883/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 581, in getExportId\n    return api_response_id.exports[0].id\nUnboundLocalError: local variable 'api_response_id' referenced before assignment", "stderr_lines": ["Traceback (most recent call last):", "  File \"/opt/ads-agent/_work/r12883/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 665, in <module>", "    mount(nfs_endpoints,nfs_mount_points)", "  File \"/opt/ads-agent/_work/r12883/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 528, in mount", "    configuracao_nfs, nfs_id = getConfiguracao(zona, endpoint)", "  File \"/opt/ads-agent/_work/r12883/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 584, in getConfiguracao", "    nfs_export_id = getExportId(zone,path)", "  File \"/opt/ads-agent/_work/r12883/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 581, in getExportId", "    return api_response_id.exports[0].id", "UnboundLocalError: local variable 'api_response_id' referenced before assignment"], "stdout": "[{u'NFS_MOUNT_POINT_ISILON': u'/SIIFX', u'NFS_ENDPOINT_ISILON': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH'}, {u'NFS_MOUNT_POINT_ISILON_3': u'/SIIFX_SIISF', u'NFS_ENDPOINT_ISILON_3': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTISP/SIISF'}, {u'NFS_MOUNT_POINT_ISILON_2': u'/SIIFX_B2B', u'NFS_ENDPOINT_ISILON_2': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIRJ/NPRD/B2B/SIIFX'}, {u'NFS_ENDPOINT_ISILON_4': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CETAD/SIGMS_ESTEIRA', u'NFS_MOUNT_POINT_ISILON_4': u'/SIIFX_SIGMS'}]\nNome                                Endpoint                            Mountpoint                          Tipo                                Ip                                  Ambiente                           \n------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------\nnfsctcnprd.ctc.caixa                /ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH /SIIFX                              ISILON                              nfsctcnprd.ctc.caixa                des                                \nException when callin ProtocolsApi->list_nfs_exports: (401)\nReason: Unauthorized\nHTTP response headers: HTTPHeaderDict({'Date': 'Mon, 21 Dec 2026 14:32:10 GMT', 'X-Frame-Options': 'sameorigin', 'Content-Type': 'application/json', 'Content-Length': '49', 'Server': 'Apache'})\nHTTP response body: {\"message\":\"Username or password is incorrect.\"}", "stdout_lines": ["[{u'NFS_MOUNT_POINT_ISILON': u'/SIIFX', u'NFS_ENDPOINT_ISILON': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH'}, {u'NFS_MOUNT_POINT_ISILON_3': u'/SIIFX_SIISF', u'NFS_ENDPOINT_ISILON_3': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTISP/SIISF'}, {u'NFS_MOUNT_POINT_ISILON_2': u'/SIIFX_B2B', u'NFS_ENDPOINT_ISILON_2': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIRJ/NPRD/B2B/SIIFX'}, {u'NFS_ENDPOINT_ISILON_4': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CETAD/SIGMS_ESTEIRA', u'NFS_MOUNT_POINT_ISILON_4': u'/SIIFX_SIGMS'}]", "Nome                                Endpoint                            Mountpoint                          Tipo                                Ip                                  Ambiente                           ", "------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------", "nfsctcnprd.ctc.caixa                /ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH /SIIFX                              ISILON                              nfsctcnprd.ctc.caixa                des                                ", "Exception when callin ProtocolsApi->list_nfs_exports: (401)", "Reason: Unauthorized", "HTTP response headers: HTTPHeaderDict({'Date': 'Mon, 21 Dec 2026 14:32:10 GMT', 'X-Frame-Options': 'sameorigin', 'Content-Type': 'application/json', 'Content-Length': '49', 'Server': 'Apache'})", "HTTP response body: {\"message\":\"Username or password is incorrect.\"}"]}
2026-12-21T14:32:10.5971482Z 
2026-12-21T14:32:10.5971814Z PLAY RECAP *********************************************************************
2026-12-21T14:32:10.5972032Z caddeapllx1214.agil.nprd.caixa.gov.br : ok=6    changed=0    unreachable=0    failed=1    skipped=1    rescued=0    ignored=0   
2026-12-21T14:32:10.5972256Z caddeapllx2798.agil.nprd.caixa.gov.br : ok=6    changed=0    unreachable=0    failed=1    skipped=1    rescued=0    ignored=0   
2026-12-21T14:32:10.5972369Z 
2026-12-21T14:32:10.5972625Z Monday 21 December 2026  11:32:10 -0300 (0:00:00.955)       0:00:03.586 ******* 
2026-12-21T14:32:10.5972823Z =============================================================================== 
2026-12-21T14:32:10.5973614Z nfs : execute montagem script ------------------------------------------- 0.96s
2026-12-21T14:32:10.5973989Z nfs : Remover arquivo exportado de volumes NFS stale -------------------- 0.71s
2026-12-21T14:32:10.5974262Z nfs : Coletar variáveis de ambiente ------------------------------------- 0.60s
2026-12-21T14:32:10.5974560Z Verifica se o arquivo nfs_config.json existe ---------------------------- 0.59s
2026-12-21T14:32:10.5974813Z nfs : Criar variáveis --------------------------------------------------- 0.08s
2026-12-21T14:32:10.5975059Z nfs : Criar variáveis --------------------------------------------------- 0.07s
2026-12-21T14:32:10.5975558Z nfs : Exibir resultado em JSON ------------------------------------------ 0.07s
2026-12-21T14:32:10.5975803Z nfs : include_tasks ----------------------------------------------------- 0.06s
2026-12-21T14:32:10.5976183Z Playbook run took 0 days, 0 hours, 0 minutes, 3 seconds
2026-12-21T14:32:10.6657499Z ##[error]Bash exited with code '2'.
2026-12-21T14:32:10.6699596Z ##[section]Finishing: Configura Control-M






essa passou e ja tinha as duas vm


2026-12-16T19:50:54.1593885Z ##[section]Starting: Configura Control-M
2026-12-16T19:50:54.1599207Z ==============================================================================
2026-12-16T19:50:54.1599356Z Task         : Bash
2026-12-16T19:50:54.1599451Z Description  : Run a Bash script on macOS, Linux, or Windows
2026-12-16T19:50:54.1599573Z Version      : 3.227.0
2026-12-16T19:50:54.1599653Z Author       : Microsoft Corporation
2026-12-16T19:50:54.1599758Z Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/utility/bash
2026-12-16T19:50:54.1599899Z ==============================================================================
2026-12-16T19:50:55.0608244Z Generating script.
2026-12-16T19:50:55.0624465Z ========================== Starting Command Output ===========================
2026-12-16T19:50:55.0633226Z [command]/bin/bash /opt/ads-agent/_work/_temp/05e0dcc5-58c2-4022-b07d-ac5128ec43a5.sh
2026-12-16T19:50:57.6569892Z 
2026-12-16T19:50:57.6570592Z PLAY [local] *******************************************************************
2026-12-16T19:50:57.7171134Z 
2026-12-16T19:50:57.7171702Z PLAY [Configurando o DNS] ******************************************************
2026-12-16T19:50:57.9228741Z 
2026-12-16T19:50:57.9229483Z PLAY [local] *******************************************************************
2026-12-16T19:50:57.9276539Z 
2026-12-16T19:50:57.9276960Z PLAY [Verificando serviços] ****************************************************
2026-12-16T19:50:57.9380981Z 
2026-12-16T19:50:57.9381278Z PLAY [Configuração LDAP] *******************************************************
2026-12-16T19:50:57.9415826Z [WARNING]: Found variable using reserved name: when
2026-12-16T19:50:57.9433395Z 
2026-12-16T19:50:57.9433813Z PLAY [jboss] *******************************************************************
2026-12-16T19:50:57.9517249Z 
2026-12-16T19:50:57.9517711Z PLAY [Stack Jboss] *************************************************************
2026-12-16T19:50:57.9545490Z 
2026-12-16T19:50:57.9545966Z PLAY [jboss] *******************************************************************
2026-12-16T19:50:57.9604030Z 
2026-12-16T19:50:57.9604271Z PLAY [jboss] *******************************************************************
2026-12-16T19:50:57.9929529Z Wednesday 16 December 2026  16:50:57 -0300 (0:00:00.397)       0:00:00.397 **** 
2026-12-16T19:50:58.6145834Z 
2026-12-16T19:50:58.6146843Z TASK [Verifica se o arquivo nfs_config.json existe] ****************************
2026-12-16T19:50:58.6147104Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-16T19:50:58.6155422Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-16T19:50:58.6217218Z Wednesday 16 December 2026  16:50:58 -0300 (0:00:00.628)       0:00:01.026 **** 
2026-12-16T19:50:59.2057793Z 
2026-12-16T19:50:59.2058344Z TASK [nfs : Remover arquivo exportado de volumes NFS stale] ********************
2026-12-16T19:50:59.2058546Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-16T19:50:59.2062527Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-16T19:50:59.2101390Z Wednesday 16 December 2026  16:50:59 -0300 (0:00:00.588)       0:00:01.615 **** 
2026-12-16T19:50:59.2709894Z included: /opt/ads-agent/_work/r13921/a/esteira-jboss-vm-v2/roles/nfs/tasks/get_nfs.yml for caddeapllx1214.agil.nprd.caixa.gov.br, caddeapllx2798.agil.nprd.caixa.gov.br
2026-12-16T19:50:59.2791674Z Wednesday 16 December 2026  16:50:59 -0300 (0:00:00.068)       0:00:01.684 **** 
2026-12-16T19:50:59.3402774Z 
2026-12-16T19:50:59.3403548Z TASK [nfs : Criar variáveis] ***************************************************
2026-12-16T19:50:59.3403743Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-16T19:50:59.3550754Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-16T19:50:59.3608746Z Wednesday 16 December 2026  16:50:59 -0300 (0:00:00.081)       0:00:01.765 **** 
2026-12-16T19:50:59.9495358Z 
2026-12-16T19:50:59.9496133Z TASK [nfs : Coletar variáveis de ambiente] *************************************
2026-12-16T19:50:59.9496337Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-16T19:50:59.9535883Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-16T19:50:59.9576145Z Wednesday 16 December 2026  16:50:59 -0300 (0:00:00.596)       0:00:02.362 **** 
2026-12-16T19:51:00.0092546Z Wednesday 16 December 2026  16:51:00 -0300 (0:00:00.051)       0:00:02.414 **** 
2026-12-16T19:51:00.0724707Z 
2026-12-16T19:51:00.0725857Z TASK [nfs : Criar variáveis] ***************************************************
2026-12-16T19:51:00.0818724Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-16T19:51:00.0819120Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-16T19:51:00.0870152Z Wednesday 16 December 2026  16:51:00 -0300 (0:00:00.077)       0:00:02.491 **** 
2026-12-16T19:51:08.7891864Z 
2026-12-16T19:51:08.7892903Z TASK [nfs : execute montagem script] *******************************************
2026-12-16T19:51:08.8565955Z changed: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-16T19:51:08.8566237Z changed: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-16T19:51:08.8608497Z Wednesday 16 December 2026  16:51:08 -0300 (0:00:08.773)       0:00:11.265 **** 
2026-12-16T19:51:08.9320039Z Wednesday 16 December 2026  16:51:08 -0300 (0:00:00.070)       0:00:11.336 **** 
2026-12-16T19:51:08.9937951Z 
2026-12-16T19:51:08.9938516Z TASK [nfs : Normalize NFS keys] ************************************************
2026-12-16T19:51:08.9938697Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-16T19:51:09.0010942Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-16T19:51:09.0046933Z Wednesday 16 December 2026  16:51:09 -0300 (0:00:00.072)       0:00:11.409 **** 
2026-12-16T19:51:09.0640714Z Wednesday 16 December 2026  16:51:09 -0300 (0:00:00.059)       0:00:11.468 **** 
2026-12-16T19:51:09.1167820Z Wednesday 16 December 2026  16:51:09 -0300 (0:00:00.052)       0:00:11.521 **** 
2026-12-16T19:51:09.1798990Z 
2026-12-16T19:51:09.1799963Z TASK [nfs : Parse JSON data from structured value] *****************************
2026-12-16T19:51:09.1800191Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-16T19:51:09.1848489Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-16T19:51:09.1882867Z Wednesday 16 December 2026  16:51:09 -0300 (0:00:00.071)       0:00:11.593 **** 
2026-12-16T19:51:09.2418134Z Wednesday 16 December 2026  16:51:09 -0300 (0:00:00.053)       0:00:11.646 **** 
2026-12-16T19:51:09.3174433Z included: /opt/ads-agent/_work/r13921/a/esteira-jboss-vm-v2/roles/nfs/tasks/prepare_networker.yml for caddeapllx1214.agil.nprd.caixa.gov.br, caddeapllx2798.agil.nprd.caixa.gov.br
2026-12-16T19:51:09.3271072Z Wednesday 16 December 2026  16:51:09 -0300 (0:00:00.085)       0:00:11.732 **** 
2026-12-16T19:51:13.3860348Z 
2026-12-16T19:51:13.3861070Z TASK [nfs : Instalando o NFS Client] *******************************************
2026-12-16T19:51:13.3862897Z [DEPRECATION WARNING]: Distribution rhel 9.3 on host 
2026-12-16T19:51:13.3863286Z caddeapllx2798.agil.nprd.caixa.gov.br should use /usr/libexec/platform-python, 
2026-12-16T19:51:13.3863496Z but is using /usr/bin/python for backward compatibility with prior Ansible 
2026-12-16T19:51:13.3863712Z releases. A future Ansible release will default to using the discovered 
2026-12-16T19:51:13.3863900Z platform python for this host. See https://docs.ansible.com/ansible/2.9/referen
2026-12-16T19:51:13.3864085Z ce_appendices/interpreter_discovery.html for more information. This feature 
2026-12-16T19:51:13.3864271Z will be removed in version 2.12. Deprecation warnings can be disabled by 
2026-12-16T19:51:13.3864453Z setting deprecation_warnings=False in ansible.cfg.
2026-12-16T19:51:13.3865632Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-16T19:51:13.4927617Z [DEPRECATION WARNING]: Distribution rhel 9.3 on host 
2026-12-16T19:51:13.4928172Z caddeapllx1214.agil.nprd.caixa.gov.br should use /usr/libexec/platform-python, 
2026-12-16T19:51:13.4928410Z but is using /usr/bin/python for backward compatibility with prior Ansible 
2026-12-16T19:51:13.4928599Z releases. A future Ansible release will default to using the discovered 
2026-12-16T19:51:13.4928787Z platform python for this host. See https://docs.ansible.com/ansible/2.9/referen
2026-12-16T19:51:13.4929514Z ce_appendices/interpreter_discovery.html for more information. This feature 
2026-12-16T19:51:13.4929699Z will be removed in version 2.12. Deprecation warnings can be disabled by 
2026-12-16T19:51:13.4929867Z setting deprecation_warnings=False in ansible.cfg.
2026-12-16T19:51:13.4930026Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-16T19:51:13.4964158Z Wednesday 16 December 2026  16:51:13 -0300 (0:00:04.169)       0:00:15.901 **** 
2026-12-16T19:51:13.7967391Z 
2026-12-16T19:51:13.7967973Z TASK [nfs : Verificar lgtoclnt] ************************************************
2026-12-16T19:51:13.7968318Z [WARNING]: Consider using the yum, dnf or zypper module rather than running
2026-12-16T19:51:13.7968688Z 'rpm'.  If you need to use command because yum, dnf or zypper is insufficient
2026-12-16T19:51:13.7968949Z you can add 'warn: false' to this command task or set 'command_warnings=False'
2026-12-16T19:51:13.7969124Z in ansible.cfg to get rid of this message.
2026-12-16T19:51:13.7969718Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-16T19:51:13.7993991Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-16T19:51:13.8036932Z Wednesday 16 December 2026  16:51:13 -0300 (0:00:00.307)       0:00:16.208 **** 
2026-12-16T19:51:13.8564743Z Wednesday 16 December 2026  16:51:13 -0300 (0:00:00.052)       0:00:16.261 **** 
2026-12-16T19:51:14.1712806Z 
2026-12-16T19:51:14.1713341Z TASK [nfs : Verificar lgtonmda] ************************************************
2026-12-16T19:51:14.1713939Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-16T19:51:14.1726488Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-16T19:51:14.1766474Z Wednesday 16 December 2026  16:51:14 -0300 (0:00:00.320)       0:00:16.581 **** 
2026-12-16T19:51:14.2322810Z Wednesday 16 December 2026  16:51:14 -0300 (0:00:00.055)       0:00:16.637 **** 
2026-12-16T19:51:14.5260101Z 
2026-12-16T19:51:14.5261161Z TASK [nfs : Remove pacote jbcs-httpd] ******************************************
2026-12-16T19:51:14.5261476Z changed: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-16T19:51:14.5267487Z changed: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-16T19:51:14.5305890Z Wednesday 16 December 2026  16:51:14 -0300 (0:00:00.298)       0:00:16.935 **** 
2026-12-16T19:51:14.8251537Z 
2026-12-16T19:51:14.8252113Z TASK [nfs : Create a symbolic link] ********************************************
2026-12-16T19:51:14.8252305Z changed: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-16T19:51:14.8322352Z changed: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-16T19:51:14.8364749Z Wednesday 16 December 2026  16:51:14 -0300 (0:00:00.305)       0:00:17.241 **** 
2026-12-16T19:51:15.8778540Z 
2026-12-16T19:51:15.8779122Z TASK [nfs : Networker | Ensure networker started] ******************************
2026-12-16T19:51:15.8779322Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-16T19:51:15.8810295Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-16T19:51:15.8862150Z Wednesday 16 December 2026  16:51:15 -0300 (0:00:01.049)       0:00:18.291 **** 
2026-12-16T19:51:16.1928592Z 
2026-12-16T19:51:16.1929767Z TASK [nfs : Networker | Verificar portas configuradas] *************************
2026-12-16T19:51:16.1930082Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-16T19:51:16.1936299Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-16T19:51:16.1976237Z Wednesday 16 December 2026  16:51:16 -0300 (0:00:00.311)       0:00:18.602 **** 
2026-12-16T19:51:16.5092391Z 
2026-12-16T19:51:16.5093147Z TASK [nfs : Executar o comando abaixo para limitar as portas] ******************
2026-12-16T19:51:16.5093475Z changed: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-16T19:51:16.5126045Z changed: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-16T19:51:16.5177011Z Wednesday 16 December 2026  16:51:16 -0300 (0:00:00.320)       0:00:18.922 **** 
2026-12-16T19:51:16.6181934Z included: /opt/ads-agent/_work/r13921/a/esteira-jboss-vm-v2/roles/nfs/tasks/mount_nfs.yml for caddeapllx1214.agil.nprd.caixa.gov.br, caddeapllx2798.agil.nprd.caixa.gov.br
2026-12-16T19:51:16.6277935Z included: /opt/ads-agent/_work/r13921/a/esteira-jboss-vm-v2/roles/nfs/tasks/mount_nfs.yml for caddeapllx1214.agil.nprd.caixa.gov.br, caddeapllx2798.agil.nprd.caixa.gov.br
2026-12-16T19:51:16.6383728Z included: /opt/ads-agent/_work/r13921/a/esteira-jboss-vm-v2/roles/nfs/tasks/mount_nfs.yml for caddeapllx1214.agil.nprd.caixa.gov.br, caddeapllx2798.agil.nprd.caixa.gov.br
2026-12-16T19:51:16.6489640Z included: /opt/ads-agent/_work/r13921/a/esteira-jboss-vm-v2/roles/nfs/tasks/mount_nfs.yml for caddeapllx1214.agil.nprd.caixa.gov.br, caddeapllx2798.agil.nprd.caixa.gov.br
2026-12-16T19:51:16.6737034Z Wednesday 16 December 2026  16:51:16 -0300 (0:00:00.155)       0:00:19.078 **** 
2026-12-16T19:51:16.7353307Z 
2026-12-16T19:51:16.7354168Z TASK [nfs : Parse JSON data] ***************************************************
2026-12-16T19:51:16.7354385Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-16T19:51:16.7426635Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-16T19:51:16.7463717Z Wednesday 16 December 2026  16:51:16 -0300 (0:00:00.072)       0:00:19.151 **** 
2026-12-16T19:51:16.7992309Z Wednesday 16 December 2026  16:51:16 -0300 (0:00:00.052)       0:00:19.204 **** 
2026-12-16T19:51:16.8648240Z 
2026-12-16T19:51:16.8648923Z TASK [nfs : Verificando as variaveis] ******************************************
2026-12-16T19:51:16.8649218Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br] => {
2026-12-16T19:51:16.8649380Z     "changed": false, 
2026-12-16T19:51:16.8649630Z     "msg": "All assertions passed"
2026-12-16T19:51:16.8649750Z }
2026-12-16T19:51:16.8721585Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br] => {
2026-12-16T19:51:16.8721813Z     "changed": false, 
2026-12-16T19:51:16.8721970Z     "msg": "All assertions passed"
2026-12-16T19:51:16.8722098Z }
2026-12-16T19:51:16.8761947Z Wednesday 16 December 2026  16:51:16 -0300 (0:00:00.077)       0:00:19.281 **** 
2026-12-16T19:51:17.3495843Z 
2026-12-16T19:51:17.3496414Z TASK [nfs : Validando conectividade TCP com servidor NFS] **********************
2026-12-16T19:51:17.3496651Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-16T19:51:17.3536484Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-16T19:51:17.3574277Z Wednesday 16 December 2026  16:51:17 -0300 (0:00:00.481)       0:00:19.762 **** 
2026-12-16T19:51:17.4167508Z 
2026-12-16T19:51:17.4168088Z TASK [nfs : Falhar quando endpoint NFS estiver indisponivel] *******************
2026-12-16T19:51:17.4168752Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br] => {
2026-12-16T19:51:17.4168901Z     "changed": false, 
2026-12-16T19:51:17.4169049Z     "msg": "All assertions passed"
2026-12-16T19:51:17.4169171Z }
2026-12-16T19:51:17.4230744Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br] => {
2026-12-16T19:51:17.4230968Z     "changed": false, 
2026-12-16T19:51:17.4231165Z     "msg": "All assertions passed"
2026-12-16T19:51:17.4231344Z }
2026-12-16T19:51:17.4267514Z Wednesday 16 December 2026  16:51:17 -0300 (0:00:00.069)       0:00:19.831 **** 
2026-12-16T19:51:21.7201028Z 
2026-12-16T19:51:21.7201606Z TASK [nfs : Montando volume remoto] ********************************************
2026-12-16T19:51:21.7201822Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-16T19:51:21.7231424Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-16T19:51:21.7270254Z Wednesday 16 December 2026  16:51:21 -0300 (0:00:04.300)       0:00:24.132 **** 
2026-12-16T19:51:21.7873099Z 
2026-12-16T19:51:21.7873697Z TASK [nfs : Falhar quando montagem NFS retornar erro] **************************
2026-12-16T19:51:21.7873886Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br] => {
2026-12-16T19:51:21.7874034Z     "changed": false, 
2026-12-16T19:51:21.7874170Z     "msg": "All assertions passed"
2026-12-16T19:51:21.7874286Z }
2026-12-16T19:51:21.8195562Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br] => {
2026-12-16T19:51:21.8195881Z     "changed": false, 
2026-12-16T19:51:21.8196100Z     "msg": "All assertions passed"
2026-12-16T19:51:21.8196317Z }
2026-12-16T19:51:21.8243519Z Wednesday 16 December 2026  16:51:21 -0300 (0:00:00.097)       0:00:24.229 **** 
2026-12-16T19:51:22.2869957Z 
2026-12-16T19:51:22.2871136Z TASK [nfs : Validando montagem aplicada no path] *******************************
2026-12-16T19:51:22.2871489Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-16T19:51:22.2922758Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-16T19:51:22.2962749Z Wednesday 16 December 2026  16:51:22 -0300 (0:00:00.471)       0:00:24.701 **** 
2026-12-16T19:51:22.5949958Z 
2026-12-16T19:51:22.5951270Z TASK [nfs : Coletar detalhes da montagem validada] *****************************
2026-12-16T19:51:22.5951628Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-16T19:51:22.6059337Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-16T19:51:22.6098990Z Wednesday 16 December 2026  16:51:22 -0300 (0:00:00.313)       0:00:25.014 **** 
2026-12-16T19:51:22.6683101Z 
2026-12-16T19:51:22.6683838Z TASK [nfs : Exibir montagem processada nesta execução] *************************
2026-12-16T19:51:22.6684049Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br] => {
2026-12-16T19:51:22.6684645Z     "changed": false, 
2026-12-16T19:51:22.6685273Z     "msg": "Montagem processada: nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH /SIIFX nfs4   rw,relatime,sync,vers=4.0,rsize=1048576,wsize=1048576,namlen=255,hard,proto=tcp,timeo=50,retrans=2,sec=sys,clientaddr=192.168.231.137,local_lock=none,addr=192.168.224.110 (alterou neste run=False)"
2026-12-16T19:51:22.6685571Z }
2026-12-16T19:51:22.6754199Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br] => {
2026-12-16T19:51:22.6754369Z     "changed": false, 
2026-12-16T19:51:22.6754862Z     "msg": "Montagem processada: nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH /SIIFX nfs4   rw,relatime,sync,vers=4.0,rsize=1048576,wsize=1048576,namlen=255,hard,proto=tcp,timeo=50,retrans=2,sec=sys,clientaddr=192.168.241.249,local_lock=none,addr=192.168.224.110 (alterou neste run=False)"
2026-12-16T19:51:22.6755217Z }
2026-12-16T19:51:22.6789303Z Wednesday 16 December 2026  16:51:22 -0300 (0:00:00.069)       0:00:25.083 **** 
2026-12-16T19:51:22.7376838Z 
2026-12-16T19:51:22.7377759Z TASK [nfs : Parse JSON data] ***************************************************
2026-12-16T19:51:22.7377990Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-16T19:51:22.7441580Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-16T19:51:22.7483377Z Wednesday 16 December 2026  16:51:22 -0300 (0:00:00.069)       0:00:25.153 **** 
2026-12-16T19:51:22.7989609Z Wednesday 16 December 2026  16:51:22 -0300 (0:00:00.050)       0:00:25.203 **** 
2026-12-16T19:51:22.8672670Z 
2026-12-16T19:51:22.8673659Z TASK [nfs : Verificando as variaveis] ******************************************
2026-12-16T19:51:22.8674865Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br] => {
2026-12-16T19:51:22.8675280Z     "changed": false, 
2026-12-16T19:51:22.8675541Z     "msg": "All assertions passed"
2026-12-16T19:51:22.8675669Z }
2026-12-16T19:51:22.8700818Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br] => {
2026-12-16T19:51:22.8701012Z     "changed": false, 
2026-12-16T19:51:22.8701162Z     "msg": "All assertions passed"
2026-12-16T19:51:22.8701281Z }
2026-12-16T19:51:22.8738149Z Wednesday 16 December 2026  16:51:22 -0300 (0:00:00.075)       0:00:25.278 **** 
2026-12-16T19:51:23.1781355Z 
2026-12-16T19:51:23.1782344Z TASK [nfs : Validando conectividade TCP com servidor NFS] **********************
2026-12-16T19:51:23.1783182Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-16T19:51:23.1801836Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-16T19:51:23.1839808Z Wednesday 16 December 2026  16:51:23 -0300 (0:00:00.310)       0:00:25.589 **** 
2026-12-16T19:51:23.2439452Z 
2026-12-16T19:51:23.2440202Z TASK [nfs : Falhar quando endpoint NFS estiver indisponivel] *******************
2026-12-16T19:51:23.2440976Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br] => {
2026-12-16T19:51:23.2441222Z     "changed": false, 
2026-12-16T19:51:23.2441424Z     "msg": "All assertions passed"
2026-12-16T19:51:23.2441595Z }
2026-12-16T19:51:23.2503872Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br] => {
2026-12-16T19:51:23.2504715Z     "changed": false, 
2026-12-16T19:51:23.2505350Z     "msg": "All assertions passed"
2026-12-16T19:51:23.2505539Z }
2026-12-16T19:51:23.2540939Z Wednesday 16 December 2026  16:51:23 -0300 (0:00:00.070)       0:00:25.659 **** 
2026-12-16T19:51:27.0743128Z 
2026-12-16T19:51:27.0744198Z TASK [nfs : Montando volume remoto] ********************************************
2026-12-16T19:51:27.0744429Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-16T19:51:27.1085676Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-16T19:51:27.1125822Z Wednesday 16 December 2026  16:51:27 -0300 (0:00:03.858)       0:00:29.517 **** 
2026-12-16T19:51:27.1753824Z 
2026-12-16T19:51:27.1754402Z TASK [nfs : Falhar quando montagem NFS retornar erro] **************************
2026-12-16T19:51:27.1754593Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br] => {
2026-12-16T19:51:27.1754737Z     "changed": false, 
2026-12-16T19:51:27.1784606Z     "msg": "All assertions passed"
2026-12-16T19:51:27.1785292Z }
2026-12-16T19:51:27.1928900Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br] => {
2026-12-16T19:51:27.1929110Z     "changed": false, 
2026-12-16T19:51:27.1929255Z     "msg": "All assertions passed"
2026-12-16T19:51:27.1929390Z }
2026-12-16T19:51:27.1966653Z Wednesday 16 December 2026  16:51:27 -0300 (0:00:00.084)       0:00:29.601 **** 
2026-12-16T19:51:27.4928059Z 
2026-12-16T19:51:27.4929025Z TASK [nfs : Validando montagem aplicada no path] *******************************
2026-12-16T19:51:27.4929262Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-16T19:51:28.4980706Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-16T19:51:28.5018386Z Wednesday 16 December 2026  16:51:28 -0300 (0:00:01.305)       0:00:30.906 **** 
2026-12-16T19:51:28.7975538Z 
2026-12-16T19:51:28.7976118Z TASK [nfs : Coletar detalhes da montagem validada] *****************************
2026-12-16T19:51:28.7976314Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-16T19:51:28.8117863Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-16T19:51:28.8157385Z Wednesday 16 December 2026  16:51:28 -0300 (0:00:00.313)       0:00:31.220 **** 
2026-12-16T19:51:28.8731988Z 
2026-12-16T19:51:28.8732738Z TASK [nfs : Exibir montagem processada nesta execução] *************************
2026-12-16T19:51:28.8732944Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br] => {
2026-12-16T19:51:28.8733091Z     "changed": false, 
2026-12-16T19:51:28.8733386Z     "msg": "Montagem processada: nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTISP/SIISF /SIIFX_SIISF nfs4   rw,relatime,sync,vers=4.0,rsize=1048576,wsize=1048576,namlen=255,hard,proto=tcp,timeo=50,retrans=2,sec=sys,clientaddr=192.168.231.137,local_lock=none,addr=192.168.224.101 (alterou neste run=False)"
2026-12-16T19:51:28.8733643Z }
2026-12-16T19:51:28.8793476Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br] => {
2026-12-16T19:51:28.8794138Z     "changed": false, 
2026-12-16T19:51:28.8794682Z     "msg": "Montagem processada: nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTISP/SIISF /SIIFX_SIISF nfs4   rw,relatime,sync,vers=4.0,rsize=1048576,wsize=1048576,namlen=255,hard,proto=tcp,timeo=50,retrans=2,sec=sys,clientaddr=192.168.241.249,local_lock=none,addr=192.168.224.101 (alterou neste run=False)"
2026-12-16T19:51:28.8795349Z }
2026-12-16T19:51:28.8832460Z Wednesday 16 December 2026  16:51:28 -0300 (0:00:00.067)       0:00:31.288 **** 
2026-12-16T19:51:28.9456830Z 
2026-12-16T19:51:28.9457524Z TASK [nfs : Parse JSON data] ***************************************************
2026-12-16T19:51:28.9457792Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-16T19:51:28.9521610Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-16T19:51:28.9579384Z Wednesday 16 December 2026  16:51:28 -0300 (0:00:00.074)       0:00:31.362 **** 
2026-12-16T19:51:29.0154603Z Wednesday 16 December 2026  16:51:29 -0300 (0:00:00.057)       0:00:31.420 **** 
2026-12-16T19:51:29.0810399Z 
2026-12-16T19:51:29.0810960Z TASK [nfs : Verificando as variaveis] ******************************************
2026-12-16T19:51:29.0812562Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br] => {
2026-12-16T19:51:29.0812777Z     "changed": false, 
2026-12-16T19:51:29.0812934Z     "msg": "All assertions passed"
2026-12-16T19:51:29.0813053Z }
2026-12-16T19:51:29.0877153Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br] => {
2026-12-16T19:51:29.0877335Z     "changed": false, 
2026-12-16T19:51:29.0877474Z     "msg": "All assertions passed"
2026-12-16T19:51:29.0877595Z }
2026-12-16T19:51:29.0911325Z Wednesday 16 December 2026  16:51:29 -0300 (0:00:00.075)       0:00:31.496 **** 
2026-12-16T19:51:29.3891648Z 
2026-12-16T19:51:29.3892206Z TASK [nfs : Validando conectividade TCP com servidor NFS] **********************
2026-12-16T19:51:29.3892407Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-16T19:51:29.3915425Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-16T19:51:29.3969506Z Wednesday 16 December 2026  16:51:29 -0300 (0:00:00.305)       0:00:31.801 **** 
2026-12-16T19:51:29.4600921Z 
2026-12-16T19:51:29.4601524Z TASK [nfs : Falhar quando endpoint NFS estiver indisponivel] *******************
2026-12-16T19:51:29.4602274Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br] => {
2026-12-16T19:51:29.4602422Z     "changed": false, 
2026-12-16T19:51:29.4602582Z     "msg": "All assertions passed"
2026-12-16T19:51:29.4602766Z }
2026-12-16T19:51:29.4695409Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br] => {
2026-12-16T19:51:29.4695610Z     "changed": false, 
2026-12-16T19:51:29.4695751Z     "msg": "All assertions passed"
2026-12-16T19:51:29.4695879Z }
2026-12-16T19:51:29.4730399Z Wednesday 16 December 2026  16:51:29 -0300 (0:00:00.076)       0:00:31.877 **** 
2026-12-16T19:51:33.2952053Z 
2026-12-16T19:51:33.2952612Z TASK [nfs : Montando volume remoto] ********************************************
2026-12-16T19:51:33.2952796Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-16T19:51:33.2991508Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-16T19:51:33.3030017Z Wednesday 16 December 2026  16:51:33 -0300 (0:00:03.830)       0:00:35.708 **** 
2026-12-16T19:51:33.3630876Z 
2026-12-16T19:51:33.3631433Z TASK [nfs : Falhar quando montagem NFS retornar erro] **************************
2026-12-16T19:51:33.3631636Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br] => {
2026-12-16T19:51:33.3631786Z     "changed": false, 
2026-12-16T19:51:33.3631929Z     "msg": "All assertions passed"
2026-12-16T19:51:33.3632048Z }
2026-12-16T19:51:33.3703650Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br] => {
2026-12-16T19:51:33.3703850Z     "changed": false, 
2026-12-16T19:51:33.3704008Z     "msg": "All assertions passed"
2026-12-16T19:51:33.3704178Z }
2026-12-16T19:51:33.3739497Z Wednesday 16 December 2026  16:51:33 -0300 (0:00:00.070)       0:00:35.779 **** 
2026-12-16T19:51:33.6719615Z 
2026-12-16T19:51:33.6720194Z TASK [nfs : Validando montagem aplicada no path] *******************************
2026-12-16T19:51:33.6720390Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-16T19:51:33.6881958Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-16T19:51:33.6920886Z Wednesday 16 December 2026  16:51:33 -0300 (0:00:00.318)       0:00:36.097 **** 
2026-12-16T19:51:33.9824337Z 
2026-12-16T19:51:33.9825366Z TASK [nfs : Coletar detalhes da montagem validada] *****************************
2026-12-16T19:51:33.9825661Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-16T19:51:33.9832207Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-16T19:51:33.9874848Z Wednesday 16 December 2026  16:51:33 -0300 (0:00:00.295)       0:00:36.392 **** 
2026-12-16T19:51:34.0508153Z 
2026-12-16T19:51:34.0509563Z TASK [nfs : Exibir montagem processada nesta execução] *************************
2026-12-16T19:51:34.0509935Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br] => {
2026-12-16T19:51:34.0510184Z     "changed": false, 
2026-12-16T19:51:34.0510681Z     "msg": "Montagem processada: nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIRJ/NPRD/B2B/SIIFX /SIIFX_B2B nfs4   rw,relatime,sync,vers=4.0,rsize=1048576,wsize=1048576,namlen=255,hard,proto=tcp,timeo=50,retrans=2,sec=sys,clientaddr=192.168.241.249,local_lock=none,addr=192.168.224.102 (alterou neste run=False)"
2026-12-16T19:51:34.0511787Z }
2026-12-16T19:51:34.0512716Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br] => {
2026-12-16T19:51:34.0512962Z     "changed": false, 
2026-12-16T19:51:34.0513459Z     "msg": "Montagem processada: nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIRJ/NPRD/B2B/SIIFX /SIIFX_B2B nfs4   rw,relatime,sync,vers=4.0,rsize=1048576,wsize=1048576,namlen=255,hard,proto=tcp,timeo=50,retrans=2,sec=sys,clientaddr=192.168.231.137,local_lock=none,addr=192.168.224.102 (alterou neste run=False)"
2026-12-16T19:51:34.0513894Z }
2026-12-16T19:51:34.0550007Z Wednesday 16 December 2026  16:51:34 -0300 (0:00:00.067)       0:00:36.460 **** 
2026-12-16T19:51:34.1159347Z 
2026-12-16T19:51:34.1159913Z TASK [nfs : Parse JSON data] ***************************************************
2026-12-16T19:51:34.1160110Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-16T19:51:34.1207600Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-16T19:51:34.1245664Z Wednesday 16 December 2026  16:51:34 -0300 (0:00:00.069)       0:00:36.529 **** 
2026-12-16T19:51:34.1750624Z Wednesday 16 December 2026  16:51:34 -0300 (0:00:00.050)       0:00:36.579 **** 
2026-12-16T19:51:34.2389206Z 
2026-12-16T19:51:34.2390237Z TASK [nfs : Verificando as variaveis] ******************************************
2026-12-16T19:51:34.2391485Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br] => {
2026-12-16T19:51:34.2391635Z     "changed": false, 
2026-12-16T19:51:34.2391779Z     "msg": "All assertions passed"
2026-12-16T19:51:34.2391899Z }
2026-12-16T19:51:34.2457183Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br] => {
2026-12-16T19:51:34.2457775Z     "changed": false, 
2026-12-16T19:51:34.2457957Z     "msg": "All assertions passed"
2026-12-16T19:51:34.2458437Z }
2026-12-16T19:51:34.2489183Z Wednesday 16 December 2026  16:51:34 -0300 (0:00:00.074)       0:00:36.653 **** 
2026-12-16T19:51:34.5580403Z 
2026-12-16T19:51:34.5580971Z TASK [nfs : Validando conectividade TCP com servidor NFS] **********************
2026-12-16T19:51:34.5581210Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-16T19:51:34.5613071Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-16T19:51:34.5652759Z Wednesday 16 December 2026  16:51:34 -0300 (0:00:00.316)       0:00:36.970 **** 
2026-12-16T19:51:34.6246538Z 
2026-12-16T19:51:34.6246901Z TASK [nfs : Falhar quando endpoint NFS estiver indisponivel] *******************
2026-12-16T19:51:34.6247084Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br] => {
2026-12-16T19:51:34.6247235Z     "changed": false, 
2026-12-16T19:51:34.6247374Z     "msg": "All assertions passed"
2026-12-16T19:51:34.6247492Z }
2026-12-16T19:51:34.6296841Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br] => {
2026-12-16T19:51:34.6297042Z     "changed": false, 
2026-12-16T19:51:34.6297181Z     "msg": "All assertions passed"
2026-12-16T19:51:34.6297323Z }
2026-12-16T19:51:34.6332550Z Wednesday 16 December 2026  16:51:34 -0300 (0:00:00.067)       0:00:37.038 **** 
2026-12-16T19:51:38.4740153Z 
2026-12-16T19:51:38.4741016Z TASK [nfs : Montando volume remoto] ********************************************
2026-12-16T19:51:38.4741319Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-16T19:51:38.9684951Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-16T19:51:38.9722532Z Wednesday 16 December 2026  16:51:38 -0300 (0:00:04.338)       0:00:41.377 **** 
2026-12-16T19:51:39.0405710Z 
2026-12-16T19:51:39.0406434Z TASK [nfs : Falhar quando montagem NFS retornar erro] **************************
2026-12-16T19:51:39.0406772Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br] => {
2026-12-16T19:51:39.0407022Z     "changed": false, 
2026-12-16T19:51:39.0407265Z     "msg": "All assertions passed"
2026-12-16T19:51:39.0407499Z }
2026-12-16T19:51:39.0646403Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br] => {
2026-12-16T19:51:39.0646615Z     "changed": false, 
2026-12-16T19:51:39.0646754Z     "msg": "All assertions passed"
2026-12-16T19:51:39.0646880Z }
2026-12-16T19:51:39.0684100Z Wednesday 16 December 2026  16:51:39 -0300 (0:00:00.096)       0:00:41.473 **** 
2026-12-16T19:51:39.3667332Z 
2026-12-16T19:51:39.3667916Z TASK [nfs : Validando montagem aplicada no path] *******************************
2026-12-16T19:51:39.3668111Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-16T19:51:39.4049094Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-16T19:51:39.4091301Z Wednesday 16 December 2026  16:51:39 -0300 (0:00:00.340)       0:00:41.814 **** 
2026-12-16T19:51:39.7016306Z 
2026-12-16T19:51:39.7016883Z TASK [nfs : Coletar detalhes da montagem validada] *****************************
2026-12-16T19:51:39.7017094Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-16T19:51:39.7057440Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-16T19:51:39.7097544Z Wednesday 16 December 2026  16:51:39 -0300 (0:00:00.300)       0:00:42.114 **** 
2026-12-16T19:51:39.7683149Z 
2026-12-16T19:51:39.7683915Z TASK [nfs : Exibir montagem processada nesta execução] *************************
2026-12-16T19:51:39.7684128Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br] => {
2026-12-16T19:51:39.7684758Z     "changed": false, 
2026-12-16T19:51:39.7685063Z     "msg": "Montagem processada: nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CETAD/SIGMS_ESTEIRA /SIIFX_SIGMS nfs4   rw,relatime,sync,vers=4.0,rsize=1048576,wsize=1048576,namlen=255,hard,proto=tcp,timeo=50,retrans=2,sec=sys,clientaddr=192.168.231.137,local_lock=none,addr=192.168.224.111 (alterou neste run=False)"
2026-12-16T19:51:39.7685454Z }
2026-12-16T19:51:39.7732744Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br] => {
2026-12-16T19:51:39.7732911Z     "changed": false, 
2026-12-16T19:51:39.7733206Z     "msg": "Montagem processada: nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CETAD/SIGMS_ESTEIRA /SIIFX_SIGMS nfs4   rw,relatime,sync,vers=4.0,rsize=1048576,wsize=1048576,namlen=255,hard,proto=tcp,timeo=50,retrans=2,sec=sys,clientaddr=192.168.241.249,local_lock=none,addr=192.168.224.111 (alterou neste run=False)"
2026-12-16T19:51:39.7733569Z }
2026-12-16T19:51:39.7792766Z Wednesday 16 December 2026  16:51:39 -0300 (0:00:00.069)       0:00:42.184 **** 
2026-12-16T19:51:40.3717642Z 
2026-12-16T19:51:40.3718196Z TASK [nfs : Exportar volumes NFS normalizados para o deploy Podman] ************
2026-12-16T19:51:40.3718402Z changed: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-16T19:51:40.3954875Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-16T19:51:40.4026052Z Wednesday 16 December 2026  16:51:40 -0300 (0:00:00.623)       0:00:42.807 **** 
2026-12-16T19:51:40.4598760Z Wednesday 16 December 2026  16:51:40 -0300 (0:00:00.057)       0:00:42.864 **** 
2026-12-16T19:51:51.4448456Z 
2026-12-16T19:51:51.4449237Z RUNNING HANDLER [nfs : Restart networker] **************************************
2026-12-16T19:51:51.4449456Z changed: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-16T19:51:55.6037301Z changed: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-16T19:51:55.6074944Z 
2026-12-16T19:51:55.6075888Z PLAY [jboss] *******************************************************************
2026-12-16T19:51:55.6105950Z 
2026-12-16T19:51:55.6106311Z PLAY [Copiando deployments adicionais] *****************************************
2026-12-16T19:51:55.6139751Z 
2026-12-16T19:51:55.6140086Z PLAY [Copiando modules adicionais] *********************************************
2026-12-16T19:51:55.6169709Z 
2026-12-16T19:51:55.6170099Z PLAY [jboss] *******************************************************************
2026-12-16T19:51:55.6209492Z 
2026-12-16T19:51:55.6209925Z PLAY [jboss] *******************************************************************
2026-12-16T19:51:55.6240518Z 
2026-12-16T19:51:55.6240845Z PLAY [jboss] *******************************************************************
2026-12-16T19:51:55.6276231Z 
2026-12-16T19:51:55.6276830Z PLAY [jboss] *******************************************************************
2026-12-16T19:51:55.6304348Z 
2026-12-16T19:51:55.6304667Z PLAY [jboss] *******************************************************************
2026-12-16T19:51:55.6331029Z 
2026-12-16T19:51:55.6331355Z PLAY [local] *******************************************************************
2026-12-16T19:51:55.6358303Z [WARNING]: Could not match supplied host pattern, ignoring: instance_restart
2026-12-16T19:51:55.6361118Z 
2026-12-16T19:51:55.6361295Z PLAY [instance_restart] ********************************************************
2026-12-16T19:51:55.6361484Z skipping: no hosts matched
2026-12-16T19:51:55.6364725Z [WARNING]: Could not match supplied host pattern, ignoring: machine_reboot
2026-12-16T19:51:55.6367339Z 
2026-12-16T19:51:55.6367519Z PLAY [machine_reboot] **********************************************************
2026-12-16T19:51:55.6367958Z skipping: no hosts matched
2026-12-16T19:51:55.6374619Z 
2026-12-16T19:51:55.6374796Z PLAY [local] *******************************************************************
2026-12-16T19:51:55.6402774Z [WARNING]: Could not match supplied host pattern, ignoring: instance_stop
2026-12-16T19:51:55.6405868Z 
2026-12-16T19:51:55.6406126Z PLAY [instance_stop] ***********************************************************
2026-12-16T19:51:55.6406574Z skipping: no hosts matched
2026-12-16T19:51:55.6409493Z 
2026-12-16T19:51:55.6409654Z PLAY [machine_reboot] **********************************************************
2026-12-16T19:51:55.6409814Z skipping: no hosts matched
2026-12-16T19:51:55.6415410Z 
2026-12-16T19:51:55.6415645Z PLAY [local] *******************************************************************
2026-12-16T19:51:55.6439843Z [WARNING]: Could not match supplied host pattern, ignoring: escopo_execucao
2026-12-16T19:51:55.6442844Z 
2026-12-16T19:51:55.6443013Z PLAY [Executar o Start do Sirot Connector no escopo definido] ******************
2026-12-16T19:51:55.6443233Z skipping: no hosts matched
2026-12-16T19:51:55.6449506Z 
2026-12-16T19:51:55.6450075Z PLAY [local] *******************************************************************
2026-12-16T19:51:55.6472470Z 
2026-12-16T19:51:55.6472752Z PLAY [Executar o Stop do Sirot Connector] **************************************
2026-12-16T19:51:55.6473045Z skipping: no hosts matched
2026-12-16T19:51:55.6483056Z 
2026-12-16T19:51:55.6483321Z PLAY [Configura TSM] ***********************************************************
2026-12-16T19:51:55.6510701Z 
2026-12-16T19:51:55.6511145Z PLAY [jboss] *******************************************************************
2026-12-16T19:51:55.6556624Z Wednesday 16 December 2026  16:51:55 -0300 (0:00:15.196)       0:00:58.060 **** 
2026-12-16T19:51:55.7162053Z 
2026-12-16T19:51:55.7162983Z TASK [Cria variável build_repository_name] *************************************
2026-12-16T19:51:55.7163291Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-16T19:51:55.7175969Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-16T19:51:55.7208889Z Wednesday 16 December 2026  16:51:55 -0300 (0:00:00.065)       0:00:58.125 **** 
2026-12-16T19:51:55.7840262Z 
2026-12-16T19:51:55.7841162Z TASK [Buscando diretorio de config] ********************************************
2026-12-16T19:51:55.7841392Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-16T19:51:55.7876096Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-16T19:51:55.7986587Z Wednesday 16 December 2026  16:51:55 -0300 (0:00:00.077)       0:00:58.203 **** 
2026-12-16T19:51:56.2588637Z 
2026-12-16T19:51:56.2589639Z TASK [Verifica se o arquivo {{ item }}/etc/hosts-{{ sistema_ambiente }} existe] ***
2026-12-16T19:51:56.2590015Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br] => (item=/opt/ads-agent/_work/r13921/a/_SIIFX-batch-config)
2026-12-16T19:51:56.2597680Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br] => (item=/opt/ads-agent/_work/r13921/a/_SIIFX-batch-config)
2026-12-16T19:51:56.6235171Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br] => (item=/opt/ads-agent/_work/r13921/a/_SIIFX-batch-config/so)
2026-12-16T19:51:56.6328647Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br] => (item=/opt/ads-agent/_work/r13921/a/_SIIFX-batch-config/so)
2026-12-16T19:51:56.6353895Z Wednesday 16 December 2026  16:51:56 -0300 (0:00:00.836)       0:00:59.040 **** 
2026-12-16T19:51:57.1014546Z 
2026-12-16T19:51:57.1015448Z TASK [Altera arquivo /etc/hosts] ***********************************************
2026-12-16T19:51:57.1018637Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br] => (item={u'item': u'/opt/ads-agent/_work/r13921/a/_SIIFX-batch-config', u'stat': {u'charset': u'us-ascii', u'uid': 1000, u'exists': True, u'attr_flags': u'', u'woth': False, u'device_type': 0, u'mtime': 1797450654.146022, u'block_size': 4096, u'inode': 88201750, u'isgid': False, u'size': 175, u'wgrp': False, u'executable': False, u'isuid': False, u'readable': True, u'isreg': True, u'version': u'326056011', u'pw_name': u'sadscp01', u'gid': 1000, u'ischr': False, u'wusr': True, u'writeable': True, u'mimetype': u'text/plain', u'blocks': 8, u'xoth': False, u'islnk': False, u'nlink': 1, u'issock': False, u'rgrp': True, u'gr_name': u'sadscp01', u'path': u'/opt/ads-agent/_work/r13921/a/_SIIFX-batch-config/etc/hosts-des', u'xusr': False, u'atime': 1797450654.147022, u'isdir': False, u'ctime': 1797450654.146022, u'isblk': False, u'checksum': u'b189d1cdee317ad9f292a99c63b64d9c07bc0b06', u'dev': 64771, u'roth': True, u'isfifo': False, u'mode': u'0644', u'xgrp': False, u'rusr': True, u'attributes': []}, u'ansible_loop_var': u'item', u'failed': False, u'invocation': {u'module_args': {u'follow': False, u'get_checksum': True, u'path': u'/opt/ads-agent/_work/r13921/a/_SIIFX-batch-config/etc/hosts-des', u'checksum_algorithm': u'sha1', u'get_md5': False, u'get_mime': True, u'get_attributes': True}}, u'changed': False})
2026-12-16T19:51:57.1064569Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br] => (item={u'item': u'/opt/ads-agent/_work/r13921/a/_SIIFX-batch-config', u'stat': {u'charset': u'us-ascii', u'uid': 1000, u'exists': True, u'attr_flags': u'', u'woth': False, u'device_type': 0, u'mtime': 1797450654.146022, u'block_size': 4096, u'inode': 88201750, u'isgid': False, u'size': 175, u'wgrp': False, u'executable': False, u'isuid': False, u'readable': True, u'isreg': True, u'version': u'326056011', u'pw_name': u'sadscp01', u'gid': 1000, u'ischr': False, u'wusr': True, u'writeable': True, u'mimetype': u'text/plain', u'blocks': 8, u'xoth': False, u'islnk': False, u'nlink': 1, u'issock': False, u'rgrp': True, u'gr_name': u'sadscp01', u'path': u'/opt/ads-agent/_work/r13921/a/_SIIFX-batch-config/etc/hosts-des', u'xusr': False, u'atime': 1797450654.147022, u'isdir': False, u'ctime': 1797450654.146022, u'isblk': False, u'checksum': u'b189d1cdee317ad9f292a99c63b64d9c07bc0b06', u'dev': 64771, u'roth': True, u'isfifo': False, u'mode': u'0644', u'xgrp': False, u'rusr': True, u'attributes': []}, u'ansible_loop_var': u'item', u'failed': False, u'invocation': {u'module_args': {u'follow': False, u'get_checksum': True, u'path': u'/opt/ads-agent/_work/r13921/a/_SIIFX-batch-config/etc/hosts-des', u'checksum_algorithm': u'sha1', u'get_md5': False, u'get_mime': True, u'get_attributes': True}}, u'changed': False})
2026-12-16T19:51:57.1184384Z 
2026-12-16T19:51:57.1185282Z PLAY [Configura Control-M] *****************************************************
2026-12-16T19:51:57.1239202Z Wednesday 16 December 2026  16:51:57 -0300 (0:00:00.488)       0:00:59.528 **** 
2026-12-16T19:51:58.8383539Z 
2026-12-16T19:51:58.8384452Z TASK [Gathering Facts] *********************************************************
2026-12-16T19:51:58.8384744Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-16T19:51:59.8842673Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-16T19:51:59.9120839Z Wednesday 16 December 2026  16:51:59 -0300 (0:00:02.787)       0:01:02.316 **** 
2026-12-16T19:52:00.2284636Z 
2026-12-16T19:52:00.2285490Z TASK [stat] ********************************************************************
2026-12-16T19:52:00.2285832Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-16T19:52:01.2116265Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-16T19:52:01.2288367Z Wednesday 16 December 2026  16:52:01 -0300 (0:00:01.316)       0:01:03.633 **** 
2026-12-16T19:52:01.2903154Z 
2026-12-16T19:52:01.2903912Z TASK [assert] ******************************************************************
2026-12-16T19:52:01.2904115Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br] => {
2026-12-16T19:52:01.2904715Z     "changed": false, 
2026-12-16T19:52:01.2904909Z     "msg": "All assertions passed"
2026-12-16T19:52:01.2905041Z }
2026-12-16T19:52:01.3113018Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br] => {
2026-12-16T19:52:01.3113262Z     "changed": false, 
2026-12-16T19:52:01.3113415Z     "msg": "All assertions passed"
2026-12-16T19:52:01.3113541Z }
2026-12-16T19:52:01.3287341Z Wednesday 16 December 2026  16:52:01 -0300 (0:00:00.099)       0:01:03.733 **** 
2026-12-16T19:52:01.4039515Z 
2026-12-16T19:52:01.4040228Z TASK [control_m : Cria variável ansible] ***************************************
2026-12-16T19:52:01.4040536Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-16T19:52:01.4253073Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-16T19:52:01.4432678Z Wednesday 16 December 2026  16:52:01 -0300 (0:00:00.114)       0:01:03.848 **** 
2026-12-16T19:52:02.2320494Z 
2026-12-16T19:52:02.2321073Z TASK [control_m : Copiando arquivo de certificado] *****************************
2026-12-16T19:52:02.2321853Z changed: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-16T19:52:02.2804352Z changed: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-16T19:52:02.2982304Z Wednesday 16 December 2026  16:52:02 -0300 (0:00:00.854)       0:01:04.703 **** 
2026-12-16T19:52:02.6074593Z 
2026-12-16T19:52:02.6075435Z TASK [control_m : Executando add-user.sh] **************************************
2026-12-16T19:52:02.6075639Z changed: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-16T19:52:02.6182065Z changed: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-16T19:52:02.6356754Z Wednesday 16 December 2026  16:52:02 -0300 (0:00:00.337)       0:01:05.040 **** 
2026-12-16T19:52:03.1379550Z 
2026-12-16T19:52:03.1380329Z TASK [control_m : Removendo add-user.sh] ***************************************
2026-12-16T19:52:03.1380525Z changed: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-16T19:52:03.1384658Z changed: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-16T19:52:03.1580654Z Wednesday 16 December 2026  16:52:03 -0300 (0:00:00.522)       0:01:05.562 **** 
2026-12-16T19:52:03.4862006Z 
2026-12-16T19:52:03.4862931Z TASK [control_m : Criacao diretorio /producao/carga] ***************************
2026-12-16T19:52:03.4863593Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-16T19:52:03.4948316Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-16T19:52:03.5129589Z Wednesday 16 December 2026  16:52:03 -0300 (0:00:00.354)       0:01:05.917 **** 
2026-12-16T19:52:03.8189936Z 
2026-12-16T19:52:03.8190509Z TASK [control_m : Criacao diretorio /producao/suporte] *************************
2026-12-16T19:52:03.8190816Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-16T19:52:03.8482629Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-16T19:52:03.8660396Z Wednesday 16 December 2026  16:52:03 -0300 (0:00:00.353)       0:01:06.270 **** 
2026-12-16T19:52:04.5493760Z 
2026-12-16T19:52:04.5494410Z TASK [control_m : Garante bash_profile] ****************************************
2026-12-16T19:52:04.5494671Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-16T19:52:04.5852763Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-16T19:52:04.6028064Z Wednesday 16 December 2026  16:52:04 -0300 (0:00:00.736)       0:01:07.007 **** 
2026-12-16T19:52:04.9082328Z 
2026-12-16T19:52:04.9083089Z TASK [control_m : Cria Diretório de Scripts] ***********************************
2026-12-16T19:52:04.9083283Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-16T19:52:04.9214915Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-16T19:52:04.9389195Z Wednesday 16 December 2026  16:52:04 -0300 (0:00:00.336)       0:01:07.343 **** 
2026-12-16T19:53:54.9900265Z 
2026-12-16T19:53:54.9902447Z TASK [control_m : Copia Scripts] ***********************************************
2026-12-16T19:53:54.9902711Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-16T19:54:07.5850950Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-16T19:54:07.6046963Z Wednesday 16 December 2026  16:54:07 -0300 (0:02:02.665)       0:03:10.009 **** 
2026-12-16T19:54:07.9294287Z 
2026-12-16T19:54:07.9294844Z TASK [control_m : Verifica se o arquivo /producao//configuration/custom.sh existe] ***
2026-12-16T19:54:07.9295057Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-16T19:54:07.9520499Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-16T19:54:07.9700775Z Wednesday 16 December 2026  16:54:07 -0300 (0:00:00.365)       0:03:10.374 **** 
2026-12-16T19:54:08.2797976Z 
2026-12-16T19:54:08.2798550Z TASK [control_m : Executa shell customizada] ***********************************
2026-12-16T19:54:08.2798734Z changed: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-16T19:54:08.2802537Z changed: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-16T19:54:08.2991783Z Wednesday 16 December 2026  16:54:08 -0300 (0:00:00.328)       0:03:10.703 **** 
2026-12-16T19:54:09.1537048Z 
2026-12-16T19:54:09.1537975Z TASK [control_m : Configuração Control-M] **************************************
2026-12-16T19:54:09.1538172Z changed: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-16T19:54:09.1560669Z changed: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-16T19:54:09.1785031Z Wednesday 16 December 2026  16:54:09 -0300 (0:00:00.879)       0:03:11.583 **** 
2026-12-16T19:54:15.7300560Z 
2026-12-16T19:54:15.7301546Z TASK [control_m : Restart ControlM] ********************************************
2026-12-16T19:54:15.7301772Z changed: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-16T19:54:15.8122290Z changed: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-16T19:54:15.8159173Z 
2026-12-16T19:54:15.8159456Z PLAY [jboss] *******************************************************************
2026-12-16T19:54:15.8200555Z 
2026-12-16T19:54:15.8200874Z PLAY [jboss] *******************************************************************
2026-12-16T19:54:15.8247685Z 
2026-12-16T19:54:15.8247933Z PLAY [jboss] *******************************************************************
2026-12-16T19:54:15.8290500Z 
2026-12-16T19:54:15.8290848Z PLAY [jboss] *******************************************************************
2026-12-16T19:54:15.8332792Z 
2026-12-16T19:54:15.8333387Z PLAY [jboss] *******************************************************************
2026-12-16T19:54:15.8358372Z 
2026-12-16T19:54:15.8358605Z PLAY [jboss] *******************************************************************
2026-12-16T19:54:15.8390608Z 
2026-12-16T19:54:15.8390829Z PLAY [localhost] ***************************************************************
2026-12-16T19:54:15.8418469Z 
2026-12-16T19:54:15.8418710Z PLAY [jboss] *******************************************************************
2026-12-16T19:54:15.8482797Z 
2026-12-16T19:54:15.8483362Z PLAY [jboss] *******************************************************************
2026-12-16T19:54:15.8522526Z 
2026-12-16T19:54:15.8523094Z PLAY [jboss] *******************************************************************
2026-12-16T19:54:15.8581892Z 
2026-12-16T19:54:15.8583042Z PLAY [jboss] *******************************************************************
2026-12-16T19:54:15.8641963Z 
2026-12-16T19:54:15.8643062Z PLAY RECAP *********************************************************************
2026-12-16T19:54:15.8643722Z caddeapllx1214.agil.nprd.caixa.gov.br : ok=80   changed=12   unreachable=0    failed=0    skipped=12   rescued=0    ignored=0   
2026-12-16T19:54:15.8644563Z caddeapllx2798.agil.nprd.caixa.gov.br : ok=80   changed=11   unreachable=0    failed=0    skipped=12   rescued=0    ignored=0   
2026-12-16T19:54:15.8644932Z 
2026-12-16T19:54:15.8645687Z Wednesday 16 December 2026  16:54:15 -0300 (0:00:06.685)       0:03:18.269 **** 
2026-12-16T19:54:15.8645900Z =============================================================================== 
2026-12-16T19:54:15.8646156Z control_m : Copia Scripts --------------------------------------------- 122.67s
2026-12-16T19:54:15.8650838Z nfs : Restart networker ------------------------------------------------ 15.20s
2026-12-16T19:54:15.8651322Z nfs : execute montagem script ------------------------------------------- 8.77s
2026-12-16T19:54:15.8652434Z control_m : Restart ControlM -------------------------------------------- 6.69s
2026-12-16T19:54:15.8652830Z nfs : Montando volume remoto -------------------------------------------- 4.34s
2026-12-16T19:54:15.8653227Z nfs : Montando volume remoto -------------------------------------------- 4.30s
2026-12-16T19:54:15.8653637Z nfs : Instalando o NFS Client ------------------------------------------- 4.17s
2026-12-16T19:54:15.8657152Z nfs : Montando volume remoto -------------------------------------------- 3.86s
2026-12-16T19:54:15.8657526Z nfs : Montando volume remoto -------------------------------------------- 3.83s
2026-12-16T19:54:15.8657813Z Gathering Facts --------------------------------------------------------- 2.79s
2026-12-16T19:54:15.8658063Z stat -------------------------------------------------------------------- 1.32s
2026-12-16T19:54:15.8658356Z nfs : Validando montagem aplicada no path ------------------------------- 1.31s
2026-12-16T19:54:15.8658616Z nfs : Networker | Ensure networker started ------------------------------ 1.05s
2026-12-16T19:54:15.8659130Z control_m : Configuração Control-M -------------------------------------- 0.88s
2026-12-16T19:54:15.8659379Z control_m : Copiando arquivo de certificado ----------------------------- 0.85s
2026-12-16T19:54:15.8659641Z Verifica se o arquivo {{ item }}/etc/hosts-{{ sistema_ambiente }} existe --- 0.84s
2026-12-16T19:54:15.8659892Z control_m : Garante bash_profile ---------------------------------------- 0.74s
2026-12-16T19:54:15.8660138Z Verifica se o arquivo nfs_config.json existe ---------------------------- 0.63s
2026-12-16T19:54:15.8660389Z nfs : Exportar volumes NFS normalizados para o deploy Podman ------------ 0.62s
2026-12-16T19:54:15.8660633Z nfs : Coletar variáveis de ambiente ------------------------------------- 0.60s
2026-12-16T19:54:15.8660810Z Playbook run took 0 days, 0 hours, 3 minutes, 18 seconds
2026-12-16T19:54:15.9468075Z ##[section]Finishing: Configura Control-M


Informamos a abertura do seguinte Incidente em Produção:
 
INC00303787 - SIIFX - Falha de Consulta e Cadastramento no Módulo Contábil
 
Importante!
Cleber Pinto Coimbra
Informamos a abertura do seguinte Incidente em Produção:   INC00303787 - SIIFX - Falha de Consulta e Cadastramento no Módulo Contábil
Vania da Silva Rodrigues, Wenderson Lennon de Oliveira Pereira
Boa tarde!
Assunto: Parametrização Contábil
Precisamos da mobilização dos times de DES e PRD para testes monitorados para análise e solução da ocorrência.
Registramos urgência na solução em razão da nova Lei para cobrança de IR em LCI e LCA, além das transações de Caixinhas.
 
15:37 Reunião iniciada

 
REQ000147450022 - SIIFX - API
REQ000147450071 - SIIFX-caixinhas-api-aplicacao
 
REQ000147431836 - SIIFX- BATCH
 
REQ000147450022 - SIIFX - API
REQ000147450071 - SIIFX-caixinhas-api-aplicacao
 
REQ000147431836 - SIIFX- BATCH
 
REQ000147431836 - SIIFX- BATCH



 bamoas por parte vou primeiro mecher em BATCH
