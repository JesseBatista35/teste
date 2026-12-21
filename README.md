Erro ao subir release 4.37.0.4 no ambiente EC-DES1 do módulo OPI-relatório

https://devops.caixa/projetos/Caixa/_releaseProgress?_a=release-environment-logs&releaseId=574484&environmentId=2671686

Task: Deploy Config no JBOSS




2026-12-18T17:56:22.3835158Z ##[section]Starting: Deploy Config no JBOSS
2026-12-18T17:56:22.3839201Z ==============================================================================
2026-12-18T17:56:22.3839298Z Task         : Bash
2026-12-18T17:56:22.3839344Z Description  : Run a Bash script on macOS, Linux, or Windows
2026-12-18T17:56:22.3839410Z Version      : 3.227.0
2026-12-18T17:56:22.3839465Z Author       : Microsoft Corporation
2026-12-18T17:56:22.3839638Z Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/utility/bash
2026-12-18T17:56:22.3839734Z ==============================================================================
2026-12-18T17:56:22.5195560Z Generating script.
2026-12-18T17:56:22.5210272Z ========================== Starting Command Output ===========================
2026-12-18T17:56:22.5219198Z [command]/bin/bash /opt/ads-agent/_work/_temp/779a15d0-f418-4c7b-983a-071deeff2934.sh
2026-12-18T17:56:22.5327987Z /opt/ads-agent/_work/_temp/779a15d0-f418-4c7b-983a-071deeff2934.sh: line 2: quantidade_vm: comando não encontrado
2026-12-18T17:56:22.5346895Z /opt/ads-agent/_work/_temp/779a15d0-f418-4c7b-983a-071deeff2934.sh: line 2: USE_WMQ: comando não encontrado
2026-12-18T17:56:24.8931303Z 
2026-12-18T17:56:24.8931865Z PLAY [local] *******************************************************************
2026-12-18T17:56:24.9520221Z 
2026-12-18T17:56:24.9520770Z PLAY [Configurando o DNS] ******************************************************
2026-12-18T17:56:25.1520260Z 
2026-12-18T17:56:25.1521150Z PLAY [local] *******************************************************************
2026-12-18T17:56:25.1555176Z 
2026-12-18T17:56:25.1555756Z PLAY [Verificando serviços] ****************************************************
2026-12-18T17:56:25.1647138Z 
2026-12-18T17:56:25.1647752Z PLAY [Configuração LDAP] *******************************************************
2026-12-18T17:56:25.1679159Z [WARNING]: Found variable using reserved name: when
2026-12-18T17:56:25.1696652Z 
2026-12-18T17:56:25.1697019Z PLAY [jboss] *******************************************************************
2026-12-18T17:56:25.1785334Z 
2026-12-18T17:56:25.1786017Z PLAY [Stack Jboss] *************************************************************
2026-12-18T17:56:25.2034858Z Friday 18 December 2026  14:56:25 -0300 (0:00:00.372)       0:00:00.372 ******* 
2026-12-18T17:56:25.7563313Z 
2026-12-18T17:56:25.7564468Z TASK [Verifica ser o Jboss já foi instalado] ***********************************
2026-12-18T17:56:25.7565333Z [DEPRECATION WARNING]: Distribution rhel 9.3 on host 
2026-12-18T17:56:25.7565577Z caddeapllx2770.agil.nprd.caixa.gov.br should use /usr/libexec/platform-python, 
2026-12-18T17:56:25.7565762Z but is using /usr/bin/python for backward compatibility with prior Ansible 
2026-12-18T17:56:25.7565936Z releases. A future Ansible release will default to using the discovered 
2026-12-18T17:56:25.7566164Z platform python for this host. See https://docs.ansible.com/ansible/2.9/referen
2026-12-18T17:56:25.7567858Z ce_appendices/interpreter_discovery.html for more information. This feature 
2026-12-18T17:56:25.7570976Z will be removed in version 2.12. Deprecation warnings can be disabled by 
2026-12-18T17:56:25.7571261Z setting deprecation_warnings=False in ansible.cfg.
2026-12-18T17:56:25.7571475Z ok: [caddeapllx2770.agil.nprd.caixa.gov.br]
2026-12-18T17:56:25.7597723Z 
2026-12-18T17:56:25.7598196Z PLAY [jboss] *******************************************************************
2026-12-18T17:56:25.7681002Z Friday 18 December 2026  14:56:25 -0300 (0:00:00.564)       0:00:00.937 ******* 
2026-12-18T17:56:26.1870206Z 
2026-12-18T17:56:26.1870811Z TASK [Verifica se o arquivo nfs_config.json existe] ****************************
2026-12-18T17:56:26.1870994Z ok: [caddeapllx2770.agil.nprd.caixa.gov.br]
2026-12-18T17:56:26.1921670Z Friday 18 December 2026  14:56:26 -0300 (0:00:00.424)       0:00:01.361 ******* 
2026-12-18T17:56:26.7230845Z 
2026-12-18T17:56:26.7231528Z TASK [nfs : Remover arquivo exportado de volumes NFS stale] ********************
2026-12-18T17:56:26.7232297Z ok: [caddeapllx2770.agil.nprd.caixa.gov.br]
2026-12-18T17:56:26.7240110Z Friday 18 December 2026  14:56:26 -0300 (0:00:00.531)       0:00:01.893 ******* 
2026-12-18T17:56:26.7722592Z included: /opt/ads-agent/_work/r12843/a/esteira-jboss-vm-v2/roles/nfs/tasks/get_nfs.yml for caddeapllx2770.agil.nprd.caixa.gov.br
2026-12-18T17:56:26.7775505Z Friday 18 December 2026  14:56:26 -0300 (0:00:00.053)       0:00:01.946 ******* 
2026-12-18T17:56:26.8369430Z 
2026-12-18T17:56:26.8370298Z TASK [nfs : Criar variáveis] ***************************************************
2026-12-18T17:56:26.8370630Z ok: [caddeapllx2770.agil.nprd.caixa.gov.br]
2026-12-18T17:56:26.8422027Z Friday 18 December 2026  14:56:26 -0300 (0:00:00.064)       0:00:02.010 ******* 
2026-12-18T17:56:27.3793576Z 
2026-12-18T17:56:27.3794748Z TASK [nfs : Coletar variáveis de ambiente] *************************************
2026-12-18T17:56:27.3794969Z ok: [caddeapllx2770.agil.nprd.caixa.gov.br]
2026-12-18T17:56:27.3826780Z Friday 18 December 2026  14:56:27 -0300 (0:00:00.540)       0:00:02.551 ******* 
2026-12-18T17:56:27.4256354Z Friday 18 December 2026  14:56:27 -0300 (0:00:00.042)       0:00:02.594 ******* 
2026-12-18T17:56:27.4859344Z 
2026-12-18T17:56:27.4860196Z TASK [nfs : Criar variáveis] ***************************************************
2026-12-18T17:56:27.4860370Z ok: [caddeapllx2770.agil.nprd.caixa.gov.br]
2026-12-18T17:56:27.4906911Z Friday 18 December 2026  14:56:27 -0300 (0:00:00.065)       0:00:02.659 ******* 
2026-12-18T17:56:29.8067768Z 
2026-12-18T17:56:29.8068486Z TASK [nfs : execute montagem script] *******************************************
2026-12-18T17:56:29.8068664Z changed: [caddeapllx2770.agil.nprd.caixa.gov.br]
2026-12-18T17:56:29.8099006Z Friday 18 December 2026  14:56:29 -0300 (0:00:02.319)       0:00:04.978 ******* 
2026-12-18T17:56:29.8566621Z Friday 18 December 2026  14:56:29 -0300 (0:00:00.046)       0:00:05.025 ******* 
2026-12-18T17:56:29.9169880Z 
2026-12-18T17:56:29.9170428Z TASK [nfs : Normalize NFS keys] ************************************************
2026-12-18T17:56:29.9170634Z ok: [caddeapllx2770.agil.nprd.caixa.gov.br]
2026-12-18T17:56:29.9197158Z Friday 18 December 2026  14:56:29 -0300 (0:00:00.063)       0:00:05.088 ******* 
2026-12-18T17:56:29.9659322Z Friday 18 December 2026  14:56:29 -0300 (0:00:00.045)       0:00:05.134 ******* 
2026-12-18T17:56:30.0124152Z Friday 18 December 2026  14:56:30 -0300 (0:00:00.046)       0:00:05.181 ******* 
2026-12-18T17:56:30.0748784Z 
2026-12-18T17:56:30.0749338Z TASK [nfs : Parse JSON data from structured value] *****************************
2026-12-18T17:56:30.0749509Z ok: [caddeapllx2770.agil.nprd.caixa.gov.br]
2026-12-18T17:56:30.0774703Z Friday 18 December 2026  14:56:30 -0300 (0:00:00.065)       0:00:05.246 ******* 
2026-12-18T17:56:30.1277420Z Friday 18 December 2026  14:56:30 -0300 (0:00:00.050)       0:00:05.296 ******* 
2026-12-18T17:56:30.1853905Z included: /opt/ads-agent/_work/r12843/a/esteira-jboss-vm-v2/roles/nfs/tasks/prepare_networker.yml for caddeapllx2770.agil.nprd.caixa.gov.br
2026-12-18T17:56:30.1921795Z Friday 18 December 2026  14:56:30 -0300 (0:00:00.064)       0:00:05.360 ******* 
2026-12-18T17:56:34.1944667Z 
2026-12-18T17:56:34.1945205Z TASK [nfs : Instalando o NFS Client] *******************************************
2026-12-18T17:56:34.1945375Z ok: [caddeapllx2770.agil.nprd.caixa.gov.br]
2026-12-18T17:56:34.1979602Z Friday 18 December 2026  14:56:34 -0300 (0:00:04.005)       0:00:09.366 ******* 
2026-12-18T17:56:34.5153891Z 
2026-12-18T17:56:34.5155199Z TASK [nfs : Verificar lgtoclnt] ************************************************
2026-12-18T17:56:34.5155627Z [WARNING]: Consider using the yum, dnf or zypper module rather than running
2026-12-18T17:56:34.5156299Z 'rpm'.  If you need to use command because yum, dnf or zypper is insufficient
2026-12-18T17:56:34.5156694Z you can add 'warn: false' to this command task or set 'command_warnings=False'
2026-12-18T17:56:34.5157361Z in ansible.cfg to get rid of this message.
2026-12-18T17:56:34.5157543Z ok: [caddeapllx2770.agil.nprd.caixa.gov.br]
2026-12-18T17:56:34.5190820Z Friday 18 December 2026  14:56:34 -0300 (0:00:00.321)       0:00:09.688 ******* 
2026-12-18T17:56:34.5630641Z Friday 18 December 2026  14:56:34 -0300 (0:00:00.043)       0:00:09.731 ******* 
2026-12-18T17:56:34.8719142Z 
2026-12-18T17:56:34.8719722Z TASK [nfs : Verificar lgtonmda] ************************************************
2026-12-18T17:56:34.8721345Z ok: [caddeapllx2770.agil.nprd.caixa.gov.br]
2026-12-18T17:56:34.8751858Z Friday 18 December 2026  14:56:34 -0300 (0:00:00.312)       0:00:10.044 ******* 
2026-12-18T17:56:34.9180423Z Friday 18 December 2026  14:56:34 -0300 (0:00:00.042)       0:00:10.086 ******* 
2026-12-18T17:56:35.2165507Z 
2026-12-18T17:56:35.2166232Z TASK [nfs : Remove pacote jbcs-httpd] ******************************************
2026-12-18T17:56:35.2166411Z changed: [caddeapllx2770.agil.nprd.caixa.gov.br]
2026-12-18T17:56:35.2199588Z Friday 18 December 2026  14:56:35 -0300 (0:00:00.301)       0:00:10.388 ******* 
2026-12-18T17:56:35.5239794Z 
2026-12-18T17:56:35.5240337Z TASK [nfs : Create a symbolic link] ********************************************
2026-12-18T17:56:35.5240525Z changed: [caddeapllx2770.agil.nprd.caixa.gov.br]
2026-12-18T17:56:35.5272052Z Friday 18 December 2026  14:56:35 -0300 (0:00:00.307)       0:00:10.696 ******* 
2026-12-18T17:56:36.5499825Z 
2026-12-18T17:56:36.5500792Z TASK [nfs : Networker | Ensure networker started] ******************************
2026-12-18T17:56:36.5501065Z ok: [caddeapllx2770.agil.nprd.caixa.gov.br]
2026-12-18T17:56:36.5541921Z Friday 18 December 2026  14:56:36 -0300 (0:00:01.026)       0:00:11.723 ******* 
2026-12-18T17:56:36.9297629Z 
2026-12-18T17:56:36.9298177Z TASK [nfs : Networker | Verificar portas configuradas] *************************
2026-12-18T17:56:36.9298358Z ok: [caddeapllx2770.agil.nprd.caixa.gov.br]
2026-12-18T17:56:36.9343549Z Friday 18 December 2026  14:56:36 -0300 (0:00:00.380)       0:00:12.103 ******* 
2026-12-18T17:56:37.2359475Z 
2026-12-18T17:56:37.2360371Z TASK [nfs : Executar o comando abaixo para limitar as portas] ******************
2026-12-18T17:56:37.2360641Z changed: [caddeapllx2770.agil.nprd.caixa.gov.br]
2026-12-18T17:56:37.2392217Z Friday 18 December 2026  14:56:37 -0300 (0:00:00.304)       0:00:12.408 ******* 
2026-12-18T17:56:37.3018499Z included: /opt/ads-agent/_work/r12843/a/esteira-jboss-vm-v2/roles/nfs/tasks/mount_nfs.yml for caddeapllx2770.agil.nprd.caixa.gov.br
2026-12-18T17:56:37.3113021Z Friday 18 December 2026  14:56:37 -0300 (0:00:00.071)       0:00:12.480 ******* 
2026-12-18T17:56:37.3700576Z 
2026-12-18T17:56:37.3701123Z TASK [nfs : Parse JSON data] ***************************************************
2026-12-18T17:56:37.3701320Z ok: [caddeapllx2770.agil.nprd.caixa.gov.br]
2026-12-18T17:56:37.3730820Z Friday 18 December 2026  14:56:37 -0300 (0:00:00.061)       0:00:12.541 ******* 
2026-12-18T17:56:37.4152976Z Friday 18 December 2026  14:56:37 -0300 (0:00:00.042)       0:00:12.584 ******* 
2026-12-18T17:56:37.4773781Z 
2026-12-18T17:56:37.4774430Z TASK [nfs : Verificando as variaveis] ******************************************
2026-12-18T17:56:37.4774623Z ok: [caddeapllx2770.agil.nprd.caixa.gov.br] => {
2026-12-18T17:56:37.4774758Z     "changed": false, 
2026-12-18T17:56:37.4774882Z     "msg": "All assertions passed"
2026-12-18T17:56:37.4775902Z }
2026-12-18T17:56:37.4803891Z Friday 18 December 2026  14:56:37 -0300 (0:00:00.065)       0:00:12.649 ******* 
2026-12-18T17:56:49.9676364Z 
2026-12-18T17:56:49.9677427Z TASK [nfs : Validando conectividade TCP com servidor NFS] **********************
2026-12-18T17:56:49.9677777Z fatal: [caddeapllx2770.agil.nprd.caixa.gov.br]: FAILED! => {"changed": false, "elapsed": 12, "msg": "Timeout when waiting for nfsctcnprd.ctc.caixa:2049"}
2026-12-18T17:56:49.9677962Z ...ignoring
2026-12-18T17:56:49.9710640Z Friday 18 December 2026  14:56:49 -0300 (0:00:12.490)       0:00:25.140 ******* 
2026-12-18T17:56:50.0309327Z 
2026-12-18T17:56:50.0309902Z TASK [nfs : Falhar quando endpoint NFS estiver indisponivel] *******************
2026-12-18T17:56:50.0310688Z fatal: [caddeapllx2770.agil.nprd.caixa.gov.br]: FAILED! => {
2026-12-18T17:56:50.0310843Z     "assertion": "nfs_tcp_check is succeeded", 
2026-12-18T17:56:50.0310970Z     "changed": false, 
2026-12-18T17:56:50.0313158Z     "evaluated_to": false, 
2026-12-18T17:56:50.0313799Z     "msg": "Endpoint NFS indisponivel (TCP/2049) a partir de caddeapllx2770.agil.nprd.caixa.gov.br: nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CETAD/SIOPI - Timeout when waiting for nfsctcnprd.ctc.caixa:2049"
2026-12-18T17:56:50.0314356Z }
2026-12-18T17:56:50.0314592Z Friday 18 December 2026  14:56:50 -0300 (0:00:00.060)       0:00:25.200 ******* 
2026-12-18T17:56:50.0323326Z 
2026-12-18T17:56:50.0323679Z PLAY RECAP *********************************************************************
2026-12-18T17:56:50.0323890Z caddeapllx2770.agil.nprd.caixa.gov.br : ok=23   changed=4    unreachable=0    failed=1    skipped=8    rescued=0    ignored=1   
2026-12-18T17:56:50.0323982Z 
2026-12-18T17:56:50.0324297Z Friday 18 December 2026  14:56:50 -0300 (0:00:00.001)       0:00:25.201 ******* 
2026-12-18T17:56:50.0324483Z =============================================================================== 
2026-12-18T17:56:50.0325161Z nfs : Validando conectividade TCP com servidor NFS --------------------- 12.49s
2026-12-18T17:56:50.0325588Z nfs : Instalando o NFS Client ------------------------------------------- 4.01s
2026-12-18T17:56:50.0325825Z nfs : execute montagem script ------------------------------------------- 2.32s
2026-12-18T17:56:50.0326068Z nfs : Networker | Ensure networker started ------------------------------ 1.03s
2026-12-18T17:56:50.0326308Z Verifica ser o Jboss já foi instalado ----------------------------------- 0.56s
2026-12-18T17:56:50.0326617Z nfs : Coletar variáveis de ambiente ------------------------------------- 0.54s
2026-12-18T17:56:50.0326848Z nfs : Remover arquivo exportado de volumes NFS stale -------------------- 0.53s
2026-12-18T17:56:50.0327161Z Verifica se o arquivo nfs_config.json existe ---------------------------- 0.42s
2026-12-18T17:56:50.0327418Z nfs : Networker | Verificar portas configuradas ------------------------- 0.38s
2026-12-18T17:56:50.0327648Z nfs : Verificar lgtoclnt ------------------------------------------------ 0.32s
2026-12-18T17:56:50.0328614Z nfs : Verificar lgtonmda ------------------------------------------------ 0.31s
2026-12-18T17:56:50.0328916Z nfs : Create a symbolic link -------------------------------------------- 0.31s
2026-12-18T17:56:50.0329222Z nfs : Executar o comando abaixo para limitar as portas ------------------ 0.30s
2026-12-18T17:56:50.0329533Z nfs : Remove pacote jbcs-httpd ------------------------------------------ 0.30s
2026-12-18T17:56:50.0329841Z nfs : include_tasks ----------------------------------------------------- 0.07s
2026-12-18T17:56:50.0330149Z nfs : Verificando as variaveis ------------------------------------------ 0.07s
2026-12-18T17:56:50.0330453Z nfs : Parse JSON data from structured value ----------------------------- 0.07s
2026-12-18T17:56:50.0330798Z nfs : Criar variáveis --------------------------------------------------- 0.07s
2026-12-18T17:56:50.0331120Z nfs : include_tasks ----------------------------------------------------- 0.06s
2026-12-18T17:56:50.0331444Z nfs : Criar variáveis --------------------------------------------------- 0.06s
2026-12-18T17:56:50.0331688Z Playbook run took 0 days, 0 hours, 0 minutes, 25 seconds
2026-12-18T17:56:50.1042560Z ##[error]Bash exited with code '2'.
2026-12-18T17:56:50.1073030Z ##[section]Finishing: Deploy Config no JBOSS





[p585600@caddeapllx2770 ~]$
[p585600@caddeapllx2770 ~]$ sudo su

Presumimos que você recebeu as instruções de sempre do administrador
de sistema local. Basicamente, resume-se a estas três coisas:

    #1) Respeite a privacidade dos outros.
    #2) Pense antes de digitar.
    #3) Com grandes poderes vêm grandes responsabilidades.

[sudo] senha para p585600:

[root@caddeapllx2770 p585600]#
[root@caddeapllx2770 p585600]#
[root@caddeapllx2770 p585600]#
[root@caddeapllx2770 p585600]# ps -ef | grep jboss
root      288606  288582  0 14:31 pts/1    00:00:00 grep --color=auto jboss
[root@caddeapllx2770 p585600]# ps -ef | grep java
root      288608  288582  0 14:31 pts/1    00:00:00 grep --color=auto java
[root@caddeapllx2770 p585600]#
[root@caddeapllx2770 p585600]#
[root@caddeapllx2770 p585600]# ls -la
total 12
drwx------  2 p585600 usucef  62 dez 21 14:31 .
drwxr-xr-x. 6 root    root    64 dez 21 14:31 ..
-rw-------  1 p585600 usucef  18 dez 21 14:31 .bash_logout
-rw-------  1 p585600 usucef 141 dez 21 14:31 .bash_profile
-rw-------  1 p585600 usucef 492 dez 21 14:31 .bashrc
[root@caddeapllx2770 p585600]#
[root@caddeapllx2770 p585600]#





