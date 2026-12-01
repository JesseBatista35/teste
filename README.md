2026-12-01T12:41:22.9948054Z ##[section]Starting: Deploy Config no JBOSS
2026-12-01T12:41:22.9951804Z ==============================================================================
2026-12-01T12:41:22.9951882Z Task         : Bash
2026-12-01T12:41:22.9951925Z Description  : Run a Bash script on macOS, Linux, or Windows
2026-12-01T12:41:22.9952011Z Version      : 3.227.0
2026-12-01T12:41:22.9952053Z Author       : Microsoft Corporation
2026-12-01T12:41:22.9952101Z Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/utility/bash
2026-12-01T12:41:22.9952185Z ==============================================================================
2026-12-01T12:41:23.7789174Z Generating script.
2026-12-01T12:41:23.7802499Z ========================== Starting Command Output ===========================
2026-12-01T12:41:23.7811081Z [command]/bin/bash /opt/ads-agent/_work/_temp/3fb27251-3cc9-413f-9a30-78459c393d2b.sh
2026-12-01T12:41:23.7927823Z /opt/ads-agent/_work/_temp/3fb27251-3cc9-413f-9a30-78459c393d2b.sh: line 2: quantidade_vm: comando não encontrado
2026-12-01T12:41:23.7954005Z /opt/ads-agent/_work/_temp/3fb27251-3cc9-413f-9a30-78459c393d2b.sh: line 2: USE_WMQ: comando não encontrado
2026-12-01T12:41:26.1897072Z 
2026-12-01T12:41:26.1898031Z PLAY [local] *******************************************************************
2026-12-01T12:41:26.2219366Z 
2026-12-01T12:41:26.2219915Z PLAY [Configurando o DNS] ******************************************************
2026-12-01T12:41:26.4297852Z 
2026-12-01T12:41:26.4298798Z PLAY [local] *******************************************************************
2026-12-01T12:41:26.4335170Z 
2026-12-01T12:41:26.4335817Z PLAY [Verificando serviços] ****************************************************
2026-12-01T12:41:26.4435263Z 
2026-12-01T12:41:26.4435706Z PLAY [Configuração LDAP] *******************************************************
2026-12-01T12:41:26.4485168Z [WARNING]: Found variable using reserved name: when
2026-12-01T12:41:26.4490829Z 
2026-12-01T12:41:26.4491100Z PLAY [jboss] *******************************************************************
2026-12-01T12:41:26.4908221Z 
2026-12-01T12:41:26.4908910Z PLAY [Stack Jboss] *************************************************************
2026-12-01T12:41:26.5144534Z Tuesday 01 December 2026  09:41:26 -0300 (0:00:00.385)       0:00:00.385 ****** 
2026-12-01T12:41:26.9719179Z 
2026-12-01T12:41:26.9720188Z TASK [Verifica ser o Jboss já foi instalado] ***********************************
2026-12-01T12:41:26.9721017Z [DEPRECATION WARNING]: Distribution rhel 9.9 on host 
2026-12-01T12:41:26.9721442Z caddeapllx2898.agil.nprd.caixa.gov.br should use /usr/libexec/platform-python, 
2026-12-01T12:41:26.9721793Z but is using /usr/bin/python for backward compatibility with prior Ansible 
2026-12-01T12:41:26.9722111Z releases. A future Ansible release will default to using the discovered 
2026-12-01T12:41:26.9722591Z platform python for this host. See https://docs.ansible.com/ansible/2.9/referen
2026-12-01T12:41:26.9723004Z ce_appendices/interpreter_discovery.html for more information. This feature 
2026-12-01T12:41:26.9723371Z will be removed in version 2.12. Deprecation warnings can be disabled by 
2026-12-01T12:41:26.9723672Z setting deprecation_warnings=False in ansible.cfg.
2026-12-01T12:41:26.9723942Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br]
2026-12-01T12:41:26.9756184Z 
2026-12-01T12:41:26.9756555Z PLAY [jboss] *******************************************************************
2026-12-01T12:41:26.9848144Z Tuesday 01 December 2026  09:41:26 -0300 (0:00:00.470)       0:00:00.855 ****** 
2026-12-01T12:41:27.4810910Z 
2026-12-01T12:41:27.4811447Z TASK [Verifica se o arquivo nfs_config.json existe] ****************************
2026-12-01T12:41:27.4811620Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br]
2026-12-01T12:41:27.4851267Z Tuesday 01 December 2026  09:41:27 -0300 (0:00:00.500)       0:00:01.356 ****** 
2026-12-01T12:41:27.5348530Z included: /opt/ads-agent/_work/r16493/a/esteira-jboss-vm-v2/roles/nfs/tasks/get_nfs.yml for caddeapllx2898.agil.nprd.caixa.gov.br
2026-12-01T12:41:27.5399243Z Tuesday 01 December 2026  09:41:27 -0300 (0:00:00.054)       0:00:01.410 ****** 
2026-12-01T12:41:27.6002657Z 
2026-12-01T12:41:27.6003268Z TASK [nfs : Criar variáveis] ***************************************************
2026-12-01T12:41:27.6003441Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br]
2026-12-01T12:41:27.6068269Z Tuesday 01 December 2026  09:41:27 -0300 (0:00:00.066)       0:00:01.477 ****** 
2026-12-01T12:41:29.1801336Z 
2026-12-01T12:41:29.1802091Z TASK [nfs : Coletar variáveis de ambiente] *************************************
2026-12-01T12:41:29.1803822Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br]
2026-12-01T12:41:29.1841989Z Tuesday 01 December 2026  09:41:29 -0300 (0:00:01.577)       0:00:03.055 ****** 
2026-12-01T12:41:29.2294656Z Tuesday 01 December 2026  09:41:29 -0300 (0:00:00.044)       0:00:03.100 ****** 
2026-12-01T12:41:29.2926660Z 
2026-12-01T12:41:29.2927560Z TASK [nfs : Criar variáveis] ***************************************************
2026-12-01T12:41:29.2927832Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br]
2026-12-01T12:41:29.2986696Z Tuesday 01 December 2026  09:41:29 -0300 (0:00:00.069)       0:00:03.169 ****** 
2026-12-01T12:41:29.3455100Z Tuesday 01 December 2026  09:41:29 -0300 (0:00:00.046)       0:00:03.216 ****** 
2026-12-01T12:41:29.3926144Z Tuesday 01 December 2026  09:41:29 -0300 (0:00:00.047)       0:00:03.263 ****** 
2026-12-01T12:41:29.4378920Z Tuesday 01 December 2026  09:41:29 -0300 (0:00:00.045)       0:00:03.308 ****** 
2026-12-01T12:41:29.4838846Z Tuesday 01 December 2026  09:41:29 -0300 (0:00:00.045)       0:00:03.354 ****** 
2026-12-01T12:41:29.5308718Z Tuesday 01 December 2026  09:41:29 -0300 (0:00:00.046)       0:00:03.401 ****** 
2026-12-01T12:41:29.5766001Z Tuesday 01 December 2026  09:41:29 -0300 (0:00:00.045)       0:00:03.447 ****** 
2026-12-01T12:41:29.6225702Z Tuesday 01 December 2026  09:41:29 -0300 (0:00:00.045)       0:00:03.493 ****** 
2026-12-01T12:41:29.6676976Z Tuesday 01 December 2026  09:41:29 -0300 (0:00:00.045)       0:00:03.538 ****** 
2026-12-01T12:41:29.7131126Z 
2026-12-01T12:41:29.7131764Z PLAY [jboss] *******************************************************************
2026-12-01T12:41:29.7177556Z 
2026-12-01T12:41:29.7178400Z PLAY [jboss] *******************************************************************
2026-12-01T12:41:29.7218835Z Tuesday 01 December 2026  09:41:29 -0300 (0:00:00.054)       0:00:03.592 ****** 
2026-12-01T12:41:30.6186387Z 
2026-12-01T12:41:30.6187490Z TASK [Gathering Facts] *********************************************************
2026-12-01T12:41:30.6187698Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br]
2026-12-01T12:41:30.6363519Z Tuesday 01 December 2026  09:41:30 -0300 (0:00:00.914)       0:00:04.507 ****** 
2026-12-01T12:41:32.0236619Z 
2026-12-01T12:41:32.0237480Z TASK [Gerando fatos de servicos] ***********************************************
2026-12-01T12:41:32.0237742Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br]
2026-12-01T12:41:32.0543825Z Tuesday 01 December 2026  09:41:32 -0300 (0:00:01.417)       0:00:05.925 ****** 
2026-12-01T12:41:32.1180582Z 
2026-12-01T12:41:32.1181556Z TASK [Gerando lista de units jboss] ********************************************
2026-12-01T12:41:32.1181769Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br]
2026-12-01T12:41:32.1444308Z Tuesday 01 December 2026  09:41:32 -0300 (0:00:00.089)       0:00:06.015 ****** 
2026-12-01T12:41:32.2144407Z Tuesday 01 December 2026  09:41:32 -0300 (0:00:00.069)       0:00:06.085 ****** 
2026-12-01T12:41:32.2291274Z 
2026-12-01T12:41:32.2291636Z PLAY [Copiando deployments adicionais] *****************************************
2026-12-01T12:41:32.2572204Z Tuesday 01 December 2026  09:41:32 -0300 (0:00:00.042)       0:00:06.128 ****** 
2026-12-01T12:41:32.3161768Z 
2026-12-01T12:41:32.3162744Z TASK [Cria variável build_repository_name] *************************************
2026-12-01T12:41:32.3163039Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br]
2026-12-01T12:41:32.3416609Z Tuesday 01 December 2026  09:41:32 -0300 (0:00:00.084)       0:00:06.212 ****** 
2026-12-01T12:41:32.4002091Z 
2026-12-01T12:41:32.4002834Z TASK [Buscando diretorio de config] ********************************************
2026-12-01T12:41:32.4004509Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br]
2026-12-01T12:41:32.4268309Z Tuesday 01 December 2026  09:41:32 -0300 (0:00:00.085)       0:00:06.297 ****** 
2026-12-01T12:41:32.4835514Z 
2026-12-01T12:41:32.4836114Z TASK [Buscando diretorio de config] ********************************************
2026-12-01T12:41:32.4836342Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br]
2026-12-01T12:41:32.5185509Z Tuesday 01 December 2026  09:41:32 -0300 (0:00:00.091)       0:00:06.389 ****** 
2026-12-01T12:41:33.2128562Z 
2026-12-01T12:41:33.2131221Z TASK [Create a symbolic link] **************************************************
2026-12-01T12:41:33.2131909Z changed: [caddeapllx2898.agil.nprd.caixa.gov.br] => (item=/opt/ads-agent/_work/r16493/a/_SIRTA-legado-esteira-config)
2026-12-01T12:41:33.5992088Z changed: [caddeapllx2898.agil.nprd.caixa.gov.br] => (item=/opt/ads-agent/_work/r16493/a/_SIRTA-legado-esteira-config/jboss)
2026-12-01T12:41:33.6316120Z Tuesday 01 December 2026  09:41:33 -0300 (0:00:01.113)       0:00:07.502 ****** 
2026-12-01T12:41:34.0654796Z 
2026-12-01T12:41:34.0655327Z TASK [Verifica se o arquivo  existe] *******************************************
2026-12-01T12:41:34.0655776Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br] => (item=/opt/ads-agent/_work/r16493/a/_SIRTA-legado-esteira-config)
2026-12-01T12:41:34.4611403Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br] => (item=/opt/ads-agent/_work/r16493/a/_SIRTA-legado-esteira-config/jboss)
2026-12-01T12:41:34.4904371Z Tuesday 01 December 2026  09:41:34 -0300 (0:00:00.858)       0:00:08.361 ****** 
2026-12-01T12:41:34.5822529Z included: /opt/ads-agent/_work/r16493/a/esteira-jboss-vm-v2/roles/jboss/tasks/stack_deployments_custom_block.yml for caddeapllx2898.agil.nprd.caixa.gov.br
2026-12-01T12:41:34.6106166Z Tuesday 01 December 2026  09:41:34 -0300 (0:00:00.120)       0:00:08.481 ****** 
2026-12-01T12:41:35.2219808Z 
2026-12-01T12:41:35.2220355Z TASK [Lendo artefatos do arquivo CSV] ******************************************
2026-12-01T12:41:35.2220520Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br]
2026-12-01T12:41:35.2536821Z Tuesday 01 December 2026  09:41:35 -0300 (0:00:00.642)       0:00:09.124 ****** 
2026-12-01T12:41:35.2637996Z [WARNING]: The loop variable 'item' is already in use. You should set the
2026-12-01T12:41:35.2638391Z `loop_var` value in the `loop_control` option for the task to something else to
2026-12-01T12:41:35.2638678Z avoid variable collisions and unexpected behavior.
2026-12-01T12:41:35.3257180Z 
2026-12-01T12:41:35.3258077Z TASK [Mostra artefatos] ********************************************************
2026-12-01T12:41:35.3258554Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br] => (item={u'version': u'9.9', u'group_id': u'com.ibm.mq', u'extension': u'rar', u'artifact_id': u'wmq.jmsra'}) => {
2026-12-01T12:41:35.3258795Z     "msg": "Artefato: wmq.jmsra - versao 9.9"
2026-12-01T12:41:35.3258924Z }
2026-12-01T12:41:35.3606757Z Tuesday 01 December 2026  09:41:35 -0300 (0:00:00.106)       0:00:09.231 ****** 
2026-12-01T12:41:36.2895594Z 
2026-12-01T12:41:36.2896145Z TASK [maven_artifact] **********************************************************
2026-12-01T12:41:36.2896690Z changed: [caddeapllx2898.agil.nprd.caixa.gov.br] => (item={u'version': u'9.9', u'group_id': u'com.ibm.mq', u'extension': u'rar', u'artifact_id': u'wmq.jmsra'})
2026-12-01T12:41:36.3381304Z Tuesday 01 December 2026  09:41:36 -0300 (0:00:00.977)       0:00:10.208 ****** 
2026-12-01T12:41:36.9075883Z 
2026-12-01T12:41:36.9076452Z TASK [Copiando artefatos para o(s) servidor(es) Jboss] *************************
2026-12-01T12:41:36.9076709Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br]
2026-12-01T12:41:36.9357226Z Tuesday 01 December 2026  09:41:36 -0300 (0:00:00.597)       0:00:10.806 ****** 
2026-12-01T12:41:36.9906746Z 
2026-12-01T12:41:36.9907303Z PLAY [Copiando modules adicionais] *********************************************
2026-12-01T12:41:37.0208570Z Tuesday 01 December 2026  09:41:37 -0300 (0:00:00.085)       0:00:10.891 ****** 
2026-12-01T12:41:37.0867249Z 
2026-12-01T12:41:37.0868196Z TASK [Cria variável build_repository_name] *************************************
2026-12-01T12:41:37.0868499Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br]
2026-12-01T12:41:37.1230999Z Tuesday 01 December 2026  09:41:37 -0300 (0:00:00.102)       0:00:10.993 ****** 
2026-12-01T12:41:37.1843415Z 
2026-12-01T12:41:37.1843963Z TASK [Buscando diretorio de config] ********************************************
2026-12-01T12:41:37.1844587Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br]
2026-12-01T12:41:37.2103923Z Tuesday 01 December 2026  09:41:37 -0300 (0:00:00.087)       0:00:11.081 ****** 
2026-12-01T12:41:37.2653461Z 
2026-12-01T12:41:37.2654336Z TASK [Buscando diretorio de config] ********************************************
2026-12-01T12:41:37.2654602Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br]
2026-12-01T12:41:37.2970275Z Tuesday 01 December 2026  09:41:37 -0300 (0:00:00.086)       0:00:11.167 ****** 
2026-12-01T12:41:37.7891530Z 
2026-12-01T12:41:37.7892016Z TASK [Create a directory] ******************************************************
2026-12-01T12:41:37.7892605Z changed: [caddeapllx2898.agil.nprd.caixa.gov.br] => (item=/opt/ads-agent/_work/r16493/a/_SIRTA-legado-esteira-config)
2026-12-01T12:41:38.1958940Z changed: [caddeapllx2898.agil.nprd.caixa.gov.br] => (item=/opt/ads-agent/_work/r16493/a/_SIRTA-legado-esteira-config/jboss)
2026-12-01T12:41:38.2282936Z Tuesday 01 December 2026  09:41:38 -0300 (0:00:00.931)       0:00:12.099 ****** 
2026-12-01T12:41:38.7304096Z 
2026-12-01T12:41:38.7304637Z TASK [Verifica se o arquivo  existe] *******************************************
2026-12-01T12:41:38.7305083Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br] => (item=/opt/ads-agent/_work/r16493/a/_SIRTA-legado-esteira-config)
2026-12-01T12:41:39.1425314Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br] => (item=/opt/ads-agent/_work/r16493/a/_SIRTA-legado-esteira-config/jboss)
2026-12-01T12:41:39.1709046Z Tuesday 01 December 2026  09:41:39 -0300 (0:00:00.942)       0:00:13.041 ****** 
2026-12-01T12:41:39.2733217Z included: /opt/ads-agent/_work/r16493/a/esteira-jboss-vm-v2/roles/jboss/tasks/stack_modules_custom_block.yml for caddeapllx2898.agil.nprd.caixa.gov.br
2026-12-01T12:41:39.3044875Z Tuesday 01 December 2026  09:41:39 -0300 (0:00:00.133)       0:00:13.175 ****** 
2026-12-01T12:41:39.7682873Z 
2026-12-01T12:41:39.7683821Z TASK [Lendo artefatos do arquivo CSV] ******************************************
2026-12-01T12:41:39.7684028Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br]
2026-12-01T12:41:39.7998162Z Tuesday 01 December 2026  09:41:39 -0300 (0:00:00.495)       0:00:13.670 ****** 
2026-12-01T12:41:39.8096924Z [WARNING]: The loop variable 'item' is already in use. You should set the
2026-12-01T12:41:39.8097431Z `loop_var` value in the `loop_control` option for the task to something else to
2026-12-01T12:41:39.8097736Z avoid variable collisions and unexpected behavior.
2026-12-01T12:41:39.8497383Z 
2026-12-01T12:41:39.8497921Z TASK [Mostra lista de artefatos] ***********************************************
2026-12-01T12:41:39.8498420Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br] => (item={u'version': u'12.2.0.1', u'group_id': u'com.oracle.jdbc', u'extension': u'jar', u'artifact_id': u'ojdbc8'}) => {
2026-12-01T12:41:39.8499119Z     "msg": "Artefato: ojdbc8 - versao 12.2.0.1"
2026-12-01T12:41:39.8499235Z }
2026-12-01T12:41:39.8775467Z Tuesday 01 December 2026  09:41:39 -0300 (0:00:00.077)       0:00:13.748 ****** 
2026-12-01T12:41:40.2928827Z 
2026-12-01T12:41:40.2929590Z TASK [Listar arquivos no diretório baixados anteriormente] *********************
2026-12-01T12:41:40.2929766Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br]
2026-12-01T12:41:40.3263895Z Tuesday 01 December 2026  09:41:40 -0300 (0:00:00.448)       0:00:14.197 ****** 
2026-12-01T12:41:40.3686474Z [WARNING]: conditional statements should not include jinja2 templating
2026-12-01T12:41:40.3686912Z delimiters such as {{ }} or {% %}. Found: '{{ inner_item.artifact_id }}-{{
2026-12-01T12:41:40.3687617Z inner_item.version }}.{{ inner_item.extension|default('jar',true) }}' not in
2026-12-01T12:41:40.3687849Z files_found.files | map(attribute='path') | map('basename') | list
2026-12-01T12:41:42.3932510Z 
2026-12-01T12:41:42.3934118Z TASK [maven_artifact] **********************************************************
2026-12-01T12:41:42.3934671Z changed: [caddeapllx2898.agil.nprd.caixa.gov.br] => (item={u'version': u'12.2.0.1', u'group_id': u'com.oracle.jdbc', u'extension': u'jar', u'artifact_id': u'ojdbc8'})
2026-12-01T12:41:42.4227868Z Tuesday 01 December 2026  09:41:42 -0300 (0:00:02.096)       0:00:16.293 ****** 
2026-12-01T12:41:42.8917327Z 
2026-12-01T12:41:42.8918231Z TASK [Verifica se o arquivo jboss-modules-custom tem conteudo] *****************
2026-12-01T12:41:42.8918471Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br]
2026-12-01T12:41:42.9191116Z Tuesday 01 December 2026  09:41:42 -0300 (0:00:00.496)       0:00:16.789 ****** 
2026-12-01T12:41:43.7858250Z 
2026-12-01T12:41:43.7859441Z TASK [Copiando artefatos (Modules) para o(s) servidor(es) Jboss] ***************
2026-12-01T12:41:43.7859651Z changed: [caddeapllx2898.agil.nprd.caixa.gov.br]
2026-12-01T12:41:43.8127743Z Tuesday 01 December 2026  09:41:43 -0300 (0:00:00.893)       0:00:17.683 ****** 
2026-12-01T12:41:44.3384929Z 
2026-12-01T12:41:44.3386001Z TASK [Copiando artefato (jboss-custom.cli) para o(s) servidor(es) Jboss] *******
2026-12-01T12:41:44.3386246Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br]
2026-12-01T12:41:44.3656491Z Tuesday 01 December 2026  09:41:44 -0300 (0:00:00.552)       0:00:18.236 ****** 
2026-12-01T12:41:48.7297227Z 
2026-12-01T12:41:48.7297962Z TASK [Executando o jboss-custom.cli] *******************************************
2026-12-01T12:41:48.7298146Z changed: [caddeapllx2898.agil.nprd.caixa.gov.br]
2026-12-01T12:41:48.7561789Z Tuesday 01 December 2026  09:41:48 -0300 (0:00:04.390)       0:00:22.627 ****** 
2026-12-01T12:41:50.9368371Z 
2026-12-01T12:41:50.9368927Z TASK [Encontrar todos os arquivos module.xml] **********************************
2026-12-01T12:41:50.9369104Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br]
2026-12-01T12:41:51.3766419Z Tuesday 01 December 2026  09:41:51 -0300 (0:00:02.620)       0:00:25.247 ****** 
2026-12-01T12:41:53.1394233Z 
2026-12-01T12:41:53.1394985Z TASK [Filtrar arquivos dentro da pasta system na raiz] *************************
2026-12-01T12:41:53.1395576Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br]
2026-12-01T12:41:53.5315806Z Tuesday 01 December 2026  09:41:53 -0300 (0:00:02.154)       0:00:27.402 ****** 
2026-12-01T12:41:54.0842212Z 
2026-12-01T12:41:54.0842840Z TASK [Filtrar arquivos fora da pasta system na raiz] ***************************
2026-12-01T12:41:54.0843021Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br]
2026-12-01T12:41:54.1284581Z Tuesday 01 December 2026  09:41:54 -0300 (0:00:00.596)       0:00:27.999 ****** 
2026-12-01T12:41:54.5134772Z 
2026-12-01T12:41:54.5135984Z TASK [Modificar versões nas dependências dentro das tags <module>] *************
2026-12-01T12:41:54.5136861Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br] => (item={u'islnk': False, u'uid': 0, u'rgrp': True, u'xoth': False, u'rusr': True, u'woth': False, u'nlink': 1, u'issock': False, u'mtime': 1796069992.163224, u'gr_name': u'root', u'path': u'/opt/jboss-eap/modules/com/ibm/mq/main/module.xml', u'xusr': False, u'atime': 1796070035.8766706, u'inode': 17119207, u'isgid': False, u'size': 193, u'isdir': False, u'ctime': 1796069992.163224, u'isblk': False, u'wgrp': False, u'xgrp': False, u'isuid': False, u'dev': 64770, u'roth': True, u'isreg': True, u'isfifo': False, u'mode': u'0644', u'pw_name': u'root', u'gid': 0, u'ischr': False, u'wusr': True})
2026-12-01T12:41:54.5436888Z Tuesday 01 December 2026  09:41:54 -0300 (0:00:00.415)       0:00:28.414 ****** 
2026-12-01T12:41:54.5892961Z 
2026-12-01T12:41:54.5893804Z PLAY [jboss] *******************************************************************
2026-12-01T12:41:54.6181298Z Tuesday 01 December 2026  09:41:54 -0300 (0:00:00.074)       0:00:28.488 ****** 
2026-12-01T12:41:54.6804627Z 
2026-12-01T12:41:54.6805846Z TASK [Setando a versão do Jboss] ***********************************************
2026-12-01T12:41:54.6806061Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br]
2026-12-01T12:41:54.7063132Z Tuesday 01 December 2026  09:41:54 -0300 (0:00:00.088)       0:00:28.577 ****** 
2026-12-01T12:41:54.7646034Z 
2026-12-01T12:41:54.7647083Z TASK [Cria variável build_repository_name_tfs] *********************************
2026-12-01T12:41:54.7647260Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br]
2026-12-01T12:41:54.7900978Z Tuesday 01 December 2026  09:41:54 -0300 (0:00:00.083)       0:00:28.660 ****** 
2026-12-01T12:41:54.8490535Z 
2026-12-01T12:41:54.8491067Z TASK [Buscando diretorio de config] ********************************************
2026-12-01T12:41:54.8491236Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br]
2026-12-01T12:41:54.8762892Z Tuesday 01 December 2026  09:41:54 -0300 (0:00:00.086)       0:00:28.747 ****** 
2026-12-01T12:41:55.4153342Z 
2026-12-01T12:41:55.4153881Z TASK [Copy common_start.sh] ****************************************************
2026-12-01T12:41:55.4154040Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br]
2026-12-01T12:41:55.4416106Z Tuesday 01 December 2026  09:41:55 -0300 (0:00:00.565)       0:00:29.312 ****** 
2026-12-01T12:41:55.9746280Z 
2026-12-01T12:41:55.9746877Z TASK [Copy template script] ****************************************************
2026-12-01T12:41:55.9747050Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br]
2026-12-01T12:41:56.0017982Z Tuesday 01 December 2026  09:41:56 -0300 (0:00:00.560)       0:00:29.872 ****** 
2026-12-01T12:41:56.5466105Z 
2026-12-01T12:41:56.5467163Z TASK [JBoss systemd wrapper for sysvinit script mode domain] *******************
2026-12-01T12:41:56.5467323Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br]
2026-12-01T12:41:56.5730286Z Tuesday 01 December 2026  09:41:56 -0300 (0:00:00.571)       0:00:30.443 ****** 
2026-12-01T12:41:57.2871035Z 
2026-12-01T12:41:57.2872025Z TASK [Realiza copia do arquivo de Trust Store] *********************************
2026-12-01T12:41:57.2872242Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br]
2026-12-01T12:41:57.3144743Z Tuesday 01 December 2026  09:41:57 -0300 (0:00:00.741)       0:00:31.185 ****** 
2026-12-01T12:41:57.3885182Z Tuesday 01 December 2026  09:41:57 -0300 (0:00:00.074)       0:00:31.259 ****** 
2026-12-01T12:41:57.4779631Z Tuesday 01 December 2026  09:41:57 -0300 (0:00:00.089)       0:00:31.348 ****** 
2026-12-01T12:41:57.9362909Z 
2026-12-01T12:41:57.9363426Z TASK [Check directory configuration exists] ************************************
2026-12-01T12:41:57.9363863Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br] => (item=/opt/ads-agent/_work/r16493/a/_SIRTA-legado-esteira-config)
2026-12-01T12:41:58.4079734Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br] => (item=/opt/ads-agent/_work/r16493/a/_SIRTA-legado-esteira-config/jboss)
2026-12-01T12:41:58.4361450Z Tuesday 01 December 2026  09:41:58 -0300 (0:00:00.958)       0:00:32.306 ****** 
2026-12-01T12:42:00.7237267Z 
2026-12-01T12:42:00.7237857Z TASK [Copiando arquivos para jboss.server.config.dir] **************************
2026-12-01T12:42:00.7239432Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br] => (item={u'item': u'/opt/ads-agent/_work/r16493/a/_SIRTA-legado-esteira-config', u'stat': {u'charset': u'binary', u'uid': 1000, u'exists': True, u'attr_flags': u'', u'woth': False, u'device_type': 0, u'mtime': 1796128665.5324953, u'block_size': 4096, u'inode': 151034723, u'isgid': False, u'size': 40, u'wgrp': False, u'executable': True, u'isuid': False, u'readable': True, u'isreg': False, u'version': u'1740859044', u'pw_name': u'sadscp01', u'gid': 1000, u'ischr': False, u'wusr': True, u'writeable': True, u'mimetype': u'inode/directory', u'blocks': 0, u'xoth': True, u'islnk': False, u'nlink': 4, u'issock': False, u'rgrp': True, u'gr_name': u'sadscp01', u'path': u'/opt/ads-agent/_work/r16493/a/_SIRTA-legado-esteira-config/configuration', u'xusr': True, u'atime': 1796128701.8180182, u'isdir': True, u'ctime': 1796128665.5324953, u'isblk': False, u'xgrp': True, u'dev': 64771, u'roth': True, u'isfifo': False, u'mode': u'0755', u'rusr': True, u'attributes': []}, u'ansible_loop_var': u'item', u'failed': False, u'invocation': {u'module_args': {u'follow': False, u'get_checksum': True, u'path': u'/opt/ads-agent/_work/r16493/a/_SIRTA-legado-esteira-config/configuration', u'checksum_algorithm': u'sha1', u'get_md5': False, u'get_mime': True, u'get_attributes': True}}, u'changed': False})
2026-12-01T12:42:00.7613628Z Tuesday 01 December 2026  09:42:00 -0300 (0:00:02.325)       0:00:34.632 ****** 
2026-12-01T12:42:01.2277126Z 
2026-12-01T12:42:01.2277872Z TASK [Get standalone-full-ha.xml status] ***************************************
2026-12-01T12:42:01.2278180Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br] => (item=/opt/ads-agent/_work/r16493/a/_SIRTA-legado-esteira-config)
2026-12-01T12:42:01.6540493Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br] => (item=/opt/ads-agent/_work/r16493/a/_SIRTA-legado-esteira-config/jboss)
2026-12-01T12:42:01.6838119Z Tuesday 01 December 2026  09:42:01 -0300 (0:00:00.922)       0:00:35.554 ****** 
2026-12-01T12:42:02.3048894Z 
2026-12-01T12:42:02.3049585Z TASK [Copiando arquivo standalone-full-ha.xml] *********************************
2026-12-01T12:42:02.3051217Z changed: [caddeapllx2898.agil.nprd.caixa.gov.br] => (item={u'item': u'/opt/ads-agent/_work/r16493/a/_SIRTA-legado-esteira-config/jboss', u'stat': {u'charset': u'us-ascii', u'uid': 1000, u'exists': True, u'attr_flags': u'', u'woth': False, u'device_type': 0, u'mtime': 1796128794.8007958, u'block_size': 4096, u'inode': 167788763, u'isgid': False, u'size': 50312, u'wgrp': False, u'executable': False, u'isuid': False, u'readable': True, u'isreg': True, u'version': u'1823728139', u'pw_name': u'sadscp01', u'gid': 1000, u'ischr': False, u'wusr': True, u'writeable': True, u'mimetype': u'application/xml', u'blocks': 104, u'xoth': False, u'islnk': False, u'nlink': 1, u'issock': False, u'rgrp': True, u'gr_name': u'sadscp01', u'path': u'/opt/ads-agent/_work/r16493/a/_SIRTA-legado-esteira-config/jboss/standalone-full-ha.xml', u'xusr': False, u'atime': 1796128794.8017957, u'isdir': False, u'ctime': 1796128794.8007958, u'isblk': False, u'checksum': u'5bbcb8b8e4454a58f73ad1cc81352778de62b6a1', u'dev': 64771, u'roth': True, u'isfifo': False, u'mode': u'0644', u'xgrp': False, u'rusr': True, u'attributes': []}, u'ansible_loop_var': u'item', u'failed': False, u'invocation': {u'module_args': {u'follow': False, u'get_checksum': True, u'path': u'/opt/ads-agent/_work/r16493/a/_SIRTA-legado-esteira-config/jboss/standalone-full-ha.xml', u'checksum_algorithm': u'sha1', u'get_md5': False, u'get_mime': True, u'get_attributes': True}}, u'changed': False})
2026-12-01T12:42:02.3407038Z Tuesday 01 December 2026  09:42:02 -0300 (0:00:00.656)       0:00:36.211 ****** 
2026-12-01T12:42:02.7979189Z 
2026-12-01T12:42:02.7979932Z TASK [Get standalone-ha.xml status] ********************************************
2026-12-01T12:42:02.7980232Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br] => (item=/opt/ads-agent/_work/r16493/a/_SIRTA-legado-esteira-config)
2026-12-01T12:42:03.1893072Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br] => (item=/opt/ads-agent/_work/r16493/a/_SIRTA-legado-esteira-config/jboss)
2026-12-01T12:42:03.2187041Z Tuesday 01 December 2026  09:42:03 -0300 (0:00:00.877)       0:00:37.089 ****** 
2026-12-01T12:42:03.3133902Z Tuesday 01 December 2026  09:42:03 -0300 (0:00:00.094)       0:00:37.184 ****** 
2026-12-01T12:42:03.7989267Z 
2026-12-01T12:42:03.7990189Z TASK [Get standalone.xml status] ***********************************************
2026-12-01T12:42:03.7990653Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br] => (item=/opt/ads-agent/_work/r16493/a/_SIRTA-legado-esteira-config)
2026-12-01T12:42:04.1863855Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br] => (item=/opt/ads-agent/_work/r16493/a/_SIRTA-legado-esteira-config/jboss)
2026-12-01T12:42:04.2140346Z Tuesday 01 December 2026  09:42:04 -0300 (0:00:00.900)       0:00:38.084 ****** 
2026-12-01T12:42:04.2983498Z Tuesday 01 December 2026  09:42:04 -0300 (0:00:00.084)       0:00:38.169 ****** 
2026-12-01T12:42:04.7486285Z 
2026-12-01T12:42:04.7486756Z TASK [Get standalone.conf status] **********************************************
2026-12-01T12:42:04.7489120Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br] => (item=/opt/ads-agent/_work/r16493/a/_SIRTA-legado-esteira-config)
2026-12-01T12:42:05.1503658Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br] => (item=/opt/ads-agent/_work/r16493/a/_SIRTA-legado-esteira-config/jboss)
2026-12-01T12:42:05.1792811Z Tuesday 01 December 2026  09:42:05 -0300 (0:00:00.880)       0:00:39.050 ****** 
2026-12-01T12:42:05.7239705Z 
2026-12-01T12:42:05.7240248Z TASK [Copiando arquivo standalone.conf] ****************************************
2026-12-01T12:42:05.7241926Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br] => (item={u'item': u'/opt/ads-agent/_work/r16493/a/_SIRTA-legado-esteira-config/jboss', u'stat': {u'charset': u'us-ascii', u'uid': 1000, u'exists': True, u'attr_flags': u'', u'woth': False, u'device_type': 0, u'mtime': 1796128794.8107958, u'block_size': 4096, u'inode': 167788764, u'isgid': False, u'size': 4054, u'wgrp': False, u'executable': False, u'isuid': False, u'readable': True, u'isreg': True, u'version': u'18446744072786785924', u'pw_name': u'sadscp01', u'gid': 1000, u'ischr': False, u'wusr': True, u'writeable': True, u'mimetype': u'text/plain', u'blocks': 8, u'xoth': False, u'islnk': False, u'nlink': 1, u'issock': False, u'rgrp': True, u'gr_name': u'sadscp01', u'path': u'/opt/ads-agent/_work/r16493/a/_SIRTA-legado-esteira-config/jboss/standalone.conf', u'xusr': False, u'atime': 1796128794.8117957, u'isdir': False, u'ctime': 1796128794.8107958, u'isblk': False, u'checksum': u'beb5dbb047ce7327878e261b27650e5603e10241', u'dev': 64771, u'roth': True, u'isfifo': False, u'mode': u'0644', u'xgrp': False, u'rusr': True, u'attributes': []}, u'ansible_loop_var': u'item', u'failed': False, u'invocation': {u'module_args': {u'follow': False, u'get_checksum': True, u'path': u'/opt/ads-agent/_work/r16493/a/_SIRTA-legado-esteira-config/jboss/standalone.conf', u'checksum_algorithm': u'sha1', u'get_md5': False, u'get_mime': True, u'get_attributes': True}}, u'changed': False})
2026-12-01T12:42:05.7546154Z Tuesday 01 December 2026  09:42:05 -0300 (0:00:00.575)       0:00:39.625 ****** 
2026-12-01T12:42:06.4131546Z 
2026-12-01T12:42:06.4132109Z TASK [Restart Zabbix] **********************************************************
2026-12-01T12:42:06.4132640Z fatal: [caddeapllx2898.agil.nprd.caixa.gov.br]: FAILED! => {"changed": false, "msg": "Could not find the requested service zabbix-agent: host"}
2026-12-01T12:42:06.4132818Z ...ignoring
2026-12-01T12:42:06.4403516Z Tuesday 01 December 2026  09:42:06 -0300 (0:00:00.685)       0:00:40.311 ****** 
2026-12-01T12:42:06.5098735Z Tuesday 01 December 2026  09:42:06 -0300 (0:00:00.069)       0:00:40.380 ****** 
2026-12-01T12:42:06.5454895Z [WARNING]: conditional statements should not include jinja2 templating
2026-12-01T12:42:06.5455431Z delimiters such as {{ }} or {% %}. Found: {{ lookup('env','HSM') |
2026-12-01T12:42:06.5455650Z default('false', true) | bool }}
2026-12-01T12:42:06.5554747Z Tuesday 01 December 2026  09:42:06 -0300 (0:00:00.045)       0:00:40.426 ****** 
2026-12-01T12:42:19.2900690Z 
2026-12-01T12:42:19.2901297Z RUNNING HANDLER [Restart Jboss] ************************************************
2026-12-01T12:42:19.2901863Z changed: [caddeapllx2898.agil.nprd.caixa.gov.br]
2026-12-01T12:42:19.2937784Z 
2026-12-01T12:42:19.2938383Z PLAY [jboss] *******************************************************************
2026-12-01T12:42:19.2974886Z 
2026-12-01T12:42:19.2975326Z PLAY [jboss] *******************************************************************
2026-12-01T12:42:19.3006085Z 
2026-12-01T12:42:19.3006322Z PLAY [jboss] *******************************************************************
2026-12-01T12:42:19.3286349Z Tuesday 01 December 2026  09:42:19 -0300 (0:00:12.773)       0:00:53.199 ****** 
2026-12-01T12:42:19.3883136Z 
2026-12-01T12:42:19.3884250Z TASK [Cria variável build_repository_name] *************************************
2026-12-01T12:42:19.3884940Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br]
2026-12-01T12:42:19.4165188Z Tuesday 01 December 2026  09:42:19 -0300 (0:00:00.087)       0:00:53.287 ****** 
2026-12-01T12:42:19.4758165Z 
2026-12-01T12:42:19.4758735Z TASK [Buscando diretorio de config] ********************************************
2026-12-01T12:42:19.4758900Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br]
2026-12-01T12:42:19.5079831Z Tuesday 01 December 2026  09:42:19 -0300 (0:00:00.091)       0:00:53.378 ****** 
2026-12-01T12:42:19.9919481Z 
2026-12-01T12:42:19.9920754Z TASK [Verifica se o arquivo {{ item }}/etc/hosts-{{ sistema_ambiente }} existe] ***
2026-12-01T12:42:19.9921106Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br] => (item=/opt/ads-agent/_work/r16493/a/_SIRTA-legado-esteira-config)
2026-12-01T12:42:20.3984168Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br] => (item=/opt/ads-agent/_work/r16493/a/_SIRTA-legado-esteira-config/so)
2026-12-01T12:42:20.4352299Z Tuesday 01 December 2026  09:42:20 -0300 (0:00:00.926)       0:00:54.305 ****** 
2026-12-01T12:42:20.5019980Z 
2026-12-01T12:42:20.5020531Z PLAY [jboss] *******************************************************************
2026-12-01T12:42:20.5312126Z Tuesday 01 December 2026  09:42:20 -0300 (0:00:00.096)       0:00:54.401 ****** 
2026-12-01T12:42:20.8143602Z 
2026-12-01T12:42:20.8144284Z TASK [Verifica se o arquivo /opt/jboss-eap/standalone/configuration/custom.sh existe] ***
2026-12-01T12:42:20.8144462Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br]
2026-12-01T12:42:20.8411636Z Tuesday 01 December 2026  09:42:20 -0300 (0:00:00.309)       0:00:54.711 ****** 
2026-12-01T12:42:20.9145896Z Tuesday 01 December 2026  09:42:20 -0300 (0:00:00.073)       0:00:54.785 ****** 
2026-12-01T12:42:21.1679226Z 
2026-12-01T12:42:21.1679770Z TASK [Verifica se o arquivo /opt/batch/config/configuration/custom.sh existe] ***
2026-12-01T12:42:21.1679945Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br]
2026-12-01T12:42:21.1952654Z Tuesday 01 December 2026  09:42:21 -0300 (0:00:00.280)       0:00:55.066 ****** 
2026-12-01T12:42:21.2414588Z 
2026-12-01T12:42:21.2415120Z PLAY [local] *******************************************************************
2026-12-01T12:42:21.2447499Z [WARNING]: Could not match supplied host pattern, ignoring: instance_restart
2026-12-01T12:42:21.2450342Z 
2026-12-01T12:42:21.2450505Z PLAY [instance_restart] ********************************************************
2026-12-01T12:42:21.2450944Z skipping: no hosts matched
2026-12-01T12:42:21.2453684Z [WARNING]: Could not match supplied host pattern, ignoring: machine_reboot
2026-12-01T12:42:21.2456780Z 
2026-12-01T12:42:21.2457250Z PLAY [machine_reboot] **********************************************************
2026-12-01T12:42:21.2457432Z skipping: no hosts matched
2026-12-01T12:42:21.2464167Z 
2026-12-01T12:42:21.2464355Z PLAY [local] *******************************************************************
2026-12-01T12:42:21.2491532Z [WARNING]: Could not match supplied host pattern, ignoring: instance_stop
2026-12-01T12:42:21.2495103Z 
2026-12-01T12:42:21.2495346Z PLAY [instance_stop] ***********************************************************
2026-12-01T12:42:21.2495497Z skipping: no hosts matched
2026-12-01T12:42:21.2498882Z 
2026-12-01T12:42:21.2499122Z PLAY [machine_reboot] **********************************************************
2026-12-01T12:42:21.2499701Z skipping: no hosts matched
2026-12-01T12:42:21.2505665Z 
2026-12-01T12:42:21.2505822Z PLAY [local] *******************************************************************
2026-12-01T12:42:21.2530512Z [WARNING]: Could not match supplied host pattern, ignoring: escopo_execucao
2026-12-01T12:42:21.2534019Z 
2026-12-01T12:42:21.2534187Z PLAY [Executar o Start do Sirot Connector no escopo definido] ******************
2026-12-01T12:42:21.2534710Z skipping: no hosts matched
2026-12-01T12:42:21.2544141Z 
2026-12-01T12:42:21.2544392Z PLAY [local] *******************************************************************
2026-12-01T12:42:21.2567855Z 
2026-12-01T12:42:21.2568144Z PLAY [Executar o Stop do Sirot Connector] **************************************
2026-12-01T12:42:21.2568289Z skipping: no hosts matched
2026-12-01T12:42:21.2575946Z 
2026-12-01T12:42:21.2576343Z PLAY [Configura TSM] ***********************************************************
2026-12-01T12:42:21.2606591Z 
2026-12-01T12:42:21.2606999Z PLAY [jboss] *******************************************************************
2026-12-01T12:42:21.2639979Z 
2026-12-01T12:42:21.2640637Z PLAY [Configura Control-M] *****************************************************
2026-12-01T12:42:21.2677590Z 
2026-12-01T12:42:21.2678015Z PLAY [jboss] *******************************************************************
2026-12-01T12:42:21.2723134Z 
2026-12-01T12:42:21.2723514Z PLAY [jboss] *******************************************************************
2026-12-01T12:42:21.2780020Z 
2026-12-01T12:42:21.2780463Z PLAY [jboss] *******************************************************************
2026-12-01T12:42:21.2821215Z 
2026-12-01T12:42:21.2821597Z PLAY [jboss] *******************************************************************
2026-12-01T12:42:21.2852241Z 
2026-12-01T12:42:21.2852650Z PLAY [jboss] *******************************************************************
2026-12-01T12:42:21.2880465Z 
2026-12-01T12:42:21.2880634Z PLAY [localhost] ***************************************************************
2026-12-01T12:42:21.2912442Z 
2026-12-01T12:42:21.2912763Z PLAY [jboss] *******************************************************************
2026-12-01T12:42:21.2974234Z 
2026-12-01T12:42:21.2974756Z PLAY [jboss] *******************************************************************
2026-12-01T12:42:21.3015606Z 
2026-12-01T12:42:21.3016063Z PLAY [jboss] *******************************************************************
2026-12-01T12:42:21.3058880Z 
2026-12-01T12:42:21.3059199Z PLAY RECAP *********************************************************************
2026-12-01T12:42:21.3059927Z caddeapllx2898.agil.nprd.caixa.gov.br : ok=59   changed=8    unreachable=0    failed=0    skipped=23   rescued=0    ignored=1   
2026-12-01T12:42:21.3060074Z 
2026-12-01T12:42:21.3060476Z Tuesday 01 December 2026  09:42:21 -0300 (0:00:00.111)       0:00:55.177 ****** 
2026-12-01T12:42:21.3060673Z =============================================================================== 
2026-12-01T12:42:21.3066084Z Restart Jboss ---------------------------------------------------------- 12.77s
2026-12-01T12:42:21.3066764Z Executando o jboss-custom.cli ------------------------------------------- 4.39s
2026-12-01T12:42:21.3067041Z Encontrar todos os arquivos module.xml ---------------------------------- 2.62s
2026-12-01T12:42:21.3067276Z Copiando arquivos para jboss.server.config.dir -------------------------- 2.33s
2026-12-01T12:42:21.3067508Z Filtrar arquivos dentro da pasta system na raiz ------------------------- 2.15s
2026-12-01T12:42:21.3067805Z maven_artifact ---------------------------------------------------------- 2.10s
2026-12-01T12:42:21.3068054Z nfs : Coletar variáveis de ambiente ------------------------------------- 1.58s
2026-12-01T12:42:21.3068280Z Gerando fatos de servicos ----------------------------------------------- 1.42s
2026-12-01T12:42:21.3068499Z Create a symbolic link -------------------------------------------------- 1.11s
2026-12-01T12:42:21.3069249Z maven_artifact ---------------------------------------------------------- 0.98s
2026-12-01T12:42:21.3069485Z Check directory configuration exists ------------------------------------ 0.96s
2026-12-01T12:42:21.3069712Z Verifica se o arquivo  existe ------------------------------------------- 0.94s
2026-12-01T12:42:21.3069936Z Create a directory ------------------------------------------------------ 0.93s
2026-12-01T12:42:21.3070161Z Verifica se o arquivo {{ item }}/etc/hosts-{{ sistema_ambiente }} existe --- 0.93s
2026-12-01T12:42:21.3070382Z Get standalone-full-ha.xml status --------------------------------------- 0.92s
2026-12-01T12:42:21.3073503Z Gathering Facts --------------------------------------------------------- 0.91s
2026-12-01T12:42:21.3074040Z Get standalone.xml status ----------------------------------------------- 0.90s
2026-12-01T12:42:21.3074281Z Copiando artefatos (Modules) para o(s) servidor(es) Jboss --------------- 0.89s
2026-12-01T12:42:21.3074531Z Get standalone.conf status ---------------------------------------------- 0.88s
2026-12-01T12:42:21.3074759Z Get standalone-ha.xml status -------------------------------------------- 0.88s
2026-12-01T12:42:21.3074920Z Playbook run took 0 days, 0 hours, 0 minutes, 55 seconds
2026-12-01T12:42:21.4240364Z ##[section]Finishing: Deploy Config no JBOSS
