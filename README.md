2026-12-01T13:07:11.5277331Z ##[section]Starting: Configurando Stack de Monitoração
2026-12-01T13:07:11.5281965Z ==============================================================================
2026-12-01T13:07:11.5282055Z Task         : Bash
2026-12-01T13:07:11.5282101Z Description  : Run a Bash script on macOS, Linux, or Windows
2026-12-01T13:07:11.5282177Z Version      : 3.227.0
2026-12-01T13:07:11.5282224Z Author       : Microsoft Corporation
2026-12-01T13:07:11.5282277Z Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/utility/bash
2026-12-01T13:07:11.5282373Z ==============================================================================
2026-12-01T13:07:11.6650191Z Generating script.
2026-12-01T13:07:11.6663649Z ========================== Starting Command Output ===========================
2026-12-01T13:07:11.6672574Z [command]/bin/bash /opt/ads-agent/_work/_temp/b9b5a3b8-91b9-4d2b-bc57-c45129079101.sh
2026-12-01T13:07:11.6751634Z ++ echo _SIRTA-legado-esteira
2026-12-01T13:07:11.6752780Z ++ sed s/_//
2026-12-01T13:07:11.6777300Z + REPO=SIRTA-legado-esteira
2026-12-01T13:07:11.6781362Z ++ quantidade_vm
2026-12-01T13:07:11.6786101Z /opt/ads-agent/_work/_temp/b9b5a3b8-91b9-4d2b-bc57-c45129079101.sh: line 3: quantidade_vm: comando não encontrado
2026-12-01T13:07:11.6787776Z + ansible-playbook /opt/ads-agent/_work/r19890/a/esteira-jboss-vm-v2/site.yml --tags monitoracao --skip-tags jboss -e sistema_ambiente=des -e quantidade_vm= -e sistema_nome=sirta-legado-esteira -e default_working_directory_tfs=/opt/ads-agent/_work/r19890/a -e build_repository_name_tfs=SIRTA-legado-esteira -e centralizadora_desenvolvimento=7390 -e centralizadora_operacoes=7259 -e fields_site=BR -e site=ctc_nprd
2026-12-01T13:07:14.0881438Z 
2026-12-01T13:07:14.0882554Z PLAY [local] *******************************************************************
2026-12-01T13:07:14.1208340Z 
2026-12-01T13:07:14.1208893Z PLAY [Configurando o DNS] ******************************************************
2026-12-01T13:07:14.3504525Z 
2026-12-01T13:07:14.3505191Z PLAY [local] *******************************************************************
2026-12-01T13:07:14.3774345Z Tuesday 01 December 2026  10:07:14 -0300 (0:00:00.351)       0:00:00.351 ****** 
2026-12-01T13:07:15.2451183Z 
2026-12-01T13:07:15.2451808Z TASK [Loga OKD] ****************************************************************
2026-12-01T13:07:15.2452938Z changed: [127.0.0.1]
2026-12-01T13:07:15.2481226Z Tuesday 01 December 2026  10:07:15 -0300 (0:00:00.870)       0:00:01.222 ****** 
2026-12-01T13:07:16.8812482Z 
2026-12-01T13:07:16.8813001Z TASK [Cria ConfigMap Prometheus] ***********************************************
2026-12-01T13:07:16.8815166Z changed: [127.0.0.1]
2026-12-01T13:07:16.8846183Z Tuesday 01 December 2026  10:07:16 -0300 (0:00:01.636)       0:00:02.858 ****** 
2026-12-01T13:07:17.4634841Z 
2026-12-01T13:07:17.4635450Z TASK [Logout OKD] **************************************************************
2026-12-01T13:07:17.4635615Z changed: [127.0.0.1]
2026-12-01T13:07:17.4666498Z 
2026-12-01T13:07:17.4666928Z PLAY [Verificando serviços] ****************************************************
2026-12-01T13:07:17.4831658Z Tuesday 01 December 2026  10:07:17 -0300 (0:00:00.598)       0:00:03.457 ****** 
2026-12-01T13:07:18.4562976Z 
2026-12-01T13:07:18.4563705Z TASK [Gathering Facts] *********************************************************
2026-12-01T13:07:18.4568899Z [DEPRECATION WARNING]: Distribution rhel 9.9 on host 
2026-12-01T13:07:18.4569269Z caddeapllx2898.agil.nprd.caixa.gov.br should use /usr/libexec/platform-python, 
2026-12-01T13:07:18.4570124Z but is using /usr/bin/python for backward compatibility with prior Ansible 
2026-12-01T13:07:18.4570357Z releases. A future Ansible release will default to using the discovered 
2026-12-01T13:07:18.4570536Z platform python for this host. See https://docs.ansible.com/ansible/2.9/referen
2026-12-01T13:07:18.4570709Z ce_appendices/interpreter_discovery.html for more information. This feature 
2026-12-01T13:07:18.4570871Z will be removed in version 2.12. Deprecation warnings can be disabled by 
2026-12-01T13:07:18.4571326Z setting deprecation_warnings=False in ansible.cfg.
2026-12-01T13:07:18.4571475Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br]
2026-12-01T13:07:18.4773450Z Tuesday 01 December 2026  10:07:18 -0300 (0:00:00.993)       0:00:04.451 ****** 
2026-12-01T13:07:18.8838086Z 
2026-12-01T13:07:18.8838765Z TASK [Verifiando o jxm_exporter esta instalado] ********************************
2026-12-01T13:07:18.8840256Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br]
2026-12-01T13:07:18.8973062Z Tuesday 01 December 2026  10:07:18 -0300 (0:00:00.420)       0:00:04.871 ****** 
2026-12-01T13:07:18.9530315Z Tuesday 01 December 2026  10:07:18 -0300 (0:00:00.055)       0:00:04.927 ****** 
2026-12-01T13:07:19.0112885Z Tuesday 01 December 2026  10:07:19 -0300 (0:00:00.058)       0:00:04.985 ****** 
2026-12-01T13:07:19.0680217Z Tuesday 01 December 2026  10:07:19 -0300 (0:00:00.056)       0:00:05.042 ****** 
2026-12-01T13:07:19.4684329Z 
2026-12-01T13:07:19.4684867Z TASK [Criando o grupo do "node_exporter"] **************************************
2026-12-01T13:07:19.4685065Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br]
2026-12-01T13:07:19.4843735Z Tuesday 01 December 2026  10:07:19 -0300 (0:00:00.416)       0:00:05.458 ****** 
2026-12-01T13:07:19.9804126Z 
2026-12-01T13:07:19.9804689Z TASK [Criando o usuario "node_exporter" vinculado ao grupo "node_exporter"] ****
2026-12-01T13:07:19.9805157Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br]
2026-12-01T13:07:19.9943855Z Tuesday 01 December 2026  10:07:19 -0300 (0:00:00.510)       0:00:05.968 ****** 
2026-12-01T13:07:20.4046933Z 
2026-12-01T13:07:20.4047693Z TASK [Criar diretório node_exporter] *******************************************
2026-12-01T13:07:20.4047868Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br]
2026-12-01T13:07:20.4180067Z Tuesday 01 December 2026  10:07:20 -0300 (0:00:00.423)       0:00:06.392 ****** 
2026-12-01T13:07:30.9309913Z 
2026-12-01T13:07:30.9310869Z TASK [node_exporter : Copia o Node Exporter para o servidor] *******************
2026-12-01T13:07:30.9311548Z fatal: [caddeapllx2898.agil.nprd.caixa.gov.br]: FAILED! => {"changed": false, "dest": "/opt/node_exporter/node_exporter", "elapsed": 10, "gid": 0, "group": "root", "mode": "0755", "msg": "Request failed: <urlopen error timed out>", "owner": "root", "size": 18494531, "state": "file", "uid": 0, "url": "http://10.122.154.12/deploy/node_exporter"}
2026-12-01T13:07:30.9325899Z 
2026-12-01T13:07:30.9326294Z PLAY RECAP *********************************************************************
2026-12-01T13:07:30.9326983Z 127.0.0.1                  : ok=3    changed=3    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0   
2026-12-01T13:07:30.9327424Z caddeapllx2898.agil.nprd.caixa.gov.br : ok=5    changed=0    unreachable=0    failed=1    skipped=3    rescued=0    ignored=0   
2026-12-01T13:07:30.9327591Z 
2026-12-01T13:07:30.9328188Z Tuesday 01 December 2026  10:07:30 -0300 (0:00:10.515)       0:00:16.907 ****** 
2026-12-01T13:07:30.9328480Z =============================================================================== 
2026-12-01T13:07:30.9329249Z node_exporter : Copia o Node Exporter para o servidor ------------------ 10.52s
2026-12-01T13:07:30.9329615Z Cria ConfigMap Prometheus ----------------------------------------------- 1.64s
2026-12-01T13:07:30.9329991Z Gathering Facts --------------------------------------------------------- 0.99s
2026-12-01T13:07:30.9330341Z Loga OKD ---------------------------------------------------------------- 0.87s
2026-12-01T13:07:30.9330698Z Logout OKD -------------------------------------------------------------- 0.60s
2026-12-01T13:07:30.9331523Z Criando o usuario "node_exporter" vinculado ao grupo "node_exporter" ---- 0.51s
2026-12-01T13:07:30.9331973Z Criar diretório node_exporter ------------------------------------------- 0.42s
2026-12-01T13:07:30.9332341Z Verifiando o jxm_exporter esta instalado -------------------------------- 0.42s
2026-12-01T13:07:30.9332713Z Criando o grupo do "node_exporter" -------------------------------------- 0.42s
2026-12-01T13:07:30.9333335Z jmx_exporter : Copia o JMX Exporter para o servidor --------------------- 0.06s
2026-12-01T13:07:30.9333704Z jmx_exporter : Criando o arquivo de configuracao do JMX Exporter -------- 0.06s
2026-12-01T13:07:30.9334066Z jmx_exporter : Criando o diretorio path --------------------------------- 0.06s
2026-12-01T13:07:30.9334324Z Playbook run took 0 days, 0 hours, 0 minutes, 16 seconds
2026-12-01T13:07:31.0080007Z ##[error]Bash exited with code '2'.
2026-12-01T13:07:31.0110931Z ##[section]Finishing: Configurando Stack de Monitoração





