2026-12-22T19:28:18.1175714Z ##[section]Starting: Terraform apply
2026-12-22T19:28:18.1180694Z ==============================================================================
2026-12-22T19:28:18.1180845Z Task         : Bash
2026-12-22T19:28:18.1180913Z Description  : Run a Bash script on macOS, Linux, or Windows
2026-12-22T19:28:18.1181016Z Version      : 3.227.0
2026-12-22T19:28:18.1181093Z Author       : Microsoft Corporation
2026-12-22T19:28:18.1181169Z Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/utility/bash
2026-12-22T19:28:18.1181295Z ==============================================================================
2026-12-22T19:28:18.2941030Z Generating script.
2026-12-22T19:28:18.2958808Z ========================== Starting Command Output ===========================
2026-12-22T19:28:18.2972983Z [command]/bin/bash /opt/ads-agent/_work/_temp/41d5c4f6-209c-45f8-910a-2fa8df272dd0.sh
2026-12-22T19:28:50.7931351Z data.vsphere_folder.folder: Reading...
2026-12-22T19:28:50.7931742Z data.vsphere_tag_category.addr: Reading...
2026-12-22T19:28:50.7932467Z data.vsphere_datacenter.dc: Reading...
2026-12-22T19:28:50.8012704Z data.vsphere_folder.folder: Read complete after 0s [id=group-v22]
2026-12-22T19:28:51.1962516Z data.vsphere_datacenter.dc: Read complete after 0s [id=datacenter-21]
2026-12-22T19:28:51.2105023Z data.vsphere_tag_category.addr: Read complete after 0s [id=urn:vmomi:InventoryServiceCategory:40fbf91f-3227-40d6-9785-a481d122536e:GLOBAL]
2026-12-22T19:28:51.2120314Z data.external.consulta_tag: Reading...
2026-12-22T19:28:51.4532403Z data.vsphere_compute_cluster.cluster: Reading...
2026-12-22T19:28:51.4542292Z data.vsphere_network.network_bck: Reading...
2026-12-22T19:28:51.4542576Z data.vsphere_virtual_machine.template: Reading...
2026-12-22T19:28:51.4543425Z data.vsphere_network.network_bck_1: Reading...
2026-12-22T19:28:51.4548065Z data.vsphere_network.network: Reading...
2026-12-22T19:28:51.4551082Z data.vsphere_resource_pool.pool: Reading...
2026-12-22T19:28:51.4556502Z data.vsphere_datastore.datastore: Reading...
2026-12-22T19:28:51.4814575Z data.vsphere_network.network_bck_1: Read complete after 0s [id=dvportgroup-1065714]
2026-12-22T19:28:51.4829910Z data.vsphere_network.network: Read complete after 0s [id=dvportgroup-68733]
2026-12-22T19:28:51.4853366Z data.vsphere_network.network_bck: Read complete after 0s [id=dvportgroup-72342]
2026-12-22T19:28:51.4910804Z data.vsphere_resource_pool.pool: Read complete after 0s [id=resgroup-1062077]
2026-12-22T19:28:51.5065365Z data.vsphere_compute_cluster.cluster: Read complete after 1s [id=domain-c710514]
2026-12-22T19:28:51.5138614Z data.vsphere_datastore.datastore: Read complete after 1s [id=datastore-829894]
2026-12-22T19:28:53.1026659Z data.vsphere_virtual_machine.template: Read complete after 2s [id=421db2e5-609b-9fb9-42a5-762f8a428f48]
2026-12-22T19:28:57.1350401Z data.external.consulta_tag: Read complete after 6s [id=-]
2026-12-22T19:28:57.1454520Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Refreshing state... [id=420284bd-60ee-ccf0-78ee-3f83573b23a4]
2026-12-22T19:28:57.3162769Z 
2026-12-22T19:28:57.3163427Z Changes to Outputs:
2026-12-22T19:28:57.3163695Z   ~ log_consulta_tag = <<-EOT
2026-12-22T19:28:57.3163954Z         Response: <Response [201]>
2026-12-22T19:28:57.3164457Z         Autenticação realizada com sucesso v-center
2026-12-22T19:28:57.3164665Z         Response: <Response [200]>
2026-12-22T19:28:57.3164989Z       -  Headers:  {'vmware-api-session-id': '53e068b28e6378ceb83fe82822b5e288'}
2026-12-22T19:28:57.3165343Z       +  Headers:  {'vmware-api-session-id': 'f84dc5449fea6801703492e07a357e1e'}
2026-12-22T19:28:57.3165548Z         Url Vcenter: 10.122.144.195
2026-12-22T19:28:57.3165789Z       - Total de Categorias encontradas: 495
2026-12-22T19:28:57.3166030Z       - Total de itens verificados: 495
2026-12-22T19:28:57.3166628Z       + Total de Categorias encontradas: 496
2026-12-22T19:28:57.3166887Z       + Total de itens verificados: 496
2026-12-22T19:28:57.3167239Z         Sistema não encontrada na categoria ADDR
2026-12-22T19:28:57.3167924Z     EOT
2026-12-22T19:28:57.3167985Z 
2026-12-22T19:28:57.3169376Z You can apply this plan to save these new output values to the Terraform
2026-12-22T19:28:57.3169720Z state, without changing any real infrastructure.
2026-12-22T19:28:57.3169818Z 
2026-12-22T19:28:57.3173229Z ─────────────────────────────────────────────────────────────────────────────
2026-12-22T19:28:57.3173395Z 
2026-12-22T19:28:57.3173592Z Saved the plan to: tfplan.binary
2026-12-22T19:28:57.3173691Z 
2026-12-22T19:28:57.3173901Z To perform exactly these actions, run the following command to apply:
2026-12-22T19:28:57.3174107Z     terraform apply "tfplan.binary"
2026-12-22T19:29:00.3540397Z data.vsphere_datacenter.dc: Reading...
2026-12-22T19:29:00.3541033Z data.vsphere_folder.folder: Reading...
2026-12-22T19:29:00.3542028Z data.vsphere_tag_category.addr: Reading...
2026-12-22T19:29:00.3621671Z data.vsphere_folder.folder: Read complete after 0s [id=group-v22]
2026-12-22T19:29:00.7888926Z data.vsphere_tag_category.addr: Read complete after 1s [id=urn:vmomi:InventoryServiceCategory:40fbf91f-3227-40d6-9785-a481d122536e:GLOBAL]
2026-12-22T19:29:00.7906306Z data.external.consulta_tag: Reading...
2026-12-22T19:29:00.8405504Z data.vsphere_datacenter.dc: Read complete after 1s [id=datacenter-21]
2026-12-22T19:29:01.0978653Z data.vsphere_compute_cluster.cluster: Reading...
2026-12-22T19:29:01.0978979Z data.vsphere_datastore.datastore: Reading...
2026-12-22T19:29:01.1003828Z data.vsphere_network.network: Reading...
2026-12-22T19:29:01.1015353Z data.vsphere_resource_pool.pool: Reading...
2026-12-22T19:29:01.1015692Z data.vsphere_network.network_bck_1: Reading...
2026-12-22T19:29:01.1026030Z data.vsphere_network.network_bck: Reading...
2026-12-22T19:29:01.1026395Z data.vsphere_virtual_machine.template: Reading...
2026-12-22T19:29:01.1327484Z data.vsphere_network.network_bck_1: Read complete after 0s [id=dvportgroup-1065714]
2026-12-22T19:29:01.1340101Z data.vsphere_resource_pool.pool: Read complete after 0s [id=resgroup-1062077]
2026-12-22T19:29:01.1354238Z data.vsphere_network.network_bck: Read complete after 0s [id=dvportgroup-72342]
2026-12-22T19:29:01.1354804Z data.vsphere_network.network: Read complete after 0s [id=dvportgroup-68733]
2026-12-22T19:29:01.1472689Z data.vsphere_compute_cluster.cluster: Read complete after 0s [id=domain-c710514]
2026-12-22T19:29:01.1724906Z data.vsphere_datastore.datastore: Read complete after 0s [id=datastore-829894]
2026-12-22T19:29:02.8932134Z data.vsphere_virtual_machine.template: Read complete after 2s [id=421db2e5-609b-9fb9-42a5-762f8a428f48]
2026-12-22T19:29:06.9637518Z data.external.consulta_tag: Read complete after 6s [id=-]
2026-12-22T19:29:06.9739829Z vsphere_virtual_machine.vm["caddeapllx981.agil.nprd.caixa.gov.br"]: Refreshing state... [id=420284bd-60ee-ccf0-78ee-3f83573b23a4]
2026-12-22T19:29:07.1289125Z 
2026-12-22T19:29:07.1289757Z Changes to Outputs:
2026-12-22T19:29:07.1289957Z   ~ log_consulta_tag = <<-EOT
2026-12-22T19:29:07.1290172Z         Response: <Response [201]>
2026-12-22T19:29:07.1290576Z         Autenticação realizada com sucesso v-center
2026-12-22T19:29:07.1290783Z         Response: <Response [200]>
2026-12-22T19:29:07.1291077Z       -  Headers:  {'vmware-api-session-id': '53e068b28e6378ceb83fe82822b5e288'}
2026-12-22T19:29:07.1291400Z       +  Headers:  {'vmware-api-session-id': '77b34d760f8c549796cfcf33f2208a2a'}
2026-12-22T19:29:07.1291618Z         Url Vcenter: 10.122.144.195
2026-12-22T19:29:07.1291849Z       - Total de Categorias encontradas: 495
2026-12-22T19:29:07.1292221Z       - Total de itens verificados: 495
2026-12-22T19:29:07.1292429Z       + Total de Categorias encontradas: 496
2026-12-22T19:29:07.1292623Z       + Total de itens verificados: 496
2026-12-22T19:29:07.1292868Z         Sistema não encontrada na categoria ADDR
2026-12-22T19:29:07.1293046Z     EOT
2026-12-22T19:29:07.1294350Z 
2026-12-22T19:29:07.1294575Z You can apply this plan to save these new output values to the Terraform
2026-12-22T19:29:07.1294802Z state, without changing any real infrastructure.
2026-12-22T19:29:07.5448945Z 
2026-12-22T19:29:07.5449803Z Apply complete! Resources: 0 added, 0 changed, 0 destroyed.
2026-12-22T19:29:07.5449968Z 
2026-12-22T19:29:07.5450235Z Outputs:
2026-12-22T19:29:07.5450335Z 
2026-12-22T19:29:07.5450599Z log_consulta_tag = <<EOT
2026-12-22T19:29:07.5450860Z Response: <Response [201]>
2026-12-22T19:29:07.5451392Z Autenticação realizada com sucesso v-center
2026-12-22T19:29:07.5451717Z Response: <Response [200]>
2026-12-22T19:29:07.5452335Z  Headers:  {'vmware-api-session-id': '77b34d760f8c549796cfcf33f2208a2a'}
2026-12-22T19:29:07.5452669Z Url Vcenter: 10.122.144.195
2026-12-22T19:29:07.5452904Z Total de Categorias encontradas: 496
2026-12-22T19:29:07.5453102Z Total de itens verificados: 496
2026-12-22T19:29:07.5453351Z Sistema não encontrada na categoria ADDR
2026-12-22T19:29:07.5453523Z EOT
2026-12-22T19:29:07.5563120Z ##[section]Finishing: Terraform apply



2026-12-22T19:29:07.5615270Z ##[section]Starting: Definir size como executado
2026-12-22T19:29:07.5619588Z ==============================================================================
2026-12-22T19:29:07.5619697Z Task         : Bash
2026-12-22T19:29:07.5619777Z Description  : Run a Bash script on macOS, Linux, or Windows
2026-12-22T19:29:07.5619871Z Version      : 3.227.0
2026-12-22T19:29:07.5619947Z Author       : Microsoft Corporation
2026-12-22T19:29:07.5620032Z Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/utility/bash
2026-12-22T19:29:07.5620244Z ==============================================================================
2026-12-22T19:29:07.7248056Z Generating script.
2026-12-22T19:29:07.7263280Z ========================== Starting Command Output ===========================
2026-12-22T19:29:07.7273650Z [command]/bin/bash /opt/ads-agent/_work/_temp/26716aa4-7ea5-4c81-8680-b3406f8fd118.sh
2026-12-22T19:29:07.7374825Z ++ echo _SIFES-internet
2026-12-22T19:29:07.7375188Z ++ sed s/_//
2026-12-22T19:29:07.7394739Z + REPO=SIFES-internet
2026-12-22T19:29:07.7398404Z ++ tf_var_quant
2026-12-22T19:29:07.7402845Z /opt/ads-agent/_work/_temp/26716aa4-7ea5-4c81-8680-b3406f8fd118.sh: line 4: tf_var_quant: comando não encontrado
2026-12-22T19:29:07.7405849Z + ansible-playbook /opt/ads-agent/_work/r19822/a/esteira-jboss-vm-v2/site.yml --tags size_executado -e sistema_ambiente=des -e sistema_nome=sifes-internet -e site=ctc_nprd -e quantidade_vm= -e centralizadora_operacoes=7259 -e centralizadora_desenvolvimento=7390 -e default_working_directory_tfs=/opt/ads-agent/_work/r19822/a -e build_repository_name_tfs=SIFES-internet
2026-12-22T19:29:10.3553657Z 
2026-12-22T19:29:10.3555202Z PLAY [local] *******************************************************************
2026-12-22T19:29:10.4222804Z 
2026-12-22T19:29:10.4223514Z PLAY [Configurando o DNS] ******************************************************
2026-12-22T19:29:10.6302966Z 
2026-12-22T19:29:10.6304476Z PLAY [local] *******************************************************************
2026-12-22T19:29:10.6347408Z 
2026-12-22T19:29:10.6348008Z PLAY [Verificando serviços] ****************************************************
2026-12-22T19:29:10.6459618Z 
2026-12-22T19:29:10.6460336Z PLAY [Configuração LDAP] *******************************************************
2026-12-22T19:29:10.6492532Z [WARNING]: Found variable using reserved name: when
2026-12-22T19:29:10.6512107Z 
2026-12-22T19:29:10.6513013Z PLAY [jboss] *******************************************************************
2026-12-22T19:29:10.6616732Z 
2026-12-22T19:29:10.6617405Z PLAY [Stack Jboss] *************************************************************
2026-12-22T19:29:10.6905979Z Tuesday 22 December 2026  16:29:10 -0300 (0:00:00.406)       0:00:00.406 ****** 
2026-12-22T19:29:12.9849243Z [WARNING]: Unhandled error in Python interpreter discovery for host
2026-12-22T19:29:12.9849655Z caddeapllx981.agil.nprd.caixa.gov.br: Invalid/incorrect username/password.
2026-12-22T19:29:12.9849915Z Skipping remaining 3 retries to prevent account lockout: Warning: Permanently
2026-12-22T19:29:12.9850400Z added '10.116.194.209' (ECDSA) to the list of known hosts.  Permission denied,
2026-12-22T19:29:12.9850610Z please try again.
2026-12-22T19:29:15.0226901Z 
2026-12-22T19:29:15.0228193Z TASK [Verifica ser o Jboss já foi instalado] ***********************************
2026-12-22T19:29:15.0228954Z fatal: [caddeapllx981.agil.nprd.caixa.gov.br]: UNREACHABLE! => {"changed": false, "msg": "Invalid/incorrect username/password. Skipping remaining 3 retries to prevent account lockout: Warning: Permanently added '10.116.194.209' (ECDSA) to the list of known hosts.\r\nPermission denied, please try again.", "unreachable": true}
2026-12-22T19:29:15.0233568Z 
2026-12-22T19:29:15.0233900Z PLAY RECAP *********************************************************************
2026-12-22T19:29:15.0234194Z caddeapllx981.agil.nprd.caixa.gov.br : ok=0    changed=0    unreachable=1    failed=0    skipped=0    rescued=0    ignored=0   
2026-12-22T19:29:15.0234314Z 
2026-12-22T19:29:15.0236046Z Tuesday 22 December 2026  16:29:15 -0300 (0:00:04.333)       0:00:04.739 ****** 
2026-12-22T19:29:15.0236297Z =============================================================================== 
2026-12-22T19:29:15.0236946Z Verifica ser o Jboss já foi instalado ----------------------------------- 4.33s
2026-12-22T19:29:15.0237207Z Playbook run took 0 days, 0 hours, 0 minutes, 4 seconds
2026-12-22T19:29:15.0951498Z ##[error]Bash exited with code '4'.
2026-12-22T19:29:15.0988091Z ##[warning]RetryHelper encountered task failure, will retry (attempt #: 1 out of 5) after 1000 ms
2026-12-22T19:29:16.2058087Z Generating script.
2026-12-22T19:29:16.2071390Z ========================== Starting Command Output ===========================
2026-12-22T19:29:16.2083416Z [command]/bin/bash /opt/ads-agent/_work/_temp/5d4a828c-ba17-4d55-a9a6-ed2e0fdecb98.sh
2026-12-22T19:29:16.2182032Z ++ echo _SIFES-internet
2026-12-22T19:29:16.2182288Z ++ sed s/_//
2026-12-22T19:29:16.2193620Z + REPO=SIFES-internet
2026-12-22T19:29:16.2197207Z ++ tf_var_quant
2026-12-22T19:29:16.2202008Z /opt/ads-agent/_work/_temp/5d4a828c-ba17-4d55-a9a6-ed2e0fdecb98.sh: line 4: tf_var_quant: comando não encontrado
2026-12-22T19:29:16.2204106Z + ansible-playbook /opt/ads-agent/_work/r19822/a/esteira-jboss-vm-v2/site.yml --tags size_executado -e sistema_ambiente=des -e sistema_nome=sifes-internet -e site=ctc_nprd -e quantidade_vm= -e centralizadora_operacoes=7259 -e centralizadora_desenvolvimento=7390 -e default_working_directory_tfs=/opt/ads-agent/_work/r19822/a -e build_repository_name_tfs=SIFES-internet
2026-12-22T19:29:18.8329980Z 
2026-12-22T19:29:18.8330949Z PLAY [local] *******************************************************************
2026-12-22T19:29:18.8939354Z 
2026-12-22T19:29:18.8939982Z PLAY [Configurando o DNS] ******************************************************
2026-12-22T19:29:19.1299652Z 
2026-12-22T19:29:19.1300272Z PLAY [local] *******************************************************************
2026-12-22T19:29:19.1343818Z 
2026-12-22T19:29:19.1344751Z PLAY [Verificando serviços] ****************************************************
2026-12-22T19:29:19.1446717Z 
2026-12-22T19:29:19.1448086Z PLAY [Configuração LDAP] *******************************************************
2026-12-22T19:29:19.1479420Z [WARNING]: Found variable using reserved name: when
2026-12-22T19:29:19.1499461Z 
2026-12-22T19:29:19.1499766Z PLAY [jboss] *******************************************************************
2026-12-22T19:29:19.1589645Z 
2026-12-22T19:29:19.1590344Z PLAY [Stack Jboss] *************************************************************
2026-12-22T19:29:19.1865996Z Tuesday 22 December 2026  16:29:19 -0300 (0:00:00.417)       0:00:00.417 ****** 
2026-12-22T19:29:21.5965931Z [WARNING]: Unhandled error in Python interpreter discovery for host
2026-12-22T19:29:21.5966397Z caddeapllx981.agil.nprd.caixa.gov.br: Invalid/incorrect username/password.
2026-12-22T19:29:21.5966764Z Skipping remaining 3 retries to prevent account lockout: Warning: Permanently
2026-12-22T19:29:21.5967447Z added '10.116.194.209' (ECDSA) to the list of known hosts.  Permission denied,
2026-12-22T19:29:21.5967737Z please try again.
2026-12-22T19:29:23.7697360Z 
2026-12-22T19:29:23.7698397Z TASK [Verifica ser o Jboss já foi instalado] ***********************************
2026-12-22T19:29:23.7699237Z fatal: [caddeapllx981.agil.nprd.caixa.gov.br]: UNREACHABLE! => {"changed": false, "msg": "Invalid/incorrect username/password. Skipping remaining 3 retries to prevent account lockout: Warning: Permanently added '10.116.194.209' (ECDSA) to the list of known hosts.\r\nPermission denied, please try again.", "unreachable": true}
2026-12-22T19:29:23.7707195Z 
2026-12-22T19:29:23.7707784Z PLAY RECAP *********************************************************************
2026-12-22T19:29:23.7708078Z caddeapllx981.agil.nprd.caixa.gov.br : ok=0    changed=0    unreachable=1    failed=0    skipped=0    rescued=0    ignored=0   
2026-12-22T19:29:23.7708222Z 
2026-12-22T19:29:23.7708613Z Tuesday 22 December 2026  16:29:23 -0300 (0:00:04.584)       0:00:05.002 ****** 
2026-12-22T19:29:23.7709312Z =============================================================================== 
2026-12-22T19:29:23.7709628Z Verifica ser o Jboss já foi instalado ----------------------------------- 4.58s
2026-12-22T19:29:23.7711464Z Playbook run took 0 days, 0 hours, 0 minutes, 4 seconds
2026-12-22T19:29:23.8433937Z ##[error]Bash exited with code '4'.
2026-12-22T19:29:23.8470874Z ##[warning]RetryHelper encountered task failure, will retry (attempt #: 2 out of 5) after 4000 ms
2026-12-22T19:29:27.9550747Z Generating script.
2026-12-22T19:29:27.9562957Z ========================== Starting Command Output ===========================
2026-12-22T19:29:27.9574565Z [command]/bin/bash /opt/ads-agent/_work/_temp/65eda417-6fa3-4514-91bd-e5cdb9493c2a.sh
2026-12-22T19:29:27.9668285Z ++ echo _SIFES-internet
2026-12-22T19:29:27.9668533Z ++ sed s/_//
2026-12-22T19:29:27.9691758Z + REPO=SIFES-internet
2026-12-22T19:29:27.9693905Z ++ tf_var_quant
2026-12-22T19:29:27.9698350Z /opt/ads-agent/_work/_temp/65eda417-6fa3-4514-91bd-e5cdb9493c2a.sh: line 4: tf_var_quant: comando não encontrado
2026-12-22T19:29:27.9701506Z + ansible-playbook /opt/ads-agent/_work/r19822/a/esteira-jboss-vm-v2/site.yml --tags size_executado -e sistema_ambiente=des -e sistema_nome=sifes-internet -e site=ctc_nprd -e quantidade_vm= -e centralizadora_operacoes=7259 -e centralizadora_desenvolvimento=7390 -e default_working_directory_tfs=/opt/ads-agent/_work/r19822/a -e build_repository_name_tfs=SIFES-internet
2026-12-22T19:29:30.5379924Z 
2026-12-22T19:29:30.5380732Z PLAY [local] *******************************************************************
2026-12-22T19:29:30.5993430Z 
2026-12-22T19:29:30.5994064Z PLAY [Configurando o DNS] ******************************************************
2026-12-22T19:29:30.8052267Z 
2026-12-22T19:29:30.8052916Z PLAY [local] *******************************************************************
2026-12-22T19:29:30.8095714Z 
2026-12-22T19:29:30.8096865Z PLAY [Verificando serviços] ****************************************************
2026-12-22T19:29:30.8203155Z 
2026-12-22T19:29:30.8204421Z PLAY [Configuração LDAP] *******************************************************
2026-12-22T19:29:30.8238632Z [WARNING]: Found variable using reserved name: when
2026-12-22T19:29:30.8258290Z 
2026-12-22T19:29:30.8258701Z PLAY [jboss] *******************************************************************
2026-12-22T19:29:30.8344456Z 
2026-12-22T19:29:30.8345069Z PLAY [Stack Jboss] *************************************************************
2026-12-22T19:29:30.8612149Z Tuesday 22 December 2026  16:29:30 -0300 (0:00:00.386)       0:00:00.386 ****** 
2026-12-22T19:29:33.2141779Z [WARNING]: Unhandled error in Python interpreter discovery for host
2026-12-22T19:29:33.2142252Z caddeapllx981.agil.nprd.caixa.gov.br: Invalid/incorrect username/password.
2026-12-22T19:29:33.2142502Z Skipping remaining 3 retries to prevent account lockout: Warning: Permanently
2026-12-22T19:29:33.2142988Z added '10.116.194.209' (ECDSA) to the list of known hosts.  Permission denied,
2026-12-22T19:29:33.2143201Z please try again.
2026-12-22T19:29:35.3297409Z 
2026-12-22T19:29:35.3298342Z TASK [Verifica ser o Jboss já foi instalado] ***********************************
2026-12-22T19:29:35.3298992Z fatal: [caddeapllx981.agil.nprd.caixa.gov.br]: UNREACHABLE! => {"changed": false, "msg": "Invalid/incorrect username/password. Skipping remaining 3 retries to prevent account lockout: Warning: Permanently added '10.116.194.209' (ECDSA) to the list of known hosts.\r\nPermission denied, please try again.", "unreachable": true}
2026-12-22T19:29:35.3305426Z 
2026-12-22T19:29:35.3305647Z PLAY RECAP *********************************************************************
2026-12-22T19:29:35.3305993Z caddeapllx981.agil.nprd.caixa.gov.br : ok=0    changed=0    unreachable=1    failed=0    skipped=0    rescued=0    ignored=0   
2026-12-22T19:29:35.3306127Z 
2026-12-22T19:29:35.3307497Z Tuesday 22 December 2026  16:29:35 -0300 (0:00:04.469)       0:00:04.856 ****** 
2026-12-22T19:29:35.3308145Z =============================================================================== 
2026-12-22T19:29:35.3308457Z Verifica ser o Jboss já foi instalado ----------------------------------- 4.47s
2026-12-22T19:29:35.3308701Z Playbook run took 0 days, 0 hours, 0 minutes, 4 seconds
2026-12-22T19:29:35.4067583Z ##[error]Bash exited with code '4'.
2026-12-22T19:29:35.4103345Z ##[warning]RetryHelper encountered task failure, will retry (attempt #: 3 out of 5) after 9000 ms
2026-12-22T19:29:44.5254075Z Generating script.
2026-12-22T19:29:44.5268337Z ========================== Starting Command Output ===========================
2026-12-22T19:29:44.5281099Z [command]/bin/bash /opt/ads-agent/_work/_temp/e1946bd9-4fd5-4b9c-8f45-ca7f6eeb75a1.sh
2026-12-22T19:29:44.5380866Z ++ echo _SIFES-internet
2026-12-22T19:29:44.5381140Z ++ sed s/_//
2026-12-22T19:29:44.5403168Z + REPO=SIFES-internet
2026-12-22T19:29:44.5406389Z ++ tf_var_quant
2026-12-22T19:29:44.5410323Z /opt/ads-agent/_work/_temp/e1946bd9-4fd5-4b9c-8f45-ca7f6eeb75a1.sh: line 4: tf_var_quant: comando não encontrado
2026-12-22T19:29:44.5412615Z + ansible-playbook /opt/ads-agent/_work/r19822/a/esteira-jboss-vm-v2/site.yml --tags size_executado -e sistema_ambiente=des -e sistema_nome=sifes-internet -e site=ctc_nprd -e quantidade_vm= -e centralizadora_operacoes=7259 -e centralizadora_desenvolvimento=7390 -e default_working_directory_tfs=/opt/ads-agent/_work/r19822/a -e build_repository_name_tfs=SIFES-internet
2026-12-22T19:29:47.1822634Z 
2026-12-22T19:29:47.1823267Z PLAY [local] *******************************************************************
2026-12-22T19:29:47.2439823Z 
2026-12-22T19:29:47.2441078Z PLAY [Configurando o DNS] ******************************************************
2026-12-22T19:29:47.4805827Z 
2026-12-22T19:29:47.4807073Z PLAY [local] *******************************************************************
2026-12-22T19:29:47.4846689Z 
2026-12-22T19:29:47.4847476Z PLAY [Verificando serviços] ****************************************************
2026-12-22T19:29:47.4950474Z 
2026-12-22T19:29:47.4951303Z PLAY [Configuração LDAP] *******************************************************
2026-12-22T19:29:47.4984395Z [WARNING]: Found variable using reserved name: when
2026-12-22T19:29:47.5002085Z 
2026-12-22T19:29:47.5002333Z PLAY [jboss] *******************************************************************
2026-12-22T19:29:47.5087841Z 
2026-12-22T19:29:47.5088346Z PLAY [Stack Jboss] *************************************************************
2026-12-22T19:29:47.5348214Z Tuesday 22 December 2026  16:29:47 -0300 (0:00:00.417)       0:00:00.417 ****** 
2026-12-22T19:29:49.5566967Z [WARNING]: Unhandled error in Python interpreter discovery for host
2026-12-22T19:29:49.5567301Z caddeapllx981.agil.nprd.caixa.gov.br: Invalid/incorrect username/password.
2026-12-22T19:29:49.5567544Z Skipping remaining 3 retries to prevent account lockout: Warning: Permanently
2026-12-22T19:29:49.5568294Z added '10.116.194.209' (ECDSA) to the list of known hosts.  Permission denied,
2026-12-22T19:29:49.5568633Z please try again.
2026-12-22T19:29:51.9060677Z 
2026-12-22T19:29:51.9061807Z TASK [Verifica ser o Jboss já foi instalado] ***********************************
2026-12-22T19:29:51.9062906Z fatal: [caddeapllx981.agil.nprd.caixa.gov.br]: UNREACHABLE! => {"changed": false, "msg": "Invalid/incorrect username/password. Skipping remaining 3 retries to prevent account lockout: Warning: Permanently added '10.116.194.209' (ECDSA) to the list of known hosts.\r\nPermission denied, please try again.", "unreachable": true}
2026-12-22T19:29:51.9067289Z 
2026-12-22T19:29:51.9068254Z PLAY RECAP *********************************************************************
2026-12-22T19:29:51.9068605Z caddeapllx981.agil.nprd.caixa.gov.br : ok=0    changed=0    unreachable=1    failed=0    skipped=0    rescued=0    ignored=0   
2026-12-22T19:29:51.9068743Z 
2026-12-22T19:29:51.9069346Z Tuesday 22 December 2026  16:29:51 -0300 (0:00:04.372)       0:00:04.789 ****** 
2026-12-22T19:29:51.9070047Z =============================================================================== 
2026-12-22T19:29:51.9070382Z Verifica ser o Jboss já foi instalado ----------------------------------- 4.37s
2026-12-22T19:29:51.9070624Z Playbook run took 0 days, 0 hours, 0 minutes, 4 seconds
2026-12-22T19:29:51.9772599Z ##[error]Bash exited with code '4'.
2026-12-22T19:29:51.9811684Z ##[warning]RetryHelper encountered task failure, will retry (attempt #: 4 out of 5) after 16000 ms
2026-12-22T19:30:08.0970983Z Generating script.
2026-12-22T19:30:08.0987537Z ========================== Starting Command Output ===========================
2026-12-22T19:30:08.0997838Z [command]/bin/bash /opt/ads-agent/_work/_temp/2e490228-1acc-433c-bb8b-c3905f5779ed.sh
2026-12-22T19:30:08.1092412Z ++ echo _SIFES-internet
2026-12-22T19:30:08.1092661Z ++ sed s/_//
2026-12-22T19:30:08.1118729Z + REPO=SIFES-internet
2026-12-22T19:30:08.1122414Z ++ tf_var_quant
2026-12-22T19:30:08.1126935Z /opt/ads-agent/_work/_temp/2e490228-1acc-433c-bb8b-c3905f5779ed.sh: line 4: tf_var_quant: comando não encontrado
2026-12-22T19:30:08.1128943Z + ansible-playbook /opt/ads-agent/_work/r19822/a/esteira-jboss-vm-v2/site.yml --tags size_executado -e sistema_ambiente=des -e sistema_nome=sifes-internet -e site=ctc_nprd -e quantidade_vm= -e centralizadora_operacoes=7259 -e centralizadora_desenvolvimento=7390 -e default_working_directory_tfs=/opt/ads-agent/_work/r19822/a -e build_repository_name_tfs=SIFES-internet
2026-12-22T19:30:10.8173908Z 
2026-12-22T19:30:10.8174591Z PLAY [local] *******************************************************************
2026-12-22T19:30:10.8829907Z 
2026-12-22T19:30:10.8831116Z PLAY [Configurando o DNS] ******************************************************
2026-12-22T19:30:11.1428195Z 
2026-12-22T19:30:11.1429012Z PLAY [local] *******************************************************************
2026-12-22T19:30:11.1470974Z 
2026-12-22T19:30:11.1472124Z PLAY [Verificando serviços] ****************************************************
2026-12-22T19:30:11.1589710Z 
2026-12-22T19:30:11.1591349Z PLAY [Configuração LDAP] *******************************************************
2026-12-22T19:30:11.1622363Z [WARNING]: Found variable using reserved name: when
2026-12-22T19:30:11.1639640Z 
2026-12-22T19:30:11.1640685Z PLAY [jboss] *******************************************************************
2026-12-22T19:30:11.1731340Z 
2026-12-22T19:30:11.1732092Z PLAY [Stack Jboss] *************************************************************
2026-12-22T19:30:11.2019413Z Tuesday 22 December 2026  16:30:11 -0300 (0:00:00.449)       0:00:00.449 ****** 
2026-12-22T19:30:13.0841637Z [WARNING]: Unhandled error in Python interpreter discovery for host
2026-12-22T19:30:13.0842398Z caddeapllx981.agil.nprd.caixa.gov.br: Invalid/incorrect username/password.
2026-12-22T19:30:13.0842753Z Skipping remaining 3 retries to prevent account lockout: Warning: Permanently
2026-12-22T19:30:13.0843335Z added '10.116.194.209' (ECDSA) to the list of known hosts.  Permission denied,
2026-12-22T19:30:13.0843658Z please try again.
2026-12-22T19:30:15.3553524Z 
2026-12-22T19:30:15.3554613Z TASK [Verifica ser o Jboss já foi instalado] ***********************************
2026-12-22T19:30:15.3555527Z fatal: [caddeapllx981.agil.nprd.caixa.gov.br]: UNREACHABLE! => {"changed": false, "msg": "Invalid/incorrect username/password. Skipping remaining 3 retries to prevent account lockout: Warning: Permanently added '10.116.194.209' (ECDSA) to the list of known hosts.\r\nPermission denied, please try again.", "unreachable": true}
2026-12-22T19:30:15.3562589Z 
2026-12-22T19:30:15.3563183Z PLAY RECAP *********************************************************************
2026-12-22T19:30:15.3563555Z caddeapllx981.agil.nprd.caixa.gov.br : ok=0    changed=0    unreachable=1    failed=0    skipped=0    rescued=0    ignored=0   
2026-12-22T19:30:15.3563724Z 
2026-12-22T19:30:15.3564533Z Tuesday 22 December 2026  16:30:15 -0300 (0:00:04.154)       0:00:04.604 ****** 
2026-12-22T19:30:15.3565410Z =============================================================================== 
2026-12-22T19:30:15.3565852Z Verifica ser o Jboss já foi instalado ----------------------------------- 4.15s
2026-12-22T19:30:15.3566164Z Playbook run took 0 days, 0 hours, 0 minutes, 4 seconds
2026-12-22T19:30:15.4331049Z ##[error]Bash exited with code '4'.
2026-12-22T19:30:15.4369335Z ##[warning]RetryHelper encountered task failure, will retry (attempt #: 5 out of 5) after 25000 ms
2026-12-22T19:30:40.5498985Z Generating script.
2026-12-22T19:30:40.5515851Z ========================== Starting Command Output ===========================
2026-12-22T19:30:40.5528450Z [command]/bin/bash /opt/ads-agent/_work/_temp/e8b7e5b7-87e0-4bff-9477-0ad4c219f122.sh
2026-12-22T19:30:40.5632960Z ++ echo _SIFES-internet
2026-12-22T19:30:40.5633224Z ++ sed s/_//
2026-12-22T19:30:40.5655265Z + REPO=SIFES-internet
2026-12-22T19:30:40.5656951Z ++ tf_var_quant
2026-12-22T19:30:40.5661738Z /opt/ads-agent/_work/_temp/e8b7e5b7-87e0-4bff-9477-0ad4c219f122.sh: line 4: tf_var_quant: comando não encontrado
2026-12-22T19:30:40.5664478Z + ansible-playbook /opt/ads-agent/_work/r19822/a/esteira-jboss-vm-v2/site.yml --tags size_executado -e sistema_ambiente=des -e sistema_nome=sifes-internet -e site=ctc_nprd -e quantidade_vm= -e centralizadora_operacoes=7259 -e centralizadora_desenvolvimento=7390 -e default_working_directory_tfs=/opt/ads-agent/_work/r19822/a -e build_repository_name_tfs=SIFES-internet
2026-12-22T19:30:43.1390764Z 
2026-12-22T19:30:43.1391427Z PLAY [local] *******************************************************************
2026-12-22T19:30:43.2030659Z 
2026-12-22T19:30:43.2031299Z PLAY [Configurando o DNS] ******************************************************
2026-12-22T19:30:43.4252811Z 
2026-12-22T19:30:43.4253837Z PLAY [local] *******************************************************************
2026-12-22T19:30:43.4299055Z 
2026-12-22T19:30:43.4300054Z PLAY [Verificando serviços] ****************************************************
2026-12-22T19:30:43.4406014Z 
2026-12-22T19:30:43.4406867Z PLAY [Configuração LDAP] *******************************************************
2026-12-22T19:30:43.4438109Z [WARNING]: Found variable using reserved name: when
2026-12-22T19:30:43.4456745Z 
2026-12-22T19:30:43.4458020Z PLAY [jboss] *******************************************************************
2026-12-22T19:30:43.4541355Z 
2026-12-22T19:30:43.4542860Z PLAY [Stack Jboss] *************************************************************
2026-12-22T19:30:43.4807907Z Tuesday 22 December 2026  16:30:43 -0300 (0:00:00.407)       0:00:00.407 ****** 
2026-12-22T19:30:46.0710216Z [WARNING]: Unhandled error in Python interpreter discovery for host
2026-12-22T19:30:46.0710617Z caddeapllx981.agil.nprd.caixa.gov.br: Invalid/incorrect username/password.
2026-12-22T19:30:46.0710879Z Skipping remaining 3 retries to prevent account lockout: Warning: Permanently
2026-12-22T19:30:46.0711337Z added '10.116.194.209' (ECDSA) to the list of known hosts.  Permission denied,
2026-12-22T19:30:46.0711675Z please try again.
2026-12-22T19:30:47.5394202Z 
2026-12-22T19:30:47.5395062Z TASK [Verifica ser o Jboss já foi instalado] ***********************************
2026-12-22T19:30:47.5395690Z fatal: [caddeapllx981.agil.nprd.caixa.gov.br]: UNREACHABLE! => {"changed": false, "msg": "Invalid/incorrect username/password. Skipping remaining 3 retries to prevent account lockout: Warning: Permanently added '10.116.194.209' (ECDSA) to the list of known hosts.\r\nPermission denied, please try again.", "unreachable": true}
2026-12-22T19:30:47.5402489Z 
2026-12-22T19:30:47.5403280Z PLAY RECAP *********************************************************************
2026-12-22T19:30:47.5403614Z caddeapllx981.agil.nprd.caixa.gov.br : ok=0    changed=0    unreachable=1    failed=0    skipped=0    rescued=0    ignored=0   
2026-12-22T19:30:47.5403741Z 
2026-12-22T19:30:47.5404434Z Tuesday 22 December 2026  16:30:47 -0300 (0:00:04.060)       0:00:04.467 ****** 
2026-12-22T19:30:47.5404694Z =============================================================================== 
2026-12-22T19:30:47.5405633Z Verifica ser o Jboss já foi instalado ----------------------------------- 4.06s
2026-12-22T19:30:47.5405863Z Playbook run took 0 days, 0 hours, 0 minutes, 4 seconds
2026-12-22T19:30:47.6095904Z ##[error]Bash exited with code '4'.
2026-12-22T19:30:47.6144177Z ##[section]Finishing: Definir size como executado



Skip to main content
projetos
/
Caixa
/
Pipelines
/
Releases
/
SIFES-internet
Search








All pipelines

SIFES

SIFES-internet
Predefined variables
Filter by keywords
Scope


ambiente
PRD
CGC_UNIDADE_DES
7390
CGC_UNIDADE_OPS
7259
DB_PASSWORD
********

DEPLOY
sample-jmeter
http_context_additional
http_context_default
fes-web

http_sso
no
is_destroy
NAMESPACE
jmeter
OKD_API
https://25.128.0.1:443
OKD_INSECURE
true
OKD_TOKEN
********
produto_nome_vm
Jboss EAP
produto_versao_vm
7.1
sistema_ambiente
des
sistema_ambiente
tqs
sistema_ambiente
hmp
sistema_ambiente
prd
sistema_nome
sifes-internet
site
ctc_nprd
site
ctc_npcn
tf_var_template_name
eap71-jdk8-apache24-rhel79-v019
tf_var_template_name
eap71-jdk8-apache24-rhel79-v019
tf_var_template_name
eap71-jdk8-apache24-rhel79-v012_CLONE
tf_var_template_name
eap71-jdk8-apache24-rhel79-v012_CLONE
URL_ALIAS
sifes-internet.esteiras.des.caixa
URL_ALIAS
sifes-internet.esteiras.tqs.caixa
URL_ALIAS
sifes-internet.esteiras.hmp.caixa
URL_ALIAS
sifes-internet.esteiras.caixa
URL_APM_SERVER
http://apm-server-devops.produtos.caixa
URL_CUSTOMIZADA
sifes-internet.esteiras.des.caixa
URL_CUSTOMIZADA
sifes-internet.esteiras.tqs.caixa
URL_CUSTOMIZADA
sifes-internet.esteiras.hmp.caixa
URL_CUSTOMIZADA
sifes-internet.esteiras.caixa
URL_DEPLOY
nexus.com
URL_REDIRECT
sifes-internet.esteiras.des.caixa
URL_REDIRECT
sifes-internet.esteiras.tqs.caixa
URL_REDIRECT
sifes-internet.esteiras.hmp.caixa
URL_REDIRECT
fies.caixa.gov.br
URL_REWRITE
fies\.caixa\.gov\.br
URL_REWRITE
sifes-internet\.esteiras\.des\.caixa
URL_REWRITE
sifes-internet\.esteiras\.tqs\.caixa
URL_REWRITE
sifes-internet\.esteiras\.hmp\.caixa
USE_WMQ
no
VERSAO
$(Build.BuildNumber)
vm_destroy_before_create

vm_servers_recreate

Showing filters 1 through 2

Showing 26 deployments

Showing filters 1 through 2

Showing filters 1 through 2

Expanded

Collapsed

Expanded

Collapsed

Expanded

Collapsed

Variable name is required

Expanded

Collapsed

Row 2

Showing filters 1 through 2




