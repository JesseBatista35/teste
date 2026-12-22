Realizar a instalação do certificado que será usado para estabelecer comunicações mtls com a fila MQ, para ambiente de DES, conforme detalhamento em REQ

siacc.apipix.des.caixa.gov.br

SIACC-API-PIX

Histórico de Informações de Trabalho da Ordem de Trabalho
ID da Ordem de Trabalho	 WO0000082711530
Criado em	 21/12/2026 20:42:48
Criado por	 P558217
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	 Prezados,

Informamos que, em decorrência da crise de segurança iniciada a duas semanas, diversas medidas emergenciais precisaram ser adotadas, incluindo bloqueios preventivos de máquinas, participação em salas de crise e execução de migrações emergenciais dos sistemas impactados.

Como consequência, houve um aumento significativo na demanda de WOs direcionadas à equipe, além da mobilização contínua dos analistas em múltiplas frentes críticas para mitigação dos impactos e restabelecimento dos ambientes afetados.

Esse cenário tem impactado diretamente nossa capacidade de atendimento das demandas regulares dentro do SLA de 24 horas.

Dessa forma, até que a situação seja normalizada, solicitamos a compreensão de todos em relação a eventuais atrasos nos atendimentos e entregas.

Ressaltamos que a equipe permanece empenhada em tratar as demandas com a maior brevidade possível, conciliando as atividades operacionais regulares com as ações emergenciais em andamento.

Desde já, agradecemos a compreensão e o apoio de todos.

Atenciosamente,

Esteira DevOps NPRD
ID da Ordem de Trabalho	 WO0000082711530
Criado em	 21/12/2026 13:13:15
Criado por	 P779479
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	 Campo ''Notas'' ajustado pela Operação Datacenter conforme abaixo:

Realizar a instalação do certificado que será usado para estabelecer comunicações mtls com a fila MQ, para ambiente de DES, conforme detalhamento em REQ
ID da Ordem de Trabalho	 WO0000082711530
Criado em	 21/12/2026 13:12:49
Criado por	 P779479
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	 Demanda inicial sem viés de falha, erro, degradação ou esgotamento de infraestrutura, serviço, máquina, armazenamento, rotina ou situação que não esteja na iminência de tornar-se incidente. Previsto atendimento no prazo indicado pelo demandante.

[CENTRAL-SID]
ID da Ordem de Trabalho	 WO0000082711530
Criado em	 17/12/2026 23:08:55
Criado por	 P554276
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	 Prezados(as),

1 – Disponibilizaremos o arquivo PKCS#12 através de compartilhamento de arquivo no OneDrive.

2 - Para solicitar o arquivo PKCS#12 e a inserção da senha do certificado no momento da instalação no ambiente o técnico deverá ingressar em um dos canais na equipe criada no Teams para essa finalidade. As orientações de como acessar a equipe e o link para os canais estão disponíveis através do link https://caixa.sharepoint.com/:w:/r/teams/O365GRP-CESET-Inserodesenhas/Documentos%20Compartilhados/General/Instru%C3%A7%C3%B5es%20da%20Equipe.docx?d=w427f7e74198a45bb91f6335e8595bde2&csf=1&web=1&e=0iQbhI

03 – Caso seja necessário extrair do arquivo PKCS#12 os arquivos .crt e .key, executar os comandos abaixo:

openssl pkcs12 -in INFILE.p12 -out OUTFILE.key -nodes -nocerts
openssl pkcs12 -in INFILE.p12 -out OUTFILE.crt -nokeys

Obs.: será solicitada a senha do arquivo PKCS#12.

Duvidas: https://www.ssl.com/pt/como/chave-privada-de-certificados-de-exporta%C3%A7%C3%A3o-do-arquivo-pkcs12-com-openssl/

4 - Informamos que a cadeia de certificados NPRD (ACInternaIcptestes) está disponível em http://icptestes.caixa/ .

 
Atenciosamente,
CAIXA/CEPRO/CN de Segurança Cibernética
ID da Ordem de Trabalho	 WO0000082711530
Criado em	 17/12/2026 23:08:36
Criado por	 Remedy Application Service
Origem de Comunicação	 E-mail
Exibir Acesso	 Interno
Notas	 Este ticket foi criado a partir do sistema de solicitação de serviço.
Impresso por P585600 em Terça-feira, 22/12/2026 13:48:14
