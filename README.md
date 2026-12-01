2026-12-01T12:42:21.4267579Z ##[section]Starting: Deploy Pacote no JBOSS
2026-12-01T12:42:21.4271090Z ==============================================================================
2026-12-01T12:42:21.4271170Z Task         : Bash
2026-12-01T12:42:21.4271214Z Description  : Run a Bash script on macOS, Linux, or Windows
2026-12-01T12:42:21.4271287Z Version      : 3.227.0
2026-12-01T12:42:21.4271331Z Author       : Microsoft Corporation
2026-12-01T12:42:21.4271381Z Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/utility/bash
2026-12-01T12:42:21.4271463Z ==============================================================================
2026-12-01T12:42:22.3677053Z Generating script.
2026-12-01T12:42:22.3686398Z Script contents:
2026-12-01T12:42:22.3687795Z ansible-playbook /opt/ads-agent/_work/r16493/a/esteira-jboss-vm-v2/site.yml --tags deploy -e sistema_ambiente=des -e quantidade_vm=$(quantidade_vm) -e url_deploy="`echo "http://binario.caixa:8081/repository/snapshots/sirta-ear/sirta-ear/06.68.01.04-SNAPSHOT/sirta-ear-06.68.01.04-20261130.143448-1.ear" | tr -d "\'"`" -e package_path=/opt/ads-agent/_work/r16493/a/binario/`basename http://binario.caixa:8081/repository/snapshots/sirta-ear/sirta-ear/06.68.01.04-SNAPSHOT/sirta-ear-06.68.01.04-20261130.143448-1.ear` -e package_hash=$(HASH_BUILD) -e http_context_default=sirta-web -e site=ctc_nprd
2026-12-01T12:42:22.3691543Z ========================== Starting Command Output ===========================
2026-12-01T12:42:22.3700606Z [command]/bin/bash /opt/ads-agent/_work/_temp/9a14ab73-7ea7-416a-9289-e134961e51d4.sh
2026-12-01T12:42:22.3785799Z /opt/ads-agent/_work/_temp/9a14ab73-7ea7-416a-9289-e134961e51d4.sh: line 1: quantidade_vm: comando não encontrado
2026-12-01T12:42:22.3857859Z /opt/ads-agent/_work/_temp/9a14ab73-7ea7-416a-9289-e134961e51d4.sh: line 1: HASH_BUILD: comando não encontrado
2026-12-01T12:42:24.8114741Z 
2026-12-01T12:42:24.8115602Z PLAY [local] *******************************************************************
2026-12-01T12:42:24.8441797Z 
2026-12-01T12:42:24.8442584Z PLAY [Configurando o DNS] ******************************************************
2026-12-01T12:42:25.0566253Z 
2026-12-01T12:42:25.0566786Z PLAY [local] *******************************************************************
2026-12-01T12:42:25.0603394Z 
2026-12-01T12:42:25.0603795Z PLAY [Verificando serviços] ****************************************************
2026-12-01T12:42:25.0700338Z 
2026-12-01T12:42:25.0701065Z PLAY [Configuração LDAP] *******************************************************
2026-12-01T12:42:25.0745359Z [WARNING]: Found variable using reserved name: when
2026-12-01T12:42:25.0751711Z 
2026-12-01T12:42:25.0752596Z PLAY [jboss] *******************************************************************
2026-12-01T12:42:25.1144752Z 
2026-12-01T12:42:25.1145247Z PLAY [Stack Jboss] *************************************************************
2026-12-01T12:42:25.1383216Z Tuesday 01 December 2026  09:42:25 -0300 (0:00:00.389)       0:00:00.389 ****** 
2026-12-01T12:42:25.6844891Z 
2026-12-01T12:42:25.6846108Z TASK [Verifica ser o Jboss já foi instalado] ***********************************
2026-12-01T12:42:25.6847753Z [DEPRECATION WARNING]: Distribution rhel 9.9 on host 
2026-12-01T12:42:25.6848149Z caddeapllx2898.agil.nprd.caixa.gov.br should use /usr/libexec/platform-python, 
2026-12-01T12:42:25.6848328Z but is using /usr/bin/python for backward compatibility with prior Ansible 
2026-12-01T12:42:25.6848507Z releases. A future Ansible release will default to using the discovered 
2026-12-01T12:42:25.6848793Z platform python for this host. See https://docs.ansible.com/ansible/2.9/referen
2026-12-01T12:42:25.6849156Z ce_appendices/interpreter_discovery.html for more information. This feature 
2026-12-01T12:42:25.6849399Z will be removed in version 2.12. Deprecation warnings can be disabled by 
2026-12-01T12:42:25.6849550Z setting deprecation_warnings=False in ansible.cfg.
2026-12-01T12:42:25.6855875Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br]
2026-12-01T12:42:25.6881334Z 
2026-12-01T12:42:25.6881864Z PLAY [jboss] *******************************************************************
2026-12-01T12:42:25.6934266Z 
2026-12-01T12:42:25.6934566Z PLAY [jboss] *******************************************************************
2026-12-01T12:42:25.6977497Z 
2026-12-01T12:42:25.6977823Z PLAY [jboss] *******************************************************************
2026-12-01T12:42:25.7002682Z 
2026-12-01T12:42:25.7002975Z PLAY [Copiando deployments adicionais] *****************************************
2026-12-01T12:42:25.7033184Z 
2026-12-01T12:42:25.7033370Z PLAY [Copiando modules adicionais] *********************************************
2026-12-01T12:42:25.7061978Z 
2026-12-01T12:42:25.7062296Z PLAY [jboss] *******************************************************************
2026-12-01T12:42:25.7103689Z 
2026-12-01T12:42:25.7104154Z PLAY [jboss] *******************************************************************
2026-12-01T12:42:25.7149779Z Tuesday 01 December 2026  09:42:25 -0300 (0:00:00.576)       0:00:00.966 ****** 
2026-12-01T12:42:26.7883472Z 
2026-12-01T12:42:26.7884489Z TASK [Gathering Facts] *********************************************************
2026-12-01T12:42:26.7884706Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br]
2026-12-01T12:42:26.8059243Z Tuesday 01 December 2026  09:42:26 -0300 (0:00:01.090)       0:00:02.057 ****** 
2026-12-01T12:42:27.2398760Z 
2026-12-01T12:42:27.2399304Z TASK [Get path of deploy] ******************************************************
2026-12-01T12:42:27.2399877Z changed: [caddeapllx2898.agil.nprd.caixa.gov.br] => (item=http://binario.caixa:8081/repository/snapshots/sirta-ear/sirta-ear/06.68.01.04-SNAPSHOT/sirta-ear-06.68.01.04-20261130.143448-1.ear)
2026-12-01T12:42:27.2532967Z Tuesday 01 December 2026  09:42:27 -0300 (0:00:00.447)       0:00:02.504 ****** 
2026-12-01T12:42:27.3120867Z 
2026-12-01T12:42:27.3121407Z TASK [set package_urls] ********************************************************
2026-12-01T12:42:27.3121585Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br]
2026-12-01T12:42:27.3249689Z Tuesday 01 December 2026  09:42:27 -0300 (0:00:00.071)       0:00:02.576 ****** 
2026-12-01T12:42:28.0829114Z 
2026-12-01T12:42:28.0830089Z TASK [reload systemctl] ********************************************************
2026-12-01T12:42:28.0830349Z changed: [caddeapllx2898.agil.nprd.caixa.gov.br]
2026-12-01T12:42:28.1028372Z Tuesday 01 December 2026  09:42:28 -0300 (0:00:00.777)       0:00:03.353 ****** 
2026-12-01T12:42:28.7444235Z 
2026-12-01T12:42:28.7445174Z TASK [Verifica se o package existe (no controller)] ****************************
2026-12-01T12:42:28.7445669Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br] => (item=/opt/ads-agent/_work/r16493/a/binario/sirta-ear-06.68.01.04-20261130.143448-1.ear)
2026-12-01T12:42:28.7603343Z Tuesday 01 December 2026  09:42:28 -0300 (0:00:00.657)       0:00:04.011 ****** 
2026-12-01T12:42:29.0554519Z 
2026-12-01T12:42:29.0555269Z TASK [Verifica se /opt/jboss-eap/standalone/configuration/custom-deploy.sh existe] ***
2026-12-01T12:42:29.0555444Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br]
2026-12-01T12:42:29.0682795Z Tuesday 01 December 2026  09:42:29 -0300 (0:00:00.308)       0:00:04.319 ****** 
2026-12-01T12:42:29.9414355Z 
2026-12-01T12:42:29.9415083Z TASK [Para o Apache (httpd-eap) durante a janela de deploy (fail-safe)] ********
2026-12-01T12:42:29.9415264Z changed: [caddeapllx2898.agil.nprd.caixa.gov.br]
2026-12-01T12:42:29.9571650Z Tuesday 01 December 2026  09:42:29 -0300 (0:00:00.888)       0:00:05.208 ****** 
2026-12-01T12:42:30.0121189Z Tuesday 01 December 2026  09:42:30 -0300 (0:00:00.054)       0:00:05.263 ****** 
2026-12-01T12:42:30.0665045Z Tuesday 01 December 2026  09:42:30 -0300 (0:00:00.054)       0:00:05.317 ****** 
2026-12-01T12:42:30.0913881Z Tuesday 01 December 2026  09:42:30 -0300 (0:00:00.024)       0:00:05.342 ****** 
2026-12-01T12:42:31.2081840Z 
2026-12-01T12:42:31.2082484Z TASK [Deploy do pacote Local] **************************************************
2026-12-01T12:42:31.2082949Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br] => (item=/opt/ads-agent/_work/r16493/a/binario/sirta-ear-06.68.01.04-20261130.143448-1.ear)
2026-12-01T12:42:31.2221092Z Tuesday 01 December 2026  09:42:31 -0300 (0:00:01.130)       0:00:06.473 ****** 
2026-12-01T12:42:31.2803398Z Tuesday 01 December 2026  09:42:31 -0300 (0:00:00.057)       0:00:06.531 ****** 
2026-12-01T12:42:31.3320935Z Tuesday 01 December 2026  09:42:31 -0300 (0:00:00.051)       0:00:06.583 ****** 
2026-12-01T12:42:31.3739135Z 
2026-12-01T12:42:31.3739647Z PLAY [jboss] *******************************************************************
2026-12-01T12:42:31.3785667Z 
2026-12-01T12:42:31.3785823Z PLAY [jboss] *******************************************************************
2026-12-01T12:42:31.3812916Z 
2026-12-01T12:42:31.3813168Z PLAY [jboss] *******************************************************************
2026-12-01T12:42:31.3838735Z 
2026-12-01T12:42:31.3838995Z PLAY [local] *******************************************************************
2026-12-01T12:42:31.3866948Z [WARNING]: Could not match supplied host pattern, ignoring: instance_restart
2026-12-01T12:42:31.3869912Z 
2026-12-01T12:42:31.3870079Z PLAY [instance_restart] ********************************************************
2026-12-01T12:42:31.3872649Z skipping: no hosts matched
2026-12-01T12:42:31.3875051Z [WARNING]: Could not match supplied host pattern, ignoring: machine_reboot
2026-12-01T12:42:31.3876674Z 
2026-12-01T12:42:31.3877026Z PLAY [machine_reboot] **********************************************************
2026-12-01T12:42:31.3877175Z skipping: no hosts matched
2026-12-01T12:42:31.3883037Z 
2026-12-01T12:42:31.3883180Z PLAY [local] *******************************************************************
2026-12-01T12:42:31.3909716Z [WARNING]: Could not match supplied host pattern, ignoring: instance_stop
2026-12-01T12:42:31.3911200Z 
2026-12-01T12:42:31.3911340Z PLAY [instance_stop] ***********************************************************
2026-12-01T12:42:31.3911484Z skipping: no hosts matched
2026-12-01T12:42:31.3914693Z 
2026-12-01T12:42:31.3914842Z PLAY [machine_reboot] **********************************************************
2026-12-01T12:42:31.3914981Z skipping: no hosts matched
2026-12-01T12:42:31.3920954Z 
2026-12-01T12:42:31.3921285Z PLAY [local] *******************************************************************
2026-12-01T12:42:31.3942526Z [WARNING]: Could not match supplied host pattern, ignoring: escopo_execucao
2026-12-01T12:42:31.3945544Z 
2026-12-01T12:42:31.3945792Z PLAY [Executar o Start do Sirot Connector no escopo definido] ******************
2026-12-01T12:42:31.3945936Z skipping: no hosts matched
2026-12-01T12:42:31.3954138Z 
2026-12-01T12:42:31.3954677Z PLAY [local] *******************************************************************
2026-12-01T12:42:31.3975809Z 
2026-12-01T12:42:31.3976003Z PLAY [Executar o Stop do Sirot Connector] **************************************
2026-12-01T12:42:31.3983133Z skipping: no hosts matched
2026-12-01T12:42:31.3983183Z 
2026-12-01T12:42:31.3983317Z PLAY [Configura TSM] ***********************************************************
2026-12-01T12:42:31.4010811Z 
2026-12-01T12:42:31.4011022Z PLAY [jboss] *******************************************************************
2026-12-01T12:42:31.4035786Z 
2026-12-01T12:42:31.4036521Z PLAY [Configura Control-M] *****************************************************
2026-12-01T12:42:31.4071784Z 
2026-12-01T12:42:31.4072204Z PLAY [jboss] *******************************************************************
2026-12-01T12:42:31.4114407Z 
2026-12-01T12:42:31.4115024Z PLAY [jboss] *******************************************************************
2026-12-01T12:42:31.4161687Z 
2026-12-01T12:42:31.4162155Z PLAY [jboss] *******************************************************************
2026-12-01T12:42:31.4204463Z 
2026-12-01T12:42:31.4205055Z PLAY [jboss] *******************************************************************
2026-12-01T12:42:31.4230016Z 
2026-12-01T12:42:31.4230557Z PLAY [jboss] *******************************************************************
2026-12-01T12:42:31.4257979Z 
2026-12-01T12:42:31.4258387Z PLAY [localhost] ***************************************************************
2026-12-01T12:42:31.4288085Z 
2026-12-01T12:42:31.4288459Z PLAY [jboss] *******************************************************************
2026-12-01T12:42:31.4349431Z 
2026-12-01T12:42:31.4349762Z PLAY [jboss] *******************************************************************
2026-12-01T12:42:31.4389272Z 
2026-12-01T12:42:31.4389544Z PLAY [jboss] *******************************************************************
2026-12-01T12:42:31.4425168Z 
2026-12-01T12:42:31.4426223Z PLAY RECAP *********************************************************************
2026-12-01T12:42:31.4426449Z caddeapllx2898.agil.nprd.caixa.gov.br : ok=9    changed=3    unreachable=0    failed=0    skipped=6    rescued=0    ignored=0   
2026-12-01T12:42:31.4426542Z 
2026-12-01T12:42:31.4427718Z Tuesday 01 December 2026  09:42:31 -0300 (0:00:00.110)       0:00:06.694 ****** 
2026-12-01T12:42:31.4428045Z =============================================================================== 
2026-12-01T12:42:31.4430468Z Deploy do pacote Local -------------------------------------------------- 1.13s
2026-12-01T12:42:31.4430909Z Gathering Facts --------------------------------------------------------- 1.09s
2026-12-01T12:42:31.4431155Z Para o Apache (httpd-eap) durante a janela de deploy (fail-safe) -------- 0.89s
2026-12-01T12:42:31.4431400Z reload systemctl -------------------------------------------------------- 0.78s
2026-12-01T12:42:31.4431626Z Verifica se o package existe (no controller) ---------------------------- 0.66s
2026-12-01T12:42:31.4431873Z Verifica ser o Jboss já foi instalado ----------------------------------- 0.58s
2026-12-01T12:42:31.4432091Z Get path of deploy ------------------------------------------------------ 0.45s
2026-12-01T12:42:31.4432323Z Verifica se /opt/jboss-eap/standalone/configuration/custom-deploy.sh existe --- 0.31s
2026-12-01T12:42:31.4432665Z (custom) Sobe o JBoss (start unico, estado final consolidado) ----------- 0.11s
2026-12-01T12:42:31.4432895Z set package_urls -------------------------------------------------------- 0.07s
2026-12-01T12:42:31.4433121Z Deploy do pacote Local (com custom-deploy, sem notify) ------------------ 0.06s
2026-12-01T12:42:31.4433340Z (custom) Para o JBoss antes de manipular deployments/ ------------------- 0.05s
2026-12-01T12:42:31.4433558Z (custom) Procura marcadores antigos do scanner em deployments/ ---------- 0.05s
2026-12-01T12:42:31.4433781Z (custom) Executa shell customizada do deploy (servidor parado) ---------- 0.05s
2026-12-01T12:42:31.4434001Z (custom) Remove marcadores antigos do scanner --------------------------- 0.02s
2026-12-01T12:42:31.4434496Z Playbook run took 0 days, 0 hours, 0 minutes, 6 seconds
2026-12-01T12:42:31.5149187Z ##[section]Finishing: Deploy Pacote no JBOSS




Skip to main content
projetos
/
Caixa
/
Pipelines
/
Releases
/
SIRTA-legado-esteira
/
SIRTA-legado-esteira-47
Search








SIRTA-legado-esteira

SIRTA-legado-esteira-47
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
Started: 01/12/2026, 09:37:41
Pool:
Release-Linux
·
Agent: cadsvaprlx072.intra.caixa.gov.br

9m 28s

Initialize job
·
succeeded
<1s

Pre-job: Download secure file
·
succeeded
1s

Pre-job: Download secure file
·
succeeded
1s

Download Artifacts
·
succeeded
1 warning
2s

Exportando as variáveis do arquivo Trust Store
·
succeeded
1s

Recupera VEC
·
succeeded
2s

VEC - Aferição
·
succeeded
1 warning
1s

Exportar variáveis NFS
·
succeeded
1s

Exportar variáveis Infrafácil
·
succeeded
1s

Alocando o IP (AlocaIP e Infradevops)
·
succeeded
25s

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

Install Terraform 1.3.5
·
succeeded
1s

Terraform init
·
succeeded
11s

Terraform validate
·
succeeded
2s

Terraform workspace
·
succeeded
1s

Terraform destroy
·
succeeded
1s

Terraform apply
·
succeeded
21s

Definir size como executado
·
succeeded
23s

Cadastrar Servidor no Satellite
·
1 error
20s
Bash exited with code '2'.

Valida Variáveis Obrigatórias
·
succeeded
<1s

Recuperando URL Pacote Nexus
·
succeeded
2s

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
1s

Valida XML JBOSS
·
succeeded
1s

Git clone https://devops.caixa/projetos/Infraestrutura/_git/esteira-logs
·
succeeded
1s

Cria Streams Graylog
·
succeeded
3s

Permissionamento LDAP
·
succeeded

20s

Configurando JBoss
·
succeeded
6s

Configurando Stack de Monitoração
·
1 error
20s
Bash exited with code '2'.

Configurando Logrotate
·
succeeded
10s

Configurando o Apache
·
succeeded
16s

Deploy Secure Files [JBOSS]
·
succeeded
8s

Deploy Config no JBOSS
·
succeeded
58s

Deploy Pacote no JBOSS
·
succeeded
10s

Check Deployments [JBOSS]
·
canceled
4m 38s
The operation was canceled.

Atualizando versão no PortalIF
·
skipped


Resumo da release
·
skipped


Finalize Job
·
succeeded
<1s
20 pipelines found

Select a release pipeline to view its releases

20 pipelines found

Select a release pipeline to view its releases

1 pipelines found

Select a release pipeline to view its releases

1 pipelines found

New size value 513

New size value 525

New size value 527

New size value 500

New size value 527

Row 2

Showing 26 deployments

Row 27

Row 27

Row 14

Row 2

