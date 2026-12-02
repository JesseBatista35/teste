Falha na release do SISME (step Configura Control-M) causada por indisponibilidade do NFS nfsctcnprd.ctc.caixa (export /ifs/CADSVISISD4/SERVIDORES/CETAD/SISME). A 

Histórico de Informações de Trabalho da Ordem de Trabalho
ID da Ordem de Trabalho	 WO0000082496981
Criado em	 01/12/2026 22:56:23
Criado por	 P558217
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	 Prezado(a),
 
Informamos que sua solicitação foi recebida.
 
Conforme definição da Coordenação NPRD (CESTI36) e em conformidade com o fluxo de atendimento estabelecido para a Esteira DevOps NPRD, os atendimentos realizados por esta equipe seguem SLAs específicos, distintos dos praticados pelas demais macrocélulas.  
 
Dessa forma, o SLA desta solicitação foi ajustado para até 24 horas úteis, prazo aplicável à sua classificação.
 
Nesse período, a demanda será analisada para validação do escopo de atuação da equipe e definição do tratamento adequado.
 
Caso seja identificado que a solicitação não pertence ao escopo de atendimento da Esteira DevOps NPRD, a demanda será direcionada à equipe responsável, observando os fluxos e processos vigentes.
 
Novas informações e atualizações serão registradas diretamente nesta WO.
 
Atenciosamente,
 
Esteira DevOps NPRD
ID da Ordem de Trabalho	 WO0000082496981
Criado em	 01/12/2026 11:28:14
Criado por	 P668948
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	 Prezados, informamos que a montagem dos NFS /ifs/CADSVISISD4/SERVIDORES/CETAD/SISME e /ifs/CADSVISISD4/SERVIDORES/CETAD/SISME_TQS_FGW, somente é possível através das seguintes redes :nfsctcnprd.ctc.caixa - 192.168.224.0/19 e nfsnprdcorp.ctc.caixa - 10.123.40.0/23

Abaixo segue os ips com permissão em ambos:

CADSVISISD4-1% isi nfs exports list --zone=SERVIDORES --path=/ifs/CADSVISISD4/SERVIDORES/CETAD/SISME    -v | head;date
                    ID: 560
                  Zone: SERVIDORES
                 Paths: /ifs/CADSVISISD4/SERVIDORES/CETAD/SISME
           Description:  CETAD - SISME - WO74636460 - WO74792265 - WO81700039
               Clients: 192.168.224.101, 192.168.224.107, 192.168.224.148, 192.168.229.250, 192.168.230.116, 192.168.230.137, 192.168.230.187, 192.168.231.31, 192.168.231.255, 192.168.234.186, 192.168.235.248, 192.168.236.12, 192.168.236.13, 192.168.236.14, 192.168.236.15, 192.168.236.16, 192.168.236.17, 192.168.236.18, 192.168.236.20, 192.168.236.23, 192.168.236.28, 192.168.236.30, 192.168.236.34, 192.168.236.35, 192.168.236.39, 192.168.236.47, 192.168.236.143, 192.168.236.144, 192.168.236.145, 192.168.236.146, 192.168.236.147, 192.168.236.148, 192.168.236.149, 192.168.236.150, 192.168.236.151, 192.168.236.152, 192.168.236.153, 192.168.236.154, 192.168.236.155, 192.168.236.156, 192.168.236.157, 192.168.236.158, 192.168.236.159, 192.168.236.160, 192.168.236.161, 192.168.236.162, 192.168.236.163, 192.168.236.164, 192.168.236.165, 192.168.236.166, 192.168.236.167, 192.168.236.168, 192.168.236.170, 192.168.236.171, 192.168.236.172, 192.168.236.200, 192.168.240.77, 192.168.240.97, 192.168.242.117, 192.168.242.163, 192.168.242.164, 192.168.243.3, 192.168.243.7

CADSVISISD4-1% isi nfs exports list --zone=SERVIDORES --path=/ifs/CADSVISISD4/SERVIDORES/CETAD/SISME_TQS_FGW    -v | head;date
                    ID: 665
                  Zone: SERVIDORES
                 Paths: /ifs/CADSVISISD4/SERVIDORES/CETAD/SISME_TQS_FGW
           Description: CETAD - SISME_TQS_FGW - WO78242006 - WO80487020 - WO81700133
               Clients: 192.168.221.15, 192.168.224.148, 192.168.231.255, 192.168.237.16, 192.168.237.17, 192.168.240.77, 192.168.240.97, 192.168.242.121, 192.168.242.129, 192.168.242.163, 192.168.242.164, 192.168.243.3, 192.168.243.6, 192.168.243.7
ID da Ordem de Trabalho	 WO0000082496981
Criado em	 01/12/2026 09:25:12
Criado por	 P981778
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	 À EQUIPE DE ARMAZENAMENTO,


Prezados,
Analisando as interfaces e rotas atuais do servidor caddeapllx1790, identificamos a causa do problema:

1. O servidor atualmente possui apenas os seguintes IPs ativos:
• Rede Produção/Rota atual para o Storage (ens192): 10.116.200.211
• Rede Backup (ens256): 10.188.15.58

2. O tráfego do servidor para o storage (nfsctcnprd.ctc.caixa / 192.168.224.x) está saindo atualmente pelo IP 10.116.200.211 (via gateway 10.116.192.1).

3. Entretanto, as sessões NFS antigas ainda constavam com o clientaddr=192.168.243.3 (IP que não existe mais neste servidor).

Por favor, validem na lista de export dos volumes /ifs/CADSVISISD4/SERVIDORES/CETAD/SISME e /ifs/CADSVISISD4/SERVIDORES/CETAD/SISME_TQS_FGW se o IP 10.116.200.211 (ou o 10.188.15.58, caso o tráfego deva ser roteado pela rede de backup) está liberado para montagem e escrita.

Att
CTIS / CESTI Esteira DEVOPS DES TQS NPRD
ID da Ordem de Trabalho	 WO0000082496981
Criado em	 01/12/2026 03:26:18
Criado por	 P770748
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	 Demanda inicial com viés de falha, erro, degradação ou  esgotamento de infraestrutura, serviço, máquina, armazenamento, rotina ou situação que esteja na iminência de tornar-se incidente. Previsto atendimento no prazo indicado pelo demandante. [CENTRAL-SID]
ID da Ordem de Trabalho	 WO0000082496981
Criado em	 01/12/2026 00:36:27
Criado por	 P583502
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	 Prezados, por favor informar o IP da rede de backup do servidor que esta apresentando erro para que possamos validar se o IP está incluso na lista do export.

Segue em anexo o nfs informado em nota anterior e a lista dos IPs atualmente no export com permissão de montagem e escrita do nfs.


Informo também que não houve alteração ou manutenção do lado do storage.

Att.,
Diego Honorato
Armazenamento Open
ID da Ordem de Trabalho	 WO0000082496981
Criado em	 30/11/2026 14:37:50
Criado por	 P585600
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	 À ARMAZENAMENTO

Prezados

Falha na release do SISME (step Configura Control-M) causada por indisponibilidade do NFS nfsctcnprd.ctc.caixa (export /ifs/CADSVISISD4/SERVIDORES/CETAD/SISME). A VM caddeapllx1790 (10.116.200.211) não conecta na porta TCP/2049 em nenhum IP do pool (192.168.224.100–107) desde ~12:57 de 30/11. É o mesmo incidente do chamado [nº do chamado do SIGCB], que afeta também vários namespaces do OKD4 NPRD. A esteira está correta; a release pode ser reexecutada após a normalização do storage.


Atenciosamente,

Jessé Mouta Pereira Batista
Analista
CTIS / CESTI Esteira DEVOPS DES TQS NPRD
ID da Ordem de Trabalho	 WO0000082496981
Criado em	 30/11/2026 14:01:42
Criado por	 P768728
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	 Prezado(a),

Informamos que sua solicitação foi recebida.

Conforme definição da Coordenação NPRD (CESTI36) e em conformidade com o fluxo de atendimento estabelecido para a Esteira DevOps NPRD, os atendimentos realizados por esta equipe seguem SLAs específicos, distintos dos praticados pelas demais macrocélulas.

Dessa forma, o SLA desta solicitação foi ajustado para até 24 horas úteis, prazo aplicável à sua classificação.

Nesse período, a demanda será analisada para validação do escopo de atuação da equipe e definição do tratamento adequado.

Caso seja identificado que a solicitação não pertence ao escopo de atendimento da Esteira DevOps NPRD, a demanda será direcionada à equipe responsável, observando os fluxos e processos vigentes.

Novas informações e atualizações serão registradas diretamente nesta WO.

Atenciosamente,

Esteira DevOps NPRD
ID da Ordem de Trabalho	 WO0000082496981
Criado em	 30/11/2026 13:05:35
Criado por	 Remedy Application Service
Origem de Comunicação	 E-mail
Exibir Acesso	 Interno
Notas	 Este ticket foi criado a partir do sistema de solicitação de serviço.
Impresso por P585600 em Quarta-feira, 02/12/2026 09:47:57

Last login: Mon Nov 30 14:29:55 2026 from 10.122.150.31
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$ ps -ef | grep jboss
p585600  2649688 2649657  0 09:46 pts/2    00:00:00 grep --color=auto jboss
[p585600@caddeapllx1790 ~]$




2026-12-02T12:40:37.0038421Z ##[section]Starting: Configura Control-M
2026-12-02T12:40:37.0042076Z ==============================================================================
2026-12-02T12:40:37.0042157Z Task         : Bash
2026-12-02T12:40:37.0042203Z Description  : Run a Bash script on macOS, Linux, or Windows
2026-12-02T12:40:37.0042300Z Version      : 3.227.0
2026-12-02T12:40:37.0042477Z Author       : Microsoft Corporation
2026-12-02T12:40:37.0042532Z Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/utility/bash
2026-12-02T12:40:37.0042616Z ==============================================================================
2026-12-02T12:40:38.0158651Z Generating script.
2026-12-02T12:40:38.0171917Z ========================== Starting Command Output ===========================
2026-12-02T12:40:38.0180407Z [command]/bin/bash /opt/ads-agent/_work/_temp/c07b3ed0-efc8-4cce-8c11-aae89aeb0a95.sh
2026-12-02T12:40:40.3922657Z 
2026-12-02T12:40:40.3923577Z PLAY [local] *******************************************************************
2026-12-02T12:40:40.4235987Z 
2026-12-02T12:40:40.4236438Z PLAY [Configurando o DNS] ******************************************************
2026-12-02T12:40:40.6275740Z 
2026-12-02T12:40:40.6276173Z PLAY [local] *******************************************************************
2026-12-02T12:40:40.6316000Z 
2026-12-02T12:40:40.6316452Z PLAY [Verificando serviços] ****************************************************
2026-12-02T12:40:40.6415418Z 
2026-12-02T12:40:40.6415733Z PLAY [Configuração LDAP] *******************************************************
2026-12-02T12:40:40.6461601Z [WARNING]: Found variable using reserved name: when
2026-12-02T12:40:40.6466071Z 
2026-12-02T12:40:40.6466282Z PLAY [jboss] *******************************************************************
2026-12-02T12:40:40.6875883Z 
2026-12-02T12:40:40.6876769Z PLAY [Stack Jboss] *************************************************************
2026-12-02T12:40:40.6900735Z 
2026-12-02T12:40:40.6901018Z PLAY [jboss] *******************************************************************
2026-12-02T12:40:40.6945506Z 
2026-12-02T12:40:40.6945711Z PLAY [jboss] *******************************************************************
2026-12-02T12:40:40.7243718Z Wednesday 02 December 2026  09:40:40 -0300 (0:00:00.393)       0:00:00.393 **** 
2026-12-02T12:40:41.2963515Z 
2026-12-02T12:40:41.2964122Z TASK [Verifica se o arquivo nfs_config.json existe] ****************************
2026-12-02T12:40:41.2964408Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-12-02T12:40:41.3000716Z Wednesday 02 December 2026  09:40:41 -0300 (0:00:00.575)       0:00:00.969 **** 
2026-12-02T12:40:41.3495135Z included: /opt/ads-agent/_work/r16513/a/esteira-jboss-vm-v2/roles/nfs/tasks/get_nfs.yml for caddeapllx1790.agil.nprd.caixa.gov.br
2026-12-02T12:40:41.3544327Z Wednesday 02 December 2026  09:40:41 -0300 (0:00:00.054)       0:00:01.024 **** 
2026-12-02T12:40:41.4157937Z 
2026-12-02T12:40:41.4159248Z TASK [nfs : Criar variáveis] ***************************************************
2026-12-02T12:40:41.4159484Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-12-02T12:40:41.4216841Z Wednesday 02 December 2026  09:40:41 -0300 (0:00:00.067)       0:00:01.091 **** 
2026-12-02T12:40:42.0039622Z 
2026-12-02T12:40:42.0040770Z TASK [nfs : Coletar variáveis de ambiente] *************************************
2026-12-02T12:40:42.0040962Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-12-02T12:40:42.0081034Z Wednesday 02 December 2026  09:40:42 -0300 (0:00:00.586)       0:00:01.677 **** 
2026-12-02T12:40:42.0585937Z Wednesday 02 December 2026  09:40:42 -0300 (0:00:00.050)       0:00:01.727 **** 
2026-12-02T12:40:42.1406829Z 
2026-12-02T12:40:42.1408041Z TASK [nfs : Criar variáveis] ***************************************************
2026-12-02T12:40:42.1408414Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-12-02T12:40:42.1471556Z Wednesday 02 December 2026  09:40:42 -0300 (0:00:00.088)       0:00:01.816 **** 
2026-12-02T12:40:47.7658934Z 
2026-12-02T12:40:47.7659526Z TASK [nfs : execute montagem script] *******************************************
2026-12-02T12:40:47.7660032Z changed: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-12-02T12:40:47.7694222Z Wednesday 02 December 2026  09:40:47 -0300 (0:00:05.622)       0:00:07.439 **** 
2026-12-02T12:40:47.8175254Z Wednesday 02 December 2026  09:40:47 -0300 (0:00:00.047)       0:00:07.487 **** 
2026-12-02T12:40:47.8795379Z 
2026-12-02T12:40:47.8796339Z TASK [nfs : Normalize NFS keys] ************************************************
2026-12-02T12:40:47.8796546Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-12-02T12:40:47.8827516Z Wednesday 02 December 2026  09:40:47 -0300 (0:00:00.065)       0:00:07.552 **** 
2026-12-02T12:40:47.9289092Z Wednesday 02 December 2026  09:40:47 -0300 (0:00:00.045)       0:00:07.598 **** 
2026-12-02T12:40:47.9752791Z Wednesday 02 December 2026  09:40:47 -0300 (0:00:00.046)       0:00:07.644 **** 
2026-12-02T12:40:48.0379848Z 
2026-12-02T12:40:48.0380735Z TASK [nfs : Parse JSON data from structured value] *****************************
2026-12-02T12:40:48.0380916Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-12-02T12:40:48.0413537Z Wednesday 02 December 2026  09:40:48 -0300 (0:00:00.066)       0:00:07.711 **** 
2026-12-02T12:40:48.0883760Z Wednesday 02 December 2026  09:40:48 -0300 (0:00:00.046)       0:00:07.757 **** 
2026-12-02T12:40:48.1458467Z included: /opt/ads-agent/_work/r16513/a/esteira-jboss-vm-v2/roles/nfs/tasks/prepare_networker.yml for caddeapllx1790.agil.nprd.caixa.gov.br
2026-12-02T12:40:48.1521549Z Wednesday 02 December 2026  09:40:48 -0300 (0:00:00.064)       0:00:07.821 **** 
2026-12-02T12:40:52.1165213Z 
2026-12-02T12:40:52.1166046Z TASK [nfs : Instalando o NFS Client] *******************************************
2026-12-02T12:40:52.1168318Z [DEPRECATION WARNING]: Distribution rhel 9.3 on host 
2026-12-02T12:40:52.1168754Z caddeapllx1790.agil.nprd.caixa.gov.br should use /usr/libexec/platform-python, 
2026-12-02T12:40:52.1168956Z but is using /usr/bin/python for backward compatibility with prior Ansible 
2026-12-02T12:40:52.1169128Z releases. A future Ansible release will default to using the discovered 
2026-12-02T12:40:52.1169293Z platform python for this host. See https://docs.ansible.com/ansible/2.9/referen
2026-12-02T12:40:52.1169449Z ce_appendices/interpreter_discovery.html for more information. This feature 
2026-12-02T12:40:52.1169615Z will be removed in version 2.12. Deprecation warnings can be disabled by 
2026-12-02T12:40:52.1169763Z setting deprecation_warnings=False in ansible.cfg.
2026-12-02T12:40:52.1169904Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-12-02T12:40:52.1205389Z Wednesday 02 December 2026  09:40:52 -0300 (0:00:03.968)       0:00:11.790 **** 
2026-12-02T12:40:52.4265816Z 
2026-12-02T12:40:52.4266296Z TASK [nfs : Verificar lgtoclnt] ************************************************
2026-12-02T12:40:52.4266491Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-12-02T12:40:52.4266960Z [WARNING]: Consider using the yum, dnf or zypper module rather than running
2026-12-02T12:40:52.4267406Z 'rpm'.  If you need to use command because yum, dnf or zypper is insufficient
2026-12-02T12:40:52.4267732Z you can add 'warn: false' to this command task or set 'command_warnings=False'
2026-12-02T12:40:52.4267888Z in ansible.cfg to get rid of this message.
2026-12-02T12:40:52.4308728Z Wednesday 02 December 2026  09:40:52 -0300 (0:00:00.310)       0:00:12.100 **** 
2026-12-02T12:40:52.4754456Z Wednesday 02 December 2026  09:40:52 -0300 (0:00:00.044)       0:00:12.145 **** 
2026-12-02T12:40:52.8158426Z 
2026-12-02T12:40:52.8159079Z TASK [nfs : Verificar lgtonmda] ************************************************
2026-12-02T12:40:52.8159682Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-12-02T12:40:52.8198975Z Wednesday 02 December 2026  09:40:52 -0300 (0:00:00.344)       0:00:12.489 **** 
2026-12-02T12:40:52.8643402Z Wednesday 02 December 2026  09:40:52 -0300 (0:00:00.044)       0:00:12.533 **** 
2026-12-02T12:40:53.3365922Z 
2026-12-02T12:40:53.3366855Z TASK [nfs : Remove pacote jbcs-httpd] ******************************************
2026-12-02T12:40:53.3367621Z changed: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-12-02T12:40:53.3403341Z Wednesday 02 December 2026  09:40:53 -0300 (0:00:00.476)       0:00:13.010 **** 
2026-12-02T12:40:53.6507039Z 
2026-12-02T12:40:53.6507495Z TASK [nfs : Create a symbolic link] ********************************************
2026-12-02T12:40:53.6507705Z changed: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-12-02T12:40:53.6551634Z Wednesday 02 December 2026  09:40:53 -0300 (0:00:00.314)       0:00:13.324 **** 
2026-12-02T12:40:54.7315744Z 
2026-12-02T12:40:54.7316674Z TASK [nfs : Networker | Ensure networker started] ******************************
2026-12-02T12:40:54.7316910Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-12-02T12:40:54.7365300Z Wednesday 02 December 2026  09:40:54 -0300 (0:00:01.081)       0:00:14.406 **** 
2026-12-02T12:40:55.0592893Z 
2026-12-02T12:40:55.0593387Z TASK [nfs : Networker | Verificar portas configuradas] *************************
2026-12-02T12:40:55.0595776Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-12-02T12:40:55.0631166Z Wednesday 02 December 2026  09:40:55 -0300 (0:00:00.326)       0:00:14.732 **** 
2026-12-02T12:40:55.3843890Z 
2026-12-02T12:40:55.3844621Z TASK [nfs : Executar o comando abaixo para limitar as portas] ******************
2026-12-02T12:40:55.3844790Z changed: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-12-02T12:40:55.3879847Z Wednesday 02 December 2026  09:40:55 -0300 (0:00:00.324)       0:00:15.057 **** 
2026-12-02T12:40:55.4626729Z included: /opt/ads-agent/_work/r16513/a/esteira-jboss-vm-v2/roles/nfs/tasks/mount_nfs.yml for caddeapllx1790.agil.nprd.caixa.gov.br
2026-12-02T12:40:55.4687543Z included: /opt/ads-agent/_work/r16513/a/esteira-jboss-vm-v2/roles/nfs/tasks/mount_nfs.yml for caddeapllx1790.agil.nprd.caixa.gov.br
2026-12-02T12:40:55.4749653Z included: /opt/ads-agent/_work/r16513/a/esteira-jboss-vm-v2/roles/nfs/tasks/mount_nfs.yml for caddeapllx1790.agil.nprd.caixa.gov.br
2026-12-02T12:40:55.4839159Z Wednesday 02 December 2026  09:40:55 -0300 (0:00:00.095)       0:00:15.153 **** 
2026-12-02T12:40:55.5426625Z 
2026-12-02T12:40:55.5427669Z TASK [nfs : Parse JSON data] ***************************************************
2026-12-02T12:40:55.5427887Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-12-02T12:40:55.5459653Z Wednesday 02 December 2026  09:40:55 -0300 (0:00:00.062)       0:00:15.215 **** 
2026-12-02T12:40:55.5897943Z Wednesday 02 December 2026  09:40:55 -0300 (0:00:00.043)       0:00:15.259 **** 
2026-12-02T12:40:55.6537947Z 
2026-12-02T12:40:55.6538553Z TASK [nfs : Verificando as variaveis] ******************************************
2026-12-02T12:40:55.6538740Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br] => {
2026-12-02T12:40:55.6538857Z     "changed": false, 
2026-12-02T12:40:55.6538972Z     "msg": "All assertions passed"
2026-12-02T12:40:55.6539078Z }
2026-12-02T12:40:55.6574635Z Wednesday 02 December 2026  09:40:55 -0300 (0:00:00.067)       0:00:15.327 **** 
2026-12-02T12:41:08.1783897Z 
2026-12-02T12:41:08.1784414Z TASK [nfs : Validando conectividade TCP com servidor NFS] **********************
2026-12-02T12:41:08.1785084Z fatal: [caddeapllx1790.agil.nprd.caixa.gov.br]: FAILED! => {"changed": false, "elapsed": 12, "msg": "Timeout when waiting for nfsctcnprd.ctc.caixa:2049"}
2026-12-02T12:41:08.1785266Z ...ignoring
2026-12-02T12:41:08.1824675Z Wednesday 02 December 2026  09:41:08 -0300 (0:00:12.524)       0:00:27.852 **** 
2026-12-02T12:41:08.2426958Z 
2026-12-02T12:41:08.2429348Z TASK [nfs : Falhar quando endpoint NFS estiver indisponivel] *******************
2026-12-02T12:41:08.2429873Z fatal: [caddeapllx1790.agil.nprd.caixa.gov.br]: FAILED! => {
2026-12-02T12:41:08.2430019Z     "assertion": "nfs_tcp_check is succeeded", 
2026-12-02T12:41:08.2430150Z     "changed": false, 
2026-12-02T12:41:08.2430270Z     "evaluated_to": false, 
2026-12-02T12:41:08.2430762Z     "msg": "Endpoint NFS indisponivel (TCP/2049) a partir de caddeapllx1790.agil.nprd.caixa.gov.br: nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CETAD/SISME - Timeout when waiting for nfsctcnprd.ctc.caixa:2049"
2026-12-02T12:41:08.2431392Z }
2026-12-02T12:41:08.2431618Z Wednesday 02 December 2026  09:41:08 -0300 (0:00:00.060)       0:00:27.912 **** 
2026-12-02T12:41:08.2440257Z 
2026-12-02T12:41:08.2440569Z PLAY RECAP *********************************************************************
2026-12-02T12:41:08.2440774Z caddeapllx1790.agil.nprd.caixa.gov.br : ok=23   changed=4    unreachable=0    failed=1    skipped=8    rescued=0    ignored=1   
2026-12-02T12:41:08.2440880Z 
2026-12-02T12:41:08.2441565Z Wednesday 02 December 2026  09:41:08 -0300 (0:00:00.000)       0:00:27.913 **** 
2026-12-02T12:41:08.2441756Z =============================================================================== 
2026-12-02T12:41:08.2443637Z nfs : Validando conectividade TCP com servidor NFS --------------------- 12.52s
2026-12-02T12:41:08.2443879Z nfs : execute montagem script ------------------------------------------- 5.62s
2026-12-02T12:41:08.2444399Z nfs : Instalando o NFS Client ------------------------------------------- 3.97s
2026-12-02T12:41:08.2444633Z nfs : Networker | Ensure networker started ------------------------------ 1.08s
2026-12-02T12:41:08.2444881Z nfs : Coletar variáveis de ambiente ------------------------------------- 0.59s
2026-12-02T12:41:08.2445111Z Verifica se o arquivo nfs_config.json existe ---------------------------- 0.58s
2026-12-02T12:41:08.2445333Z nfs : Remove pacote jbcs-httpd ------------------------------------------ 0.48s
2026-12-02T12:41:08.2445544Z nfs : Verificar lgtonmda ------------------------------------------------ 0.34s
2026-12-02T12:41:08.2445769Z nfs : Networker | Verificar portas configuradas ------------------------- 0.33s
2026-12-02T12:41:08.2445996Z nfs : Executar o comando abaixo para limitar as portas ------------------ 0.32s
2026-12-02T12:41:08.2446212Z nfs : Create a symbolic link -------------------------------------------- 0.31s
2026-12-02T12:41:08.2446444Z nfs : Verificar lgtoclnt ------------------------------------------------ 0.31s
2026-12-02T12:41:08.2446665Z nfs : include_tasks ----------------------------------------------------- 0.10s
2026-12-02T12:41:08.2446878Z nfs : Criar variáveis --------------------------------------------------- 0.09s
2026-12-02T12:41:08.2447087Z nfs : Verificando as variaveis ------------------------------------------ 0.07s
2026-12-02T12:41:08.2447296Z nfs : Criar variáveis --------------------------------------------------- 0.07s
2026-12-02T12:41:08.2447599Z nfs : Parse JSON data from structured value ----------------------------- 0.07s
2026-12-02T12:41:08.2447846Z nfs : Normalize NFS keys ------------------------------------------------ 0.07s
2026-12-02T12:41:08.2448057Z nfs : include_tasks ----------------------------------------------------- 0.06s
2026-12-02T12:41:08.2448270Z nfs : Parse JSON data --------------------------------------------------- 0.06s
2026-12-02T12:41:08.2448415Z Playbook run took 0 days, 0 hours, 0 minutes, 27 seconds
2026-12-02T12:41:08.3119110Z ##[error]Bash exited with code '2'.
2026-12-02T12:41:08.3150506Z ##[warning]RetryHelper encountered task failure, will retry (attempt #: 1 out of 2) after 1000 ms
2026-12-02T12:41:09.4111712Z Generating script.
2026-12-02T12:41:09.4127221Z ========================== Starting Command Output ===========================
2026-12-02T12:41:09.4134120Z [command]/bin/bash /opt/ads-agent/_work/_temp/97251908-7076-44ce-8cc1-f8f7b09d92be.sh
2026-12-02T12:41:11.8143364Z 
2026-12-02T12:41:11.8144339Z PLAY [local] *******************************************************************
2026-12-02T12:41:11.8465792Z 
2026-12-02T12:41:11.8466241Z PLAY [Configurando o DNS] ******************************************************
2026-12-02T12:41:12.0569229Z 
2026-12-02T12:41:12.0570163Z PLAY [local] *******************************************************************
2026-12-02T12:41:12.0612038Z 
2026-12-02T12:41:12.0612823Z PLAY [Verificando serviços] ****************************************************
2026-12-02T12:41:12.0716337Z 
2026-12-02T12:41:12.0717470Z PLAY [Configuração LDAP] *******************************************************
2026-12-02T12:41:12.0762555Z [WARNING]: Found variable using reserved name: when
2026-12-02T12:41:12.0767138Z 
2026-12-02T12:41:12.0767277Z PLAY [jboss] *******************************************************************
2026-12-02T12:41:12.1160984Z 
2026-12-02T12:41:12.1161490Z PLAY [Stack Jboss] *************************************************************
2026-12-02T12:41:12.1187038Z 
2026-12-02T12:41:12.1187336Z PLAY [jboss] *******************************************************************
2026-12-02T12:41:12.1232291Z 
2026-12-02T12:41:12.1232621Z PLAY [jboss] *******************************************************************
2026-12-02T12:41:12.1530798Z Wednesday 02 December 2026  09:41:12 -0300 (0:00:00.402)       0:00:00.402 **** 
2026-12-02T12:41:12.7302928Z 
2026-12-02T12:41:12.7303524Z TASK [Verifica se o arquivo nfs_config.json existe] ****************************
2026-12-02T12:41:12.7304079Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-12-02T12:41:12.7341575Z Wednesday 02 December 2026  09:41:12 -0300 (0:00:00.581)       0:00:00.983 **** 
2026-12-02T12:41:12.7842326Z included: /opt/ads-agent/_work/r16513/a/esteira-jboss-vm-v2/roles/nfs/tasks/get_nfs.yml for caddeapllx1790.agil.nprd.caixa.gov.br
2026-12-02T12:41:12.7889110Z Wednesday 02 December 2026  09:41:12 -0300 (0:00:00.054)       0:00:01.038 **** 
2026-12-02T12:41:12.8506558Z 
2026-12-02T12:41:12.8507059Z TASK [nfs : Criar variáveis] ***************************************************
2026-12-02T12:41:12.8507231Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-12-02T12:41:12.8567798Z Wednesday 02 December 2026  09:41:12 -0300 (0:00:00.067)       0:00:01.105 **** 
2026-12-02T12:41:13.4191628Z 
2026-12-02T12:41:13.4193039Z TASK [nfs : Coletar variáveis de ambiente] *************************************
2026-12-02T12:41:13.4193469Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-12-02T12:41:13.4231197Z Wednesday 02 December 2026  09:41:13 -0300 (0:00:00.566)       0:00:01.672 **** 
2026-12-02T12:41:13.4693658Z Wednesday 02 December 2026  09:41:13 -0300 (0:00:00.045)       0:00:01.718 **** 
2026-12-02T12:41:13.5371991Z 
2026-12-02T12:41:13.5373002Z TASK [nfs : Criar variáveis] ***************************************************
2026-12-02T12:41:13.5373326Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-12-02T12:41:13.5429907Z Wednesday 02 December 2026  09:41:13 -0300 (0:00:00.073)       0:00:01.792 **** 
2026-12-02T12:41:19.1635032Z 
2026-12-02T12:41:19.1635949Z TASK [nfs : execute montagem script] *******************************************
2026-12-02T12:41:19.1636605Z changed: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-12-02T12:41:19.1668223Z Wednesday 02 December 2026  09:41:19 -0300 (0:00:05.623)       0:00:07.416 **** 
2026-12-02T12:41:19.2149868Z Wednesday 02 December 2026  09:41:19 -0300 (0:00:00.048)       0:00:07.464 **** 
2026-12-02T12:41:19.2769905Z 
2026-12-02T12:41:19.2770449Z TASK [nfs : Normalize NFS keys] ************************************************
2026-12-02T12:41:19.2770622Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-12-02T12:41:19.2803846Z Wednesday 02 December 2026  09:41:19 -0300 (0:00:00.065)       0:00:07.529 **** 
2026-12-02T12:41:19.3282208Z Wednesday 02 December 2026  09:41:19 -0300 (0:00:00.047)       0:00:07.577 **** 
2026-12-02T12:41:19.3748500Z Wednesday 02 December 2026  09:41:19 -0300 (0:00:00.046)       0:00:07.623 **** 
2026-12-02T12:41:19.4380155Z 
2026-12-02T12:41:19.4380689Z TASK [nfs : Parse JSON data from structured value] *****************************
2026-12-02T12:41:19.4380856Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-12-02T12:41:19.4414517Z Wednesday 02 December 2026  09:41:19 -0300 (0:00:00.066)       0:00:07.690 **** 
2026-12-02T12:41:19.4885441Z Wednesday 02 December 2026  09:41:19 -0300 (0:00:00.046)       0:00:07.737 **** 
2026-12-02T12:41:19.5468451Z included: /opt/ads-agent/_work/r16513/a/esteira-jboss-vm-v2/roles/nfs/tasks/prepare_networker.yml for caddeapllx1790.agil.nprd.caixa.gov.br
2026-12-02T12:41:19.5542322Z Wednesday 02 December 2026  09:41:19 -0300 (0:00:00.065)       0:00:07.803 **** 
2026-12-02T12:41:23.5747616Z 
2026-12-02T12:41:23.5748540Z TASK [nfs : Instalando o NFS Client] *******************************************
2026-12-02T12:41:23.5752999Z [DEPRECATION WARNING]: Distribution rhel 9.3 on host 
2026-12-02T12:41:23.5753394Z caddeapllx1790.agil.nprd.caixa.gov.br should use /usr/libexec/platform-python, 
2026-12-02T12:41:23.5753574Z but is using /usr/bin/python for backward compatibility with prior Ansible 
2026-12-02T12:41:23.5753750Z releases. A future Ansible release will default to using the discovered 
2026-12-02T12:41:23.5753910Z platform python for this host. See https://docs.ansible.com/ansible/2.9/referen
2026-12-02T12:41:23.5754075Z ce_appendices/interpreter_discovery.html for more information. This feature 
2026-12-02T12:41:23.5754225Z will be removed in version 2.12. Deprecation warnings can be disabled by 
2026-12-02T12:41:23.5754714Z setting deprecation_warnings=False in ansible.cfg.
2026-12-02T12:41:23.5754858Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-12-02T12:41:23.5787865Z Wednesday 02 December 2026  09:41:23 -0300 (0:00:04.024)       0:00:11.828 **** 
2026-12-02T12:41:23.9353870Z 
2026-12-02T12:41:23.9354460Z TASK [nfs : Verificar lgtoclnt] ************************************************
2026-12-02T12:41:23.9354689Z [WARNING]: Consider using the yum, dnf or zypper module rather than running
2026-12-02T12:41:23.9355036Z 'rpm'.  If you need to use command because yum, dnf or zypper is insufficient
2026-12-02T12:41:23.9355257Z you can add 'warn: false' to this command task or set 'command_warnings=False'
2026-12-02T12:41:23.9355403Z in ansible.cfg to get rid of this message.
2026-12-02T12:41:23.9355528Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-12-02T12:41:23.9392120Z Wednesday 02 December 2026  09:41:23 -0300 (0:00:00.360)       0:00:12.188 **** 
2026-12-02T12:41:23.9835661Z Wednesday 02 December 2026  09:41:23 -0300 (0:00:00.044)       0:00:12.232 **** 
2026-12-02T12:41:24.2958385Z 
2026-12-02T12:41:24.2959136Z TASK [nfs : Verificar lgtonmda] ************************************************
2026-12-02T12:41:24.2959390Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-12-02T12:41:24.3011976Z Wednesday 02 December 2026  09:41:24 -0300 (0:00:00.317)       0:00:12.550 **** 
2026-12-02T12:41:24.3473704Z Wednesday 02 December 2026  09:41:24 -0300 (0:00:00.045)       0:00:12.596 **** 
2026-12-02T12:41:24.8550482Z 
2026-12-02T12:41:24.8551162Z TASK [nfs : Remove pacote jbcs-httpd] ******************************************
2026-12-02T12:41:24.8551331Z changed: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-12-02T12:41:24.8587035Z Wednesday 02 December 2026  09:41:24 -0300 (0:00:00.511)       0:00:13.107 **** 
2026-12-02T12:41:25.1731799Z 
2026-12-02T12:41:25.1732298Z TASK [nfs : Create a symbolic link] ********************************************
2026-12-02T12:41:25.1732839Z changed: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-12-02T12:41:25.1775356Z Wednesday 02 December 2026  09:41:25 -0300 (0:00:00.318)       0:00:13.426 **** 
2026-12-02T12:41:26.2354634Z 
2026-12-02T12:41:26.2355129Z TASK [nfs : Networker | Ensure networker started] ******************************
2026-12-02T12:41:26.2355298Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-12-02T12:41:26.2402141Z Wednesday 02 December 2026  09:41:26 -0300 (0:00:01.062)       0:00:14.489 **** 
2026-12-02T12:41:26.5707994Z 
2026-12-02T12:41:26.5708996Z TASK [nfs : Networker | Verificar portas configuradas] *************************
2026-12-02T12:41:26.5709211Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-12-02T12:41:26.5748113Z Wednesday 02 December 2026  09:41:26 -0300 (0:00:00.334)       0:00:14.824 **** 
2026-12-02T12:41:26.9082160Z 
2026-12-02T12:41:26.9083258Z TASK [nfs : Executar o comando abaixo para limitar as portas] ******************
2026-12-02T12:41:26.9083480Z changed: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-12-02T12:41:26.9117639Z Wednesday 02 December 2026  09:41:26 -0300 (0:00:00.336)       0:00:15.160 **** 
2026-12-02T12:41:26.9892602Z included: /opt/ads-agent/_work/r16513/a/esteira-jboss-vm-v2/roles/nfs/tasks/mount_nfs.yml for caddeapllx1790.agil.nprd.caixa.gov.br
2026-12-02T12:41:26.9971755Z included: /opt/ads-agent/_work/r16513/a/esteira-jboss-vm-v2/roles/nfs/tasks/mount_nfs.yml for caddeapllx1790.agil.nprd.caixa.gov.br
2026-12-02T12:41:27.0039059Z included: /opt/ads-agent/_work/r16513/a/esteira-jboss-vm-v2/roles/nfs/tasks/mount_nfs.yml for caddeapllx1790.agil.nprd.caixa.gov.br
2026-12-02T12:41:27.0139591Z Wednesday 02 December 2026  09:41:27 -0300 (0:00:00.102)       0:00:15.263 **** 
2026-12-02T12:41:27.0770127Z 
2026-12-02T12:41:27.0770715Z TASK [nfs : Parse JSON data] ***************************************************
2026-12-02T12:41:27.0771257Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-12-02T12:41:27.0806398Z Wednesday 02 December 2026  09:41:27 -0300 (0:00:00.066)       0:00:15.329 **** 
2026-12-02T12:41:27.1276876Z Wednesday 02 December 2026  09:41:27 -0300 (0:00:00.046)       0:00:15.376 **** 
2026-12-02T12:41:27.1926213Z 
2026-12-02T12:41:27.1926718Z TASK [nfs : Verificando as variaveis] ******************************************
2026-12-02T12:41:27.1926883Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br] => {
2026-12-02T12:41:27.1927011Z     "changed": false, 
2026-12-02T12:41:27.1927132Z     "msg": "All assertions passed"
2026-12-02T12:41:27.1927237Z }
2026-12-02T12:41:27.1964815Z Wednesday 02 December 2026  09:41:27 -0300 (0:00:00.068)       0:00:15.445 **** 
2026-12-02T12:41:39.7151332Z 
2026-12-02T12:41:39.7151849Z TASK [nfs : Validando conectividade TCP com servidor NFS] **********************
2026-12-02T12:41:39.7152761Z fatal: [caddeapllx1790.agil.nprd.caixa.gov.br]: FAILED! => {"changed": false, "elapsed": 12, "msg": "Timeout when waiting for nfsctcnprd.ctc.caixa:2049"}
2026-12-02T12:41:39.7152991Z ...ignoring
2026-12-02T12:41:39.7192482Z Wednesday 02 December 2026  09:41:39 -0300 (0:00:12.522)       0:00:27.968 **** 
2026-12-02T12:41:39.7795404Z 
2026-12-02T12:41:39.7795728Z TASK [nfs : Falhar quando endpoint NFS estiver indisponivel] *******************
2026-12-02T12:41:39.7796374Z fatal: [caddeapllx1790.agil.nprd.caixa.gov.br]: FAILED! => {
2026-12-02T12:41:39.7796522Z     "assertion": "nfs_tcp_check is succeeded", 
2026-12-02T12:41:39.7797179Z     "changed": false, 
2026-12-02T12:41:39.7797347Z     "evaluated_to": false, 
2026-12-02T12:41:39.7797850Z     "msg": "Endpoint NFS indisponivel (TCP/2049) a partir de caddeapllx1790.agil.nprd.caixa.gov.br: nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CETAD/SISME - Timeout when waiting for nfsctcnprd.ctc.caixa:2049"
2026-12-02T12:41:39.7798049Z }
2026-12-02T12:41:39.7804449Z Wednesday 02 December 2026  09:41:39 -0300 (0:00:00.061)       0:00:28.029 **** 
2026-12-02T12:41:39.7815348Z 
2026-12-02T12:41:39.7815504Z PLAY RECAP *********************************************************************
2026-12-02T12:41:39.7816647Z caddeapllx1790.agil.nprd.caixa.gov.br : ok=23   changed=4    unreachable=0    failed=1    skipped=8    rescued=0    ignored=1   
2026-12-02T12:41:39.7816776Z 
2026-12-02T12:41:39.7817998Z Wednesday 02 December 2026  09:41:39 -0300 (0:00:00.001)       0:00:28.031 **** 
2026-12-02T12:41:39.7818163Z =============================================================================== 
2026-12-02T12:41:39.7823861Z nfs : Validando conectividade TCP com servidor NFS --------------------- 12.52s
2026-12-02T12:41:39.7824281Z nfs : execute montagem script ------------------------------------------- 5.62s
2026-12-02T12:41:39.7824535Z nfs : Instalando o NFS Client ------------------------------------------- 4.02s
2026-12-02T12:41:39.7824756Z nfs : Networker | Ensure networker started ------------------------------ 1.06s
2026-12-02T12:41:39.7824983Z Verifica se o arquivo nfs_config.json existe ---------------------------- 0.58s
2026-12-02T12:41:39.7825217Z nfs : Coletar variáveis de ambiente ------------------------------------- 0.57s
2026-12-02T12:41:39.7825454Z nfs : Remove pacote jbcs-httpd ------------------------------------------ 0.51s
2026-12-02T12:41:39.7826083Z nfs : Verificar lgtoclnt ------------------------------------------------ 0.36s
2026-12-02T12:41:39.7826311Z nfs : Executar o comando abaixo para limitar as portas ------------------ 0.34s
2026-12-02T12:41:39.7826540Z nfs : Networker | Verificar portas configuradas ------------------------- 0.33s
2026-12-02T12:41:39.7826764Z nfs : Create a symbolic link -------------------------------------------- 0.32s
2026-12-02T12:41:39.7826984Z nfs : Verificar lgtonmda ------------------------------------------------ 0.32s
2026-12-02T12:41:39.7827202Z nfs : include_tasks ----------------------------------------------------- 0.10s
2026-12-02T12:41:39.7827420Z nfs : Criar variáveis --------------------------------------------------- 0.07s
2026-12-02T12:41:39.7829871Z nfs : Verificando as variaveis ------------------------------------------ 0.07s
2026-12-02T12:41:39.7830159Z nfs : Criar variáveis --------------------------------------------------- 0.07s
2026-12-02T12:41:39.7830657Z nfs : Parse JSON data from structured value ----------------------------- 0.07s
2026-12-02T12:41:39.7830944Z nfs : Parse JSON data --------------------------------------------------- 0.07s
2026-12-02T12:41:39.7831179Z nfs : include_tasks ----------------------------------------------------- 0.07s
2026-12-02T12:41:39.7831432Z nfs : Normalize NFS keys ------------------------------------------------ 0.07s
2026-12-02T12:41:39.7831589Z Playbook run took 0 days, 0 hours, 0 minutes, 27 seconds
2026-12-02T12:41:39.8583751Z ##[error]Bash exited with code '2'.
2026-12-02T12:41:39.8614107Z ##[warning]RetryHelper encountered task failure, will retry (attempt #: 2 out of 2) after 4000 ms
2026-12-02T12:41:43.9595251Z Generating script.
2026-12-02T12:41:43.9606265Z ========================== Starting Command Output ===========================
2026-12-02T12:41:43.9614599Z [command]/bin/bash /opt/ads-agent/_work/_temp/1d7197d1-4f78-4f5a-bc6d-f2d324203423.sh
2026-12-02T12:41:46.3880127Z 
2026-12-02T12:41:46.3880619Z PLAY [local] *******************************************************************
2026-12-02T12:41:46.4235455Z 
2026-12-02T12:41:46.4235911Z PLAY [Configurando o DNS] ******************************************************
2026-12-02T12:41:46.6366169Z 
2026-12-02T12:41:46.6366704Z PLAY [local] *******************************************************************
2026-12-02T12:41:46.6402089Z 
2026-12-02T12:41:46.6402636Z PLAY [Verificando serviços] ****************************************************
2026-12-02T12:41:46.6498165Z 
2026-12-02T12:41:46.6498679Z PLAY [Configuração LDAP] *******************************************************
2026-12-02T12:41:46.6542759Z [WARNING]: Found variable using reserved name: when
2026-12-02T12:41:46.6547001Z 
2026-12-02T12:41:46.6547156Z PLAY [jboss] *******************************************************************
2026-12-02T12:41:46.6945066Z 
2026-12-02T12:41:46.6946021Z PLAY [Stack Jboss] *************************************************************
2026-12-02T12:41:46.6975907Z 
2026-12-02T12:41:46.6976190Z PLAY [jboss] *******************************************************************
2026-12-02T12:41:46.7021737Z 
2026-12-02T12:41:46.7022182Z PLAY [jboss] *******************************************************************
2026-12-02T12:41:46.7311280Z Wednesday 02 December 2026  09:41:46 -0300 (0:00:00.409)       0:00:00.409 **** 
2026-12-02T12:41:47.3517295Z 
2026-12-02T12:41:47.3517815Z TASK [Verifica se o arquivo nfs_config.json existe] ****************************
2026-12-02T12:41:47.3518389Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-12-02T12:41:47.3567791Z Wednesday 02 December 2026  09:41:47 -0300 (0:00:00.625)       0:00:01.035 **** 
2026-12-02T12:41:47.4054350Z included: /opt/ads-agent/_work/r16513/a/esteira-jboss-vm-v2/roles/nfs/tasks/get_nfs.yml for caddeapllx1790.agil.nprd.caixa.gov.br
2026-12-02T12:41:47.4103148Z Wednesday 02 December 2026  09:41:47 -0300 (0:00:00.053)       0:00:01.088 **** 
2026-12-02T12:41:47.4699269Z 
2026-12-02T12:41:47.4700000Z TASK [nfs : Criar variáveis] ***************************************************
2026-12-02T12:41:47.4700639Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-12-02T12:41:47.4754969Z Wednesday 02 December 2026  09:41:47 -0300 (0:00:00.065)       0:00:01.153 **** 
2026-12-02T12:41:48.0344112Z 
2026-12-02T12:41:48.0344860Z TASK [nfs : Coletar variáveis de ambiente] *************************************
2026-12-02T12:41:48.0345037Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-12-02T12:41:48.0382654Z Wednesday 02 December 2026  09:41:48 -0300 (0:00:00.562)       0:00:01.716 **** 
2026-12-02T12:41:48.1018276Z Wednesday 02 December 2026  09:41:48 -0300 (0:00:00.063)       0:00:01.779 **** 
2026-12-02T12:41:48.1948489Z 
2026-12-02T12:41:48.1949201Z TASK [nfs : Criar variáveis] ***************************************************
2026-12-02T12:41:48.1949367Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-12-02T12:41:48.2000825Z Wednesday 02 December 2026  09:41:48 -0300 (0:00:00.098)       0:00:01.878 **** 
2026-12-02T12:41:53.8823119Z 
2026-12-02T12:41:53.8823736Z TASK [nfs : execute montagem script] *******************************************
2026-12-02T12:41:53.8823915Z changed: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-12-02T12:41:53.8859158Z Wednesday 02 December 2026  09:41:53 -0300 (0:00:05.685)       0:00:07.564 **** 
2026-12-02T12:41:53.9349126Z Wednesday 02 December 2026  09:41:53 -0300 (0:00:00.048)       0:00:07.613 **** 
2026-12-02T12:41:53.9963973Z 
2026-12-02T12:41:53.9964448Z TASK [nfs : Normalize NFS keys] ************************************************
2026-12-02T12:41:53.9965383Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-12-02T12:41:53.9997943Z Wednesday 02 December 2026  09:41:53 -0300 (0:00:00.065)       0:00:07.678 **** 
2026-12-02T12:41:54.0471259Z Wednesday 02 December 2026  09:41:54 -0300 (0:00:00.047)       0:00:07.725 **** 
2026-12-02T12:41:54.0929207Z Wednesday 02 December 2026  09:41:54 -0300 (0:00:00.045)       0:00:07.771 **** 
2026-12-02T12:41:54.1555427Z 
2026-12-02T12:41:54.1556288Z TASK [nfs : Parse JSON data from structured value] *****************************
2026-12-02T12:41:54.1556556Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-12-02T12:41:54.1595650Z Wednesday 02 December 2026  09:41:54 -0300 (0:00:00.066)       0:00:07.838 **** 
2026-12-02T12:41:54.2063643Z Wednesday 02 December 2026  09:41:54 -0300 (0:00:00.046)       0:00:07.884 **** 
2026-12-02T12:41:54.2627139Z included: /opt/ads-agent/_work/r16513/a/esteira-jboss-vm-v2/roles/nfs/tasks/prepare_networker.yml for caddeapllx1790.agil.nprd.caixa.gov.br
2026-12-02T12:41:54.2692092Z Wednesday 02 December 2026  09:41:54 -0300 (0:00:00.062)       0:00:07.947 **** 
2026-12-02T12:41:58.2310101Z 
2026-12-02T12:41:58.2310911Z TASK [nfs : Instalando o NFS Client] *******************************************
2026-12-02T12:41:58.2312287Z [DEPRECATION WARNING]: Distribution rhel 9.3 on host 
2026-12-02T12:41:58.2313185Z caddeapllx1790.agil.nprd.caixa.gov.br should use /usr/libexec/platform-python, 
2026-12-02T12:41:58.2313434Z but is using /usr/bin/python for backward compatibility with prior Ansible 
2026-12-02T12:41:58.2313745Z releases. A future Ansible release will default to using the discovered 
2026-12-02T12:41:58.2313940Z platform python for this host. See https://docs.ansible.com/ansible/2.9/referen
2026-12-02T12:41:58.2314099Z ce_appendices/interpreter_discovery.html for more information. This feature 
2026-12-02T12:41:58.2314267Z will be removed in version 2.12. Deprecation warnings can be disabled by 
2026-12-02T12:41:58.2314416Z setting deprecation_warnings=False in ansible.cfg.
2026-12-02T12:41:58.2314802Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-12-02T12:41:58.2352811Z Wednesday 02 December 2026  09:41:58 -0300 (0:00:03.965)       0:00:11.913 **** 
2026-12-02T12:41:58.5430049Z 
2026-12-02T12:41:58.5430516Z TASK [nfs : Verificar lgtoclnt] ************************************************
2026-12-02T12:41:58.5430695Z [WARNING]: Consider using the yum, dnf or zypper module rather than running
2026-12-02T12:41:58.5431061Z 'rpm'.  If you need to use command because yum, dnf or zypper is insufficient
2026-12-02T12:41:58.5431729Z you can add 'warn: false' to this command task or set 'command_warnings=False'
2026-12-02T12:41:58.5431878Z in ansible.cfg to get rid of this message.
2026-12-02T12:41:58.5432016Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-12-02T12:41:58.5469596Z Wednesday 02 December 2026  09:41:58 -0300 (0:00:00.311)       0:00:12.225 **** 
2026-12-02T12:41:58.5910872Z Wednesday 02 December 2026  09:41:58 -0300 (0:00:00.043)       0:00:12.269 **** 
2026-12-02T12:41:58.9021228Z 
2026-12-02T12:41:58.9021725Z TASK [nfs : Verificar lgtonmda] ************************************************
2026-12-02T12:41:58.9021889Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-12-02T12:41:58.9062674Z Wednesday 02 December 2026  09:41:58 -0300 (0:00:00.315)       0:00:12.584 **** 
2026-12-02T12:41:58.9525505Z Wednesday 02 December 2026  09:41:58 -0300 (0:00:00.045)       0:00:12.630 **** 
2026-12-02T12:41:59.4347629Z 
2026-12-02T12:41:59.4348500Z TASK [nfs : Remove pacote jbcs-httpd] ******************************************
2026-12-02T12:41:59.4348672Z changed: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-12-02T12:41:59.4384580Z Wednesday 02 December 2026  09:41:59 -0300 (0:00:00.486)       0:00:13.116 **** 
2026-12-02T12:41:59.7494936Z 
2026-12-02T12:41:59.7495397Z TASK [nfs : Create a symbolic link] ********************************************
2026-12-02T12:41:59.7495686Z changed: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-12-02T12:41:59.7536881Z Wednesday 02 December 2026  09:41:59 -0300 (0:00:00.315)       0:00:13.432 **** 
2026-12-02T12:42:00.8465679Z 
2026-12-02T12:42:00.8466187Z TASK [nfs : Networker | Ensure networker started] ******************************
2026-12-02T12:42:00.8468215Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-12-02T12:42:00.8515165Z Wednesday 02 December 2026  09:42:00 -0300 (0:00:01.097)       0:00:14.529 **** 
2026-12-02T12:42:01.2123975Z 
2026-12-02T12:42:01.2124625Z TASK [nfs : Networker | Verificar portas configuradas] *************************
2026-12-02T12:42:01.2124811Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-12-02T12:42:01.2161874Z Wednesday 02 December 2026  09:42:01 -0300 (0:00:00.364)       0:00:14.894 **** 
2026-12-02T12:42:01.5506664Z 
2026-12-02T12:42:01.5508391Z TASK [nfs : Executar o comando abaixo para limitar as portas] ******************
2026-12-02T12:42:01.5508662Z changed: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-12-02T12:42:01.5542534Z Wednesday 02 December 2026  09:42:01 -0300 (0:00:00.337)       0:00:15.232 **** 
2026-12-02T12:42:01.6274520Z included: /opt/ads-agent/_work/r16513/a/esteira-jboss-vm-v2/roles/nfs/tasks/mount_nfs.yml for caddeapllx1790.agil.nprd.caixa.gov.br
2026-12-02T12:42:01.6338108Z included: /opt/ads-agent/_work/r16513/a/esteira-jboss-vm-v2/roles/nfs/tasks/mount_nfs.yml for caddeapllx1790.agil.nprd.caixa.gov.br
2026-12-02T12:42:01.6402074Z included: /opt/ads-agent/_work/r16513/a/esteira-jboss-vm-v2/roles/nfs/tasks/mount_nfs.yml for caddeapllx1790.agil.nprd.caixa.gov.br
2026-12-02T12:42:01.6489855Z Wednesday 02 December 2026  09:42:01 -0300 (0:00:00.094)       0:00:15.327 **** 
2026-12-02T12:42:01.7092717Z 
2026-12-02T12:42:01.7093373Z TASK [nfs : Parse JSON data] ***************************************************
2026-12-02T12:42:01.7093842Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br]
2026-12-02T12:42:01.7129089Z Wednesday 02 December 2026  09:42:01 -0300 (0:00:00.063)       0:00:15.391 **** 
2026-12-02T12:42:01.7573506Z Wednesday 02 December 2026  09:42:01 -0300 (0:00:00.044)       0:00:15.435 **** 
2026-12-02T12:42:01.8226792Z 
2026-12-02T12:42:01.8227311Z TASK [nfs : Verificando as variaveis] ******************************************
2026-12-02T12:42:01.8227479Z ok: [caddeapllx1790.agil.nprd.caixa.gov.br] => {
2026-12-02T12:42:01.8227612Z     "changed": false, 
2026-12-02T12:42:01.8231177Z     "msg": "All assertions passed"
2026-12-02T12:42:01.8233471Z }
2026-12-02T12:42:01.8265290Z Wednesday 02 December 2026  09:42:01 -0300 (0:00:00.069)       0:00:15.504 **** 
2026-12-02T12:42:15.5499342Z 
2026-12-02T12:42:15.5499857Z TASK [nfs : Validando conectividade TCP com servidor NFS] **********************
2026-12-02T12:42:15.5500846Z fatal: [caddeapllx1790.agil.nprd.caixa.gov.br]: FAILED! => {"changed": false, "elapsed": 13, "msg": "Timeout when waiting for nfsctcnprd.ctc.caixa:2049"}
2026-12-02T12:42:15.5501204Z ...ignoring
2026-12-02T12:42:15.5538014Z Wednesday 02 December 2026  09:42:15 -0300 (0:00:13.727)       0:00:29.232 **** 
2026-12-02T12:42:15.6138371Z 
2026-12-02T12:42:15.6139064Z TASK [nfs : Falhar quando endpoint NFS estiver indisponivel] *******************
2026-12-02T12:42:15.6139789Z fatal: [caddeapllx1790.agil.nprd.caixa.gov.br]: FAILED! => {
2026-12-02T12:42:15.6140000Z     "assertion": "nfs_tcp_check is succeeded", 
2026-12-02T12:42:15.6140131Z     "changed": false, 
2026-12-02T12:42:15.6140244Z     "evaluated_to": false, 
2026-12-02T12:42:15.6140746Z     "msg": "Endpoint NFS indisponivel (TCP/2049) a partir de caddeapllx1790.agil.nprd.caixa.gov.br: nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CETAD/SISME - Timeout when waiting for nfsctcnprd.ctc.caixa:2049"
2026-12-02T12:42:15.6141387Z }
2026-12-02T12:42:15.6144024Z Wednesday 02 December 2026  09:42:15 -0300 (0:00:00.060)       0:00:29.292 **** 
2026-12-02T12:42:15.6151876Z 
2026-12-02T12:42:15.6152433Z PLAY RECAP *********************************************************************
2026-12-02T12:42:15.6152758Z caddeapllx1790.agil.nprd.caixa.gov.br : ok=23   changed=4    unreachable=0    failed=1    skipped=8    rescued=0    ignored=1   
2026-12-02T12:42:15.6152853Z 
2026-12-02T12:42:15.6153251Z Wednesday 02 December 2026  09:42:15 -0300 (0:00:00.000)       0:00:29.293 **** 
2026-12-02T12:42:15.6153513Z =============================================================================== 
2026-12-02T12:42:15.6154833Z nfs : Validando conectividade TCP com servidor NFS --------------------- 13.73s
2026-12-02T12:42:15.6155138Z nfs : execute montagem script ------------------------------------------- 5.69s
2026-12-02T12:42:15.6155446Z nfs : Instalando o NFS Client ------------------------------------------- 3.97s
2026-12-02T12:42:15.6155746Z nfs : Networker | Ensure networker started ------------------------------ 1.10s
2026-12-02T12:42:15.6156041Z Verifica se o arquivo nfs_config.json existe ---------------------------- 0.63s
2026-12-02T12:42:15.6156348Z nfs : Coletar variáveis de ambiente ------------------------------------- 0.56s
2026-12-02T12:42:15.6157867Z nfs : Remove pacote jbcs-httpd ------------------------------------------ 0.49s
2026-12-02T12:42:15.6158352Z nfs : Networker | Verificar portas configuradas ------------------------- 0.36s
2026-12-02T12:42:15.6158677Z nfs : Executar o comando abaixo para limitar as portas ------------------ 0.34s
2026-12-02T12:42:15.6158970Z nfs : Verificar lgtonmda ------------------------------------------------ 0.32s
2026-12-02T12:42:15.6159184Z nfs : Create a symbolic link -------------------------------------------- 0.32s
2026-12-02T12:42:15.6159433Z nfs : Verificar lgtoclnt ------------------------------------------------ 0.31s
2026-12-02T12:42:15.6159663Z nfs : Criar variáveis --------------------------------------------------- 0.10s
2026-12-02T12:42:15.6159883Z nfs : include_tasks ----------------------------------------------------- 0.09s
2026-12-02T12:42:15.6160103Z nfs : Verificando as variaveis ------------------------------------------ 0.07s
2026-12-02T12:42:15.6160323Z nfs : Parse JSON data from structured value ----------------------------- 0.07s
2026-12-02T12:42:15.6160536Z nfs : Normalize NFS keys ------------------------------------------------ 0.07s
2026-12-02T12:42:15.6160738Z nfs : Criar variáveis --------------------------------------------------- 0.07s
2026-12-02T12:42:15.6161007Z nfs : Parse JSON data --------------------------------------------------- 0.06s
2026-12-02T12:42:15.6161303Z nfs : Exibir resultado em JSON ------------------------------------------ 0.06s
2026-12-02T12:42:15.6161466Z Playbook run took 0 days, 0 hours, 0 minutes, 29 seconds
2026-12-02T12:42:15.6860827Z ##[error]Bash exited with code '2'.
2026-12-02T12:42:15.6893683Z ##[section]Finishing: Configura Control-M






