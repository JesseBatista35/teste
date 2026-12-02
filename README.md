Bom dia, erro ao executar release em DES 

https://devops.caixa/projetos/Caixa/_releaseProgress?_a=release-environment-logs&releaseId=564144&environmentId=2623179


Skip to main content
Azure DevOps
projetos
/
Caixa
/
Pipelines
/
Releases
/
SIMIL-precificacao-rotinas-batch
/
SIMIL-precificacao-rotinas-batch-25
Search


Caixa

Overview

Boards

Repos

Pipelines
Pipelines
Environments
Releases
Library
Task groups
Deployment groups
Portal Infra

Test Plans

Artifacts
Project settings
SIMIL-precificacao-rotinas-batch

SIMIL-precificacao-rotinas-batch-25


EC DES

Partially succeeded


Pipeline

Tasks

Variables

Logs

Tests
Agent job
Started: 02/12/2026, 11:19:46
Pool:
Release-Linux-OKD4
·
Agent: azp-ads-agent-release-5cd876f98-d9gzl

3m 37s

Initialize job
·
succeeded
<1s

Download Artifacts
·
succeeded
1 warning
1s

Recupera VEC
·
succeeded
1s

VEC - Aferição
·
succeeded
1 warning
<1s

Exportar variáveis NFS
·
succeeded
<1s

Exportar variáveis Infrafácil
·
succeeded
<1s

Alocando o IP (AlocaIP e Infradevops)
·
succeeded
7s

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
3s

Terraform init
·
succeeded
9s

Terraform validate
·
succeeded
<1s

Terraform workspace
·
succeeded
1s

Terraform destroy
·
succeeded
<1s

Terraform apply
·
succeeded
33s

Definir size como executado
·
succeeded
21s

Cadastrar Servidor no Satellite
·
1 error
19s
Bash exited with code '2'.

Valida Variáveis Obrigatórias
·
succeeded
<1s

Recuperando URL Pacote Nexus
·
succeeded
1s

Recupera Pacote
·
succeeded
2s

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
<1s

Permissionamento LDAP
·
succeeded
19s

Configurando JBoss
·
succeeded
3s

Configurando Stack de Monitoração
·
1 error
15s
Bash exited with code '2'.

Configurando Logrotate
·
succeeded
7s

Arquivos de Configuração
·
succeeded
31s

Deploy Pacote
·
succeeded
8s

Secure Files
·
succeeded
5s

Configura Control-M
·
succeeded
20s

Finalize Job
·
succeeded
<1s
Row 2






TA PARCIEAL 


Importante!
🚨 AVISO IMPORTANTE – MEDIDAS DE SEGURANÇA DURANTE O PERÍODO DE CRISE CIBERNÉTICA
 
Todos.
Em função do cenário de crise e dos incidentes de segurança atualmente em tratamento no ambiente CAIXA, solicitamos atenção redobrada e o cumprimento obrigatório das orientações abaixo:
Não ligar, desligar, reiniciar servidores ou interromper serviços em qualquer ambiente (PRD, NPRD, Laboratório, Homologação ou Desenvolvimento) sem orientação formal da CAIXA e aprovação prévia da CESTI36.
Não realizar atendimentos, análises ou intervenções isoladamente. Toda atuação deve ocorrer com o conhecimento e acompanhamento de um preposto, líder técnico ou responsável designado.
Não utilizar usuários ou senhas pessoais para execução de scripts, serviços, rotinas automatizadas ou acessos administrativos. Devem ser utilizados apenas usuários de serviço e contas previamente autorizadas.
Realizar a troca imediata de senhas de acesso aos ambientes, seguindo as políticas de complexidade e segurança estabelecidas.
Não remover, alterar ou excluir logs, evidências, arquivos temporários, registros de auditoria ou arquivos de sistema, mesmo que aparentemente não tenham relação com o incidente. Essas informações podem ser fundamentais para a investigação forense.
Qualquer comportamento anômalo deve ser comunicado imediatamente, incluindo lentidão incomum, falhas de autenticação, serviços desconhecidos em execução, alterações inesperadas de configuração, criação de usuários não autorizados ou tráfego suspeito.
Não instalar softwares, agentes, ferramentas de diagnóstico ou atualizações emergenciais sem autorização expressa da equipe responsável pela gestão da crise.
Registrar todas as ações executadas, informando horário, responsável, ambiente afetado e objetivo da intervenção, evidenciando e garantindo total rastreabilidade das atividades realizadas.
Evitar compartilhamento de credenciais por qualquer meio (Teams, WhatsApp, e-mail, telefone ou mensagens instantâneas).
Manter estações de trabalho bloqueadas quando não estiverem em uso e desconectar imediatamente sessões remotas desnecessárias.
Toda solicitação urgente deverá ser validada pela cadeia de comando estabelecida para a crise, mesmo quando envolver restauração de serviços ou ações consideradas emergenciais.
Em caso de dúvida, não execute a ação. Acione imediatamente a coordenação CESTI36.
⚠️ Neste momento, a preservação do ambiente, das evidências e da rastreabilidade das ações é tão importante quanto o restabelecimento dos serviços. Medidas não autorizadas podem comprometer a investigação, ampliar o impacto do incidente e dificultar a recuperação do ambiente.
Contamos com a colaboração de todos.
 
Importante!
WO Exemplo: WO0000082517210 
 
Texto: A VM cbrsvaprlx017 foi desabilitada pela segurança e não pode ser religada.
 
Favor verificar com a Caixa qual será a diretriz para atendimento da demanda.
 
Importante!
Todos  boa tarde, IMPORTANTE
 
Ao identificarem durante a análise da WO que a demanda é decorrente do desligamento de máquinas realizado pela Segurança, por favor coloquem a WO como Pendente e a atribuam ao meu nome.
 
Hoje à tarde teremos uma reunião da CESTI36 e, após esse alinhamento, receberemos as orientações sobre quais anotações deverão ser registradas para que possamos concluir e encerrar essas WOs de forma padronizada. Enquanto isso, mantenham as demandas nessa condição.
 
