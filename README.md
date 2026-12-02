Lista relacionada Conflitos detectados não filtrada mostrando 1 a 3 de 3 registros
Lista relacionada Serviços/ICs afetados não filtrada mostrando 1 a 2 de 2 registros
All activities are displayed
Solicitação de mudança
CHG00022109
Warning MessageConflito de programação detectado. Analise a seção de formulário Conflitos.
Nova
Avaliar
Autorizar
Agendado
Implementar
Revisão
Encerrados(as)
Cancelado
Número
CHG00022109
Solicitação de
ITSM Ansible
Categoria

Rede
Serviço
Oferta de serviço
IC alterado
cnprdfw001-1
Risco

Baixo
Impacto

3 - Baixo
Número da Release
Modelo
Padrão
Tipo

Padrão
Estado

Encerrada
Status do conflito

Conflito
Última execução do conflito
24/11/2026 21:14:57
Grupo de atribuição
CETEL_Rede DataCenter_TELEDATA
Atribuição a
NATHAN DE ABREU PORTO
Descrição resumida
REGRAS FW - ID: 99038 - Liberação de comunicação de saída do SIPGC (Api de Informações) para o SIGOC. O tráfego de saída dos pods sai pelo egress IP do names...
Descrição
REGRAS FW - ID: 99038 - Liberação de comunicação de saída do SIPGC (Api de Informações) para o SIGOC. O tráfego de saída dos pods sai pelo egress IP do names...

DADOS DO PEDIDO
Pedido: 99038
Operação: Inclusão
Unidade: CESTI36
Solicitante do formulário: Jesse Mouta Pereira Batista (P585600)
Usuário que abriu a mudança: C083805
Gestor: Rafael Guimaraes Rodrigues (C073738)
Responsável: Flavio De Almeida Gagliardi (C083805)
Data da solicitação: 19/11/2026 09:44:27
Data do formulário: Não informado

DADOS DA ABERTURA
Nome informado: c083805
Telefone: (11) 99957-5597
Tipo selecionado: Normal
Ambiente selecionado: Não Produção
Motivo: Não informado
Incidente: Não informado

NECESSIDADE COMPLETA
Liberação de comunicação de saída do SIPGC (Api de Informações) para o SIGOC. O tráfego de saída dos pods sai pelo egress IP do namespace (OpenShift SDN, confirmado no netnamespace).

Grupo: CETEL_Rede DataCenter_TELEDATA
IC: CP2ACLDFW001-1
Início: 2026-11-24 08:00:00
Término: 2026-11-25 06:00:00
Quantidade de regras: 1
REGRAS (ORIGEM -> DESTINO | SERVIÇO)
1. Regra 1035986: [HOST] namespace sipgc-des 10.116.222.85 -> [HOST] des.sigoc.caixa 10.116.26.110 | TCP/443

Solicitante original: itsm.ansible

Anotações
Contém Campos obrigatórios vazios
Planejamento
Contém Campos obrigatórios vazios
Cronograma
Contém Campos obrigatórios vazios
Conflitos
Contém Campos obrigatórios vazios
Informações de fechamento
Contém Campos obrigatórios vazios
Participantes da lista de observação
Lista de anotações de trabalho
Anotações de trabalho
Anotações de trabalho


Atividades: 21
AJ
ANTONIO RODRIGUES VIEIRA JUNIOR
Mudanças do campo•26/11/2026 13:31:55
Encerrado26/11/2026 13:31:55
Encerrado porANTONIO RODRIGUES VIEIRA JUNIOR
EstadoEncerradaeraRevisão
LC
LARISSA KARLA DE OLIVEIRA COSTA
Mudanças do campo•25/11/2026 08:18:33
Anotações de encerramentoAtendida com sucesso.
Código de fechamentoBem-sucedido
Sistema
•24/11/2026 21:14:57
Grupo dinâmico de IC Roteadores Removido
Sistema
•24/11/2026 21:14:57
Grupo dinâmico de IC Roteadores Removido
Sistema
Mudanças do campo•24/11/2026 21:14:55
Data de término real24/11/2026 21:14:55
EstadoRevisãoeraImplementar
Sistema
•24/11/2026 21:14:41
Grupo dinâmico de IC Roteadores Removido
Sistema
•24/11/2026 21:14:41
Grupo dinâmico de IC Roteadores Removido
Sistema
Mudanças do campo•24/11/2026 21:14:39
Data de início real24/11/2026 21:14:39
EstadoImplementareraAgendado
VS
VALDIR SOARES DOS SANTOS
Mudanças do campo•24/11/2026 21:14:36
Tarefas validadas (planejamento, implementação e teste)VerdadeiroeraFalso(a)
Sistema
•24/11/2026 12:53:30
Grupo dinâmico de IC Roteadores Removido
Sistema
•24/11/2026 12:53:30
Grupo dinâmico de IC Roteadores Removido
Sistema
•24/11/2026 12:53:24
Grupo dinâmico de IC Roteadores Removido
Sistema
•24/11/2026 12:53:24
Grupo dinâmico de IC Roteadores Removido
CM
CLARA DIAS MADUREIRA
Mudanças do campo•24/11/2026 12:53:23
EstadoAgendadoeraNovo
CM
CLARA DIAS MADUREIRA
Anotações de trabalho•24/11/2026 12:53:18
cp2acldfw001-1 removido como um IC afetado
CM
CLARA DIAS MADUREIRA
•24/11/2026 12:53:18
Comutador de IP cp2acldfw001-1 Removido
CM
CLARA DIAS MADUREIRA
Anotações de trabalho•24/11/2026 12:53:17
cnprdfw001-1 adicionado como um IC afetado
CM
CLARA DIAS MADUREIRA
Mudanças do campo•24/11/2026 12:53:17
Atribuição aNATHAN DE ABREU PORTOeraADRIANO DA SILVA FERNANDES
IC alteradocnprdfw001-1eracp2acldfw001-1
ES
ERICA LOPES DA SILVA
Mudanças do campo•24/11/2026 12:18:11
Atribuição aADRIANO DA SILVA FERNANDES
IA
ITSM Ansible
Anotações de trabalho•24/11/2026 11:49:58
cp2acldfw001-1 adicionado como um IC afetado
IA
ITSM Ansible
Mudanças do campo•24/11/2026 11:49:58
Aberta porITSM Ansible
Aberto(a)24/11/2026 11:49:58
Análise de risco e impactoA mudança possui baixo risco e baixo impacto. Em caso de configuração incorreta, poderá ocorrer indisponibilidade ou falha de comunicação entre os ativos envolvidos. A execução será acompanhada após a implantação.
Base de conhecimentoFalso(a)
CategoriaRede
CCM obrigatórioFalso(a)
Conformidade validadaNão validado
Data de início planejada24/11/2026 08:00:00
Data de término planejada25/11/2026 06:00:00
DescriçãoREGRAS FW - ID: 99038 - Liberação de comunicação de saída do SIPGC (Api de Informações) para o SIGOC. O tráfego de saída dos pods sai pelo egress IP do names...

DADOS DO PEDIDO
Pedido: 99038
Operação: Inclusão
Unidade: CESTI36
Solicitante do formulário: Jesse Mouta Pereira Batista (P585600)
Usuário que abriu a mudança: C083805
Gestor: Rafael Guimaraes Rodrigues (C073738)
Responsável: Flavio De Almeida Gagliardi (C083805)
Data da solicitação: 19/11/2026 09:44:27
Data do formulário: Não informado

DADOS DA ABERTURA
Nome informado: c083805
Telefone: (11) 99957-5597
Tipo selecionado: Normal
Ambiente selecionado: Não Produção
Motivo: Não informado
Incidente: Não informado

NECESSIDADE COMPLETA
Liberação de comunicação de saída do SIPGC (Api de Informações) para o SIGOC. O tráfego de saída dos pods sai pelo egress IP do namespace (OpenShift SDN, confirmado no netnamespace).

Grupo: CETEL_Rede DataCenter_TELEDATA
IC: CP2ACLDFW001-1
Início: 2026-11-24 08:00:00
Término: 2026-11-25 06:00:00
Quantidade de regras: 1
REGRAS (ORIGEM -> DESTINO | SERVIÇO)
1. Regra 1035986: [HOST] namespace sipgc-des 10.116.222.85 -> [HOST] des.sigoc.caixa 10.116.26.110 | TCP/443

Solicitante original: itsm.ansible
Descrição resumidaREGRAS FW - ID: 99038 - Liberação de comunicação de saída do SIPGC (Api de Informações) para o SIGOC. O tráfego de saída dos pods sai pelo egress IP do names...
Em esperaFalso(a)
EstadoNovo
Grupo de atribuiçãoCETEL_Rede DataCenter_TELEDATA
IC alteradocp2acldfw001-1
Impacto3 - Baixo
Implantação prioritáriaFalso(a)
JustificativaImplementação de regras de firewall necessária para atender à solicitação 99038, garantindo a comunicação entre as origens e os destinos autorizados.
ModeloPadrão
Plano de implementaçãoTarefa de Implantação:

1. Validar previamente as informações da solicitação 99038.
2. Conferir os objetos, origens, destinos, serviços e ações das regras de firewall.
3. Implementar as regras previstas na solicitação.
4. Aplicar e publicar a configuração nos equipamentos envolvidos.
5. Registrar as evidências da implantação nas informações de trabalho da tarefa.
Plano de reversãoTarefa de Retorno:

1. Interromper a execução caso seja identificada falha durante ou após a implantação.
2. Identificar as regras de firewall incluídas ou alteradas pela solicitação 99038.
3. Remover as novas regras ou restaurar os valores existentes antes da mudança.
4. Aplicar e publicar novamente a configuração anterior nos equipamentos envolvidos.
5. Validar a conectividade e o funcionamento dos serviços afetados.
6. Registrar o resultado do retorno e as evidências da tarefa.
Prioridade4 - Baixa
RiscoBaixo
Rito extraordinárioFalso(a)
Solicitação deITSM Ansible
Tarefas validadas (planejamento, implementação e teste)Falso(a)
TipoPadrão
Urgência3 - Baixo
Links relacionados
Análise Sensível ao Contexto na Categoria
Análise Sensível ao Contexto no Grupo
Análise sensível ao contexto no tipo
ICs afetados (1)
Serviços/ICs afetados (2)
Aplicações de negócios afetadas
Aprovadores
Tarefas de mudança (3)
Problemas
Incidentes corrigidos pela mudança
Incidentes causados pela mudança
ANS de tarefas
Indisponibilidades
Security Summaries
Tarefas de correção

Item de configuração
Pesquisar 
Ações em linhas selecionadas
Ações nas linhas selecionadas...
Tabela ICs afetados. No momento, está em modo de leitura.

Item de configuração
Classe
Estado da descoberta
Última atualização da Descoberta

cnprdfw001-1	Roteador IP		
(vazio)
1
Mostrando linhas 1 a 1 de 1
a 1 de 1
Marco de barra de Modelo removido da parte inferior do formulário.
