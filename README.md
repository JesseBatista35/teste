Prezados,

Estamos com TODAS as esteiras do SIFES apresentando falha durante o deploy. O erro ocorre na task "Terraform apply".


Erro:

2026-12-17T20:20:28.3345232Z Error: error fetching virtual machine: vm 'eap71-jdk8-apache24-rhel79-v012_CLONE' not found
2026-12-17T20:20:28.3345350Z 
2026-12-17T20:20:28.3345543Z   with data.vsphere_virtual_machine.template,
2026-12-17T20:20:28.3345758Z   on main.tf line 39, in data "vsphere_virtual_machine" "template":
2026-12-17T20:20:28.3345979Z   39: data "vsphere_virtual_machine" "template" {
2026-12-17T20:20:28.3346058Z 
2026-12-17T20:20:28.4750439Z ##[error]Bash exited with code '1'.
2026-12-17T20:20:28.4751813Z ##[error]Bash wrote one or more lines to the standard error stream.
2026-12-17T20:20:28.4753312Z ##[error]
Error: error fetching virtual machine: vm 'eap71-jdk8-apache24-rhel79-v012_CLONE' not found

  with data.vsphere_virtual_machine.template,
  on main.tf line 39, in data "vsphere_virtual_machine" "template":
  39: data "vsphere_virtual_machine" "template" {


2026-12-17T20:20:28.4756458Z ##[error]grep: tfplan.json
2026-12-17T20:20:28.4757383Z ##[error]: Arquivo ou diretório não encontrado

2026-12-17T20:20:28.4758657Z ##[error]
Error: error fetching virtual machine: vm 'eap71-jdk8-apache24-rhel79-v012_CLONE' not found

  with data.vsphere_virtual_machine.template,
  on main.tf line 39, in data "vsphere_virtual_machine" "template":
  39: data "vsphere_virtual_machine" "template" {


Esteiras:
SIFES - App em DES e TQS
SIFES-intranet em DES e TQS
SIFES-internet em DES e TQS
SIFES-internet-financeiro em DES
SIFES-intranet-financeiro em DES
SIFES-intranet-financeiros em DES
SIFES-internet-operador em DES
SIFES-intranet-operador em DES
SIFES-intranet-operadors em DES





Histórico de Informações de Trabalho da Ordem de Trabalho
ID da Ordem de Trabalho	 WO0000082710231
Criado em	 22/12/2026 14:05:28
Criado por	 P768728
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	 Prezado(a),

Informamos que sua solicitação PRIORIZADA foi recebida .

Conforme definição da Coordenação NPRD (CESTI36) e em conformidade com o fluxo de atendimento estabelecido para a Esteira DevOps NPRD, os atendimentos realizados por esta equipe seguem SLAs específicos, distintos dos praticados pelas demais macrocélulas.

Dessa forma, o SLA desta solicitação foi ajustado para até 8 horas úteis, prazo aplicável à sua classificação.

Nesse período, a demanda será analisada para validação do escopo de atuação da equipe e definição do tratamento adequado.

Caso seja identificado que a solicitação não pertence ao escopo de atendimento da Esteira DevOps NPRD, a demanda será direcionada à equipe responsável, observando os fluxos e processos vigentes.

Novas informações e atualizações serão registradas diretamente nesta WO.

Atenciosamente,

Esteira DevOps NPRD
ID da Ordem de Trabalho	 WO0000082710231
Criado em	 21/12/2026 09:53:19
Criado por	 F703646
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	 Prezado(as),

O problema persiste. todas as esteiras continuam com erro na task. Terraform apply


erro:
2026-12-21T12:50:55.8820801Z
2026-12-21T12:50:55.8821445Z Error: error fetching virtual machine: vm 'eap71-jdk8-apache24-rhel79-v012_CLONE' not found
2026-12-21T12:50:55.8821565Z
2026-12-21T12:50:55.8824550Z   with data.vsphere_virtual_machine.template,
2026-12-21T12:50:55.8824815Z   on main.tf line 39, in data "vsphere_virtual_machine" "template":
2026-12-21T12:50:55.8825041Z   39: data "vsphere_virtual_machine" "template" {
2026-12-21T12:50:55.8825128Z
2026-12-21T12:50:56.0353966Z ##[error]Bash exited with code '1'.
2026-12-21T12:50:56.0356352Z ##[error]Bash wrote one or more lines to the standard error stream.
2026-12-21T12:50:56.0357250Z ##[error]
Error: error setting up new vSphere SOAP client: ServerFaultCode: Cannot complete login due to an incorrect user name or password.

 with provider["registry.terraform.io/hashicorp/vsphere"],
 on provider.tf line 15, in provider "vsphere":
 15: provider "vsphere" {


2026-12-21T12:50:56.0358395Z ##[error]grep: tfplan.json
2026-12-21T12:50:56.0358932Z ##[error]: Arquivo ou diretório não encontrado

2026-12-21T12:50:56.0359720Z ##[error]
Error: error fetching virtual machine: vm 'eap71-jdk8-apache24-rhel79-v012_CLONE' not found

 with data.vsphere_virtual_machine.template,
 on main.tf line 39, in data "vsphere_virtual_machine" "template":
 39: data "vsphere_virtual_machine" "template" {
ID da Ordem de Trabalho	 WO0000082710231
Criado em	 18/12/2026 18:44:15
Criado por	 P747342
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	 O erro identificado na STEP SAST: Cria Aplicação, que estava impactando a execução das esteiras de build, foi tratado. A correção foi aplicada, sendo necessária a execução de uma nova release para validação da normalização do processo.
ID da Ordem de Trabalho	 WO0000082710231
Criado em	 18/12/2026 18:06:48
Criado por	 P744064
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	 Boa tarde!

Conforme nota anterior, ajustado mais um módiulo SIFES-intranet-financeiros na variável conforme segue:

DE:
tf_var_template_name - eap71-jdk8-apache24-rhel79-v012

PARA:
tf_var_template_name - eap71-jdk8-apache24-rhel79-v019

Houve este ajuste, poia a imagem eap71-jdk8-apache24-rhel79-v012 não existe mais no ambiente.

As Releases estão ficando em execução por muito tempo.

https://devops.caixa/projetos/Caixa/_release?definitionId=1982&view=mine&_a=releases

https://devops.caixa/projetos/Caixa/_releaseProgress?_a=release-environment-logs&releaseId=574598&environmentId=2672209

Obs. Os demais módulos serão feitos após estes forem resolvidos.

SIFES - App em DES e TQS
SIFES-intranet em DES e TQS
SIFES-internet em DES e TQS
SIFES-internet-financeiro em DES
SIFES-intranet-financeiro em DES
SIFES-intranet-financeiros em DES
SIFES-internet-operador em DES
SIFES-intranet-operador em DES
SIFES-intranet-operadors em DES

At.te,

Wellington Silva
ID da Ordem de Trabalho	 WO0000082710231
Criado em	 18/12/2026 15:46:53
Criado por	 F703646
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	 Prezados(as)

Acabei de gerar nova release em todas as esteiras do SIFES e todas elas ainda continuam com problema.

Favor verificar.
ID da Ordem de Trabalho	 WO0000082710231
Criado em	 18/12/2026 15:14:58
Criado por	 P747342
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	 Informamos que o erro foi tratado, favor gerar nova release
ID da Ordem de Trabalho	 WO0000082710231
Criado em	 17/12/2026 23:28:13
Criado por	 P744064
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	 Boa noite!

Informamos que será direcionado a equiep de infra, pois a release ainda está em execução e isso não é normal:

https://devops.caixa/projetos/Caixa/_release?definitionId=233&view=mine&_a=releases

Alteração efetuada está  na nota anterior.

At.te,

Wellington Silva
ID da Ordem de Trabalho	 WO0000082710231
Criado em	 17/12/2026 23:17:41
Criado por	 P744064
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	 Boa noite!

Ajustado o SIFES-internet na variável conforme segue:

DE:
tf_var_template_name - eap71-jdk8-apache24-rhel79-v012_CLONE

PARA:
tf_var_template_name - eap71-jdk8-apache24-rhel79-v019

Houve este ajuste, poia a imagem eap71-jdk8-apache24-rhel79-v012_CLONE não existe mais no ambiente.

Release em execução.

Obs. Os demais módulos serão deitos após terminar o primeiro com sucesso.

SIFES - App em DES e TQS
SIFES-intranet em DES e TQS
SIFES-internet em DES e TQS
SIFES-internet-financeiro em DES
SIFES-intranet-financeiro em DES
SIFES-intranet-financeiros em DES
SIFES-internet-operador em DES
SIFES-intranet-operador em DES
SIFES-intranet-operadors em DES

At.te,

Wellington Silva
ID da Ordem de Trabalho	 WO0000082710231
Criado em	 17/12/2026 23:14:13
Criado por	 P674318
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	  Demanda inicial com viés de falha, erro, degradação ou esgotamento de infraestrutura, serviço, máquina, armazenamento, rotina ou situação que esteja na iminência de tornar-se incidente. Previsto atendimento no prazo indicado pelo demandante. [CENTRAL-SID]
ID da Ordem de Trabalho	 WO0000082710231
Criado em	 17/12/2026 18:33:38
Criado por	 P507043
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	 Prezado(a),



Informamos que sua solicitação PRIORIZADA foi recebida .  



Conforme definição da Coordenação NPRD (CESTI36) e em conformidade com o fluxo de atendimento estabelecido para a Esteira DevOps NPRD, os atendimentos realizados por esta equipe seguem SLAs específicos, distintos dos praticados pelas demais macrocélulas.  

 

Dessa forma, o SLA desta solicitação foi ajustado para até 8 horas úteis, prazo aplicável à sua classificação.

 

Nesse período, a demanda será analisada para validação do escopo de atuação da equipe e definição do tratamento adequado.

 

Caso seja identificado que a solicitação não pertence ao escopo de atendimento da Esteira DevOps NPRD, a demanda será direcionada à equipe responsável, observando os fluxos e processos vigentes.

 

Novas informações e atualizações serão registradas diretamente nesta WO.

 

Atenciosamente,

 

Esteira DevOps NPRD
ID da Ordem de Trabalho	 WO0000082710231
Criado em	 17/12/2026 17:23:29
Criado por	 Remedy Application Service
Origem de Comunicação	 E-mail
Exibir Acesso	 Interno
Notas	 Este ticket foi criado a partir do sistema de solicitação de serviço.
Impresso por P585600 em Terça-feira, 22/12/2026 14:07:44
