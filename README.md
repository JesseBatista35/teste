2026-11-30T17:26:19.3737522Z ##[section]Starting: Deploy Pacote no JBOSS
2026-11-30T17:26:19.3740646Z ==============================================================================
2026-11-30T17:26:19.3740733Z Task         : Bash
2026-11-30T17:26:19.3740774Z Description  : Run a Bash script on macOS, Linux, or Windows
2026-11-30T17:26:19.3740849Z Version      : 3.227.0
2026-11-30T17:26:19.3740892Z Author       : Microsoft Corporation
2026-11-30T17:26:19.3740954Z Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/utility/bash
2026-11-30T17:26:19.3741033Z ==============================================================================
2026-11-30T17:26:20.2103094Z Generating script.
2026-11-30T17:26:20.2111535Z Script contents:
2026-11-30T17:26:20.2112545Z ansible-playbook /opt/ads-agent/_work/r18544/a/esteira-jboss-vm-v2/site.yml --tags deploy -e sistema_ambiente=des -e quantidade_vm=$(quantidade_vm) -e url_deploy="`echo "http://binario.caixa:8081/repository/snapshots/sirta-ear/sirta-ear/06.68.01.04-SNAPSHOT/sirta-ear-06.68.01.04-20261130.143448-1.ear" | tr -d "\'"`" -e package_path=/opt/ads-agent/_work/r18544/a/binario/`basename http://binario.caixa:8081/repository/snapshots/sirta-ear/sirta-ear/06.68.01.04-SNAPSHOT/sirta-ear-06.68.01.04-20261130.143448-1.ear` -e package_hash=$(HASH_BUILD) -e http_context_default=sirta-web -e site=ctc_nprd
2026-11-30T17:26:20.2117469Z ========================== Starting Command Output ===========================
2026-11-30T17:26:20.2126387Z [command]/bin/bash /opt/ads-agent/_work/_temp/9a601487-9254-4461-8dfe-a5eda8868004.sh
2026-11-30T17:26:20.2199304Z /opt/ads-agent/_work/_temp/9a601487-9254-4461-8dfe-a5eda8868004.sh: line 1: quantidade_vm: comando não encontrado
2026-11-30T17:26:20.2250556Z /opt/ads-agent/_work/_temp/9a601487-9254-4461-8dfe-a5eda8868004.sh: line 1: HASH_BUILD: comando não encontrado
2026-11-30T17:26:22.4820815Z 
2026-11-30T17:26:22.4821704Z PLAY [local] *******************************************************************
2026-11-30T17:26:22.5128760Z 
2026-11-30T17:26:22.5129359Z PLAY [Configurando o DNS] ******************************************************
2026-11-30T17:26:22.7022503Z 
2026-11-30T17:26:22.7023059Z PLAY [local] *******************************************************************
2026-11-30T17:26:22.7058309Z 
2026-11-30T17:26:22.7059061Z PLAY [Verificando serviços] ****************************************************
2026-11-30T17:26:22.7152714Z 
2026-11-30T17:26:22.7153646Z PLAY [Configuração LDAP] *******************************************************
2026-11-30T17:26:22.7201961Z [WARNING]: Found variable using reserved name: when
2026-11-30T17:26:22.7207074Z 
2026-11-30T17:26:22.7207527Z PLAY [jboss] *******************************************************************
2026-11-30T17:26:22.7624291Z 
2026-11-30T17:26:22.7624928Z PLAY [Stack Jboss] *************************************************************
2026-11-30T17:26:22.7891634Z Monday 30 November 2026  14:26:22 -0300 (0:00:00.369)       0:00:00.369 ******* 
2026-11-30T17:26:23.2819700Z 
2026-11-30T17:26:23.2820468Z TASK [Verifica ser o Jboss já foi instalado] ***********************************
2026-11-30T17:26:23.2822033Z [DEPRECATION WARNING]: Distribution rhel 9.9 on host 
2026-11-30T17:26:23.2822302Z caddeapllx2898.agil.nprd.caixa.gov.br should use /usr/libexec/platform-python, 
2026-11-30T17:26:23.2822474Z but is using /usr/bin/python for backward compatibility with prior Ansible 
2026-11-30T17:26:23.2822654Z releases. A future Ansible release will default to using the discovered 
2026-11-30T17:26:23.2822818Z platform python for this host. See https://docs.ansible.com/ansible/2.9/referen
2026-11-30T17:26:23.2822978Z ce_appendices/interpreter_discovery.html for more information. This feature 
2026-11-30T17:26:23.2823132Z will be removed in version 2.12. Deprecation warnings can be disabled by 
2026-11-30T17:26:23.2823284Z setting deprecation_warnings=False in ansible.cfg.
2026-11-30T17:26:23.2826475Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br]
2026-11-30T17:26:23.2862383Z 
2026-11-30T17:26:23.2863098Z PLAY [jboss] *******************************************************************
2026-11-30T17:26:23.2918276Z 
2026-11-30T17:26:23.2918933Z PLAY [jboss] *******************************************************************
2026-11-30T17:26:23.2960868Z 
2026-11-30T17:26:23.2961164Z PLAY [jboss] *******************************************************************
2026-11-30T17:26:23.2988072Z 
2026-11-30T17:26:23.2988330Z PLAY [Copiando deployments adicionais] *****************************************
2026-11-30T17:26:23.3022615Z 
2026-11-30T17:26:23.3022870Z PLAY [Copiando modules adicionais] *********************************************
2026-11-30T17:26:23.3051116Z 
2026-11-30T17:26:23.3051432Z PLAY [jboss] *******************************************************************
2026-11-30T17:26:23.3096509Z 
2026-11-30T17:26:23.3097558Z PLAY [jboss] *******************************************************************
2026-11-30T17:26:23.3161877Z Monday 30 November 2026  14:26:23 -0300 (0:00:00.527)       0:00:00.896 ******* 
2026-11-30T17:26:24.1843585Z 
2026-11-30T17:26:24.1844062Z TASK [Gathering Facts] *********************************************************
2026-11-30T17:26:24.1844284Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br]
2026-11-30T17:26:24.2142249Z Monday 30 November 2026  14:26:24 -0300 (0:00:00.897)       0:00:01.794 ******* 
2026-11-30T17:26:24.5962057Z 
2026-11-30T17:26:24.5962538Z TASK [Get path of deploy] ******************************************************
2026-11-30T17:26:24.5963197Z changed: [caddeapllx2898.agil.nprd.caixa.gov.br] => (item=http://binario.caixa:8081/repository/snapshots/sirta-ear/sirta-ear/06.68.01.04-SNAPSHOT/sirta-ear-06.68.01.04-20261130.143448-1.ear)
2026-11-30T17:26:24.6103397Z Monday 30 November 2026  14:26:24 -0300 (0:00:00.396)       0:00:02.190 ******* 
2026-11-30T17:26:24.6669616Z 
2026-11-30T17:26:24.6670156Z TASK [set package_urls] ********************************************************
2026-11-30T17:26:24.6670333Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br]
2026-11-30T17:26:24.6791531Z Monday 30 November 2026  14:26:24 -0300 (0:00:00.068)       0:00:02.259 ******* 
2026-11-30T17:26:25.0766172Z 
2026-11-30T17:26:25.0767111Z TASK [reload systemctl] ********************************************************
2026-11-30T17:26:25.0767434Z changed: [caddeapllx2898.agil.nprd.caixa.gov.br]
2026-11-30T17:26:25.0953319Z Monday 30 November 2026  14:26:25 -0300 (0:00:00.416)       0:00:02.675 ******* 
2026-11-30T17:26:25.6416816Z 
2026-11-30T17:26:25.6417836Z TASK [Verifica se o package existe (no controller)] ****************************
2026-11-30T17:26:25.6418283Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br] => (item=/opt/ads-agent/_work/r18544/a/binario/sirta-ear-06.68.01.04-20261130.143448-1.ear)
2026-11-30T17:26:25.6563286Z Monday 30 November 2026  14:26:25 -0300 (0:00:00.560)       0:00:03.236 ******* 
2026-11-30T17:26:25.9083562Z 
2026-11-30T17:26:25.9084346Z TASK [Verifica se /opt/jboss-eap/standalone/configuration/custom-deploy.sh existe] ***
2026-11-30T17:26:25.9084621Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br]
2026-11-30T17:26:25.9222004Z Monday 30 November 2026  14:26:25 -0300 (0:00:00.265)       0:00:03.502 ******* 
2026-11-30T17:26:26.5971969Z 
2026-11-30T17:26:26.5972741Z TASK [Para o Apache (httpd-eap) durante a janela de deploy (fail-safe)] ********
2026-11-30T17:26:26.5972920Z changed: [caddeapllx2898.agil.nprd.caixa.gov.br]
2026-11-30T17:26:26.6104972Z Monday 30 November 2026  14:26:26 -0300 (0:00:00.688)       0:00:04.191 ******* 
2026-11-30T17:26:26.6600348Z Monday 30 November 2026  14:26:26 -0300 (0:00:00.049)       0:00:04.240 ******* 
2026-11-30T17:26:26.7115983Z Monday 30 November 2026  14:26:26 -0300 (0:00:00.051)       0:00:04.291 ******* 
2026-11-30T17:26:26.7335584Z Monday 30 November 2026  14:26:26 -0300 (0:00:00.021)       0:00:04.313 ******* 
2026-11-30T17:26:30.8292708Z 
2026-11-30T17:26:30.8293272Z TASK [Deploy do pacote Local] **************************************************
2026-11-30T17:26:30.8293735Z changed: [caddeapllx2898.agil.nprd.caixa.gov.br] => (item=/opt/ads-agent/_work/r18544/a/binario/sirta-ear-06.68.01.04-20261130.143448-1.ear)
2026-11-30T17:26:30.8427256Z Monday 30 November 2026  14:26:30 -0300 (0:00:04.109)       0:00:08.423 ******* 
2026-11-30T17:26:30.8991109Z Monday 30 November 2026  14:26:30 -0300 (0:00:00.056)       0:00:08.479 ******* 
2026-11-30T17:26:30.9516224Z Monday 30 November 2026  14:26:30 -0300 (0:00:00.052)       0:00:08.532 ******* 
2026-11-30T17:26:30.9908541Z Monday 30 November 2026  14:26:30 -0300 (0:00:00.039)       0:00:08.571 ******* 
2026-11-30T17:26:38.5572690Z 
2026-11-30T17:26:38.5573241Z RUNNING HANDLER [Restart Jboss] ************************************************
2026-11-30T17:26:38.5573410Z changed: [caddeapllx2898.agil.nprd.caixa.gov.br]
2026-11-30T17:26:38.5605406Z 
2026-11-30T17:26:38.5606073Z PLAY [jboss] *******************************************************************
2026-11-30T17:26:38.5637781Z 
2026-11-30T17:26:38.5638084Z PLAY [jboss] *******************************************************************
2026-11-30T17:26:38.5663599Z 
2026-11-30T17:26:38.5663879Z PLAY [jboss] *******************************************************************
2026-11-30T17:26:38.5694382Z 
2026-11-30T17:26:38.5694937Z PLAY [local] *******************************************************************
2026-11-30T17:26:38.5719245Z [WARNING]: Could not match supplied host pattern, ignoring: instance_restart
2026-11-30T17:26:38.5721810Z 
2026-11-30T17:26:38.5722176Z PLAY [instance_restart] ********************************************************
2026-11-30T17:26:38.5722341Z skipping: no hosts matched
2026-11-30T17:26:38.5726549Z [WARNING]: Could not match supplied host pattern, ignoring: machine_reboot
2026-11-30T17:26:38.5728830Z 
2026-11-30T17:26:38.5729018Z PLAY [machine_reboot] **********************************************************
2026-11-30T17:26:38.5731193Z skipping: no hosts matched
2026-11-30T17:26:38.5735427Z 
2026-11-30T17:26:38.5735590Z PLAY [local] *******************************************************************
2026-11-30T17:26:38.5762392Z [WARNING]: Could not match supplied host pattern, ignoring: instance_stop
2026-11-30T17:26:38.5765383Z 
2026-11-30T17:26:38.5765617Z PLAY [instance_stop] ***********************************************************
2026-11-30T17:26:38.5765771Z skipping: no hosts matched
2026-11-30T17:26:38.5769346Z 
2026-11-30T17:26:38.5769592Z PLAY [machine_reboot] **********************************************************
2026-11-30T17:26:38.5770176Z skipping: no hosts matched
2026-11-30T17:26:38.5776012Z 
2026-11-30T17:26:38.5776309Z PLAY [local] *******************************************************************
2026-11-30T17:26:38.5801952Z [WARNING]: Could not match supplied host pattern, ignoring: escopo_execucao
2026-11-30T17:26:38.5804907Z 
2026-11-30T17:26:38.5805353Z PLAY [Executar o Start do Sirot Connector no escopo definido] ******************
2026-11-30T17:26:38.5805720Z skipping: no hosts matched
2026-11-30T17:26:38.5814044Z 
2026-11-30T17:26:38.5814338Z PLAY [local] *******************************************************************
2026-11-30T17:26:38.5842674Z 
2026-11-30T17:26:38.5843095Z PLAY [Executar o Stop do Sirot Connector] **************************************
2026-11-30T17:26:38.5843315Z skipping: no hosts matched
2026-11-30T17:26:38.5855150Z 
2026-11-30T17:26:38.5855418Z PLAY [Configura TSM] ***********************************************************
2026-11-30T17:26:38.5889434Z 
2026-11-30T17:26:38.5889863Z PLAY [jboss] *******************************************************************
2026-11-30T17:26:38.5924985Z 
2026-11-30T17:26:38.5925640Z PLAY [Configura Control-M] *****************************************************
2026-11-30T17:26:38.5971984Z 
2026-11-30T17:26:38.5972361Z PLAY [jboss] *******************************************************************
2026-11-30T17:26:38.6028689Z 
2026-11-30T17:26:38.6029165Z PLAY [jboss] *******************************************************************
2026-11-30T17:26:38.6089633Z 
2026-11-30T17:26:38.6090212Z PLAY [jboss] *******************************************************************
2026-11-30T17:26:38.6131030Z 
2026-11-30T17:26:38.6131458Z PLAY [jboss] *******************************************************************
2026-11-30T17:26:38.6153434Z 
2026-11-30T17:26:38.6153869Z PLAY [jboss] *******************************************************************
2026-11-30T17:26:38.6182084Z 
2026-11-30T17:26:38.6182296Z PLAY [localhost] ***************************************************************
2026-11-30T17:26:38.6210423Z 
2026-11-30T17:26:38.6210736Z PLAY [jboss] *******************************************************************
2026-11-30T17:26:38.6271198Z 
2026-11-30T17:26:38.6271763Z PLAY [jboss] *******************************************************************
2026-11-30T17:26:38.6309211Z 
2026-11-30T17:26:38.6309721Z PLAY [jboss] *******************************************************************
2026-11-30T17:26:38.6353636Z 
2026-11-30T17:26:38.6354309Z PLAY RECAP *********************************************************************
2026-11-30T17:26:38.6354558Z caddeapllx2898.agil.nprd.caixa.gov.br : ok=10   changed=5    unreachable=0    failed=0    skipped=6    rescued=0    ignored=0   
2026-11-30T17:26:38.6354652Z 
2026-11-30T17:26:38.6355509Z Monday 30 November 2026  14:26:38 -0300 (0:00:07.644)       0:00:16.216 ******* 
2026-11-30T17:26:38.6356023Z =============================================================================== 
2026-11-30T17:26:38.6356616Z Restart Jboss ----------------------------------------------------------- 7.64s
2026-11-30T17:26:38.6357138Z Deploy do pacote Local -------------------------------------------------- 4.11s
2026-11-30T17:26:38.6357686Z Gathering Facts --------------------------------------------------------- 0.90s
2026-11-30T17:26:38.6358232Z Para o Apache (httpd-eap) durante a janela de deploy (fail-safe) -------- 0.69s
2026-11-30T17:26:38.6358776Z Verifica se o package existe (no controller) ---------------------------- 0.56s
2026-11-30T17:26:38.6359325Z Verifica ser o Jboss já foi instalado ----------------------------------- 0.53s
2026-11-30T17:26:38.6359828Z reload systemctl -------------------------------------------------------- 0.42s
2026-11-30T17:26:38.6360387Z Get path of deploy ------------------------------------------------------ 0.40s
2026-11-30T17:26:38.6360877Z Verifica se /opt/jboss-eap/standalone/configuration/custom-deploy.sh existe --- 0.27s
2026-11-30T17:26:38.6361638Z set package_urls -------------------------------------------------------- 0.07s
2026-11-30T17:26:38.6362293Z Deploy do pacote Local (com custom-deploy, sem notify) ------------------ 0.06s
2026-11-30T17:26:38.6362596Z (custom) Executa shell customizada do deploy (servidor parado) ---------- 0.05s
2026-11-30T17:26:38.6362828Z (custom) Procura marcadores antigos do scanner em deployments/ ---------- 0.05s
2026-11-30T17:26:38.6363069Z (custom) Para o JBoss antes de manipular deployments/ ------------------- 0.05s
2026-11-30T17:26:38.6363295Z (custom) Sobe o JBoss (start unico, estado final consolidado) ----------- 0.04s
2026-11-30T17:26:38.6363532Z (custom) Remove marcadores antigos do scanner --------------------------- 0.02s
2026-11-30T17:26:38.6363690Z Playbook run took 0 days, 0 hours, 0 minutes, 16 seconds
2026-11-30T17:26:38.7056540Z ##[section]Finishing: Deploy Pacote no JBOSS




2026-11-30T17:26:38.7080446Z ##[section]Starting: Check Deployments [JBOSS]
2026-11-30T17:26:38.7083589Z ==============================================================================
2026-11-30T17:26:38.7083678Z Task         : Bash
2026-11-30T17:26:38.7083722Z Description  : Run a Bash script on macOS, Linux, or Windows
2026-11-30T17:26:38.7083793Z Version      : 3.227.0
2026-11-30T17:26:38.7083836Z Author       : Microsoft Corporation
2026-11-30T17:26:38.7083885Z Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/utility/bash
2026-11-30T17:26:38.7083966Z ==============================================================================
2026-11-30T17:26:39.6877275Z Generating script.
2026-11-30T17:26:39.6886348Z Script contents:
2026-11-30T17:26:39.6887130Z ansible-playbook /opt/ads-agent/_work/r18544/a/esteira-jboss-vm-v2/site.yml --tags check_deployments -e sistema_ambiente=des -e sistema_nome=sirta-legado-esteira -e site=ctc_nprd
2026-11-30T17:26:39.6892034Z ========================== Starting Command Output ===========================
2026-11-30T17:26:39.6900927Z [command]/bin/bash /opt/ads-agent/_work/_temp/cadfb180-66d6-4747-adb7-b9e2d3424616.sh
2026-11-30T17:26:41.9513565Z 
2026-11-30T17:26:41.9514113Z PLAY [local] *******************************************************************
2026-11-30T17:26:41.9828924Z 
2026-11-30T17:26:41.9829439Z PLAY [Configurando o DNS] ******************************************************
2026-11-30T17:26:42.1972980Z 
2026-11-30T17:26:42.1973452Z PLAY [local] *******************************************************************
2026-11-30T17:26:42.2009201Z 
2026-11-30T17:26:42.2009827Z PLAY [Verificando serviços] ****************************************************
2026-11-30T17:26:42.2100646Z 
2026-11-30T17:26:42.2101409Z PLAY [Configuração LDAP] *******************************************************
2026-11-30T17:26:42.2143350Z [WARNING]: Found variable using reserved name: when
2026-11-30T17:26:42.2147121Z 
2026-11-30T17:26:42.2147469Z PLAY [jboss] *******************************************************************
2026-11-30T17:26:42.2546660Z 
2026-11-30T17:26:42.2547245Z PLAY [Stack Jboss] *************************************************************
2026-11-30T17:26:42.2773539Z Monday 30 November 2026  14:26:42 -0300 (0:00:00.387)       0:00:00.388 ******* 
2026-11-30T17:26:42.7916309Z 
2026-11-30T17:26:42.7917008Z TASK [Verifica ser o Jboss já foi instalado] ***********************************
2026-11-30T17:26:42.7917201Z [DEPRECATION WARNING]: Distribution rhel 9.9 on host 
2026-11-30T17:26:42.7917430Z caddeapllx2898.agil.nprd.caixa.gov.br should use /usr/libexec/platform-python, 
2026-11-30T17:26:42.7917600Z but is using /usr/bin/python for backward compatibility with prior Ansible 
2026-11-30T17:26:42.7917766Z releases. A future Ansible release will default to using the discovered 
2026-11-30T17:26:42.7917928Z platform python for this host. See https://docs.ansible.com/ansible/2.9/referen
2026-11-30T17:26:42.7918089Z ce_appendices/interpreter_discovery.html for more information. This feature 
2026-11-30T17:26:42.7918321Z will be removed in version 2.12. Deprecation warnings can be disabled by 
2026-11-30T17:26:42.7921500Z setting deprecation_warnings=False in ansible.cfg.
2026-11-30T17:26:42.7921685Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br]
2026-11-30T17:26:42.7944810Z 
2026-11-30T17:26:42.7945192Z PLAY [jboss] *******************************************************************
2026-11-30T17:26:42.7993853Z 
2026-11-30T17:26:42.7994396Z PLAY [jboss] *******************************************************************
2026-11-30T17:26:42.8039257Z 
2026-11-30T17:26:42.8039753Z PLAY [jboss] *******************************************************************
2026-11-30T17:26:42.8069648Z 
2026-11-30T17:26:42.8069952Z PLAY [Copiando deployments adicionais] *****************************************
2026-11-30T17:26:42.8096020Z 
2026-11-30T17:26:42.8096247Z PLAY [Copiando modules adicionais] *********************************************
2026-11-30T17:26:42.8123658Z 
2026-11-30T17:26:42.8124351Z PLAY [jboss] *******************************************************************
2026-11-30T17:26:42.8161152Z 
2026-11-30T17:26:42.8161554Z PLAY [jboss] *******************************************************************
2026-11-30T17:26:42.8190970Z 
2026-11-30T17:26:42.8191264Z PLAY [jboss] *******************************************************************
2026-11-30T17:26:42.8235580Z Monday 30 November 2026  14:26:42 -0300 (0:00:00.546)       0:00:00.934 ******* 
2026-11-30T17:26:43.2288368Z 
2026-11-30T17:26:43.2289251Z TASK [Wait for Jboss Management port] ******************************************
2026-11-30T17:26:43.2290082Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br]
2026-11-30T17:26:43.2338827Z Monday 30 November 2026  14:26:43 -0300 (0:00:00.410)       0:00:01.344 ******* 
2026-11-30T17:26:44.1421859Z FAILED - RETRYING: Check if Jboss is Running (120 retries left).
2026-11-30T17:26:49.5070445Z 
2026-11-30T17:26:49.5070977Z TASK [Check if Jboss is Running] ***********************************************
2026-11-30T17:26:49.5071165Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br]
2026-11-30T17:26:49.5102373Z Monday 30 November 2026  14:26:49 -0300 (0:00:06.276)       0:00:07.621 ******* 
2026-11-30T17:26:49.9249093Z FAILED - RETRYING: Check Deployment details looking for status OK (60 retries left).
2026-11-30T17:26:55.3159092Z FAILED - RETRYING: Check Deployment details looking for status OK (59 retries left).
2026-11-30T17:27:00.6766859Z FAILED - RETRYING: Check Deployment details looking for status OK (58 retries left).
2026-11-30T17:27:06.0407387Z FAILED - RETRYING: Check Deployment details looking for status OK (57 retries left).
2026-11-30T17:27:11.5024074Z FAILED - RETRYING: Check Deployment details looking for status OK (56 retries left).
2026-11-30T17:27:16.8567946Z FAILED - RETRYING: Check Deployment details looking for status OK (55 retries left).
2026-11-30T17:27:22.2417432Z FAILED - RETRYING: Check Deployment details looking for status OK (54 retries left).
2026-11-30T17:27:27.6287421Z FAILED - RETRYING: Check Deployment details looking for status OK (53 retries left).
2026-11-30T17:27:32.9922413Z FAILED - RETRYING: Check Deployment details looking for status OK (52 retries left).
2026-11-30T17:27:38.3501086Z FAILED - RETRYING: Check Deployment details looking for status OK (51 retries left).
2026-11-30T17:27:43.7194758Z FAILED - RETRYING: Check Deployment details looking for status OK (50 retries left).
2026-11-30T17:27:49.0796915Z FAILED - RETRYING: Check Deployment details looking for status OK (49 retries left).
2026-11-30T17:27:54.4262773Z FAILED - RETRYING: Check Deployment details looking for status OK (48 retries left).
2026-11-30T17:27:59.7904465Z FAILED - RETRYING: Check Deployment details looking for status OK (47 retries left).
2026-11-30T17:28:05.1587009Z FAILED - RETRYING: Check Deployment details looking for status OK (46 retries left).
2026-11-30T17:28:10.7978470Z FAILED - RETRYING: Check Deployment details looking for status OK (45 retries left).
2026-11-30T17:28:16.1769330Z FAILED - RETRYING: Check Deployment details looking for status OK (44 retries left).
2026-11-30T17:28:21.5322510Z FAILED - RETRYING: Check Deployment details looking for status OK (43 retries left).
2026-11-30T17:28:26.8885128Z FAILED - RETRYING: Check Deployment details looking for status OK (42 retries left).
2026-11-30T17:28:32.2690577Z FAILED - RETRYING: Check Deployment details looking for status OK (41 retries left).
2026-11-30T17:28:37.6241775Z FAILED - RETRYING: Check Deployment details looking for status OK (40 retries left).
2026-11-30T17:28:42.9838551Z FAILED - RETRYING: Check Deployment details looking for status OK (39 retries left).
2026-11-30T17:28:48.3699452Z FAILED - RETRYING: Check Deployment details looking for status OK (38 retries left).
2026-11-30T17:28:53.7198637Z FAILED - RETRYING: Check Deployment details looking for status OK (37 retries left).
2026-11-30T17:28:59.0751161Z FAILED - RETRYING: Check Deployment details looking for status OK (36 retries left).
2026-11-30T17:29:04.4507935Z FAILED - RETRYING: Check Deployment details looking for status OK (35 retries left).
2026-11-30T17:29:09.7996309Z FAILED - RETRYING: Check Deployment details looking for status OK (34 retries left).
2026-11-30T17:29:15.1569503Z FAILED - RETRYING: Check Deployment details looking for status OK (33 retries left).
2026-11-30T17:29:20.5557162Z FAILED - RETRYING: Check Deployment details looking for status OK (32 retries left).
2026-11-30T17:29:25.9249682Z FAILED - RETRYING: Check Deployment details looking for status OK (31 retries left).
2026-11-30T17:29:31.3186965Z FAILED - RETRYING: Check Deployment details looking for status OK (30 retries left).
2026-11-30T17:29:36.6854965Z FAILED - RETRYING: Check Deployment details looking for status OK (29 retries left).
2026-11-30T17:29:42.0855645Z FAILED - RETRYING: Check Deployment details looking for status OK (28 retries left).
2026-11-30T17:29:47.4439347Z FAILED - RETRYING: Check Deployment details looking for status OK (27 retries left).
2026-11-30T17:29:52.8251885Z FAILED - RETRYING: Check Deployment details looking for status OK (26 retries left).
2026-11-30T17:29:58.1826364Z FAILED - RETRYING: Check Deployment details looking for status OK (25 retries left).
2026-11-30T17:30:03.6183138Z FAILED - RETRYING: Check Deployment details looking for status OK (24 retries left).
2026-11-30T17:30:11.0808991Z FAILED - RETRYING: Check Deployment details looking for status OK (23 retries left).
2026-11-30T17:30:16.7880381Z FAILED - RETRYING: Check Deployment details looking for status OK (22 retries left).
2026-11-30T17:30:22.4037804Z FAILED - RETRYING: Check Deployment details looking for status OK (21 retries left).
2026-11-30T17:30:27.8833654Z FAILED - RETRYING: Check Deployment details looking for status OK (20 retries left).
2026-11-30T17:30:33.4215916Z FAILED - RETRYING: Check Deployment details looking for status OK (19 retries left).
2026-11-30T17:30:38.8843910Z FAILED - RETRYING: Check Deployment details looking for status OK (18 retries left).
2026-11-30T17:30:44.3216762Z FAILED - RETRYING: Check Deployment details looking for status OK (17 retries left).
2026-11-30T17:30:49.7612704Z FAILED - RETRYING: Check Deployment details looking for status OK (16 retries left).
2026-11-30T17:30:55.1738144Z FAILED - RETRYING: Check Deployment details looking for status OK (15 retries left).
2026-11-30T17:31:00.8865295Z FAILED - RETRYING: Check Deployment details looking for status OK (14 retries left).
2026-11-30T17:31:06.3686372Z FAILED - RETRYING: Check Deployment details looking for status OK (13 retries left).
2026-11-30T17:31:11.7616469Z FAILED - RETRYING: Check Deployment details looking for status OK (12 retries left).
2026-11-30T17:31:17.1279584Z FAILED - RETRYING: Check Deployment details looking for status OK (11 retries left).
2026-11-30T17:31:22.5772227Z FAILED - RETRYING: Check Deployment details looking for status OK (10 retries left).
2026-11-30T17:31:27.9661681Z FAILED - RETRYING: Check Deployment details looking for status OK (9 retries left).
2026-11-30T17:31:33.6205989Z FAILED - RETRYING: Check Deployment details looking for status OK (8 retries left).
2026-11-30T17:31:39.0263259Z FAILED - RETRYING: Check Deployment details looking for status OK (7 retries left).
2026-11-30T17:31:44.4186133Z FAILED - RETRYING: Check Deployment details looking for status OK (6 retries left).
2026-11-30T17:31:49.7691422Z FAILED - RETRYING: Check Deployment details looking for status OK (5 retries left).
2026-11-30T17:31:55.1303424Z FAILED - RETRYING: Check Deployment details looking for status OK (4 retries left).
2026-11-30T17:32:00.5098045Z FAILED - RETRYING: Check Deployment details looking for status OK (3 retries left).
2026-11-30T17:32:05.8717248Z FAILED - RETRYING: Check Deployment details looking for status OK (2 retries left).
2026-11-30T17:32:11.3598301Z FAILED - RETRYING: Check Deployment details looking for status OK (1 retries left).
2026-11-30T17:32:16.7179435Z 
2026-11-30T17:32:16.7180080Z TASK [Check Deployment details looking for status OK] **************************
2026-11-30T17:32:16.7185825Z fatal: [caddeapllx2898.agil.nprd.caixa.gov.br]: FAILED! => {"attempts": 60, "changed": false, "connection": "close", "content": "{\"outcome\" : \"success\", \"result\" : {\"sirta-ear.ear\" : {\"content\" : [{\"hash\" : { \"BYTES_VALUE\" : \"qHz3jv2PZPZdrv4W9E59jQ+UCik=\" }}], \"disabled-time\" : null, \"disabled-timestamp\" : null, \"enabled\" : true, \"enabled-time\" : 1796059594892, \"enabled-timestamp\" : \"2026-11-30 14:26:34,892 BRT\", \"managed\" : true, \"name\" : \"sirta-ear.ear\", \"owner\" : [{ \"subsystem\" : \"deployment-scanner\" },{ \"scanner\" : \"default\" }], \"persistent\" : false, \"runtime-name\" : \"sirta-ear.ear\", \"status\" : \"FAILED\", \"subdeployment\" : {\"sirta-web-06.68.01.04.war\" : null, \"sirta-api-06.68.01.04.war\" : null, \"sirta-api-tarifa-06.68.01.04.war\" : null, \"sirta-api-pix-06.68.01.04.war\" : null, \"sirta-api-ura-06.68.01.04.war\" : null, \"sirta-ejb-06.68.01.04.jar\" : null, \"sibar-ejb-06.68.01.04.jar\" : null}, \"subsystem\" : {\"logging\" : null}}}}", "content_encoding": "identity", "content_length": "809", "content_type": "application/json; charset=utf-8", "cookies": {}, "cookies_string": "", "date": "Mon, 30 Nov 2026 17:32:16 GMT", "elapsed": 0, "json": {"outcome": "success", "result": {"sirta-ear.ear": {"content": [{"hash": {"BYTES_VALUE": "qHz3jv2PZPZdrv4W9E59jQ+UCik="}}], "disabled-time": null, "disabled-timestamp": null, "enabled": true, "enabled-time": 1796059594892, "enabled-timestamp": "2026-11-30 14:26:34,892 BRT", "managed": true, "name": "sirta-ear.ear", "owner": [{"subsystem": "deployment-scanner"}, {"scanner": "default"}], "persistent": false, "runtime-name": "sirta-ear.ear", "status": "FAILED", "subdeployment": {"sibar-ejb-06.68.01.04.jar": null, "sirta-api-06.68.01.04.war": null, "sirta-api-pix-06.68.01.04.war": null, "sirta-api-tarifa-06.68.01.04.war": null, "sirta-api-ura-06.68.01.04.war": null, "sirta-ejb-06.68.01.04.jar": null, "sirta-web-06.68.01.04.war": null}, "subsystem": {"logging": null}}}}, "msg": "OK (809 bytes)", "redirected": false, "status": 200, "url": "http://10.116.202.84:9990/management/", "x_content_type_options": "nosniff", "x_frame_options": "SAMEORIGIN"}
2026-11-30T17:32:16.7218104Z Monday 30 November 2026  14:32:16 -0300 (0:05:27.211)       0:05:34.832 ******* 
2026-11-30T17:32:24.5918480Z 
2026-11-30T17:32:24.5919512Z TASK [systemd] *****************************************************************
2026-11-30T17:32:24.5919736Z changed: [caddeapllx2898.agil.nprd.caixa.gov.br]
2026-11-30T17:32:24.5961720Z Monday 30 November 2026  14:32:24 -0300 (0:00:07.874)       0:05:42.706 ******* 
2026-11-30T17:32:24.8751323Z 
2026-11-30T17:32:24.8751835Z TASK [Wait for Jboss Management port] ******************************************
2026-11-30T17:32:24.8751988Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br]
2026-11-30T17:32:24.8784574Z Monday 30 November 2026  14:32:24 -0300 (0:00:00.282)       0:05:42.989 ******* 
2026-11-30T17:32:25.7971319Z FAILED - RETRYING: Check if Jboss is Running (120 retries left).
2026-11-30T17:32:31.2492922Z FAILED - RETRYING: Check if Jboss is Running (119 retries left).
2026-11-30T17:32:36.6183862Z 
2026-11-30T17:32:36.6184406Z TASK [Check if Jboss is Running] ***********************************************
2026-11-30T17:32:36.6184689Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br]
2026-11-30T17:32:36.6215264Z Monday 30 November 2026  14:32:36 -0300 (0:00:11.743)       0:05:54.732 ******* 
2026-11-30T17:32:37.0463208Z FAILED - RETRYING: Check Deployment details looking for status OK (60 retries left).
2026-11-30T17:32:42.6503397Z FAILED - RETRYING: Check Deployment details looking for status OK (59 retries left).
2026-11-30T17:32:48.0297198Z FAILED - RETRYING: Check Deployment details looking for status OK (58 retries left).
2026-11-30T17:32:53.3979085Z FAILED - RETRYING: Check Deployment details looking for status OK (57 retries left).
2026-11-30T17:32:58.7503369Z FAILED - RETRYING: Check Deployment details looking for status OK (56 retries left).
2026-11-30T17:33:04.1351355Z FAILED - RETRYING: Check Deployment details looking for status OK (55 retries left).
2026-11-30T17:33:09.5133154Z FAILED - RETRYING: Check Deployment details looking for status OK (54 retries left).
2026-11-30T17:33:14.8704491Z FAILED - RETRYING: Check Deployment details looking for status OK (53 retries left).
2026-11-30T17:33:20.2641818Z FAILED - RETRYING: Check Deployment details looking for status OK (52 retries left).
2026-11-30T17:33:25.6213869Z FAILED - RETRYING: Check Deployment details looking for status OK (51 retries left).
2026-11-30T17:33:30.9856680Z FAILED - RETRYING: Check Deployment details looking for status OK (50 retries left).
2026-11-30T17:33:36.3532377Z FAILED - RETRYING: Check Deployment details looking for status OK (49 retries left).
2026-11-30T17:33:41.7181177Z FAILED - RETRYING: Check Deployment details looking for status OK (48 retries left).
2026-11-30T17:33:47.0737214Z FAILED - RETRYING: Check Deployment details looking for status OK (47 retries left).
2026-11-30T17:33:52.4750342Z FAILED - RETRYING: Check Deployment details looking for status OK (46 retries left).
2026-11-30T17:33:57.8290486Z FAILED - RETRYING: Check Deployment details looking for status OK (45 retries left).
2026-11-30T17:34:03.5003672Z FAILED - RETRYING: Check Deployment details looking for status OK (44 retries left).
2026-11-30T17:34:08.8667481Z FAILED - RETRYING: Check Deployment details looking for status OK (43 retries left).
2026-11-30T17:34:14.2224560Z FAILED - RETRYING: Check Deployment details looking for status OK (42 retries left).
2026-11-30T17:34:19.5981384Z FAILED - RETRYING: Check Deployment details looking for status OK (41 retries left).
2026-11-30T17:34:24.9649241Z FAILED - RETRYING: Check Deployment details looking for status OK (40 retries left).
2026-11-30T17:34:30.3323169Z FAILED - RETRYING: Check Deployment details looking for status OK (39 retries left).
2026-11-30T17:34:35.6883838Z FAILED - RETRYING: Check Deployment details looking for status OK (38 retries left).
2026-11-30T17:34:41.0522719Z FAILED - RETRYING: Check Deployment details looking for status OK (37 retries left).
2026-11-30T17:34:46.4026842Z FAILED - RETRYING: Check Deployment details looking for status OK (36 retries left).
2026-11-30T17:34:51.7800176Z FAILED - RETRYING: Check Deployment details looking for status OK (35 retries left).
2026-11-30T17:34:57.1641358Z FAILED - RETRYING: Check Deployment details looking for status OK (34 retries left).
2026-11-30T17:35:02.8141527Z FAILED - RETRYING: Check Deployment details looking for status OK (33 retries left).
2026-11-30T17:35:08.2479064Z FAILED - RETRYING: Check Deployment details looking for status OK (32 retries left).
2026-11-30T17:35:13.7423448Z FAILED - RETRYING: Check Deployment details looking for status OK (31 retries left).
2026-11-30T17:35:19.1462207Z FAILED - RETRYING: Check Deployment details looking for status OK (30 retries left).
2026-11-30T17:35:24.5623084Z FAILED - RETRYING: Check Deployment details looking for status OK (29 retries left).
2026-11-30T17:35:30.0575757Z FAILED - RETRYING: Check Deployment details looking for status OK (28 retries left).
2026-11-30T17:35:35.4941022Z FAILED - RETRYING: Check Deployment details looking for status OK (27 retries left).
2026-11-30T17:35:40.8858877Z FAILED - RETRYING: Check Deployment details looking for status OK (26 retries left).
2026-11-30T17:35:46.3390994Z FAILED - RETRYING: Check Deployment details looking for status OK (25 retries left).
2026-11-30T17:35:51.7146135Z FAILED - RETRYING: Check Deployment details looking for status OK (24 retries left).
2026-11-30T17:35:57.0715491Z FAILED - RETRYING: Check Deployment details looking for status OK (23 retries left).
2026-11-30T17:36:02.8379775Z FAILED - RETRYING: Check Deployment details looking for status OK (22 retries left).
2026-11-30T17:36:08.2114182Z FAILED - RETRYING: Check Deployment details looking for status OK (21 retries left).
2026-11-30T17:36:13.6699096Z FAILED - RETRYING: Check Deployment details looking for status OK (20 retries left).
2026-11-30T17:36:19.0450829Z FAILED - RETRYING: Check Deployment details looking for status OK (19 retries left).
2026-11-30T17:36:24.4249680Z FAILED - RETRYING: Check Deployment details looking for status OK (18 retries left).
2026-11-30T17:36:29.7870695Z FAILED - RETRYING: Check Deployment details looking for status OK (17 retries left).
2026-11-30T17:36:35.1600064Z FAILED - RETRYING: Check Deployment details looking for status OK (16 retries left).
2026-11-30T17:36:40.5333551Z FAILED - RETRYING: Check Deployment details looking for status OK (15 retries left).
2026-11-30T17:36:45.8855834Z FAILED - RETRYING: Check Deployment details looking for status OK (14 retries left).
2026-11-30T17:36:51.3105865Z FAILED - RETRYING: Check Deployment details looking for status OK (13 retries left).
2026-11-30T17:36:56.6676423Z FAILED - RETRYING: Check Deployment details looking for status OK (12 retries left).
2026-11-30T17:37:02.0633788Z FAILED - RETRYING: Check Deployment details looking for status OK (11 retries left).
2026-11-30T17:37:07.4336884Z FAILED - RETRYING: Check Deployment details looking for status OK (10 retries left).
2026-11-30T17:37:12.7898692Z FAILED - RETRYING: Check Deployment details looking for status OK (9 retries left).
2026-11-30T17:37:18.1442234Z FAILED - RETRYING: Check Deployment details looking for status OK (8 retries left).
2026-11-30T17:37:23.5109729Z FAILED - RETRYING: Check Deployment details looking for status OK (7 retries left).
2026-11-30T17:37:28.8643307Z FAILED - RETRYING: Check Deployment details looking for status OK (6 retries left).
2026-11-30T17:37:34.2215434Z FAILED - RETRYING: Check Deployment details looking for status OK (5 retries left).
2026-11-30T17:37:37.2564784Z ##[error]The operation was canceled.
2026-11-30T17:37:37.2567637Z ##[section]Finishing: Check Deployments [JBOSS]
