2026-12-21T17:39:47.5033558Z ##[section]Starting: Deploy Config no JBOSS
2026-12-21T17:39:47.5036711Z ==============================================================================
2026-12-21T17:39:47.5036803Z Task         : Bash
2026-12-21T17:39:47.5036849Z Description  : Run a Bash script on macOS, Linux, or Windows
2026-12-21T17:39:47.5036926Z Version      : 3.227.0
2026-12-21T17:39:47.5036974Z Author       : Microsoft Corporation
2026-12-21T17:39:47.5037030Z Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/utility/bash
2026-12-21T17:39:47.5037202Z ==============================================================================
2026-12-21T17:39:47.6308553Z Generating script.
2026-12-21T17:39:47.6322275Z ========================== Starting Command Output ===========================
2026-12-21T17:39:47.6329731Z [command]/bin/bash /opt/ads-agent/_work/_temp/2a3c4aac-c601-412f-9865-f469f426911a.sh
2026-12-21T17:39:47.6431525Z /opt/ads-agent/_work/_temp/2a3c4aac-c601-412f-9865-f469f426911a.sh: line 2: quantidade_vm: comando não encontrado
2026-12-21T17:39:47.6449863Z /opt/ads-agent/_work/_temp/2a3c4aac-c601-412f-9865-f469f426911a.sh: line 2: USE_WMQ: comando não encontrado
2026-12-21T17:39:49.9126397Z 
2026-12-21T17:39:49.9126935Z PLAY [local] *******************************************************************
2026-12-21T17:39:49.9655369Z 
2026-12-21T17:39:49.9656021Z PLAY [Configurando o DNS] ******************************************************
2026-12-21T17:39:50.1480358Z 
2026-12-21T17:39:50.1480802Z PLAY [local] *******************************************************************
2026-12-21T17:39:50.1514223Z 
2026-12-21T17:39:50.1514923Z PLAY [Verificando serviços] ****************************************************
2026-12-21T17:39:50.1605802Z 
2026-12-21T17:39:50.1606920Z PLAY [Configuração LDAP] *******************************************************
2026-12-21T17:39:50.1637379Z [WARNING]: Found variable using reserved name: when
2026-12-21T17:39:50.1654000Z 
2026-12-21T17:39:50.1654565Z PLAY [jboss] *******************************************************************
2026-12-21T17:39:50.1730259Z 
2026-12-21T17:39:50.1730708Z PLAY [Stack Jboss] *************************************************************
2026-12-21T17:39:50.1974850Z Monday 21 December 2026  14:39:50 -0300 (0:00:00.346)       0:00:00.346 ******* 
2026-12-21T17:39:50.6684013Z 
2026-12-21T17:39:50.6684948Z TASK [Verifica ser o Jboss já foi instalado] ***********************************
2026-12-21T17:39:50.6686315Z [DEPRECATION WARNING]: Distribution rhel 9.3 on host 
2026-12-21T17:39:50.6686723Z caddeapllx2770.agil.nprd.caixa.gov.br should use /usr/libexec/platform-python, 
2026-12-21T17:39:50.6687161Z but is using /usr/bin/python for backward compatibility with prior Ansible 
2026-12-21T17:39:50.6687474Z releases. A future Ansible release will default to using the discovered 
2026-12-21T17:39:50.6687816Z platform python for this host. See https://docs.ansible.com/ansible/2.9/referen
2026-12-21T17:39:50.6688131Z ce_appendices/interpreter_discovery.html for more information. This feature 
2026-12-21T17:39:50.6688446Z will be removed in version 2.12. Deprecation warnings can be disabled by 
2026-12-21T17:39:50.6688726Z setting deprecation_warnings=False in ansible.cfg.
2026-12-21T17:39:50.6691279Z ok: [caddeapllx2770.agil.nprd.caixa.gov.br]
2026-12-21T17:39:50.6727762Z 
2026-12-21T17:39:50.6728237Z PLAY [jboss] *******************************************************************
2026-12-21T17:39:50.6851003Z Monday 21 December 2026  14:39:50 -0300 (0:00:00.487)       0:00:00.833 ******* 
2026-12-21T17:39:51.0800759Z 
2026-12-21T17:39:51.0801438Z TASK [Verifica se o arquivo nfs_config.json existe] ****************************
2026-12-21T17:39:51.0801732Z ok: [caddeapllx2770.agil.nprd.caixa.gov.br]
2026-12-21T17:39:51.0854981Z Monday 21 December 2026  14:39:51 -0300 (0:00:00.400)       0:00:01.234 ******* 
2026-12-21T17:39:51.6055725Z 
2026-12-21T17:39:51.6056279Z TASK [nfs : Remover arquivo exportado de volumes NFS stale] ********************
2026-12-21T17:39:51.6056844Z ok: [caddeapllx2770.agil.nprd.caixa.gov.br]
2026-12-21T17:39:51.6081397Z Monday 21 December 2026  14:39:51 -0300 (0:00:00.522)       0:00:01.756 ******* 
2026-12-21T17:39:51.6545309Z included: /opt/ads-agent/_work/r12843/a/esteira-jboss-vm-v2/roles/nfs/tasks/get_nfs.yml for caddeapllx2770.agil.nprd.caixa.gov.br
2026-12-21T17:39:51.6592073Z Monday 21 December 2026  14:39:51 -0300 (0:00:00.051)       0:00:01.808 ******* 
2026-12-21T17:39:51.7160674Z 
2026-12-21T17:39:51.7161443Z TASK [nfs : Criar variáveis] ***************************************************
2026-12-21T17:39:51.7161766Z ok: [caddeapllx2770.agil.nprd.caixa.gov.br]
2026-12-21T17:39:51.7203209Z Monday 21 December 2026  14:39:51 -0300 (0:00:00.061)       0:00:01.869 ******* 
2026-12-21T17:39:52.2159808Z 
2026-12-21T17:39:52.2160823Z TASK [nfs : Coletar variáveis de ambiente] *************************************
2026-12-21T17:39:52.2161295Z ok: [caddeapllx2770.agil.nprd.caixa.gov.br]
2026-12-21T17:39:52.2184709Z Monday 21 December 2026  14:39:52 -0300 (0:00:00.498)       0:00:02.367 ******* 
2026-12-21T17:39:52.2603363Z Monday 21 December 2026  14:39:52 -0300 (0:00:00.041)       0:00:02.408 ******* 
2026-12-21T17:39:52.3180126Z 
2026-12-21T17:39:52.3180895Z TASK [nfs : Criar variáveis] ***************************************************
2026-12-21T17:39:52.3181078Z ok: [caddeapllx2770.agil.nprd.caixa.gov.br]
2026-12-21T17:39:52.3230584Z Monday 21 December 2026  14:39:52 -0300 (0:00:00.062)       0:00:02.471 ******* 
2026-12-21T17:39:53.0407517Z 
2026-12-21T17:39:53.0408071Z TASK [nfs : execute montagem script] *******************************************
2026-12-21T17:39:53.0408264Z changed: [caddeapllx2770.agil.nprd.caixa.gov.br]
2026-12-21T17:39:53.0436859Z Monday 21 December 2026  14:39:53 -0300 (0:00:00.720)       0:00:03.192 ******* 
2026-12-21T17:39:53.0889163Z Monday 21 December 2026  14:39:53 -0300 (0:00:00.044)       0:00:03.237 ******* 
2026-12-21T17:39:53.1473564Z 
2026-12-21T17:39:53.1474218Z TASK [nfs : Normalize NFS keys] ************************************************
2026-12-21T17:39:53.1474441Z ok: [caddeapllx2770.agil.nprd.caixa.gov.br]
2026-12-21T17:39:53.1514002Z Monday 21 December 2026  14:39:53 -0300 (0:00:00.062)       0:00:03.300 ******* 
2026-12-21T17:39:53.1952600Z Monday 21 December 2026  14:39:53 -0300 (0:00:00.043)       0:00:03.343 ******* 
2026-12-21T17:39:53.2381552Z Monday 21 December 2026  14:39:53 -0300 (0:00:00.042)       0:00:03.386 ******* 
2026-12-21T17:39:53.2957257Z 
2026-12-21T17:39:53.2958046Z TASK [nfs : Parse JSON data from structured value] *****************************
2026-12-21T17:39:53.2958501Z ok: [caddeapllx2770.agil.nprd.caixa.gov.br]
2026-12-21T17:39:53.2987982Z Monday 21 December 2026  14:39:53 -0300 (0:00:00.060)       0:00:03.447 ******* 
2026-12-21T17:39:53.3431805Z Monday 21 December 2026  14:39:53 -0300 (0:00:00.044)       0:00:03.491 ******* 
2026-12-21T17:39:53.3958776Z included: /opt/ads-agent/_work/r12843/a/esteira-jboss-vm-v2/roles/nfs/tasks/prepare_networker.yml for caddeapllx2770.agil.nprd.caixa.gov.br
2026-12-21T17:39:53.4016811Z Monday 21 December 2026  14:39:53 -0300 (0:00:00.058)       0:00:03.550 ******* 
2026-12-21T17:39:57.1438825Z 
2026-12-21T17:39:57.1439550Z TASK [nfs : Instalando o NFS Client] *******************************************
2026-12-21T17:39:57.1439852Z ok: [caddeapllx2770.agil.nprd.caixa.gov.br]
2026-12-21T17:39:57.1470683Z Monday 21 December 2026  14:39:57 -0300 (0:00:03.745)       0:00:07.295 ******* 
2026-12-21T17:39:57.4036853Z 
2026-12-21T17:39:57.4037620Z TASK [nfs : Verificar lgtoclnt] ************************************************
2026-12-21T17:39:57.4037930Z [WARNING]: Consider using the yum, dnf or zypper module rather than running
2026-12-21T17:39:57.4038289Z 'rpm'.  If you need to use command because yum, dnf or zypper is insufficient
2026-12-21T17:39:57.4038549Z you can add 'warn: false' to this command task or set 'command_warnings=False'
2026-12-21T17:39:57.4038714Z in ansible.cfg to get rid of this message.
2026-12-21T17:39:57.4038860Z ok: [caddeapllx2770.agil.nprd.caixa.gov.br]
2026-12-21T17:39:57.4068666Z Monday 21 December 2026  14:39:57 -0300 (0:00:00.259)       0:00:07.555 ******* 
2026-12-21T17:39:57.4485008Z Monday 21 December 2026  14:39:57 -0300 (0:00:00.041)       0:00:07.597 ******* 
2026-12-21T17:39:57.7065856Z 
2026-12-21T17:39:57.7066426Z TASK [nfs : Verificar lgtonmda] ************************************************
2026-12-21T17:39:57.7066881Z ok: [caddeapllx2770.agil.nprd.caixa.gov.br]
2026-12-21T17:39:57.7106739Z Monday 21 December 2026  14:39:57 -0300 (0:00:00.262)       0:00:07.859 ******* 
2026-12-21T17:39:57.7537851Z Monday 21 December 2026  14:39:57 -0300 (0:00:00.042)       0:00:07.902 ******* 
2026-12-21T17:39:58.0118561Z 
2026-12-21T17:39:58.0119291Z TASK [nfs : Remove pacote jbcs-httpd] ******************************************
2026-12-21T17:39:58.0119868Z changed: [caddeapllx2770.agil.nprd.caixa.gov.br]
2026-12-21T17:39:58.0146796Z Monday 21 December 2026  14:39:58 -0300 (0:00:00.261)       0:00:08.163 ******* 
2026-12-21T17:39:58.2714135Z 
2026-12-21T17:39:58.2715005Z TASK [nfs : Create a symbolic link] ********************************************
2026-12-21T17:39:58.2715276Z changed: [caddeapllx2770.agil.nprd.caixa.gov.br]
2026-12-21T17:39:58.2746699Z Monday 21 December 2026  14:39:58 -0300 (0:00:00.259)       0:00:08.423 ******* 
2026-12-21T17:39:59.1829225Z 
2026-12-21T17:39:59.1829556Z TASK [nfs : Networker | Ensure networker started] ******************************
2026-12-21T17:39:59.1829737Z ok: [caddeapllx2770.agil.nprd.caixa.gov.br]
2026-12-21T17:39:59.1870458Z Monday 21 December 2026  14:39:59 -0300 (0:00:00.912)       0:00:09.335 ******* 
2026-12-21T17:39:59.4658478Z 
2026-12-21T17:39:59.4659046Z TASK [nfs : Networker | Verificar portas configuradas] *************************
2026-12-21T17:39:59.4659225Z ok: [caddeapllx2770.agil.nprd.caixa.gov.br]
2026-12-21T17:39:59.4687585Z Monday 21 December 2026  14:39:59 -0300 (0:00:00.281)       0:00:09.617 ******* 
2026-12-21T17:39:59.7315651Z 
2026-12-21T17:39:59.7316206Z TASK [nfs : Executar o comando abaixo para limitar as portas] ******************
2026-12-21T17:39:59.7316390Z changed: [caddeapllx2770.agil.nprd.caixa.gov.br]
2026-12-21T17:39:59.7345543Z Monday 21 December 2026  14:39:59 -0300 (0:00:00.265)       0:00:09.883 ******* 
2026-12-21T17:39:59.7955892Z included: /opt/ads-agent/_work/r12843/a/esteira-jboss-vm-v2/roles/nfs/tasks/mount_nfs.yml for caddeapllx2770.agil.nprd.caixa.gov.br
2026-12-21T17:39:59.8035260Z Monday 21 December 2026  14:39:59 -0300 (0:00:00.068)       0:00:09.952 ******* 
2026-12-21T17:39:59.8599049Z 
2026-12-21T17:39:59.8599602Z TASK [nfs : Parse JSON data] ***************************************************
2026-12-21T17:39:59.8599786Z ok: [caddeapllx2770.agil.nprd.caixa.gov.br]
2026-12-21T17:39:59.8636119Z Monday 21 December 2026  14:39:59 -0300 (0:00:00.060)       0:00:10.012 ******* 
2026-12-21T17:39:59.9053017Z Monday 21 December 2026  14:39:59 -0300 (0:00:00.041)       0:00:10.053 ******* 
2026-12-21T17:39:59.9673897Z 
2026-12-21T17:39:59.9674449Z TASK [nfs : Verificando as variaveis] ******************************************
2026-12-21T17:39:59.9674638Z ok: [caddeapllx2770.agil.nprd.caixa.gov.br] => {
2026-12-21T17:39:59.9674772Z     "changed": false, 
2026-12-21T17:39:59.9674910Z     "msg": "All assertions passed"
2026-12-21T17:39:59.9675018Z }
2026-12-21T17:39:59.9703590Z Monday 21 December 2026  14:39:59 -0300 (0:00:00.065)       0:00:10.119 ******* 
2026-12-21T17:40:00.3966824Z 
2026-12-21T17:40:00.3967577Z TASK [nfs : Validando conectividade TCP com servidor NFS] **********************
2026-12-21T17:40:00.3967812Z ok: [caddeapllx2770.agil.nprd.caixa.gov.br]
2026-12-21T17:40:00.3996119Z Monday 21 December 2026  14:40:00 -0300 (0:00:00.429)       0:00:10.548 ******* 
2026-12-21T17:40:00.4554925Z 
2026-12-21T17:40:00.4555498Z TASK [nfs : Falhar quando endpoint NFS estiver indisponivel] *******************
2026-12-21T17:40:00.4555701Z ok: [caddeapllx2770.agil.nprd.caixa.gov.br] => {
2026-12-21T17:40:00.4555839Z     "changed": false, 
2026-12-21T17:40:00.4556383Z     "msg": "All assertions passed"
2026-12-21T17:40:00.4556491Z }
2026-12-21T17:40:00.4582579Z Monday 21 December 2026  14:40:00 -0300 (0:00:00.058)       0:00:10.607 ******* 
2026-12-21T17:40:04.6252579Z 
2026-12-21T17:40:04.6253167Z TASK [nfs : Montando volume remoto] ********************************************
2026-12-21T17:40:04.6253350Z changed: [caddeapllx2770.agil.nprd.caixa.gov.br]
2026-12-21T17:40:04.6283875Z Monday 21 December 2026  14:40:04 -0300 (0:00:04.170)       0:00:14.777 ******* 
2026-12-21T17:40:04.6848235Z 
2026-12-21T17:40:04.6848781Z TASK [nfs : Falhar quando montagem NFS retornar erro] **************************
2026-12-21T17:40:04.6849058Z ok: [caddeapllx2770.agil.nprd.caixa.gov.br] => {
2026-12-21T17:40:04.6849204Z     "changed": false, 
2026-12-21T17:40:04.6849337Z     "msg": "All assertions passed"
2026-12-21T17:40:04.6849844Z }
2026-12-21T17:40:04.6878856Z Monday 21 December 2026  14:40:04 -0300 (0:00:00.059)       0:00:14.836 ******* 
2026-12-21T17:40:05.0978647Z 
2026-12-21T17:40:05.0979196Z TASK [nfs : Validando montagem aplicada no path] *******************************
2026-12-21T17:40:05.0979378Z ok: [caddeapllx2770.agil.nprd.caixa.gov.br]
2026-12-21T17:40:05.1008612Z Monday 21 December 2026  14:40:05 -0300 (0:00:00.412)       0:00:15.249 ******* 
2026-12-21T17:40:05.3563603Z 
2026-12-21T17:40:05.3564164Z TASK [nfs : Coletar detalhes da montagem validada] *****************************
2026-12-21T17:40:05.3564348Z ok: [caddeapllx2770.agil.nprd.caixa.gov.br]
2026-12-21T17:40:05.3587904Z Monday 21 December 2026  14:40:05 -0300 (0:00:00.257)       0:00:15.507 ******* 
2026-12-21T17:40:05.4164787Z 
2026-12-21T17:40:05.4165780Z TASK [nfs : Exibir montagem processada nesta execução] *************************
2026-12-21T17:40:05.4166231Z ok: [caddeapllx2770.agil.nprd.caixa.gov.br] => {
2026-12-21T17:40:05.4166713Z     "changed": false, 
2026-12-21T17:40:05.4167020Z     "msg": "Montagem processada: nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CETAD/SIOPI /opt/sistemas nfs4   rw,relatime,sync,vers=4.0,rsize=1048576,wsize=1048576,namlen=255,hard,proto=tcp,timeo=50,retrans=2,sec=sys,clientaddr=192.168.236.242,local_lock=none,addr=192.168.224.104 (alterou neste run=True)"
2026-12-21T17:40:05.4167443Z }
2026-12-21T17:40:05.4212000Z Monday 21 December 2026  14:40:05 -0300 (0:00:00.062)       0:00:15.569 ******* 
2026-12-21T17:40:05.9168715Z 
2026-12-21T17:40:05.9169280Z TASK [nfs : Exportar volumes NFS normalizados para o deploy Podman] ************
2026-12-21T17:40:05.9169468Z changed: [caddeapllx2770.agil.nprd.caixa.gov.br]
2026-12-21T17:40:05.9214569Z Monday 21 December 2026  14:40:05 -0300 (0:00:00.500)       0:00:16.070 ******* 
2026-12-21T17:40:05.9638921Z Monday 21 December 2026  14:40:05 -0300 (0:00:00.042)       0:00:16.112 ******* 
2026-12-21T17:40:17.7871430Z 
2026-12-21T17:40:17.7872084Z RUNNING HANDLER [nfs : Restart networker] **************************************
2026-12-21T17:40:17.7872265Z changed: [caddeapllx2770.agil.nprd.caixa.gov.br]
2026-12-21T17:40:17.7909005Z 
2026-12-21T17:40:17.7909201Z PLAY [jboss] *******************************************************************
2026-12-21T17:40:17.7960324Z 
2026-12-21T17:40:17.7960626Z PLAY [jboss] *******************************************************************
2026-12-21T17:40:17.7997949Z Monday 21 December 2026  14:40:17 -0300 (0:00:11.836)       0:00:27.948 ******* 
2026-12-21T17:40:18.4380803Z 
2026-12-21T17:40:18.4381824Z TASK [Gathering Facts] *********************************************************
2026-12-21T17:40:18.4382189Z ok: [caddeapllx2770.agil.nprd.caixa.gov.br]
2026-12-21T17:40:18.4563474Z Monday 21 December 2026  14:40:18 -0300 (0:00:00.656)       0:00:28.604 ******* 
2026-12-21T17:40:19.8524451Z 
2026-12-21T17:40:19.8525454Z TASK [Gerando fatos de servicos] ***********************************************
2026-12-21T17:40:19.8525785Z ok: [caddeapllx2770.agil.nprd.caixa.gov.br]
2026-12-21T17:40:19.8841261Z Monday 21 December 2026  14:40:19 -0300 (0:00:01.427)       0:00:30.032 ******* 
2026-12-21T17:40:19.9414453Z 
2026-12-21T17:40:19.9415167Z TASK [Gerando lista de units jboss] ********************************************
2026-12-21T17:40:19.9415434Z ok: [caddeapllx2770.agil.nprd.caixa.gov.br]
2026-12-21T17:40:19.9689406Z Monday 21 December 2026  14:40:19 -0300 (0:00:00.084)       0:00:30.117 ******* 
2026-12-21T17:40:20.0324524Z Monday 21 December 2026  14:40:20 -0300 (0:00:00.063)       0:00:30.181 ******* 
2026-12-21T17:40:20.0434453Z 
2026-12-21T17:40:20.0434893Z PLAY [Copiando deployments adicionais] *****************************************
2026-12-21T17:40:20.0713880Z Monday 21 December 2026  14:40:20 -0300 (0:00:00.039)       0:00:30.220 ******* 
2026-12-21T17:40:20.1252636Z 
2026-12-21T17:40:20.1254009Z TASK [Cria variável build_repository_name] *************************************
2026-12-21T17:40:20.1254764Z ok: [caddeapllx2770.agil.nprd.caixa.gov.br]
2026-12-21T17:40:20.1513893Z Monday 21 December 2026  14:40:20 -0300 (0:00:00.079)       0:00:30.300 ******* 
2026-12-21T17:40:20.2057474Z 
2026-12-21T17:40:20.2058178Z TASK [Buscando diretorio de config] ********************************************
2026-12-21T17:40:20.2058578Z ok: [caddeapllx2770.agil.nprd.caixa.gov.br]
2026-12-21T17:40:20.2315364Z Monday 21 December 2026  14:40:20 -0300 (0:00:00.080)       0:00:30.380 ******* 
2026-12-21T17:40:20.2849237Z 
2026-12-21T17:40:20.2850116Z TASK [Buscando diretorio de config] ********************************************
2026-12-21T17:40:20.2850335Z ok: [caddeapllx2770.agil.nprd.caixa.gov.br]
2026-12-21T17:40:20.3170149Z Monday 21 December 2026  14:40:20 -0300 (0:00:00.085)       0:00:30.465 ******* 
2026-12-21T17:40:20.9062001Z 
2026-12-21T17:40:20.9062566Z TASK [Create a symbolic link] **************************************************
2026-12-21T17:40:20.9062987Z changed: [caddeapllx2770.agil.nprd.caixa.gov.br] => (item=/opt/ads-agent/_work/r12843/a/_SIOPI-relatorio-config)
2026-12-21T17:40:21.2686979Z changed: [caddeapllx2770.agil.nprd.caixa.gov.br] => (item=/opt/ads-agent/_work/r12843/a/_SIOPI-relatorio-config/jboss)
2026-12-21T17:40:21.2992380Z Monday 21 December 2026  14:40:21 -0300 (0:00:00.982)       0:00:31.447 ******* 
2026-12-21T17:40:21.6776912Z 
2026-12-21T17:40:21.6777556Z TASK [Verifica se o arquivo  existe] *******************************************
2026-12-21T17:40:21.6778080Z ok: [caddeapllx2770.agil.nprd.caixa.gov.br] => (item=/opt/ads-agent/_work/r12843/a/_SIOPI-relatorio-config)
2026-12-21T17:40:22.0274114Z ok: [caddeapllx2770.agil.nprd.caixa.gov.br] => (item=/opt/ads-agent/_work/r12843/a/_SIOPI-relatorio-config/jboss)
2026-12-21T17:40:22.0548398Z Monday 21 December 2026  14:40:22 -0300 (0:00:00.755)       0:00:32.203 ******* 
2026-12-21T17:40:22.1422308Z included: /opt/ads-agent/_work/r12843/a/esteira-jboss-vm-v2/roles/jboss/tasks/stack_deployments_custom_block.yml for caddeapllx2770.agil.nprd.caixa.gov.br
2026-12-21T17:40:22.1702407Z Monday 21 December 2026  14:40:22 -0300 (0:00:00.115)       0:00:32.318 ******* 
2026-12-21T17:40:22.7120716Z 
2026-12-21T17:40:22.7121273Z TASK [Lendo artefatos do arquivo CSV] ******************************************
2026-12-21T17:40:22.7121467Z ok: [caddeapllx2770.agil.nprd.caixa.gov.br]
2026-12-21T17:40:22.7429466Z Monday 21 December 2026  14:40:22 -0300 (0:00:00.572)       0:00:32.891 ******* 
2026-12-21T17:40:22.7505381Z [WARNING]: The loop variable 'item' is already in use. You should set the
2026-12-21T17:40:22.7505682Z `loop_var` value in the `loop_control` option for the task to something else to
2026-12-21T17:40:22.7505908Z avoid variable collisions and unexpected behavior.
2026-12-21T17:40:22.7966646Z 
2026-12-21T17:40:22.7967970Z TASK [Mostra artefatos] ********************************************************
2026-12-21T17:40:22.7969258Z ok: [caddeapllx2770.agil.nprd.caixa.gov.br] => (item={u'version': u'9.3.3.0', u'group_id': u'br.gov.caixa.wmq.jmsra', u'extension': u'rar', u'artifact_id': u'wmq.jmsra'}) => {
2026-12-21T17:40:22.7969696Z     "msg": "Artefato: wmq.jmsra - versao 9.3.3.0"
2026-12-21T17:40:22.7969896Z }
2026-12-21T17:40:22.8363961Z ok: [caddeapllx2770.agil.nprd.caixa.gov.br] => (item={u'version': u'2.0.1', u'group_id': u'br.gov.caixa', u'extension': u'jar', u'artifact_id': u'framework'}) => {
2026-12-21T17:40:22.8364457Z     "msg": "Artefato: framework - versao 2.0.1"
2026-12-21T17:40:22.8364657Z }
2026-12-21T17:40:22.8668449Z Monday 21 December 2026  14:40:22 -0300 (0:00:00.123)       0:00:33.015 ******* 
2026-12-21T17:40:25.1401596Z 
2026-12-21T17:40:25.1402304Z TASK [maven_artifact] **********************************************************
2026-12-21T17:40:25.1402906Z changed: [caddeapllx2770.agil.nprd.caixa.gov.br] => (item={u'version': u'9.3.3.0', u'group_id': u'br.gov.caixa.wmq.jmsra', u'extension': u'rar', u'artifact_id': u'wmq.jmsra'})
2026-12-21T17:40:25.8367720Z changed: [caddeapllx2770.agil.nprd.caixa.gov.br] => (item={u'version': u'2.0.1', u'group_id': u'br.gov.caixa', u'extension': u'jar', u'artifact_id': u'framework'})
2026-12-21T17:40:25.8648888Z Monday 21 December 2026  14:40:25 -0300 (0:00:02.997)       0:00:36.013 ******* 
2026-12-21T17:40:27.7354913Z 
2026-12-21T17:40:27.7355502Z TASK [Copiando artefatos para o(s) servidor(es) Jboss] *************************
2026-12-21T17:40:27.7355692Z changed: [caddeapllx2770.agil.nprd.caixa.gov.br]
2026-12-21T17:40:27.7651811Z Monday 21 December 2026  14:40:27 -0300 (0:00:01.900)       0:00:37.913 ******* 
2026-12-21T17:40:27.8075012Z 
2026-12-21T17:40:27.8075484Z PLAY [Copiando modules adicionais] *********************************************
2026-12-21T17:40:27.8352727Z Monday 21 December 2026  14:40:27 -0300 (0:00:00.070)       0:00:37.983 ******* 
2026-12-21T17:40:27.8889629Z 
2026-12-21T17:40:27.8890384Z TASK [Cria variável build_repository_name] *************************************
2026-12-21T17:40:27.8890567Z ok: [caddeapllx2770.agil.nprd.caixa.gov.br]
2026-12-21T17:40:27.9150285Z Monday 21 December 2026  14:40:27 -0300 (0:00:00.079)       0:00:38.063 ******* 
2026-12-21T17:40:27.9690708Z 
2026-12-21T17:40:27.9691191Z TASK [Buscando diretorio de config] ********************************************
2026-12-21T17:40:27.9691394Z ok: [caddeapllx2770.agil.nprd.caixa.gov.br]
2026-12-21T17:40:28.0391973Z Monday 21 December 2026  14:40:28 -0300 (0:00:00.124)       0:00:38.187 ******* 
2026-12-21T17:40:28.0907633Z 
2026-12-21T17:40:28.0908173Z TASK [Buscando diretorio de config] ********************************************
2026-12-21T17:40:28.0908366Z ok: [caddeapllx2770.agil.nprd.caixa.gov.br]
2026-12-21T17:40:28.1207795Z Monday 21 December 2026  14:40:28 -0300 (0:00:00.081)       0:00:38.269 ******* 
2026-12-21T17:40:28.5131570Z 
2026-12-21T17:40:28.5132123Z TASK [Create a directory] ******************************************************
2026-12-21T17:40:28.5132564Z changed: [caddeapllx2770.agil.nprd.caixa.gov.br] => (item=/opt/ads-agent/_work/r12843/a/_SIOPI-relatorio-config)
2026-12-21T17:40:28.8671975Z changed: [caddeapllx2770.agil.nprd.caixa.gov.br] => (item=/opt/ads-agent/_work/r12843/a/_SIOPI-relatorio-config/jboss)
2026-12-21T17:40:28.8981767Z Monday 21 December 2026  14:40:28 -0300 (0:00:00.777)       0:00:39.046 ******* 
2026-12-21T17:40:29.2834910Z 
2026-12-21T17:40:29.2835558Z TASK [Verifica se o arquivo  existe] *******************************************
2026-12-21T17:40:29.2835993Z ok: [caddeapllx2770.agil.nprd.caixa.gov.br] => (item=/opt/ads-agent/_work/r12843/a/_SIOPI-relatorio-config)
2026-12-21T17:40:29.6420181Z ok: [caddeapllx2770.agil.nprd.caixa.gov.br] => (item=/opt/ads-agent/_work/r12843/a/_SIOPI-relatorio-config/jboss)
2026-12-21T17:40:29.6717392Z Monday 21 December 2026  14:40:29 -0300 (0:00:00.773)       0:00:39.820 ******* 
2026-12-21T17:40:29.7752426Z included: /opt/ads-agent/_work/r12843/a/esteira-jboss-vm-v2/roles/jboss/tasks/stack_modules_custom_block.yml for caddeapllx2770.agil.nprd.caixa.gov.br
2026-12-21T17:40:29.8116612Z Monday 21 December 2026  14:40:29 -0300 (0:00:00.139)       0:00:39.960 ******* 
2026-12-21T17:40:30.2024721Z 
2026-12-21T17:40:30.2025508Z TASK [Lendo artefatos do arquivo CSV] ******************************************
2026-12-21T17:40:30.2026182Z ok: [caddeapllx2770.agil.nprd.caixa.gov.br]
2026-12-21T17:40:30.2320888Z Monday 21 December 2026  14:40:30 -0300 (0:00:00.420)       0:00:40.380 ******* 
2026-12-21T17:40:30.2688904Z Monday 21 December 2026  14:40:30 -0300 (0:00:00.036)       0:00:40.417 ******* 
2026-12-21T17:40:30.6847266Z 
2026-12-21T17:40:30.6847987Z TASK [Listar arquivos no diretório baixados anteriormente] *********************
2026-12-21T17:40:30.6848181Z ok: [caddeapllx2770.agil.nprd.caixa.gov.br]
2026-12-21T17:40:30.7134147Z Monday 21 December 2026  14:40:30 -0300 (0:00:00.444)       0:00:40.861 ******* 
2026-12-21T17:40:30.7515723Z Monday 21 December 2026  14:40:30 -0300 (0:00:00.038)       0:00:40.900 ******* 
2026-12-21T17:40:31.1471895Z 
2026-12-21T17:40:31.1472644Z TASK [Verifica se o arquivo jboss-modules-custom tem conteudo] *****************
2026-12-21T17:40:31.1473165Z ok: [caddeapllx2770.agil.nprd.caixa.gov.br]
2026-12-21T17:40:31.1752591Z Monday 21 December 2026  14:40:31 -0300 (0:00:00.423)       0:00:41.323 ******* 
2026-12-21T17:40:31.3596253Z 
2026-12-21T17:40:31.3596811Z TASK [Copiando artefatos (Modules) para o(s) servidor(es) Jboss] ***************
2026-12-21T17:40:31.3596997Z ok: [caddeapllx2770.agil.nprd.caixa.gov.br]
2026-12-21T17:40:31.3858147Z Monday 21 December 2026  14:40:31 -0300 (0:00:00.210)       0:00:41.534 ******* 
2026-12-21T17:40:32.0787365Z 
2026-12-21T17:40:32.0788077Z TASK [Copiando artefato (jboss-custom.cli) para o(s) servidor(es) Jboss] *******
2026-12-21T17:40:32.0788264Z changed: [caddeapllx2770.agil.nprd.caixa.gov.br]
2026-12-21T17:40:32.1049944Z Monday 21 December 2026  14:40:32 -0300 (0:00:00.719)       0:00:42.253 ******* 
2026-12-21T17:40:32.1706656Z Monday 21 December 2026  14:40:32 -0300 (0:00:00.065)       0:00:42.318 ******* 
2026-12-21T17:40:32.2359679Z Monday 21 December 2026  14:40:32 -0300 (0:00:00.065)       0:00:42.384 ******* 
2026-12-21T17:40:32.3006870Z Monday 21 December 2026  14:40:32 -0300 (0:00:00.064)       0:00:42.449 ******* 
2026-12-21T17:40:32.3669928Z Monday 21 December 2026  14:40:32 -0300 (0:00:00.066)       0:00:42.515 ******* 
2026-12-21T17:40:32.4345783Z Monday 21 December 2026  14:40:32 -0300 (0:00:00.067)       0:00:42.583 ******* 
2026-12-21T17:40:32.4895128Z 
2026-12-21T17:40:32.4895678Z TASK [Sem modules adicionais] **************************************************
2026-12-21T17:40:32.4897948Z ok: [caddeapllx2770.agil.nprd.caixa.gov.br] => {
2026-12-21T17:40:32.4898104Z     "msg": "Sem modules adicional"
2026-12-21T17:40:32.4898226Z }
2026-12-21T17:40:32.4919765Z 
2026-12-21T17:40:32.4920103Z PLAY [jboss] *******************************************************************
2026-12-21T17:40:32.5203111Z Monday 21 December 2026  14:40:32 -0300 (0:00:00.085)       0:00:42.668 ******* 
2026-12-21T17:40:32.5775042Z 
2026-12-21T17:40:32.5776134Z TASK [Setando a versão do Jboss] ***********************************************
2026-12-21T17:40:32.5776488Z ok: [caddeapllx2770.agil.nprd.caixa.gov.br]
2026-12-21T17:40:32.6037782Z Monday 21 December 2026  14:40:32 -0300 (0:00:00.083)       0:00:42.752 ******* 
2026-12-21T17:40:32.6603970Z 
2026-12-21T17:40:32.6604847Z TASK [Cria variável build_repository_name_tfs] *********************************
2026-12-21T17:40:32.6605029Z ok: [caddeapllx2770.agil.nprd.caixa.gov.br]
2026-12-21T17:40:32.6862371Z Monday 21 December 2026  14:40:32 -0300 (0:00:00.082)       0:00:42.834 ******* 
2026-12-21T17:40:32.7406093Z 
2026-12-21T17:40:32.7406621Z TASK [Buscando diretorio de config] ********************************************
2026-12-21T17:40:32.7406875Z ok: [caddeapllx2770.agil.nprd.caixa.gov.br]
2026-12-21T17:40:32.7679664Z Monday 21 December 2026  14:40:32 -0300 (0:00:00.081)       0:00:42.916 ******* 
2026-12-21T17:40:33.3755891Z 
2026-12-21T17:40:33.3756353Z TASK [Copy common_start.sh] ****************************************************
2026-12-21T17:40:33.3757659Z changed: [caddeapllx2770.agil.nprd.caixa.gov.br]
2026-12-21T17:40:33.4017583Z Monday 21 December 2026  14:40:33 -0300 (0:00:00.633)       0:00:43.550 ******* 
2026-12-21T17:40:34.0731021Z 
2026-12-21T17:40:34.0731809Z TASK [Copy template script] ****************************************************
2026-12-21T17:40:34.0732122Z changed: [caddeapllx2770.agil.nprd.caixa.gov.br]
2026-12-21T17:40:34.1060309Z Monday 21 December 2026  14:40:34 -0300 (0:00:00.704)       0:00:44.254 ******* 
2026-12-21T17:40:34.7898225Z 
2026-12-21T17:40:34.7898962Z TASK [JBoss systemd wrapper for sysvinit script mode domain] *******************
2026-12-21T17:40:34.7899277Z changed: [caddeapllx2770.agil.nprd.caixa.gov.br]
2026-12-21T17:40:34.8176467Z Monday 21 December 2026  14:40:34 -0300 (0:00:00.711)       0:00:44.966 ******* 
2026-12-21T17:40:35.5991214Z 
2026-12-21T17:40:35.5991909Z TASK [Realiza copia do arquivo de Trust Store] *********************************
2026-12-21T17:40:35.5992574Z ok: [caddeapllx2770.agil.nprd.caixa.gov.br]
2026-12-21T17:40:35.6254739Z Monday 21 December 2026  14:40:35 -0300 (0:00:00.807)       0:00:45.774 ******* 
2026-12-21T17:40:35.6927009Z Monday 21 December 2026  14:40:35 -0300 (0:00:00.067)       0:00:45.841 ******* 
2026-12-21T17:40:35.7753000Z Monday 21 December 2026  14:40:35 -0300 (0:00:00.082)       0:00:45.923 ******* 
2026-12-21T17:40:36.1613685Z 
2026-12-21T17:40:36.1614228Z TASK [Check directory configuration exists] ************************************
2026-12-21T17:40:36.1614645Z ok: [caddeapllx2770.agil.nprd.caixa.gov.br] => (item=/opt/ads-agent/_work/r12843/a/_SIOPI-relatorio-config)
2026-12-21T17:40:36.4912415Z ok: [caddeapllx2770.agil.nprd.caixa.gov.br] => (item=/opt/ads-agent/_work/r12843/a/_SIOPI-relatorio-config/jboss)
2026-12-21T17:40:36.5361244Z Monday 21 December 2026  14:40:36 -0300 (0:00:00.760)       0:00:46.684 ******* 
2026-12-21T17:40:36.6157931Z Monday 21 December 2026  14:40:36 -0300 (0:00:00.079)       0:00:46.764 ******* 
2026-12-21T17:40:37.0094416Z 
2026-12-21T17:40:37.0095390Z TASK [Get standalone-full-ha.xml status] ***************************************
2026-12-21T17:40:37.0095841Z ok: [caddeapllx2770.agil.nprd.caixa.gov.br] => (item=/opt/ads-agent/_work/r12843/a/_SIOPI-relatorio-config)
2026-12-21T17:40:37.3480936Z ok: [caddeapllx2770.agil.nprd.caixa.gov.br] => (item=/opt/ads-agent/_work/r12843/a/_SIOPI-relatorio-config/jboss)
2026-12-21T17:40:37.3781846Z Monday 21 December 2026  14:40:37 -0300 (0:00:00.762)       0:00:47.526 ******* 
2026-12-21T17:40:38.0799420Z 
2026-12-21T17:40:38.0800491Z TASK [Copiando arquivo standalone-full-ha.xml] *********************************
2026-12-21T17:40:38.0802290Z changed: [caddeapllx2770.agil.nprd.caixa.gov.br] => (item={u'item': u'/opt/ads-agent/_work/r12843/a/_SIOPI-relatorio-config/jboss', u'stat': {u'charset': u'us-ascii', u'uid': 1000, u'exists': True, u'attr_flags': u'', u'woth': False, u'device_type': 0, u'mtime': 1797874718.810234, u'block_size': 4096, u'inode': 662731929, u'isgid': False, u'size': 35944, u'wgrp': False, u'executable': False, u'isuid': False, u'readable': True, u'isreg': True, u'version': u'18446744072346337118', u'pw_name': u'sadscp01', u'gid': 1000, u'ischr': False, u'wusr': True, u'writeable': True, u'mimetype': u'application/xml', u'blocks': 72, u'xoth': False, u'islnk': False, u'nlink': 1, u'issock': False, u'rgrp': True, u'gr_name': u'sadscp01', u'path': u'/opt/ads-agent/_work/r12843/a/_SIOPI-relatorio-config/jboss/standalone-full-ha.xml', u'xusr': False, u'atime': 1797874719.0452306, u'isdir': False, u'ctime': 1797874718.810234, u'isblk': False, u'checksum': u'68d13c936d1d5eb20d43fc04dbf64826c4e9e98f', u'dev': 64771, u'roth': True, u'isfifo': False, u'mode': u'0644', u'xgrp': False, u'rusr': True, u'attributes': []}, u'ansible_loop_var': u'item', u'failed': False, u'invocation': {u'module_args': {u'follow': False, u'get_checksum': True, u'path': u'/opt/ads-agent/_work/r12843/a/_SIOPI-relatorio-config/jboss/standalone-full-ha.xml', u'checksum_algorithm': u'sha1', u'get_md5': False, u'get_mime': True, u'get_attributes': True}}, u'changed': False})
2026-12-21T17:40:38.1126472Z Monday 21 December 2026  14:40:38 -0300 (0:00:00.734)       0:00:48.261 ******* 
2026-12-21T17:40:38.5012899Z 
2026-12-21T17:40:38.5013843Z TASK [Get standalone-ha.xml status] ********************************************
2026-12-21T17:40:38.5014293Z ok: [caddeapllx2770.agil.nprd.caixa.gov.br] => (item=/opt/ads-agent/_work/r12843/a/_SIOPI-relatorio-config)
2026-12-21T17:40:38.8393486Z ok: [caddeapllx2770.agil.nprd.caixa.gov.br] => (item=/opt/ads-agent/_work/r12843/a/_SIOPI-relatorio-config/jboss)
2026-12-21T17:40:38.8661460Z Monday 21 December 2026  14:40:38 -0300 (0:00:00.753)       0:00:49.014 ******* 
2026-12-21T17:40:38.9447864Z Monday 21 December 2026  14:40:38 -0300 (0:00:00.078)       0:00:49.093 ******* 
2026-12-21T17:40:39.3297349Z 
2026-12-21T17:40:39.3298086Z TASK [Get standalone.xml status] ***********************************************
2026-12-21T17:40:39.3298662Z ok: [caddeapllx2770.agil.nprd.caixa.gov.br] => (item=/opt/ads-agent/_work/r12843/a/_SIOPI-relatorio-config)
2026-12-21T17:40:39.6611256Z ok: [caddeapllx2770.agil.nprd.caixa.gov.br] => (item=/opt/ads-agent/_work/r12843/a/_SIOPI-relatorio-config/jboss)
2026-12-21T17:40:39.6879752Z Monday 21 December 2026  14:40:39 -0300 (0:00:00.743)       0:00:49.836 ******* 
2026-12-21T17:40:39.7664614Z Monday 21 December 2026  14:40:39 -0300 (0:00:00.078)       0:00:49.915 ******* 
2026-12-21T17:40:40.1629962Z 
2026-12-21T17:40:40.1630832Z TASK [Get standalone.conf status] **********************************************
2026-12-21T17:40:40.1631305Z ok: [caddeapllx2770.agil.nprd.caixa.gov.br] => (item=/opt/ads-agent/_work/r12843/a/_SIOPI-relatorio-config)
2026-12-21T17:40:40.5210488Z ok: [caddeapllx2770.agil.nprd.caixa.gov.br] => (item=/opt/ads-agent/_work/r12843/a/_SIOPI-relatorio-config/jboss)
2026-12-21T17:40:40.5485516Z Monday 21 December 2026  14:40:40 -0300 (0:00:00.782)       0:00:50.697 ******* 
2026-12-21T17:40:41.2380992Z 
2026-12-21T17:40:41.2381541Z TASK [Copiando arquivo standalone.conf] ****************************************
2026-12-21T17:40:41.2383193Z changed: [caddeapllx2770.agil.nprd.caixa.gov.br] => (item={u'item': u'/opt/ads-agent/_work/r12843/a/_SIOPI-relatorio-config/jboss', u'stat': {u'charset': u'us-ascii', u'uid': 1000, u'exists': True, u'attr_flags': u'', u'woth': False, u'device_type': 0, u'mtime': 1797874718.818234, u'block_size': 4096, u'inode': 662731930, u'isgid': False, u'size': 4050, u'wgrp': False, u'executable': False, u'isuid': False, u'readable': True, u'isreg': True, u'version': u'1913135043', u'pw_name': u'sadscp01', u'gid': 1000, u'ischr': False, u'wusr': True, u'writeable': True, u'mimetype': u'text/plain', u'blocks': 8, u'xoth': False, u'islnk': False, u'nlink': 1, u'issock': False, u'rgrp': True, u'gr_name': u'sadscp01', u'path': u'/opt/ads-agent/_work/r12843/a/_SIOPI-relatorio-config/jboss/standalone.conf', u'xusr': False, u'atime': 1797874718.817234, u'isdir': False, u'ctime': 1797874718.818234, u'isblk': False, u'checksum': u'8ab520e9967b51e8ca62d38e64c4996b94792552', u'dev': 64771, u'roth': True, u'isfifo': False, u'mode': u'0644', u'xgrp': False, u'rusr': True, u'attributes': []}, u'ansible_loop_var': u'item', u'failed': False, u'invocation': {u'module_args': {u'follow': False, u'get_checksum': True, u'path': u'/opt/ads-agent/_work/r12843/a/_SIOPI-relatorio-config/jboss/standalone.conf', u'checksum_algorithm': u'sha1', u'get_md5': False, u'get_mime': True, u'get_attributes': True}}, u'changed': False})
2026-12-21T17:40:41.2673725Z Monday 21 December 2026  14:40:41 -0300 (0:00:00.718)       0:00:51.416 ******* 
2026-12-21T17:40:41.6180229Z 
2026-12-21T17:40:41.6180776Z TASK [Restart Zabbix] **********************************************************
2026-12-21T17:40:41.6181462Z fatal: [caddeapllx2770.agil.nprd.caixa.gov.br]: FAILED! => {"changed": false, "msg": "Could not find the requested service zabbix-agent: host"}
2026-12-21T17:40:41.6181651Z ...ignoring
2026-12-21T17:40:41.6443549Z Monday 21 December 2026  14:40:41 -0300 (0:00:00.376)       0:00:51.792 ******* 
2026-12-21T17:40:41.7123952Z Monday 21 December 2026  14:40:41 -0300 (0:00:00.068)       0:00:51.860 ******* 
2026-12-21T17:40:41.7464747Z [WARNING]: conditional statements should not include jinja2 templating
2026-12-21T17:40:41.7465567Z delimiters such as {{ }} or {% %}. Found: {{ lookup('env','HSM') |
2026-12-21T17:40:41.7466052Z default('false', true) | bool }}
2026-12-21T17:40:41.7554572Z Monday 21 December 2026  14:40:41 -0300 (0:00:00.043)       0:00:51.904 ******* 
2026-12-21T17:40:48.4457829Z 
2026-12-21T17:40:48.4458519Z RUNNING HANDLER [Restart Jboss] ************************************************
2026-12-21T17:40:48.4458831Z changed: [caddeapllx2770.agil.nprd.caixa.gov.br]
2026-12-21T17:40:48.4490017Z 
2026-12-21T17:40:48.4490374Z PLAY [jboss] *******************************************************************
2026-12-21T17:40:48.4523744Z 
2026-12-21T17:40:48.4524142Z PLAY [jboss] *******************************************************************
2026-12-21T17:40:48.4553597Z 
2026-12-21T17:40:48.4554024Z PLAY [jboss] *******************************************************************
2026-12-21T17:40:48.4826502Z Monday 21 December 2026  14:40:48 -0300 (0:00:06.727)       0:00:58.631 ******* 
2026-12-21T17:40:48.5376923Z 
2026-12-21T17:40:48.5377797Z TASK [Cria variável build_repository_name] *************************************
2026-12-21T17:40:48.5378101Z ok: [caddeapllx2770.agil.nprd.caixa.gov.br]
2026-12-21T17:40:48.5643290Z Monday 21 December 2026  14:40:48 -0300 (0:00:00.081)       0:00:58.712 ******* 
2026-12-21T17:40:48.6182114Z 
2026-12-21T17:40:48.6183024Z TASK [Buscando diretorio de config] ********************************************
2026-12-21T17:40:48.6183488Z ok: [caddeapllx2770.agil.nprd.caixa.gov.br]
2026-12-21T17:40:48.6480392Z Monday 21 December 2026  14:40:48 -0300 (0:00:00.083)       0:00:58.796 ******* 
2026-12-21T17:40:49.0299441Z 
2026-12-21T17:40:49.0300140Z TASK [Verifica se o arquivo {{ item }}/etc/hosts-{{ sistema_ambiente }} existe] ***
2026-12-21T17:40:49.0300481Z ok: [caddeapllx2770.agil.nprd.caixa.gov.br] => (item=/opt/ads-agent/_work/r12843/a/_SIOPI-relatorio-config)
2026-12-21T17:40:49.3696846Z ok: [caddeapllx2770.agil.nprd.caixa.gov.br] => (item=/opt/ads-agent/_work/r12843/a/_SIOPI-relatorio-config/so)
2026-12-21T17:40:49.3964226Z Monday 21 December 2026  14:40:49 -0300 (0:00:00.748)       0:00:59.545 ******* 
2026-12-21T17:40:49.4466968Z 
2026-12-21T17:40:49.4467607Z PLAY [jboss] *******************************************************************
2026-12-21T17:40:49.4757030Z Monday 21 December 2026  14:40:49 -0300 (0:00:00.079)       0:00:59.624 ******* 
2026-12-21T17:40:50.0957622Z 
2026-12-21T17:40:50.0958347Z TASK [Verifica se o arquivo /opt/jboss-eap/standalone/configuration/custom.sh existe] ***
2026-12-21T17:40:50.0958540Z ok: [caddeapllx2770.agil.nprd.caixa.gov.br]
2026-12-21T17:40:50.1242554Z Monday 21 December 2026  14:40:50 -0300 (0:00:00.648)       0:01:00.272 ******* 
2026-12-21T17:40:50.1922860Z Monday 21 December 2026  14:40:50 -0300 (0:00:00.068)       0:01:00.340 ******* 
2026-12-21T17:40:50.5009898Z 
2026-12-21T17:40:50.5010448Z TASK [Verifica se o arquivo /opt/batch/config/configuration/custom.sh existe] ***
2026-12-21T17:40:50.5010644Z ok: [caddeapllx2770.agil.nprd.caixa.gov.br]
2026-12-21T17:40:50.5283291Z Monday 21 December 2026  14:40:50 -0300 (0:00:00.336)       0:01:00.676 ******* 
2026-12-21T17:40:50.5706856Z 
2026-12-21T17:40:50.5707813Z PLAY [local] *******************************************************************
2026-12-21T17:40:50.5731152Z [WARNING]: Could not match supplied host pattern, ignoring: instance_restart
2026-12-21T17:40:50.5733818Z 
2026-12-21T17:40:50.5734456Z PLAY [instance_restart] ********************************************************
2026-12-21T17:40:50.5734653Z skipping: no hosts matched
2026-12-21T17:40:50.5736971Z [WARNING]: Could not match supplied host pattern, ignoring: machine_reboot
2026-12-21T17:40:50.5739842Z 
2026-12-21T17:40:50.5740031Z PLAY [machine_reboot] **********************************************************
2026-12-21T17:40:50.5740208Z skipping: no hosts matched
2026-12-21T17:40:50.5748857Z 
2026-12-21T17:40:50.5749059Z PLAY [local] *******************************************************************
2026-12-21T17:40:50.5770987Z [WARNING]: Could not match supplied host pattern, ignoring: instance_stop
2026-12-21T17:40:50.5773988Z 
2026-12-21T17:40:50.5774340Z PLAY [instance_stop] ***********************************************************
2026-12-21T17:40:50.5774614Z skipping: no hosts matched
2026-12-21T17:40:50.5777377Z 
2026-12-21T17:40:50.5777629Z PLAY [machine_reboot] **********************************************************
2026-12-21T17:40:50.5777790Z skipping: no hosts matched
2026-12-21T17:40:50.5785723Z 
2026-12-21T17:40:50.5786095Z PLAY [local] *******************************************************************
2026-12-21T17:40:50.5808780Z [WARNING]: Could not match supplied host pattern, ignoring: escopo_execucao
2026-12-21T17:40:50.5811089Z 
2026-12-21T17:40:50.5811344Z PLAY [Executar o Start do Sirot Connector no escopo definido] ******************
2026-12-21T17:40:50.5811501Z skipping: no hosts matched
2026-12-21T17:40:50.5817302Z 
2026-12-21T17:40:50.5817526Z PLAY [local] *******************************************************************
2026-12-21T17:40:50.5841007Z 
2026-12-21T17:40:50.5841524Z PLAY [Executar o Stop do Sirot Connector] **************************************
2026-12-21T17:40:50.5841723Z skipping: no hosts matched
2026-12-21T17:40:50.5847844Z 
2026-12-21T17:40:50.5848071Z PLAY [Configura TSM] ***********************************************************
2026-12-21T17:40:50.5874649Z 
2026-12-21T17:40:50.5874954Z PLAY [jboss] *******************************************************************
2026-12-21T17:40:50.5901968Z 
2026-12-21T17:40:50.5902310Z PLAY [Configura Control-M] *****************************************************
2026-12-21T17:40:50.5936520Z 
2026-12-21T17:40:50.5936712Z PLAY [jboss] *******************************************************************
2026-12-21T17:40:50.5980704Z 
2026-12-21T17:40:50.5980900Z PLAY [jboss] *******************************************************************
2026-12-21T17:40:50.6025849Z 
2026-12-21T17:40:50.6026235Z PLAY [jboss] *******************************************************************
2026-12-21T17:40:50.6062882Z 
2026-12-21T17:40:50.6063224Z PLAY [localhost] ***************************************************************
2026-12-21T17:40:50.6085401Z 
2026-12-21T17:40:50.6085618Z PLAY [jboss] *******************************************************************
2026-12-21T17:40:50.6126800Z 
2026-12-21T17:40:50.6127379Z PLAY [jboss] *******************************************************************
2026-12-21T17:40:50.6152012Z 
2026-12-21T17:40:50.6152547Z PLAY [jboss] *******************************************************************
2026-12-21T17:40:50.6177574Z 
2026-12-21T17:40:50.6177978Z PLAY [localhost] ***************************************************************
2026-12-21T17:40:50.6207244Z 
2026-12-21T17:40:50.6207759Z PLAY [jboss] *******************************************************************
2026-12-21T17:40:50.6271877Z 
2026-12-21T17:40:50.6272280Z PLAY [jboss] *******************************************************************
2026-12-21T17:40:50.6308628Z 
2026-12-21T17:40:50.6309024Z PLAY [jboss] *******************************************************************
2026-12-21T17:40:50.6366974Z 
2026-12-21T17:40:50.6367389Z PLAY [jboss] *******************************************************************
2026-12-21T17:40:50.6418084Z 
2026-12-21T17:40:50.6418401Z PLAY RECAP *********************************************************************
2026-12-21T17:40:50.6418608Z caddeapllx2770.agil.nprd.caixa.gov.br : ok=77   changed=18   unreachable=0    failed=0    skipped=29   rescued=0    ignored=1   
2026-12-21T17:40:50.6418721Z 
2026-12-21T17:40:50.6419920Z Monday 21 December 2026  14:40:50 -0300 (0:00:00.113)       0:01:00.790 ******* 
2026-12-21T17:40:50.6420116Z =============================================================================== 
2026-12-21T17:40:50.6422600Z nfs : Restart networker ------------------------------------------------ 11.84s
2026-12-21T17:40:50.6423276Z Restart Jboss ----------------------------------------------------------- 6.73s
2026-12-21T17:40:50.6423519Z nfs : Montando volume remoto -------------------------------------------- 4.17s
2026-12-21T17:40:50.6423764Z nfs : Instalando o NFS Client ------------------------------------------- 3.75s
2026-12-21T17:40:50.6424002Z maven_artifact ---------------------------------------------------------- 3.00s
2026-12-21T17:40:50.6424272Z Copiando artefatos para o(s) servidor(es) Jboss ------------------------- 1.90s
2026-12-21T17:40:50.6424523Z Gerando fatos de servicos ----------------------------------------------- 1.43s
2026-12-21T17:40:50.6424758Z Create a symbolic link -------------------------------------------------- 0.98s
2026-12-21T17:40:50.6425375Z nfs : Networker | Ensure networker started ------------------------------ 0.91s
2026-12-21T17:40:50.6425954Z Realiza copia do arquivo de Trust Store --------------------------------- 0.81s
2026-12-21T17:40:50.6426207Z Get standalone.conf status ---------------------------------------------- 0.78s
2026-12-21T17:40:50.6426457Z Create a directory ------------------------------------------------------ 0.78s
2026-12-21T17:40:50.6426711Z Verifica se o arquivo  existe ------------------------------------------- 0.77s
2026-12-21T17:40:50.6426954Z Get standalone-full-ha.xml status --------------------------------------- 0.76s
2026-12-21T17:40:50.6427294Z Check directory configuration exists ------------------------------------ 0.76s
2026-12-21T17:40:50.6427552Z Verifica se o arquivo  existe ------------------------------------------- 0.76s
2026-12-21T17:40:50.6428855Z Get standalone-ha.xml status -------------------------------------------- 0.75s
2026-12-21T17:40:50.6429106Z Verifica se o arquivo {{ item }}/etc/hosts-{{ sistema_ambiente }} existe --- 0.75s
2026-12-21T17:40:50.6429352Z Get standalone.xml status ----------------------------------------------- 0.74s
2026-12-21T17:40:50.6429594Z Copiando arquivo standalone-full-ha.xml --------------------------------- 0.73s
2026-12-21T17:40:50.6429766Z Playbook run took 0 days, 0 hours, 1 minutes, 0 seconds
2026-12-21T17:40:50.7214573Z ##[section]Finishing: Deploy Config no JBOSS







passou 


ta partiualo 

2026-12-21T17:39:10.6172284Z ##[section]Starting: Configurando Stack de Monitoração
2026-12-21T17:39:10.6276516Z ==============================================================================
2026-12-21T17:39:10.6276631Z Task         : Bash
2026-12-21T17:39:10.6276682Z Description  : Run a Bash script on macOS, Linux, or Windows
2026-12-21T17:39:10.6276761Z Version      : 3.227.0
2026-12-21T17:39:10.6276813Z Author       : Microsoft Corporation
2026-12-21T17:39:10.6276871Z Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/utility/bash
2026-12-21T17:39:10.6276973Z ==============================================================================
2026-12-21T17:39:10.7461103Z Generating script.
2026-12-21T17:39:10.7473990Z ========================== Starting Command Output ===========================
2026-12-21T17:39:10.7482825Z [command]/bin/bash /opt/ads-agent/_work/_temp/cfc1ef77-799b-4da6-816b-c7bd6ae09b93.sh
2026-12-21T17:39:10.7555329Z ++ echo _SIOPI-relatorio
2026-12-21T17:39:10.7556517Z ++ sed s/_//
2026-12-21T17:39:10.7576230Z + REPO=SIOPI-relatorio
2026-12-21T17:39:10.7579633Z ++ quantidade_vm
2026-12-21T17:39:10.7584208Z /opt/ads-agent/_work/_temp/cfc1ef77-799b-4da6-816b-c7bd6ae09b93.sh: line 3: quantidade_vm: comando não encontrado
2026-12-21T17:39:10.7586172Z + ansible-playbook /opt/ads-agent/_work/r12843/a/esteira-jboss-vm-v2/site.yml --tags monitoracao --skip-tags jboss -e sistema_ambiente=des -e quantidade_vm= -e sistema_nome=siopi-relatorio-des1 -e default_working_directory_tfs=/opt/ads-agent/_work/r12843/a -e build_repository_name_tfs=SIOPI-relatorio -e centralizadora_desenvolvimento=7390 -e centralizadora_operacoes=7259 -e fields_site=BR -e site=ctc_nprd
2026-12-21T17:39:13.0284767Z 
2026-12-21T17:39:13.0285481Z PLAY [local] *******************************************************************
2026-12-21T17:39:13.0909250Z 
2026-12-21T17:39:13.0909900Z PLAY [Configurando o DNS] ******************************************************
2026-12-21T17:39:13.2949823Z 
2026-12-21T17:39:13.2950381Z PLAY [local] *******************************************************************
2026-12-21T17:39:13.3195761Z Monday 21 December 2026  14:39:13 -0300 (0:00:00.352)       0:00:00.352 ******* 
2026-12-21T17:39:14.0144680Z 
2026-12-21T17:39:14.0145553Z TASK [Loga OKD] ****************************************************************
2026-12-21T17:39:14.0149592Z fatal: [127.0.0.1]: FAILED! => {"ansible_facts": {"discovered_interpreter_python": "/usr/bin/python"}, "changed": true, "cmd": "oc login api.produtos4.caixa:6443 --token *** --insecure-skip-tls-verify", "delta": "0:00:00.177404", "end": "2026-12-21 14:39:13.998457", "msg": "non-zero return code", "rc": 1, "start": "2026-12-21 14:39:13.821053", "stderr": "error: The token provided is invalid or expired.", "stderr_lines": ["error: The token provided is invalid or expired."], "stdout": "", "stdout_lines": []}
2026-12-21T17:39:14.0172874Z Monday 21 December 2026  14:39:14 -0300 (0:00:00.697)       0:00:01.050 ******* 
2026-12-21T17:39:14.5559237Z 
2026-12-21T17:39:14.5559825Z TASK [Logout OKD] **************************************************************
2026-12-21T17:39:14.5562345Z fatal: [127.0.0.1]: FAILED! => {"ansible_facts": {"discovered_interpreter_python": "/usr/bin/python"}, "changed": true, "cmd": "oc logout", "delta": "0:00:00.118648", "end": "2026-12-21 14:39:14.540747", "msg": "non-zero return code", "rc": 1, "start": "2026-12-21 14:39:14.422099", "stderr": "error: You must have a token in order to logout.", "stderr_lines": ["error: You must have a token in order to logout."], "stdout": "", "stdout_lines": []}
2026-12-21T17:39:14.5567394Z 
2026-12-21T17:39:14.5567624Z PLAY RECAP *********************************************************************
2026-12-21T17:39:14.5568130Z 127.0.0.1                  : ok=0    changed=0    unreachable=0    failed=2    skipped=0    rescued=0    ignored=0   
2026-12-21T17:39:14.5568343Z 
2026-12-21T17:39:14.5568834Z Monday 21 December 2026  14:39:14 -0300 (0:00:00.539)       0:00:01.590 ******* 
2026-12-21T17:39:14.5569025Z =============================================================================== 
2026-12-21T17:39:14.5569672Z Loga OKD ---------------------------------------------------------------- 0.70s
2026-12-21T17:39:14.5569906Z Logout OKD -------------------------------------------------------------- 0.54s
2026-12-21T17:39:14.5570080Z Playbook run took 0 days, 0 hours, 0 minutes, 1 seconds
2026-12-21T17:39:14.6195109Z ##[error]Bash exited with code '2'.
2026-12-21T17:39:14.6219244Z ##[section]Finishing: Configurando Stack de Monitoração


Mais pe por cona da crise de segurana esse sevidor foi de
