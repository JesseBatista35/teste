Gostaria de solicitar a correção do problema apresentado na esteira devops no step "Configura Control-M", o erro apontado indica algum problema com o acesso ao NFS, conforme o log abaixo:

2026-11-30T15:58:53.9649286Z TASK [nfs : Falhar quando endpoint NFS estiver indisponivel] *******************
2026-11-30T15:58:53.9649477Z fatal: [caddeapllx1790.agil.nprd.caixa.gov.br]: FAILED! => {
2026-11-30T15:58:53.9649616Z     "assertion": "nfs_tcp_check is succeeded", 
2026-11-30T15:58:53.9649745Z     "changed": false, 
2026-11-30T15:58:53.9649860Z     "evaluated_to": false, 
2026-11-30T15:58:53.9650351Z     "msg": "Endpoint NFS indisponivel (TCP/2049) a partir de caddeapllx1790.agil.nprd.caixa.gov.br: nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CETAD/SISME - Timeout when waiting for nfsctcnprd.ctc.caixa:2049"
2026-11-30T15:58:53.9650574Z }

Link da release com erro:

https://devops.caixa/projetos/Caixa/_releaseProgress?_a=release-environment-logs&releaseId=563284&environmentId=2619159



2026-11-30T15:57:17.0308552Z ##[section]Starting: Configura Control-M
2026-11-30T15:57:17.0311651Z ==============================================================================
2026-11-30T15:57:17.0311744Z Task         : Bash
2026-11-30T15:57:17.0311790Z Description  : Run a Bash script on macOS, Linux, or Windows
2026-11-30T15:57:17.0311863Z Version      : 3.227.0
2026-11-30T15:57:17.0312024Z Author       : Microsoft Corporation
2026-11-30T15:57:17.0312103Z Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/utility/bash
2026-11-30T15:57:17.0312220Z ==============================================================================
2026-11-30T15:57:18.1061153Z Generating script.
2026-11-30T15:57:18.1074367Z ========================== Starting Command Output ===========================
2026-11-30T15:57:18.1082901Z [command]/bin/bash /opt/ads-agent/_work/_temp/427872d3-b852-42e5-8114-5385045445fd.sh
2026-11-30T15:57:20.3951583Z 
2026-11-30T15:57:20.3952109Z PLAY [local] *******************************************************************
2026-11-30T15:57:20.4259816Z 
2026-11-30T15:57:20.4260380Z PLAY [Configurando o DNS] ******************************************************
2026-11-30T15:57:20.6197819Z 
2026-11-30T15:57:20.6198920Z PLAY [local] *******************************************************************
2026-11-30T15:57:20.6230930Z 
2026-11-30T15:57:20.6231397Z PLAY [Verificando serviços] ****************************************************
2026-11-30T15:57:20.6319228Z 
2026-11-30T15:57:20.6319593Z PLAY [Configuração LDAP] *******************************************************
2026-11-30T15:57:20.6363281Z [WARNING]: Found variable using reserved name: when
2026-11-30T15:57:20.6367797Z 
2026-11-30T15:57:20.6367942Z PLAY [jboss] *******************************************************************
2026-11-30T15:57:20.6750673Z 
2026-11-30T15:57:20.6751222Z PLAY [Stack Jboss] *************************************************************
2026-11-30T15:57:20.6775302Z 
2026-11-30T15:57:20.6776374Z PLAY [jboss] *******************************************************************
2026-11-30T15:57:20.6820421Z 
2026-11-30T15:57:20.6821165Z PLAY [jboss] *******************************************************************
2026-11-30T15:57:20.7094508Z Monday 30 November 2026  12:57:20 -0300 (0:00:00.374)       0:00:00.374 ******* 
2026-11-30T15:57:21.2422127Z 
2026-11-30T15:57:21.2422966Z TASK [Verifica se o arquivo nfs_config.json existe] ****************************
2026-11-30T15:57:21.2423201Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-11-30T15:57:21.2454819Z Monday 30 November 2026  12:57:21 -0300 (0:00:00.536)       0:00:00.910 ******* 
2026-11-30T15:57:21.2937718Z included: /opt/ads-agent/_work/r18550/a/esteira-jboss-vm-v2/roles/nfs/tasks/get_nfs.yml for caddeapllx1790.agil.nprd.caixa.gov.br
2026-11-30T15:57:21.2984279Z Monday 30 November 2026  12:57:21 -0300 (0:00:00.052)       0:00:00.963 ******* 
2026-11-30T15:57:21.3565179Z 
2026-11-30T15:57:21.3565911Z TASK [nfs : Criar variáveis] ***************************************************
2026-11-30T15:57:21.3566428Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-11-30T15:57:21.3608375Z Monday 30 November 2026  12:57:21 -0300 (0:00:00.062)       0:00:01.026 ******* 
2026-11-30T15:57:21.8930287Z 
2026-11-30T15:57:21.8930947Z TASK [nfs : Coletar variáveis de ambiente] *************************************
2026-11-30T15:57:21.8931191Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-11-30T15:57:21.8964156Z Monday 30 November 2026  12:57:21 -0300 (0:00:00.535)       0:00:01.561 ******* 
2026-11-30T15:57:21.9405867Z Monday 30 November 2026  12:57:21 -0300 (0:00:00.043)       0:00:01.605 ******* 
2026-11-30T15:57:21.9998589Z 
2026-11-30T15:57:21.9999426Z TASK [nfs : Criar variáveis] ***************************************************
2026-11-30T15:57:21.9999594Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-11-30T15:57:22.0042292Z Monday 30 November 2026  12:57:22 -0300 (0:00:00.063)       0:00:01.669 ******* 
2026-11-30T15:57:27.5065771Z 
2026-11-30T15:57:27.5066305Z TASK [nfs : execute montagem script] *******************************************
2026-11-30T15:57:27.5068550Z changed: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-11-30T15:57:27.5096099Z Monday 30 November 2026  12:57:27 -0300 (0:00:05.505)       0:00:07.175 ******* 
2026-11-30T15:57:27.5559786Z Monday 30 November 2026  12:57:27 -0300 (0:00:00.046)       0:00:07.221 ******* 
2026-11-30T15:57:27.6171959Z 
2026-11-30T15:57:27.6172527Z TASK [nfs : Normalize NFS keys] ************************************************
2026-11-30T15:57:27.6172691Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-11-30T15:57:27.6198404Z Monday 30 November 2026  12:57:27 -0300 (0:00:00.064)       0:00:07.285 ******* 
2026-11-30T15:57:27.6649387Z Monday 30 November 2026  12:57:27 -0300 (0:00:00.044)       0:00:07.330 ******* 
2026-11-30T15:57:27.7103925Z Monday 30 November 2026  12:57:27 -0300 (0:00:00.045)       0:00:07.375 ******* 
2026-11-30T15:57:27.7730793Z 
2026-11-30T15:57:27.7731951Z TASK [nfs : Parse JSON data from structured value] *****************************
2026-11-30T15:57:27.7732177Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-11-30T15:57:27.7758135Z Monday 30 November 2026  12:57:27 -0300 (0:00:00.065)       0:00:07.441 ******* 
2026-11-30T15:57:27.8207235Z Monday 30 November 2026  12:57:27 -0300 (0:00:00.044)       0:00:07.485 ******* 
2026-11-30T15:57:27.8746113Z included: /opt/ads-agent/_work/r18550/a/esteira-jboss-vm-v2/roles/nfs/tasks/prepare_networker.yml for caddeapllx1790.agil.nprd.caixa.gov.br
2026-11-30T15:57:27.8803018Z Monday 30 November 2026  12:57:27 -0300 (0:00:00.059)       0:00:07.545 ******* 
2026-11-30T15:57:31.6596598Z 
2026-11-30T15:57:31.6597079Z TASK [nfs : Instalando o NFS Client] *******************************************
2026-11-30T15:57:31.6600120Z [DEPRECATION WARNING]: Distribution rhel 9.3 on host 
2026-11-30T15:57:31.6600650Z caddeapllx1790.agil.nprd.caixa.gov.br should use /usr/libexec/platform-python, 
2026-11-30T15:57:31.6600947Z but is using /usr/bin/python for backward compatibility with prior Ansible 
2026-11-30T15:57:31.6601250Z releases. A future Ansible release will default to using the discovered 
2026-11-30T15:57:31.6601540Z platform python for this host. See https://docs.ansible.com/ansible/2.9/referen
2026-11-30T15:57:31.6601824Z ce_appendices/interpreter_discovery.html for more information. This feature 
2026-11-30T15:57:31.6602110Z will be removed in version 2.12. Deprecation warnings can be disabled by 
2026-11-30T15:57:31.6602351Z setting deprecation_warnings=False in ansible.cfg.
2026-11-30T15:57:31.6602584Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-11-30T15:57:31.6627429Z Monday 30 November 2026  12:57:31 -0300 (0:00:03.782)       0:00:11.328 ******* 
2026-11-30T15:57:31.9802263Z 
2026-11-30T15:57:31.9803127Z TASK [nfs : Verificar lgtoclnt] ************************************************
2026-11-30T15:57:31.9803315Z [WARNING]: Consider using the yum, dnf or zypper module rather than running
2026-11-30T15:57:31.9803660Z 'rpm'.  If you need to use command because yum, dnf or zypper is insufficient
2026-11-30T15:57:31.9803899Z you can add 'warn: false' to this command task or set 'command_warnings=False'
2026-11-30T15:57:31.9804047Z in ansible.cfg to get rid of this message.
2026-11-30T15:57:31.9805510Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-11-30T15:57:31.9839121Z Monday 30 November 2026  12:57:31 -0300 (0:00:00.321)       0:00:11.649 ******* 
2026-11-30T15:57:32.0253063Z Monday 30 November 2026  12:57:32 -0300 (0:00:00.041)       0:00:11.690 ******* 
2026-11-30T15:57:32.3312967Z 
2026-11-30T15:57:32.3313458Z TASK [nfs : Verificar lgtonmda] ************************************************
2026-11-30T15:57:32.3313668Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-11-30T15:57:32.3345614Z Monday 30 November 2026  12:57:32 -0300 (0:00:00.309)       0:00:11.999 ******* 
2026-11-30T15:57:32.3779966Z Monday 30 November 2026  12:57:32 -0300 (0:00:00.043)       0:00:12.043 ******* 
2026-11-30T15:57:32.8371315Z 
2026-11-30T15:57:32.8372090Z TASK [nfs : Remove pacote jbcs-httpd] ******************************************
2026-11-30T15:57:32.8372662Z changed: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-11-30T15:57:32.8402090Z Monday 30 November 2026  12:57:32 -0300 (0:00:00.462)       0:00:12.505 ******* 
2026-11-30T15:57:33.1301551Z 
2026-11-30T15:57:33.1302062Z TASK [nfs : Create a symbolic link] ********************************************
2026-11-30T15:57:33.1302671Z changed: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-11-30T15:57:33.1334139Z Monday 30 November 2026  12:57:33 -0300 (0:00:00.293)       0:00:12.798 ******* 
2026-11-30T15:57:34.1767800Z 
2026-11-30T15:57:34.1768335Z TASK [nfs : Networker | Ensure networker started] ******************************
2026-11-30T15:57:34.1768502Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-11-30T15:57:34.1819481Z Monday 30 November 2026  12:57:34 -0300 (0:00:01.048)       0:00:13.847 ******* 
2026-11-30T15:57:34.4794822Z 
2026-11-30T15:57:34.4795545Z TASK [nfs : Networker | Verificar portas configuradas] *************************
2026-11-30T15:57:34.4822014Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-11-30T15:57:34.4822471Z Monday 30 November 2026  12:57:34 -0300 (0:00:00.300)       0:00:14.147 ******* 
2026-11-30T15:57:34.7881828Z 
2026-11-30T15:57:34.7882393Z TASK [nfs : Executar o comando abaixo para limitar as portas] ******************
2026-11-30T15:57:34.7882561Z changed: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-11-30T15:57:34.7911354Z Monday 30 November 2026  12:57:34 -0300 (0:00:00.308)       0:00:14.456 ******* 
2026-11-30T15:57:34.8612818Z included: /opt/ads-agent/_work/r18550/a/esteira-jboss-vm-v2/roles/nfs/tasks/mount_nfs.yml for caddeapllx1790.agil.nprd.caixa.gov.br
2026-11-30T15:57:34.8675980Z included: /opt/ads-agent/_work/r18550/a/esteira-jboss-vm-v2/roles/nfs/tasks/mount_nfs.yml for caddeapllx1790.agil.nprd.caixa.gov.br
2026-11-30T15:57:34.8741780Z included: /opt/ads-agent/_work/r18550/a/esteira-jboss-vm-v2/roles/nfs/tasks/mount_nfs.yml for caddeapllx1790.agil.nprd.caixa.gov.br
2026-11-30T15:57:34.8827536Z Monday 30 November 2026  12:57:34 -0300 (0:00:00.091)       0:00:14.548 ******* 
2026-11-30T15:57:34.9414537Z 
2026-11-30T15:57:34.9415526Z TASK [nfs : Parse JSON data] ***************************************************
2026-11-30T15:57:34.9415727Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-11-30T15:57:34.9444114Z Monday 30 November 2026  12:57:34 -0300 (0:00:00.061)       0:00:14.609 ******* 
2026-11-30T15:57:34.9855969Z Monday 30 November 2026  12:57:34 -0300 (0:00:00.041)       0:00:14.650 ******* 
2026-11-30T15:57:35.0473559Z 
2026-11-30T15:57:35.0474639Z TASK [nfs : Verificando as variaveis] ******************************************
2026-11-30T15:57:35.0474851Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br] => {
2026-11-30T15:57:35.0475106Z     "changed": false, 
2026-11-30T15:57:35.0475240Z     "msg": "All assertions passed"
2026-11-30T15:57:35.0475334Z }
2026-11-30T15:57:35.0504928Z Monday 30 November 2026  12:57:35 -0300 (0:00:00.064)       0:00:14.715 ******* 
2026-11-30T15:57:47.5419771Z 
2026-11-30T15:57:47.5420317Z TASK [nfs : Validando conectividade TCP com servidor NFS] **********************
2026-11-30T15:57:47.5420563Z fatal: [caddeapllx1790.agil.nprd.caixa.gov.br]: FAILED! => {"changed": false, "elapsed": 12, "msg": "Timeout when waiting for nfsctcnprd.ctc.caixa:2049"}
2026-11-30T15:57:47.5420738Z ...ignoring
2026-11-30T15:57:47.5451717Z Monday 30 November 2026  12:57:47 -0300 (0:00:12.494)       0:00:27.210 ******* 
2026-11-30T15:57:47.6017024Z 
2026-11-30T15:57:47.6017562Z TASK [nfs : Falhar quando endpoint NFS estiver indisponivel] *******************
2026-11-30T15:57:47.6017748Z fatal: [caddeapllx1790.agil.nprd.caixa.gov.br]: FAILED! => {
2026-11-30T15:57:47.6017932Z     "assertion": "nfs_tcp_check is succeeded", 
2026-11-30T15:57:47.6018063Z     "changed": false, 
2026-11-30T15:57:47.6018220Z     "evaluated_to": false, 
2026-11-30T15:57:47.6018869Z     "msg": "Endpoint NFS indisponivel (TCP/2049) a partir de caddeapllx1790.agil.nprd.caixa.gov.br: nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CETAD/SISME - Timeout when waiting for nfsctcnprd.ctc.caixa:2049"
2026-11-30T15:57:47.6020384Z }
2026-11-30T15:57:47.6020773Z Monday 30 November 2026  12:57:47 -0300 (0:00:00.056)       0:00:27.267 ******* 
2026-11-30T15:57:47.6028581Z 
2026-11-30T15:57:47.6028979Z PLAY RECAP *********************************************************************
2026-11-30T15:57:47.6029461Z caddeapllx1790.agil.nprd.caixa.gov.br : ok=23   changed=4    unreachable=0    failed=1    skipped=8    rescued=0    ignored=1   
2026-11-30T15:57:47.6029553Z 
2026-11-30T15:57:47.6029840Z Monday 30 November 2026  12:57:47 -0300 (0:00:00.001)       0:00:27.268 ******* 
2026-11-30T15:57:47.6030020Z =============================================================================== 
2026-11-30T15:57:47.6032327Z nfs : Validando conectividade TCP com servidor NFS --------------------- 12.49s
2026-11-30T15:57:47.6032613Z nfs : execute montagem script ------------------------------------------- 5.51s
2026-11-30T15:57:47.6032836Z nfs : Instalando o NFS Client ------------------------------------------- 3.78s
2026-11-30T15:57:47.6033075Z nfs : Networker | Ensure networker started ------------------------------ 1.05s
2026-11-30T15:57:47.6033304Z Verifica se o arquivo nfs_config.json existe ---------------------------- 0.54s
2026-11-30T15:57:47.6033528Z nfs : Coletar variáveis de ambiente ------------------------------------- 0.54s
2026-11-30T15:57:47.6033754Z nfs : Remove pacote jbcs-httpd ------------------------------------------ 0.46s
2026-11-30T15:57:47.6033974Z nfs : Verificar lgtoclnt ------------------------------------------------ 0.32s
2026-11-30T15:57:47.6034193Z nfs : Verificar lgtonmda ------------------------------------------------ 0.31s
2026-11-30T15:57:47.6034421Z nfs : Executar o comando abaixo para limitar as portas ------------------ 0.31s
2026-11-30T15:57:47.6034641Z nfs : Networker | Verificar portas configuradas ------------------------- 0.30s
2026-11-30T15:57:47.6034856Z nfs : Create a symbolic link -------------------------------------------- 0.29s
2026-11-30T15:57:47.6035162Z nfs : include_tasks ----------------------------------------------------- 0.09s
2026-11-30T15:57:47.6035387Z nfs : Parse JSON data from structured value ----------------------------- 0.07s
2026-11-30T15:57:47.6035650Z nfs : Verificando as variaveis ------------------------------------------ 0.06s
2026-11-30T15:57:47.6035890Z nfs : Normalize NFS keys ------------------------------------------------ 0.06s
2026-11-30T15:57:47.6036148Z nfs : Criar variáveis --------------------------------------------------- 0.06s
2026-11-30T15:57:47.6036426Z nfs : Criar variáveis --------------------------------------------------- 0.06s
2026-11-30T15:57:47.6036647Z nfs : Parse JSON data --------------------------------------------------- 0.06s
2026-11-30T15:57:47.6036888Z nfs : include_tasks ----------------------------------------------------- 0.06s
2026-11-30T15:57:47.6037036Z Playbook run took 0 days, 0 hours, 0 minutes, 27 seconds
2026-11-30T15:57:47.6626426Z ##[error]Bash exited with code '2'.
2026-11-30T15:57:47.6643768Z ##[warning]RetryHelper encountered task failure, will retry (attempt #: 1 out of 2) after 1000 ms
2026-11-30T15:57:48.7536309Z Generating script.
2026-11-30T15:57:48.7549011Z ========================== Starting Command Output ===========================
2026-11-30T15:57:48.7557257Z [command]/bin/bash /opt/ads-agent/_work/_temp/6671fb54-29d3-4b94-8e18-e82d1e8de345.sh
2026-11-30T15:57:50.9809755Z 
2026-11-30T15:57:50.9810372Z PLAY [local] *******************************************************************
2026-11-30T15:57:51.0115250Z 
2026-11-30T15:57:51.0115853Z PLAY [Configurando o DNS] ******************************************************
2026-11-30T15:57:51.2085746Z 
2026-11-30T15:57:51.2086251Z PLAY [local] *******************************************************************
2026-11-30T15:57:51.2114289Z 
2026-11-30T15:57:51.2115164Z PLAY [Verificando serviços] ****************************************************
2026-11-30T15:57:51.2201989Z 
2026-11-30T15:57:51.2202892Z PLAY [Configuração LDAP] *******************************************************
2026-11-30T15:57:51.2243793Z [WARNING]: Found variable using reserved name: when
2026-11-30T15:57:51.2247941Z 
2026-11-30T15:57:51.2248524Z PLAY [jboss] *******************************************************************
2026-11-30T15:57:51.2609403Z 
2026-11-30T15:57:51.2610378Z PLAY [Stack Jboss] *************************************************************
2026-11-30T15:57:51.2636955Z 
2026-11-30T15:57:51.2637328Z PLAY [jboss] *******************************************************************
2026-11-30T15:57:51.2680857Z 
2026-11-30T15:57:51.2681289Z PLAY [jboss] *******************************************************************
2026-11-30T15:57:51.2948640Z Monday 30 November 2026  12:57:51 -0300 (0:00:00.375)       0:00:00.375 ******* 
2026-11-30T15:57:51.8155527Z 
2026-11-30T15:57:51.8156001Z TASK [Verifica se o arquivo nfs_config.json existe] ****************************
2026-11-30T15:57:51.8156214Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-11-30T15:57:51.8186545Z Monday 30 November 2026  12:57:51 -0300 (0:00:00.523)       0:00:00.899 ******* 
2026-11-30T15:57:51.8653563Z included: /opt/ads-agent/_work/r18550/a/esteira-jboss-vm-v2/roles/nfs/tasks/get_nfs.yml for caddeapllx1790.agil.nprd.caixa.gov.br
2026-11-30T15:57:51.8698456Z Monday 30 November 2026  12:57:51 -0300 (0:00:00.051)       0:00:00.950 ******* 
2026-11-30T15:57:51.9269387Z 
2026-11-30T15:57:51.9270119Z TASK [nfs : Criar variáveis] ***************************************************
2026-11-30T15:57:51.9270292Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-11-30T15:57:51.9310504Z Monday 30 November 2026  12:57:51 -0300 (0:00:00.061)       0:00:01.011 ******* 
2026-11-30T15:57:52.4453709Z 
2026-11-30T15:57:52.4454411Z TASK [nfs : Coletar variáveis de ambiente] *************************************
2026-11-30T15:57:52.4454584Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-11-30T15:57:52.4482945Z Monday 30 November 2026  12:57:52 -0300 (0:00:00.517)       0:00:01.528 ******* 
2026-11-30T15:57:52.4909035Z Monday 30 November 2026  12:57:52 -0300 (0:00:00.042)       0:00:01.571 ******* 
2026-11-30T15:57:52.5470192Z 
2026-11-30T15:57:52.5470905Z TASK [nfs : Criar variáveis] ***************************************************
2026-11-30T15:57:52.5471080Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-11-30T15:57:52.5516051Z Monday 30 November 2026  12:57:52 -0300 (0:00:00.060)       0:00:01.632 ******* 
2026-11-30T15:58:00.2150250Z 
2026-11-30T15:58:00.2150762Z TASK [nfs : execute montagem script] *******************************************
2026-11-30T15:58:00.2150928Z changed: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-11-30T15:58:00.2177714Z Monday 30 November 2026  12:58:00 -0300 (0:00:07.666)       0:00:09.298 ******* 
2026-11-30T15:58:00.2618904Z Monday 30 November 2026  12:58:00 -0300 (0:00:00.043)       0:00:09.342 ******* 
2026-11-30T15:58:00.3222834Z 
2026-11-30T15:58:00.3223353Z TASK [nfs : Normalize NFS keys] ************************************************
2026-11-30T15:58:00.3223544Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-11-30T15:58:00.3259562Z Monday 30 November 2026  12:58:00 -0300 (0:00:00.064)       0:00:09.406 ******* 
2026-11-30T15:58:00.3712801Z Monday 30 November 2026  12:58:00 -0300 (0:00:00.045)       0:00:09.451 ******* 
2026-11-30T15:58:00.4150861Z Monday 30 November 2026  12:58:00 -0300 (0:00:00.043)       0:00:09.495 ******* 
2026-11-30T15:58:00.4777859Z 
2026-11-30T15:58:00.4778454Z TASK [nfs : Parse JSON data from structured value] *****************************
2026-11-30T15:58:00.4779049Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-11-30T15:58:00.4804446Z Monday 30 November 2026  12:58:00 -0300 (0:00:00.065)       0:00:09.560 ******* 
2026-11-30T15:58:00.5262004Z Monday 30 November 2026  12:58:00 -0300 (0:00:00.045)       0:00:09.606 ******* 
2026-11-30T15:58:00.5804642Z included: /opt/ads-agent/_work/r18550/a/esteira-jboss-vm-v2/roles/nfs/tasks/prepare_networker.yml for caddeapllx1790.agil.nprd.caixa.gov.br
2026-11-30T15:58:00.5866245Z Monday 30 November 2026  12:58:00 -0300 (0:00:00.060)       0:00:09.667 ******* 
2026-11-30T15:58:04.4345789Z 
2026-11-30T15:58:04.4346312Z TASK [nfs : Instalando o NFS Client] *******************************************
2026-11-30T15:58:04.4349320Z [DEPRECATION WARNING]: Distribution rhel 9.3 on host 
2026-11-30T15:58:04.4350152Z caddeapllx1790.agil.nprd.caixa.gov.br should use /usr/libexec/platform-python, 
2026-11-30T15:58:04.4350324Z but is using /usr/bin/python for backward compatibility with prior Ansible 
2026-11-30T15:58:04.4350531Z releases. A future Ansible release will default to using the discovered 
2026-11-30T15:58:04.4350707Z platform python for this host. See https://docs.ansible.com/ansible/2.9/referen
2026-11-30T15:58:04.4350873Z ce_appendices/interpreter_discovery.html for more information. This feature 
2026-11-30T15:58:04.4351031Z will be removed in version 2.12. Deprecation warnings can be disabled by 
2026-11-30T15:58:04.4353071Z setting deprecation_warnings=False in ansible.cfg.
2026-11-30T15:58:04.4353277Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-11-30T15:58:04.4375879Z Monday 30 November 2026  12:58:04 -0300 (0:00:03.851)       0:00:13.518 ******* 
2026-11-30T15:58:04.7188900Z 
2026-11-30T15:58:04.7189429Z TASK [nfs : Verificar lgtoclnt] ************************************************
2026-11-30T15:58:04.7189630Z [WARNING]: Consider using the yum, dnf or zypper module rather than running
2026-11-30T15:58:04.7189988Z 'rpm'.  If you need to use command because yum, dnf or zypper is insufficient
2026-11-30T15:58:04.7190215Z you can add 'warn: false' to this command task or set 'command_warnings=False'
2026-11-30T15:58:04.7190361Z in ansible.cfg to get rid of this message.
2026-11-30T15:58:04.7190486Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-11-30T15:58:04.7216747Z Monday 30 November 2026  12:58:04 -0300 (0:00:00.284)       0:00:13.802 ******* 
2026-11-30T15:58:04.7642829Z Monday 30 November 2026  12:58:04 -0300 (0:00:00.042)       0:00:13.844 ******* 
2026-11-30T15:58:05.0556320Z 
2026-11-30T15:58:05.0556988Z TASK [nfs : Verificar lgtonmda] ************************************************
2026-11-30T15:58:05.0557502Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-11-30T15:58:05.0587706Z Monday 30 November 2026  12:58:05 -0300 (0:00:00.294)       0:00:14.139 ******* 
2026-11-30T15:58:05.1000216Z Monday 30 November 2026  12:58:05 -0300 (0:00:00.041)       0:00:14.180 ******* 
2026-11-30T15:58:05.5636506Z 
2026-11-30T15:58:05.5637216Z TASK [nfs : Remove pacote jbcs-httpd] ******************************************
2026-11-30T15:58:05.5637390Z changed: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-11-30T15:58:05.5665447Z Monday 30 November 2026  12:58:05 -0300 (0:00:00.466)       0:00:14.647 ******* 
2026-11-30T15:58:05.8542083Z 
2026-11-30T15:58:05.8542663Z TASK [nfs : Create a symbolic link] ********************************************
2026-11-30T15:58:05.8542841Z changed: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-11-30T15:58:05.8578148Z Monday 30 November 2026  12:58:05 -0300 (0:00:00.291)       0:00:14.938 ******* 
2026-11-30T15:58:06.8716995Z 
2026-11-30T15:58:06.8717939Z TASK [nfs : Networker | Ensure networker started] ******************************
2026-11-30T15:58:06.8718263Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-11-30T15:58:06.8763869Z Monday 30 November 2026  12:58:06 -0300 (0:00:01.018)       0:00:15.956 ******* 
2026-11-30T15:58:07.2077206Z 
2026-11-30T15:58:07.2077732Z TASK [nfs : Networker | Verificar portas configuradas] *************************
2026-11-30T15:58:07.2077898Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-11-30T15:58:07.2109545Z Monday 30 November 2026  12:58:07 -0300 (0:00:00.334)       0:00:16.291 ******* 
2026-11-30T15:58:07.5232474Z 
2026-11-30T15:58:07.5233000Z TASK [nfs : Executar o comando abaixo para limitar as portas] ******************
2026-11-30T15:58:07.5233177Z changed: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-11-30T15:58:07.5258001Z Monday 30 November 2026  12:58:07 -0300 (0:00:00.314)       0:00:16.606 ******* 
2026-11-30T15:58:07.5969839Z included: /opt/ads-agent/_work/r18550/a/esteira-jboss-vm-v2/roles/nfs/tasks/mount_nfs.yml for caddeapllx1790.agil.nprd.caixa.gov.br
2026-11-30T15:58:07.6037559Z included: /opt/ads-agent/_work/r18550/a/esteira-jboss-vm-v2/roles/nfs/tasks/mount_nfs.yml for caddeapllx1790.agil.nprd.caixa.gov.br
2026-11-30T15:58:07.6112678Z included: /opt/ads-agent/_work/r18550/a/esteira-jboss-vm-v2/roles/nfs/tasks/mount_nfs.yml for caddeapllx1790.agil.nprd.caixa.gov.br
2026-11-30T15:58:07.6193597Z Monday 30 November 2026  12:58:07 -0300 (0:00:00.093)       0:00:16.699 ******* 
2026-11-30T15:58:07.6762073Z 
2026-11-30T15:58:07.6763129Z TASK [nfs : Parse JSON data] ***************************************************
2026-11-30T15:58:07.6763332Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-11-30T15:58:07.6789522Z Monday 30 November 2026  12:58:07 -0300 (0:00:00.059)       0:00:16.759 ******* 
2026-11-30T15:58:07.7202636Z Monday 30 November 2026  12:58:07 -0300 (0:00:00.041)       0:00:16.800 ******* 
2026-11-30T15:58:07.7828433Z 
2026-11-30T15:58:07.7828946Z TASK [nfs : Verificando as variaveis] ******************************************
2026-11-30T15:58:07.7829117Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br] => {
2026-11-30T15:58:07.7829230Z     "changed": false, 
2026-11-30T15:58:07.7829345Z     "msg": "All assertions passed"
2026-11-30T15:58:07.7829467Z }
2026-11-30T15:58:07.7858336Z Monday 30 November 2026  12:58:07 -0300 (0:00:00.065)       0:00:16.866 ******* 
2026-11-30T15:58:20.2890911Z 
2026-11-30T15:58:20.2891828Z TASK [nfs : Validando conectividade TCP com servidor NFS] **********************
2026-11-30T15:58:20.2892084Z fatal: [caddeapllx1790.agil.nprd.caixa.gov.br]: FAILED! => {"changed": false, "elapsed": 12, "msg": "Timeout when waiting for nfsctcnprd.ctc.caixa:2049"}
2026-11-30T15:58:20.2892299Z ...ignoring
2026-11-30T15:58:20.2923860Z Monday 30 November 2026  12:58:20 -0300 (0:00:12.506)       0:00:29.372 ******* 
2026-11-30T15:58:20.3487961Z 
2026-11-30T15:58:20.3488488Z TASK [nfs : Falhar quando endpoint NFS estiver indisponivel] *******************
2026-11-30T15:58:20.3488661Z fatal: [caddeapllx1790.agil.nprd.caixa.gov.br]: FAILED! => {
2026-11-30T15:58:20.3489165Z     "assertion": "nfs_tcp_check is succeeded", 
2026-11-30T15:58:20.3489288Z     "changed": false, 
2026-11-30T15:58:20.3489410Z     "evaluated_to": false, 
2026-11-30T15:58:20.3489920Z     "msg": "Endpoint NFS indisponivel (TCP/2049) a partir de caddeapllx1790.agil.nprd.caixa.gov.br: nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CETAD/SISME - Timeout when waiting for nfsctcnprd.ctc.caixa:2049"
2026-11-30T15:58:20.3490118Z }
2026-11-30T15:58:20.3491263Z Monday 30 November 2026  12:58:20 -0300 (0:00:00.056)       0:00:29.429 ******* 
2026-11-30T15:58:20.3499756Z 
2026-11-30T15:58:20.3500130Z PLAY RECAP *********************************************************************
2026-11-30T15:58:20.3500322Z caddeapllx1790.agil.nprd.caixa.gov.br : ok=23   changed=4    unreachable=0    failed=1    skipped=8    rescued=0    ignored=1   
2026-11-30T15:58:20.3500440Z 
2026-11-30T15:58:20.3500751Z Monday 30 November 2026  12:58:20 -0300 (0:00:00.000)       0:00:29.430 ******* 
2026-11-30T15:58:20.3500937Z =============================================================================== 
2026-11-30T15:58:20.3501446Z nfs : Validando conectividade TCP com servidor NFS --------------------- 12.51s
2026-11-30T15:58:20.3502158Z nfs : execute montagem script ------------------------------------------- 7.67s
2026-11-30T15:58:20.3502538Z nfs : Instalando o NFS Client ------------------------------------------- 3.85s
2026-11-30T15:58:20.3502891Z nfs : Networker | Ensure networker started ------------------------------ 1.02s
2026-11-30T15:58:20.3503260Z Verifica se o arquivo nfs_config.json existe ---------------------------- 0.52s
2026-11-30T15:58:20.3503606Z nfs : Coletar variáveis de ambiente ------------------------------------- 0.52s
2026-11-30T15:58:20.3503956Z nfs : Remove pacote jbcs-httpd ------------------------------------------ 0.47s
2026-11-30T15:58:20.3504768Z nfs : Networker | Verificar portas configuradas ------------------------- 0.33s
2026-11-30T15:58:20.3505252Z nfs : Executar o comando abaixo para limitar as portas ------------------ 0.31s
2026-11-30T15:58:20.3505610Z nfs : Verificar lgtonmda ------------------------------------------------ 0.29s
2026-11-30T15:58:20.3506074Z nfs : Create a symbolic link -------------------------------------------- 0.29s
2026-11-30T15:58:20.3506412Z nfs : Verificar lgtoclnt ------------------------------------------------ 0.28s
2026-11-30T15:58:20.3506749Z nfs : include_tasks ----------------------------------------------------- 0.09s
2026-11-30T15:58:20.3507090Z nfs : Verificando as variaveis ------------------------------------------ 0.07s
2026-11-30T15:58:20.3507432Z nfs : Parse JSON data from structured value ----------------------------- 0.07s
2026-11-30T15:58:20.3507771Z nfs : Normalize NFS keys ------------------------------------------------ 0.06s
2026-11-30T15:58:20.3508103Z nfs : Criar variáveis --------------------------------------------------- 0.06s
2026-11-30T15:58:20.3508445Z nfs : Criar variáveis --------------------------------------------------- 0.06s
2026-11-30T15:58:20.3508790Z nfs : include_tasks ----------------------------------------------------- 0.06s
2026-11-30T15:58:20.3509126Z nfs : Parse JSON data --------------------------------------------------- 0.06s
2026-11-30T15:58:20.3509379Z Playbook run took 0 days, 0 hours, 0 minutes, 29 seconds
2026-11-30T15:58:20.4144251Z ##[error]Bash exited with code '2'.
2026-11-30T15:58:20.4160485Z ##[warning]RetryHelper encountered task failure, will retry (attempt #: 2 out of 2) after 4000 ms
2026-11-30T15:58:24.5080171Z Generating script.
2026-11-30T15:58:24.5092690Z ========================== Starting Command Output ===========================
2026-11-30T15:58:24.5103333Z [command]/bin/bash /opt/ads-agent/_work/_temp/7bd34a88-b74f-40f3-a5dc-96160824ad70.sh
2026-11-30T15:58:26.7292374Z 
2026-11-30T15:58:26.7292903Z PLAY [local] *******************************************************************
2026-11-30T15:58:26.7600263Z 
2026-11-30T15:58:26.7600774Z PLAY [Configurando o DNS] ******************************************************
2026-11-30T15:58:26.9635675Z 
2026-11-30T15:58:26.9636137Z PLAY [local] *******************************************************************
2026-11-30T15:58:26.9666960Z 
2026-11-30T15:58:26.9667706Z PLAY [Verificando serviços] ****************************************************
2026-11-30T15:58:26.9756289Z 
2026-11-30T15:58:26.9756941Z PLAY [Configuração LDAP] *******************************************************
2026-11-30T15:58:26.9797852Z [WARNING]: Found variable using reserved name: when
2026-11-30T15:58:26.9802452Z 
2026-11-30T15:58:26.9802909Z PLAY [jboss] *******************************************************************
2026-11-30T15:58:27.0170574Z 
2026-11-30T15:58:27.0171052Z PLAY [Stack Jboss] *************************************************************
2026-11-30T15:58:27.0194738Z 
2026-11-30T15:58:27.0195387Z PLAY [jboss] *******************************************************************
2026-11-30T15:58:27.0243465Z 
2026-11-30T15:58:27.0243774Z PLAY [jboss] *******************************************************************
2026-11-30T15:58:27.0511008Z Monday 30 November 2026  12:58:27 -0300 (0:00:00.382)       0:00:00.382 ******* 
2026-11-30T15:58:27.5925079Z 
2026-11-30T15:58:27.5925608Z TASK [Verifica se o arquivo nfs_config.json existe] ****************************
2026-11-30T15:58:27.5925780Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-11-30T15:58:27.5961042Z Monday 30 November 2026  12:58:27 -0300 (0:00:00.545)       0:00:00.928 ******* 
2026-11-30T15:58:27.6418010Z included: /opt/ads-agent/_work/r18550/a/esteira-jboss-vm-v2/roles/nfs/tasks/get_nfs.yml for caddeapllx1790.agil.nprd.caixa.gov.br
2026-11-30T15:58:27.6459241Z Monday 30 November 2026  12:58:27 -0300 (0:00:00.049)       0:00:00.977 ******* 
2026-11-30T15:58:27.7029975Z 
2026-11-30T15:58:27.7030701Z TASK [nfs : Criar variáveis] ***************************************************
2026-11-30T15:58:27.7031258Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-11-30T15:58:27.7078665Z Monday 30 November 2026  12:58:27 -0300 (0:00:00.061)       0:00:01.039 ******* 
2026-11-30T15:58:28.2043297Z 
2026-11-30T15:58:28.2044005Z TASK [nfs : Coletar variáveis de ambiente] *************************************
2026-11-30T15:58:28.2044496Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-11-30T15:58:28.2077644Z Monday 30 November 2026  12:58:28 -0300 (0:00:00.499)       0:00:01.539 ******* 
2026-11-30T15:58:28.2505926Z Monday 30 November 2026  12:58:28 -0300 (0:00:00.042)       0:00:01.582 ******* 
2026-11-30T15:58:28.3146830Z 
2026-11-30T15:58:28.3147562Z TASK [nfs : Criar variáveis] ***************************************************
2026-11-30T15:58:28.3147737Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-11-30T15:58:28.3194889Z Monday 30 November 2026  12:58:28 -0300 (0:00:00.069)       0:00:01.651 ******* 
2026-11-30T15:58:33.9139197Z 
2026-11-30T15:58:33.9139762Z TASK [nfs : execute montagem script] *******************************************
2026-11-30T15:58:33.9139973Z changed: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-11-30T15:58:33.9169873Z Monday 30 November 2026  12:58:33 -0300 (0:00:05.597)       0:00:07.248 ******* 
2026-11-30T15:58:33.9630840Z Monday 30 November 2026  12:58:33 -0300 (0:00:00.045)       0:00:07.294 ******* 
2026-11-30T15:58:34.0244328Z 
2026-11-30T15:58:34.0244786Z TASK [nfs : Normalize NFS keys] ************************************************
2026-11-30T15:58:34.0245119Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-11-30T15:58:34.0270275Z Monday 30 November 2026  12:58:34 -0300 (0:00:00.064)       0:00:07.359 ******* 
2026-11-30T15:58:34.0713535Z Monday 30 November 2026  12:58:34 -0300 (0:00:00.044)       0:00:07.403 ******* 
2026-11-30T15:58:34.1154639Z Monday 30 November 2026  12:58:34 -0300 (0:00:00.044)       0:00:07.447 ******* 
2026-11-30T15:58:34.1747874Z 
2026-11-30T15:58:34.1748713Z TASK [nfs : Parse JSON data from structured value] *****************************
2026-11-30T15:58:34.1748940Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-11-30T15:58:34.1773673Z Monday 30 November 2026  12:58:34 -0300 (0:00:00.062)       0:00:07.509 ******* 
2026-11-30T15:58:34.2212547Z Monday 30 November 2026  12:58:34 -0300 (0:00:00.043)       0:00:07.552 ******* 
2026-11-30T15:58:34.2753636Z included: /opt/ads-agent/_work/r18550/a/esteira-jboss-vm-v2/roles/nfs/tasks/prepare_networker.yml for caddeapllx1790.agil.nprd.caixa.gov.br
2026-11-30T15:58:34.2809106Z Monday 30 November 2026  12:58:34 -0300 (0:00:00.059)       0:00:07.612 ******* 
2026-11-30T15:58:38.0326699Z 
2026-11-30T15:58:38.0327603Z TASK [nfs : Instalando o NFS Client] *******************************************
2026-11-30T15:58:38.0328792Z [DEPRECATION WARNING]: Distribution rhel 9.3 on host 
2026-11-30T15:58:38.0329287Z caddeapllx1790.agil.nprd.caixa.gov.br should use /usr/libexec/platform-python, 
2026-11-30T15:58:38.0329783Z but is using /usr/bin/python for backward compatibility with prior Ansible 
2026-11-30T15:58:38.0329973Z releases. A future Ansible release will default to using the discovered 
2026-11-30T15:58:38.0330148Z platform python for this host. See https://docs.ansible.com/ansible/2.9/referen
2026-11-30T15:58:38.0330312Z ce_appendices/interpreter_discovery.html for more information. This feature 
2026-11-30T15:58:38.0330510Z will be removed in version 2.12. Deprecation warnings can be disabled by 
2026-11-30T15:58:38.0330695Z setting deprecation_warnings=False in ansible.cfg.
2026-11-30T15:58:38.0331741Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-11-30T15:58:38.0357827Z Monday 30 November 2026  12:58:38 -0300 (0:00:03.754)       0:00:11.367 ******* 
2026-11-30T15:58:38.3135719Z 
2026-11-30T15:58:38.3136190Z TASK [nfs : Verificar lgtoclnt] ************************************************
2026-11-30T15:58:38.3136412Z [WARNING]: Consider using the yum, dnf or zypper module rather than running
2026-11-30T15:58:38.3136765Z 'rpm'.  If you need to use command because yum, dnf or zypper is insufficient
2026-11-30T15:58:38.3137399Z you can add 'warn: false' to this command task or set 'command_warnings=False'
2026-11-30T15:58:38.3137550Z in ansible.cfg to get rid of this message.
2026-11-30T15:58:38.3137688Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-11-30T15:58:38.3168545Z Monday 30 November 2026  12:58:38 -0300 (0:00:00.281)       0:00:11.648 ******* 
2026-11-30T15:58:38.3587632Z Monday 30 November 2026  12:58:38 -0300 (0:00:00.041)       0:00:11.690 ******* 
2026-11-30T15:58:38.6534559Z 
2026-11-30T15:58:38.6535215Z TASK [nfs : Verificar lgtonmda] ************************************************
2026-11-30T15:58:38.6535397Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-11-30T15:58:38.6566137Z Monday 30 November 2026  12:58:38 -0300 (0:00:00.298)       0:00:11.988 ******* 
2026-11-30T15:58:38.6979721Z Monday 30 November 2026  12:58:38 -0300 (0:00:00.041)       0:00:12.029 ******* 
2026-11-30T15:58:39.1565773Z 
2026-11-30T15:58:39.1566446Z TASK [nfs : Remove pacote jbcs-httpd] ******************************************
2026-11-30T15:58:39.1566736Z changed: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-11-30T15:58:39.1598829Z Monday 30 November 2026  12:58:39 -0300 (0:00:00.462)       0:00:12.491 ******* 
2026-11-30T15:58:39.4550298Z 
2026-11-30T15:58:39.4550959Z TASK [nfs : Create a symbolic link] ********************************************
2026-11-30T15:58:39.4551259Z changed: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-11-30T15:58:39.4584465Z Monday 30 November 2026  12:58:39 -0300 (0:00:00.298)       0:00:12.790 ******* 
2026-11-30T15:58:40.5325326Z 
2026-11-30T15:58:40.5325849Z TASK [nfs : Networker | Ensure networker started] ******************************
2026-11-30T15:58:40.5326016Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-11-30T15:58:40.5362425Z Monday 30 November 2026  12:58:40 -0300 (0:00:01.077)       0:00:13.868 ******* 
2026-11-30T15:58:40.8504066Z 
2026-11-30T15:58:40.8504822Z TASK [nfs : Networker | Verificar portas configuradas] *************************
2026-11-30T15:58:40.8505196Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-11-30T15:58:40.8534823Z Monday 30 November 2026  12:58:40 -0300 (0:00:00.317)       0:00:14.185 ******* 
2026-11-30T15:58:41.1669138Z 
2026-11-30T15:58:41.1669763Z TASK [nfs : Executar o comando abaixo para limitar as portas] ******************
2026-11-30T15:58:41.1670053Z changed: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-11-30T15:58:41.1704252Z Monday 30 November 2026  12:58:41 -0300 (0:00:00.316)       0:00:14.502 ******* 
2026-11-30T15:58:41.2489173Z included: /opt/ads-agent/_work/r18550/a/esteira-jboss-vm-v2/roles/nfs/tasks/mount_nfs.yml for caddeapllx1790.agil.nprd.caixa.gov.br
2026-11-30T15:58:41.2556979Z included: /opt/ads-agent/_work/r18550/a/esteira-jboss-vm-v2/roles/nfs/tasks/mount_nfs.yml for caddeapllx1790.agil.nprd.caixa.gov.br
2026-11-30T15:58:41.2634457Z included: /opt/ads-agent/_work/r18550/a/esteira-jboss-vm-v2/roles/nfs/tasks/mount_nfs.yml for caddeapllx1790.agil.nprd.caixa.gov.br
2026-11-30T15:58:41.2710645Z Monday 30 November 2026  12:58:41 -0300 (0:00:00.100)       0:00:14.602 ******* 
2026-11-30T15:58:41.3275804Z 
2026-11-30T15:58:41.3276325Z TASK [nfs : Parse JSON data] ***************************************************
2026-11-30T15:58:41.3276487Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-11-30T15:58:41.3301261Z Monday 30 November 2026  12:58:41 -0300 (0:00:00.059)       0:00:14.662 ******* 
2026-11-30T15:58:41.3709086Z Monday 30 November 2026  12:58:41 -0300 (0:00:00.040)       0:00:14.702 ******* 
2026-11-30T15:58:41.4318983Z 
2026-11-30T15:58:41.4319556Z TASK [nfs : Verificando as variaveis] ******************************************
2026-11-30T15:58:41.4319730Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br] => {
2026-11-30T15:58:41.4319852Z     "changed": false, 
2026-11-30T15:58:41.4320047Z     "msg": "All assertions passed"
2026-11-30T15:58:41.4320140Z }
2026-11-30T15:58:41.4349031Z Monday 30 November 2026  12:58:41 -0300 (0:00:00.064)       0:00:14.766 ******* 
2026-11-30T15:58:53.9047301Z 
2026-11-30T15:58:53.9047896Z TASK [nfs : Validando conectividade TCP com servidor NFS] **********************
2026-11-30T15:58:53.9048144Z fatal: [caddeapllx1790.agil.nprd.caixa.gov.br]: FAILED! => {"changed": false, "elapsed": 12, "msg": "Timeout when waiting for nfsctcnprd.ctc.caixa:2049"}
2026-11-30T15:58:53.9048762Z ...ignoring
2026-11-30T15:58:53.9078445Z Monday 30 November 2026  12:58:53 -0300 (0:00:12.472)       0:00:27.239 ******* 
2026-11-30T15:58:53.9648769Z 
2026-11-30T15:58:53.9649286Z TASK [nfs : Falhar quando endpoint NFS estiver indisponivel] *******************
2026-11-30T15:58:53.9649477Z fatal: [caddeapllx1790.agil.nprd.caixa.gov.br]: FAILED! => {
2026-11-30T15:58:53.9649616Z     "assertion": "nfs_tcp_check is succeeded", 
2026-11-30T15:58:53.9649745Z     "changed": false, 
2026-11-30T15:58:53.9649860Z     "evaluated_to": false, 
2026-11-30T15:58:53.9650351Z     "msg": "Endpoint NFS indisponivel (TCP/2049) a partir de caddeapllx1790.agil.nprd.caixa.gov.br: nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CETAD/SISME - Timeout when waiting for nfsctcnprd.ctc.caixa:2049"
2026-11-30T15:58:53.9650574Z }
2026-11-30T15:58:53.9652134Z Monday 30 November 2026  12:58:53 -0300 (0:00:00.057)       0:00:27.297 ******* 
2026-11-30T15:58:53.9658855Z 
2026-11-30T15:58:53.9659375Z PLAY RECAP *********************************************************************
2026-11-30T15:58:53.9659618Z caddeapllx1790.agil.nprd.caixa.gov.br : ok=23   changed=4    unreachable=0    failed=1    skipped=8    rescued=0    ignored=1   
2026-11-30T15:58:53.9659722Z 
2026-11-30T15:58:53.9660007Z Monday 30 November 2026  12:58:53 -0300 (0:00:00.000)       0:00:27.297 ******* 
2026-11-30T15:58:53.9660193Z =============================================================================== 
2026-11-30T15:58:53.9662055Z nfs : Validando conectividade TCP com servidor NFS --------------------- 12.47s
2026-11-30T15:58:53.9662291Z nfs : execute montagem script ------------------------------------------- 5.60s
2026-11-30T15:58:53.9662678Z nfs : Instalando o NFS Client ------------------------------------------- 3.75s
2026-11-30T15:58:53.9662928Z nfs : Networker | Ensure networker started ------------------------------ 1.08s
2026-11-30T15:58:53.9663154Z Verifica se o arquivo nfs_config.json existe ---------------------------- 0.55s
2026-11-30T15:58:53.9663406Z nfs : Coletar variáveis de ambiente ------------------------------------- 0.50s
2026-11-30T15:58:53.9663618Z nfs : Remove pacote jbcs-httpd ------------------------------------------ 0.46s
2026-11-30T15:58:53.9663836Z nfs : Networker | Verificar portas configuradas ------------------------- 0.32s
2026-11-30T15:58:53.9664070Z nfs : Executar o comando abaixo para limitar as portas ------------------ 0.32s
2026-11-30T15:58:53.9664293Z nfs : Create a symbolic link -------------------------------------------- 0.30s
2026-11-30T15:58:53.9664513Z nfs : Verificar lgtonmda ------------------------------------------------ 0.30s
2026-11-30T15:58:53.9664730Z nfs : Verificar lgtoclnt ------------------------------------------------ 0.28s
2026-11-30T15:58:53.9664959Z nfs : include_tasks ----------------------------------------------------- 0.10s
2026-11-30T15:58:53.9665288Z nfs : Criar variáveis --------------------------------------------------- 0.07s
2026-11-30T15:58:53.9665499Z nfs : Normalize NFS keys ------------------------------------------------ 0.06s
2026-11-30T15:58:53.9665723Z nfs : Verificando as variaveis ------------------------------------------ 0.06s
2026-11-30T15:58:53.9665941Z nfs : Parse JSON data from structured value ----------------------------- 0.06s
2026-11-30T15:58:53.9666156Z nfs : Criar variáveis --------------------------------------------------- 0.06s
2026-11-30T15:58:53.9666375Z nfs : include_tasks ----------------------------------------------------- 0.06s
2026-11-30T15:58:53.9666592Z nfs : Parse JSON data --------------------------------------------------- 0.06s
2026-11-30T15:58:53.9666738Z Playbook run took 0 days, 0 hours, 0 minutes, 27 seconds
2026-11-30T15:58:54.0298342Z ##[error]Bash exited with code '2'.
2026-11-30T15:58:54.0327695Z ##[section]Finishing: Configura Control-M





[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$



é o memo ´roblema?
