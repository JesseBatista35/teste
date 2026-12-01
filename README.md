Prezado(a),

Conforme alinhado com a área solicitante, o novo compartilhamento NFS foi montado como um ponto de montagem adicional no módulo sitch-jsf-backend (OKD DES, namespace sitch-des), mantendo o volume já existente.

Configuração realizada:
- Compartilhamento: nprdnfs01.ad.caixa:/fs_sitch (NFS v3, 50 GB)
- PV/PVC: sitch-jsf-backend-siccp-des (status Bound)
- Ponto de montagem no container: /sitch
- Finalidade: recebimento dos arquivos de cheques devolvidos do SICCP

O volume anterior foi mantido sem alterações, montado em /sistemas/SITCH (interface SIB2B/SINAF).

Validação: após nova execução da release, o pod sitch-jsf-backend-des-135 subiu com sucesso, com os dois volumes montados (/sitch e /sistemas/SITCH), e o teste de escrita em /sitch foi realizado com sucesso. Também foi validado que a release da aplicação preserva o novo ponto de montagem.

Observação: o envio dos arquivos pelo SICCP (Mainframe – partições DSP1/DSP2, IPs 192.168.231.11 a 192.168.231.15) para o /fs_sitch depende da liberação desses IPs no compartilhamento, que não consta na evidência de criação do NFS registrada nesta WO. Caso o mainframe não consiga gravar, a liberação deve ser solicitada à equipe de armazenamento.

Demanda concluída.

Atenciosamente,
Esteira DevOps NPRD
