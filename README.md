O suporte acertou o apontamento do repositório SIDCX-mf-credito-rotativo, mas deu erro na step "Build Application" da pipeline. Ver também a questão da versão do Node. A pipeline aponta para 16.x


Histórico de Informações de Trabalho da Ordem de Trabalho
ID da Ordem de Trabalho	 WO0000082715403
Criado em	 21/12/2026 16:51:42
Criado por	 P558217
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	 

Prezado(a),



Informamos que sua solicitação PRIORIZADA foi recebida .  



Conforme definição da Coordenação NPRD (CESTI36) e em conformidade com o fluxo de atendimento estabelecido para a Esteira DevOps NPRD, os atendimentos realizados por esta equipe seguem SLAs específicos, distintos dos praticados pelas demais macrocélulas.  

 

Dessa forma, o SLA desta solicitação foi ajustado para até 8 horas úteis, prazo aplicável à sua classificação.

 

Nesse período, a demanda será analisada para validação do escopo de atuação da equipe e definição do tratamento adequado.

 

Caso seja identificado que a solicitação não pertence ao escopo de atendimento da Esteira DevOps NPRD, a demanda será direcionada à equipe responsável, observando os fluxos e processos vigentes.

 

Novas informações e atualizações serão registradas diretamente nesta WO.

 

Atenciosamente,

 

Esteira DevOps NPRD
ID da Ordem de Trabalho	 WO0000082715403
Criado em	 21/12/2026 16:04:52
Criado por	 P768728
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	 Prezados,
 
Informamos que, em decorrência da crise de segurança iniciada algumas semanas, diversas medidas emergenciais precisaram ser adotadas, incluindo bloqueios preventivos de máquinas, participação em salas de crise e execução de migrações emergenciais dos sistemas impactados.
 
Como consequência, houve um aumento significativo na demanda de WOs direcionadas à equipe, além da mobilização contínua dos analistas em múltiplas frentes críticas para mitigação dos impactos e restabelecimento dos ambientes afetados.
 
Esse cenário tem impactado diretamente nossa capacidade de atendimento das demandas regulares dentro do SLA de 24 horas.
 
Dessa forma, até que a situação seja normalizada, solicitamos a compreensão de todos em relação a eventuais atrasos nos atendimentos e entregas.
 
Ressaltamos que a equipe permanece empenhada em tratar as demandas com a maior brevidade possível, conciliando as atividades operacionais regulares com as ações emergenciais em andamento.
 
Desde já, agradecemos a compreensão e o apoio de todos.
 
Atenciosamente,
 
Patricia Vourakis
Preposta Sênior
Esteira DevOps NPRD
ID da Ordem de Trabalho	 WO0000082715403
Criado em	 18/12/2026 17:30:46
Criado por	 P507043
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	 Prezado(a),



Informamos que por ter reaberto sua solicitação hoje o atendimento será retomado nesta data.  



Iremos realizar uma nova análise conforme as informações adicionais registradas na sua última nota.



Dessa forma, o SLA desta solicitação foi ajustado para até 24horas úteis, prazo aplicável à sua classificação.

.

Todas as atualizações e evoluções do atendimento serão registradas diretamente nesta WO.



Atte.



Esteira Devops DES TQS  

NPRD
ID da Ordem de Trabalho	 WO0000082715403
Criado em	 18/12/2026 17:17:35
Criado por	 C103841
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	 Vejam as duas ultimas tentativas de pipeline. A primeira ocorreu na tentativa de instalar o Node 18.x:
Starting: Use Node 18.x
==============================================================================
Task         : Node.js tool installer
Description  : Finds or downloads and caches the specified version spec of Node.js and adds it to the PATH
Version      : 0.225.0
Author       : Microsoft Corporation
Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/tool/node-js
==============================================================================
##[error]connect ETIMEDOUT 104.16.213.131:443
##[warning]RetryHelper encountered task failure, will retry (attempt #: 1 out of 5) after 1000 ms


A segunda é o mesmo problema usando a configuração original com Node 16.x:
Build Application

View raw log
Starting: Build Application
==============================================================================
Task         : Bash
Description  : Run a Bash script on macOS, Linux, or Windows
Version      : 3.227.0
Author       : Microsoft Corporation
Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/utility/bash
==============================================================================
Generating script.
========================== Starting Command Output ===========================
/usr/bin/bash /opt/ads-agent/_work/_temp/a0385a0b-4539-4b0a-ba4e-b437fd82461a.sh
ng build --configuration production --aot  && npm test
<----ANGULAR---->
Node.js version v16.14.0 detected.
The Angular CLI requires a minimum Node.js version of v18.19.

Please update your Node.js version or visit https://nodejs.org/ for additional instructions.

Node.js version v16.14.0 detected.
The Angular CLI requires a minimum of v18.13.

Please update your Node.js version or visit https://nodejs.org/ for additional instructions.
##[error]Bash exited with code '3'.
Finishing: Build Application
ID da Ordem de Trabalho	 WO0000082715403
Criado em	 18/12/2026 16:11:05
Criado por	 P544858
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	 1 - Solicitamos gerar uma nova pipelina para verificar se o problema foi resolvido.


Att.,
Thiago Augusto Jardim
Suporte a Esteira Devops DES e TQS - NPRD
ID da Ordem de Trabalho	 WO0000082715403
Criado em	 18/12/2026 15:46:20
Criado por	 P590474
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	 Demanda inicial com viés de falha, erro, degradação ou esgotamento de infraestrutura, serviço, máquina, armazenamento, rotina ou situação que esteja na iminência de tornar-se incidente. Previsto atendimento no prazo indicado pelo demandante. [CENTRAL-SID]
ID da Ordem de Trabalho	 WO0000082715403
Criado em	 18/12/2026 11:42:01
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
ID da Ordem de Trabalho	 WO0000082715403
Criado em	 18/12/2026 10:46:15
Criado por	 Remedy Application Service
Origem de Comunicação	 E-mail
Exibir Acesso	 Interno
Notas	 Este ticket foi criado a partir do sistema de solicitação de serviço.
Impresso por P585600 em Segunda-feira, 21/12/2026 17:26:51
