<img width="1835" height="909" alt="image" src="https://github.com/user-attachments/assets/f543399e-3282-48b9-b4f3-8a0c04524627" />


essa deu problema no terraform apply

porem agora tem alguem rodando outre a epssou desse step

2026-12-21T18:56:48.4887100Z ##[section]Starting: Terraform apply
2026-12-21T18:56:48.4891220Z ==============================================================================
2026-12-21T18:56:48.4891323Z Task         : Bash
2026-12-21T18:56:48.4891376Z Description  : Run a Bash script on macOS, Linux, or Windows
2026-12-21T18:56:48.4891463Z Version      : 3.227.0
2026-12-21T18:56:48.4891516Z Author       : Microsoft Corporation
2026-12-21T18:56:48.4891587Z Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/utility/bash
2026-12-21T18:56:48.4891677Z ==============================================================================
2026-12-21T18:56:49.4508911Z Generating script.
2026-12-21T18:56:49.4522714Z ========================== Starting Command Output ===========================
2026-12-21T18:56:49.4584373Z [command]/bin/bash /opt/ads-agent/_work/_temp/ddad557d-2dd3-4745-8fb5-1d04499f092e.sh
2026-12-21T18:56:51.8913609Z data.vsphere_datacenter.dc: Reading...
2026-12-21T18:56:51.8913954Z data.vsphere_folder.folder: Reading...
2026-12-21T18:56:51.8914210Z data.vsphere_tag_category.addr: Reading...
2026-12-21T18:56:51.8960160Z data.vsphere_folder.folder: Read complete after 0s [id=group-v22]
2026-12-21T18:56:52.3256142Z data.vsphere_tag_category.addr: Read complete after 0s [id=urn:vmomi:InventoryServiceCategory:40fbf91f-3227-40d6-9785-a481d122536e:GLOBAL]
2026-12-21T18:56:52.3271874Z data.external.consulta_tag: Reading...
2026-12-21T18:56:52.3417906Z data.vsphere_datacenter.dc: Read complete after 0s [id=datacenter-21]
2026-12-21T18:56:52.5755445Z data.vsphere_virtual_machine.template: Reading...
2026-12-21T18:56:52.5787273Z data.vsphere_network.network_bck: Reading...
2026-12-21T18:56:52.5787452Z data.vsphere_compute_cluster.cluster: Reading...
2026-12-21T18:56:52.5795035Z data.vsphere_network.network_bck_1: Reading...
2026-12-21T18:56:52.5797079Z data.vsphere_resource_pool.pool: Reading...
2026-12-21T18:56:52.5801696Z data.vsphere_datastore.datastore: Reading...
2026-12-21T18:56:52.5808559Z data.vsphere_network.network: Reading...
2026-12-21T18:56:52.6159323Z data.vsphere_network.network_bck: Read complete after 0s [id=dvportgroup-72342]
2026-12-21T18:56:52.6211208Z data.vsphere_network.network_bck_1: Read complete after 0s [id=dvportgroup-1065714]
2026-12-21T18:56:52.6271058Z data.vsphere_network.network: Read complete after 0s [id=dvportgroup-68733]
2026-12-21T18:56:52.6274121Z data.vsphere_resource_pool.pool: Read complete after 0s [id=resgroup-1062077]
2026-12-21T18:56:52.6426803Z data.vsphere_compute_cluster.cluster: Read complete after 0s [id=domain-c710514]
2026-12-21T18:56:52.6445667Z data.vsphere_datastore.datastore: Read complete after 0s [id=datastore-829894]
2026-12-21T18:56:53.8889269Z data.vsphere_virtual_machine.template: Read complete after 1s [id=4202f270-438c-5d44-fda3-2b645283b5a7]
2026-12-21T18:56:57.7741164Z data.external.consulta_tag: Read complete after 6s [id=-]
2026-12-21T18:56:57.7854953Z vsphere_virtual_machine.vm["caddeapllx1214.agil.nprd.caixa.gov.br"]: Refreshing state... [id=42022f0b-f957-57e0-a5b5-6cfbdc0bfea3]
2026-12-21T18:56:57.7856259Z vsphere_virtual_machine.vm["caddeapllx2798.agil.nprd.caixa.gov.br"]: Refreshing state... [id=4202eaf7-f06f-277a-20bb-630905519ba9]
2026-12-21T18:56:57.9630227Z 
2026-12-21T18:56:57.9630890Z Changes to Outputs:
2026-12-21T18:56:57.9631041Z   ~ log_consulta_tag = <<-EOT
2026-12-21T18:56:57.9631212Z         Response: <Response [201]>
2026-12-21T18:56:57.9631634Z         Autenticação realizada com sucesso v-center
2026-12-21T18:56:57.9631794Z         Response: <Response [200]>
2026-12-21T18:56:57.9632038Z       -  Headers:  {'vmware-api-session-id': '2b8691658baaec529609cdd34c961cd3'}
2026-12-21T18:56:57.9632320Z       +  Headers:  {'vmware-api-session-id': '178bbab72cf29561c8ff388fa5814a49'}
2026-12-21T18:56:57.9632502Z         Url Vcenter: 10.122.144.195
2026-12-21T18:56:57.9632654Z         Total de Categorias encontradas: 496
2026-12-21T18:56:57.9632813Z         Total de itens verificados: 496
2026-12-21T18:56:57.9633012Z         Sistema não encontrada na categoria ADDR
2026-12-21T18:56:57.9633741Z     EOT
2026-12-21T18:56:57.9633797Z 
2026-12-21T18:56:57.9633966Z You can apply this plan to save these new output values to the Terraform
2026-12-21T18:56:57.9634145Z state, without changing any real infrastructure.
2026-12-21T18:56:57.9634217Z 
2026-12-21T18:56:57.9637420Z ─────────────────────────────────────────────────────────────────────────────
2026-12-21T18:56:57.9637524Z 
2026-12-21T18:56:57.9637675Z Saved the plan to: tfplan.binary
2026-12-21T18:56:57.9637740Z 
2026-12-21T18:56:57.9637890Z To perform exactly these actions, run the following command to apply:
2026-12-21T18:56:57.9638063Z     terraform apply "tfplan.binary"
2026-12-21T18:57:00.9298287Z data.vsphere_tag_category.addr: Reading...
2026-12-21T18:57:00.9298562Z data.vsphere_datacenter.dc: Reading...
2026-12-21T18:57:00.9298726Z data.vsphere_folder.folder: Reading...
2026-12-21T18:57:00.9555191Z data.vsphere_folder.folder: Read complete after 0s [id=group-v22]
2026-12-21T18:57:01.3965192Z data.vsphere_datacenter.dc: Read complete after 0s [id=datacenter-21]
2026-12-21T18:57:01.4175646Z data.vsphere_tag_category.addr: Read complete after 0s [id=urn:vmomi:InventoryServiceCategory:40fbf91f-3227-40d6-9785-a481d122536e:GLOBAL]
2026-12-21T18:57:01.4192826Z data.external.consulta_tag: Reading...
2026-12-21T18:57:01.6283736Z data.vsphere_network.network_bck_1: Reading...
2026-12-21T18:57:01.6299940Z data.vsphere_resource_pool.pool: Reading...
2026-12-21T18:57:01.6315569Z data.vsphere_datastore.datastore: Reading...
2026-12-21T18:57:01.6315985Z data.vsphere_compute_cluster.cluster: Reading...
2026-12-21T18:57:01.6316472Z data.vsphere_network.network: Reading...
2026-12-21T18:57:01.6323863Z data.vsphere_network.network_bck: Reading...
2026-12-21T18:57:01.6345284Z data.vsphere_virtual_machine.template: Reading...
2026-12-21T18:57:01.6588976Z data.vsphere_network.network_bck_1: Read complete after 0s [id=dvportgroup-1065714]
2026-12-21T18:57:01.6711411Z data.vsphere_resource_pool.pool: Read complete after 0s [id=resgroup-1062077]
2026-12-21T18:57:01.6902901Z data.vsphere_network.network_bck: Read complete after 0s [id=dvportgroup-72342]
2026-12-21T18:57:01.6903899Z data.vsphere_network.network: Read complete after 0s [id=dvportgroup-68733]
2026-12-21T18:57:01.7073394Z data.vsphere_compute_cluster.cluster: Read complete after 0s [id=domain-c710514]
2026-12-21T18:57:01.7236881Z data.vsphere_datastore.datastore: Read complete after 0s [id=datastore-829894]
2026-12-21T18:57:03.3250295Z data.vsphere_virtual_machine.template: Read complete after 1s [id=4202f270-438c-5d44-fda3-2b645283b5a7]
2026-12-21T18:57:07.1734739Z data.external.consulta_tag: Read complete after 6s [id=-]
2026-12-21T18:57:07.1844643Z vsphere_virtual_machine.vm["caddeapllx2798.agil.nprd.caixa.gov.br"]: Refreshing state... [id=4202eaf7-f06f-277a-20bb-630905519ba9]
2026-12-21T18:57:07.1845314Z vsphere_virtual_machine.vm["caddeapllx1214.agil.nprd.caixa.gov.br"]: Refreshing state... [id=42022f0b-f957-57e0-a5b5-6cfbdc0bfea3]
2026-12-21T18:57:07.3404617Z 
2026-12-21T18:57:07.3405310Z Changes to Outputs:
2026-12-21T18:57:07.3405477Z   ~ log_consulta_tag = <<-EOT
2026-12-21T18:57:07.3405620Z         Response: <Response [201]>
2026-12-21T18:57:07.3406061Z         Autenticação realizada com sucesso v-center
2026-12-21T18:57:07.3406219Z         Response: <Response [200]>
2026-12-21T18:57:07.3406461Z       -  Headers:  {'vmware-api-session-id': '2b8691658baaec529609cdd34c961cd3'}
2026-12-21T18:57:07.3406747Z       +  Headers:  {'vmware-api-session-id': '09a2803ea2a52dd03dcdc5ed52997325'}
2026-12-21T18:57:07.3406913Z         Url Vcenter: 10.122.144.195
2026-12-21T18:57:07.3407063Z         Total de Categorias encontradas: 496
2026-12-21T18:57:07.3407286Z         Total de itens verificados: 496
2026-12-21T18:57:07.3407571Z         Sistema não encontrada na categoria ADDR
2026-12-21T18:57:07.3407751Z     EOT
2026-12-21T18:57:07.3407814Z 
2026-12-21T18:57:07.3408002Z You can apply this plan to save these new output values to the Terraform
2026-12-21T18:57:07.3408194Z state, without changing any real infrastructure.
2026-12-21T18:57:07.7332407Z 
2026-12-21T18:57:07.7334924Z Apply complete! Resources: 0 added, 0 changed, 0 destroyed.
2026-12-21T18:57:07.7335203Z 
2026-12-21T18:57:07.7335399Z Outputs:
2026-12-21T18:57:07.7335485Z 
2026-12-21T18:57:07.7335664Z log_consulta_tag = <<EOT
2026-12-21T18:57:07.7335856Z Response: <Response [201]>
2026-12-21T18:57:07.7336423Z Autenticação realizada com sucesso v-center
2026-12-21T18:57:07.7336647Z Response: <Response [200]>
2026-12-21T18:57:07.7336899Z  Headers:  {'vmware-api-session-id': '09a2803ea2a52dd03dcdc5ed52997325'}
2026-12-21T18:57:07.7337075Z Url Vcenter: 10.122.144.195
2026-12-21T18:57:07.7337226Z Total de Categorias encontradas: 496
2026-12-21T18:57:07.7337376Z Total de itens verificados: 496
2026-12-21T18:57:07.7337573Z Sistema não encontrada na categoria ADDR
2026-12-21T18:57:07.7337701Z EOT
2026-12-21T18:57:07.7447627Z ##[section]Finishing: Terraform apply


mais quebrou novamente



2026-12-21T18:57:57.1977947Z ##[section]Starting: Configura Control-M
2026-12-21T18:57:57.1982044Z ==============================================================================
2026-12-21T18:57:57.1982135Z Task         : Bash
2026-12-21T18:57:57.1982198Z Description  : Run a Bash script on macOS, Linux, or Windows
2026-12-21T18:57:57.1982271Z Version      : 3.227.0
2026-12-21T18:57:57.1982334Z Author       : Microsoft Corporation
2026-12-21T18:57:57.1982391Z Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/utility/bash
2026-12-21T18:57:57.1982486Z ==============================================================================
2026-12-21T18:57:58.0432997Z Generating script.
2026-12-21T18:57:58.0448442Z ========================== Starting Command Output ===========================
2026-12-21T18:57:58.0455080Z [command]/bin/bash /opt/ads-agent/_work/_temp/cb8b19c8-5d7e-486b-96ce-098e22c75b02.sh
2026-12-21T18:58:00.5850622Z 
2026-12-21T18:58:00.5851325Z PLAY [local] *******************************************************************
2026-12-21T18:58:00.6471869Z 
2026-12-21T18:58:00.6472350Z PLAY [Configurando o DNS] ******************************************************
2026-12-21T18:58:00.8469884Z 
2026-12-21T18:58:00.8470608Z PLAY [local] *******************************************************************
2026-12-21T18:58:00.8506591Z 
2026-12-21T18:58:00.8507081Z PLAY [Verificando serviços] ****************************************************
2026-12-21T18:58:00.8607931Z 
2026-12-21T18:58:00.8608436Z PLAY [Configuração LDAP] *******************************************************
2026-12-21T18:58:00.8644937Z [WARNING]: Found variable using reserved name: when
2026-12-21T18:58:00.8662799Z 
2026-12-21T18:58:00.8663269Z PLAY [jboss] *******************************************************************
2026-12-21T18:58:00.8746666Z 
2026-12-21T18:58:00.8746911Z PLAY [Stack Jboss] *************************************************************
2026-12-21T18:58:00.8775031Z 
2026-12-21T18:58:00.8775263Z PLAY [jboss] *******************************************************************
2026-12-21T18:58:00.8831128Z 
2026-12-21T18:58:00.8831515Z PLAY [jboss] *******************************************************************
2026-12-21T18:58:00.9134477Z Monday 21 December 2026  15:58:00 -0300 (0:00:00.389)       0:00:00.389 ******* 
2026-12-21T18:58:01.5268417Z 
2026-12-21T18:58:01.5269129Z TASK [Verifica se o arquivo nfs_config.json existe] ****************************
2026-12-21T18:58:01.5269325Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-21T18:58:01.5277416Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-21T18:58:01.5338138Z Monday 21 December 2026  15:58:01 -0300 (0:00:00.620)       0:00:01.009 ******* 
2026-12-21T18:58:02.1536672Z 
2026-12-21T18:58:02.1537433Z TASK [nfs : Remover arquivo exportado de volumes NFS stale] ********************
2026-12-21T18:58:02.1537649Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-21T18:58:02.1538786Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-21T18:58:02.1576376Z Monday 21 December 2026  15:58:02 -0300 (0:00:00.623)       0:00:01.633 ******* 
2026-12-21T18:58:02.2176750Z included: /opt/ads-agent/_work/r13921/a/esteira-jboss-vm-v2/roles/nfs/tasks/get_nfs.yml for caddeapllx1214.agil.nprd.caixa.gov.br, caddeapllx2798.agil.nprd.caixa.gov.br
2026-12-21T18:58:02.2245965Z Monday 21 December 2026  15:58:02 -0300 (0:00:00.066)       0:00:01.700 ******* 
2026-12-21T18:58:02.2862183Z 
2026-12-21T18:58:02.2863842Z TASK [nfs : Criar variáveis] ***************************************************
2026-12-21T18:58:02.2864700Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-21T18:58:02.2908973Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-21T18:58:02.2966461Z Monday 21 December 2026  15:58:02 -0300 (0:00:00.072)       0:00:01.772 ******* 
2026-12-21T18:58:02.8760892Z 
2026-12-21T18:58:02.8761873Z TASK [nfs : Coletar variáveis de ambiente] *************************************
2026-12-21T18:58:02.8763865Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-21T18:58:03.1179608Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-21T18:58:03.1220407Z Monday 21 December 2026  15:58:03 -0300 (0:00:00.825)       0:00:02.597 ******* 
2026-12-21T18:58:03.1715757Z Monday 21 December 2026  15:58:03 -0300 (0:00:00.049)       0:00:02.647 ******* 
2026-12-21T18:58:03.2314428Z 
2026-12-21T18:58:03.2315325Z TASK [nfs : Criar variáveis] ***************************************************
2026-12-21T18:58:03.2315530Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-21T18:58:03.2375473Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-21T18:58:03.2432476Z Monday 21 December 2026  15:58:03 -0300 (0:00:00.071)       0:00:02.718 ******* 
2026-12-21T18:58:04.2061385Z 
2026-12-21T18:58:04.2062111Z TASK [nfs : execute montagem script] *******************************************
2026-12-21T18:58:04.2072710Z fatal: [caddeapllx1214.agil.nprd.caixa.gov.br]: FAILED! => {"changed": true, "cmd": ["python", "/opt/ads-agent/_work/r13921/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py", "montagem"], "delta": "0:00:00.482730", "end": "2026-12-21 15:58:04.183265", "msg": "non-zero return code", "rc": 1, "start": "2026-12-21 15:58:03.700535", "stderr": "Traceback (most recent call last):\n  File \"/opt/ads-agent/_work/r13921/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 665, in <module>\n    mount(nfs_endpoints,nfs_mount_points)\n  File \"/opt/ads-agent/_work/r13921/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 528, in mount\n    configuracao_nfs, nfs_id = getConfiguracao(zona, endpoint)\n  File \"/opt/ads-agent/_work/r13921/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 584, in getConfiguracao\n    nfs_export_id = getExportId(zone,path)\n  File \"/opt/ads-agent/_work/r13921/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 581, in getExportId\n    return api_response_id.exports[0].id\nUnboundLocalError: local variable 'api_response_id' referenced before assignment", "stderr_lines": ["Traceback (most recent call last):", "  File \"/opt/ads-agent/_work/r13921/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 665, in <module>", "    mount(nfs_endpoints,nfs_mount_points)", "  File \"/opt/ads-agent/_work/r13921/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 528, in mount", "    configuracao_nfs, nfs_id = getConfiguracao(zona, endpoint)", "  File \"/opt/ads-agent/_work/r13921/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 584, in getConfiguracao", "    nfs_export_id = getExportId(zone,path)", "  File \"/opt/ads-agent/_work/r13921/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 581, in getExportId", "    return api_response_id.exports[0].id", "UnboundLocalError: local variable 'api_response_id' referenced before assignment"], "stdout": "[{u'NFS_MOUNT_POINT_ISILON': u'/SIIFX', u'NFS_ENDPOINT_ISILON': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH'}, {u'NFS_MOUNT_POINT_ISILON_3': u'/SIIFX_SIISF', u'NFS_ENDPOINT_ISILON_3': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTISP/SIISF'}, {u'NFS_MOUNT_POINT_ISILON_2': u'/SIIFX_B2B', u'NFS_ENDPOINT_ISILON_2': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIRJ/NPRD/B2B/SIIFX'}, {u'NFS_ENDPOINT_ISILON_4': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CETAD/SIGMS_ESTEIRA', u'NFS_MOUNT_POINT_ISILON_4': u'/SIIFX_SIGMS'}]\nNome                                Endpoint                            Mountpoint                          Tipo                                Ip                                  Ambiente                           \n------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------\nnfsctcnprd.ctc.caixa                /ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH /SIIFX                              ISILON                              nfsctcnprd.ctc.caixa                des                                \nException when callin ProtocolsApi->list_nfs_exports: (401)\nReason: Unauthorized\nHTTP response headers: HTTPHeaderDict({'Date': 'Mon, 21 Dec 2026 18:58:04 GMT', 'X-Frame-Options': 'sameorigin', 'Content-Type': 'application/json', 'Content-Length': '49', 'Server': 'Apache'})\nHTTP response body: {\"message\":\"Username or password is incorrect.\"}", "stdout_lines": ["[{u'NFS_MOUNT_POINT_ISILON': u'/SIIFX', u'NFS_ENDPOINT_ISILON': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH'}, {u'NFS_MOUNT_POINT_ISILON_3': u'/SIIFX_SIISF', u'NFS_ENDPOINT_ISILON_3': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTISP/SIISF'}, {u'NFS_MOUNT_POINT_ISILON_2': u'/SIIFX_B2B', u'NFS_ENDPOINT_ISILON_2': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIRJ/NPRD/B2B/SIIFX'}, {u'NFS_ENDPOINT_ISILON_4': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CETAD/SIGMS_ESTEIRA', u'NFS_MOUNT_POINT_ISILON_4': u'/SIIFX_SIGMS'}]", "Nome                                Endpoint                            Mountpoint                          Tipo                                Ip                                  Ambiente                           ", "------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------", "nfsctcnprd.ctc.caixa                /ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH /SIIFX                              ISILON                              nfsctcnprd.ctc.caixa                des                                ", "Exception when callin ProtocolsApi->list_nfs_exports: (401)", "Reason: Unauthorized", "HTTP response headers: HTTPHeaderDict({'Date': 'Mon, 21 Dec 2026 18:58:04 GMT', 'X-Frame-Options': 'sameorigin', 'Content-Type': 'application/json', 'Content-Length': '49', 'Server': 'Apache'})", "HTTP response body: {\"message\":\"Username or password is incorrect.\"}"]}
2026-12-21T18:58:04.2085617Z fatal: [caddeapllx2798.agil.nprd.caixa.gov.br]: FAILED! => {"changed": true, "cmd": ["python", "/opt/ads-agent/_work/r13921/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py", "montagem"], "delta": "0:00:00.472485", "end": "2026-12-21 15:58:04.183791", "msg": "non-zero return code", "rc": 1, "start": "2026-12-21 15:58:03.711306", "stderr": "Traceback (most recent call last):\n  File \"/opt/ads-agent/_work/r13921/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 665, in <module>\n    mount(nfs_endpoints,nfs_mount_points)\n  File \"/opt/ads-agent/_work/r13921/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 528, in mount\n    configuracao_nfs, nfs_id = getConfiguracao(zona, endpoint)\n  File \"/opt/ads-agent/_work/r13921/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 584, in getConfiguracao\n    nfs_export_id = getExportId(zone,path)\n  File \"/opt/ads-agent/_work/r13921/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 581, in getExportId\n    return api_response_id.exports[0].id\nUnboundLocalError: local variable 'api_response_id' referenced before assignment", "stderr_lines": ["Traceback (most recent call last):", "  File \"/opt/ads-agent/_work/r13921/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 665, in <module>", "    mount(nfs_endpoints,nfs_mount_points)", "  File \"/opt/ads-agent/_work/r13921/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 528, in mount", "    configuracao_nfs, nfs_id = getConfiguracao(zona, endpoint)", "  File \"/opt/ads-agent/_work/r13921/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 584, in getConfiguracao", "    nfs_export_id = getExportId(zone,path)", "  File \"/opt/ads-agent/_work/r13921/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 581, in getExportId", "    return api_response_id.exports[0].id", "UnboundLocalError: local variable 'api_response_id' referenced before assignment"], "stdout": "[{u'NFS_MOUNT_POINT_ISILON': u'/SIIFX', u'NFS_ENDPOINT_ISILON': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH'}, {u'NFS_MOUNT_POINT_ISILON_3': u'/SIIFX_SIISF', u'NFS_ENDPOINT_ISILON_3': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTISP/SIISF'}, {u'NFS_MOUNT_POINT_ISILON_2': u'/SIIFX_B2B', u'NFS_ENDPOINT_ISILON_2': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIRJ/NPRD/B2B/SIIFX'}, {u'NFS_ENDPOINT_ISILON_4': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CETAD/SIGMS_ESTEIRA', u'NFS_MOUNT_POINT_ISILON_4': u'/SIIFX_SIGMS'}]\nNome                                Endpoint                            Mountpoint                          Tipo                                Ip                                  Ambiente                           \n------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------\nnfsctcnprd.ctc.caixa                /ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH /SIIFX                              ISILON                              nfsctcnprd.ctc.caixa                des                                \nException when callin ProtocolsApi->list_nfs_exports: (401)\nReason: Unauthorized\nHTTP response headers: HTTPHeaderDict({'Date': 'Mon, 21 Dec 2026 18:58:04 GMT', 'X-Frame-Options': 'sameorigin', 'Content-Type': 'application/json', 'Content-Length': '49', 'Server': 'Apache'})\nHTTP response body: {\"message\":\"Username or password is incorrect.\"}", "stdout_lines": ["[{u'NFS_MOUNT_POINT_ISILON': u'/SIIFX', u'NFS_ENDPOINT_ISILON': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH'}, {u'NFS_MOUNT_POINT_ISILON_3': u'/SIIFX_SIISF', u'NFS_ENDPOINT_ISILON_3': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTISP/SIISF'}, {u'NFS_MOUNT_POINT_ISILON_2': u'/SIIFX_B2B', u'NFS_ENDPOINT_ISILON_2': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIRJ/NPRD/B2B/SIIFX'}, {u'NFS_ENDPOINT_ISILON_4': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CETAD/SIGMS_ESTEIRA', u'NFS_MOUNT_POINT_ISILON_4': u'/SIIFX_SIGMS'}]", "Nome                                Endpoint                            Mountpoint                          Tipo                                Ip                                  Ambiente                           ", "------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------", "nfsctcnprd.ctc.caixa                /ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH /SIIFX                              ISILON                              nfsctcnprd.ctc.caixa                des                                ", "Exception when callin ProtocolsApi->list_nfs_exports: (401)", "Reason: Unauthorized", "HTTP response headers: HTTPHeaderDict({'Date': 'Mon, 21 Dec 2026 18:58:04 GMT', 'X-Frame-Options': 'sameorigin', 'Content-Type': 'application/json', 'Content-Length': '49', 'Server': 'Apache'})", "HTTP response body: {\"message\":\"Username or password is incorrect.\"}"]}
2026-12-21T18:58:04.2093667Z 
2026-12-21T18:58:04.2094217Z PLAY RECAP *********************************************************************
2026-12-21T18:58:04.2094529Z caddeapllx1214.agil.nprd.caixa.gov.br : ok=6    changed=0    unreachable=0    failed=1    skipped=1    rescued=0    ignored=0   
2026-12-21T18:58:04.2094779Z caddeapllx2798.agil.nprd.caixa.gov.br : ok=6    changed=0    unreachable=0    failed=1    skipped=1    rescued=0    ignored=0   
2026-12-21T18:58:04.2094882Z 
2026-12-21T18:58:04.2095772Z Monday 21 December 2026  15:58:04 -0300 (0:00:00.966)       0:00:03.685 ******* 
2026-12-21T18:58:04.2096226Z =============================================================================== 
2026-12-21T18:58:04.2096634Z nfs : execute montagem script ------------------------------------------- 0.97s
2026-12-21T18:58:04.2096944Z nfs : Coletar variáveis de ambiente ------------------------------------- 0.83s
2026-12-21T18:58:04.2097209Z nfs : Remover arquivo exportado de volumes NFS stale -------------------- 0.62s
2026-12-21T18:58:04.2097470Z Verifica se o arquivo nfs_config.json existe ---------------------------- 0.62s
2026-12-21T18:58:04.2097713Z nfs : Criar variáveis --------------------------------------------------- 0.07s
2026-12-21T18:58:04.2098301Z nfs : Criar variáveis --------------------------------------------------- 0.07s
2026-12-21T18:58:04.2098562Z nfs : include_tasks ----------------------------------------------------- 0.07s
2026-12-21T18:58:04.2098808Z nfs : Exibir resultado em JSON ------------------------------------------ 0.05s
2026-12-21T18:58:04.2098990Z Playbook run took 0 days, 0 hours, 0 minutes, 3 seconds
2026-12-21T18:58:04.3001412Z ##[error]Bash exited with code '2'.
2026-12-21T18:58:04.3050036Z ##[warning]RetryHelper encountered task failure, will retry (attempt #: 1 out of 2) after 1000 ms
2026-12-21T18:58:05.4040127Z Generating script.
2026-12-21T18:58:05.4055768Z ========================== Starting Command Output ===========================
2026-12-21T18:58:05.4061732Z [command]/bin/bash /opt/ads-agent/_work/_temp/8cd3b49c-ef9e-4708-9d8e-85c6c07e8622.sh
2026-12-21T18:58:07.9406441Z 
2026-12-21T18:58:07.9407285Z PLAY [local] *******************************************************************
2026-12-21T18:58:08.0036599Z 
2026-12-21T18:58:08.0037370Z PLAY [Configurando o DNS] ******************************************************
2026-12-21T18:58:08.2187270Z 
2026-12-21T18:58:08.2188428Z PLAY [local] *******************************************************************
2026-12-21T18:58:08.2226940Z 
2026-12-21T18:58:08.2227618Z PLAY [Verificando serviços] ****************************************************
2026-12-21T18:58:08.2330261Z 
2026-12-21T18:58:08.2330648Z PLAY [Configuração LDAP] *******************************************************
2026-12-21T18:58:08.2365528Z [WARNING]: Found variable using reserved name: when
2026-12-21T18:58:08.2384261Z 
2026-12-21T18:58:08.2384457Z PLAY [jboss] *******************************************************************
2026-12-21T18:58:08.2469656Z 
2026-12-21T18:58:08.2469948Z PLAY [Stack Jboss] *************************************************************
2026-12-21T18:58:08.2498792Z 
2026-12-21T18:58:08.2499326Z PLAY [jboss] *******************************************************************
2026-12-21T18:58:08.2556684Z 
2026-12-21T18:58:08.2557221Z PLAY [jboss] *******************************************************************
2026-12-21T18:58:08.2865420Z Monday 21 December 2026  15:58:08 -0300 (0:00:00.407)       0:00:00.407 ******* 
2026-12-21T18:58:08.8777275Z 
2026-12-21T18:58:08.8777983Z TASK [Verifica se o arquivo nfs_config.json existe] ****************************
2026-12-21T18:58:08.8778185Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-21T18:58:08.8785651Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-21T18:58:08.8847638Z Monday 21 December 2026  15:58:08 -0300 (0:00:00.598)       0:00:01.005 ******* 
2026-12-21T18:58:09.4944833Z 
2026-12-21T18:58:09.4945543Z TASK [nfs : Remover arquivo exportado de volumes NFS stale] ********************
2026-12-21T18:58:09.4945924Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-21T18:58:09.4973679Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-21T18:58:09.5012707Z Monday 21 December 2026  15:58:09 -0300 (0:00:00.616)       0:00:01.621 ******* 
2026-12-21T18:58:09.5592876Z included: /opt/ads-agent/_work/r13921/a/esteira-jboss-vm-v2/roles/nfs/tasks/get_nfs.yml for caddeapllx1214.agil.nprd.caixa.gov.br, caddeapllx2798.agil.nprd.caixa.gov.br
2026-12-21T18:58:09.5663711Z Monday 21 December 2026  15:58:09 -0300 (0:00:00.065)       0:00:01.687 ******* 
2026-12-21T18:58:09.6268477Z 
2026-12-21T18:58:09.6269447Z TASK [nfs : Criar variáveis] ***************************************************
2026-12-21T18:58:09.6269659Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-21T18:58:09.6328006Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-21T18:58:09.6390165Z Monday 21 December 2026  15:58:09 -0300 (0:00:00.072)       0:00:01.759 ******* 
2026-12-21T18:58:10.2271866Z 
2026-12-21T18:58:10.2272859Z TASK [nfs : Coletar variáveis de ambiente] *************************************
2026-12-21T18:58:10.2273073Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-21T18:58:10.2277436Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-21T18:58:10.2319954Z Monday 21 December 2026  15:58:10 -0300 (0:00:00.593)       0:00:02.352 ******* 
2026-12-21T18:58:10.2821811Z Monday 21 December 2026  15:58:10 -0300 (0:00:00.049)       0:00:02.402 ******* 
2026-12-21T18:58:10.3435992Z 
2026-12-21T18:58:10.3436955Z TASK [nfs : Criar variáveis] ***************************************************
2026-12-21T18:58:10.3437162Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-21T18:58:10.3494224Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-21T18:58:10.3551453Z Monday 21 December 2026  15:58:10 -0300 (0:00:00.073)       0:00:02.475 ******* 
2026-12-21T18:58:11.2701553Z 
2026-12-21T18:58:11.2702254Z TASK [nfs : execute montagem script] *******************************************
2026-12-21T18:58:11.2711104Z fatal: [caddeapllx1214.agil.nprd.caixa.gov.br]: FAILED! => {"changed": true, "cmd": ["python", "/opt/ads-agent/_work/r13921/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py", "montagem"], "delta": "0:00:00.432012", "end": "2026-12-21 15:58:11.248470", "msg": "non-zero return code", "rc": 1, "start": "2026-12-21 15:58:10.816458", "stderr": "Traceback (most recent call last):\n  File \"/opt/ads-agent/_work/r13921/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 665, in <module>\n    mount(nfs_endpoints,nfs_mount_points)\n  File \"/opt/ads-agent/_work/r13921/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 528, in mount\n    configuracao_nfs, nfs_id = getConfiguracao(zona, endpoint)\n  File \"/opt/ads-agent/_work/r13921/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 584, in getConfiguracao\n    nfs_export_id = getExportId(zone,path)\n  File \"/opt/ads-agent/_work/r13921/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 581, in getExportId\n    return api_response_id.exports[0].id\nUnboundLocalError: local variable 'api_response_id' referenced before assignment", "stderr_lines": ["Traceback (most recent call last):", "  File \"/opt/ads-agent/_work/r13921/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 665, in <module>", "    mount(nfs_endpoints,nfs_mount_points)", "  File \"/opt/ads-agent/_work/r13921/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 528, in mount", "    configuracao_nfs, nfs_id = getConfiguracao(zona, endpoint)", "  File \"/opt/ads-agent/_work/r13921/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 584, in getConfiguracao", "    nfs_export_id = getExportId(zone,path)", "  File \"/opt/ads-agent/_work/r13921/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 581, in getExportId", "    return api_response_id.exports[0].id", "UnboundLocalError: local variable 'api_response_id' referenced before assignment"], "stdout": "[{u'NFS_MOUNT_POINT_ISILON': u'/SIIFX', u'NFS_ENDPOINT_ISILON': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH'}, {u'NFS_MOUNT_POINT_ISILON_3': u'/SIIFX_SIISF', u'NFS_ENDPOINT_ISILON_3': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTISP/SIISF'}, {u'NFS_MOUNT_POINT_ISILON_2': u'/SIIFX_B2B', u'NFS_ENDPOINT_ISILON_2': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIRJ/NPRD/B2B/SIIFX'}, {u'NFS_ENDPOINT_ISILON_4': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CETAD/SIGMS_ESTEIRA', u'NFS_MOUNT_POINT_ISILON_4': u'/SIIFX_SIGMS'}]\nNome                                Endpoint                            Mountpoint                          Tipo                                Ip                                  Ambiente                           \n------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------\nnfsctcnprd.ctc.caixa                /ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH /SIIFX                              ISILON                              nfsctcnprd.ctc.caixa                des                                \nException when callin ProtocolsApi->list_nfs_exports: (401)\nReason: Unauthorized\nHTTP response headers: HTTPHeaderDict({'Date': 'Mon, 21 Dec 2026 18:58:11 GMT', 'X-Frame-Options': 'sameorigin', 'Content-Type': 'application/json', 'Content-Length': '49', 'Server': 'Apache'})\nHTTP response body: {\"message\":\"Username or password is incorrect.\"}", "stdout_lines": ["[{u'NFS_MOUNT_POINT_ISILON': u'/SIIFX', u'NFS_ENDPOINT_ISILON': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH'}, {u'NFS_MOUNT_POINT_ISILON_3': u'/SIIFX_SIISF', u'NFS_ENDPOINT_ISILON_3': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTISP/SIISF'}, {u'NFS_MOUNT_POINT_ISILON_2': u'/SIIFX_B2B', u'NFS_ENDPOINT_ISILON_2': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIRJ/NPRD/B2B/SIIFX'}, {u'NFS_ENDPOINT_ISILON_4': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CETAD/SIGMS_ESTEIRA', u'NFS_MOUNT_POINT_ISILON_4': u'/SIIFX_SIGMS'}]", "Nome                                Endpoint                            Mountpoint                          Tipo                                Ip                                  Ambiente                           ", "------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------", "nfsctcnprd.ctc.caixa                /ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH /SIIFX                              ISILON                              nfsctcnprd.ctc.caixa                des                                ", "Exception when callin ProtocolsApi->list_nfs_exports: (401)", "Reason: Unauthorized", "HTTP response headers: HTTPHeaderDict({'Date': 'Mon, 21 Dec 2026 18:58:11 GMT', 'X-Frame-Options': 'sameorigin', 'Content-Type': 'application/json', 'Content-Length': '49', 'Server': 'Apache'})", "HTTP response body: {\"message\":\"Username or password is incorrect.\"}"]}
2026-12-21T18:58:11.2747109Z fatal: [caddeapllx2798.agil.nprd.caixa.gov.br]: FAILED! => {"changed": true, "cmd": ["python", "/opt/ads-agent/_work/r13921/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py", "montagem"], "delta": "0:00:00.436588", "end": "2026-12-21 15:58:11.253031", "msg": "non-zero return code", "rc": 1, "start": "2026-12-21 15:58:10.816443", "stderr": "Traceback (most recent call last):\n  File \"/opt/ads-agent/_work/r13921/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 665, in <module>\n    mount(nfs_endpoints,nfs_mount_points)\n  File \"/opt/ads-agent/_work/r13921/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 528, in mount\n    configuracao_nfs, nfs_id = getConfiguracao(zona, endpoint)\n  File \"/opt/ads-agent/_work/r13921/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 584, in getConfiguracao\n    nfs_export_id = getExportId(zone,path)\n  File \"/opt/ads-agent/_work/r13921/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 581, in getExportId\n    return api_response_id.exports[0].id\nUnboundLocalError: local variable 'api_response_id' referenced before assignment", "stderr_lines": ["Traceback (most recent call last):", "  File \"/opt/ads-agent/_work/r13921/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 665, in <module>", "    mount(nfs_endpoints,nfs_mount_points)", "  File \"/opt/ads-agent/_work/r13921/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 528, in mount", "    configuracao_nfs, nfs_id = getConfiguracao(zona, endpoint)", "  File \"/opt/ads-agent/_work/r13921/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 584, in getConfiguracao", "    nfs_export_id = getExportId(zone,path)", "  File \"/opt/ads-agent/_work/r13921/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 581, in getExportId", "    return api_response_id.exports[0].id", "UnboundLocalError: local variable 'api_response_id' referenced before assignment"], "stdout": "[{u'NFS_MOUNT_POINT_ISILON': u'/SIIFX', u'NFS_ENDPOINT_ISILON': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH'}, {u'NFS_MOUNT_POINT_ISILON_3': u'/SIIFX_SIISF', u'NFS_ENDPOINT_ISILON_3': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTISP/SIISF'}, {u'NFS_MOUNT_POINT_ISILON_2': u'/SIIFX_B2B', u'NFS_ENDPOINT_ISILON_2': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIRJ/NPRD/B2B/SIIFX'}, {u'NFS_ENDPOINT_ISILON_4': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CETAD/SIGMS_ESTEIRA', u'NFS_MOUNT_POINT_ISILON_4': u'/SIIFX_SIGMS'}]\nNome                                Endpoint                            Mountpoint                          Tipo                                Ip                                  Ambiente                           \n------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------\nnfsctcnprd.ctc.caixa                /ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH /SIIFX                              ISILON                              nfsctcnprd.ctc.caixa                des                                \nException when callin ProtocolsApi->list_nfs_exports: (401)\nReason: Unauthorized\nHTTP response headers: HTTPHeaderDict({'Date': 'Mon, 21 Dec 2026 18:58:11 GMT', 'X-Frame-Options': 'sameorigin', 'Content-Type': 'application/json', 'Content-Length': '49', 'Server': 'Apache'})\nHTTP response body: {\"message\":\"Username or password is incorrect.\"}", "stdout_lines": ["[{u'NFS_MOUNT_POINT_ISILON': u'/SIIFX', u'NFS_ENDPOINT_ISILON': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH'}, {u'NFS_MOUNT_POINT_ISILON_3': u'/SIIFX_SIISF', u'NFS_ENDPOINT_ISILON_3': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTISP/SIISF'}, {u'NFS_MOUNT_POINT_ISILON_2': u'/SIIFX_B2B', u'NFS_ENDPOINT_ISILON_2': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIRJ/NPRD/B2B/SIIFX'}, {u'NFS_ENDPOINT_ISILON_4': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CETAD/SIGMS_ESTEIRA', u'NFS_MOUNT_POINT_ISILON_4': u'/SIIFX_SIGMS'}]", "Nome                                Endpoint                            Mountpoint                          Tipo                                Ip                                  Ambiente                           ", "------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------", "nfsctcnprd.ctc.caixa                /ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH /SIIFX                              ISILON                              nfsctcnprd.ctc.caixa                des                                ", "Exception when callin ProtocolsApi->list_nfs_exports: (401)", "Reason: Unauthorized", "HTTP response headers: HTTPHeaderDict({'Date': 'Mon, 21 Dec 2026 18:58:11 GMT', 'X-Frame-Options': 'sameorigin', 'Content-Type': 'application/json', 'Content-Length': '49', 'Server': 'Apache'})", "HTTP response body: {\"message\":\"Username or password is incorrect.\"}"]}
2026-12-21T18:58:11.2754236Z 
2026-12-21T18:58:11.2754463Z PLAY RECAP *********************************************************************
2026-12-21T18:58:11.2754815Z caddeapllx1214.agil.nprd.caixa.gov.br : ok=6    changed=0    unreachable=0    failed=1    skipped=1    rescued=0    ignored=0   
2026-12-21T18:58:11.2755120Z caddeapllx2798.agil.nprd.caixa.gov.br : ok=6    changed=0    unreachable=0    failed=1    skipped=1    rescued=0    ignored=0   
2026-12-21T18:58:11.2755235Z 
2026-12-21T18:58:11.2756515Z Monday 21 December 2026  15:58:11 -0300 (0:00:00.920)       0:00:03.396 ******* 
2026-12-21T18:58:11.2756736Z =============================================================================== 
2026-12-21T18:58:11.2757343Z nfs : execute montagem script ------------------------------------------- 0.92s
2026-12-21T18:58:11.2758018Z nfs : Remover arquivo exportado de volumes NFS stale -------------------- 0.62s
2026-12-21T18:58:11.2758337Z Verifica se o arquivo nfs_config.json existe ---------------------------- 0.60s
2026-12-21T18:58:11.2758731Z nfs : Coletar variáveis de ambiente ------------------------------------- 0.59s
2026-12-21T18:58:11.2759007Z nfs : Criar variáveis --------------------------------------------------- 0.07s
2026-12-21T18:58:11.2759602Z nfs : Criar variáveis --------------------------------------------------- 0.07s
2026-12-21T18:58:11.2759860Z nfs : include_tasks ----------------------------------------------------- 0.07s
2026-12-21T18:58:11.2760104Z nfs : Exibir resultado em JSON ------------------------------------------ 0.05s
2026-12-21T18:58:11.2760290Z Playbook run took 0 days, 0 hours, 0 minutes, 3 seconds
2026-12-21T18:58:11.3731225Z ##[error]Bash exited with code '2'.
2026-12-21T18:58:11.3777767Z ##[warning]RetryHelper encountered task failure, will retry (attempt #: 2 out of 2) after 4000 ms
2026-12-21T18:58:15.4805644Z Generating script.
2026-12-21T18:58:15.4819659Z ========================== Starting Command Output ===========================
2026-12-21T18:58:15.4828402Z [command]/bin/bash /opt/ads-agent/_work/_temp/1a688d06-bb13-481b-b420-2d72513a62b4.sh
2026-12-21T18:58:18.0139967Z 
2026-12-21T18:58:18.0141007Z PLAY [local] *******************************************************************
2026-12-21T18:58:18.0769361Z 
2026-12-21T18:58:18.0770019Z PLAY [Configurando o DNS] ******************************************************
2026-12-21T18:58:18.2832347Z 
2026-12-21T18:58:18.2833069Z PLAY [local] *******************************************************************
2026-12-21T18:58:18.2872400Z 
2026-12-21T18:58:18.2872989Z PLAY [Verificando serviços] ****************************************************
2026-12-21T18:58:18.2973306Z 
2026-12-21T18:58:18.2973825Z PLAY [Configuração LDAP] *******************************************************
2026-12-21T18:58:18.3007379Z [WARNING]: Found variable using reserved name: when
2026-12-21T18:58:18.3025311Z 
2026-12-21T18:58:18.3025685Z PLAY [jboss] *******************************************************************
2026-12-21T18:58:18.3111158Z 
2026-12-21T18:58:18.3111726Z PLAY [Stack Jboss] *************************************************************
2026-12-21T18:58:18.3139000Z 
2026-12-21T18:58:18.3139184Z PLAY [jboss] *******************************************************************
2026-12-21T18:58:18.3196852Z 
2026-12-21T18:58:18.3197158Z PLAY [jboss] *******************************************************************
2026-12-21T18:58:18.3499832Z Monday 21 December 2026  15:58:18 -0300 (0:00:00.397)       0:00:00.397 ******* 
2026-12-21T18:58:18.9466005Z 
2026-12-21T18:58:18.9466718Z TASK [Verifica se o arquivo nfs_config.json existe] ****************************
2026-12-21T18:58:18.9466927Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-21T18:58:18.9487002Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-21T18:58:18.9547569Z Monday 21 December 2026  15:58:18 -0300 (0:00:00.604)       0:00:01.001 ******* 
2026-12-21T18:58:19.5376457Z 
2026-12-21T18:58:19.5377185Z TASK [nfs : Remover arquivo exportado de volumes NFS stale] ********************
2026-12-21T18:58:19.5377381Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-21T18:58:19.5381435Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-21T18:58:19.5419119Z Monday 21 December 2026  15:58:19 -0300 (0:00:00.587)       0:00:01.589 ******* 
2026-12-21T18:58:19.5995689Z included: /opt/ads-agent/_work/r13921/a/esteira-jboss-vm-v2/roles/nfs/tasks/get_nfs.yml for caddeapllx1214.agil.nprd.caixa.gov.br, caddeapllx2798.agil.nprd.caixa.gov.br
2026-12-21T18:58:19.6064769Z Monday 21 December 2026  15:58:19 -0300 (0:00:00.064)       0:00:01.653 ******* 
2026-12-21T18:58:19.6660822Z 
2026-12-21T18:58:19.6661695Z TASK [nfs : Criar variáveis] ***************************************************
2026-12-21T18:58:19.6661961Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-21T18:58:19.6725149Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-21T18:58:19.6778474Z Monday 21 December 2026  15:58:19 -0300 (0:00:00.071)       0:00:01.725 ******* 
2026-12-21T18:58:20.2576566Z 
2026-12-21T18:58:20.2577504Z TASK [nfs : Coletar variáveis de ambiente] *************************************
2026-12-21T18:58:20.2577724Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-21T18:58:20.2592332Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-21T18:58:20.2634102Z Monday 21 December 2026  15:58:20 -0300 (0:00:00.585)       0:00:02.310 ******* 
2026-12-21T18:58:20.3148910Z Monday 21 December 2026  15:58:20 -0300 (0:00:00.051)       0:00:02.361 ******* 
2026-12-21T18:58:20.3754047Z 
2026-12-21T18:58:20.3754922Z TASK [nfs : Criar variáveis] ***************************************************
2026-12-21T18:58:20.3755131Z ok: [caddeapllx1214.agil.nprd.caixa.gov.br]
2026-12-21T18:58:20.3812474Z ok: [caddeapllx2798.agil.nprd.caixa.gov.br]
2026-12-21T18:58:20.3868407Z Monday 21 December 2026  15:58:20 -0300 (0:00:00.072)       0:00:02.434 ******* 
2026-12-21T18:58:21.2989624Z 
2026-12-21T18:58:21.2990263Z TASK [nfs : execute montagem script] *******************************************
2026-12-21T18:58:21.3000289Z fatal: [caddeapllx2798.agil.nprd.caixa.gov.br]: FAILED! => {"changed": true, "cmd": ["python", "/opt/ads-agent/_work/r13921/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py", "montagem"], "delta": "0:00:00.442844", "end": "2026-12-21 15:58:21.276579", "msg": "non-zero return code", "rc": 1, "start": "2026-12-21 15:58:20.833735", "stderr": "Traceback (most recent call last):\n  File \"/opt/ads-agent/_work/r13921/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 665, in <module>\n    mount(nfs_endpoints,nfs_mount_points)\n  File \"/opt/ads-agent/_work/r13921/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 528, in mount\n    configuracao_nfs, nfs_id = getConfiguracao(zona, endpoint)\n  File \"/opt/ads-agent/_work/r13921/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 584, in getConfiguracao\n    nfs_export_id = getExportId(zone,path)\n  File \"/opt/ads-agent/_work/r13921/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 581, in getExportId\n    return api_response_id.exports[0].id\nUnboundLocalError: local variable 'api_response_id' referenced before assignment", "stderr_lines": ["Traceback (most recent call last):", "  File \"/opt/ads-agent/_work/r13921/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 665, in <module>", "    mount(nfs_endpoints,nfs_mount_points)", "  File \"/opt/ads-agent/_work/r13921/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 528, in mount", "    configuracao_nfs, nfs_id = getConfiguracao(zona, endpoint)", "  File \"/opt/ads-agent/_work/r13921/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 584, in getConfiguracao", "    nfs_export_id = getExportId(zone,path)", "  File \"/opt/ads-agent/_work/r13921/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 581, in getExportId", "    return api_response_id.exports[0].id", "UnboundLocalError: local variable 'api_response_id' referenced before assignment"], "stdout": "[{u'NFS_MOUNT_POINT_ISILON': u'/SIIFX', u'NFS_ENDPOINT_ISILON': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH'}, {u'NFS_MOUNT_POINT_ISILON_3': u'/SIIFX_SIISF', u'NFS_ENDPOINT_ISILON_3': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTISP/SIISF'}, {u'NFS_MOUNT_POINT_ISILON_2': u'/SIIFX_B2B', u'NFS_ENDPOINT_ISILON_2': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIRJ/NPRD/B2B/SIIFX'}, {u'NFS_ENDPOINT_ISILON_4': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CETAD/SIGMS_ESTEIRA', u'NFS_MOUNT_POINT_ISILON_4': u'/SIIFX_SIGMS'}]\nNome                                Endpoint                            Mountpoint                          Tipo                                Ip                                  Ambiente                           \n------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------\nnfsctcnprd.ctc.caixa                /ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH /SIIFX                              ISILON                              nfsctcnprd.ctc.caixa                des                                \nException when callin ProtocolsApi->list_nfs_exports: (401)\nReason: Unauthorized\nHTTP response headers: HTTPHeaderDict({'Date': 'Mon, 21 Dec 2026 18:58:21 GMT', 'X-Frame-Options': 'sameorigin', 'Content-Type': 'application/json', 'Content-Length': '49', 'Server': 'Apache'})\nHTTP response body: {\"message\":\"Username or password is incorrect.\"}", "stdout_lines": ["[{u'NFS_MOUNT_POINT_ISILON': u'/SIIFX', u'NFS_ENDPOINT_ISILON': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH'}, {u'NFS_MOUNT_POINT_ISILON_3': u'/SIIFX_SIISF', u'NFS_ENDPOINT_ISILON_3': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTISP/SIISF'}, {u'NFS_MOUNT_POINT_ISILON_2': u'/SIIFX_B2B', u'NFS_ENDPOINT_ISILON_2': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIRJ/NPRD/B2B/SIIFX'}, {u'NFS_ENDPOINT_ISILON_4': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CETAD/SIGMS_ESTEIRA', u'NFS_MOUNT_POINT_ISILON_4': u'/SIIFX_SIGMS'}]", "Nome                                Endpoint                            Mountpoint                          Tipo                                Ip                                  Ambiente                           ", "------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------", "nfsctcnprd.ctc.caixa                /ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH /SIIFX                              ISILON                              nfsctcnprd.ctc.caixa                des                                ", "Exception when callin ProtocolsApi->list_nfs_exports: (401)", "Reason: Unauthorized", "HTTP response headers: HTTPHeaderDict({'Date': 'Mon, 21 Dec 2026 18:58:21 GMT', 'X-Frame-Options': 'sameorigin', 'Content-Type': 'application/json', 'Content-Length': '49', 'Server': 'Apache'})", "HTTP response body: {\"message\":\"Username or password is incorrect.\"}"]}
2026-12-21T18:58:21.3014945Z fatal: [caddeapllx1214.agil.nprd.caixa.gov.br]: FAILED! => {"changed": true, "cmd": ["python", "/opt/ads-agent/_work/r13921/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py", "montagem"], "delta": "0:00:00.444464", "end": "2026-12-21 15:58:21.277938", "msg": "non-zero return code", "rc": 1, "start": "2026-12-21 15:58:20.833474", "stderr": "Traceback (most recent call last):\n  File \"/opt/ads-agent/_work/r13921/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 665, in <module>\n    mount(nfs_endpoints,nfs_mount_points)\n  File \"/opt/ads-agent/_work/r13921/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 528, in mount\n    configuracao_nfs, nfs_id = getConfiguracao(zona, endpoint)\n  File \"/opt/ads-agent/_work/r13921/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 584, in getConfiguracao\n    nfs_export_id = getExportId(zone,path)\n  File \"/opt/ads-agent/_work/r13921/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 581, in getExportId\n    return api_response_id.exports[0].id\nUnboundLocalError: local variable 'api_response_id' referenced before assignment", "stderr_lines": ["Traceback (most recent call last):", "  File \"/opt/ads-agent/_work/r13921/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 665, in <module>", "    mount(nfs_endpoints,nfs_mount_points)", "  File \"/opt/ads-agent/_work/r13921/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 528, in mount", "    configuracao_nfs, nfs_id = getConfiguracao(zona, endpoint)", "  File \"/opt/ads-agent/_work/r13921/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 584, in getConfiguracao", "    nfs_export_id = getExportId(zone,path)", "  File \"/opt/ads-agent/_work/r13921/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 581, in getExportId", "    return api_response_id.exports[0].id", "UnboundLocalError: local variable 'api_response_id' referenced before assignment"], "stdout": "[{u'NFS_MOUNT_POINT_ISILON': u'/SIIFX', u'NFS_ENDPOINT_ISILON': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH'}, {u'NFS_MOUNT_POINT_ISILON_3': u'/SIIFX_SIISF', u'NFS_ENDPOINT_ISILON_3': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTISP/SIISF'}, {u'NFS_MOUNT_POINT_ISILON_2': u'/SIIFX_B2B', u'NFS_ENDPOINT_ISILON_2': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIRJ/NPRD/B2B/SIIFX'}, {u'NFS_ENDPOINT_ISILON_4': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CETAD/SIGMS_ESTEIRA', u'NFS_MOUNT_POINT_ISILON_4': u'/SIIFX_SIGMS'}]\nNome                                Endpoint                            Mountpoint                          Tipo                                Ip                                  Ambiente                           \n------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------\nnfsctcnprd.ctc.caixa                /ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH /SIIFX                              ISILON                              nfsctcnprd.ctc.caixa                des                                \nException when callin ProtocolsApi->list_nfs_exports: (401)\nReason: Unauthorized\nHTTP response headers: HTTPHeaderDict({'Date': 'Mon, 21 Dec 2026 18:58:21 GMT', 'X-Frame-Options': 'sameorigin', 'Content-Type': 'application/json', 'Content-Length': '49', 'Server': 'Apache'})\nHTTP response body: {\"message\":\"Username or password is incorrect.\"}", "stdout_lines": ["[{u'NFS_MOUNT_POINT_ISILON': u'/SIIFX', u'NFS_ENDPOINT_ISILON': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH'}, {u'NFS_MOUNT_POINT_ISILON_3': u'/SIIFX_SIISF', u'NFS_ENDPOINT_ISILON_3': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTISP/SIISF'}, {u'NFS_MOUNT_POINT_ISILON_2': u'/SIIFX_B2B', u'NFS_ENDPOINT_ISILON_2': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIRJ/NPRD/B2B/SIIFX'}, {u'NFS_ENDPOINT_ISILON_4': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CETAD/SIGMS_ESTEIRA', u'NFS_MOUNT_POINT_ISILON_4': u'/SIIFX_SIGMS'}]", "Nome                                Endpoint                            Mountpoint                          Tipo                                Ip                                  Ambiente                           ", "------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------", "nfsctcnprd.ctc.caixa                /ifs/CADSVISISD4/SERVIDORES/CEPTIBR/SIIFX-BATCH /SIIFX                              ISILON                              nfsctcnprd.ctc.caixa                des                                ", "Exception when callin ProtocolsApi->list_nfs_exports: (401)", "Reason: Unauthorized", "HTTP response headers: HTTPHeaderDict({'Date': 'Mon, 21 Dec 2026 18:58:21 GMT', 'X-Frame-Options': 'sameorigin', 'Content-Type': 'application/json', 'Content-Length': '49', 'Server': 'Apache'})", "HTTP response body: {\"message\":\"Username or password is incorrect.\"}"]}
2026-12-21T18:58:21.3023084Z 
2026-12-21T18:58:21.3023715Z PLAY RECAP *********************************************************************
2026-12-21T18:58:21.3023986Z caddeapllx1214.agil.nprd.caixa.gov.br : ok=6    changed=0    unreachable=0    failed=1    skipped=1    rescued=0    ignored=0   
2026-12-21T18:58:21.3024229Z caddeapllx2798.agil.nprd.caixa.gov.br : ok=6    changed=0    unreachable=0    failed=1    skipped=1    rescued=0    ignored=0   
2026-12-21T18:58:21.3024346Z 
2026-12-21T18:58:21.3025416Z Monday 21 December 2026  15:58:21 -0300 (0:00:00.915)       0:00:03.349 ******* 
2026-12-21T18:58:21.3025633Z =============================================================================== 
2026-12-21T18:58:21.3026394Z nfs : execute montagem script ------------------------------------------- 0.92s
2026-12-21T18:58:21.3026655Z Verifica se o arquivo nfs_config.json existe ---------------------------- 0.60s
2026-12-21T18:58:21.3027000Z nfs : Remover arquivo exportado de volumes NFS stale -------------------- 0.59s
2026-12-21T18:58:21.3027295Z nfs : Coletar variáveis de ambiente ------------------------------------- 0.59s
2026-12-21T18:58:21.3027558Z nfs : Criar variáveis --------------------------------------------------- 0.07s
2026-12-21T18:58:21.3027812Z nfs : Criar variáveis --------------------------------------------------- 0.07s
2026-12-21T18:58:21.3028148Z nfs : include_tasks ----------------------------------------------------- 0.06s
2026-12-21T18:58:21.3028390Z nfs : Exibir resultado em JSON ------------------------------------------ 0.05s
2026-12-21T18:58:21.3028569Z Playbook run took 0 days, 0 hours, 0 minutes, 3 seconds
2026-12-21T18:58:21.3965966Z ##[error]Bash exited with code '2'.
2026-12-21T18:58:21.4013322Z ##[section]Finishing: Configura Control-M
