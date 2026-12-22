Solicitação de Armazenamento
----------------------------------------------------
Solicitante: c161124
Centro de Custo: 5088
Caixa postal do solicitante: pedro.ladeia@caixa.gov.br
Opção NAS: Sistema
Nome Sistema: sigov
Ambiente: DES
VM da Esteira
Plataforma Armazenamento: OPEN
Tipo de Disco: NAS
Compartilhamento NOVO
Volumetria: 50GB
Custo Mensal: R$ 9,23
Custo Anual: R$ 110,67
----------------------------------------------------
Ponto de Montagem: /sigov
Tipo de Compartilhamento: NFS
Vai se Comunicar com Mainframe: NÃO

---------------------------------
HOSTS ESTEIRA
---------------------------------
Módulo: sigov-batch
Ip Real: 10.116.202.82
Ip de Backup: ,10.188.8.233, 10.188.8.245
Hostname: caddeapllx2896.agil.nprd.caixa.gov.br
----------------------------------------------------


Histórico de Informações de Trabalho da Ordem de Trabalho
ID da Ordem de Trabalho	 WO0000082690552
Criado em	 22/12/2026 15:24:39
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
ID da Ordem de Trabalho	 WO0000082690552
Criado em	 16/12/2026 16:18:34
Criado por	 P571997
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	 A/c: Esteira

Segue para andamento.

Qualquer dúvida, estamos à disposição

Preposto Armazenamento
CTIS / CESTI / Armazenamento CESTI53.
ID da Ordem de Trabalho	 WO0000082690552
Criado em	 16/12/2026 15:48:22
Criado por	 P626562
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	 Solicitação atendida e NFs criado, segue evidências.



FQDN:hypernprd12.ad.caixa - REDE:10.188.0.0/16
Path:/fs_sigov

Share ID  File System ID  Description      Local Path                           Alias                               CharSet  Lock Type  Audit Items  show_snapshot_enabled  fh_byte_alignment_switch  File System Name
 --------  --------------  ---------------  -----------------------------------  ----------------------------------  -------  ---------  -----------  ---------------------  ------------------------  ---------------------------------
 435       451             WO0000082690552  /fs_sigov/                           /fs_sigov                           UTF-8    Mandatory  --           Disable                Disable                   fs_sigov

 
 Share Permission ID  Access Name   Share ID  Access Type  Sync Enabled  All Squash Enabled  Root Squash Enabled  Secure Enabled  Security Type  Share Name  KRB5 Access Type  KRB5I Access Type  KRB5P Access Type  Charset  Access Protocol
 -------------------  ------------  --------  -----------  ------------  ------------------  -------------------  --------------  -------------  ----------  ----------------  -----------------  -----------------  -------  ---------------
 9169                 10.188.8.233  435       Read Write   Yes           No                  No                   No              unix           /fs_sigov   No Permission     No Permission      No Permission      default  NFSv3 and NFSv4
 9170                 10.188.8.245  435       Read Write   Yes           No                  No                   No              unix           /fs_sigov   No Permission     No Permission      No Permission      default  NFSv3 and NFSv4

 
 ID                                Health Status  Running Status  Domain Name               Type  Size       Role  Local Name            Remote Name           Owning vStore
 --------------------------------  -------------  --------------  ------------------------  ----  ---------  ----  --------------------  --------------------  -------------
 210094d2bc2470ec00000000000001c8  Normal         Normal          FileHyperMetroDomain_000  FS     50.000GB  --    fs_sigov              fs_sigov              Vstore_NPRD
ID da Ordem de Trabalho	 WO0000082690552
Criado em	 16/12/2026 15:19:44
Criado por	 P571997
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	 Prezado(a),

Acusamos o recebimento desta WO.
- Informamos que sua solicitação entrou em fila de atendimento.
- Informações futuras serão adicionadas a esta WO.

Qualquer dúvida, estamos à disposição

Preposto Armazenamento
CTIS / CESTI / Armazenamento CESTI53.
ID da Ordem de Trabalho	 WO0000082690552
Criado em	 16/12/2026 15:19:40
Criado por	 P571997
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	 Demanda inicial sem viés de falha, erro, degradação ou esgotamento de infraestrutura, serviço, máquina, armazenamento, rotina ou situação que não esteja na iminência de tornar-se incidente. Previsto atendimento em até 72 horas. [CENTRAL-SID]
ID da Ordem de Trabalho	 WO0000082690552
Criado em	 16/12/2026 13:59:32
Criado por	 Remedy Application Service
Origem de Comunicação	 E-mail
Exibir Acesso	 Interno
Notas	 Este ticket foi criado a partir do sistema de solicitação de serviço.
Impresso por P585600 em Terça-feira, 22/12/2026 16:49:07
