Prezado(a),

Realizamos o teste de montagem do novo compartilhamento nprdnfs01.ad.caixa:/fs_sitch (50 GB) no OKD DES e ele está funcional, com leitura e escrita a partir do namespace sitch-des.

Verificamos, porém, que o módulo sitch-jsf-backend-des já possui um volume NFS montado em /sistemas/SITCH, apontando para outro storage (nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTISP/SIACB, 1 GB), que contém arquivos de cheques devolvidos do SICCP.

Para prosseguir, solicitamos que confirme qual das opções abaixo atende à demanda:

1) SUBSTITUIÇÃO: o volume atual em /sistemas/SITCH passa a apontar para o novo compartilhamento /fs_sitch, sem alteração na aplicação. Os arquivos existentes hoje no volume atual serão copiados para o novo compartilhamento.

2) NOVO PONTO DE MONTAGEM: o volume atual é mantido e o novo compartilhamento é montado adicionalmente em /sitch. Nesse caso, a aplicação precisa estar preparada para ler os arquivos desse novo caminho.

Caso a opção seja a 1, informe também
